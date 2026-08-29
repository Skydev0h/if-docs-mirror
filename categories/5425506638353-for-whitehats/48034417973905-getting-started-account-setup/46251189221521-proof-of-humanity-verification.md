---
id: 46251189221521
title: "Proof of Humanity Verification"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/46251189221521"
category_id: 5425506638353
category: "For Whitehats"
section_id: 48034417973905
section: "Getting Started - Account Setup"
created_at: "2026-04-30T16:38:21Z"
updated_at: "2026-07-10T03:25:58Z"
captured_at: "2026-07-13T16:23:26.501Z"
content_sha256: "a3b7317ad95740a69eb489decdd50e3ad2f2a65fdaf5989223896b2893d28d60"
source_sha256: "c3c2925fbbc022de47aeef36c1bb352c2c8379d2a91b44f9b78511b5ef381439"
draft: false
outdated: false
---

# Proof of Humanity Verification

Immunefi requires a one-time identity verification — proof you're a real, single person — before you can submit reports. Verification is permanent; you won't be asked again unless we specifically request it. You choose one of two methods:

-  Human Passport \(free\) — prove you're human by collecting Stamps from your web3 activity and accounts.

-  Skin in the Game \(paid\) — pay a one-time on-chain USDC fee instead of sharing any data.

Human Passport is a privacy-first identity verification method that works by assessing your web3 activity, social accounts, and other identity-tied credentials with no passport scan or NFC chip required.

## What is Human Passport?

Human Passport is a Proof of Personhood solution provided by human.tech (link: https://passport.human.tech/). It evaluates your identity by letting you collect Stamps verifiable credentials based on your on-chain activity, social accounts, and more.

Each Stamp contributes to your Unique Humanity Score. Immunefi requires a score of 25 or higher to complete identity verification.

Privacy by design:

- Human Passport does not store your name, email, IP address, or any personal identifiers.

- Verification data is processed privately and reduced to hashed signals only.

- Only minimal Stamp metadata is retained, following strict privacy-by-design principles.

## How to Verify with Human Passport

Follow these steps to complete your identity verification:

-  Go to Settings → Identity Verification → Human Passport

- Click "Connect your Passport" this opens app.passport.xyz (link: https://app.passport.xyz/) in a new tab

- On the Passport app, collect Stamps to build up your score

- Return to Immunefi and click "Verify my Passport score"

- If your score is 25 or higher, your identity is verified ✓

- If your score is below 25, you will see guidance on how to collect additional Stamps

## Building Your Score

Your Unique Humanity Score is the sum of points from your verified Stamps. Immunefi requires 25 points slightly above the standard threshold of 20 to ensure that users collect identity-tied Stamps \(such as email, Discord, and social accounts\) that allow us to detect duplicate accounts.

High-value Stamps to consider:

-  ETH Activity One-click verification based on your EVM transaction history across multiple networks \(up to ~22 pts\)

-  Government ID Verify your government ID via Holonym \(~16 pts\)

-  Discord Connect your Discord account \(~2.8 pts\)

-  Gmail / Google Connect your Google account

-  GitHub Prove commit activity on GitHub \(~6 pts\)

-  Biometrics 3D facial liveness detection via human.tech \(~6 pts\)

-  Phone Verification Verify your phone number \(~1.5 pts\)

For a full guide on reaching a score of 25, see: How to increase your Passport score (link: https://support.passport.human.tech/using-passport/scoring-20). Note that Immunefi requires 25 aim to collect Stamps beyond what is listed for the standard 20 threshold.

For help adding individual Stamps, see: Stamp verification guide (link: https://support.passport.human.tech/stamps/how-to-verify).

Skin in the Game \(pay to verify\)

- Prefer not to collect Stamps? Verify by paying a one-time on-chain USDC fee from a verified EVM wallet on Ethereum.

- It's instant — your account is verified the moment the payment confirms. No personal data is shared.

- The fee is not refundable.

- It's a first-class option you can choose at any time — and it's the path shown if your account is flagged as a possible duplicate \(see below\).

This option exists for researchers who fall outside every other verification path. If you're a qualified researcher and the standard methods haven't worked, Pay to Verify guarantees you can still participate.

## Frequently Asked Questions

### My score is too low. What should I do?

You need a score of 25 or higher. Visit app.passport.xyz (link: https://app.passport.xyz/) and collect additional Stamps. High-value options include ETH Activity, Government ID, and social account verifications such as Discord and Gmail. Once your score is 25+, return to Immunefi and click "Verify my Passport score"

### How long does verification take?

Verification typically takes a few seconds. During peak times, requests may be queued and take slightly longer.

### My score was passing but now shows as expired. What happened?

Stamps expire after approximately 90 days. To re-verify, revisit app.passport.xyz (link: https://app.passport.xyz/), refresh your Stamps, and then return to Immunefi and click "Verify my Passport score"

### A wallet shows “not eligible for verification”

That wallet address is already tied to a different account's Passport, so it can't verify yours. There's nothing to self-fix — contact support.

### I'm already verified with ZKPassport. Do I need to do this?

Usually no — your account stays verified. ZKPassport is a legacy method we've moved on from; the current methods are Human Passport and Skin in the Game. In some cases we ask researchers who verified under an older method \(and don't yet have a paid finding\) to re-verify — if you see that prompt, just complete one of the current methods.

### Why does Immunefi require 25 when Passport suggests 20?

We set the threshold at 25 to ensure users collect Stamps tied to their identity such as email, Discord, and social accounts rather than relying solely on EVM wallet activity. These identity-linked Stamps carry the signals we need to detect and prevent duplicate accounts. A score of 20 could be reached with wallet activity alone, which is not sufficient for our sybil detection requirements.
