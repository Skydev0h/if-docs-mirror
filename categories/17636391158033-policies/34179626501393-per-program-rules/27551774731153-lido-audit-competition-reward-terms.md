---
id: 27551774731153
title: "Lido Audit Competition Reward Terms"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/27551774731153"
category_id: 17636391158033
category: "Policies"
section_id: 34179626501393
section: "Per-Program Rules"
created_at: "2024-08-15T11:36:26Z"
updated_at: "2025-04-08T02:41:15Z"
captured_at: "2026-09-01T15:20:01.767Z"
content_sha256: "5de6c3d66154a8fdf2bd47dae78eb283c101f076ae336ea4bc22c52ef919821f"
source_sha256: "ad4f06b6f6880689b550f9166c48b51f3ef8770770c9bf69aa316c46659310d8"
draft: false
outdated: false
---

# Lido Audit Competition Reward Terms

# Whitehat Reward Pool

Rewards are denominated in USD and distributed in a stablecoin.

Rewards are distributed all at once after the contest has ended. No rewards are distributed during the contest.

The reward pool size is determined by the greatest condition met. If multiple conditions are met only the largest reward pool applies.

- If one or more Critical severity bugs are found the reward pool will be - $100,000 USD

- If one or more High severity bugs are found the reward pool will be - $75,000 USD

- If one or more Medium severity bugs is found the reward pool will be - $20,000 USD

More information about severities and Insight reports can be found in Immunefi's Severity Classification System (link: https://immunefisupport.zendesk.com/hc/en-us/articles/13333032674961-Severity-Classification-System).

Private known issues will unlock higher reward pools as though they were one severity level lower. For example, a Critical severity bug which was a private known issue would unlock the reward pool conditional on a High severity bug being found.

The severity level of private known issues remains unchanged and whitehats earn their portion of the reward pool and position on the leaderboard according to this unchanged severity level.

Public known issues are invalid as normal.

- If a bug found during the event requires an immediate fix then that bug will be considered a publicly known issue as soon as the fix is deployed. Future submissions of the same bug will be considered invalid.

# Reward Pool Distribution Formula

Whitehat rewards are earned based on the severity of each bug found, in a Sybil-resistant manner.

The chief finder of each bug earns bonus points \(worth 10% of that bug’s rewards\). The chief finder is the first person to prove the greatest severity level of the bug.

LowBugPoints = 0.9 \* \(0.9 ^ \(NumberOfFinders - 1\)\) / NumberOfFinders

ChiefFinder\_LowBugBonus = 0.1 \* \(0.9 ^ \(NumberOfFinders - 1\)\)

MediumBugPoints = 2.7 \* \(0.9 ^ \(NumberOfFinders - 1\)\) / NumberOfFinders

ChiefFinder\_MediumBugBonus = 0.3 \* \(0.9 ^ \(NumberOfFinders - 1\)\)

HighBugPoints = 8.1 \* \(0.9 ^ \(NumberOfFinders - 1\)\) / NumberOfFinders

ChiefFinder\_HighBugBonus = 0.9 \* \(0.9 ^ \(NumberOfFinders - 1\)\)

CriticalBugPoints = 32.4 \* \(0.9 ^ \(NumberOfFinders - 1\)\) / NumberOfFinders

ChiefFinder\_CriticalBugBonus = 3.6 \* \(0.9 ^ \(NumberOfFinders - 1\)\)

A whitehat’s portion of the reward pool is equivalent to their percentage of all whitehat points earned.

Whitehat\_A\_RewardPoolPortion = \(Whitehat\_A\_Points / AllWhitehatsPoints\) \* \(RewardPool\)

More information about severities and Insight reports can be found in Immunefi's Severity Classification System (link: https://immunefisupport.zendesk.com/hc/en-us/articles/13333032674961-Severity-Classification-System).

# Rewards for Insight Reports

If a Critical, High, or Medium severity bug is found then 10% of the reward pool is distributed to Insights. The remaining 90% is distributed according to the reward pool distribution formula.

If only Low severity bugs and/or Insights are found then the reward pool is distributed at Immunefi’s discretion.
