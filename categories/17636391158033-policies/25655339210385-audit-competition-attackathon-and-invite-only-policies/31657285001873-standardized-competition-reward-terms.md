---
id: 31657285001873
title: "Standardized Competition Reward Terms"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/31657285001873"
category_id: 17636391158033
category: "Policies"
section_id: 25655339210385
section: "Audit Competition, Attackathon, and Invite-Only Policies"
created_at: "2025-01-10T08:35:56Z"
updated_at: "2026-11-24T16:21:58Z"
content_sha256: "09481ae0de8ec5f8fd3064971e3f7d41897fbfa1b55ffe93a1772db7f6c94dc7"
source_sha256: "c3c3f7b608ee5e3116977ad071ba78c3a36f952d3689a351c9526429eb2b731b"
draft: false
outdated: false
---

# Standardized Competition Reward Terms

# SR \(Security Researcher\) Rewards

The reward pool size will be listed on the program’s page.

If bugs and Insights are found, then the portion of the reward pool allocated to Insights is determined by how many unique bugs are found:

- 10+ unique bugs found = 3%

- 4 - 9 unique bugs found = 5%

- 1 - 3 unique bugs found = 7%

- \*Immunefi may reduce the portion of the reward pool allocated to Insights to prevent Insights from earning more than bugs.

If not a single bug is found \(Insights do not count as bugs\) the reward pool unlocked is distributed according to the ‘Insight Rewards Formula’ listed below.

Information about bug severities and Insight reports can be found in Immunefi's Severity Classification System (link: https://immunefisupport.zendesk.com/hc/en-us/articles/13333032674961-Severity-Classification-System).

# Bug Rewards Formula

SR rewards are based on the severity of bugs found, in a Sybil-resistant manner.

The chief finder of each bug earns 10% of that bug’s rewards. The chief finder is the first person who finds the bug.

LowBugPoints = 0.9 \* \(0.9 ^ \(NumberOfFinders - 1\)\) / NumberOfFinders
ChiefFinder\_LowBugBonus = 0.1 \* \(0.9 ^ \(NumberOfFinders - 1\)\)

MediumBugPoints = 2.7 \* \(0.9 ^ \(NumberOfFinders - 1\)\) / NumberOfFinders
ChiefFinder\_MediumBugBonus = 0.3 \* \(0.9 ^ \(NumberOfFinders - 1\)\)

HighBugPoints = 8.1 \* \(0.9 ^ \(NumberOfFinders - 1\)\) / NumberOfFinders
ChiefFinder\_HighBugBonus = 0.9 \* \(0.9 ^ \(NumberOfFinders - 1\)\)

CriticalBugPoints = 32.4 \* \(0.9 ^ \(NumberOfFinders - 1\)\) / NumberOfFinders
ChiefFinder\_CriticalBugBonus = 3.6 \* \(0.9 ^ \(NumberOfFinders - 1\)\)

A SR’s portion of the bug rewards is equivalent to their percentage of all bug points earned.

# Insight Rewards Formula

SR rewards are based on the category of Insight found.

Documentation Improvements = 1 points
Architectural Decentralization and Composability = 2 points
Code Optimizations and Enhancements = 3 points
Security Best Practices = 5 points

A SR’s portion of the Insight rewards is equivalent to their percentage of all Insight points earned.

Only the best report of a given Insight is rewarded. Duplicate reports of Insights are NOT rewarded.

Insights are NOT eligible for mediation or appeal. Begging for an Insight will receive a warning and repeated insight begging is a bannable offence.

# All Star Pool

The All Star pool is allocated exclusively for Immunefi All Stars and is up to 20% of the overall pool. All Stars can earn from the All Star pool in addition to earning from the primary reward pool.

The All Star Pool is only applicable to audit competitions and attackathons, not invite-only programs.

Eligibility

An All Star security researcher taking part in the competition is eligible for the All Star pool if they:

- finish in the top 33% of the competition leaderboard, and

- have at least one confirmed chief finding.

All Star Bonus

Each eligible All Star earns a bonus equal to twice what they earned from bugs in the competition's general pool, regardless of their All Star level. Insight rewards do not count toward the bonus.

Bug earnings for the bonus are calculated with the full All Star pool set aside.

If the bonuses of all eligible All Stars add up to more than the All Star pool, each bonus is reduced in the same proportion.

Any part of the All Star pool not paid as bonus returns to the overall pool and is distributed to all security researchers based on their points.

This keeps the extra reward in balance with the researcher's performance in the contest: the more value an All Star finds, the more they can earn from the All Star pool.

Consider a contest with an overall reward pool of $250,000 and an All Star pool of up to $50,000, with two eligible All Stars:

- All Star A earned $10,000 from bugs: bonus of $20,000.

- All Star B earned $4,000 from bugs: bonus of $8,000.

Total bonuses: $28,000. This is below the $50,000 limit, so both bonuses are paid in full and the remaining $22,000 returns to the overall pool.

If All Star A had earned $20,000 and All Star B $10,000, their bonuses \($40,000 and $20,000\) would add up to $60,000, above the $50,000 limit. Each bonus would then be reduced in the same proportion: All Star A would receive $33,333.33 and All Star B $16,666.67.

If no All Stars meet the requirements, the pool is folded back into the overall pool for everyone to earn from.

# Podium Pool

The Podium Pool is reserved for any security researchers who rank in the top three of an audit competition, with a slight bonus for All Star members.

The Podium Pool will make up 10% of the overall reward pool for each competition.

For example, if the overall pool is $250,000, the Podium Pool will be $25,000.

### Reward Distribution

Rewards from the Podium pool are split almost equally between 1st, 2nd, and 3rd place.

All Stars get marginally more if they place compared to non-All Stars, according to this formula:

- All Stars = 1.2 points

- Non-All StarsAll Stars = 1 point

For example:

- 2 All Star members and 1 non-All Star member place in the top 3

- Total Podium Points = 3.4

Payouts:

- A: \(1.2 / 3.4\) × $25,000 = $8,823.53

- B: \(1.0 / 3.4\) × $25,000 = $7,352.94

C: \(1.2 / 3.4\) × $25,000 = $8,823.53

All Star Pool is up to 20% of the maximum unlocked reward pool and Podium Pool is always 10%. The AC page will always contain the numbers calculated from the highest possible reward pool.

# Payment Terms

Rewards are distributed all at once after the competition has ended. No rewards are distributed during the competition.
