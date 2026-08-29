---
id: 14352225413265
title: "Reported Subdomain Takeovers"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/14352225413265"
category_id: 5425505980817
category: "For Projects"
section_id: 7670291366033
section: "Best Practices + Policies"
created_at: "2023-04-06T17:50:21Z"
updated_at: "2026-06-23T02:08:25Z"
captured_at: "2026-07-13T16:23:26.501Z"
content_sha256: "2bbe3141e87d455e0d757d0ce4d42a180f63f8fd9794845fa317c5eae2b8f589"
source_sha256: "bb4269e60ebaa3be30acba8ac7ce9951ea78be0abe29fe7854f9b0fbc0b0b4a0"
draft: false
outdated: false
---

# Reported Subdomain Takeovers

A subdomain takeover is a Web/App vulnerability that is exploited when an attacker registers a non-existent domain name in order to obtain control of an existing target domain. In doing so, the attacker could potentially damage the target by hosting malicious content, distributing exploits, bypassing content security policies, etc.

Let’s use the domain takeover.immunefi.com as an example.

- takeover.immunefi.com has a CNAME that points to another domain \(e.g., not-immunefi.eth\)

- For some reason, not-immunefi.eth expired and now an attacker is able to register it

- Because the attacker now owns not-immunefi.eth and the CNAME record has not been deleted from the DNS zone, they have full authority over takeover.immunefi.com

As you can see, such an attack has the potential to damage a project. However, not all subdomain takeovers lead to a serious impact on the project’s core application.

### What is Immunefi’s policy regarding reported subdomain takeovers?

At Immunefi, we have a policy of always closing these reports as out of scope unless they are supplemented with more information on how the attack could be used to impact the project’s core application. Furthermore, the project must list subdomain takeovers as a valid impact in their bug bounty program.

Simply identifying that a domain is vulnerable to a subdomain takeover is not enough to warrant a reward. Instead, the whitehat must also connect this attack vector to an in scope impact as outlined in the project’s bug bounty program.

There are two ways that someone could chain this attack to impact the in-scope domain. You can read more about these techniques in the following article here (link: https://medium.com/immunefi/subdomain-takeover-bugs-when-theyre-applicable-and-when-they-re-not-1e6ce42de503).

And please keep in mind that we have strict rules for how whitehats should create PoCs for subdomain takeovers. Specifically, whitehats should not affect the state of the website and they should not disclose to the public that the vulnerability exists.

### What if a whitehat submits multiple subdomain takeover reports?

If multiple reports identify distinct subdomains that point to the same in scope impact, then you should reward the first submission and close the others as duplicates \(see our article on duplicate submissions here (link: https://immunefisupport.zendesk.com/hc/en-us/articles/14493421952401-Duplicate-Reports)\). With said, we encourage you to provide a goodwill payment for the duplicate submissions because there is still some informational value provided when a whitehat discovers a vulnerable subdomain.

If multiple reports identify distinct subdomains that point to different in scope impacts, then each submission should be rewarded individually because they represent distinct vulnerabilities
