---
id: 26376321462417
title: "Fuel Attackathon Code Update Changelog"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/26376321462417"
category_id: 17636391158033
category: "Policies"
section_id: 34179626501393
section: "Per-Program Rules"
created_at: "2024-07-02T10:45:25Z"
updated_at: "2025-04-08T02:41:15Z"
captured_at: "2026-07-13T16:23:26.501Z"
content_sha256: "c42b08b3a0cb672e8c174102acb0f434f01ca4cde3e333b4cd6634d82d7e5a23"
source_sha256: "abfdd8a7f5a929d014a3a7ce579bdeeef198da694031ae4351883f6c00fcbd6b"
draft: false
outdated: false
---

# Fuel Attackathon Code Update Changelog

Fuel's changelog per repo at the end of the code update period, July 6th 8am UTC, is:

- Fuel Bridge : https://github.com/FuelLabs/fuel-bridge/commit/e3e673e31f9e72d757d68979bb6796a0b7f9c8bc (link: https://github.com/FuelLabs/fuel-bridge/commit/e3e673e31f9e72d757d68979bb6796a0b7f9c8bc)

- sway : https://github.com/FuelLabs/sway/releases/tag/v0.61.2 (link: https://github.com/FuelLabs/sway/releases/tag/v0.61.2)

- sway-libs : Scope Unchanged. Multiple Known Issues added

- sway-standards : https://github.com/FuelLabs/sway-standards/releases/tag/v0.5.1 (link: https://github.com/FuelLabs/sway-standards/releases/tag/v0.5.1)

- fuel-core : https://github.com/FuelLabs/fuel-core/blob/2faae02d57be88d271893c822c781f34e5f445bc/CHANGELOG.md\#version-0310 (link: https://github.com/FuelLabs/fuel-core/blob/2faae02d57be88d271893c822c781f34e5f445bc/CHANGELOG.md\#version-0310)

- fuel-vm : https://github.com/FuelLabs/fuel-vm/blob/2604237c9ff4a755e48b40b2c006711d22cff19f/CHANGELOG.md\#version-0550 (link: https://github.com/FuelLabs/fuel-vm/blob/2604237c9ff4a755e48b40b2c006711d22cff19f/CHANGELOG.md\#version-0550)

- fuel-ts : https://github.com/FuelLabs/fuels-ts/releases/tag/v0.91.0 (link: https://github.com/FuelLabs/fuels-ts/releases/tag/v0.91.0)

- fuel-rs : Unchanged

- fuel-connectors: https://github.com/FuelLabs/fuel-connectors/releases/tag/v0.8.1 (link: https://github.com/FuelLabs/fuel-connectors/releases/tag/v0.8.1)

- fuel-wallet : https://github.com/FuelLabs/fuels-wallet/releases/tag/v0.22.0 (link: https://github.com/FuelLabs/fuels-wallet/releases/tag/v0.22.0)

- fuel-explorer : Unchanged

# Post Code Update Period Known Issues

These are new known issues added during the code update period. The fixes listed below will be deployed for these known issues, at which point whitehats will be notified over Discord and they'll no longer be considered known issues and will be brought back into scope to find bugs on again.

- P2P is doing a lot of database lookups - https://github.com/FuelLabs/fuel-core/issues/2023 (link: https://github.com/FuelLabs/fuel-core/issues/2023)

- Sequential opcodes return an error when touching the last storage key - https://github.com/FuelLabs/fuel-core/issues/2022 (link: https://github.com/FuelLabs/fuel-core/issues/2022)

- Unlimited spamming of TxPool - https://github.com/FuelLabs/fuel-core/issues/2021 (link: https://github.com/FuelLabs/fuel-core/issues/2021)

- Transaction pool can be manipulated to do a lot of cleanups - https://github.com/FuelLabs/fuel-core/issues/2020 (link: https://github.com/FuelLabs/fuel-core/issues/2020)

- The block production should take into account the available number of transactions - https://github.com/FuelLabs/fuel-core/issues/2019 (link: https://github.com/FuelLabs/fuel-core/issues/2019)

- During block production should modify the block after passing all checks - https://github.com/FuelLabs/fuel-core/issues/2018 (link: https://github.com/FuelLabs/fuel-core/issues/2018)

- Slow GraphQL request sender can drain resources of the node - https://github.com/FuelLabs/fuel-core/issues/2017 (link: https://github.com/FuelLabs/fuel-core/issues/2017)

- WDCM and WQCM implementation mismatch with the specification - https://github.com/FuelLabs/fuel-vm/issues/791 (link: https://github.com/FuelLabs/fuel-vm/issues/791)

- Sway-Libs : Fix ordering functions for IFP https://github.com/FuelLabs/sway-libs/pull/262 (link: https://github.com/FuelLabs/sway-libs/pull/262)

- Sway-Libs : Signed Integers TwosComplement fix to WrappingNeg https://github.com/FuelLabs/sway-libs/pull/263 (link: https://github.com/FuelLabs/sway-libs/pull/263)

Corresponding fixes:

- Optimize getting of transactions for blocks during network synchronization to decrease the load from p2p service.

- Fix for the edge case for sequential opcodes to not return an error when the last key of operation is still in the range.

- Handled the gas price and number of available transactions during the selection of the transaction in the TxPool.

- Updated the executor's block production logic to modify the block only after transaction is valid.

- Added increasing the base gas price based on the demand.

- Optimize SMT updates within the transactions execution.

- Fix \`WDCM\` and \`WQCM\` to match the specification.
