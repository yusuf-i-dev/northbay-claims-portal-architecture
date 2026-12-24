# Traditional design

## Background

Northbay Mutual is a regional insurer. Customers use the claims portal to file a claim, upload photos of the damage, check where the claim is and get email updates. A normal day is around 800 claims. After a catastrophe event, like a hurricane, hail or wildfire, volume can jump 3-5x, and up to 20x after a major hurricane.

Right now it runs on-premises in Northbay's own data center, as it always has, on servers provisioned for peak load with one database. When those surges hit, the uploads time out and the whole site slows down. The rest of the year, on a normal 800-claim day, those servers mostly sit idle.

I went with a replatform, not a rebuild. Same app, moved to AWS, with changes focused only on the surge-related issues. I took the team's existing skills and experience into account. Northbay's engineers already run servers and relational databases, so EC2 and RDS PostgreSQL build on what they know. With only a short window before hurricane season starts on June 1, this is the lowest-risk route to go live. The [serverless design](part2-serverless.md) rebuilds the same portal from scratch, and the [comparison](part3-comparison.md) weighs the two.

## Architecture overview

![Option A: traditional design on EC2](../diagrams/option-a-traditional.png)

Route 53 points the site at an Application Load Balancer, which spreads traffic across web/app servers in two Availability Zones. The pages and the business logic run on the same EC2 servers. It's one codebase, and both get busy at the same time. Keeping them together fits the replatform and avoids extra operational overhead, which the team doesn't need yet.

Anything slow, like claim PDFs and emails, goes on an SQS queue, and a separate worker tier picks it up. The workers are EC2 instances in their own Auto Scaling group, so they scale out on the queue backlog instead of on web traffic. That way a backlog never slows down the site. If a job fails a few times in a row, say a damaged photo that can't be turned into a PDF, SQS moves it to a dead-letter queue. It stops retrying forever, nothing gets lost, and a CloudWatch alarm notifies the team through SNS.

Photos go straight from the browser to S3 with a short-lived upload link (presigned URL), so the servers never carry them. Claims are stored in RDS PostgreSQL with a standby copy in the second AZ. Urgent claims sit at the top of each adjuster's queue. Policyholders and adjusters sign in with Cognito. Their sessions and recent claim status sit in ElastiCache. Coverage checks go over a Site-to-Site VPN to the policy administration system, which stays in Northbay's data center. Both VPN tunnels are set up, so one can go down without cutting the link. Once a claim is saved, a worker sends it to the core claims system over the same VPN. If that system is down, the job waits in the queue and the portal keeps taking claims.

Status changes come from the core claims system, where adjusters work the claim. Each update comes back over the VPN into a second queue, an SQS FIFO queue. The claim number is the message group, which keeps updates for the same claim in order. A worker writes the new status to RDS, then updates the cache. If there's a new status, the cache already has it before anyone even refreshes. Each cached status has a 5-minute TTL, so if a cache update ever gets missed, the next read pulls it from RDS.

SES sends the emails. CloudWatch handles metrics and alarms (with SNS sending the alerts), and CloudTrail records AWS activity.

The numbered arrows follow one claim all the way through, from the DNS lookup (1) to the handoff to the core claims system (12), and the status update that comes back from it (13).

## Scaling the database (vertical)

I weighed scaling the database out horizontally, with read replicas or sharding, but it adds complexity the team doesn't need for a first migration, and the cache already handles most of the reads. My approach was to scale up vertically instead. It starts on db.m7g.large (2 vCPU, 8 GB). For peak season (April to November, to cover hail and hurricane season together) it moves to xlarge (4 vCPU, 16 GB), and to 2xlarge if it still needs more.

During a vertical scale-up, there's a short failover (about 1 to 2 minutes) while the standby takes over. So it's done in the maintenance window before peak season, when traffic is low, not in the middle of a catastrophe event when claims are increasing rapidly. Storage autoscaling stays on so the disk can't fill up.

The rest of the design also keeps load off the database. Status checks, over a million a day at peak, are answered from the cache, photos live in S3, and slow work runs in the workers. If the biggest RDS size is ever not enough, Aurora is the next step.

## Scaling the servers (horizontal)

The servers are where a surge hits first. On a normal day, 2 web/app servers handle the load. After a catastrophe event, claims can come in at 20x that rate. Instead of paying for that peak all year, the servers scale out horizontally with Auto Scaling groups. There are two groups, both spread across the two AZs.

The web/app servers run at a minimum of 2 and a maximum of 10. The load balancer spreads requests across whatever servers are running, and a new server only starts getting traffic once it passes its health check. The group uses two target tracking policies. The main one tracks requests per server. The second tracks average CPU at 50%. If either one says more servers are needed, the group scales out. It only scales back in when both agree.

