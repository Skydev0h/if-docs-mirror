---
id: 22902062811281
title: "ZeroLend Audit Competition Reward Terms"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/22902062811281"
category_id: 17636391158033
category: "Policies"
section_id: 34179626501393
section: "Per-Program Rules"
created_at: "2024-02-27T04:59:23Z"
updated_at: "2025-04-08T02:41:15Z"
captured_at: "2026-07-13T16:23:26.501Z"
content_sha256: "e1dd910ee7e10545eea6f43edf0dcbb6a087f0f2789456e88dc16b5591d3abeb"
source_sha256: "c8034ef26fa618a9e0812e7c8021daa894c24c84f87ea272a05cb65d399f3933"
draft: false
outdated: false
---

# ZeroLend Audit Competition Reward Terms

This document outlines how ZeroLend’s Audit Competition rewards will be distributed among whitehats.

# Whitehat Reward Pool Size

The reward pool is $200,000 USD and will be fully distributed among whitehat participants in the form of USDC.

# Reward Pool Distribution

The rewards pool is partly distributed with the following formula, and partly at Immunefi’s discretion. The portion at Immunefi’s discretion is to reward high-quality whitehat contributions, such as exceptionally well written reports, the best report among duplicates, and valuable but technically invalid bug reports.

If 0 bugs are found = 100% of the rewards pool is distributed at Immunefi’s discretion.

If 1 bug is found = 80% is

If 2 bugs are found = 60% is

If 3 bugs are found = 40% is

If 4 bugs are found = 20% is

If 5 or more valid bugs are found = 10% is

The reason for keeping more of the rewards at Immunefi’s discretion based on the number of bugs found is so that Immunefi can distribute rewards in a way that appropriately compensates skilled participating whitehats for their efforts. And as a safety measure to prevent outcomes undesired by everyone unforeseen due to the novelty of the event.

## Distribution Formula

A whitehat’s portion of the rewards pool is equivalent to their percentage of all whitehat points earned.

Whitehat\_A\_BaseRewardsPoolPortion = \(Whitehat\_A\_Points / AllWhitehatsPoints\) \* \(BaseRewardsPool\)

Whitehat points are earned based on the severity of each bug found, in a Sybil-resistant manner. Bonus points are awarded to the chief finder of each bug.

The chief finder of a bug is the first person to prove the highest severity level of it. This mechanic exists to incentivize submitting bugs sooner without compromising on proving its impact.

For example, if two people submit the same bug demonstrating a severity of High, then whoever submitted it first would be the chief finder. But if one of those two people demonstrated a severity of Critical, then they’d be the chief finder even if they didn’t submit it first.

ChiefFinder\_CriticalBugBonus = 7.2

CriticalBugPoints = 28.8 \* \(0.9 ^ \(NumberOfSubmissions - 1\)\) / NumberOfSubmissions

ChiefFinder\_HighBugBonus = 1.8

HighBugPoints = 7.2 \* \(0.9 ^ \(NumberOfSubmissions - 1\)\) / NumberOfSubmissions

ChiefFinder\_MediumBugBonus = 0.6

MediumBugPoints = 2.4 \* \(0.9 ^ \(NumberOfSubmissions - 1\)\) / NumberOfSubmissions

ChiefFinder\_LowBugBonus = 0.2

LowBugPoints = 0.8 \* \(0.9 ^ \(NumberOfSubmissions - 1\)\) / NumberOfSubmissions

# Final Notes

If a bug found during the event requires an immediate fix then that bug will be considered a publicly known issue as soon as the fix is deployed. Future submissions of the same bug will be considered invalid.

Audit Competition reward distribution terms may change at Immunefi’s discretion because of the novelty of the event and to prevent abuse by not-so-whitehats.
