# Le0xMiner 1.0 Beta — Discrete Edition

Le0xMiner mines **Discrete (XDS)** with the **DiscretePower** algorithm on AMD and Intel x86-64 CPUs. SOLO mines through a local Discrete node with an encrypted wallet. POOL mines on MeshPool using a public payout address. The same Ubuntu 22.04 x86-64 package runs on Ubuntu 24.04.

The first run measures full proofs of work and saves a CPU profile. The reference kernel uses SSE2; two optimized variants, `pair` and `indices`, require compatible CPU and OS vector support. The miner checks that support at runtime. Both mining modes charge a **2% developer fee on active compute time**.

[Release downloads](https://github.com/Le0xDon/le0xminer-releases/releases/tag/v1.0-beta.2) · [Инструкция на русском](FIRST_RUN_RU.md) · [Report a problem or benchmark](https://github.com/Le0xDon/le0xminer-releases/issues/new/choose)

## Download, verify and install

**Build 2** is the public pre-release for Ubuntu 22.04 and 24.04 x86-64. [Download the miner](https://github.com/Le0xDon/le0xminer-releases/releases/download/v1.0-beta.2/Le0xMiner-1.0-beta.2-Discrete-Edition-Linux-x86_64-ubuntu22.04-f18c26701b18.tar.gz) · [Corresponding open source](https://github.com/Le0xDon/le0xminer-releases/releases/download/v1.0-beta.2/Le0xMiner-1.0-beta.2-open-components-f18c26701b18-source.tar.gz) · [All release files](https://github.com/Le0xDon/le0xminer-releases/releases/tag/v1.0-beta.2)

Place both archives, [SHA256SUMS](https://github.com/Le0xDon/le0xminer-releases/releases/download/v1.0-beta.2/SHA256SUMS), [SHA256SUMS.sig](https://github.com/Le0xDon/le0xminer-releases/releases/download/v1.0-beta.2/SHA256SUMS.sig) and the [release public key](https://github.com/Le0xDon/le0xminer-releases/releases/download/v1.0-beta.2/Le0xMiner-release-public-key.pub) in one download directory. The binary archive SHA256 is `226a9fefad836c84c9b87e79426f6e27c06d544b9936140c65566999cfa8eedf`. The [signed list of runtime hashes](https://github.com/Le0xDon/le0xminer-releases/releases/download/v1.0-beta.2/RUNTIME_SHA256.json) records the individual files that match the accepted build.

Verify the release signing key's SHA256 fingerprint over its DER-encoded public key through an independently trusted channel. Run this Bash block from the download directory as the user who will mine. It stops before extraction if verification fails.

```bash
(
  set -euo pipefail
  umask 077
  key=Le0xMiner-release-public-key.pub
  fingerprint=$(openssl pkey -pubin -in "$key" -outform DER | sha256sum | cut -d' ' -f1)
  test "$fingerprint" = a95a45fc182f4a6e45c34fbd755de60614f53af631ee169f17c107fd21438ab6
  openssl pkeyutl -verify -rawin -pubin -inkey "$key" -in SHA256SUMS -sigfile SHA256SUMS.sig
  sha256sum --strict -c SHA256SUMS
  install -d -m 700 "$HOME/.local/opt/le0xminer"
  tar --keep-old-files -xzf Le0xMiner-1.0-beta.2-Discrete-Edition-Linux-x86_64-ubuntu22.04-f18c26701b18.tar.gz \
    -C "$HOME/.local/opt/le0xminer"
)
```

Open the extracted directory in each terminal used below. `doctor` reports package integrity, available kernels and CPU resources.

```bash
cd "$HOME/.local/opt/le0xminer/Le0xMiner-1.0-beta.2-Discrete-Edition-Linux-x86_64-ubuntu22.04-f18c26701b18"
./le0xminer doctor
```

## SOLO with a local wallet

Use an existing encrypted **mainnet Discrete mining wallet** created with Discrete wallet tools. Place it at `$HOME/.config/le0xminer/solo.wallet`. Store its password in a separate private file, `$HOME/.config/le0xminer/solo.password`. Your user must own both regular files. Only the local node reads them and holds the signing key. Keep your wallet backup offline.

```bash
install -d -m 700 "$HOME/.config/le0xminer"
chmod 600 "$HOME/.config/le0xminer/solo.wallet" "$HOME/.config/le0xminer/solo.password"
./le0xminer node --mainnet --data-dir "$HOME/.local/share/le0xminer/node" \
  --wallet "$HOME/.config/le0xminer/solo.wallet" \
  --password-file "$HOME/.config/le0xminer/solo.password"
```

Leave the node running. For an existing installation, use its actual node and state directories and stop the previous node before opening the same database. In a second terminal, start managed SOLO from the extracted directory. Mining requires a synchronized node.

```bash
./le0xminer solo --data-dir "$HOME/.local/share/le0xminer/node" \
  --state-dir "$HOME/.local/state/le0xminer/solo"
```

## POOL with a payout address

Save your **full public mainnet XDS address** as a single line in `payout.address`. POOL has no need for a private wallet or password file.

```bash
umask 077
install -d -m 700 "$HOME/.config/le0xminer"
editor "$HOME/.config/le0xminer/payout.address"
./le0xminer pool --address-file "$HOME/.config/le0xminer/payout.address" \
  --state-dir "$HOME/.local/state/le0xminer/pool"
```

The packaged MeshPool connection uses plain TCP. A network intermediary can read or alter jobs and payout logins. Use a network you trust. Accepted shares, credited PPLNS work and a payout transaction are different measurements.

## Tuning and profiles

| Mode | How to select it | What it does |
|---|---|---|
| QUICK | Default | Screens a bounded set of kernels and thread counts. First-run target is 3–5 minutes. |
| FULL | `--tune-mode full` | Measures additional candidates. Target is 10–15 minutes. |
| EXPERT | `--tune-mode expert` | Uses longer confirmation windows for a more detailed search. |
| MANUAL | For example, `--kernel reference --threads 4 --no-autotune` | Uses the requested compatible configuration and retains managed fee accounting. |

Append those flags to the SOLO or POOL command. A compatible accepted profile in the state directory is reused on subsequent starts, reconnects and fee switches. Add `--retune` to request a fresh measurement, for example `--retune --tune-mode full`. CPU topology, affinity, resource limits and compatible binaries matter. Give each machine its own profile. Tuning times vary with the hardware and operating conditions.

## Status, stopping and updates

In another terminal, set `state` to the state directory used to launch that miner.

```bash
state="$HOME/.local/state/le0xminer/solo"   # use .../pool for POOL
./le0xminer status --state-dir "$state"
./le0xminer stop --state-dir "$state"
```

Stopping the runtime stops USER and DEVFEE computation. The separate SOLO node can keep syncing; for a foreground node, stop it with Ctrl-C after the runtime has stopped. For updates, rollbacks or unattended mining, keep the same state directory and follow the user-service instructions. [Installation and systemd](INSTALL.md) · [Rollback](ROLLBACK.md)

## Developer fee

The target is 2% of active full-PoW time. A nominal cycle has 49 minutes of USER computation and 60 seconds of DEVFEE computation. Small scheduling jitter spreads sessions across installations. The ledger stores actual USER and DEVFEE time, debt and credit through restarts. Synchronization, tuning and waiting for jobs are excluded. The SOLO node continues syncing during pool-based fee work. USER and DEVFEE use separate sessions, workers and counters, including when both use the same payout address. Status exposes `user_active_ns`, `fee_active_ns`, `actual_percent` and `average_user_hs_wall`. [Fee policy](FEE_POLICY.md)

## Performance and validation

The owner’s final build-2 regression campaign passed on 19 systems: 10/10 SOLO restarts, 9/9 POOL restarts and 19/19 checks of persistent profiles and accounting. Aggregate hashrate changed by −0.076% versus the preceding build with identical kernel and thread settings. Five complete fee control cycles recorded 87 accepted fee shares. One isolated fee session saw unconfirmed submissions; a subsequent full control cycle succeeded.

An earlier 19-system comparison with saved profiles measured aggregate **gross** gains of 14.78% in SOLO over standard Discrete and 23.37% in POOL over MeshMiner. Those comparisons used earlier builds. Net user work also depends on fees, switching and downtime. For a useful local comparison, divide the change in completed USER PoW by elapsed wall time across whole ordinary fee cycles. [Benchmark tables](PERFORMANCE.md)

## Troubleshooting

| Symptom | What to check |
|---|---|
| Signature or checksum fails | Check that both archives and the signed sums belong to the same build. Obtain a fresh copy from the release page and verify the signing key independently. |
| SOLO waits for work | Check node sync, peers, wallet file ownership and the data directory used in both terminals. Keep only one node writer per database. |
| POOL connects but produces no accepted shares | Check the complete payout address, network reachability, current job and submitted/accepted counters. Share difficulty affects the wait. |
| Profile is incompatible | Check affinity, CPU limits and the installed PoW library. Allow a new QUICK run or select explicit manual settings. |
| Restart reports an SQLite problem | Stop the runtime and preserve the database, WAL, sidecars and journals together. Build 2 opens valid large WALs. A long-lived external reader can delay a checkpoint. Preserve state when upgrading or rolling back. |
| HugeTLB is unavailable | The miner can use ordinary pages. Check actual process memory in status before comparing performance. |

Open a Bug Report or Benchmark Report in Issues. Include the build, CPU, OS, mode and sanitized measurements. Keep wallets, seeds, passwords, payout addresses, raw ledgers and private host details out of public reports.

## Licenses and corresponding source

The separate Discrete node and SOLO benchmark are supplied with matching open source. The PoW library uses a replaceable shared-library interface. The open-components archive includes the sources, patches, build scripts and notices. The native managed application has separate distribution terms. [Component licenses](licenses/V02_BOUNDARY.md) · [Replacing the LGPL library](LIBRARY_REPLACEMENT.md)
