---
id: 24006220866065
title: "Hinkal Invite Only Program Reward Distribution Terms"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/24006220866065"
category_id: 17636391158033
category: "Policies"
section_id: 34179626501393
section: "Per-Program Rules"
created_at: "2024-04-08T09:08:43Z"
updated_at: "2025-04-08T02:41:15Z"
captured_at: "2026-09-01T15:20:01.767Z"
content_sha256: "5699cabac406d77b1ffbf7165d5593e97bce8d146214f7dc1288d0c188575384"
source_sha256: "8c3a004c5552b8382234a8b188e78681eceab50140518ab4ceb2f98a76a73eaf"
draft: false
outdated: false
---

# Hinkal Invite Only Program Reward Distribution Terms

# Whitehat Reward Terms

Hinkal Invite Only Program does not offer a reward pool for security researchers but provides guaranteed rewards and rewards per each valid bug report:

- $2,500 guaranteed reward per security researcher

- $2,500 USD for a Critical finding

- $1,500 USD for a High finding

# Distribution Formula:

The chief finder of a bug is the first person to prove the highest severity level of it. This mechanic exists to incentivize submitting bugs sooner without compromising on proving the bug’s impact.

For example, if two people submit the same bug demonstrating a severity of High, then whoever submitted it first would be the chief finder. But if one of those two people demonstrated a severity of Critical, then they’d be the chief finder even if they didn’t submit it first.

Rewards are split with 80% going to the chief finder and 20% being shared equally between all duplicates.

Note\* it does not matter if the duplicates were submitted as High, Medium, or Low, they’re still entitled to the same rewards.

Note\*\* it does not matter who proves the highest impact, only who proves the highest severity first. Meaning, that optimizing a bug to steal $101k from users when someone else already proved how it could steal $100k does not make a difference.

Note\*\*\* if a project fixes a bug mid-event, such as if a live Critical theft of funds bug is found and quickly fixed, then duplicates of the bug submitted after the fix is deployed will be considered invalid.

### Formula:

Bug\_A\_Rewards = Rewards according to the bug's greatest severity

Bug\_A\_ChiefFinderRewards = 80% \* \(Bug\_A\_Rewards\)

Bug\_A\_PerDuplicateRewards = 20% \* \(Bug\_A\_Rewards\) / NumberOfDuplicates

For example, if a $10k High severity bug is found by 5 people, the $10k worth of rewards for the bug is split among them like so: 80% \($8k\) goes to the chief-finder and 20% \($2k\) is split among the 4 duplicates, resulting in $500 for each duplicate-finder.

Per-unique-bug rewards for private known issues are rewarded at a 50% reduced rate.

# Final Notes

- Whitehats may provide more info to upgrade the severity of their bug reports until the Audit Competition ends.

- Rewards will be distributed all at once after the Audit Competition has ended. No rewards are distributed during the Audit Competition.

- Audit Competition reward distribution terms may change at Immunefi’s discretion to prevent unintended results and abuse by not-so-whitehats.
