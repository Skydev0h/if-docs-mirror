---
id: 51210536821649
title: "How to request a mediation (and what we review)"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/51210536821649"
category_id: 5425506638353
category: "For Whitehats"
section_id: 51202750023697
section: "Mediation"
created_at: "2026-09-24T07:28:11Z"
updated_at: "2026-10-01T21:33:57Z"
content_sha256: "948367c50192a63461b5133ea9ac2e467b10dde6778bede4f03a6537b58f3ad6"
source_sha256: "3c7e484917686f42f25136a55415671fbfe9d1763cf9d9ee5c2299a8207b9899"
draft: false
outdated: false
---

# How to request a mediation \(and what we review\)

## What a mediation is

Mediation is when Immunefi steps in as a neutral third party to review a decision on your report that you and the project couldn't resolve together, for example, a disagreement over severity, a closure you believe is wrong, a duplicate call, "no fix, no pay", or a project breaking the program rules. You start it with the "Mediation Request" button on the report.

[Image]

A mediation is always about the same finding that’s already in your report: the same vulnerability and the same exploit path. One report maps to one vulnerability + one exploit path, and the mediation settles the dispute on that single combination. It’s the place to dispute a decision on what you submitted \(its severity, closure, duplicate status, reward, or a rules issue\). It is not a place to change or add to the finding.

## What mediation isn't for

