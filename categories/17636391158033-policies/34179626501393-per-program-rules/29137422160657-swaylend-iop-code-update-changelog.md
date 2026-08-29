---
id: 29137422160657
title: "Swaylend IOP Code Update Changelog"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/29137422160657"
category_id: 17636391158033
category: "Policies"
section_id: 34179626501393
section: "Per-Program Rules"
created_at: "2024-10-11T19:06:44Z"
updated_at: "2025-04-08T02:41:15Z"
captured_at: "2026-07-13T16:23:26.501Z"
content_sha256: "c4964a9ff407350f142eca754e438c0667a36d56b73d97bf223703659fac66e6"
source_sha256: "b3f4295719b279b24d06a6c4fe7e00be76105f0d829ed0c2043a13af6bc98f84"
draft: false
outdated: false
---

# Swaylend IOP Code Update Changelog

These are new known issues added during the Boost contest. The fixes listed below are deployed for these known issues, which will be considered out of scope. However, if a fix can be bypassed, it will no longer be considered a known issue and will be brought back into scope.

-  Decrease Pyth confidence interval:
https://github.com/Swaylend/swaylend-monorepo/commit/9d6e0d85641d7237f340e1f5d164638478591637 (link: https://github.com/Swaylend/swaylend-monorepo/commit/9d6e0d85641d7237f340e1f5d164638478591637)

-  Move Pyth params outside of configurables:
https://github.com/Swaylend/swaylend-monorepo/commit/4f1491b86b10121b0ffa7ca68149cf4e3c641684 (link: https://github.com/Swaylend/swaylend-monorepo/commit/4f1491b86b10121b0ffa7ca68149cf4e3c641684)

-  Fix is\_liquitable\_internal calculation, present value calculated wrongly:
https://github.com/Swaylend/swaylend-monorepo/commit/a348934f6e1f621d3a4379963deb7762eacb9e93 (link: https://github.com/Swaylend/swaylend-monorepo/commit/2805b3e437d61a128e7e12a359217ef6efaf3deb)

-  Improve how the confidence interval is handled in lending protocols, use lower and upper bounds:
https://github.com/Swaylend/swaylend-monorepo/commit/46f29d0ffb852747c8971280f38651ea8eee2f00 (link: https://github.com/Swaylend/swaylend-monorepo/commit/46f29d0ffb852747c8971280f38651ea8eee2f00)

-  Withdraw collateral can now also be paused:
https://github.com/Swaylend/swaylend-monorepo/commit/5b1e37743d19166a8aa34b13272e2828af155971 (link: https://github.com/Swaylend/swaylend-monorepo/commit/5b1e37743d19166a8aa34b13272e2828af155971)

-  Use present value with interest in absorb and when checking if a user is liquitable:
https://github.com/Swaylend/swaylend-monorepo/commit/46fca2145111df359ed3177be41c464cf592d406 (link: https://github.com/Swaylend/swaylend-monorepo/commit/46fca2145111df359ed3177be41c464cf592d406)

-  Fix conversion from USD to base asset in available\_to\_borrow:
https://github.com/Swaylend/swaylend-monorepo/commit/a348934f6e1f621d3a4379963deb7762eacb9e93 (link: https://github.com/Swaylend/swaylend-monorepo/commit/a348934f6e1f621d3a4379963deb7762eacb9e93)

-  Log set Pyth contract ID event:
https://github.com/Swaylend/swaylend-monorepo/commit/c8f2cb1be7635c37b3b8917721752a0eb72bdda7 (link: https://github.com/Swaylend/swaylend-monorepo/commit/c8f2cb1be7635c37b3b8917721752a0eb72bdda7)

-  Fix available\_to\_borrow to return base asset amount:
https://github.com/Swaylend/swaylend-monorepo/commit/ba27e5994f92ff100de3965f9664e0ce2a755365 (link: https://github.com/Swaylend/swaylend-monorepo/commit/ba27e5994f92ff100de3965f9664e0ce2a755365)

-  Add check for base\_borrow\_min in supply\_base:
https://github.com/Swaylend/swaylend-monorepo/commit/d4c2d1f78ab00624841e4644cae055439b302125 (link: https://github.com/Swaylend/swaylend-monorepo/commit/d4c2d1f78ab00624841e4644cae055439b302125)

-  Fix wrong check in SRC-20 burn function:
https://github.com/Swaylend/swaylend-monorepo/commit/070de40f9092cad1f50321b7a9c63e32fbde54e6 (link: https://github.com/Swaylend/swaylend-monorepo/commit/070de40f9092cad1f50321b7a9c63e32fbde54e6)
