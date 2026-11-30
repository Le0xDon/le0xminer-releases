# Active-time developer fee · Le0xMiner 1.0 Beta

SOLO and POOL use 2% of active full-PoW time. An ordinary grant lasts 60 active seconds. The nominal USER interval is 49 minutes. Each installation independently draws a 0–30 second delay at scheduling boundaries. The next boundary compensates for prior overshoot and jitter. Sync, tuning, connection and job waits do not accrue active time. Concurrent threads contribute the union of their active intervals.

The runtime prepares the fee connection up to 30 seconds before the deadline and requires a ready job before switching. During an outage USER work continues when its backend is ready. Unpaid debt is capped at 900 fee seconds. The fee grant ends on its time budget regardless of shares. SOLO keeps its node and P2P connection. QUICK is the default and a switch reuses the accepted CPU profile.

Upgrade with both runtimes stopped and keep the same state directory. Journals from the previous version are reconciled under its original policy. Lifetime U, F, proof and share counters remain absolute. At the transition, the old outstanding numerator U−99F−forgiveness is multiplied by 49/99, rounded toward zero to integer nanoseconds. New work changes the balance by ΔU−49ΔF, subject to the debt cap. Prior user work is never rebilled at 2%. The separate schema-2 schedule remains available to beta.2 on rollback. On returning to 1.0 Beta only the beta.2 interval is converted. Keep the live ledger through each change.

Status exposes target_percent, lifetime actual_percent, current_policy_actual_percent since the last transition, user_active_ns, fee_active_ns and debt_numerator. Negative debt is credit. average_user_hs_wall is completed USER proofs per elapsed mining-runtime second, including fee periods and switch pauses. Measure install/tuning time separately for a first-launch comparison.

The fee worker uses a random 128-bit identifier stored under ~/.local/state/le0xminer/installation-id. It is shared by SOLO and POOL for that user. Copies of the same home can share an ID. It identifies a worker, not a person or an exact number of running machines. Neither hostname, wallet, CPU nor network address is used to derive the ID. MeshPool can observe the network connection and its public payout worker. Stratum uses plain TCP. Pool shares, PPLNS balance and on-chain payments are separate observations.

## MeshPool

The official FAQ specifies a PPLNS window of 2,000,000 shares. The Discrete API identifies the scheme as Pplns, publishes a 1 XDS payout threshold and port 3358, and omits a numeric per-pool override. The separate MeshDirect scheme shown elsewhere on the site uses a difficulty-based window. A worker can leave while its accepted shares remain in the pool window. A share count alone cannot establish a payment or a miner's eventual return. [MeshPool FAQ](https://pool.meshpool.net/faqs) · [Discrete pool API](https://pool.meshpool.net/v1/pools/discrete-main)
