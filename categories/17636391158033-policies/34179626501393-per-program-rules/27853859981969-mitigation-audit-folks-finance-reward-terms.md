---
id: 27853859981969
title: "Mitigation Audit | Folks Finance Reward Terms"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/27853859981969"
category_id: 17636391158033
category: "Policies"
section_id: 34179626501393
section: "Per-Program Rules"
created_at: "2024-08-27T11:26:11Z"
updated_at: "2025-04-08T02:41:15Z"
captured_at: "2026-07-13T16:23:26.501Z"
content_sha256: "d7bd89cf0faa221c4c740ab3247c8721b1701b3b058a0e7ed0f603bc4b1d84c5"
source_sha256: "f48fff44819b7359799d77beb7ddaa267d58be11b5f240193a5b464bfd3d60c1"
draft: false
outdated: false
---

# Mitigation Audit | Folks Finance Reward Terms

# Whitehat Reward Pool Size

The reward pool is $25,000 USD and will be fully distributed among whitehat participants in the form of USDC.

# Reward Pool Distribution

The rewards pool is partly distributed with the following formula, and partly at Immunefi’s discretion. The main purpose of a Mitigation Audit is to reward vulnerabilities, exploiting the fixes of the original Audit Competition.

The portion of the reward pool is to reward high-quality whitehat contributions, such as valuable but technically invalid bug reports which are called Insights. More information about Insight reports can be found in this Help Center (link: https://immunefisupport.zendesk.com/hc/en-us/articles/13333032674961-Severity-Classification-System) article.

The reward pool size for Mitigation Audit | Folks Finance is $25,000 USD. If no bugs or only Insights are found, the reward pool will be - 10% of the largest reward pool \($2,500 USD\).

For this Audit, duplicates are valid for a reward.

## Distribution Formula:

A whitehat’s portion of the rewards pool is equivalent to their percentage of all whitehat points earned.

Whitehat\_A\_RewardsPoolPortion = \(Whitehat\_A\_Points / AllWhitehatsPoints\) \* \(RewardsPool\)

Whitehat points are earned based on the severity of each bug found, in a Sybil-resistant manner. Bonus points are awarded to the chief finder of each bug.

The chief finder of a bug is the first person to prove the highest severity level of it. This mechanic exists to incentivize submitting bugs sooner without compromising on proving the bug’s impact.

For example, if two people submit the same bug demonstrating a severity of High, then whoever submitted it first would be the chief finder. But if one of those two people demonstrated a severity of Critical, then they’d be the chief finder even if they didn’t submit it first.

CriticalBugPoints = 32.4 \* \(0.9 ^ \(NumberOfFinders - 1\)\) / NumberOfFinders

ChiefFinder\_CriticalBugBonus = 7.2 \* \(0.9 ^ \(NumberOfFinders - 1\)\)

HighBugPoints = 8.1 \* \(0.9 ^ \(NumberOfFinders - 1\)\) / NumberOfFinders

ChiefFinder\_HighBugBonus = 1.8 \* \(0.9 ^ \(NumberOfFinders - 1\)\)

MediumBugPoints = 2.7 \* \(0.9 ^ \(NumberOfFinders - 1\)\) / NumberOfFinders

ChiefFinder\_MediumBugBonus = 0.6 \* \(0.9 ^ \(NumberOfFinders - 1\)\)

LowBugPoints = 0.9 \* \(0.9 ^ \(NumberOfFinders - 1\)\) / NumberOfFinders

ChiefFinder\_LowBugBonus = 0.2 \* \(0.9 ^ \(NumberOfFinders - 1\)\)

# Final Notes

- Whitehats may provide more info to upgrade the severity of their bug reports until the Audit ends.

- If a bug found during the event requires an immediate fix then that bug will be considered a publicly known issue as soon as the fix is deployed. Future submissions of the same bug will be considered invalid.

- Rewards will be distributed all at once after the Audit has ended. No rewards are distributed during the Audit.

- Mitigation Audit reward distribution terms may change at Immunefi’s discretion to prevent unintended results and abuse by not-so-whitehats.
