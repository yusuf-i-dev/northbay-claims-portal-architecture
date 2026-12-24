# Comparison and analysis

## Summary

Both designs meet the business case. Northbay's spiky traffic and long-term goals point to serverless, but it can't be built by June 1, and the team would need new skills to run it. So I'd replatform first to meet the deadline, then move to serverless one piece at a time.

## Side by side

| | Traditional (replatform) | Serverless |
|---|---|---|
| Time to go live | Weeks to months. Fits June 1. | A rebuild. Misses June 1. |
| Cost to build | Low. The app moves mostly as-is. | High. New code, plus time for the team to learn it. |
| Team fit | Servers and SQL, which they already know | The team has to learn Lambda and DynamoDB, and how to trace a claim across several services |
| Performance under load | Steady until busy. New servers take a few minutes to start, and the one database limits how far it can grow. | Scales in seconds. AWS account limits are the cap, and AWS raises them on request. |
| Responding to a spike | The team raises the minimum server count before a hurricane. Auto Scaling handles hail and wildfire. | Nothing to do. It scales on its own. |
| Running cost | Mostly fixed, paid 24/7 | Pay-per-use, low in quiet months |
| Cost predictability | Easy to forecast | Follows claim volume, harder to forecast |
| Releasing updates | Servers are replaced group by group | Each function is updated on its own. Releases are smaller, but there are more pieces. |
| Maintenance | Patching servers, and upgrading and resizing the database | No servers to patch. Each function's language version and permissions still need keeping up to date. |
| Troubleshooting | Problems are usually on one server or the database, with logs the team already knows | One claim passes through several services, so problems take longer to trace. Step Functions shows which step failed. |

Neither design gets around the on-prem core claims system. It can't scale, so both put a queue in front of it.

## Cost

In a CAT month the two cost about the same, around $8,000 for traditional and $7,000 for serverless. Most of that is sign-in (Cognito) and adjusters downloading photos. The rest of the year serverless is cheaper because nothing sits idle, which adds up to about $10,000 a year.

That saving alone won't pay for a rebuild. The bigger win is having no servers to run. Because the serverless bill moves with claim volume, I'd put budget alerts on it.

| | Traditional | Serverless |
|---|---|---|
| Normal month | about $1,550 to $1,800 | about $900 |
| CAT month | about $8,000 | about $7,000 |
| Year with one CAT month | about $26,500 | about $17,000 |

These are rough estimates. Prices are AWS's on-demand rates for us-east-2 (Ohio), last checked December 11, 2026, and rounded. A normal month is about 24,000 claims and 2.4 TB of new photos. A CAT month is about 240,000 claims and 24 TB.

These totals don't include the second Region, the second WAF, the higher price of a REST API or photo storage building up over 7 years. The biggest known extra is copying user accounts to a second Region, about $3,000 a year. Both designs would pay it, so the gap between them stays about the same.

Every line for a normal month is in the AWS Pricing Calculator:

- Traditional design (about $1,537): https://calculator.aws/#/estimate?id=910cffd8b4a299ddf5148d2d2e8e6120ec4f1b81
- Serverless design (about $904): https://calculator.aws/#/estimate?id=b3bcefb2276f5f8b212a686037295e50ed2823a8

<details>
<summary>Calculator estimates (screenshots)</summary>

![AWS Pricing Calculator estimate for the traditional design, normal month](cost/traditional-normal-month.png)

![AWS Pricing Calculator estimate for the serverless design, normal month](cost/serverless-normal-month.png)

</details>

## Which design fits which situation

| | Leans traditional when... | Leans serverless when... |
|---|---|---|
| Complexity | One working codebase that mainly needs to move | The work splits cleanly into events, like claim intake and photo processing |
| Traffic pattern | Steady and high | Spiky, with long quiet stretches |
| Team skills | The team runs servers and SQL today | The team has built event-driven apps before |
| Budget | Money to run it, not to rebuild it | Budget for a rebuild, and a goal of cutting idle cost |
| Compliance | Auditors already know the current controls | Controls can be designed in from the start |
| Long-term growth | Growth is predictable | Volume could grow a lot |

## Migration path

Once the replatform is live and stable, I'd move to serverless in stages. Photo processing and status checks go first, since they get hit hardest in a surge. Claim intake moves last, after the team has run serverless through one peak season.

Back to: [Serverless design](part2-serverless.md) · [README](../README.md)
