<h1 align="center">Le0xMiner</h1>
<p align="center"><em>Built by a miner, for miners</em></p>
<p align="center"><strong>1.0 Beta · Discrete Edition · Build 2</strong><br>
CPU mining for Discrete (XDS) on Ubuntu 22.04 and 24.04 · AMD and Intel x86-64</p>
<p align="center"><a href="https://github.com/Le0xDon/le0xminer-releases/releases/download/v1.0-beta.2/Le0xMiner-1.0-beta.2-Discrete-Edition-Linux-x86_64-ubuntu22.04-f18c26701b18.tar.gz"><strong>⬇ DOWNLOAD</strong></a> &nbsp;·&nbsp; <a href="#quick-start">Quick Start</a> &nbsp;·&nbsp; <a href="FIRST_RUN_RU.md">Инструкция на русском</a></p>

Mine on **MeshPool (POOL)** with a public XDS payout address, or mine **SOLO** with a local Discrete node and an encrypted wallet. Both modes use a [2% developer fee](FEE_POLICY.md) on active mining time.

- **Automatic CPU tuning.** Le0xMiner measures completed proofs across supported kernels (`reference`, `pair`, `indices`) and thread counts. It checks CPU and OS support before using vector instructions.
- **Your choice of settings.** Start with QUICK, explore more settings with FULL or EXPERT, or select a kernel and thread count with MANUAL. A compatible saved profile is reused after restarts, reconnects and fee switches.
- **Tested on 19 systems.** All 10 SOLO and 9 POOL restart checks passed with persistent accounting and profiles. [Benchmark results and measurement conditions](PERFORMANCE.md)

## Quick Start

**Try POOL first.** You need a public mainnet Discrete payout address. A local node and a private wallet are only needed for SOLO.

### Verify and extract

Download these five files from the same release into an empty folder. Keep the filenames assigned by the download links. The signed checksum list uses the full archive names.

| Download | Purpose |
|---|---|
| [Le0xMiner-1.0-beta.2-linux-x64.tar.gz][binary] | Ready-to-run miner for both Ubuntu versions |
| [Le0xMiner-1.0-beta.2-open-components.tar.gz][source] | Matching open source, patches and build scripts |
| [SHA256SUMS][sums] · [SHA256SUMS.sig][signature] · [Release public key][key] | Verify both archives before extraction |

Confirm the Ed25519 public key fingerprint through an independently trusted channel. Open Bash in the download folder and run the entire block as your normal user. It checks the key, signature and both archives, then extracts the miner and runs `doctor`.

```bash
(
  set -euo pipefail
  umask 077
  key=Le0xMiner-release-public-key.pub
  fingerprint=$(openssl pkey -pubin -in "$key" -outform DER | sha256sum | cut -d' ' -f1)
  test "$fingerprint" = a95a45fc182f4a6e45c34fbd755de60614f53af631ee169f17c107fd21438ab6
  openssl pkeyutl -verify -rawin -pubin -inkey "$key" -in SHA256SUMS -sigfile SHA256SUMS.sig
  sha256sum --strict -c SHA256SUMS

  archive=Le0xMiner-1.0-beta.2-Discrete-Edition-Linux-x86_64-ubuntu22.04-f18c26701b18.tar.gz
  prefix="$HOME/.local/opt/le0xminer"
  install -d -m 700 "$prefix"
  tar --keep-old-files -xzf "$archive" -C "$prefix"
  "$prefix/${archive%.tar.gz}/le0xminer" doctor
)
```

Continue when both archives show `OK` and `doctor` reports `package_integrity.verified` as `true`. For an existing installation, keep its current `--state-dir` on every command so the miner can find the saved profile and fee ledger. Older setups may use `~/.local/state/le0xminer/v02-pool`. [Update an existing installation](INSTALL.md)

### Start POOL

Open the extracted directory. In the editor, paste your **full public XDS address** on a single line, save and close the file. The miner runs QUICK on first launch, saves the profile and starts mining.

```bash
cd "$HOME/.local/opt/le0xminer/Le0xMiner-1.0-beta.2-Discrete-Edition-Linux-x86_64-ubuntu22.04-f18c26701b18"
umask 077
install -d -m 700 "$HOME/.config/le0xminer"
editor "$HOME/.config/le0xminer/payout.address"
chmod 600 "$HOME/.config/le0xminer/payout.address"
./le0xminer pool --address-file "$HOME/.config/le0xminer/payout.address" \
  --state-dir "$HOME/.local/state/le0xminer/pool"
```

To see completed work and accepted shares, open a second terminal in the same extracted directory. Run the stop command when you want to end mining.

```bash
./le0xminer status --state-dir "$HOME/.local/state/le0xminer/pool"
```

```bash
./le0xminer stop --state-dir "$HOME/.local/state/le0xminer/pool"
```

MeshPool Stratum uses plain TCP. Use a network you trust. For **SOLO**, start the local node, allow it to sync, then start the miner in a second terminal. [SOLO wallet setup and commands](FIRST_RUN.md#solo-with-a-local-node)

## Choose a tuning mode

| Mode | Approximate first-run tuning time | Option on `pool` or `solo` |
|---|---|---|
| **QUICK** | 3–5 minutes | Default |
| **FULL** | 10–15 minutes | `--tune-mode full` |
| **EXPERT** | Can take 2 hours or more | `--tune-mode expert` |
| **MANUAL** | Skips tuning | For example, `--kernel reference --threads 4 --no-autotune` |

Times depend on the CPU and available resources. SOLO node synchronization is separate. To measure again when a compatible profile already exists, add `--retune` and your chosen tuning mode.

## Help and further reading

- [First-run guide and troubleshooting](FIRST_RUN.md) · [Installation and user services](INSTALL.md) · [Rollback](ROLLBACK.md)
- [Developer fee and useful user hashrate](FEE_POLICY.md) · [Performance measurements](PERFORMANCE.md)
- [Licenses and attribution](licenses/V02_BOUNDARY.md) · [Replacing the LGPL library](LIBRARY_REPLACEMENT.md)
- [All release files and signatures][release] · [Report a bug or share a benchmark](https://github.com/Le0xDon/le0xminer-releases/issues/new/choose)

[binary]: https://github.com/Le0xDon/le0xminer-releases/releases/download/v1.0-beta.2/Le0xMiner-1.0-beta.2-Discrete-Edition-Linux-x86_64-ubuntu22.04-f18c26701b18.tar.gz
[source]: https://github.com/Le0xDon/le0xminer-releases/releases/download/v1.0-beta.2/Le0xMiner-1.0-beta.2-open-components-f18c26701b18-source.tar.gz
[sums]: https://github.com/Le0xDon/le0xminer-releases/releases/download/v1.0-beta.2/SHA256SUMS
[signature]: https://github.com/Le0xDon/le0xminer-releases/releases/download/v1.0-beta.2/SHA256SUMS.sig
[key]: https://github.com/Le0xDon/le0xminer-releases/releases/download/v1.0-beta.2/Le0xMiner-release-public-key.pub
[release]: https://github.com/Le0xDon/le0xminer-releases/releases/tag/v1.0-beta.2
