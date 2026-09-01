---
id: 25655313192721
title: "Fuel Attackathon Reward Terms"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/25655313192721"
category_id: 17636391158033
category: "Policies"
section_id: 34179626501393
section: "Per-Program Rules"
created_at: "2024-06-05T01:30:40Z"
updated_at: "2025-04-08T02:41:15Z"
captured_at: "2026-09-01T15:20:01.767Z"
content_sha256: "49ee15e264ccbdbea3a0c3e7c6aa176793d1940ee8d9a7e67537aa71f0947781"
source_sha256: "7ab0b76735318390ac23f7e8c92b4b31939ecc80f9fe1b7bd5771e913d4ba6f5"
draft: false
outdated: false
---

# Fuel Attackathon Reward Terms

# Reward Pool Size

Rewards are denominated in USD.

The reward pool size varies based on the severity of bugs found:

- If one or more Low severity bugs are found the reward pool will be $100,000 USD

- If one or more Medium severity bugs are found the reward pool will be $250,000 USD

- If one or more High severity bugs are found the reward pool will be $500,000 USD

- If 1 Critical severity bug is found the reward pool will be $800,000 USD

- If 2 Critical severity bugs are found the reward pool will be $900,000 USD

- If 3 or more Critical severity bugs are found the reward pool will be $1,000,000 USD

Private known issues will unlock higher reward pools according to their severity level without any downgrade. Public known issues are invalid as normal.

A further $300,000 USD is dedicated to Invite-Only programs on Fuel’s top 4 dApps which will run afterwards. All security researchers who find a single valid bug in the $1 million Fuel Attackathon will be invited to all subsequent Invite-Only programs.

# Reward Pool Distribution

Rewards will be distributed in USDC.

The rewards pool is partly distributed with the following formula, and partly at Immunefi’s discretion. The portion at Immunefi’s discretion is to reward high-quality whitehat contributions, such as valuable but technically invalid bug reports.

If 1 bug is found = 90% of the rewards pool may be distributed at Immunefi’s discretion.

If 2 bugs are found = 80% is

If 3 bugs are found = 70% is

If 4 bugs are found = 60% is

If 5 bugs are found = 50% is

If 6 bugs are found = 40% is

If 7 bugs are found = 30% is

If 8 bugs are found = 20% is

If 9 or more valid bugs are found = up to 10% or a maximum of $50k, whichever is lower.

The reason for keeping more of the rewards at Immunefi’s discretion based on the number of bugs found is so that Immunefi can distribute rewards in a way that appropriately compensates skilled whitehats for their work in case unusual situations arise.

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

# KYC Terms

Fuel Network will be requesting KYC information in order to pay for successful bug submissions to whitehats who earn $500 USD or more. The following information will be required:

- Full name

- Date of birth

- Proof of address \(either a redacted bank statement with address or a recent utility bill\)

- Copy of Passport or other Government issued ID

## Eligibility Criteria

Security researchers who wish to participate must adhere to the rules of engagement set forth in this program and cannot be:

- On OFACs SDN list

- From a restricted country or territory: North Korea, Iran, Cuba, Syria, certain regions of Ukraine \(Crimea, Donetsk and Luhansk\), West Bank and Gaza regions of Israel, Venezuela, Afghanistan

- Official contributor, both past or present

- Employees and/or individuals closely associated with the project

- Security auditors that directly or indirectly participated in the audit review, or who work fo the company which did the audit review

# FAQ

Q: Are duplicates rewarded?

A: Yes. Read the ‘Distribution Formula’ for details.

Q: Are POCs \(proof of concepts\) required?

A: Yes. Read our article on Web3 POC guidelines: https://immunefisupport.zendesk.com/hc/en-us/articles/18722863230353-Web3-PoC-guidelines (link: https://immunefisupport.zendesk.com/hc/en-us/articles/18722863230353-Web3-PoC-guidelines)

Q: Is the code in scope available before the contest has begun?

A: No. The exact definitions of what code is in scope will be made available at the contest start time. However Fuel’s code is generally available on their github (link: https://github.com/FuelLabs) to begin learning.

# Final Notes

- Whitehats may provide more info to upgrade the severity of their bug reports until the Attackathon ends.

- If a bug found during the event requires an immediate fix then that bug will be considered a publicly known issue as soon as the fix is deployed. Future submissions of the same bug will be considered invalid.

- Rewards will be distributed all at once after the Attackathon has ended. No rewards are distributed during the Attackathon.

- Attackathon reward distribution terms may change at Immunefi’s discretion to prevent unintended results and abuse by not-so-whitehats.
