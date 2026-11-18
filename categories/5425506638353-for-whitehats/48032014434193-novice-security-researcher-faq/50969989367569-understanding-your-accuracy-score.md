---
id: 50969989367569
title: "Understanding your accuracy score"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/50969989367569"
category_id: 5425506638353
category: "For Whitehats"
section_id: 48032014434193
section: "Novice Security Researcher FAQ"
created_at: "2026-09-17T06:18:13Z"
updated_at: "2026-09-17T06:24:27Z"
content_sha256: "80a39d2b30db95b08c12edecfe822038cdac3127e2b21cf512085f13f05cd81c"
source_sha256: "4da16a8a072bb76f292f6bdfd6b823585ce65bf637cd2627bf270b327d81851f"
draft: false
outdated: false
---

# Understanding your accuracy score

## Overview

Your accuracy is the number of valid reports divided by the number of \(valid + invalid\) reports. It's separate from your effectiveness score (link: https://immunefisupport.zendesk.com/hc/en-us/articles/27000006566417-How-the-Whitehat-Scoring-System-Works), which measures the impact and reward of your paid work, accuracy is only about how often you're right.

## Two scores, one per program type

You get a separate accuracy score for each program type: one for Bug Bounty Programs \(BBPs\) and one for Audit Competitions \(ACs\). A report only affects the score of the type it was submitted to: a BBP report never moves your AC accuracy, and the other way around.

[Image]

## How each outcome counts

Each report outcome does one of three things to your accuracy score:

-  Counts for you → improves your accuracy.

-  Counts against you → lowers it.

-  Neutral → no effect either way; the outcome isn't counted on either side.

Almost every rule is the same for both program types. This table shows how each report outcome is treated:

	Report outcome	BBP	Audit Competition

	Paid or confirmed	Counts for you

	Closed as invalid	Counts against you

	Duplicate of a invalid report	Counts against you

	Duplicate of valid \(paid or confirmed\) report	Neutral	Counts for you

	Duplicate of a report under evaluation	Neutral until evaluated

	Public known issue	Counts against you

	Duplicate of a public known issue	Counts against you

	Private known issue	Neutral

	Duplicate of a private known issue	Neutral

	Abandoned by the program / no fix, no pay / project left Immunefi	Neutral

	Abandoned by you \(the researcher\)	Counts against you

A duplicate of a paid or confirmed report on a BBP is neutral, no effect either way; on an Audit Competition it counts in your favour, because independently finding a real issue that someone else also found is still valid work in a competition.

## If you think a report was miscategorized

Your accuracy score is only as correct as the closure reason recorded on each report. If a project didn't follow the correct closure procedure, for example, an improper duplicate closure, or an improper known issue closure, then your report may be counting against your accuracy when it shouldn't. If you think that's happened, open a Zendesk support ticket so we can review the closure procedure and correct how it's recorded.

Use this only to flag a procedure mistake in how a report was closed. It is not a way to dispute a decision. Decision disputes are not handled through Zendesk. If you disagree with the decision itself \(its validity, severity, or whether it should have been closed\), that's a mediation. See How to request a mediation (link: https://immunefisupport.zendesk.com/hc/en-us/articles/4419492528913).

Note: reports closed before May 1st 2026 will not be re-categorized as these were processed before the feature was released.

## When you have no score yet: N/A, not 0%

A report is finished once it reaches Confirmed or Closed status. Until you have your first finished report on a program type, you have no accuracy score for that type. It shows as N/A, not 0%. These are not the same:

-  N/A means there's nothing to measure yet \(for example, a researcher who is new to Audit Competitions\).

-  0% means submissions were measured and none were valid.

## Related articles

- How the Whitehat Scoring System Works (link: https://immunefisupport.zendesk.com/hc/en-us/articles/27000006566417-How-the-Whitehat-Scoring-System-Works)

- Duplicate Reports (link: https://immunefisupport.zendesk.com/hc/en-us/articles/14493487499153-Duplicate-Reports)

- Report Closed for Known Issues (link: https://immunefisupport.zendesk.com/hc/en-us/articles/10644746170897-Report-Closed-for-Known-Issues)

- Bug Report Statuses (link: https://immunefisupport.zendesk.com/hc/en-us/articles/11891589152529)

- How to request a mediation (link: https://immunefisupport.zendesk.com/hc/en-us/articles/4419492528913)
