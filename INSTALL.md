# Installation, updates and user services

For a first POOL or SOLO session, follow the [English setup guide](FIRST_RUN.md) or [русскую инструкцию](FIRST_RUN_RU.md). The same package runs on Ubuntu 22.04 and 24.04 x86-64. Installation and mining use a normal user account; only installing missing Ubuntu dependencies needs administrator access.

## Build 2 service installer

**Known issue in `v1.0-beta.2`:** the optional `tools/install_native.py activate` command rejects the version name produced by its own `stage` command and exits with:

```text
ValueError: Choose a staged version
```

This happens before the installer changes the active version or starts a service. It affects the documented automated service-activation route. The [foreground POOL and SOLO commands](FIRST_RUN.md) do not use this installer. An already configured service can still be managed with its existing unit.

The error was reproduced from the public archive with SHA256 `226a9fefad836c84c9b87e79426f6e27c06d544b9936140c65566999cfa8eedf`: staging succeeded; activation rejected `1.0-beta.2-f18c26701b18-53ab38d4`. A source correction has been prepared. A corrected, signed package and its actual service activation still need verification before this section can be marked resolved.

For a new installation, use the foreground instructions. Keep the terminal open. Do not edit files inside the signed package to work around the installer; modified files will fail package verification.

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
