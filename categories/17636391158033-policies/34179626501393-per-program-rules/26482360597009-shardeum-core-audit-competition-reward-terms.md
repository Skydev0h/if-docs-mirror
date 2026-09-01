---
id: 26482360597009
title: "Shardeum | Core Audit Competition Reward Terms"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/26482360597009"
category_id: 17636391158033
category: "Policies"
section_id: 34179626501393
section: "Per-Program Rules"
created_at: "2024-07-05T18:47:15Z"
updated_at: "2025-04-08T02:41:15Z"
captured_at: "2026-09-01T15:20:01.767Z"
content_sha256: "59c5d2d2e6a1adb08358ef08ada534c165b5389fb7115f97ec1e48d197012aba"
source_sha256: "0074932f7fecf37f55fe985f11fec4db7c4eb04142c0a18a00f0762ea4be309f"
draft: false
outdated: false
---

# Shardeum | Core Audit Competition Reward Terms

# Whitehat Reward Pool Size

Rewards are denominated in USD and will be distributed in a stablecoin.

The reward pool size varies based on the severity of bugs found:

- If 0 bugs are found, 10% of the total reward pool or a maximum of $50k, whichever is lower, will be distributed to whitehats with Insight reports. More information about Insight reports can be found in this Help Center (link: https://immunefisupport.zendesk.com/hc/en-us/articles/13333032674961-Severity-Classification-System) article.

- If no High or Critical severity bugs are found the reward pool will be $250,000 USD

- If one or more High severity bugs are found the reward pool will be $300,000 USD

- If 1 Critical severity bug is found the reward pool will be $400,000 USD

- If 2 Critical severity bugs are found the reward pool will be $450,000 USD

- If 4 or more Critical severity bugs are found the reward pool will be $500,000 USD

Private known issues will unlock higher reward pools according to their severity level without any downgrade. For example, a Critical severity bug which was a private known issue would unlock the reward pool conditional on a Critical severity bug being found.

Public known issues are invalid as normal.

# Reward Pool Distribution

The rewards pool is partly distributed with the following formula, and partly at Immunefi’s discretion. The portion at Immunefi’s discretion is to reward high-quality whitehat contributions, such as valuable but technically invalid bug reports which are called Insights. More information about Insight reports can be found in this Help Center (link: https://immunefisupport.zendesk.com/hc/en-us/articles/13333032674961-Severity-Classification-System) article.

If 1 bug is found = 90% of the rewards pool may be distributed at Immunefi’s discretion.

If 2 bugs are found = 80% is

If 3 bugs are found = 70% is

If 4 bugs are found = 60% is

If 5 bugs are found = 50% is

If 6 bugs are found = 40% is

If 7 bugs are found = 30% is

If 8 bugs are found = 20% is

If 9 or more valid bugs are found = up to 10% or a maximum of $25k, whichever is lower.

As far as possible Immunefi intends to distribute rewards according to the following formula. The reason for keeping more of the rewards at Immunefi’s discretion based on the number of bugs found is so that Immunefi can distribute rewards in a way that appropriately compensates skilled whitehats for their work in case unusual situations arise.

## Distribution Formula:

A whitehat’s portion of the rewards pool is equivalent to their percentage of all whitehat points earned.

Whitehat\_A\_RewardsPoolPortion = \(Whitehat\_A\_Points / AllWhitehatsPoints\) \* \(RewardsPool\)

Whitehat points are earned based on the severity of each bug found, in a Sybil-resistant manner. Bonus points are awarded to the chief finder of each bug.

The chief finder of a bug is the first person to prove the highest severity level of it. This mechanic exists to incentivize submitting bugs sooner without compromising on proving the bug’s impact.

For example, if two people submit the same bug demonstrating a severity of High, then whoever submitted it first would be the chief finder. But if one of those two people demonstrated a severity of Critical, then they’d be the chief finder even if they didn’t submit it first.

CriticalBugPoints = 32.4 \* \(0.9 ^ \(NumberOfFinders - 1\)\) / NumberOfFinders

ChiefFinder\_CriticalBugBonus = 3.6 \* \(0.9 ^ \(NumberOfFinders - 1\)\)

HighBugPoints = 8.1 \* \(0.9 ^ \(NumberOfFinders - 1\)\) / NumberOfFinders

ChiefFinder\_HighBugBonus = 0.9 \* \(0.9 ^ \(NumberOfFinders - 1\)\)

MediumBugPoints = 2.7 \* \(0.9 ^ \(NumberOfFinders - 1\)\) / NumberOfFinders

ChiefFinder\_MediumBugBonus = 0.3 \* \(0.9 ^ \(NumberOfFinders - 1\)\)

LowBugPoints = 0.9 \* \(0.9 ^ \(NumberOfFinders - 1\)\) / NumberOfFinders

ChiefFinder\_LowBugBonus = 0.1 \* \(0.9 ^ \(NumberOfFinders - 1\)\)

# Final Notes

- Whitehats may provide more info to upgrade the severity of their bug reports until the Audit Competition ends.

- If a bug found during the event requires an immediate fix then that bug will be considered a publicly known issue as soon as the fix is deployed. Future submissions of the same bug will be considered invalid.

- Rewards will be distributed all at once after the Audit Competition has ended. No rewards are distributed during the Audit Competition.

- Audit Competition reward distribution terms may change at Immunefi’s discretion to prevent unintended results and abuse by not-so-whitehats.
