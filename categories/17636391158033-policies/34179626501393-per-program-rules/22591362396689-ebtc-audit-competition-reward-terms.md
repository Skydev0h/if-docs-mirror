---
id: 22591362396689
title: "eBTC Audit Competition Reward Terms"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/22591362396689"
category_id: 17636391158033
category: "Policies"
section_id: 34179626501393
section: "Per-Program Rules"
created_at: "2024-02-16T04:04:30Z"
updated_at: "2025-04-08T02:41:15Z"
captured_at: "2026-07-13T16:23:26.501Z"
content_sha256: "53ba38ade29c84bc6d5f7c101c849de1dea499bfcb80be44888e5fe8b556f8d4"
source_sha256: "3d6c660f1bcb821e7c6652983519496caaa818cf960b58f63dc2a519cf9acb8f"
draft: false
outdated: false
---

# eBTC Audit Competition Reward Terms

This document outlines how eBTC’s Audit Competition rewards will be distributed among whitehats.

# Whitehat Reward Pool Size

The reward pool will be fully distributed among whitehat participants. The size of the reward pool depends on the bugs found:

- If no High or Critical severity bugs are found the reward pool will be $50,000 USD

- If one or more High severity bugs are found the reward pool will be $100,000 USD

- If one or more Critical severity bugs are found the reward pool will be $200,000 USD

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

Whitehat points are earned based on the severity of each bug found, in a Sybil-resistant manner.

CriticalBugPoints = 36 \* \(0.9 ^ \(NumberOfSubmissions - 1\)\) / NumberOfSubmissions

HighBugPoints = 9 \* \(0.9 ^ \(NumberOfSubmissions - 1\)\) / NumberOfSubmissions

MediumBugPoints = 3 \* \(0.9 ^ \(NumberOfSubmissions - 1\)\) / NumberOfSubmissions

LowBugPoints = 1 \* \(0.9 ^ \(NumberOfSubmissions - 1\)\) / NumberOfSubmissions

For this Audit Competition, duplicates and private known issues are valid for a reward.

# Final Notes

If a bug found during the event requires an immediate fix then that bug will be considered a publicly known issue as soon as the fix is deployed. Future submissions of the same bug will be considered invalid.

Audit Competition reward distribution terms may change at Immunefi’s discretion because of the novelty of the event and to prevent abuse by not-so-whitehats.