-  A slow or unresponsive project / an SLA breach. This is not handled through mediation. If a project has missed its SLA: Novice researchers → ask Mava; above Novice → open a Zendesk support ticket. See What to do when a project is not responding to your bug report (link: https://immunefisupport.zendesk.com/hc/en-us/articles/18327829115921-What-to-do-when-a-project-is-not-responding-to-your-bug-report).

-  Changing or expanding your finding, that's a new report \(see “Evidence that changes your finding” below\).

-  A decision that hasn't been made yet. Mediation reviews a decision, so there needs to be a decision to dispute.

## What we review: the Mediation Record

A mediation is decided based on the Mediation Record and eventually Request For Information \(RFI\) by the mediator. The Record has three blocks:

-  The Original Submission, your original report and its PoC.

-  The chat history, everything you and the project posted on the report before mediation began,

-  Your mediation request,  which decision you're disputing, related evidence, and why.

### Two Kinds of Evidence

Everything you add to a report after your original submission is one of two kinds. The difference matters, because the rules below treat them differently.

-  Evidence that backs up your finding. It proves or explains the bug you already reported: the same bug, exploited the same way. For example, a cleaner PoC script, extra logs, or a clearer step-by-step of the exploit you already described. Whether it clarifies what you wrote or adds fresh proof of it, it still belongs to the same finding.

-  Evidence that changes your finding. It shows something you didn’t report: a different way in \(a new attack vector\), a different thing that breaks \(a new impact\), or a different exploit path. In practice, this is a different bug.

A quick check: if a triager read your update, would they still call it the same finding, just clearer? Then it backs up your finding. Would they call it a different bug? Then it changes your finding, and it belongs in a new report.

### When can you still add evidence?

What you can still add to a report comes down to timing. Two cut-offs to remember:

1. When your report becomes final \(Paid or Closed\). Up to this point, you can add both kinds of evidence, including PoC updates that change the finding. Once the report is final, the outcome is settled: evidence that changes the finding no longer belongs to this report or its mediation. It goes in a new report.

2. When you request mediation. From this moment the Record is frozen. Nothing new enters, with one exception: if the mediator sends you a Request For Information \(RFI\), you can answer it with evidence that backs up your finding. Evidence that changes your finding is never accepted once mediation has started.

A report moves through one of two paths, Reported → Escalated → Confirmed → Paid \(the project accepts the bug and pays it\) or Reported → Escalated → Closed \(the report is rejected\). Here’s what you can add at each status, up until you request mediation:

	Report Status	Where the Report Stands	Backs Up the Finding	Changes the Finding

	Reported	Submitted, not yet reviewed	✅	✅

	Escalated	Triaged; the project hasn’t decided	✅	✅

	Confirmed	Project accepted the bug as valid \(before payout\)	✅	✅

	Paid	Accepted and paid out, final	✅	❌ New report

	Closed	Rejected, final	✅	❌ New report

✅ = accepted up until you request mediation. After that, the only thing that can enter is what a mediator asks you for in an RFI, and only if it backs up your finding.

###

### [Image: The Mediation Request form: choose the issue category and describe the problem.]

The Mediation Request form: choose the issue category and describe the problem.

###

### [Image: Before you submit, the confirmation step reminds you that the Record is about to be frozen.]

Before you submit, the confirmation step reminds you that the Record is about to be frozen.

###

### Why We Hold This Line

Each dispute maps cleanly to one finding, which keeps mediations fair and fast for everyone. It also protects your new finding: a new bug, attack vector, or impact deserves a full, fresh review on its own merits \(and its own reward\), not to be squeezed into a dispute about a different report. If you bring evidence that changes the finding into a mediation, the mediation will be closed and you should submit a new report with it.

## How the Process Works

After you request mediation:

-  Posting on the report is paused. While the mediation runs, you and the project can no longer post freely on the report. Don’t take the discussion off-platform, off-platform agreements aren’t valid until confirmed in the report thread by both parties. Keeping communication in the report gives you more ground during mediation.

-  The mediator may send you a Request For Information \(RFI\). This is your chance to back up what’s already in the Record. Answer it clearly and completely, and within the stated window \(currently 5 business days\). Use it to explain or prove what you already submitted, not to introduce a new finding.

- The mediator reviews the frozen Record \(plus your RFI answer\) and delivers the verdict.

-  If your RFI answer changes the finding, the mediator will decide the original dispute on the existing Record and ask you to open a new report for the new evidence.

[Image: While your mediation is in progress, the report shows a banner and the comment box is disabled.]

While your mediation is in progress, the report shows a banner and the comment box is disabled.

[Image: When the mediator sends an RFI, the question appears in the report thread and the comment box unlocks for one reply.]

When the mediator sends an RFI, the question appears in the report thread and the comment box unlocks for one reply.

[Image: Sending an RFI reply asks you to confirm, because the reply can’t be changed afterwards.]

Remember, the reply can’t be changed afterwards.

Takeaways:

-  Make your report and PoC as complete and clear as possible at the time of submission, and before you request mediation. You won’t be able to add to the finding afterwards, and a clear record makes for a quicker, more straightforward mediation.

-  Be clear and concise when a mediator asks for further information. It’s the only window left to add anything, and it only opens when they ask.

## Limits and timelines

-  Request limits and cooldowns. Mediation requests are rate-limited, mostly for researchers without a paid report \(Discord connection required, a cap on open requests, and cooldowns that grow with repeated unsuccessful requests\). Novice, Junior and Intermediate researchers also can't mediate reports that Immunefi reviewed and closed. See How many mediations can I request at a time? (link: https://immunefisupport.zendesk.com/hc/en-us/articles/21144764929425-How-many-mediations-can-I-request-at-a-time) and Updated Mediation Request Rules (link: https://immunefisupport.zendesk.com/hc/en-us/articles/40639330778001-Updated-Mediation-Request-Rules).

-  Paid mediation on some programs. A few programs require a mediation payment before Immunefi and the project engage with your request. If you're prompted to pay, that's expected on those programs.

- Mediation can only be requested once per report. Requesting mediation on a different report asking to look into a different one can result in a soft ban. Keeping mediation requests within their respective reports will ensure a focused and straightforward process for everyone involved.

## Before you request: A quick checklist

- Your report and PoC are complete. Once mediation starts the Record is frozen, and the only thing you can add is evidence that backs up your finding, and only when a mediator asks for it.

- You're disputing a decision on the report

- It's the same bug and the same exploit path you already submitted.

- If you’ve since found something that changes the finding → open a new report instead.

## A note on conduct

Lastly, keep your communication factual and professional throughout the mediation. Make your case with evidence and reasoning \(not emotion, pressure, or threats\). Aggressive, abusive, or threatening language toward the project or the Immunefi team can cost you the mediation and lead to restrictions on your account, up to a temporary or permanent ban from the platform.

## Related articles

- Mediation (link: https://immunefisupport.zendesk.com/hc/en-us/articles/16752656489873-Mediation)

- How &amp; When to Request Help or Mediation (link: https://immunefisupport.zendesk.com/hc/en-us/articles/4419492528913-How-When-to-Request-Help-or-Mediation)

- How many mediations can I request at a time? (link: https://immunefisupport.zendesk.com/hc/en-us/articles/21144764929425-How-many-mediations-can-I-request-at-a-time)

- Updated Mediation Request Rules (link: https://immunefisupport.zendesk.com/hc/en-us/articles/40639330778001-Updated-Mediation-Request-Rules)

- What to do when a project is not responding to your bug report (link: https://immunefisupport.zendesk.com/hc/en-us/articles/18327829115921-What-to-do-when-a-project-is-not-responding-to-your-bug-report)

- Duplicate Reports (link: https://immunefisupport.zendesk.com/hc/en-us/articles/14493487499153-Duplicate-Reports)
