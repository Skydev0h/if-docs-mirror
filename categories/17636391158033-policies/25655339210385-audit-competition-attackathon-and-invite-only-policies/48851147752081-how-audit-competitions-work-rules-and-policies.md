---
id: 48851147752081
title: "How Audit Competitions Work: Rules and Policies"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/48851147752081"
category_id: 17636391158033
category: "Policies"
section_id: 25655339210385
section: "Audit Competition, Attackathon, and Invite-Only Policies"
created_at: "2026-07-16T20:59:40Z"
updated_at: "2026-07-16T20:59:40Z"
captured_at: "2026-09-01T15:20:01.767Z"
content_sha256: "1b9204fb91a7a18c09c629dfad8611cf2f57b32c0a45233f7a96053f92576997"
source_sha256: "51b2942655a2c79f887e2fd34c862e1d97c75484455f56a8491fc1365b2d0834"
draft: false
outdated: false
---

# How Audit Competitions Work: Rules and Policies

Applies to Audit Competitions, Attackathons, and Invite-Only Programs

# Overview

This article explains the rules and policies that apply to all time-bound programs on Immunefi: Audit Competitions, Attackathons, and Invite-Only Programs \(IOPs\). In this article, 'competition' refers to all three unless stated otherwise.

Rules apply in the following order of precedence:

-  The competition's program page, including its reward terms, scope, and any code update rules. The program page always wins when it defines a specific rule.

-  This article, which defines the default rules for all competitions.

