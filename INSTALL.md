# Installation and update scope

Read FIRST_RUN.md and the signed build report. Ubuntu ABI support is only what
that report actually tested. Do not replace glibc. Expected system libraries
are libstdc++/libgcc, libc, libcrypto.so.3 and libsqlite3.so.0; the open node also
uses system resolver/runtime libraries. Python 3.10+ standard modules support
offline tuning and the open node launcher. No executable is downloaded at run
or install time.

First verify the detached signature and pinned public fingerprint, then archive
checksums, extract into a new directory and run `./le0xminer doctor`. All ordinary
mining, tune, status, stop and user-service operations run as the current user.
Use mode 0700 for state/control/config directories; configuration/profile and
wallet/password files must be owner-controlled. Public payout files may be
readable but may not be writable by another user. State paths with unsafe
symlink/writable ancestry are refused with an explicit error.

Keep version directories, configuration, profiles, the node database/wallet and
runtime ledger separate. Never put a state DB inside a replaceable version dir.
Do not delete/restore a stale ledger as a normal update step. Source, wallets,
password files and databases are not copied into central binary packages.

Templates in systemd/ are examples for `systemctl --user`. Review and substitute
the version/config/state paths before use; do not run them as root. The paused
node is a separate service, with control readiness checked before the SOLO
runtime. Sync/job waiting and first tuning are expected states, not failed
service evidence. A fresh PID/start-ticks/boot identity, not an old status file,
is required for process confirmation.

For persistent headless user services, an administrator may need the one-time
bounded step `sudo loginctl enable-linger USER`. Migration from an old system
service may separately require saving/stopping that named old unit. No password
is stored, no blanket NOPASSWD is installed, and ordinary control needs no sudo.

Do not install this RC on the working farm automatically. Preserve 0.1 archives,
units, binary SHA256, profiles, affinity and measurements before an approved
pilot. See ROLLBACK.md; a real lifecycle test is required in addition to unit-file
syntax checks. PPLNS shares, credit and payouts are separate validations.

The default USER units keep the host mount namespace (`PrivateTmp=no`). On
some user systemd managers, `PrivateTmp=yes` also creates a user namespace
where host root appears as overflow UID; strict state ancestry checks then
correctly fail. Private 0700 state directories and no-follow/atomic files remain
mandatory. Do not weaken owner checks or add sudo to work around that failure.
The installer verifies the running `/proc/PID/exe` path and SHA256 against the
selected signed version. A fresh PID alone does not prove a successful upgrade.


Use a private extraction parent, including on shells whose normal umask is 002:

```sh
umask 077
mkdir -p "$HOME/.local/share/le0xminer-downloads/candidate"
chmod 700 "$HOME/.local/share/le0xminer-downloads/candidate"
# After verifying the detached archive checksums/signature:
tar -xzf /absolute/path/Le0xMiner-0.2-...tar.gz \
  -C "$HOME/.local/share/le0xminer-downloads/candidate"
```

For a user POOL service, set `pkg` to the extracted package directory and
`source_bundle` to its matching open-components source archive. The standard
prefix below matches the supplied templates; custom prefixes need explicit
unit substitutions. Write your full PUBLIC payout address in a private file,
then create `$HOME/.config/le0xminer/pool.json` with this structure (replace the
path, never paste a seed/password):
`{"user":{"mode":"pool","address_file":"/absolute/path/payout.address"}}`.
Set its mode to 0600. No private wallet is needed.

```sh
prefix="$HOME/.local/opt/le0xminer"
state="$HOME/.local/state/le0xminer/pool"
mkdir -p "$HOME/.config/systemd/user" "$HOME/.config/le0xminer"
python3 -I -B "$pkg/tools/install_native.py" stage \
  --destination "$prefix" --package "$pkg" --source-bundle "$source_bundle"
cp "$pkg/systemd/le0xminer-pool@.service" "$HOME/.config/systemd/user/"
systemctl --user daemon-reload
python3 -I -B "$pkg/tools/install_native.py" activate \
  --destination "$prefix" --unit le0xminer-pool@pool.service --state-dir "$state"
"$prefix/current/le0xminer" status --state-dir "$state"
systemctl --user stop le0xminer-pool@pool.service
```

Activation starts the explicitly named user unit; this documentation does not
enable it at login automatically. Use `systemctl --user start/restart` after
reviewing configuration. TUNING and synchronization are healthy startup states;
activation confirms the live executable, not an immediate nonzero H/s value.
For an approved update, stage the new signed version, then repeat `activate`
with the same persistent state. To return to the recorded previous version:

```sh
python3 -I -B "$pkg/tools/install_native.py" rollback \
  --destination "$prefix" --unit le0xminer-pool@pool.service --state-dir "$state"
python3 -I -B "$pkg/tools/install_native.py" status \
  --destination "$prefix" --unit le0xminer-pool@pool.service --state-dir "$state"
```

For SOLO use the node and solo templates, an existing encrypted wallet/password
file, matching affinity/resource budgets, and the matching SOLO JSON. Stage
first and review both units. Pass both `--unit le0xminer-solo@NAME.service` and
`--node-unit le0xminer-node@NAME.service` to activation/rollback when changing
the node binary. Only one node may hold that database. An actual node identity
change stops the controller safely; after diagnosing the node failure, explicitly
restart the node/runtime pair. A normal controller restart/fee switch preserves
the node. Headless lingering and stopping a previous system-level service are
separate bounded administrator actions, never a permanent privileged channel.
