# Northbay Mutual claims portal on AWS

Architecture design for moving a regional insurer's claims portal to AWS.

![Option A: traditional design on EC2](diagrams/option-a-traditional.png)

## The problem

Northbay Mutual's claims portal runs on-premises in its own data center, on servers provisioned for peak load with one database. A normal day is around 800 claims. After a catastrophe event, like a hurricane, hail or wildfire, volume can jump 3-5x, and up to 20x after a major hurricane, which is when the site falls over. Photo uploads time out and every page slows down. The rest of the year, most of that capacity sits idle.

It needs to ride out catastrophe surges and survive losing an Availability Zone. Claim records have to be kept for 7 years, and the whole thing has to be live before hurricane season starts on June 1.

Full business case: [docs/business-case.md](docs/business-case.md)

## The designs

| | Approach | Status |
|---|---|---|
| Part 1 | Traditional: same app moved onto EC2 with Auto Scaling (replatform) | [Done](docs/part1-traditional.md) |
| Part 2 | Serverless version of the same portal on Lambda, API Gateway and DynamoDB. Ends with a cost comparison against Part 1. | In progress |

## Part 1: traditional design

I went with a replatform rather than a rebuild. Northbay's engineers already run servers and relational databases, and the June 1 deadline doesn't move. So the app goes over mostly as-is, and only the parts that break under a surge get changed.

### Key design decisions

- Web/app servers and background workers are in separate Auto Scaling groups. Claim traffic and the paperwork after it don't peak at the same time, so they shouldn't scale on the same signal. Hurricanes give days of warning, so both groups get scheduled scaling ahead of time. Hail and wildfire don't, so target tracking handles those as they happen.
- Photos go straight from the browser to S3 with a short-lived upload link (presigned URL). That alone fixes the upload timeouts.
- Sessions live in ElastiCache, so scaling in doesn't log anyone out.
- The core claims system stays on-prem. A worker sends each new claim to it over a Site-to-Site VPN, so if that system is down, claims wait in the queue and the portal keeps taking them.
- Status updates come back from the core claims system over the VPN into an SQS FIFO queue, which keeps each claim's updates in order. A worker writes them to RDS and the cache, so status checks never have to reach the on-prem system.
- While the servers scale out horizontally, the database scales up vertically. RDS Multi-AZ moves to a bigger instance in April, in the maintenance window before hail and hurricane season. Each resize causes a 1 to 2 minute failover, so it never happens during a surge.

One thing I'm still weighing: the design uses one NAT gateway per AZ. AWS also offers a regional NAT gateway that covers every AZ on its own, which would be simpler to run. The cost comparison in Part 2 will look at whether it's worth switching.

Full write-up: [docs/part1-traditional.md](docs/part1-traditional.md)

## Repo layout

```
docs/         write-ups for each part, plus the business case
docs/console/ console views of chosen settings
diagrams/     exported diagrams
```