- The Immunefi Severity Classification System (link: https://immunefisupport.zendesk.com/hc/en-us/articles/13333032674961-Severity-Classification-System) and the general policies linked throughout this article.

Bug bounty program policies do not automatically apply to competitions. Where a bug bounty policy carries over, this article says so explicitly.

Competition terms may change at Immunefi's discretion to prevent abuse and unintended results.

# Competition Lifecycle

Competitions run through the following stages: Scoping, Marketing, Competition Live, Evaluation, Disputes, and Rewards Distribution. Projects can read about their side of the process in the Audit Competition Overview For Projects (link: https://immunefisupport.zendesk.com/hc/en-us/articles/30128446397713-Audit-Competition-Overview-For-Projects).

-  \[2-4 weeks\] Competition Live. Submissions are open. Immunefi's AI Triage Agent automatically reviews every report and escalates relevant reports in real time. A submission fee, set and managed by Immunefi, is required for each report. The fee is shown at submission time.

-  \[2 weeks\] Evaluation. After the live period ends, Immunefi reviews all submissions to determine chief findings and duplicates and to finalize severities.

-  \[48hours + 2-3 weeks\] Disputes. A dispute period follows evaluation, during which you can appeal decisions. Immunefi announces a final deadline of 48 hours for the last disputes. When the window closes, results are final.

-  \[1-2 weeks\] Rewards Distribution. Rewards are calculated from the final results and distributed all at once after the competition has ended. No rewards are distributed during the competition.

Timeline may change depending on codebase size, complexity or specific needs.

At the end of the process all reports are frozen: severities and statuses can no longer change, although comments remain possible. See Frozen Time-Bound Program Reports (link: https://immunefisupport.zendesk.com/hc/en-us/articles/25712951815569-Frozen-Time-Bound-Program-Reports).

# Submissions and Proof of Concept

- Each competition requires either runnable PoCs or step-by-step explanations. The required mode is decided before launch and stated on the competition page. For unclear reports or to resolve disputes, Immunefi may still require a runnable PoC. See Step-by-step POCs for Audit Competitions (link: https://immunefisupport.zendesk.com/hc/en-us/articles/33260632501777-Step-by-step-POCs-for-Audit-Competitions) and the Web3 PoC guidelines (link: https://immunefisupport.zendesk.com/hc/en-us/articles/18722863230353-Web3-PoC-guidelines).

- Web2 assets follow the standard Web2 PoC Guidelines and Rules (link: https://immunefisupport.zendesk.com/hc/en-us/articles/9946217628561-Proof-of-Concept-PoC-Guidelines-and-Rules) without modification.

-  Never test on public testnets or mainnet. Use local devnets or private forks. Executing a DoS attack to prove a vulnerability without explicit project permission is prohibited. Violating either rule may result in an immediate and permanent ban.

- Submit one finding per report and one Insight per report. Batched Insights may be rewarded as though they were a single Insight.

- Platform anti-spam limits apply to competition submissions. See Updated Submission Rules (link: https://immunefisupport.zendesk.com/hc/en-us/articles/39568715723409-Updated-Submission-Rules).

# Scope, Validity, and Known Issues

- Only the assets and impacts listed on the program page are in scope. Unless the program declares a live-code regime \(see Code Update Regimes below\), the competition is scoped to a specific commit hash frozen before the start date, and no public code updates are made until the competition ends.

-  Public known issues are invalid. This includes issues listed on the program page or in a published known issue list, and issues publicly disclosed before the competition starts.

-  Private known issues \(issues known to the project but not publicly disclosed\) are treated as stated on the program page. If the project claims a report is a private known issue, the burden of proof is on the project, with a clearly dated internal record that states the vulnerability and its impact.

-  Mid-competition fixes. If a bug found during the competition requires an immediate fix, the bug is considered a publicly known issue as soon as the fix is deployed. Submissions of the same bug after the fix is public are invalid.

-  Fix bypasses. If a deployed fix can be bypassed, the bypass is a new, valid, in-scope bug.

-  Vulnerabilities publicly disclosed during the competition \(for example, a CVE affecting an in-scope dependency\): the issue becomes out of scope from the moment of public disclosure; reports submitted before the disclosure remain valid.

# Severity

- Severity follows the Immunefi Severity Classification System (link: https://immunefisupport.zendesk.com/hc/en-us/articles/13333032674961-Severity-Classification-System) and the impacts in scope listed on the program page.

-  Severity upgrades. You may provide additional information to upgrade the severity of your reports until the competition ends.

-  Chief finder. The chief finder of a vulnerability is the first submission to prove its greatest severity level, not merely the first submission. If you submit a bug as High and someone else later proves it is Critical through additional attack vectors, they become the chief finder.

- Because competition code is usually not deployed, impact is assessed on the logic of the code under the most impactful conditions the system's design plausibly allows, not on live TVL at submission time. Feasibility considerations affect severity or validity only; they never modify a payment amount, because competitions have no individual payouts.

- Attacks requiring access to privileged addresses are out of scope, with the standard exceptions: a code vulnerability granting privileges the address should not have may be valid with a possible one-level downgrade, and logic errors exploitable by privileged addresses are valid.

# Duplicates

Duplicates work differently in competitions than in bug bounty programs. The bug bounty rule of 'first valid report wins' does not apply.

-  Default rule: duplicates are valid and share the bug's rewards through the distribution formula in the Standardized Competition Reward Terms (link: https://immunefisupport.zendesk.com/hc/en-us/articles/31657285001873-Standardized-Competition-Reward-Terms). The chief finder earns the chief finder bonus.

- Two reports are duplicates when they share the same root cause, such that a single fix resolves both. Reports affecting different files, components, or endpoints, or requiring different fixes, are distinct findings.

- A program page may define different duplicate rules \(for example, duplicates invalid\). In live-code competitions, duplicates are valid only until the relevant fix is public.

- Duplicates of Insight reports are never rewarded; only the best report of a given Insight is rewarded.

# Insights

- Insights are reports with informational value that do not identify a vulnerability. Valid categories, examples, and PoC expectations are defined in the Insight Severity Level (link: https://immunefisupport.zendesk.com/hc/en-us/articles/34179768760337-Insight-Severity-Level) article.

- The Insight severity cannot be self-selected at submission. Immunefi or the project team designates a report as an Insight when applicable.

- Only the first valid submission of a given Insight is rewarded. Low-quality Insight submissions may be closed without justification.

- Insights are not eligible for mediation or appeal. Begging for an Insight receives a warning; repeated begging is a bannable offense.

# Code Update Regimes

Every competition runs under one of three code regimes, stated on the program page. If nothing is stated, the frozen code regime applies.

-  Frozen code \(default\). The code is frozen at a specific commit for the duration of the competition and no code updates are made public until it ends.

-  Mainnet with frozen codebase. The code is deployed and live, but the team commits to freezing it during the competition. Duplicates are rewarded as normal.

-  Mainnet with live code. When code has live TVL or ecosystem dependencies and cannot be frozen, the project may fix bugs during the competition under strict disclosure obligations: an explanation of the bug and proof of resolution \(typically a pull request\) shared immediately, listed on the program page, and announced on Discord. Duplicates are valid until the fix is public. A code change unrelated to a bug that introduces a bug is a new, valid, in-scope bug. Some live-code competitions also run a mitigation competition on the fixes. See Mainnet Audit Competition Rules (link: https://immunefisupport.zendesk.com/hc/en-us/articles/33256328266769-Mainnet-Audit-Competition-Rules).

# Disputes and Mediation

-  Scope. Competition mediations and disputes may only address: report validity, duplicate determinations, and severity. Insights are excluded entirely.

-  During the live period. If you disagree with a closure decision, you may request mediation. A mediation fee, set by Immunefi, is required to initiate the review.

-  After evaluation. A dispute period opens for appealing chief finding, duplicate, and severity decisions. Immunefi announces a final 48-hour deadline for the last disputes. Once the window closes, results are final.

- Immunefi has final say on judging, always according to the specific terms of the competition and the Severity Classification System (link: https://immunefisupport.zendesk.com/hc/en-us/articles/13333032674961-Severity-Classification-System).

- Submitting a spam report and requesting mediation for it results in a permanent ban without appeal. See Updated Mediation Request Rules (link: https://immunefisupport.zendesk.com/hc/en-us/articles/40639330778001-Updated-Mediation-Request-Rules).

# KYC and Eligibility

- KYC is required only if explicitly stated by the program. For Audit Competitions and Attackathons, KYC happens during the evaluation phase, before rewards are calculated. For IOPs, KYC happens before the program begins. See the KYC Process for Audit Competitions (link: https://immunefisupport.zendesk.com/hc/en-us/articles/32264466580497-KYC-Process-for-Audit-Competitions).

- Some programs apply KYC only above a reward threshold or with a specific document list; when so, this is stated on the program page.

- If a KYC submission is rejected, or a KYC deadline set by Immunefi is missed, the rewards are forfeited and redistributed to other participants.

-  Eligibility. You cannot participate for rewards if you are: on the OFAC SDN list; a resident of a restricted country or territory per the Terms of Use (link: https://immunefi.com/terms-of-use/); a past or present contributor to the project; an employee or closely associated individual; an auditor who directly or indirectly participated in an audit of the code in scope, or who works for the firm that performed it; or under 18.

Rewards and Payment

- The reward pool size, structure, and unlock conditions are stated on the program page. Distribution follows the Standardized Competition Reward Terms (link: https://immunefisupport.zendesk.com/hc/en-us/articles/31657285001873-Standardized-Competition-Reward-Terms) \(bug points, chief finder bonus, Insight allocation, All Star Pool, and Podium Pool\) unless the program page states otherwise.

- The payment token and network are stated on the program page.

- Rewards are distributed all at once after the competition ends, once disputes are resolved and, where applicable, KYC is approved. No rewards are distributed during the competition.

- Reward validity does not depend on whether the project fixes the issue. The 'No Fix, No Pay' bug bounty policy does not apply to competitions.

- Attempts to abuse any reward policy result in a ban and forfeiture of all of that person's rewards.

# Publication

-  Default: you may publish about your competition reports after the competition has ended and results are finalized. Publication is restricted only when the program page explicitly says so. The bug bounty Responsible Publication Policy does not apply to competitions.

- Immunefi publishes the competition's audit report and leaderboard at the end of the process.

- Do not publish details of an issue in a live-code competition while its fix has not been deployed; the program's code update rules govern disclosure timing in those cases.

# Conduct and Enforcement

- Testing on public networks, unauthorized DoS execution, extortion, threats, or moving pressure off-platform are ban-eligible behaviors.

- Sybil behavior \(multiple accounts submitting the same finding\) defeats the purpose of the Sybil-resistant reward formulas and results in bans and forfeiture.

- Repeated insight begging and reward-policy abuse result in warnings, bans, and forfeiture as applicable.

# Related Articles

- Standardized Competition Reward Terms (link: https://immunefisupport.zendesk.com/hc/en-us/articles/31657285001873-Standardized-Competition-Reward-Terms)

- Mainnet Audit Competition Rules (link: https://immunefisupport.zendesk.com/hc/en-us/articles/33256328266769-Mainnet-Audit-Competition-Rules)

- Step-by-step POCs for Audit Competitions (link: https://immunefisupport.zendesk.com/hc/en-us/articles/33260632501777-Step-by-step-POCs-for-Audit-Competitions)

- Insight Severity Level (link: https://immunefisupport.zendesk.com/hc/en-us/articles/34179768760337-Insight-Severity-Level)

- KYC Process for Audit Competitions (link: https://immunefisupport.zendesk.com/hc/en-us/articles/32264466580497-KYC-Process-for-Audit-Competitions)

- Frozen Time-Bound Program Reports (link: https://immunefisupport.zendesk.com/hc/en-us/articles/25712951815569-Frozen-Time-Bound-Program-Reports)

- Audit Competition Payments (link: https://immunefisupport.zendesk.com/hc/en-us/articles/28122784820625-Audit-Competition-Payments)

- Audit Competition Overview For Projects (link: https://immunefisupport.zendesk.com/hc/en-us/articles/30128446397713-Audit-Competition-Overview-For-Projects)

- Severity Classification System (link: https://immunefisupport.zendesk.com/hc/en-us/articles/13333032674961-Severity-Classification-System)

- Updated Submission Rules (link: https://immunefisupport.zendesk.com/hc/en-us/articles/39568715723409-Updated-Submission-Rules)

- Updated Mediation Request Rules (link: https://immunefisupport.zendesk.com/hc/en-us/articles/40639330778001-Updated-Mediation-Request-Rules)
