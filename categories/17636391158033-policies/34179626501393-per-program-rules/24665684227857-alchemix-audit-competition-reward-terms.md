---
id: 24665684227857
title: "Alchemix Audit Competition Reward Terms"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/24665684227857"
category_id: 17636391158033
category: "Policies"
section_id: 34179626501393
section: "Per-Program Rules"
created_at: "2024-04-30T10:14:56Z"
updated_at: "2025-04-08T02:41:15Z"
captured_at: "2026-07-13T16:23:26.501Z"
content_sha256: "88ec500e86a78c9fb9eeca8e37ddce2b73e876814eb134d921e45d51ab599c96"
source_sha256: "2a606c638ad9324b7bbf9801a311936340e62c239d0d78d420eb0aff67776fda"
draft: false
outdated: false
---

# Alchemix Audit Competition Reward Terms

# Whitehat Reward Pool Size

Rewards are denominated in USD and will be distributed in a stablecoin.

The reward pool size varies based on the severity of bugs found:

- If no High or Critical severity bugs are found the reward pool will be $75,000 USD

- If one or more High severity bugs are found the reward pool will be $100,000 USD

- If one or more Critical severity bugs are found the reward pool will be $125,000 USD

Finding bugs which are private known issues will not unlock higher reward pools.

# Reward Pool Distribution

The rewards pool is partly distributed with the following formula, and partly at Immunefi’s discretion. The portion at Immunefi’s discretion is to reward high-quality whitehat contributions, such as exceptionally well-written reports, the best report among duplicates, and valuable but technically invalid bug reports.

If 0 bugs are found = 100% of the rewards pool is distributed at Immunefi’s discretion.

If 1 bug is found = 80% is

If 2 bugs are found = 60% is

If 3 bugs are found = 40% is

If 4 bugs are found = 20% is

If 5 or more valid bugs are found = 10% is

The reason for keeping more of the rewards at Immunefi’s discretion based on the number of bugs found is so that Immunefi can distribute rewards in a way that appropriately compensates skilled whitehats for their work, thereby ensuring maximum participation from skilled whitehats.

## Distribution Formula:

A whitehat’s portion of the rewards pool is equivalent to their percentage of all whitehat points earned.

Whitehat\_A\_BaseRewardsPoolPortion = \(Whitehat\_A\_Points / AllWhitehatsPoints\) \* \(BaseRewardsPool\)

Whitehat points are earned based on the severity of each bug found, in a Sybil-resistant manner. Bonus points are awarded to the chief finder of each bug.

The chief finder of a bug is the first person to prove the highest severity level of it. This mechanic exists to incentivize submitting bugs sooner without compromising on proving the bug’s impact.

For example, if two people submit the same bug demonstrating a severity of High, then whoever submitted it first would be the chief finder. But if one of those two people demonstrated a severity of Critical, then they’d be the chief finder even if they didn’t submit it first.

CriticalBugPoints = 28.8 \* \(0.9 ^ \(NumberOfFinders - 1\)\) / NumberOfFinders

ChiefFinder\_CriticalBugBonus = 7.2

HighBugPoints = 7.2 \* \(0.9 ^ \(NumberOfFinders - 1\)\) / NumberOfFinders

ChiefFinder\_HighBugBonus = 1.8

MediumBugPoints = 2.4 \* \(0.9 ^ \(NumberOfFinders - 1\)\) / NumberOfFinders

ChiefFinder\_MediumBugBonus = 0.6

LowBugPoints = 0.8 \* \(0.9 ^ \(NumberOfFinders - 1\)\) / NumberOfFinders

ChiefFinder\_LowBugBonus = 0.2

# Final Notes

- Whitehats may provide more info to upgrade the severity of their bug reports until the Audit Competition ends.

- If a bug found during the event requires an immediate fix then that bug will be considered a publicly known issue as soon as the fix is deployed. Future submissions of the same bug will be considered invalid.

- Rewards will be distributed all at once after the Audit Competition has ended. No rewards are distributed during the Audit Competition.

- Audit Competition reward distribution terms may change at Immunefi’s discretion to prevent unintended results and abuse by not-so-whitehats.
