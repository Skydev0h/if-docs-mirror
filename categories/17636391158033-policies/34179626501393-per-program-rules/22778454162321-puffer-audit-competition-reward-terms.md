---
id: 22778454162321
title: "Puffer Audit Competition Reward Terms"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/22778454162321"
category_id: 17636391158033
category: "Policies"
section_id: 34179626501393
section: "Per-Program Rules"
created_at: "2024-02-22T00:50:43Z"
updated_at: "2025-04-08T02:41:15Z"
captured_at: "2026-09-01T15:20:01.767Z"
content_sha256: "9f2d7d35ad9f1ae188c1f5db68eaa83346572526d47d99660cdcdb812843a9cc"
source_sha256: "5b5b44484a0772c98366ab569f0d1f0df93481ba1d2ed4207a96c14d80c3ae41"
draft: false
outdated: false
---

# Puffer Audit Competition Reward Terms

This document outlines how Puffer Finance Audit Competition rewards will be distributed among participating whitehats.

# Whitehat Reward Pool Size

There is a guaranteed reward pool of $50,000. This will be fully distributed among whitehat participants even if no valid bugs are found.

On top of this, there are additional rewards per unique bug found. These rewards are only split among those who find them:

- Additional Rewards per unique Critical bug: $200k

- Additional Rewards per unique High bug: $50k

- Additional Rewards per unique Medium bug: $2k

- Additional Rewards per unique Low bug: $1k

# Duplicate Reward Policy

Rewards from the $50k rewards pool are distributed evenly among all finders.

However, additional rewards per unique bug finding are split with 80% going to the chief-finder and 20% being shared equally among all duplicates.

The chief-finder is whoever proves the highest severity level of the bug first.

The severity of bug reports may be upgraded to a greater severity level than they were initially submitted as up until the end of the Audit Competition.

# Guaranteed Reward Pool Distribution

The guaranteed reward pool is partly distributed with the following formula, and partly at Immunefi’s discretion. The portion at Immunefi’s discretion is to reward high-quality whitehat contributions, such as exceptionally well written reports, the best report among duplicates, and valuable but technically invalid bug reports.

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

# Final Notes

If a bug found during the event requires an immediate fix then that bug will be considered a publicly known issue as soon as the fix is deployed. Future submissions of the same bug will be considered invalid.

Audit Competition reward distribution terms may change at Immunefi’s discretion because of the novelty of the event and to prevent abuse by not-so-whitehats.
