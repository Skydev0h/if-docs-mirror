---
id: 18150883576977
title: "When a project updates their bug bounty program after you submit"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/18150883576977"
category_id: 5425506638353
category: "For Whitehats"
section_id: 18150894270225
section: "Bug Report Submitted"
created_at: "2023-08-29T22:45:48Z"
updated_at: "2026-03-19T21:02:51Z"
captured_at: "2026-09-01T15:20:01.767Z"
content_sha256: "42a1de8226abd9e61969b4d9cc3d1a05af4b55aad50c36195f53f78215ee7562"
source_sha256: "ea6396160ccf7f99ab010f0f2a36590ec4a19f98cbe53bbb07f904ba7e8cf940"
draft: false
outdated: false
---

# When a project updates their bug bounty program after you submit

### Summary

Bug Bounty Programs \(BBPs\) are not static. Projects often want to update all sorts of things in their bug bounty programs, such as reward bounty amount, payout method, KYC requirement, assets in scope, impacts in scope, arbitrary text on the BBP page, etc.

General Rule

The general rule is that any open bug reports should be reviewed within the parameters of the bug bounty program at the time of the report’s submission.

What happens if a BBP is updated while you still have an open bug report?
The rules that apply to your report are those that were active at the time of your report. You can use something like the Wayback Machine (link: https://archive.org/web/) or Google cache to retain a snapshot of the bug bounty program page at the time of your report’s submission.

When I started work on a bug report, the reward amount was $10,000. But when I submitted it, it had been updated to $15,000. Which amount will apply to my report?

Your reward will correspond to the amount at the time of submission \($15,000\). The same would apply if the amount at the time of submission was lower than the previous amount.

I submitted a bug report about a contract that is listed as an asset in scope. After my report was submitted, the project requested to remove the asset I targeted from the assets in scope of their BBP. Is my report still in scope?

Your report is still in scope, because the request came after your report.

I submitted a bug report that was accepted, but the project paid my reward in native tokens despite their BBP stating that payouts will be in ETH/USDC. Meanwhile, the project had decided internally to switch to native tokens. But this change has not been published to their BBP.

If this change hadn’t been requested before the time of your report submission, then the project is obligated to pay you according to the terms that were published.

If you do come across a situation where the payment token is not what you expected, request help from Immunefi in the bug report .
