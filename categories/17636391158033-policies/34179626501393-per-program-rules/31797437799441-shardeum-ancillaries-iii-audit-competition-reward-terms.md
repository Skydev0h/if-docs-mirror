---
id: 31797437799441
title: "Shardeum Ancillaries III Audit Competition Reward Terms"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/31797437799441"
category_id: 17636391158033
category: "Policies"
section_id: 34179626501393
section: "Per-Program Rules"
created_at: "2025-01-15T09:33:08Z"
updated_at: "2025-04-08T02:41:15Z"
captured_at: "2026-07-13T16:23:26.501Z"
content_sha256: "19387f8d2e00ad4b6f41aa3c7013c99e28ffccc3d186821eadda4b7f24fa7306"
source_sha256: "c6a8a5ef126d99f65e1d79ccc884179eec8281acc9754d9d45793abbb3bb95ee"
draft: false
outdated: false
---

# Shardeum Ancillaries III Audit Competition Reward Terms

# Whitehat Reward Pool

Rewards are denominated in USD and distributed in a stablecoin.

Rewards are distributed all at once after the contest has ended. No rewards are distributed during the contest.

The reward pool size is determined by the greatest condition met. If multiple conditions are met only the largest reward pool applies.

Shardeum’s Boost

- If one or more Critical severity bugs are found, the reward pool will be 100% of the respective reward pool, $100,000 USD

- If one or more High severity bugs are found, the reward pool will be 75% of the respective reward pool, $75,000 USD

- If one or more Medium severity bugs are found, the reward pool will be 50% of the respective reward pool, $50,000 USD

- Otherwise, the reward pool will be 25% of the respective reward pool, $25,000 USD

More information about severities and Insight reports can be found in Immunefi's Severity Classification System (link: https://immunefisupport.zendesk.com/hc/en-us/articles/13333032674961-Severity-Classification-System).

Private known issues will unlock higher reward pools according to their severity level without any downgrade. For example, a Critical severity bug which was a private known issue would unlock the reward pool conditional on a Critical severity bug being found.

Public known issues are invalid as normal.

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

If one or more Insights and at least one Critical, High, or Medium severity bug is found then the following percent of the reward pool is allocated to Insights:

- 1 - 3 unique bugs found = 10%

- 4 - 9 unique bugs found = 5%

- 10+ unique bugs found = 3%

If only Insights \[no valid bugs\] are found, then the reward pool is distributed at Immunefi’s discretion.

It's not an option to select the Insight severity when submitting a report. The Immunefi or project team may designate the severity of ‘Insight’ when applicable.

Insights are not intended to earn more than valid bugs, so in such cases where this would occur the percent of the reward pool allocated to Insights may be reduced at Immunefi’s discretion. The remaining portion of the reward pool is distributed according to the reward pool distribution formula.

Duplicates of Insight reports are not eligible for a reward.

# Final Notes

- Whitehats may provide more info to upgrade the severity of their bug reports until the Boost ends.

- If a bug found during the event requires an immediate fix, it will be considered a publicly known issue as soon as the fix is deployed. Future submissions of the same bug will be considered invalid.

- Rewards will be distributed all at once after the Boost has ended. No rewards are distributed during the Boost.

- Boost reward distribution terms may change at Immunefi’s discretion to prevent unintended results and abuse by not-so-whitehats.
