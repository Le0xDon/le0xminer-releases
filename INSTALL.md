# Installation and updates

For a foreground POOL or SOLO session, follow the [Quick Start](README.md#quick-start). This page covers optional user services and updates. Ubuntu 22.04 and 24.04 x86-64 use the system glibc, libstdc++/libgcc, libcrypto.so.3, libsqlite3.so.0 and Python 3.10+.

## Keep the existing state when updating

Stop the running miner before switching how it is launched. The executable, state directory and SOLO blockchain database are separate. Reuse the current state directory, including its CPU profile, fee ledger, WAL and journals. For SOLO, also keep the current node data directory, encrypted wallet and password file. Keep a copy of the previous version and unit definitions for [rollback](ROLLBACK.md).

The new POOL example uses `~/.local/state/le0xminer/pool`. If your existing setup uses `~/.local/state/le0xminer/v02-pool` or another path, use that exact path for the service, installer, status and stop commands. The supplied POOL template uses the instance name for both `~/.config/le0xminer/%i.json` and `~/.local/state/le0xminer/%i`. For example, an existing `v02-pool` instance uses its matching config and unit name. For a custom layout, check both `ExecStart` and `ExecStop` before activation.

## Set up a POOL user service

Verify and extract the package using the [signature and checksum instructions](README.md#verify-and-extract). Run the following in Bash from the folder containing the two downloaded archives. For existing services, retain your current configuration and unit overrides.

Save your public payout address as described in the Quick Start. Create `~/.config/le0xminer/pool.json` for a new service and set its permissions to `0600`. Use the absolute path to your actual address file in the JSON.

```json
{"user":{"mode":"pool","address_file":"/absolute/path/to/payout.address"}}
```

```sh
umask 077
prefix="$HOME/.local/opt/le0xminer"
pkg="$prefix/Le0xMiner-1.0-beta.2-Discrete-Edition-Linux-x86_64-ubuntu22.04-f18c26701b18"
source_bundle="$PWD/Le0xMiner-1.0-beta.2-open-components-f18c26701b18-source.tar.gz"
state="$HOME/.local/state/le0xminer/pool"
mkdir -p "$HOME/.config/systemd/user" "$HOME/.config/le0xminer"
python3 -I -B "$pkg/tools/install_native.py" stage \
  --destination "$prefix" --package "$pkg" --source-bundle "$source_bundle"
cp -n "$pkg/systemd/le0xminer-pool@.service" "$HOME/.config/systemd/user/"
systemctl --user daemon-reload
python3 -I -B "$pkg/tools/install_native.py" activate \
  --destination "$prefix" --unit le0xminer-pool@pool.service --state-dir "$state"
"$prefix/current/le0xminer" status --state-dir "$state"
```

To end the session later, run `systemctl --user stop le0xminer-pool@pool.service`.

Activation starts the named unit. Use `systemctl --user start` or `systemctl --user restart` with that unit name for later sessions. Status may show tuning or synchronization before the first completed proof. An administrator can enable lingering for a headless user service with `sudo loginctl enable-linger USER`.

For an update, stage the new signed version and run `activate` with the same unit and state. To return to the recorded previous version, run these commands from the same shell.

```sh
python3 -I -B "$pkg/tools/install_native.py" rollback \
  --destination "$prefix" --unit le0xminer-pool@pool.service --state-dir "$state"
python3 -I -B "$pkg/tools/install_native.py" status \
  --destination "$prefix" --unit le0xminer-pool@pool.service --state-dir "$state"
```

## SOLO user services

For SOLO use the node and solo templates, an existing encrypted wallet/password
file, matching affinity/resource budgets, and the matching SOLO JSON. Stage
first and review both units. Pass both `--unit le0xminer-solo@NAME.service` and
`--node-unit le0xminer-node@NAME.service` to activation/rollback when changing
the node binary. Only one node may hold that database. An actual node identity
change stops the controller safely; after diagnosing the node failure, explicitly
restart the node/runtime pair. A normal controller restart/fee switch preserves
the node. Keep the state, config and wallet directories private. The supplied units retain access to HugeTLB pages already available to your user.
