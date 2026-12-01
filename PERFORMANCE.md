# Benchmark results

Earlier beta builds with saved CPU profiles produced the following aggregate gross hashrates. Each control and candidate used the same set of machines within its comparison.

| Mode and control | Machines | Control H/s | Le0xMiner H/s | Difference |
|---|---:|---:|---:|---:|
| SOLO, standard Discrete | 19 | 25,421.45 | 29,178.27 | +14.78% |
| POOL, MeshMiner | 19 | 24,015.52 | 29,627.91 | +23.37% |
| SOLO, previously tuned Discrete | 16 | 24,365.33 | 24,383.30 | +0.07% |

Build 2 passed 10/10 SOLO restarts, 9/9 POOL restarts and 19/19 checks of persistent profiles and accounting. Aggregate hashrate changed by −0.076% versus the preceding build with identical kernel and thread settings. Five complete fee control cycles recorded 87 accepted developer-fee shares. One isolated session had unconfirmed submissions. A subsequent complete cycle succeeded.

The release charges 2% of active mining time. To measure useful user H/s, divide completed USER proofs by elapsed wall time across complete ordinary fee cycles, including switches and pauses. The gross comparisons above do not predict payouts or performance on another CPU.
