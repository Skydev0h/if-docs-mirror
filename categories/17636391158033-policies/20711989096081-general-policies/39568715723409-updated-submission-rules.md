---
id: 39568715723409
title: "Updated Submission Rules"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/39568715723409"
category_id: 17636391158033
category: "Policies"
section_id: 20711989096081
section: "General Policies"
created_at: "2025-10-01T10:23:12Z"
updated_at: "2026-11-20T04:36:09Z"
content_sha256: "435e9bb456bbf95ac6861c7a1699ee5226c7317124f24ac0b2c207460ad1b08c"
source_sha256: "5fbfffb19b1aa8c3a0168360e19e991b0d387d18683e0422dcee2ca3d6b7e808"
draft: false
outdated: false
---

# Updated Submission Rules

Starting October 1st. 2025, new anti-spam measures are going live to ensure report quality and to provide a better experience for good faith whitehats hunting on Immunefi's Audit Competitions and Bug Bounty Programs.

IMPORTANT: the measures we are introducing only affect new users or accounts without paid reports. If you already have at least one paid report, you are not affected.

# What's changing

Your submission limit depends on your level and when your account was created:

• Junior and above: 5 reports per 48 hours.
• Novice \(before 12 Jun 2026\): 1 report per 24 hours.
• Novice \(on/after 12 Jun 2026\): 3 starter submissions to begin with, then 1 report every 7 days.

Confirmed and paid reports never count and free their slot instantly, so quality findings are never penalized. A report closed as a duplicate of a confirmed/paid original is also forgiven. The window is rolling \(no daily reset\) and the limit is account-wide. “Submissions paused” is a separate, temporary state — you can still save drafts, and it lifts once your open reports resolve.

Exception — Unresponsive projects: If a project misses its response deadline \(SLA breach\), that report is no longer considered "open" for the purposes of this limit. You will be able to submit one additional report without waiting for the unresponsive project to act. The normal cycle then continues, but your next report still needs a resolution before you can submit again.

- After each closure or update to Paid, the system will analyse your report accuracy, and if it drops below a set threshold, you will need to connect your Discord account to continue submitting.

Duplicate detection

- We've strengthened our duplicate account detection system, reducing the attack surface from bad actors tenfold.

Note: Submitting a spam report and requesting mediation for that report will result in a permanent ban without appeal.

These changes are designed to dramatically reduce spam, so that good faith whitehats can succeed. By reducing noise, 1\) projects can focus their time on reviewing meaningful reports from good faith SRs, and 2\) Immunefi triagers can spend more time triaging and conducting in-depth mediations.

For users with 1 or more Paid reports submission rules remain the same: 5 reports per 48 hours

# Pay-to-submit programs

Pay-to-submit programs are not subject to the usual submission limits. If you've hit your limit, you can still submit to a pay-to-submit program by paying the fee.

- If your account is currently paused or rate limited, you can still submit to pay-to-submit programs.

- Each payment counts for one submission. You cannot reuse the same transaction across multiple drafts, mediations, or verifications.

### Pay to submit after too many invalid reports

Pay-to-submit isn't only something a project can require. A pay-to-submit fee can also apply to you, based on your own recent report quality. If several of your reports in a row are all closed as invalid, you'll be asked to pay a fee before you can submit your next report — instead of being banned outright. It's a way to keep hunting while putting some skin in the game once your recent submissions show you aren't finding valid bugs.

The fee depends on how many reports you've had closed as invalid in a row:

- 3 or more invalid reports in a row: $10 to submit your next report.

- 5 or more invalid reports in a row: $25 to submit your next report.

- 10 or more invalid reports in a row: submissions are paused for 30 days — a soft-ban reviewed once a month by our Hacker Success team.

As soon as one of your reports comes back valid, your streak resets and you go back to submitting for free under your normal limit.

If the report you paid this fee for is valid, you receive credits equal to the fee. See \[Credits (link: https://immunefisupport.zendesk.com/hc/en-us/articles/52584478338577)\].

What counts as “valid”? A report counts as valid if it is Confirmed, Paid, or a Duplicate of a valid submission. Only reports that are actually closed as invalid add to your streak. Reports still under review don't count until they're decided — so a slow project won't push you up a tier while your reports are still open. Duplicates are treated leniently for now and don't count against you, since you can't always know in advance that a bug is a duplicate.

This is based on your recent report quality, not your researcher level. Self-reports are never subject to this fee, and established top researchers are exempt.
