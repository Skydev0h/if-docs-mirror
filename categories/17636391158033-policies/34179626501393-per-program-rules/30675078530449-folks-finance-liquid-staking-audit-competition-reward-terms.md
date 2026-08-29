---
id: 30675078530449
title: "Folks Finance: Liquid Staking Audit Competition Reward Terms"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/30675078530449"
category_id: 17636391158033
category: "Policies"
section_id: 34179626501393
section: "Per-Program Rules"
created_at: "2024-12-05T11:09:17Z"
updated_at: "2025-04-08T02:41:15Z"
captured_at: "2026-07-13T16:23:26.501Z"
content_sha256: "f02efc80a69ad65c480ac36eebdfba35a5274eca5e0c22e3e39bb2890249713c"
source_sha256: "837a56b4373f46f825f36a81778d5a0387d21d8aab2e2a968e6c2bc4b181724e"
draft: false
outdated: false
---

# Folks Finance: Liquid Staking Audit Competition Reward Terms

# Security Researcher \(SR\) Reward Pool

Rewards are denominated in USD and distributed in USDC on Algorand.

Rewards are distributed all at once after the competition has ended. No rewards are distributed during the competition.

The reward pool is $30,000 USD and will be fully distributed among whitehat participants in the form of USDC on Algorand.

More information about severities and Insight reports can be found in Immunefi's Severity Classification System (link: https://immunefisupport.zendesk.com/hc/en-us/articles/13333032674961-Severity-Classification-System).

Public known issues are invalid as normal.

# Reward Pool Distribution Formula

SR rewards are earned based on the severity of each bug found, in a Sybil-resistant manner.

The chief finder of each bug earns bonus points \(worth 10% of that bug’s rewards\). The chief finder is the first person to prove the greatest severity level of the bug.

LowBugPoints = 0.9 \* \(0.9 ^ \(NumberOfFinders - 1\)\) / NumberOfFinders

ChiefFinder\_LowBugBonus = 0.1 \* \(0.9 ^ \(NumberOfFinders - 1\)\)

MediumBugPoints = 2.7 \* \(0.9 ^ \(NumberOfFinders - 1\)\) / NumberOfFinders

ChiefFinder\_MediumBugBonus = 0.3 \* \(0.9 ^ \(NumberOfFinders - 1\)\)

HighBugPoints = 8.1 \* \(0.9 ^ \(NumberOfFinders - 1\)\) / NumberOfFinders

ChiefFinder\_HighBugBonus = 0.9 \* \(0.9 ^ \(NumberOfFinders - 1\)\)

CriticalBugPoints = 32.4 \* \(0.9 ^ \(NumberOfFinders - 1\)\) / NumberOfFinders

ChiefFinder\_CriticalBugBonus = 3.6 \* \(0.9 ^ \(NumberOfFinders - 1\)\)

A SR’s portion of the reward pool is equivalent to their percentage of all points earned.

# Rewards for Insight Reports

If one or more Insights and at least one Critical, High, or Medium severity bug is found then the following percent of the reward pool is allocated to Insights:

- 1 - 3 unique bugs found = 10%

- 4 - 9 unique bugs found = 5%

- 10+ unique bugs found = 3%

It's not an option to select the Insight severity when submitting a report. The Immunefi or project team may designate the severity of ‘Insight’ when applicable.

Insights are not intended to earn more than valid bugs, so in such cases where this would occur the percent of the reward pool allocated to Insights may be reduced at Immunefi’s discretion. The remaining portion of the reward pool is distributed according to the reward pool distribution formula.

- If only Insights \[no valid bugs\] are found, then the reward that is unlocked is fully distributed among those Insights \[25% of the largest reward pool or $50k, whichever is lower\].

Duplicates of Insight reports are not eligible for a reward.

# Final Notes

- More information about severities and Insight reports can be found in Immunefi's Severity Classification System (link: https://immunefisupport.zendesk.com/hc/en-us/articles/13333032674961-Severity-Classification-System).

- SRs may provide more info to upgrade the severity of their bug reports until the Audit Competition ends.

- If a bug found during the event requires an immediate fix, it will be considered a publicly known issue as soon as the fix is deployed. Future submissions of the same bug will be considered invalid.

- Rewards will be distributed all at once after the Audit Competition has ended. No rewards are distributed during the Audit Competition.

- Audit Competition reward distribution terms may change at Immunefi’s discretion to prevent unintended results and abuse by not-so-SRs.
