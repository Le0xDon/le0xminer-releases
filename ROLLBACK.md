# Safe rollback

Before an approved update save the existing unit definitions, executable and
SHA256, CPU/kernel/thread/affinity settings, accepted profiles and original
measurement logs. Keep wallet/password files in their private original location;
do not upload them to central archives. Preserve the old GPL source archive.

1. Stop the current managed runtime through its own control or user service.
   Confirm its current PID/start-ticks/boot identity is gone and workers have
   stopped. Let it write final absolute journals and a SQLite checkpoint.
2. Keep the CURRENT ledger and journals. Restoring an old whole-state snapshot
   would discard or replay newly accumulated U/F. Schema 2 remains compatible
   with the documented 0.1 ledger representation; the migration regression must
   verify nonzero U/F, overshoot credit and counters in both directions.
3. If changing the node binary, stop that exact node service too. Confirm no
   process retains the blockchain database lease. Never run two writers on one
   database. During a normal fee switch the node itself must remain running.
4. Restore the previous version/config/unit and its own accepted CPU profile.
   A new native profile cannot bypass an old executable's fingerprint check.
   Reuse a preserved compatible old profile or explicitly retune.
5. Start the old node and runtime in the correct order. Verify the LIVE process
   identity, fresh status, sync/peers/height/tip and resumed completed-PoW counts.
   Delayed telemetry alone is not evidence that rollback failed.

An interrupted action must resume from observed current version/process state,
not cached PIDs. A failed ledger write/corrupt primary without a valid recovery
source must leave mining stopped; do not enable an unconditional restart loop.
Backups are for recovery with cursor/journal high-water reconciliation, not a
way to reset fees. Genuine hardware power-loss durability is a separate test.

This stage prepares and tests isolated rollback. It does not migrate any working
farm machine or alter official wallet encryption, consensus or serialization.

For RC8 → RC7 → RC8, keep the live schema-2 database, its WAL and journals
in the same private state directory. RC8 adds migration and schedule evidence.
See RC8_ACCOUNTING.md before performing recovery.

For a beta.1 SOLO update or rollback, stop the runtime first and stop the node
second. Switch both binaries to the same signed release. Start the node first
and then the runtime with the existing state directory. Beta.1 checks its node's
lease protocol before granting compute. After a downgrade choose the compatible
profile or run QUICK. Confirm a fresh runtime PID, process start ticks and
increasing USER completed proofs. Keep the current ledger and journals on disk.

## 1.0 Beta build 2 and a large SQLite WAL

Stop the runtime and keep its state directory together, including the database,
its SQLite sidecars, source journals and CPU profile. Start build 2 on that
directory. It validates file ownership, permissions and type, then opens the
database and committed WAL together. It checks SQLite integrity and the
accounting receipts before granting computation. Never remove the WAL or
copy an older database over it to make an earlier build start.

During mining, a separate maintenance connection runs a passive checkpoint
every ten seconds. Status reports the checkpointed frames and frames in the
log under `ledger_wal`. A long-lived external read transaction can hold back
checkpointing. Finish the reader's transaction and allow maintenance to run
again. Before downgrading, stop normally and check that the final truncate
checkpoint completed. If it reports busy, release external readers and
repeat the build-2 start/stop before using the old binary on current state.

The final backup and close receipt cover the committed aggregates, absolute
cursors, fee epoch and process rows. On structural corruption, a missing or
mismatched receipt or a pending recovery journal requires retaining the full
set for recovery. A valid primary with a large WAL needs no backup substitution.
