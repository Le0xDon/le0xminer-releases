# Replacing the LGPL PoW library

The native application dynamically links `lib/lible0xpow-runtime.so.1` through
its documented C ABI 1. The GPL Discrete node is a separate executable.
Corresponding open source, notices and build scripts accompany the binary as
a separate open-components source archive. Earlier 0.1 GPL grants remain valid.

From the open-components archive, follow the compiler setup in `docs/BUILD.md` before configuring. The guarded Zen 4 objects require a compatible hot-object compiler. To build a generic-only replacement with the system compiler, add `-DLE0X_ZEN4_OBJECTS=OFF` to the configure command.

Build an interface-compatible replacement from the source archive:

```sh
cmake -S . -B build -DLE0X_NATIVE=OFF -DBUILD_TESTING=OFF -DCMAKE_BUILD_TYPE=Release
cmake --build build --target le0xpow_shared --parallel 2
```

Back up the installed library and copy the replacement to
`lib/lible0xpow-runtime.so.1`, or use `LD_LIBRARY_PATH` to select a directory
containing that SONAME. The application requires ABI 1 and correct Discrete
PoW/signature behavior. Its signed-manifest checks explicitly permit modified
LGPL library bytes; application/policy integrity is not used to forbid library
replacement. A changed library invalidates an old CPU profile. Retune or use
explicit compatible manual settings.

Reverse engineering and debugging to debug LGPL library modifications are
permitted by the native application terms. Normal same-user process inspection
is available; `--allow-library-debugging` remains a compatible explicit request.
Debugging can expose delegated pool material to
your debugger. SOLO wallet keys remain in the separate node. You may rebuild
and use the open node independently under its own licenses. These permissions
are not a promise of mining correctness for an incompatible implementation.

The supplied public source includes the exact DiscretePower/PQ code, liboqs,
three kernels, BSD Monero BLAKE source and original compatibility support.
The established bit-count behavior of the Discrete PBKDF2/HMAC calls is
intentional here; changing units changes consensus PoW. Stock Discrete and the
native library must continue to verify each other's full proofs.

This mechanism also means the machine owner can change library behavior.
Signature checks and a local ledger do not make fees unbreakable against that
owner. No condition here revokes prior GPL rights or LGPL replacement rights.
