---
id: 26610998104465
title: "Firedancer v0.1 Audit Competition Reward Terms"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/26610998104465"
category_id: 17636391158033
category: "Policies"
section_id: 34179626501393
section: "Per-Program Rules"
created_at: "2024-07-10T16:37:58Z"
updated_at: "2025-04-08T02:41:15Z"
captured_at: "2026-09-01T15:20:01.767Z"
content_sha256: "71d9b40e3b9ab248846c7e111baecce37098db349365444aa04d49521a6597b5"
source_sha256: "e6fbec034c45a226ab541fa7c45e25488e92107166003c2750b462f22eb84f9f"
draft: false
outdated: false
---

# Firedancer v0.1 Audit Competition Reward Terms

# Whitehat Reward Pool Size

Rewards are denominated in USD and will be distributed in a stablecoin.

The reward pool size varies based on the severity of bugs found:

- If no valid bugs are found, the reward pool will be $50,000 USD

- If no High or Critical severity bugs are found, the reward pool will be $250,000 USD

- If one or more High severity bugs are found, the reward pool will be $500,000 USD

- If 1 Critical severity bug is found, the reward pool will be $700,000 USD

- If 2 Critical severity bugs are found, the reward pool will be $800,000 USD

- If 3 or more Critical severity bugs are found, the reward pool will be $1,000,000 USD

Public and private known issues are invalid for this Audit Competition.

# Reward Pool Distribution

A $50,000 section of the reward pool is partly distributed at Immunefi’s discretion, even if 0 bugs are found. This portion is to reward high-quality whitehat contributions, such as valuable but technically invalid bug reports called Insights. More information about Insight reports can be found in this Help Center (link: https://immunefisupport.zendesk.com/hc/en-us/articles/13333032674961-Severity-Classification-System) article.

Immunefi intends to distribute rewards as soon as possible. The reason for keeping more of the rewards at Immunefi’s discretion is so that Immunefi can distribute rewards appropriately to compensate skilled whitehats for their work in case unusual situations arise.

## Distribution Formula:

A whitehat’s portion of the rewards pool is equivalent to their percentage of all whitehat points earned.

Whitehat\_A\_RewardsPoolPortion = \(Whitehat\_A\_Points / AllWhitehatsPoints\) \* \(RewardsPool\)

Whitehat points are earned based on the severity of each bug found in a Sybil-resistant manner. Bonus points are awarded to the chief finder of each bug.

The chief finder of a bug is the first person to prove the highest severity level of it. This mechanic exists to incentivize submitting bugs sooner without compromising on proving the bug’s impact.

For example, if two people submit the same bug demonstrating a severity of High, then whoever submitted it first would be the chief finder. But if one of those two people demonstrated a severity of Critical, they’d be the chief finder even if they didn’t submit it first.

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

- If a bug found during the event requires an immediate fix, it will be considered a publicly known issue as soon as the fix is deployed. Future submissions of the same bug will be considered invalid.

- Rewards will be distributed all at once after the Audit Competition has ended. No rewards are distributed during the Audit Competition.

- Audit Competition reward distribution terms may change at Immunefi’s discretion to prevent unintended results and abuse by not-so-whitehats.
