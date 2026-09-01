---
id: 44739484649233
title: "Hacker Pledging - Season 1 Bonus Rewards"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/44739484649233"
category_id: 43039162461201
category: "IMU Token"
section_id: 43039200740497
section: "Hacker Pledging"
created_at: "2026-03-13T13:22:00Z"
updated_at: "2026-06-06T09:31:51Z"
captured_at: "2026-09-01T15:20:01.767Z"
content_sha256: "f9b7bf8eecbb878af0f58918a6cefb2da6a1aa8b61ba71826449d6ae96051ec5"
source_sha256: "da4b51d7e9a7720af2896ecb9838e7b8871d94cf0542a9a6e1c1d817f2279cd9"
draft: false
outdated: false
---

# Hacker Pledging - Season 1 Bonus Rewards

## Overview

In addition to the standard Season 1 rewards distributed under the original Season 1 parameters (link: https://immunefisupport.zendesk.com/hc/en-us/articles/43039344955537-Hacker-Pledging-Season-1-Parameters), we distributed a bonus round of $IMU rewards using a simplified set of rules. These bonus rewards were paid out on March 12, 2025, alongside the standard rewards.

## Why Bonus Rewards?

Season 1 was the very first season of Hacker Pledging, a new mechanism for the crypto security ecosystem, where pledgers can pledge behind security researchers and both earn IMU when those security researchers find vulnerabilities. The bonus round is our way of recognizing the successful pledgers who showed up early, participated in something new, and helped shape Hacker Pledging from the start. The relaxed rules remove some of the scaling and threshold mechanics from the standard parameters, ensuring that pledgers who earned rewards are rewarded extra for being part of the journey and choosing the right security researchers to pledge behind.

## Bonus Reward Rules

### Budget

The full 1,500,000 IMU budget is available for distribution — there is no scaling based on a bounty target \(unlike the standard rules, which scale the budget by min\(1, totalBounties / $1,666,667\)\).

### Snapshot

A single snapshot of all pledge balances was taken at season end \(March 9, 2026, 14:00 UTC\). Balances were reconstructed from pledge events.

### Utilization

There is no pledging threshold. Any pledge amount results in 100% utilization, meaning the full allocation for each payment is unlocked with no partial reward penalty.

### Reward Calculation

- Each bounty payment receives a share of the 1,500,000 IMU budget proportional to its USD value relative to total bounties paid:

       payment\_reward = 1,500,000 × \(payment\_usd / total\_bounties\_usd\)

- For eligible SRs \(≥ 1,000 IMU pledged at snapshot\), the reward is split:

  -  70% to the security researcher

  -  30% split proportionally among pledgers based on their pledged balance at the snapshot

## Summary: Standard vs. Bonus Rules

 	  	Standard Rules 	Bonus Rules

 	Budget 	1,500,000 IMU × min\(1, totalBounties / $1,666,667\) 	Full 1,500,000 IMU \(no scaling\)

 	Backing threshold 	133,337 IMU \(utilization scales 0→100%\) 	0 \(any pledge = 100% utilization\)

 	Effective pledge 	Minimum balance held from report open → last payment 	Snapshot at season end \(Mar 9, 14:00 UTC\)

 	Eligibility 	Pledge must exist before report was opened 	SR must have ≥ 1,000 IMU total pledged at snapshot

 	Split 	70% SR / 30% Pledger 	70% SR / 30% Pledger

##
