---
id: 6941489883409
title: "Enabling Two-Factor Authentication and Trusted Devices"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/6941489883409"
category_id: 5425506638353
category: "For Whitehats"
section_id: 48034417973905
section: "Getting Started - Account Setup"
created_at: "2022-06-17T18:35:26Z"
updated_at: "2026-06-24T12:21:19Z"
captured_at: "2026-09-01T15:20:01.767Z"
content_sha256: "0170087ed1b4d863f90b30699da7525d12dff9289ec71559df4bd26e044a2184"
source_sha256: "074b14af06fb89665672dfc52327f40e0b9d2e72fdd7d20b70bf3c329574853e"
draft: false
outdated: false
---

# Enabling Two-Factor Authentication and Trusted Devices

Immunefi has previously only supported email and password based authentication to the platform. Only having password and email based authentication opens up users to security risks in the event that their email+password combination gets compromised.

To help protect your account from unauthorized access, the Immunefi platform now supports the usage of a second authentication factor using time-based one-time passwords \(TOTP\) from an authenticator app \(such as Google/Microsoft/Authy Authenticator\). Two-factor authentication \(2FA\) is not enabled by default. To enable 2FA for your account please follow these steps:

####  Step 1: Go to your Immunefi user settings and on the Two-factor authentication row click “Enable”

[Image: Two\_Factor\_1.png]

#### Step 2: Open \(or download\) your authenticator application and scan the QR code

On the next screen open your authenticator application \(e.g. Google Authenticator\) and scan the QR code displayed. Alternatively, if you cannot scan the QR code then enter the provided code manually into your authenticator application.

Once the QR code is captured, then your authenticator application will display a 6 digit code. Enter this into the window and click “Next”.

[Image: Two\_Factor\_2.png]

#### Step 3: Save your recovery codes

On the next screen take a moment to view and save your backup codes. You will need these codes if you ever lose your authenticator application.

Important: If you lose both your authenticator and back up codes then your account will be irrecoverable! Immunefi will not be able to assist with regaining access to your account.

[Image: Two\_Factor\_3.png]

#### Step 4: 2FA Enabled

Once you click “Enable 2FA” you’ve completed enabling two-factor authentication on your Immunefi account. You’ll need to use codes from your authenticator application when you login.

[Image: Two\_Factor\_4.png]

### Disabling Two-Factor Authentication \(2FA\) on your Immunefi account

You may want to temporarily disable two-factor authentication on your Immunefi account. Disabling two-factor authentication may need to occur if you want to switch to a new authentication application.

Step 1: Go to your user settings and click on Disable 2FA

Step 2: Under your user settings navigate to the Two-Factor Authentication row and click on “Disable 2FA”.

You will be prompted to re-enter an authentication code. Once successful, 2FA will be disabled.

### Trust this Device Feature

When you enable two-factor authentication for your account, you will be given the option to trust your device when you log on. You will also be able to add a trusted device in your account settings.

Trusting a device allows you to skip the 2FA check for 7 days.

[Image: Trust this device 2.png]

If you would like to remove trusted devices, you can go to your user settings and select ‘Revoke all my devices’ to remove all trusted devices from your account. Doing so will end all active sessions \(apart from the one you are using\) and require you to pass a 2FA check before you can log in again.

[Image: Trust this device 5.png]

If you want to know how many trusted devices are linked to your account, this information is visible in the user settings.