Worker scaling is based on the work waiting in the queue. The group runs at a minimum of 2 workers and a maximum of 20. Auto Scaling watches the backlog per worker (jobs in the queue ÷ workers running) and tries to keep it near 50. For example, with 500 jobs in the queue and 2 workers, that's 250 each, far above 50, so Auto Scaling adds workers until it's back near 50 each, which is about 10 workers. When the queue drains, it removes them again. That way, during peak load, jobs don't sit in the queue for long.

Target tracking is always on, so both groups scale out on their own whenever a metric goes above its target, including sudden events with no notice (hail, tornadoes, wildfire). Some catastrophes come with advance warning (hurricanes, major winter weather). For those, the on-call team raises the minimum on both groups before the event and lowers it after, so the servers are already running.

Sessions are kept in ElastiCache, so the servers are stateless. Any server can take any request, and nobody gets logged out when servers are added or removed. Sticky sessions aren't required.

## Trade-offs

**Performance.** Scaling up the database gives it more CPU and memory with no app changes. But every write still goes to one primary, and the largest instance size caps how far it can grow. Scaling out lets the web and worker tiers keep up with claim volume, though a new server takes a few minutes to start.

**Cost.** With horizontal scaling, Auto Scaling scales in to the minimum once the surge passes, and the extra cost goes with it. With vertical scaling, someone has to right-size the database after peak season, or Northbay keeps paying for the bigger size. The database, NAT gateways, VPN and the load balancer's base charge cost about the same on a quiet day as on a surge day.

**Complexity.** The database resize is one setting, but each resize causes a failover of about 1 to 2 minutes, up before peak and down after, so both happen in the maintenance window. The servers have to be stateless, and two groups mean two sets of scaling rules to watch. The upside is, apart from the pre-hurricane step, nobody has to touch them during a surge.

## Data retention and protection

Claim records stay in RDS and photos stay in S3 for 7 years after a claim closes.

- **Claim records.** Deletion protection is on. AWS Backup also keeps monthly backups in a locked vault for 7 years.
- **Photos.** S3 Object Lock is on in compliance mode, so photos can't be deleted until 7 years after the claim closes. Older photos move to cheaper storage.

## If the Region goes down

The business case only asks for surviving an Availability Zone. If all of us-east-2 goes down, the plan is backup and restore into us-east-1 (N. Virginia). Database backups, photos and user accounts are copied there, and the servers are rebuilt from code. The target is to be back within 4 hours with no more than 15 minutes of claims lost. Northbay still has to approve that.

These copies come in Phase 2. Until then, a Region outage means the portal is down until us-east-2 comes back, and claims go to the call center.

## Security

Only the load balancer is public. The servers, database and cache sit in private subnets, and each layer's security group only lets in the layer in front of it. Traffic is HTTPS at the load balancer and TLS from there to the servers, database and cache. RDS, ElastiCache and S3 are encrypted at rest. The servers use IAM roles instead of access keys, and the database password lives in Secrets Manager.

Upload links expire in a few minutes, only work for that claim's folder, and only accept photos and PDFs under a set size. CloudTrail logs go to an S3 bucket with Object Lock, so the app team can't change them. Claim records and photos are kept for 7 years, as covered in [Data retention and protection](#data-retention-and-protection).

A WAF, CloudFront, an app-level audit log and backup copies in a second Region ([If the Region goes down](#if-the-region-goes-down)) come in Phase 2, planned for late Q4, after hurricane season ends on November 30. I left them out of the first cutover to keep the June 1 date safe and so the front door doesn't change during peak claim volume.

### Keeping the load balancer behind CloudFront (Phase 2)

Once CloudFront goes in front, it adds a secret header to every request. A WAF rule on the load balancer blocks anything without that header, so nobody can skip CloudFront.

## Console views

The settings chosen above, as they appear in the AWS console.

![RDS storage autoscaling turned on, with a maximum storage threshold](console/rds-storage-autoscaling.png)

![ElastiCache node type cache.t4g.medium, 1 shard with 1 replica](console/cache-node-replicas.png)

![Web/app Auto Scaling group: minimum 2, maximum 10, target tracking on requests per server](console/asg-group-size-scaling.png)

![Target tracking policy on average CPU at 50%](console/asg-cpu-policy.png)

![Scheduled action that raises the minimum once a hurricane watch is issued](console/asg-scheduled-action.png)

![SQS FIFO queue for claim status updates from the core claims system](console/sqs-status-queue-fifo.png)

Next: [Serverless design](part2-serverless.md)
