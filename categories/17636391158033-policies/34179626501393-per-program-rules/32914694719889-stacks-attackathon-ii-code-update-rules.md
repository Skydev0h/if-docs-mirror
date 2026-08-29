---
id: 32914694719889
title: "Stacks Attackathon II: Code Update Rules"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/32914694719889"
category_id: 17636391158033
category: "Policies"
section_id: 34179626501393
section: "Per-Program Rules"
created_at: "2025-02-24T08:16:31Z"
updated_at: "2025-04-08T02:41:15Z"
captured_at: "2026-07-13T16:23:26.501Z"
content_sha256: "84544d645fd052afce842e450f25994b48b931734a0e694d4b6dc2c64b767d7a"
source_sha256: "515953ab907338f3e067a0385fc21cd8fc8ff249217bb0bf6c11e2bf4c5075f5"
draft: false
outdated: false
---

# Stacks Attackathon II: Code Update Rules

Stacks’ Attackathon includes deployed code with live TVL in scope and so the code cannot be frozen because they may need to make bug fixes to protect users.

To give security researchers \(SRs\) the best experience bughunting on Stacks the following rules apply.

-  Bug Fixes: Stacks may make bug fixes during the Attackathon.

-  Duplicates: If someone else submits the same bug before a bug fix is public then it’s in scope and valid. If they submit it after a bug fix is public then it’s out of scope and invalid.

-  Fix Bypasses: If a bug fix can be bypassed, then the bypass is considered a new, valid, and in scope bug.

-  Immediate Disclosure: Once a bug fix is made public Stacks will provide an explanation of the bug and proof of its resolution \(typically a pull request\).

Immunefi will list all bug fix information on the Stacks’ program page (link: https://immunefi.com/audit-competition/stacks-attackathon-2/) and notify SRs in the “stack-ii-attackathon” channel on Immunefi’s Discord.
