---
title: "Holochain 0.7 Compatibility Table"
---

<!-- TODO(upgrade): change this to legacy/maintenance (see blurb at the top of the 0.5 compatibility table) this when 0.8 is recommended -->

!!! info Recommended
Holochain 0.7.3 is currently the **recommended** version for general use.
!!!

To upgrade an existing hApp, follow the [0.6 → 0.7 upgrade guide](/resources/upgrade/upgrade-holochain-0.7/).

For more information on versioning and compatibility, see our [general guidance](/resources/compatibility/#general-guidance).

<!-- TODO(upgrade): bump version numbers for every non-breaking release -->

| Component                                                                                         | Latest compatible version                                                                       |
|---------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| [`holochain` core library and conductor binary](https://github.com/holochain/holochain)           | [0.7.3](https://crates.io/crates/holochain/0.7.3)                                               |
| [`hc` CLI](https://crates.io/crates/holochain_cli)                                                | [0.7.3](https://crates.io/crates/holochain_cli/0.7.3)                                           |
| [`hc-scaffold` CLI](https://github.com/holochain/scaffolding)                                     | [0.700.3](https://crates.io/crates/holochain_scaffolding_cli/0.700.3)                           |
| [`hc-spin` CLI](https://github.com/holochain/hc-spin)                                             | [0.700.3](https://github.com/holochain/hc-spin/releases/tag/v0.700.3)                           |
| [`hcterm` CLI](https://github.com/holochain/holochain/tree/develop/crates/holochain_terminal)     | [0.7.3](https://crates.io/crates/hcterm/0.7.3)                                                  |
| [Kitsune2 bootstrap server](https://github.com/holochain/kitsune2/tree/main/crates/bootstrap_srv) | [0.5.4](https://crates.io/crates/kitsune2_bootstrap_srv/0.5.4)                                  |
| [Lair keystore](https://github.com/holochain/lair)                                                | [0.9.0](https://crates.io/crates/lair_keystore/0.9.0)                                           |
| [`hdk` library](https://crates.io/crates/hdk)                                                     | [0.7.3](https://crates.io/crates/hdk/0.7.3)                                                     |
| [`hdi` library](https://crates.io/crates/hdi)                                                     | [0.8.3](https://crates.io/crates/hdi/0.8.3)                                                     |
| [JavaScript client library](https://github.com/holochain/holochain-client-js)                     | [0.21.3](https://www.npmjs.com/package/@holochain/client/v/0.21.3)                              |
| [Rust client library](https://github.com/holochain/holochain/tree/main/crates/client)             | [0.9.3](https://crates.io/crates/holochain_client/0.9.3)                                        |
| [`kangaroo-electron` app template repo](https://github.com/holochain/kangaroo-electron)           | [commit `11367c7`](https://github.com/holochain/kangaroo-electron/commit/11367c77c3d85c3cf6c0677a720c30c2435b049d) |
