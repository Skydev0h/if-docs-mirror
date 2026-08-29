---
id: 43056642368913
title: "Reported Application or Website Takedown"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/43056642368913"
category_id: 17636391158033
category: "Policies"
section_id: 20711989096081
section: "General Policies"
created_at: "2026-01-21T12:03:55Z"
updated_at: "2026-01-21T12:04:04Z"
captured_at: "2026-07-13T16:23:26.501Z"
content_sha256: "e731ee0f7a7d67a09a6dfbfce3b55f05d904dd87fd703b2373c5818526ee85b9"
source_sha256: "e06d984ccdddedd946d97f30b3c23b9d2bde9aa0ee273c0e4779e761cff736e8"
draft: false
outdated: false
---

# Reported Application or Website Takedown

At Immunefi, we receive a large number of reports related to Taking down the application/website (link: https://immunefisupport.zendesk.com/hc/en-us/articles/13333032674961-Severity-Classification-System). However, many of these reports are closed as invalid because of misunderstandings between whitehats and projects about what qualifies as a valid takedown impact and how it should be demonstrated.

This article explains:

- What qualifies as an acceptable vulnerability under this impact

- Which attack types are out of scope

- How to properly demonstrate this impact without disrupting live website

What we mean by “Application or Website Takedown”

As the impact name suggests, we are looking for vulnerabilities that cause disruption or complete unavailability of an application due to bugs in application logic or code.

This impact does not include the attack vectors such as:

- Network-level DoS or DDoS attacks

- Traffic flooding

- Slowloris

- or any other type of attack vectors that rely on blind testing through sending a large number of requests \(e.g., monkey testing\)

## What type of attack vectors are generally eligible?

### Web Cache Poisoning

Web cache poisoning (link: https://portswigger.net/web-security/web-cache-poisoning) occurs when an attacker tricks a CDN into storing and serving malicious or incorrect responses. CDNs often cache static assets to improve performance, and misconfigurations can allow attackers to poison these caches.

For example, if a CDN or backend server trusts user-controlled headers such as X-Forwarded-Host without proper validation, an attacker can send a request that causes the server to return an error or blank response. If this response is cached, subsequent users requesting the same asset will receive the corrupted cached response instead of the intended content until the cache is cleared or expires.

### GraphQL batch aliases attack

GraphQL supports batching and aliases, which allow multiple operations within a single request. If the API does not enforce limits on batching, aliases, or query depth, a single request can trigger a large number of resolver executions and backend calls, significantly increasing server-side processing due to improper query handling.

Safe Demonstration Guidelines

Since most web assets in bug bounty programs are production website, we strongly encourage the following:

- Use a parameterized URL to safely test and demonstrate cache poisoning. If the application does not accept GET parameters, perform testing only against a single non-sensitive page to avoid impacting real users.

- When demonstrating GraphQL batching or alias abuse, use a single request with a limited number of aliases \(for example, 50-100\) to show increased response time, and avoid repeated requests or resource exhaustion.

- If a project believes a partial PoC is not sufficient to demonstrate full application disruption, we strongly recommend providing a staging environment to the researcher for full demonstration without impacting live users.

Severity Considerations

Reports may be considered invalid or subjected to a severity downgrade if:

- Cached responses expire within minutes or a few hours

- Cached responses are limited to a single device, network, or region

- GraphQL/RPC unavailability does not affect the core functionality of the website.

## Important Note

This article is intended to clarify impact expectations and acceptable proof of concept demonstrations. It does not override or change the rules of any bug bounty program.

Before testing, researchers must always review the bug bounty program's out-of-scope rules. Some programs explicitly exclude specific attack vectors.

For example, a bug bounty program on Immunefi states the following in its out-of-scope rules:

DoS attacks due to a lack of rate limits and improper handling of large HTTP request data or queries are not eligible for the reward.

In such cases, issues like GraphQL batching or alias abuse would be considered out of scope for that program, even if they are generally discussed in this article.
