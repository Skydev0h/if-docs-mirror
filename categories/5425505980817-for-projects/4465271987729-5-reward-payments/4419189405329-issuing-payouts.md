---
id: 4419189405329
title: "Issuing Payouts"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/4419189405329"
category_id: 5425505980817
category: "For Projects"
section_id: 4465271987729
section: "5. Reward Payments"
created_at: "2022-01-31T18:12:06Z"
updated_at: "2026-05-05T22:48:01Z"
captured_at: "2026-07-13T16:23:26.501Z"
content_sha256: "34647a03b41857d81cf00aa77c3f7a59eee35c3c00434c39da26bcc52835f31f"
source_sha256: "d8081c4e00ddfcd85c9dc26783afa8b18e675937329c3fe428f22dbc52c5b557"
draft: false
outdated: false
---

# Issuing Payouts

For any bug report which you confirm as valid and update to a Confirmed state, you are required to issue a bounty reward to the whitehat according to the severity level.

Note: Before issuing a payout, you should align with the whitehat on the severity level and total reward amount. No payment should be sent until an agreement is reached. Please refer to your bug bounty program reward table as a reference point and ensure your offer aligns with the scope of your program at the time of submission. If the whitehat is banned before payment of a valid report, you do not need to provide a reward. However, you will still be required to pay the Immunefi fee.

#### Sending Bounty Reward Payouts

Payments are sent directly from projects to whitehats. The wallet address of the whitehat, shared at the time of submission of the bug report, will be displayed on the right side panel of the bug report itself.

Always confirm with the whitehat their wallet address before sending any payment. When advancing from Confirmed to Paid status using Quick Actions, a template will auto populate for you and prompt you to reconfirm the whitehat's wallet address.

You can read more about advancing a report to payment/resolution in our Quick Actions article (link: https://immunefisupport.zendesk.com/hc/en-us/articles/4415200028305-Quick-Actions).

#### Paying with Project Tokens

You can pay bug bounty rewards with your project tokens so long as they have launched and they meet our liquidity requirement.

To determine whether or not your project token meets our liquidity requirement, you must check the 30 day average of 24hr trading volumes on CoinGecko.

- If your bug bounty program’s maximum bounty is less than 5 times the 30 day average of 24hr trading volumes, then the token has sufficient liquidity and you may use it to pay the bug bounty reward.

- If the bug bounty program’s maximum bounty is greater than 5 times the 30 day average of 24hr trading volumes, then the you will need to pay in stablecoin or a more liquid asset.

#### Paying Without an EVM Wallet

If the payout wallet of the whitehat is not on an EVM chain, please see the next video and section below.

If you need to make a payout that’s not on the EVM chain, the best way to handle this is similar to a regular managed payment, but with provided instructions on how to get paid on your network or one that you’ve chosen.

We have provided template text below with added space for instructional sections about the wallet creation process. Overall, communicate as best you can with the whitehat to make this process run smoothly.

>

"Thank you for sending in your bug report.

Based on our reward table, a \[Submission\_Type\] submission with \[Submission\_Severity\] severity comes with a reward of \[Submission\_Reward\] to be paid in \[Currency\].

We sent the reward to the wallet you have provided, here is the tx id \[Transaction\_Address\]

\[Add additional information &amp; instructions on your non-EVM chain\]"
