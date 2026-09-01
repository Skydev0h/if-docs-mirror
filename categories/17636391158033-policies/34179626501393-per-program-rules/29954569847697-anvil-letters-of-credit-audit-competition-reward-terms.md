---
id: 29954569847697
title: "Anvil: Letters Of Credit Audit Competition Reward Terms"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/29954569847697"
category_id: 17636391158033
category: "Policies"
section_id: 34179626501393
section: "Per-Program Rules"
created_at: "2024-11-11T10:05:46Z"
updated_at: "2025-04-08T02:41:15Z"
captured_at: "2026-09-01T15:20:01.767Z"
content_sha256: "13e87c28b2b2b8f74fb1c7c8dce32f4a28cb6514beba9673095be8e7c2386082"
source_sha256: "e4dbd0db32dfe5bf5d71c132fd902614e2148b6339867c172856f6ea4b9a07bc"
draft: false
outdated: false
---

# Anvil: Letters Of Credit Audit Competition Reward Terms

# Whitehat Reward Pool

Rewards are denominated in USD and distributed in a stablecoin.

Rewards are distributed all at once after the competition has ended. No rewards are distributed during the competition.

The reward pool is $30,000 USD and will be fully distributed among whitehat participants in the form of USDT.

This Audit Competition is running on mainnet. The following conditions apply:

- Anvil team will freeze the codebase during the duration of the Audit Competition

- Duplicates are rewarded

More information about severities and Insight reports can be found in Immunefi's Severity Classification System (link: https://immunefisupport.zendesk.com/hc/en-us/articles/13333032674961-Severity-Classification-System).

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

# Rewards for Insight Reports

If a Critical, High, or Medium severity bug is found then a percent of the reward pool is distributed to Insights:

- 1 - 4 unique bugs found = 10%

- 5 - 9 unique bugs found = 5%

- 10+ unique bugs found = 3%

Insights are not intended to earn more than valid bugs, so in such cases where this would occur the percent of the reward pool allocated to Insights may be reduced at Immunefi’s discretion. The remaining portion of the reward pool is distributed according to the reward pool distribution formula.

If only Low severity bugs and/or Insights are found then how the reward pool is distributed is at Immunefi’s discretion.

Duplicates of Insight reports are not eligible for a reward.

# Final Notes

- More information about severities and Insight reports can be found in Immunefi's Severity Classification System (link: https://immunefisupport.zendesk.com/hc/en-us/articles/13333032674961-Severity-Classification-System).

- Whitehats may provide more info to upgrade the severity of their bug reports until the Audit Competition ends.

- If a bug found during the event requires an immediate fix, it will be considered a publicly known issue as soon as the fix is deployed. Future submissions of the same bug will be considered invalid.

- Rewards will be distributed all at once after the Audit Competition has ended. No rewards are distributed during the Audit Competition.

- Audit Competition reward distribution terms may change at Immunefi’s discretion to prevent unintended results and abuse by not-so-whitehats.
