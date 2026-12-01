<h1 align="center">Le0xMiner</h1>
<p align="center"><em>Built by a miner, for miners.</em></p>
<p align="center"><strong>CPU mining for Discrete (XDS)</strong><br>
Ubuntu 22.04 / 24.04 · AMD &amp; Intel x86-64 · SOLO &amp; POOL</p>
<p align="center"><a href="FIRST_RUN.md#download-and-verify"><strong>⬇ DOWNLOAD &amp; START</strong></a> &nbsp;·&nbsp; <a href="FIRST_RUN_RU.md"><strong>Инструкция на русском</strong></a> &nbsp;·&nbsp; <a href="https://github.com/Le0xDon/le0xminer-releases/releases/tag/v1.0-beta.2-p1">Release files</a></p>

**1.0 Beta · Build 2 · Package P1** is available now. One package supports both mining modes. The developer fee is **2% of active mining time** in SOLO and POOL.

## Why Le0xMiner?

- **Automatic CPU tuning.** QUICK measures supported kernels and thread settings on first launch. The next launch reuses a compatible saved profile.
- **SOLO or POOL.** Mine through your local Discrete node or connect to MeshPool with your public XDS address.
- **Room to tune.** Choose FULL or EXPERT for a wider search, or set the kernel and thread count manually.
- **Visible work and fees.** Check completed user work, pool shares and developer-fee accounting with `status`.
- **Tested across 19 systems.** Build 2 passed restart and state-preservation checks on Ryzen, Xeon and EPYC systems. [Results and conditions](PERFORMANCE.md)

## Quick Start

Open the **[English setup guide](FIRST_RUN.md)** or **[русскую инструкцию](FIRST_RUN_RU.md)**. The first block downloads the package and verification files, checks the signature and checksums, and runs the package diagnostic. You do not need to compile anything.

| Choose | What you need | Start here |
|---|---|---|
| **POOL — MeshPool** | Your full public mainnet XDS address | [Start POOL](FIRST_RUN.md#pool-with-a-payout-address) |
| **SOLO — your node** | A synchronized local Discrete node, encrypted mining wallet and its password file | [Start SOLO](FIRST_RUN.md#solo-with-a-local-node) |

Need a wallet or an address? See the [official Discrete wallet quickstart](https://github.com/discretecoin/discrete/blob/master/README.md#wallet-quickstart-simplewallet). In `simplewallet`, `address` displays the full mainnet address. Copy it in full.

**Already using Le0xMiner?** Keep your existing state directory when updating. [Update and service instructions](INSTALL.md)

The first-run guide runs the miner in a terminal. For unattended mining, use the [P1 user-service installer](INSTALL.md#install-a-user-service). P1 updates the installer and retains the mining executables accepted in build 2.

## Choose a tuning mode

| Mode | First-run tuning time | When to use it |
|---|---|---|
| **QUICK** | Usually 3–5 minutes | Default for a first run |
| **FULL** | Usually 10–15 minutes | Try more settings |
| **EXPERT** | Can take 2 hours or more | A longer search and confirmation |
| **MANUAL** | No tuning | Choose your own kernel and thread count |

Times depend on the CPU and resources available. SOLO blockchain synchronization is separate. A longer search does not guarantee a higher hashrate. [Commands and profile reuse](FIRST_RUN.md#tuning-and-profiles)

## Verify and extract

The **[download-and-verify block](FIRST_RUN.md#download-and-verify)** fetches the miner, matching open-components source, signed checksums and public key together. For manual downloads, use [this release](https://github.com/Le0xDon/le0xminer-releases/releases/tag/v1.0-beta.2-p1) and keep the downloaded filenames unchanged.

<details>
<summary>Which release files do I need?</summary>

- **Linux x64 archive:** the ready-to-run miner, for both supported Ubuntu versions.
- **Open-components archive:** the matching source and build scripts for the open components. No compilation is needed to run the miner. The setup block downloads it because the signed checksum list covers both archives.
- **SHA256SUMS, its signature and the public key:** verify the downloaded archives before running them.
- **Manifest, runtime hashes and SBOM:** additional package and component information.

GitHub's automatic **Source code (zip / tar.gz)** links contain this distribution repository. The corresponding open-component source is the separately uploaded **open-components** archive. The native application has its own license; the open components retain their respective licenses.

The setup pages in this repository are the current instructions. Files named `FIRST_RUN` attached to the release are snapshots shipped with the build.

</details>

## Help

[First run & troubleshooting](FIRST_RUN.md) · [Русская инструкция](FIRST_RUN_RU.md) · [Background services & updates](INSTALL.md) · [Rollback](ROLLBACK.md)

[Fee policy](FEE_POLICY.md) · [Benchmarks](PERFORMANCE.md) · [Licenses](licenses/V02_BOUNDARY.md) · [LGPL library replacement](LIBRARY_REPLACEMENT.md)

Found a problem or want to share a result? **[Open a bug report or benchmark report](https://github.com/Le0xDon/le0xminer-releases/issues/new/choose).** Include your CPU, Ubuntu version and mining mode. Remove wallet secrets and private connection details from logs.
