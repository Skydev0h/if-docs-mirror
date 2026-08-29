---
id: 39566008925329
title: "Setting up 2FA with Yubico Authenticator"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/39566008925329"
category_id: 5425505980817
category: "For Projects"
section_id: 12718465816593
section: "1. Getting Started"
created_at: "2025-10-01T09:19:36Z"
updated_at: "2025-10-01T09:43:23Z"
captured_at: "2026-07-13T16:23:26.501Z"
content_sha256: "c5b43d5ebff03dc88026878187e534bfd12bf102a1bdaee59008f3cdd1fa9731"
source_sha256: "36a38fe27d89eb96b90ad47698aa03e71b1131e36afb2d06c34c21a2c9ca5357"
draft: false
outdated: false
---

# Setting up 2FA with Yubico Authenticator

The purpose of this guide is to detail how you can use your Yubikey hardware key to generate 2FA authentication codes, using the Yubico Authenticator software. The main benefit is being able to leverage the security of Yubikey in vendors which don't support it. Importantly, it allows our Bugs dashboard users to use Yubikeys for 2FA.

## Steps to set up Yubico 2FA in Bugs

- Install the Yubico Authenticator (link: https://www.yubico.com/products/yubico-authenticator/\#h-download-yubico-authenticator) software. If you open the app without a Yubikey plugged-in, you will see something like this:

[Image]

- Insert your Yubikey. You might need to click around the app to see it update, but it will eventually display the settings of the hardware key you just connected:

[Image]

- Click in the "Accounts" tab. You should see a setup button on the right to "Add account":

[Image]

- Once you click on "Add account", you should see the typical way for setting up 2FA:

[Image]

- Login to the Bugs dashboard and go to the Settings tab:

[Image]

- Click on "Enable" next to "Two-Factor Authentication". You should see a QR code being displayed \(note: the QR code and code in the screenshot below are not secure\):

[Image]

- Go back to your Yubico Auth window and click on "Scan QR code". Make sure that the QR code on your Bugs dashboard is visible and not the QR code in this tutorial screenshot! Alternatively you can click "Add manually" and paste the provided code.

- Once the Yubico Auth account is created, paste the 2FA 6 digit code in the Bugs dashboard.

- You will see the 2FA backup codes being displayed in the Bugs dashboard. Make sure to copy them and store it in a secure location!
