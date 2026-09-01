---
id: 47801415276689
title: "What is IronScore and how does it work?"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/47801415276689"
category_id: 47635119834001
category: "IronScore"
section_id: 47801409727761
section: "What is IronScore?"
created_at: "2026-06-16T15:28:20Z"
updated_at: "2026-06-16T15:39:11Z"
captured_at: "2026-09-01T15:20:01.767Z"
content_sha256: "f4280e06e55f4f57ebf3874115b3d2e738ed5d0c62a6bbd64ad6ede8c9f73032"
source_sha256: "86c4c66e829f1bd8fcd154ed7428d014db38fb1df6cbb985d32485b2f6003cce"
draft: false
outdated: false
---

# What is IronScore and how does it work?

IronScore is Immunefi's free security scoring system. It scores the security posture of crypto protocols on a log scale, ranks them on a public leaderboard, and scans any wallet to show how much of its value sits in weakly secured protocols. Wallet scans cover protocol positions only, not token holdings, for now.

## Checking a wallet

Go to http://ironscore.immunefi.com/, paste any wallet address or ENS name, and click Check Now. You get a wallet security grade based on the protocols your assets sit in, plus a position-by-position breakdown: each protocol's rating, active vulnerability exposure \(coming soon\), and recent hack history \(coming soon\).

[Image]

##

## How protocols are scored

Every protocol gets a Protocol Security Score from 0 to 100, computed from five dimensions:

- Discovery Coverage \(25%\): bug bounty status, researcher engagement, security review coverage

- Security Investment \(25%\): max bounty, vault balance, historical payouts

- Response Capability \(20%\): time to acknowledge, time to pay

- Track Record \(15%\): resolution rate, severity health, report quality, incident history

- Posture Freshness \(15%\): scope update recency, program lifecycle health, security standards

[Image]

Raw scores map to the 0-100 scale on a logarithmic curve. Early security investment is rewarded, and top scores get progressively harder to reach. Dimensions without sufficient data are excluded and their weight redistributed to dimensions that have data. Every score carries a confidence rating showing how many of the five dimensions had full data.

Tiers: Excellent, Good, Fair, Poor.

[Image]

The methodology is public. Every data point is verifiable and traceable to its source. Scores cannot be influenced by commercial relationships with Immunefi. Read the full methodology on any protocol page under Score Methodology.

##

## The leaderboard

Every scored protocol appears on the public IronScore leaderboard, ranked by security posture and updated continuously. Anyone can use it: users to compare protocols before depositing, protocol teams to benchmark against their category, and security researchers to find programs that invest in security and pay fast.

[Image]

##

## Coverage

At launch, IronScore covers protocols listed on Immunefi, where we have deep, verified security data. That's 200+ protocols today. Coverage will progressively expand to the broader ecosystem.

### Why is an asset "Unscored"?

Unscored means the protocol isn't yet covered by IronScore or we don't yet have sufficient verified data. It is not a negative rating. Coverage expands continuously.

### My protocol's score looks wrong

Scores update as new data lands. If you believe a specific data point is incorrect, contact \[ (link: https://forms.gle/HRoDJDjsv1a9XZkEA)disputes (link: https://forms.gle/HRoDJDjsv1a9XZkEA) channel\] (link: https://forms.gle/HRoDJDjsv1a9XZkEA) with the protocol name and the sub-signal in question. Every dispute is reviewed against source data.

### How do I improve my protocol's score?

Every dimension is actionable. Launch or upgrade a bug bounty program, raise your max bounty, keep your scope current, respond and pay fast.

IronScore provides an objective, transparent benchmark of your security program's operational health, derived directly from your protocol’s performance on Immunefi. A lower score serves as a diagnostic tool rather than a negative label; it pinpoints specific areas where your security operations - such as response times, researcher engagement, or program scope - have room to mature.

We view your IronScore dimension breakdown as a roadmap for operational excellence. Immunefi offers program optimization services specifically designed to help your team close these gaps. By refining your bounty architecture and enhancing your researcher response workflows, you not only improve your real-world security outcomes but naturally align your program with the metrics that drive a higher IronScore. We are available to conduct a deep-dive walkthrough of your specific dimension breakdown to help you build a plan for maturity.

For a walkthrough of your dimension breakdown, reach out through the channel you already have with us. For any protocol who doesn't have a channel, or who needs help and isn't sure where to go, contact us directly via support on Telegram at @ImmunefiSupportBot.

##

## Alerts \[Coming soon\]

Enter your email on any protocol or wallet page and we'll notify you the moment a protocol in your portfolio gets better, or worse.
