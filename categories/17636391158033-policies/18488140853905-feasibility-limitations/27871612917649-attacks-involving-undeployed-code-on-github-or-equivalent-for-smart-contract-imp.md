---
id: 27871612917649
title: "Attacks Involving Undeployed Code on GitHub or Equivalent for Smart Contract Impacts"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/27871612917649"
category_id: 17636391158033
category: "Policies"
section_id: 18488140853905
section: "Feasibility Limitations"
created_at: "2024-08-28T00:19:34Z"
updated_at: "2026-06-17T06:32:12Z"
captured_at: "2026-07-13T16:23:26.501Z"
content_sha256: "47aa6eaacd8dfbef9773d5300248e90f2e4ef1fcbf98387dec32640941e94211"
source_sha256: "4e0925931a8c8ac26f864ee2eb5e3b5ddfc873490b97407550a9531ae7334f0f"
draft: false
outdated: false
---

# Attacks Involving Undeployed Code on GitHub or Equivalent for Smart Contract Impacts

This document is intended to provide clarity on how Immunefi mediates cases involving bug reports submitted with regards to code changes that are public, but have not yet been deployed on mainnet.

Bugs in undeployed code are only valid if the project publicly stated that code will be deployed without further changes, and the asset is in scope on the project’s bug bounty program.

### Attribution

In cases where the project publicly stated that code will be deployed without further changes, given that there are no further modifications to the code to be done, the code is effectively attributed as deployed but with no variable impact.

This means that the impact is considered as real but that if there are any scaling aspects of a reward, such as the amount of funds at risk or the duration of freezing, it is scaled down to the minimum. The reasoning for this is that if it is to be considered as deployed code, there are no funds deposited or connected with the respective smart contract and thus the minimum rewards apply.

### Requirements

If the project has listed their Assets in Scope as only their deployed code, proof must be submitted as well by the security researcher indicating that the project has declared the code will no longer be changed until deployment on mainnet.

The respective code must also relate directly to one of the assets listed in the Assets in Scope table, which may include Primacy of Impact if applicable.

### Uncertainty if code will be deployed without further changes

Unless you can find an official statement within the respective governance portal, or a declaration by the project on official channels that the code will be deployed without further changes, it should be assumed that the code may have further changes before deployment. Thus, a bug report would not be considered in-scope.
