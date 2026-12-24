# Business case

## Northbay Mutual and the claims portal

Northbay Mutual is a regional insurer writing policies in about 10 states across the Southeast, Gulf Coast and Midwest. Policyholders use its claims portal to report a loss, upload photos and documents, and check status. Adjusters work their claim queue from it. Every new claim is handed to the core claims system, a vendor platform that stays on-premises.

## The problem today

The portal runs in Northbay's own data center on a few physical servers, one large database and a shared file server for photos. A normal day is about 800 claims. After a catastrophe event, volume jumps 3-5x for a few days, and up to 20x for 1-2 weeks after a hurricane.

The claim count isn't what breaks it. Each claim carries 15-30 photos at 3-5 MB each, policyholders keep checking status, and all of it lands on one database. Uploads time out, people retry and the load gets worse. Policyholders call instead, the call center backs up, and adjusters can't put urgent claims first.

States set deadlines to acknowledge a claim (7 calendar days in Florida, 15 days in Texas), and at 20x volume staff can't keep up by hand. A bad claim experience right after a disaster is when people decide not to renew. Meanwhile the servers are sized for the worst surge week and sit mostly idle the rest of the year. One data center is also a single point of failure.

## What the business needs

- Scale for a 20x surge and back down after it
- Acknowledge every claim automatically, within 1 minute even at peak
- 99.9% monthly availability across at least 2 Availability Zones; a slow or offline core system never blocks new claims. Losing a whole Region is planned for separately in each design.
- No claim or photo lost once it's acknowledged
- Personal and financial data encrypted at rest and in transit, least-privilege access, and every user and admin action in a log the app team can't edit or delete
- A normal month costs a fraction of a surge month

Everything above is in place at cutover on June 1, except the full user audit log and cross-Region backups. Those come in Phase 2, in late Q4.

## Constraints

The core claims system stays in the Southeast data center, reached over a Site-to-Site VPN. The AWS Region is us-east-2 (Ohio). The team knows servers and SQL databases well and has less serverless experience. Claim records and photos are kept for 7 years after a claim closes. The compliance team needs to confirm the exact rule for each state. Cutover has to happen before hurricane season starts on June 1.

## How success is measured

At peak, no uploads fail because of load. On cost, leadership gets a clear monthly estimate for normal and surge months, and spend follows demand.

Next: [Traditional design](part1-traditional.md)
