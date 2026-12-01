# Le0xMiner 1.0 Beta · Discrete Edition · Build 2, Package P1

**CPU mining for Discrete (XDS) · Ubuntu 22.04 / 24.04 · AMD & Intel x86-64**

## ⬇ Download and start

**[English setup — download and verify in one block](https://github.com/Le0xDon/le0xminer-releases/blob/main/FIRST_RUN.md#download-and-verify)** · **[Инструкция на русском](https://github.com/Le0xDon/le0xminer-releases/blob/main/FIRST_RUN_RU.md)**

[Linux x64 miner — 7.2 MiB](https://github.com/Le0xDon/le0xminer-releases/releases/download/v1.0-beta.2-p1/Le0xMiner-1.0-beta.2-p1-linux-x64.tar.gz) · [All release files](https://github.com/Le0xDon/le0xminer-releases/releases/tag/v1.0-beta.2-p1)

- **POOL:** mine on MeshPool with your public XDS payout address.
- **SOLO:** mine through a local Discrete node and encrypted wallet.
- **QUICK:** automatic CPU tuning on first launch, usually 3–5 minutes. Compatible saved profiles are reused. FULL, EXPERT and manual settings are also available.
- **Developer fee:** 2% of active mining time in both modes.

Build 2 passed restart and state-preservation checks across **19 systems** (10 SOLO, 9 POOL). It fixes the large-WAL POOL restart problem. [Measurements and limitations](https://github.com/Le0xDon/le0xminer-releases/blob/main/PERFORMANCE.md)

**Service installation:** P1 fixes activation of signed staged versions. [Installation, restart and rollback](https://github.com/Le0xDon/le0xminer-releases/blob/main/INSTALL.md#install-a-user-service). Keep your existing profile and fee ledger when updating.

<details>
<summary>Verification files, installer provenance and matching source</summary>

The setup guide downloads the miner, matching open-components source, signed checksums and public key together. Verify them before running the miner. Keep the original downloaded filenames.

[Open-components source](https://github.com/Le0xDon/le0xminer-releases/releases/download/v1.0-beta.2-p1/Le0xMiner-1.0-beta.2-p1-open-components.tar.gz) · [SHA256SUMS](https://github.com/Le0xDon/le0xminer-releases/releases/download/v1.0-beta.2-p1/SHA256SUMS) · [Signature](https://github.com/Le0xDon/le0xminer-releases/releases/download/v1.0-beta.2-p1/SHA256SUMS.sig) · [Public key](https://github.com/Le0xDon/le0xminer-releases/releases/download/v1.0-beta.2-p1/Le0xMiner-release-public-key.pub)

GitHub's automatic **Source code (zip / tar.gz)** links contain the distribution repository. The matching open-components archive supplies the corresponding source for the open components; the native application has separate license terms.

Miner build commit: `f18c26701b18b3f6974910fe924c51e970ff405a`. Installer source: `3a28d231fa89fdb323ec90016c2b3d4eac67f6c6`. P1 retains the exact miner, node, benchmark and library from the public build 2.

On Ubuntu 22.04 and 24.04, both services completed activation, restart, rollback to the original build 2 and reactivation. Each new runtime completed fresh USER proofs with the same profile and accounting. POOL submitted accepted work to a loopback pool, and SOLO ran with an independent testnet peer. [Signed service results](https://github.com/Le0xDon/le0xminer-releases/releases/download/v1.0-beta.2-p1/SERVICE_CHECKS.json) · [Signature](https://github.com/Le0xDon/le0xminer-releases/releases/download/v1.0-beta.2-p1/SERVICE_CHECKS.json.sig)

Binary SHA256: `5330980f07d05bd0c23cb2eac029d968fb33c29760865019ec832f0b14d5fca2`.

Use the linked repository setup guides for current instructions. Attached `FIRST_RUN` files are snapshots included with the build.

</details>

This is a public beta. [Report a problem or share a benchmark](https://github.com/Le0xDon/le0xminer-releases/issues/new/choose) · [Fee policy](https://github.com/Le0xDon/le0xminer-releases/blob/main/FEE_POLICY.md) · [Licenses](https://github.com/Le0xDon/le0xminer-releases/blob/main/licenses/V02_BOUNDARY.md)
