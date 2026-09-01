---
id: 25846109980177
title: "Ionic IOP Reward Terms"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/25846109980177"
category_id: 17636391158033
category: "Policies"
section_id: 34179626501393
section: "Per-Program Rules"
created_at: "2024-06-11T17:15:04Z"
updated_at: "2025-04-08T02:41:15Z"
captured_at: "2026-09-01T15:20:01.767Z"
content_sha256: "f7bd7de3250f8e80343b4440ad40ec4b99bd6adfee7bcd643b6c762642402d1c"
source_sha256: "cf4667a27d815ab4e572fd434ede9976a87749095cb7109fc1db854a0873075e"
draft: false
outdated: false
---

# Ionic IOP Reward Terms

# Whitehat Reward Pool Size

Rewards are denominated in USD and will be distributed in a stablecoin.

Each participating whitehat will receive a guaranteed reward $2,000.

The reward pool size is $4,000 and will be fully distributed among whitehat participants in the form of USDC.

If no valid bugs are found then the reward pool will be distributed between whitehats or returned to the project at Immunefi’s discretion.

## Distribution Formula:

A whitehat’s portion of the rewards pool is equivalent to their percentage of all whitehat points earned.

Whitehat\_A\_RewardsPoolPortion = \(Whitehat\_A\_Points / AllWhitehatsPoints\) \* \(RewardsPool\)

Whitehat points are earned based on the severity of each bug found, in a Sybil-resistant manner. Bonus points are awarded to the chief finder of each bug.

The chief finder of a bug is the first person to prove the highest severity level of it. This mechanic exists to incentivize submitting bugs sooner without compromising on proving the bug’s impact.

For example, if two people submit the same bug demonstrating a severity of High, then whoever submitted it first would be the chief finder. But if one of those two people demonstrated a severity of Critical, then they’d be the chief finder even if they didn’t submit it first.

CriticalBugPoints = 28.8 \* \(0.9 ^ \(NumberOfFinders - 1\)\) / NumberOfFinders

ChiefFinder\_CriticalBugBonus = 7.2 \* \(0.9 ^ \(NumberOfFinders - 1\)\)

HighBugPoints = 7.2 \* \(0.9 ^ \(NumberOfFinders - 1\)\) / NumberOfFinders

ChiefFinder\_HighBugBonus = 1.8 \* \(0.9 ^ \(NumberOfFinders - 1\)\)

MediumBugPoints = 2.4 \* \(0.9 ^ \(NumberOfFinders - 1\)\) / NumberOfFinders

ChiefFinder\_MediumBugBonus = 0.6 \* \(0.9 ^ \(NumberOfFinders - 1\)\)

LowBugPoints = 0.8 \* \(0.9 ^ \(NumberOfFinders - 1\)\) / NumberOfFinders

ChiefFinder\_LowBugBonus = 0.2 \* \(0.9 ^ \(NumberOfFinders - 1\)\)

# Final Notes

- Whitehats may provide more info to upgrade the severity of their bug reports until the Audit Competition ends.

- If a bug found during the event requires an immediate fix then that bug will be considered a publicly known issue as soon as the fix is deployed. Future submissions of the same bug will be considered invalid.

- Rewards will be distributed all at once after the Audit Competition has ended. No rewards are distributed during the Audit Competition.

- Audit Competition reward distribution terms may change at Immunefi’s discretion to prevent unintended results and abuse by not-so-whitehats.
