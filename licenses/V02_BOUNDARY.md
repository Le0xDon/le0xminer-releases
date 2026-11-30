# 0.2 distribution boundary — source implementation map

The owner's 2026-11-18 instruction authorizes a separate closed native
component only for confirmed original Le0xMiner additions. This is an
additional distribution option for those original contributions, not a
revocation of GPL grants already made for 0.1. All existing 0.1 source and
license grants remain available. No third-party copyright is reassigned.

Component map (final binary/source closure is a release gate):

| Component | Origin / rights | Linking and distribution obligation |
| --- | --- | --- |
| Discrete node, wallet, consensus and our node patches | CryptoNote, Bytecoin, Karbo, Discrete and original Le0xMiner additions; GPL-3.0-or-later combined node with per-file LGPL/BSD/MIT terms | Separate executable, corresponding committed source, patches, build scripts and all notices supplied |
| DiscretePower.cpp, consensus.h, PQ wrappers and PqAddress | CryptoNote/Bytecoin/Karbo/Discrete; LGPL-3.0-or-later headers | Replaceable shared library; source and GPL/LGPL texts supplied; modified interface-compatible libraries permitted |
| yespower/yescrypt, three kernels | Colin Percival, Alexander Peslyak, Karbo; BSD notices; original Le0xMiner pair/indices changes | In shared library, retain notices; original glue/patch additions additionally LGPL-3.0-or-later for this library |
| Native-library BLAKE | Monero v0.18.4.0 BSD-3-Clause snapshot, original BLAKE CC0 lineage; original MIT compatibility support | Full snapshot/patch/source/notices supplied; ambiguous legacy Discrete PBKDF2 remains only in the GPL node |
| liboqs and generated configuration | liboqs contributors, implementation-specific authors, MIT/BSD/Apache notices; pinned 0.13.0 snapshot with Discrete deterministic-key patch | In shared library; full source/configuration/patches/notices supplied |
| Library wrappers, dispatch and self-tests | Confirmed original Le0xMiner/Codex contributions | Additional LGPL-3.0-or-later grant for library, preserving original GPL option |
| Native application, scheduling, ledger, transport and original worker logic | Original Le0xMiner/Codex code; independently reviewed dependency closure required | New native application distribution terms; dynamically links only public library ABI and system libraries |
| Python bounded-search helper and deployment tools | Confirmed original contributions, including research provenance in RESEARCH_CONTRIBUTIONS.json | Retain GPL source; non-authoritative setup/offline tuning only |
| SQLite | SQLite authors, public-domain dedication | System shared library; include provenance and system dependency |

Process separation and translation do not settle copyright. The closed
application may not contain GPL-only third-party implementations. Its dependency
closure must be audited before release; ambiguous required fragments block
closed distribution rather than disappearing notices.

LGPL compliance uses section 4(d)(1), a suitable shared-library mechanism. The
application must operate with a modified interface-compatible library. Library
replacement and reverse engineering for debugging such modifications must be
allowed. Integrity checks must not silently forbid replacement. A replacement
library can change behavior on an administrator's machine; no claim of fee
tamper-proofness against that owner is made.

Node IPC conveys readiness, public chain status, aggregate counters and scoped
compute leases. Wallet/password/seed and resident user signing key remain in
the node. Pool delegated signing keys are distinct and never derived from the
SOLO wallet. The open node remains independently usable under its own license.
The official managed application has no unmanaged production worker command.

Primary texts reviewed: bundled LGPL-3.0 sections 0, 3 and 4, GPL-3.0 and
file-specific notices. This is an engineering compliance map, not a statement
that file relocation changes a license.

The imported tests/kat.h is explicitly LGPL-3.0-or-later; it is not our authored code. See docs/v02/LICENSING_IMPLEMENTATION.md for the BLAKE dependency decision and preserved consensus bit-count semantics.

The retained fixed-fixture original Discrete benchmark is an additional GPL
executable for SOLO tuning. It retains the original GPL/third-party closure,
including the legacy BLAKE implementation, and is never linked into the closed
application. It cannot accept production jobs or expose proof/signature output.
