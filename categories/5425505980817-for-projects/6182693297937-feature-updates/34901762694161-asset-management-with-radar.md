---
id: 34901762694161
title: "Asset Management with Radar"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/34901762694161"
category_id: 5425505980817
category: "For Projects"
section_id: 6182693297937
section: "Feature Updates"
created_at: "2025-05-02T15:50:58Z"
updated_at: "2025-05-02T15:51:27Z"
captured_at: "2026-07-13T16:23:26.501Z"
content_sha256: "9a1e069bcc6aa1482b7880a79e9c035e1f774a01ca78356175780179a7133b28"
source_sha256: "79255d6b952d65c57370c4e170608fa00b40892d598cdc28d8bf2f915204fa25"
draft: false
outdated: false
---

# Asset Management with Radar

Radar is a powerful new feature in Magnus that makes it easier for projects to manage and update their assets by automatically fetching information from your project's deployer address to find and recommend smart contract assets that are not yet part of any Bug Bounty Program or Audit Competition.

By using Radar within Magnus, projects can:

- Centralize asset management

- Seamlessly identify and add new assets to their BBP or AC

- Keep security programs updated with minimal manual effort

## How to Set Up Radar

To set up radar, have your project owner or admin go to the Asset Management section in Magnus and click ‘Start’ in the Welcome to Radar section at the top of the page. This will initiate the set up wizard.

[Image: radar 1.png]

In the set up wizard, you will be asked to provide your smart contract deployer’s address. Once you have done so, you will start receiving Radar notification when new assets are detected.

## How to Use Radar

Radar will notify the project owner or admin via email when new assets are detected. To access the asset recommendation, navigate to the Asset Management section in Magnus to view the list of recommended assets.

[Image: Radar 2.png]

For each recommended asset, your project owner or admin will be given the option to Accept or Reject the recommendation. Accepting the asset will advance you to the next step and prompt you to add it to a service. Rejecting the asset will dismiss the proposal and it will not be recommended again.

When you accept an asset, you will be asked to add the asset to an existing Bug Bounty Program, or to create an Audit Competition.

If you choose to update a BBP, an update form will open with the selected assets pre-filled. If the BBP contains no smart contract impacts, the system will prompt you to input those impacts before submission.

If you choose to create an Audit Competition, an AC creation form will open with the selected assets pre-filled. If the AC contains no smart contract impacts, the system will prompt you to input those impacts before submission.

Please note that radar is not integrated with AC Conversion processes. If a recommended asset appears while an AC conversion is in progress, you will receive a notification suggesting you finish the AC conversion first before processing new assets through a BBP update.
