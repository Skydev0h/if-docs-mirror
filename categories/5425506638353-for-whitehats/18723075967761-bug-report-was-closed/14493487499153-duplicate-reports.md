---
id: 14493487499153
title: "Duplicate Reports"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/14493487499153"
category_id: 5425506638353
category: "For Whitehats"
section_id: 18723075967761
section: "Bug Report Was Closed"
created_at: "2023-04-12T19:15:59Z"
updated_at: "2026-11-29T00:42:28Z"
content_sha256: "8e8121e6e524912e1ca2954a9a3532ff7db66f56161ecf5ed3e0dfc12ed6c99f"
source_sha256: "5a125ce44658955bfbd28a7e369fe7f20f0814270a2843a1c8b903424b637813"
draft: false
outdated: false
---

# Duplicate Reports

A duplicate report is a report that showcases the same vulnerability as another report that has already been submitted to the project’s bug bounty program on the Immunefi platform.

The project's bounty goes to the first valid report \(earliest submission\). If you paid a submission fee on your duplicate and another researcher's original was paid \(or confirmed, in an audit competition\), you receive credits equal to the fee. See \[Credits (link: https://immunefisupport.zendesk.com/hc/en-us/articles/52584478338577)\].

When a duplicate report is submitted, the project is only required to pay out the first valid report \(earliest submission\). The duplicate report is not eligible for a reward and can be closed. This is true regardless of how much time has elapsed between the initial report and the duplicate.

For example: if Report 11894 and Report 12001 both detail the same re-entrancy vulnerability but Report 11894 was submitted first, then Report 12001 is a duplicate and is not eligible for reward.

## How does Immunefi determine if a report is a duplicate?

Sometimes, two different reports have a similar attack logic. This does not necessarily mean that the second report is a duplicate of the first.

In these situations, there are two questions that we ask to determine whether or not the second report is a duplicate:

### 1. Are the files/endpoints different in the two reports?

If the files/endpoints are different, then the reports represent two distinct issues and are not treated as duplicates.

Two smart contracts can have the same issue, but because they are in two different files, they are not the same.

### 2. Does fixing one report automatically fix the second?

If fixing the issue in the first report would not automatically fix the second, then they are distinct issues and are not treated as duplicates.

This is true even if both reports have the same endpoint. The fact that one fix would not address both reports indicates that the attack vectors are different and should therefore be treated as distinct.

However, if one fix would address the issue in both reports, then the second report is a duplicate and is not eligible for a reward.

### 3. Do duplicates affect my account?

No. Duplicate reports don't count toward your accuracy — accuracy reflects valid vs invalid reports only.

For your submission limit: a report closed as a duplicate of a confirmed or paid original is forgiven and doesn't use a slot; a duplicate of a still-open or rejected report does still count.

Credits: if you paid a fee on a duplicate of another researcher's valid original \(paid in a bug bounty, confirmed in an audit competition\), you receive credits equal to the fee.
