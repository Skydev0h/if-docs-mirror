---
id: 18722863230353
title: "Web3 PoC guidelines"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/18722863230353"
category_id: 5425506638353
category: "For Whitehats"
section_id: 18488072722705
section: "I've Spotted A Bug"
created_at: "2023-09-20T22:57:09Z"
updated_at: "2026-05-29T17:12:57Z"
captured_at: "2026-07-13T16:23:26.501Z"
content_sha256: "00bbdaa2df118176913cac019e5a55180c386f50f9469779db8616fa899e66e4"
source_sha256: "ffe32be9fecc0b217cb284f025edfa6f0b220ac5840d0718258bba301e1cb4e3"
draft: false
outdated: false
---

# Web3 PoC guidelines

### Summary

As a security researcher, it’s inevitable that you will need to provide a PoC \(Proof of Concept\) for your bug report. Almost all bug bounty projects on Immunefi require it in some form, especially for high and critical bounties.

PoCs are meant to be minimally or zero-invasive. In general, it’s important to not engage in unauthorized disclosure, make changes, or access sensitive information beyond what is necessary to submit the report. Violation of any of these rules will, in almost all cases, result in an immediate and permanent ban from the Immunefi platform.

Are PoCs for web2 bugs the same as for web3 bugs?

No. Web3 PoCs need to be runnable code that demonstrates that a bug/vulnerability and impact are real without actually exploiting the vulnerability in a live environment. Web2 PoCs do not have that requirement, and can even be in the form of a video, screenshots, or logs.

Are PoCs a must for hunting smart contract bugs on Immunefi?

Yes. Most projects on Immunefi, especially those with smart contract assets in scope, require a PoC for bug reports to be valid and in-scope. Without a PoC, it can sometimes be impossible to tell whether there’s any bug at all, or most importantly, whether there’s any impact.

A well-written PoC makes it unambiguous that there’s a bug and that an impact is real. Once a project receives a submission with an excellent PoC, they are able to analyze, respond, and pay out a bug bounty much faster.

How do I learn more about how to write a PoC?

There are many excellent learning resources on writing a PoC, including some articles we’ve written ourselves.

-  Repository of PoCs (link: https://github.com/SunWeb3Sec/DeFiHackLabs) built to replicate actual DeFi hacks that have occurred in the wild

- How to PoC Your Bug Leads (link: https://medium.com/immunefi/how-to-poc-your-bug-leads-5ec76abdc1d8)

- Hack Analysis: Uranium Finance, April 2021 (link: https://medium.com/immunefi/building-a-poc-for-the-uranium-heist-ec83fbd83e9f)

- How To Use Foundry To PoC Bug Leads, Part 1 (link: https://medium.com/immunefi/how-to-use-foundry-to-poc-bug-leads-part-1-214c9c02ff30)

- How To Use Foundry To PoC Bug Leads, Part 2 (link: https://medium.com/immunefi/how-to-use-foundry-to-poc-bug-leads-part-2-b7b3807400df)

- A Guide to Reproducing Ethereum Exploits: Fei Protocol (link: https://medium.com/immunefi/a-guide-to-reproducing-ethereum-exploits-fei-protocol-224b30b517d6)

- How to Get a Bigger Bounty by Optimizing Attack Parameters (link: https://medium.com/immunefi/how-to-get-a-bigger-bounty-by-optimizing-attack-parameters-a51b144f5cc2)

- How To Submit Bug Reports That Get Paid (link: https://medium.com/immunefi/how-to-submit-bug-reports-that-get-paid-b57096ea1638)

- Immunefi PoC Templates (link: https://medium.com/immunefi/immunefi-poc-templates-4345f098ac69)

Do you have any recommended resources for writing PoCs quickly and effectively?

We recommend you read our article Immunefi PoC Templates (link: https://medium.com/immunefi/immunefi-poc-templates-4345f098ac69). In the article, we introduce the concept of templated PoCs. With Immunefi’s PoC template repository (link: https://github.com/immunefi-team/forge-poc-templates), you can use pre-written code blocks to easily and quickly build PoCs for any bugs that you find–without having to start totally from scratch.

For example, the repository provides pre-built templates for common vulnerability types like reentrancy, token manipulation, flash loans, and oracle price manipulation. These templates integrate design patterns commonly repeated across different protocols.

Is exploiting the vulnerability on the actual contracts \(public testnet or mainnet\) acceptable as PoC?

Absolutely not. This goes against the rules of Immunefi and will likely result in you being banned permanently from the platform. Do not test on public testnet or mainnet.

How do I ensure my PoC accurately matches the on-chain state of the chain \(and contracts\)?

The smart contract PoC should always be made by forking the mainnet using tools like Hardhat or Foundry.

Can I use screenshots or a recording to as my web3 PoC to show the vulnerability?

No. The PoC should contain runnable code for the exploit demonstration. Screenshots of code are not acceptable. The whitehat can choose any framework or language to write a PoC. The whitehat should mention all the dependencies, configuration files, and environmental variables that are required in order to run that PoC, or any other requirements to run the test.

I wrote a working PoC with working, runnable code, but it was rejected. Why?

One possible reason is that your PoC failed to include clear print statements and or comments that detail each step of the attack and display relevant information, such as funds stolen/frozen etc. It is necessary to include such information so that the reviewer can thoroughly understand and replicate the attack scenario.

How do I share the configuration files etc. that should go with my PoC?

You can upload the PoC containing all the configuration files directly to a private Github Gist (link: https://docs.github.com/en/get-started/writing-on-github/editing-and-sharing-content-with-gists/creating-gists) and share the link in the submission on the Immunefi Dashboard.

Can I share my PoC in the submission as a comment without any links or additional attachments?

Yes. If the PoC is simple enough that it doesn’t require any configuration files, then it can be shared in the submission itself by pasting out the code in the comment.

Other than runnable code, what else can I add to make my PoC complete?

You should ideally determine and provide data on the amount of funds at risk, which can be determined by calculating the total amount of tokens multiplied by the average price of the token at the time of the submission.

What other requirements are necessary to follow for submitting a PoC?

You must comply with any additional guidelines specified by the bug bounty program the whitehat is submitting a bug report to. If there is any unreasonable requirement by the project, use the request help (link: https://immunefisupport.zendesk.com/hc/en-us/articles/4419492528913-How-When-to-Request-Help-or-Mediation) feature to ask for assistance.

Can I submit a partial PoC first, and then update/complete it after submission?

Your PoC must be complete/functional at the time of submission. Do not submit a partial or incomplete PoC, or your report may be closed.
