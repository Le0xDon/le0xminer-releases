# Installation, updates and user services

For a first POOL or SOLO session, follow the [English setup guide](FIRST_RUN.md) or [русскую инструкцию](FIRST_RUN_RU.md). The same package runs on Ubuntu 22.04 and 24.04 x86-64. Installation and mining use a normal user account; only installing missing Ubuntu dependencies needs administrator access.

## Install a user service

Use the helper in **the extracted P1 package** for staging, activation and rollback, including when switching to an older signed version. The original build-2 helper rejected its own stage name. P1 accepts that name and verifies the signed target before switching. The native miner still reports `1.0-beta.2`. P1 is a packaging revision, identified by its archive and signed manifest.

Start with the download-and-verify block in the [English](FIRST_RUN.md#download-and-verify) or [Russian](FIRST_RUN_RU.md) guide. Stop any foreground miner using the same state and, for SOLO, stop any other node using the same database. Run these setup commands as your normal user in one Bash terminal.

```bash
umask 077
prefix="$HOME/.local/opt/le0xminer"
pkg="$prefix/Le0xMiner-1.0-beta.2-p1-linux-x64"
source_bundle="$HOME/.cache/le0xminer/downloads/v1.0-beta.2-p1/Le0xMiner-1.0-beta.2-p1-open-components.tar.gz"
helper="$pkg/tools/install_native.py"
units="$HOME/.config/systemd/user"
cfg="$HOME/.config/le0xminer"
install -d -m 700 "$units" "$cfg"
python3 -I -B "$helper" stage --destination "$prefix" --package "$pkg" --source-bundle "$source_bundle"
```

**POOL.** Prepare `payout.address` as in the first-run guide. For a new installation create `pool.json` with the full absolute address-file path. Keep existing configuration and service overrides when upgrading.

```bash
state="$HOME/.local/state/le0xminer/pool"
unit=le0xminer-pool@pool.service
if [[ ! -e "$cfg/pool.json" ]]; then
  python3 -c 'import json,sys; print(json.dumps({"user":{"mode":"pool","address_file":sys.argv[1]}}))' "$cfg/payout.address" > "$cfg/pool.json"
fi
cp -n "$pkg/systemd/le0xminer-pool@.service" "$units/"
systemctl --user daemon-reload
python3 -I -B "$helper" activate --destination "$prefix" --state-dir "$state" --unit "$unit"
```

**SOLO.** Use this alternative with an existing encrypted mining wallet at `$cfg/solo.wallet` and its separate password file at `$cfg/solo.password` (both mode 0600). A new service instance named `solo` uses the blockchain data directory below. If you already have a node, make the node unit, the runtime's readiness check and the JSON agree on its existing data directory. Startup may wait for sync and tuning.

```bash
state="$HOME/.local/state/le0xminer/solo"
data="$HOME/.local/share/le0xminer/solo"
unit=le0xminer-solo@solo.service
node_unit=le0xminer-node@solo.service
if [[ ! -e "$cfg/solo.json" ]]; then
  python3 -c 'import json,sys; print(json.dumps({"user":{"mode":"solo","data_dir":sys.argv[1]}}))' "$data" > "$cfg/solo.json"
fi
cp -n "$pkg/systemd/le0xminer-node@.service" "$pkg/systemd/le0xminer-solo@.service" "$units/"
systemctl --user daemon-reload
python3 -I -B "$helper" activate --destination "$prefix" --state-dir "$state" --unit "$unit" --node-unit "$node_unit"
```

**Manage your chosen mode.** Use `systemctl --user restart "$unit"` for a runtime restart and `"$prefix/current/le0xminer" status --state-dir "$state"` to check fresh completed USER proofs. To roll back, substitute `rollback` for `activate` in the matching command above. This requires a previously active, staged version. To switch forward again, use the P1 helper and the P1 staged version. Keep the same state directory throughout. `current` is shared by services using a prefix, so stop other active instances before switching versions.

## Keep your existing state

The program, mining state and SOLO blockchain database are separate:

| Data | Keep when updating or rolling back |
|---|---|
| State directory (`--state-dir`) | CPU profile, fee accounting, database, WAL and journals |
| SOLO node data (`--data-dir`) | Existing synchronized blockchain database |
| Wallet and password file | Existing private files at their current paths |
| Pool address file | Your full public payout address |
| User services | Unit files and any local overrides |

The new POOL example uses `~/.local/state/le0xminer/pool`. If you use `~/.local/state/le0xminer/v02-pool` or another directory, keep that exact path for start, status, stop and service commands. The directory name is not the installed product version.

## Update a foreground installation

1. Keep the previous package for rollback. Stop mining with that installation's `stop --state-dir ...` command.
2. For SOLO, stop the node after the miner if you are changing the node executable. Only one node may own the database.
3. Download and verify the new package before extracting it into its own version directory. Keep the existing state and wallet files outside the package directory.
4. Start the new version using the same state, address and node data paths. For SOLO, start the node first and the miner second.
5. Check `status`: the current process should publish fresh information and completed USER work should increase after preparation. A saved profile is reused only when compatible.

Keep the current accounting state if you roll back. Copying an old state snapshot over it can discard work already recorded. See [Rollback and recovery](ROLLBACK.md).

## Manage an existing user service

Use the unit name that you actually installed. For example, these commands apply to an existing `pool` instance:

```bash
systemctl --user status le0xminer-pool@pool.service
journalctl --user -u le0xminer-pool@pool.service -n 50 --no-pager
```

```bash
systemctl --user stop le0xminer-pool@pool.service
```

```bash
systemctl --user start le0xminer-pool@pool.service
```

`restart` stops and starts that same service. It does not retune a compatible profile. Before enabling autostart, confirm that the service's executable, configuration and state paths are correct:

```bash
systemctl --user cat le0xminer-pool@pool.service
systemctl --user enable le0xminer-pool@pool.service
```

Enabling the unit makes it start with the user's systemd manager. For a headless machine to run it without an interactive login, an administrator can separately enable lingering for that user with `sudo loginctl enable-linger USER`. These are two different settings.

SOLO uses a node/runtime pair. Preserve both unit definitions and their matching instance names, wallet paths and node data directory. Stop mining before stopping its node. A normal developer-fee switch leaves the node running.

## Stop using Le0xMiner

- For a foreground session, use `stop` with its existing state directory. For SOLO, then stop the foreground node with Ctrl-C if you also want it shut down.
- For an existing POOL service, `systemctl --user disable --now le0xminer-pool@pool.service` stops it and disables its autostart. Substitute your actual instance name.
- For existing SOLO services, disable and stop the actual SOLO runtime unit first, then its corresponding node unit.

Keep wallet backups, configuration and mining state. The build-2 version-switch helper provides `stage`, `activate`, `rollback` and `status`; it has no `uninstall` command. Package files can be removed separately once no process or service uses that version. There is no need to delete wallet files or accounting state to stop mining.

[First run](FIRST_RUN.md) · [Русская инструкция](FIRST_RUN_RU.md) · [Report a problem](https://github.com/Le0xDon/le0xminer-releases/issues/new/choose)
