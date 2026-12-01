# First run on Ubuntu

Use the same signed package for POOL and SOLO on Ubuntu 22.04 and 24.04 x86-64. Before either mode, complete [download, signature verification and extraction](README.md#verify-and-extract). Open the extracted directory in each terminal you use.

**Upgrading?** Use your current state directory for start, status and stop. A fresh directory starts a separate profile and fee ledger. If you already mine with `~/.local/state/le0xminer/v02-pool` or a custom path, keep using it. The examples below use `~/.local/state/le0xminer/pool` for a new POOL installation.

## POOL with a payout address

Save your full public mainnet XDS payout address as a single line in `payout.address`. POOL works without running a Discrete node. QUICK runs automatically on a new installation.

```bash
umask 077
install -d -m 700 "$HOME/.config/le0xminer"
editor "$HOME/.config/le0xminer/payout.address"
chmod 600 "$HOME/.config/le0xminer/payout.address"
./le0xminer pool --address-file "$HOME/.config/le0xminer/payout.address" \
  --state-dir "$HOME/.local/state/le0xminer/pool"
```

In another terminal, `status` shows tuning or mining progress and share counters. Use `stop` to end the session.

```bash
./le0xminer status --state-dir "$HOME/.local/state/le0xminer/pool"
```

```bash
./le0xminer stop --state-dir "$HOME/.local/state/le0xminer/pool"
```

MeshPool uses plain TCP. The public payout address and jobs travel over that connection. A share acknowledged by the pool, PPLNS credit and an on-chain payout are separate events.

## SOLO with a local node

1. Prepare an encrypted **mainnet Discrete mining wallet** with the Discrete wallet tools. Keep a secure backup. The commands below assume your wallet and a separate file containing its password are at the two paths shown. Use your actual paths for an existing wallet. Only the local node needs these files.
2. Start the node in the first terminal. For an existing blockchain database, use its current data directory and stop any previous node that owns it.

```bash
install -d -m 700 "$HOME/.config/le0xminer"
chmod 600 "$HOME/.config/le0xminer/solo.wallet" "$HOME/.config/le0xminer/solo.password"
./le0xminer node --mainnet --data-dir "$HOME/.local/share/le0xminer/node" \
  --wallet "$HOME/.config/le0xminer/solo.wallet" \
  --password-file "$HOME/.config/le0xminer/solo.password"
```

3. Leave the node running. Once it is ready, start SOLO in a second terminal from the extracted directory, using the same node data directory. On first run the miner waits for synchronization, then tunes and starts work.

```bash
./le0xminer solo --data-dir "$HOME/.local/share/le0xminer/node" \
  --state-dir "$HOME/.local/state/le0xminer/solo"
```

4. In another terminal, check progress. You can stop mining and leave the node syncing. To shut down both, stop the miner first, then press Ctrl-C in the foreground node terminal.

```bash
./le0xminer status --state-dir "$HOME/.local/state/le0xminer/solo"
```

```bash
./le0xminer stop --state-dir "$HOME/.local/state/le0xminer/solo"
```

## Tuning and the developer fee

QUICK typically takes **3–5 minutes**, FULL **10–15 minutes**, and EXPERT can take **2 hours or more**. For a fresh FULL search, stop mining and append `--retune --tune-mode full` to the launch command. For MANUAL, append a compatible kernel and thread count, for example `--kernel reference --threads 4 --no-autotune`. Running the original command again reuses a compatible saved AUTO profile. [All tuning modes](README.md#choose-a-tuning-mode)

Both SOLO and POOL target 2% of active mining time. A typical cycle includes 49 minutes of USER work and 60 seconds of DEVFEE work. Tuning, synchronization and job waits are excluded. Status reports active times, the realized fee and useful user H/s. USER and DEVFEE have separate workers and counters even when they use the same public address. [Fee policy](FEE_POLICY.md)

## Troubleshooting

| What you see | What to check |
|---|---|
| Signature or checksum fails | Download both archives and the verification files from the same release using their original filenames. Confirm the key fingerprint independently before retrying. |
| SOLO is waiting | Check node readiness, sync and peers. Confirm both commands use the same node data directory and the node user can read the wallet and password file. |
| POOL has no accepted shares yet | Check the full public address, connectivity, current job and submitted/accepted counters. Share difficulty affects how long the first acceptance takes. |
| QUICK runs again | Check the state directory, binary, library, CPU affinity and resource limits. A change can invalidate the saved profile. |
| Large pages are unavailable | Ordinary pages are supported. Status reports the running process's memory mode. |
| SQLite reports an error on restart | Stop the runtime. Keep its database, WAL and journals together. Follow the [recovery and rollback instructions](ROLLBACK.md). |

[Installation and user services](INSTALL.md) · [Report a problem](https://github.com/Le0xDon/le0xminer-releases/issues/new/choose)
