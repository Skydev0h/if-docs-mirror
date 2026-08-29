---
id: 20215594250385
title: "DeGate’s Audit Competition Bug Bounty Reward Distribution Rules"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/20215594250385"
category_id: 17636391158033
category: "Policies"
section_id: 34179626501393
section: "Per-Program Rules"
created_at: "2023-11-17T07:47:23Z"
updated_at: "2025-04-08T02:41:46Z"
captured_at: "2026-07-13T16:23:26.501Z"
content_sha256: "dc97fb3d899c472db38499e5969a2e64ab465774bef84d06d0c3d97a1bb5a67a"
source_sha256: "04ad8dcd2fdfdd2a83cd6f56b575e49e7ab5a145fb280867dbb623b3fcf5e7bd"
draft: false
outdated: false
---

# DeGate’s Audit Competition Bug Bounty Reward Distribution Rules

To account for the novelty of this event, the reward distribution rules stated here are subject to change at Immunefi’s discretion, primarily in order to prevent abuse by not-so-whitehats.

This reward structure is primarily designed to reward participants for finding impactful bugs, including duplicates and private known issues, in a Sybil-resistant manner. Secondarily, it’s designed to give whitehats a more reliable financial reward for bughunting.

## Reward Distribution Terms

Rewards will be distributed all at once after the event has concluded and the final bug reports have been resolved.

Reward distribution per whitehat will be determined by Immunefi and distributed directly by the project

Attempts to abuse any reward policy will result in a ban and forfeiture of all that person's rewards.

## Duplicate &amp; Private Known Issue Validity Policy

For this event, duplicate bug reports which are in-scope for this event are considered valid. Rewards for a given bug are split with 80% going to the primary finder and the remaining 20% being equally split among all other finders \(Duplicates\). This is explained in depth below in the 'Criticals &amp; Highs Reward Pool' section.

Private known issues, meaning bugs known to the project but not publicly disclosed, which are in-scope for this event are also considered valid but are rewarded at a reduced rate of 25%.

## Baseline Reward Pool Distribution

The baseline reward pool is distributed among all participants. 80% is split among all valid report submissions based on the bug’s severity. 20% is distributed at Immunefi’s discretion to highly valuable reports, even if they’re technically invalid, and other significant contributions.

The entire baseline reward pool will be distributed even if no valid bugs are found.

A whitehat’s portion of the baseline reward pool is equivalent to their portion of all whitehat points earned.

Whitehat\_A Baseline Reward Pool Portion = \(Whitehat\_A Points / All\_Whitehats Points\) \* \(80% of Total Baseline Reward Pool\)

Whitehat points are earned based on the severity of each bug found, in a Sybil-resistant manner.

Critical Bug Points  = 9 \* \(0.9 ^ \(NumberOfSubmissions - 1\)\) / NumberOfSubmissions

High Bug Points  = 6 \* \(0.9 ^ \(NumberOfSubmissions - 1\)\) / NumberOfSubmissions

Medium Bug Points  = 2 \* \(0.9 ^ \(NumberOfSubmissions - 1\)\) / NumberOfSubmissions

Low Bug Points  = 1 \* \(0.9 ^ \(NumberOfSubmissions - 1\)\) / NumberOfSubmissions

Bug points for private known issues are reduced to 25% the standard.

## Criticals &amp; Highs Reward Pool

The Criticals reward pool is distributed among all valid Critical severity reports. This reward pool is split among all Critical bug submissions with 80% going to the primary finder and 20% going to all other finders \(Duplicates\) in a Sybil-resistant way.

Note, if the project fixes a bug mid-event, such as if a live Critical theft of funds bug is found and quickly fixed, then duplicates of the bug submitted after the fix will be considered invalid.

The primary finder is the first whitehat to demonstrate how the bug is Critical severity. All other finders \(Duplicates\) of a Critical severity bug receive an equal portion of rewards for it, regardless of whether they demonstrated how it could be Critical severity.

Note, the primary finder is not merely the first whitehat to submit the bug, but they must also sufficiently demonstrate the greatest severity of it. For example, if whitehat\_A submits a bug demonstrating a Medium severity impact and whitehat\_B then submits the same bug demonstrating a Critical severity impact, then whitehat\_B will be considered the primary finder, even if later on whitehat\_A also demonstrates how the bug may be Critical severity.

A whitehat’s portion of the Criticals reward pool is equivalent to their portion of all Critical reward pool points earned.

Whitehat\_A Critical Reward Pool Portion = \(Whitehat\_A Critical Pool Points / All\_Whitehats Critical Pool Points\) \* \(Total Critical Reward Pool\)

Whitehat Critical pool points are earned based on whether you are the primary finder and how many others found the same bug. Critical bugs found by only 1 person receive 1 Critical pool point.

Critical Bug Points  = 1 \* \(0.9 ^ \(NumberOfSubmissions - 2\)\)

The primary finder per Critical bug receives 80% of the Critical bug points from it, all other finders per Critical bug equally split the remaining 20%.

If no Critical severity bugs are found then this reward pool is not distributed.

Identical rules apply to the Highs reward pool.

These reward mechanics are still being tested. Please share your feedback on how to improve them in Immunefi's Discord (link: https://discord.com/invite/rpkPDR7pVV?utm\_source=immunefi)
