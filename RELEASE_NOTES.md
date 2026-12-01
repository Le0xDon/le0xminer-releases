# Le0xMiner 1.0 Beta · Build 2

**CPU mining for Discrete (XDS) · Ubuntu 22.04 / 24.04 · AMD & Intel x86-64**

## ⬇ Download and start

**[English setup — download and verify in one block](https://github.com/Le0xDon/le0xminer-releases/blob/main/FIRST_RUN.md#download-and-verify)** · **[Инструкция на русском](https://github.com/Le0xDon/le0xminer-releases/blob/main/FIRST_RUN_RU.md)**

[Linux x64 miner — 7.2 MiB](https://github.com/Le0xDon/le0xminer-releases/releases/download/v1.0-beta.2/Le0xMiner-1.0-beta.2-Discrete-Edition-Linux-x86_64-ubuntu22.04-f18c26701b18.tar.gz) · [All release files](https://github.com/Le0xDon/le0xminer-releases/releases/tag/v1.0-beta.2)

- **POOL:** mine on MeshPool with your public XDS payout address.
- **SOLO:** mine through a local Discrete node and encrypted wallet.
- **QUICK:** automatic CPU tuning on first launch, usually 3–5 minutes. Compatible saved profiles are reused. FULL, EXPERT and manual settings are also available.
- **Developer fee:** 2% of active mining time in both modes.

Build 2 passed restart and state-preservation checks across **19 systems** (10 SOLO, 9 POOL). It fixes the large-WAL POOL restart problem. [Measurements and limitations](https://github.com/Le0xDon/le0xminer-releases/blob/main/PERFORMANCE.md)

**Service installation:** an issue in the optional build-2 activation helper was found after release. Use the foreground setup guide for a new installation; [details and update instructions](https://github.com/Le0xDon/le0xminer-releases/blob/main/INSTALL.md#build-2-service-installer). Keep your existing state directory when updating.

<details>
<summary>Verification files and matching source</summary>

The setup guide downloads the miner, matching open-components source, signed checksums and public key together. Verify them before running the miner. Keep the original downloaded filenames.

[Open-components source](https://github.com/Le0xDon/le0xminer-releases/releases/download/v1.0-beta.2/Le0xMiner-1.0-beta.2-open-components-f18c26701b18-source.tar.gz) · [SHA256SUMS](https://github.com/Le0xDon/le0xminer-releases/releases/download/v1.0-beta.2/SHA256SUMS) · [Signature](https://github.com/Le0xDon/le0xminer-releases/releases/download/v1.0-beta.2/SHA256SUMS.sig) · [Public key](https://github.com/Le0xDon/le0xminer-releases/releases/download/v1.0-beta.2/Le0xMiner-release-public-key.pub)

GitHub's automatic **Source code (zip / tar.gz)** links contain the distribution repository. The matching open-components archive supplies the corresponding source for the open components; the native application has separate license terms.

Binary SHA256: `226a9fefad836c84c9b87e79426f6e27c06d544b9936140c65566999cfa8eedf`.

Use the linked repository setup guides for current instructions. Attached `FIRST_RUN` files are snapshots included with the build.

</details>

This is a public beta. [Report a problem or share a benchmark](https://github.com/Le0xDon/le0xminer-releases/issues/new/choose) · [Fee policy](https://github.com/Le0xDon/le0xminer-releases/blob/main/FEE_POLICY.md) · [Licenses](https://github.com/Le0xDon/le0xminer-releases/blob/main/licenses/V02_BOUNDARY.md)
