# Le0xMiner 1.0 Beta — Discrete Edition (build 2)

Linux x86-64 CPU mining for Discrete/XDS only. POOL is the simplest first run.
Other coins, Windows and GUI are not implemented. Do not replace a working
farm installation before the controlled A/B acceptance described in the report.

Verify SHA256SUMS.sig with the independently trusted release public key, then
`sha256sum -c SHA256SUMS`. Extract the binary archive into a new directory.
Use a private mode-0700 extraction parent (see INSTALL.md).
The supplied public key alone does not establish trust; independently compare
its SHA256 SPKI fingerprint:
`a95a45fc182f4a6e45c34fbd755de60614f53af631ee169f17c107fd21438ab6`.

```sh
openssl pkey -pubin -in Le0xMiner-release-public-key.pub -outform DER | sha256sum
openssl pkeyutl -verify -pubin -inkey Le0xMiner-release-public-key.pub \
  -rawin -in SHA256SUMS -sigfile SHA256SUMS.sig
sha256sum -c SHA256SUMS
```

From the extracted directory:

```sh
./le0xminer doctor
umask 077
mkdir -p "$HOME/.config/le0xminer" "$HOME/.local/state/le0xminer/v02-pool"
# Write your FULL PUBLIC mainnet disc1... payout to this file with your editor.
editor "$HOME/.config/le0xminer/payout.address"
./le0xminer pool --address-file "$HOME/.config/le0xminer/payout.address" \
  --state-dir "$HOME/.local/state/le0xminer/v02-pool"
```

First run preflights the configuration and CPU resources, performs bounded
fixed-fixture full-PoW tuning if no compatible profile exists, saves its
result, then starts managed mining. Tuning does not accrue USER or DEVFEE
active time and cannot submit useful mining work. Accepted profiles are reused
through restart/reconnect/fee switching. The selected setting is the best
confirmed among tested configurations; inconclusive trials retain the baseline.
QUICK is the default first-run mode, with a target of 3–5 minutes. FULL
(`--tune-mode full`) extends the search, typically within 10–15 minutes.
EXPERT (`--tune-mode expert`) uses the original 150-second confirmations and
45-second warmups by default. Request a new measurement explicitly with
`--retune` or `tune`. `status` reports TUNING while preparation runs.

```sh
./le0xminer status --state-dir "$HOME/.local/state/le0xminer/v02-pool"
./le0xminer stop --state-dir "$HOME/.local/state/le0xminer/v02-pool"
```

Manual mode is explicit and retains the managed 2% fee:

```sh
./le0xminer pool --address-file "$HOME/.config/le0xminer/payout.address" \
  --state-dir "$HOME/.local/state/le0xminer/v02-pool" \
  --kernel pair --threads 4 --no-autotune
```

Unsupported AVX2 selection falls back safely to reference SSE2. A changed
CPU/ISA/topology/affinity/resource budget/application/library makes an old
profile incompatible. Auto mode preserves the old file before retuning;
`--no-autotune` requires a compatible profile or explicit manual settings.

For SOLO, start the separate open Discrete node paused, using only paths to an
existing encrypted wallet and its private password file. The seed/password
itself is never a CLI parameter or RPC field:

```sh
./le0xminer node --mainnet --data-dir "$HOME/.local/share/le0xminer/node" \
  --wallet /private/path/mining.wallet --password-file /private/path/wallet-password
```

In another terminal, start managed SOLO with its default QUICK profile search.
Use the same node data directory and retain the runtime state directory across updates.

```sh
./le0xminer solo --data-dir "$HOME/.local/share/le0xminer/node" --state-dir "$HOME/.local/state/le0xminer/solo"
./le0xminer status --state-dir "$HOME/.local/state/le0xminer/solo"
./le0xminer stop --state-dir "$HOME/.local/state/le0xminer/solo"
```

The node and runtime must use the same assigned CPU affinity and compatible
resource budgets. The node continues P2P and synchronization during fees.
Stopping the runtime pauses mining and scrubs its resident node signing key;
the separate node service remains running. No second node may share its DB.

MeshPool currently publishes TCP pool.meshpool.net:3358 without confirmed TLS.
A network attacker can replace traffic/jobs/login; HTTPS dashboards do not
protect this connection. Accepted shares, PPLNS credit and an on-chain payout
are separate outcomes. See SECURITY.md and BUILD_REPORT.md for measured limits.

SOLO tuning waits for local synchronization, then uses the retained GPL fixed-
fixture original Discrete PoW benchmark (`bin/le0x-solo-bench`). POOL tuning
uses the native replaceable library. Both use full PoW, produce only synthetic
counts, and exclude tuning from U/F. These are synthetic measurements, not a
claim of live SOLO H/s; validate the selected settings in the live observation
window before accepting a farm deployment. The original benchmark's legacy
0.1 help label does not change the managed application's 1.0 Beta version. It has
no network, wallet, arbitrary-job or production mining interface.
### Bounded runs and readiness

With `--seconds 5`, the five-second interval starts after the current runtime
has recorded its first completed USER proof. The default startup budget for a
bounded run is 60 seconds after profile selection. Set `--startup-timeout N`
for a different startup budget (1–600 seconds). A missing proof by that
deadline exits with an error and leaves the accounting intact. Ordinary
unbounded runs continue waiting for a synchronized node or a valid pool job.

For a benchmark, use a fresh `status` with `telemetry_fresh: true`,
`readiness.confirmed: true` and the launcher PID and start ticks. The accepted
profile appears in `profile`. The USER completed count must be greater than
`session_counter_baseline.user_completed`. For SOLO the nested `node` identity
identifies the separate PoW process.

One public address can receive both USER and DEVFEE payouts. The defaults are
`le0x-user` and a persistent, randomly generated `le0x-f-…` for DEVFEE. Use distinct worker
names for a shared address. Status reports a local connection ID for each worker
under `pool_sessions`; `results.user` and `results.fee` count their shares.
