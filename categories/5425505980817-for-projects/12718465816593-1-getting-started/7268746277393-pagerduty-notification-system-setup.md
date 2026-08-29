---
id: 7268746277393
title: "PagerDuty Notification System Setup"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/7268746277393"
category_id: 5425505980817
category: "For Projects"
section_id: 12718465816593
section: "1. Getting Started"
created_at: "2022-06-30T09:19:26Z"
updated_at: "2025-10-02T11:24:46Z"
captured_at: "2026-07-13T16:23:26.501Z"
content_sha256: "8de5ae817705185c5ace6fde142d0f4590a83f324d62a8940c1347559743132e"
source_sha256: "eb657974f73201d8b48896773cad8275be3ca00ba896b412bf6ed0075f6d0fe4"
draft: false
outdated: false
---

# PagerDuty Notification System Setup

Projects have the ability to add PagerDuty, which provides improved system alerts for High and Critical bug report submissions \(filtering will not include Low / Medium / None severity reports\). It also allows you to create custom rules for notifications.

You can set up PagerDuty by selecting the 'PagerDuty' tab in the Immunefi Dashboard settings. Your options will include the following:

- Setup guide button: The button links to relevant documentation for the connection and disconnection to PagerDuty.

-  API Key: Indicates whether or not the API Key is connected.

  - API Key Text Box: If you do not have your API Key connected, you can enter it here.

  - Send test notification: Once you have entered your API Key, click this button to validate it and to test the integration. You must run this test before you can save the API Key.

  - Save: Once the integration has been successfully tested, you can save the API Key by clicking this button.

[Image]

## How do I generate an API Key?

If you do not already have an API Key, you will need to generate one before you can set up PagerDuty integration with the Immunefi dashboard. This guide will assume that you have on-boarded with Immunefi, have a project on the website, and that you have signed up with an account on PagerDuty.

Note: The screenshots below reflect the PagerDuty UI as it is at the time of this guide’s publication. PagerDuty may change their UI at any time.

[Image: Pager\_Duty\_3.png]

Step 1: Set up your PagerDuty project for being alerted. Skip the next few steps if you already have a PagerDuty project. Click on ‘Services’ in the navigation menu to go to the services page. Then once there, click on ‘New Service’. You will see the page in the screenshot above. Give your name and description that describes your company or project. Click ‘next’.

[Image: PagerDuty4.png]

Step 2: Click ‘next’.

[Image: PagerDuty\_5.png]

Step 3: Click ‘next’.

[Image: PagerDuty\_6.png]

Step 4: Make sure to select ‘Events API V2’ from the list of integrations. Then click ‘Create service’.

[Image: PagerDuty\_7.png]

Step 5: You will see this page upon creating your new service. Copy the ‘Integration Key’ and save it to your notes. This is the API Key that you will use to configure PagerDuty integration with the Immunefi dashboard.

## How do I disconnect PagerDuty?

To remove your project’s connectivity between the Immunefi platform and PagerDuty, click the 'Disconnect PagerDuty' button. This will include a prompt to confirm the update before processing the change.

[Image: PagerDuty\_123.png]
