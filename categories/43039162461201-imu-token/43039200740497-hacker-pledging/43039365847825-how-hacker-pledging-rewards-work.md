---
id: 43039365847825
title: "How Hacker Pledging Rewards Work"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/43039365847825"
category_id: 43039162461201
category: "IMU Token"
section_id: 43039200740497
section: "Hacker Pledging"
created_at: "2026-01-20T22:07:00Z"
updated_at: "2026-03-13T13:28:25Z"
captured_at: "2026-09-01T15:20:01.767Z"
content_sha256: "fdb79a850c31ba57e5e9e4985873581e84b3738664b91e882f9c36e34098025d"
source_sha256: "61673e7305c4fec331dd3f690a7aa8c5fef2b1b304e61bfba9531036c7965519"
draft: false
outdated: false
---

# How Hacker Pledging Rewards Work

Security Researchers \(SRs\) earn bounties for finding bugs. With Hacker Pledging, both SRs and pledgers who back SRs with IMU tokens can earn bonus rewards when those SRs receive bounties.

## Overview

Bonus rewards are calculated in five steps:

- Determine how much bonus is available for the season \(epoch\)

- Allocate that bonus to individual reports

- Adjust each report's bonus based on SR pledging

- Split the bonus between the SR and pledgers

- Divide the pledger pool among individual pledgers

## Step 1: Season Bonus

Each season has a budget \(maximum IMU available\) and a target \(USD goal for total bounties\).

- If total bounties meet or exceed the target, the full budget unlocks.

- If total bounties fall short, only a proportional amount unlocks.

Calculation:

Season Bonus = Budget × \(Total Bounties ÷ Target\), capped at 100%

Example:

- Budget: 1,000,000 IMU

- Target: $100,000

- Actual bounties paid: $50,000

- Season Bonus = 1,000,000 × \($50,000 ÷ $100,000\) = 500,000 IMU

## Step 2: Report Bonus

The season bonus is divided among all reports based on bounty size. Larger bounties earn a larger share.

Calculation:

Report Bonus \(Eligible\) = Season Bonus × \(Report Bounty ÷ Total Bounties\)

Example:

- Season bonus: 500,000 IMU

- This report's bounty: $10,000

- Total bounties in season: $50,000

- Report Bonus \(Eligible\) = 500,000 × \($10,000 ÷ $50,000\) = 100,000 IMU

## Step 3: Pledging Threshold

Not all eligible bonuses are paid in full. The actual bonus depends on how much IMU was pledged to the SR.

Each season sets a minimum pledging threshold — the amount of IMU required to unlock 100% of the bonus. The pledged amount used for this check is the SR's effective pledge total \(see Step 5 for how effective amounts work\).

Rules:

-  At or above threshold: The report receives 100% of its eligible bonus.

-  Below threshold: The bonus is reduced proportionally.

-  Above threshold: No additional bonus \(capped at 100%\).

Example:

Eligible report bonus: 1,000 IMU | Minimum pledging threshold: 10,000 IMU

 	IMU Pledged to SR 	Bonus Paid

 	10,000 IMU 	1,000 IMU \(100%\)

 	15,000 IMU 	1,000 IMU \(capped at 100%\)

 	5,000 IMU 	500 IMU \(50%\)

 	3,400 IMU 	340 IMU \(34%\)

 	0 IMU 	0 IMU

## Step 4: SR and Pledger Split

The final report bonus is split between the SR and their pledgers using a preset percentage defined by the season.

Example:

- SR share: 50%

- Pledger share: 50%

- Final report bonus: 10,000 IMU

- SR receives 5,000 IMU, pledger pool receives 5,000 IMU

## Step 5: Pledger Payouts

The pledger pool is divided among all pledgers based on their effective pledge amounts. Pledgers with larger effective pledges receive a larger share.

### Effective Pledge Amount

Your effective pledge amount is the minimum amount you had pledged to the SR at any point between the report's submission date and the report's payment date.

This means if you reduce your pledge while a report is open, your effective amount decreases to the lowest point. This prevents pledgers from temporarily backing an SR just to capture rewards and then withdrawing.

Calculation:

Your Payout = Pledger Pool × \(Your Effective Pledge ÷ Total Effective Pledges\)

Example:

- Pledger pool: 2,000 IMU

- Your effective pledge: 100,000 IMU

- Total effective pledges to this SR: 1,000,000 IMU

- Your Payout = 2,000 × \(100,000 ÷ 1,000,000\) = 200 IMU

## Questions?

See What is Hacker Pledging? (link: https://immunefisupport.zendesk.com/hc/en-us/articles/what-is-hacker-pledging) to learn how to pledge.
