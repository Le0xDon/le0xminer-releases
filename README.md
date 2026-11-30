# Le0xMiner 1.0 Beta — Discrete Edition

CPU mining for Discrete (XDS) on Ubuntu 22.04 and 24.04 x86-64. Choose SOLO with a local Discrete node and encrypted wallet, or POOL with a public payout address. QUICK selects a compatible CPU profile on first run. Full-PoW kernels use runtime ISA checks.

Mining uses a 2% active-time developer fee. Nominally 49 minutes of user work fund a 60-second fee session. The worker returns to user mining on budget, including when no shares were found.

* [English installation and first run](FIRST_RUN.md)
* [Установка и первый запуск](FIRST_RUN_RU.md)
* [Fee accounting, migration and pool privacy](FEE_POLICY.md)
* [Owner measurements](PERFORMANCE.md)
* [Licensing and corresponding source](licenses/V02_BOUNDARY.md)

The release archive, matching open source and detached Ed25519 signatures are supplied together. Verify the trusted SPKI fingerprint out of band before running the program. This distribution repository has an independent Git history.
