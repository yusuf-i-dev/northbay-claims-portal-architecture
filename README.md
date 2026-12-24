# Northbay Mutual claims portal on AWS

Architecture design for moving a regional insurer's claims portal to AWS.

![Option A: traditional design on EC2](diagrams/option-a-traditional.png)

## The problem

Northbay Mutual's claims portal runs on-premises in its own data center, on servers provisioned for peak load with one database. A normal day is around 800 claims. After a catastrophe event, like a hurricane, hail or wildfire, volume can jump 3-5x, and up to 20x after a major hurricane, which is when the site falls over. Photo uploads time out and every page slows down. The rest of the year, most of that capacity sits idle.

It needs to ride out catastrophe surges and survive losing an Availability Zone. Claim records have to be kept for 7 years, and the whole thing has to be live before hurricane season starts on June 1.

Full business case: [docs/business-case.md](docs/business-case.md)

## The designs

| Document | What it covers |
|---|---|
| [Traditional design](docs/part1-traditional.md) | Same app moved onto EC2 with Auto Scaling (replatform) |
| [Serverless design](docs/part2-serverless.md) | The same portal rebuilt on Lambda, API Gateway and DynamoDB |
| [Comparison and analysis](docs/part3-comparison.md) | How the two designs compare on performance, cost and running them, and which one I recommend |

## Traditional design

I went with a replatform rather than a rebuild. Northbay's engineers already run servers and relational databases, and the June 1 deadline doesn't move. So the app goes over mostly as-is, and only the parts that break under a surge get changed.

### Key design decisions

- Web/app servers and background workers are in separate Auto Scaling groups. Claim traffic and the paperwork after it don't peak at the same time, so they shouldn't scale on the same signal. Hurricanes give days of warning, so both groups get scheduled scaling ahead of time. Hail and wildfire don't, so target tracking handles those as they happen.
- Photos go straight from the browser to S3 with a short-lived upload link (presigned URL). That alone fixes the upload timeouts.
- Sessions live in ElastiCache, so scaling in doesn't log anyone out.
- The core claims system stays on-prem. A worker sends each new claim to it over a Site-to-Site VPN, so if that system is down, claims wait in the queue and the portal keeps taking them.
- Status updates come back from the core claims system over the VPN into an SQS FIFO queue, which keeps each claim's updates in order. A worker writes them to RDS and the cache, so status checks never have to reach the on-prem system.
- While the servers scale out horizontally, the database scales up vertically. RDS Multi-AZ moves to a bigger instance in April, in the maintenance window before hail and hurricane season. Each resize causes a 1 to 2 minute failover, so it never happens during a surge.

The design uses one NAT gateway per AZ. A regional NAT gateway costs the same with two AZs but is simpler to run, so it's a later switch for operations, not savings.

Full write-up: [docs/part1-traditional.md](docs/part1-traditional.md)

## Serverless design

![Option B: serverless design](diagrams/option-b-serverless.png)

The same portal rebuilt serverless, as the longer-term option once the team has serverless skills. There are no servers to size or patch, and the code only runs when someone is using the portal.

### Key design decisions

- CloudFront is the only front door to the web app and the API, with WAF on it. The web app sits in a private S3 bucket, and API calls go through CloudFront to a regional REST API on API Gateway that only accepts requests from CloudFront.
- Policyholders and adjusters sign in with Cognito. API Gateway checks the token before any code runs.
- Small single-purpose Lambda functions save claims to DynamoDB in on-demand mode, so there's no database to resize before peak season.
- Step Functions runs each claim's lifecycle. The coverage check happens after the claim is acknowledged, so a slow policy system never holds up a new claim.
- The hand-off to the core claims system goes through an SQS queue with a maximum concurrency set on the queue trigger. Lambda can scale far past what the on-prem system can take, so I capped it on purpose.
- Only the two functions that call on-prem run in a VPC, and they reach AWS services through VPC endpoints. No NAT gateways.

Full write-up: [docs/part2-serverless.md](docs/part2-serverless.md)

## Comparison and analysis

Serverless saves roughly $10,000 a year in running cost, since Northbay is quiet most of the year. That's small next to the cost of a rebuild. I'd replatform first to make June 1, then move to serverless one piece at a time. Photo processing and status checks would move first.

Full comparison: [docs/part3-comparison.md](docs/part3-comparison.md)

## Reliability and security

Where to find these in each design.

| Topic | Traditional | Serverless |
|---|---|---|
| Keeping claim records and photos for 7 years | [Data retention and protection](docs/part1-traditional.md#data-retention-and-protection) | [Data retention and protection](docs/part2-serverless.md#data-retention-and-protection) |
| Losing a whole Region | [If the Region goes down](docs/part1-traditional.md#if-the-region-goes-down) | [If the Region goes down](docs/part2-serverless.md#if-the-region-goes-down) |
| Blocking direct calls that skip CloudFront | [Keeping the load balancer behind CloudFront](docs/part1-traditional.md#keeping-the-load-balancer-behind-cloudfront-phase-2) | [Keeping the API behind CloudFront](docs/part2-serverless.md#keeping-the-api-behind-cloudfront) |

## Updates

- **Dec 24, 2026:** Added data retention, Region recovery and API protection. The serverless design moved from an HTTP API to a REST API, and its diagram now shows the recovery Region. The traditional diagram now shows Cognito sign-in.
- **Dec 11, 2026:** Added the serverless design and the comparison.
- **Dec 5, 2026:** Added the claim status update path and moved the database scale-up to April.

## Repo layout

```
docs/         write-ups for each design, the comparison and the business case
docs/console/ console views of chosen settings
docs/cost/    AWS Pricing Calculator estimates
diagrams/     exported diagrams
```
