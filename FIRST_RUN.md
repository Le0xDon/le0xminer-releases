# Le0xMiner — first run

**Ubuntu 22.04 / 24.04 · AMD & Intel x86-64 · 1.0 Beta, Build 2**

[Инструкция на русском](FIRST_RUN_RU.md) · [POOL](#pool-with-a-payout-address) · [SOLO](#solo-with-a-local-node) · [Troubleshooting](#troubleshooting)

One package supports both POOL and SOLO. POOL needs your public XDS payout address. SOLO also needs a local Discrete node and an encrypted mining wallet. Both modes use a **2% active-time developer fee**.

**Updating?** Follow [Installation and updates](INSTALL.md). Use your current state directory for every start, status and stop command. The examples here use `~/.local/state/le0xminer/pool` and `solo` for new installations. An older `v02-pool` or custom directory should keep its existing name.

## Before you start

Use a normal user account. The miner runs without `sudo`. On a minimal Ubuntu installation, install these prerequisites once:

```bash
sudo apt update
sudo apt install ca-certificates curl openssl python3 nano libsqlite3-0 libstdc++6
```

Need a wallet or payout address? Follow the [official Discrete wallet quickstart](https://github.com/discretecoin/discrete/blob/master/README.md#wallet-quickstart-simplewallet). In `simplewallet`, run `address` and copy the **full mainnet `disc1…` address**, including its complete tail. POOL uses that public address. SOLO additionally uses your encrypted mining-wallet file and a separate file containing its password.

## Download and verify

Run this complete block in **Bash**. It downloads about 11 MB from the fixed `v1.0-beta.2` release, verifies the signing key and signed checksums, extracts the miner and runs `doctor`. It does not start mining or compile the source archive.

Compare the pinned key fingerprint with a value obtained from the author through a trusted channel. Keep the original downloaded filenames; the checksum list refers to them.

```bash
(
  set -euo pipefail
  umask 077
  release_url=https://github.com/Le0xDon/le0xminer-releases/releases/download/v1.0-beta.2
  binary=Le0xMiner-1.0-beta.2-Discrete-Edition-Linux-x86_64-ubuntu22.04-f18c26701b18.tar.gz
  source_archive=Le0xMiner-1.0-beta.2-open-components-f18c26701b18-source.tar.gz
  download_dir="$HOME/.cache/le0xminer/downloads/v1.0-beta.2"
  prefix="$HOME/.local/opt/le0xminer"
  install -d -m 700 "$download_dir" "$prefix"
  cd "$download_dir"

  for file in "$binary" "$source_archive" SHA256SUMS SHA256SUMS.sig Le0xMiner-release-public-key.pub; do
    curl --fail --location --show-error --retry 3 --proto '=https' --proto-redir '=https' \
      --output "$file" "$release_url/$file"
  done

  key=Le0xMiner-release-public-key.pub
  fingerprint=$(openssl pkey -pubin -in "$key" -outform DER | sha256sum | cut -d' ' -f1)
  test "$fingerprint" = a95a45fc182f4a6e45c34fbd755de60614f53af631ee169f17c107fd21438ab6
  openssl pkeyutl -verify -rawin -pubin -inkey "$key" -in SHA256SUMS -sigfile SHA256SUMS.sig
  sha256sum --strict -c SHA256SUMS

  pkg="$prefix/${binary%.tar.gz}"
  if [ ! -d "$pkg" ]; then
    tar --keep-old-files -xzf "$binary" -C "$prefix"
  fi
  "$pkg/le0xminer" doctor
)
```

Continue when signature verification succeeds, both archives show **OK**, and `doctor` reports **`package_integrity.verified: true`**. If this exact version is already extracted, the block verifies that existing copy with `doctor`. It does not overwrite it. An error stops the block; use the [troubleshooting table](#troubleshooting) before proceeding.

Prefer browser downloads? The [release page](https://github.com/Le0xDon/le0xminer-releases/releases/tag/v1.0-beta.2) has the same five files. The separate open-components archive contains source and build scripts; it is included in the signed checksum list. GitHub's automatic **Source code** links are snapshots of the distribution repository.

## POOL with a payout address

Run this block. In `nano`, paste your full public mainnet XDS address on a **single line**. Press **Ctrl-O**, **Enter**, then **Ctrl-X**. You can substitute your preferred editor for `nano`.

```bash
(
  set -euo pipefail
  umask 077
  miner="$HOME/.local/opt/le0xminer/Le0xMiner-1.0-beta.2-Discrete-Edition-Linux-x86_64-ubuntu22.04-f18c26701b18/le0xminer"
  install -d -m 700 "$HOME/.config/le0xminer"
  nano "$HOME/.config/le0xminer/payout.address"
  test -s "$HOME/.config/le0xminer/payout.address"
  chmod 600 "$HOME/.config/le0xminer/payout.address"
  "$miner" pool --address-file "$HOME/.config/le0xminer/payout.address" \
    --state-dir "$HOME/.local/state/le0xminer/pool"
)
```

Leave this terminal open. The default QUICK tuning usually takes 3–5 minutes, then mining starts with the saved profile. For unattended operation, use the [user-service instructions](INSTALL.md).

Open a second terminal to check progress:

```bash
miner="$HOME/.local/opt/le0xminer/Le0xMiner-1.0-beta.2-Discrete-Edition-Linux-x86_64-ubuntu22.04-f18c26701b18/le0xminer"
"$miner" status --state-dir "$HOME/.local/state/le0xminer/pool"
```

During tuning, ordinary USER mining has not started. After tuning, completed USER work should increase. Submitted and accepted shares appear as qualifying work is found; the time to the first accepted share depends on difficulty and speed. A normal DEVFEE interval is followed by an automatic return to USER.

To stop:

```bash
miner="$HOME/.local/opt/le0xminer/Le0xMiner-1.0-beta.2-Discrete-Edition-Linux-x86_64-ubuntu22.04-f18c26701b18/le0xminer"
"$miner" stop --state-dir "$HOME/.local/state/le0xminer/pool"
```

Restart with the same POOL command and state directory. Editing the address file again is unnecessary. A compatible saved profile is reused.

MeshPool uses plain TCP. Use a network you trust. Accepted shares, PPLNS credit and wallet payouts are separate events.

## SOLO with a local node

Use an existing encrypted **mainnet Discrete mining wallet**, or create one with the [official wallet tools](https://github.com/discretecoin/discrete/blob/master/README.md#wallet-quickstart-simplewallet). Keep a secure backup. A public payout address alone cannot start SOLO mining.

The example expects two existing files:

- `~/.config/le0xminer/solo.wallet` — your encrypted mining wallet;
- `~/.config/le0xminer/solo.password` — a private text file containing its password.

If your files live elsewhere, substitute their actual paths. The local node reads them. The commands do not create or import a wallet.

**First terminal — start the node:**

```bash
(
  set -euo pipefail
  miner="$HOME/.local/opt/le0xminer/Le0xMiner-1.0-beta.2-Discrete-Edition-Linux-x86_64-ubuntu22.04-f18c26701b18/le0xminer"
  test -s "$HOME/.config/le0xminer/solo.wallet"
  test -s "$HOME/.config/le0xminer/solo.password"
  chmod 600 "$HOME/.config/le0xminer/solo.wallet" "$HOME/.config/le0xminer/solo.password"
  "$miner" node --mainnet --data-dir "$HOME/.local/share/le0xminer/node" \
    --wallet "$HOME/.config/le0xminer/solo.wallet" \
    --password-file "$HOME/.config/le0xminer/solo.password"
)
```

For an existing blockchain database, use its current data directory and stop the previous node that owns it. Only one node may use a database at a time. A new node needs time and disk space to synchronize before mining.

**Second terminal — start SOLO with the same node data directory:**

```bash
miner="$HOME/.local/opt/le0xminer/Le0xMiner-1.0-beta.2-Discrete-Edition-Linux-x86_64-ubuntu22.04-f18c26701b18/le0xminer"
"$miner" solo --data-dir "$HOME/.local/share/le0xminer/node" \
  --state-dir "$HOME/.local/state/le0xminer/solo"
```

The miner waits for synchronization, runs QUICK if needed, then starts USER work. Check progress from another terminal:

```bash
miner="$HOME/.local/opt/le0xminer/Le0xMiner-1.0-beta.2-Discrete-Edition-Linux-x86_64-ubuntu22.04-f18c26701b18/le0xminer"
"$miner" status --state-dir "$HOME/.local/state/le0xminer/solo"
```

Increasing completed USER work confirms computation. Finding a SOLO block is probabilistic; a short run without a block does not mean the miner is stuck.

To stop:

```bash
miner="$HOME/.local/opt/le0xminer/Le0xMiner-1.0-beta.2-Discrete-Edition-Linux-x86_64-ubuntu22.04-f18c26701b18/le0xminer"
"$miner" stop --state-dir "$HOME/.local/state/le0xminer/solo"
```

This stops mining and leaves the node syncing. To shut down both, stop the miner first, then press **Ctrl-C** in the node terminal. Restart with the same wallet, node data and state paths.

## Tuning and profiles

Append these options to your `pool` or `solo` launch command:

| Mode | Options | Typical tuning time |
|---|---|---|
| QUICK | Default | 3–5 minutes |
| FULL | `--tune-mode full` | 10–15 minutes |
| EXPERT | `--tune-mode expert` | 2 hours or more |
| MANUAL | For example, `--kernel reference --threads 4 --no-autotune` | No tuning |

To search again when a compatible profile already exists, stop mining and add `--retune` with the selected tuning mode. Otherwise the saved profile is reused. Times depend on the CPU and resources available; a longer search does not guarantee a faster result. Tuning is separate from blockchain synchronization and ordinary user mining.

## Developer fee

Both modes target **2% of active mining time**: nominally 49 minutes of USER work and 60 active seconds of DEVFEE. Sync, tuning and job waits do not accrue active time. The miner returns to USER automatically and keeps its saved profile.

USER and DEVFEE have separate workers and counters even when the payout address is the same. To compare useful user hashrate, use completed USER proofs over the full elapsed time of ordinary fee cycles. [Full fee policy](FEE_POLICY.md)

## Troubleshooting

| What you see | What to check |
|---|---|
| A required command is missing | Install the prerequisites above. Use Bash for the download block. |
| Signature or checksum fails | Use files from the same release with their original names. Confirm the signing-key fingerprint. Do not continue after a failed check. |
| An extracted copy fails `doctor` | Keep the error text and check the package path. The setup block leaves existing files untouched; it does not repair a modified copy. |
| SOLO is waiting | Check node synchronization, peers, wallet paths and the matching node data directory. |
| POOL has no accepted shares yet | Check the full address, connectivity, current job and submitted/accepted counters. A growing completed-work count is different from an accepted share. |
| QUICK runs again | Confirm the state directory. Changes to the binary, library, CPU affinity or resource limits can invalidate a profile. |
| Large pages are unavailable | Ordinary pages are supported. Status reports the running process's actual memory mode. |
| SQLite reports an error on restart | Stop the runtime. Keep the database, WAL and journals together. Follow [recovery and rollback](ROLLBACK.md). |

[Background services, updates and stopping use](INSTALL.md) · [Report a problem](https://github.com/Le0xDon/le0xminer-releases/issues/new/choose)
