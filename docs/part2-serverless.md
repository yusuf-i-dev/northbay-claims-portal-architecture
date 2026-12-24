# Serverless design

## Background

Same business case as the [traditional design](part1-traditional.md). A normal day is around 800 claims. Northbay Mutual's claims portal has to ride out catastrophe (CAT) events, with claims up to 20x that after a major hurricane. On top of the state deadlines to acknowledge a claim (7 calendar days in Florida, 15 days in Texas), Northbay has set its own SLO: every claim is acknowledged automatically within a minute, even at peak.

The traditional design was a replatform. The same app moved to EC2 and RDS mostly as-is, based on the team's current skills. This design is meant as the long-term solution, the same portal rebuilt serverless once the team has the skills it needs. There are no servers to size or patch, and the code only runs when someone is using the portal.

The core claims system, a vendor platform, and the policy administration system stay in Northbay's data center, reached over a Site-to-Site VPN. Moving them wasn't part of the business requirements, so they're out of scope. The main business driver is handling a 20x surge in claims, and the portal does that even during an outage at the data center. Claims continue to be accepted and acknowledged, and hand-offs wait in a queue until the data center is back online.

## Architecture overview

![Option B: serverless design](../diagrams/option-b-serverless.png)

Route 53 points the site at CloudFront, and AWS WAF on CloudFront checks every request before it gets any further. The web app itself is static files in a private S3 bucket that only CloudFront can read. Policyholders and adjusters sign in with Cognito and get a token. The two are in separate Cognito groups, and each one only sees what their group allows. Every API call carries that token through CloudFront to a regional REST API on API Gateway, which rejects any call without a valid token before any code runs. The API only answers requests that came through CloudFront ([Keeping the API behind CloudFront](#keeping-the-api-behind-cloudfront)).

API Gateway calls small, single-purpose Lambda functions. When a claim comes in, a function saves it to DynamoDB and the claim number shows on screen right away. Then it starts a claim workflow in Step Functions, which sends the acknowledgment email through SES within a minute. Status checks take the same path and read straight from DynamoDB. At this volume DynamoDB answers in milliseconds, so there's no separate cache to run or keep in sync. Urgent claims sit at the top of each adjuster's queue, because priority is part of the key the queue is sorted on.

Photos go straight from the browser to S3 with a short-lived upload link (presigned URL), so they never pass through Lambda or API Gateway. Each upload sends an event to EventBridge, and a rule passes it to the document processing function.

After the acknowledgment, the workflow handles the steps that depend on the on-prem systems. It checks coverage with the policy administration system, so a slow policy system never holds up a new claim. Then it puts the claim on an SQS queue, and a hand-off function sends it to the core claims system over the VPN. That function has a maximum concurrency set, so even at 20x volume it never sends more than the core system can take. If the core system is down, claims wait in the queue.

Status updates flow from on-prem back to AWS. Claims are handled in the core claims system, and every change is sent over the VPN into an SQS FIFO queue. That keeps each claim's updates in order, so "paid" never shows up before "approved". The claim number is the message group, so one claim's updates never hold up another's. A status function then writes the update to DynamoDB.

Only two functions need to talk to Northbay's data center, coverage check and hand-off, so only those two run inside a VPC connected to the VPN. They reach other AWS services through VPC endpoints, so there are no NAT gateways to pay for. The core claims system reaches the status queue the same way, through an SQS endpoint.

If something keeps failing, nothing gets lost. Every queue, and the photo processing function, has a dead-letter queue, and a CloudWatch alarm tells the team through SNS when anything lands there. CloudTrail records every change made in the AWS account.

The numbered arrows follow one claim from the DNS lookup (1) to the status update coming back from the core claims system (16).

## Scaling and provisioning

Nothing here is scaled by hand. Lambda starts more copies of a function when the running ones are busy and stops them when traffic drops. API Gateway, Step Functions and SQS have no capacity to set, and DynamoDB runs in on-demand mode. Unlike the traditional design, there's no database to resize before peak season and no server count to raise when a hurricane is on the way.

Even on the busiest days, 16,000 claims equates to about 50 copies of functions running at once and under 100 database reads and writes a second, well within AWS's default limits. With new production accounts starting lower, the team requests the increases and SES production access weeks before go-live.

The exception to this rule is the hand-off to the on-prem systems. The core claims system can't scale like Lambda, so the hand-off function is capped, and during a surge, claims wait in the queue. Coverage checks are capped the same way.

## Monitoring

There are no CPU or memory graphs to watch. Instead, CloudWatch alarms on each function's errors, throttles and duration, queue wait times, dead-letter queues and failed claim workflows. Alerts go to the team through SNS. Step Functions also keeps each claim's history, so the team can see which step a claim is on and where it failed.

## Trade-offs

**Cost model.** The traditional design pays for provisioned capacity. Its servers, database and NAT gateways run and bill 24/7, busy or not. The serverless design is pay-per-use. Northbay pays per request and per read and write, so a low-activity month costs very little. The catch is that the bill moves with claim volume, which can be unpredictable for the finance team. Cost estimates for both designs are in the [comparison and analysis](part3-comparison.md).

**Operational overhead.** No servers to patch and no database to resize. The team still owns the code, the permissions and the alarms. With the shift to DynamoDB, the database is designed around how the app reads data, not around separate tables linked together like a relational database.

**Scalability limits.** The traditional design is limited by its one database, which can only scale up so far. The serverless design is limited by AWS quotas, and AWS can raise those on request. The real ceiling for both is the on-prem systems, which is why the hand-off is capped.

**Cold starts.** A new copy of a function starts with a short pause before its first request runs, which is well within the one-minute SLO for acknowledging a claim. If load testing shows slow first responses at the start of a surge, the fix is provisioned concurrency, which keeps warm copies ready but adds to the bill even when idle.

## Data retention and protection

Claim records stay in DynamoDB and photos stay in S3 for 7 years after a claim closes.

- **Claim records.** Deletion protection is on. AWS Backup also keeps monthly backups in a locked vault for 7 years.
- **Photos.** S3 Object Lock is on in compliance mode, so photos can't be deleted until 7 years after the claim closes. Older photos move to cheaper storage.

## If the Region goes down

The business case only asks for surviving an Availability Zone. If all of us-east-2 goes down, the plan is a pilot light in us-east-1 (N. Virginia). Claims, photos and user accounts are copied there all the time. The on-call engineer confirms the outage, deploys the rest from code and switches the API over to us-east-1.

The target is to be back within 4 hours, and the last few claims and photos could be lost. Northbay still has to approve that. The call center takes claims until the portal is back. The full failover needs to be tested before go-live, and again before each peak season.

## Keeping the API behind CloudFront

API Gateway has its own public URL. Anyone who found it could call the API directly and skip WAF.

So CloudFront adds a secret header to every request, and a second WAF on the API blocks anything that doesn't have it. AWS WAF doesn't work with HTTP APIs, so this design uses a REST API. It costs more per call, but the estimate is under $100 extra in a CAT month.

## Security

Everything comes in through CloudFront, where AWS WAF stops any one address from flooding the site. Every API call needs a valid Cognito token, and policyholders can only see their own claims.

Each Lambda function has its own IAM role with only the permissions it needs. Data is encrypted in transit and at rest, and photo upload links expire after a few minutes. CloudTrail logs and the app's own audit log go to an S3 bucket with Object Lock, so the app team can't edit or delete them. Claim records and photos are kept for 7 years, as covered in [Data retention and protection](#data-retention-and-protection).

Next: [Comparison and analysis](part3-comparison.md)
