# Component licenses and source

The additional distribution grant dated 2026-11-18 covers the original Le0xMiner contributions to the native application. Existing 0.1 GPL grants and all third-party copyrights and licenses remain in effect. [Recorded grant and file list](V02_ORIGINAL_ADDITIONAL_GRANTS.json)

## Distributed components

| Component | Origin / rights | Linking and distribution obligation |
| --- | --- | --- |
| Discrete node, wallet, consensus and our node patches | CryptoNote, Bytecoin, Karbo, Discrete and original Le0xMiner additions; GPL-3.0-or-later combined node with per-file LGPL/BSD/MIT terms | Separate executable, corresponding committed source, patches, build scripts and all notices supplied |
| DiscretePower.cpp, consensus.h, PQ wrappers and PqAddress | CryptoNote/Bytecoin/Karbo/Discrete; LGPL-3.0-or-later headers | Replaceable shared library; source and GPL/LGPL texts supplied; modified interface-compatible libraries permitted |
| yespower/yescrypt, three kernels | Colin Percival, Alexander Peslyak, Karbo; BSD notices; original Le0xMiner pair/indices changes | In shared library, retain notices; original glue/patch additions additionally LGPL-3.0-or-later for this library |
| Native-library BLAKE | Monero v0.18.4.0 BSD-3-Clause snapshot, original BLAKE CC0 lineage; original MIT compatibility support | Full snapshot/patch/source/notices supplied; ambiguous legacy Discrete PBKDF2 remains only in the GPL node |
| liboqs and generated configuration | liboqs contributors, implementation-specific authors, MIT/BSD/Apache notices; pinned 0.13.0 snapshot with Discrete deterministic-key patch | In shared library; full source/configuration/patches/notices supplied |
| Library wrappers, dispatch and self-tests | Confirmed original Le0xMiner/Codex contributions | Additional LGPL-3.0-or-later grant for library, preserving original GPL option |
| Native application, scheduling, ledger, transport and original worker logic | Original Le0xMiner/Codex code | [Native application terms](Le0xMiner-Native.txt). Dynamically links the published library ABI and system libraries |
| Python bounded-search helper and deployment tools | Confirmed original contributions, including research provenance in RESEARCH_CONTRIBUTIONS.json | Retain GPL source; non-authoritative setup/offline tuning only |
| SQLite | SQLite authors, public-domain dedication | System shared library; include provenance and system dependency |

The native application supports replacement of the shared PoW library under LGPL section 4(d)(1). Recipients may use an interface-compatible modified library and debug those modifications, including through reverse engineering for that purpose. The release signature identifies the official library. The documented replacement mechanism also accepts a modified library. [Library replacement instructions](../LIBRARY_REPLACEMENT.md)

Node IPC conveys readiness, public chain status, aggregate counters and scoped
compute leases. Wallet/password/seed and resident user signing key remain in
the node. Pool delegated signing keys are distinct and never derived from the
SOLO wallet. The open node remains independently usable under its own license.
The official managed application has no unmanaged production worker command.

The imported `tests/kat.h` belongs to its upstream authors and is LGPL-3.0-or-later. The open-components archive includes `docs/v02/LICENSING_IMPLEMENTATION.md` for the BLAKE provenance and compatibility details. [Third-party notices](THIRD_PARTY_NOTICES.txt) · [GPLv3](GPL-3.0.txt) · [LGPLv3](LGPL-3.0.txt)

The retained fixed-fixture original Discrete benchmark is an additional GPL
executable for SOLO tuning. It retains the original GPL/third-party closure,
including the legacy BLAKE implementation, and is never linked into the closed
application. It cannot accept production jobs or expose proof/signature output.
