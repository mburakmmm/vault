# NOX Compiler, Stdlib & Tooling Limitations Observed in VAULT

> **Current Validated Toolchain:** `noxc 2.9.11` (`305c3a605f955d6998d1b64e5b0efe28b135a594`, `zig 0.16.0`, `x86_64-windows`, `ReleaseFast`)  
> **Previous Baseline:** `noxc 2.0.123` → `noxc 2.1.186` → `noxc 2.2.38`  
> **Last Updated:** 2026-12-14

This document tracks NOX compiler, standard-library, runtime, and CLI limitations encountered during **VAULT** development, clearly separating **items resolved up to NOX `2.9.11`** from **active constraints still present in `2.9.11`**.

---

## 1. Active Limitations Remaining in `noxc 2.9.11`

### 1.1 `Exception` Subclasses Must Call `super().__init__(msg)` and Must Not Redeclare Inherited Fields
- **Observed Bug (`core/errors.nox`, `env/parser.nox`):** `core.nox` defines `Exception` with built-in fields `self.message: str`, `self.line: int`, and (`v2.2.22+`) `self.cause: str`. Declaring a subclass like `class ConfigError(Exception): message: str` *without* `super().__init__(msg)` caused:
  - Under `2.1.186`: `err.to_string()` read an uninitialized base `Exception.message`, printing `None`.
  - Under `2.2.38`: slot offset mismatch / uninitialized ARC pointer read `err.message` crashed with Windows **`0xC0000005` (`EXIT=5`)** on `cli_test.nox`.
- **Mandatory Convention:** Every `Exception` subclass MUST invoke `super().__init__(msg)` first and MUST NOT redeclare `message`, `line`, or `cause` (use distinct names such as `env_line` for `.env` line numbers since `raise` overwrites `self.line`).

### 1.2 `__all__` Rejects Module Constants & Re-Exports (`noxc 2.2.38`)
- **Observed (`vault.nox`, `PROBE-16`):** Declaring `__all__: list[str] = ["VERSION", ...]` in `vault.nox` fails compilation with:
  - `type error (UndefinedFunction): __all__ of module 'vault' lists 'VERSION', which is not a function or class defined there`.
  - Conversely, omitting a constant like `VERSION` from `__all__` causes external imports `from vault import VERSION` to fail with `'VERSION' is not part of the public API of module 'vault'`.
- **Workaround:** Enforce `__all__` on leaf function/class modules (`core/merge.nox`, `core/builder.nox`, `reload/bus.nox`) and omit `__all__` on constant/facade modules (`vault.nox`, `core/errors.nox`, `cli/main.nox`).

### 1.3 `nox.json.pos_int` Collapses Float Literals (`1.0` → `1`)
- **Observed (`sources/json.nox`):** Probing `{"flt": 1.0}` with `nox.json.pos_int(jv, p)` returned `int(1)` instead of distinguishing `1.0` as `float`.
- **Workaround:** Traverse containers and non-number scalars with zero-allocation `nox.json.pos_*`, and for `pos_kind == 2` delegate to `pos_value` + `nox.json.number_text()` so `"1.0"` stays `VAL_FLOAT` while `9007199254740993` stays `VAL_INTEGER`.

### 1.4 Optional (`T | None`) Narrowing Rules
- **Observation (`PROBE-03`):** Scalar `int | None` fields or non-narrowed comparisons outside `if x is not None:` / `and` / pointer-attr checks require assigning to a local or explicit `is not None` guard before field/method access (generator `is not None` narrowing was fixed in `v2.9.2`).

### 1.5 Multi-Line Parenthesized Imports & `noxclibs` Portability
- **Note:** Keep `sources/json5.nox` (`nox.yyjson`), `schema/pcre2.nox` (`nox.pcre2` requiring `dynamic_code`), and `sources/fast_hash.nox` (`nox.xxhash`) out of `vault.nox` so `import vault` links zero `noxclibs.a` C libraries (`nox:native: "false"`). Also preserve Windows case-insensitive Win32 `_putenv_s` vs POSIX case-sensitive env semantics (`tests/env_process_test.nox` & `sources/files.nox`).

### 1.6 `nox.process.Command` POSIX Bare-Name `PATH` Lookup (`ProcessError`)
- **Observed (`tests/cli_test.nox` on Linux x64, Linux ARM64, macOS ARM64):** `runtime/stdlib_shims/process.zig` (`v2.2.38`–`v2.9.11`) passes `snapshotEnv` to `std.process.run`'s `.environ_map`, but Zig's `Threaded.spawnPosix` resolves bare `argv[0]` (`"noxc"`) via `t.environ.string.PATH` on the shared `http_client.sharedClientIo()` (`Environ.empty`), falling back to `default_PATH` (`/usr/local/bin:/bin:/usr/bin`). Binaries installed under `$HOME/.nox-lang/bin` therefore fail with `ProcessError` on POSIX even when `PATH` contains them (Windows `CreateProcessW` searches `PATH` and passed).
- **Workaround:** Resolve executable paths (`resolve_noxc()` in `tests/cli_test.nox` via `$HOME/.nox-lang/bin/noxc` / `PATH` + `nox.fs.is_file`) and pass the explicit path to `Command(...)`.

### 1.7 LLVM Backend Requires `clang` on `PATH` (`v2.2.212+`)
- **Observed (`noxc 2.9.11`):** Starting in `v2.2.212`, `noxc` no longer falls back to `zig cc` for local LLVM compilation and requires `clang` on `PATH` (LLVM-MinGW on Windows). Without `clang`, `--backend qbe` works as the supported alternative.

---

## 2. Historical NOX `2.1.186` Limitations Resolved by NOX `2.2.38`

| Former `2.1.186` Limitation | Upstream NOX Resolution | Integrated in VAULT `v1.2.0` |
| :--- | :--- | :--- |
| No HTTP socket pinning / SNI split | `nox.http.request(..., connect_ip=, ca_file=)` (`v2.1.195–196`), `nox.tls.connect(..., connect_ip=)` (`v2.2.1`), `nox.safehttp` (`v2.2.1`, `v2.2.25`) | **`PinnedHttpTransport`** (`providers/remote_http.nox`) + RFC 6454 origin redirect stripping (`NET-PIN-UPSTREAM` unblocked!) |
| No built-in DNS resolver (`nslookup` subprocess) | `nox.dns.resolve(host, timeout_ms, doh_url)` (`v2.1.195`, `v2.2.4`) + `nox.ip` (`v2.2.1`) | **`SystemDnsResolver`** uses native `nox.dns.resolve` + `nox.ip.is_global_text` |
| No symmetric encryption in `nox.crypto` | `aead_seal`/`aead_open` + `*_bytes` (XChaCha20-Poly1305, ChaCha20-Poly1305, AES-GCM, `v2.1.195–2.2.1`) | **`secrets/sealed.nox`**, **`sources/sealed.nox`**, `ConfigBuilder.with_sealed_file()` |
| No OS env enumeration (`nox.os.environ()`) | `nox.os.environ()` & `env_names()` (`v2.1.195`) | **`ProcessEnvSource.from_prefix()`** & `ConfigBuilder.with_env_prefix()` |
| Nested `noxc run` Windows `FileNotFound` (`Command`) | Parent env snapshot in `nox.process.Command` (`v2.2.0-rc.2`) | Restored live subprocess CLI isolation checks in `tests/cli_test.nox` |
| `noxc publish --help` submitted `--help` as `<repo>` | Fixed CLI arg handling (`v2.1.195`) | Verified in `2.2.38` tooling notes |
| `noxc sbom` emitted `nox:native="true"` for `"bin"`-only pure-NOX pkgs | Fixed (`v2.1.195`) | Verified on `2.2.38` & `2.9.11`: `"nox:native": "false", "nox:bin": "true"` |
| List alias growth stale reference after reallocation | Stable list header handle (`v2.2.43`) | Alias `ys = xs` now observes `xs.append(...)` across reallocations |
| No cross-worker event/generation wakeup primitive | `nox.atomic.Event` (`v2.9.0`) | `SharedConfigBus.wait_for_update()` & `pulse()` on publish (`reload/bus.nox`) |
| No SIMD byte-scanning helpers in `nox.strings` | `index_of_byte`, `byte_slice` (`v2.9.4`) | `.env` NUL-byte and `=` delimiter scanning in `env/parser.nox` |
| No streaming file SHA-256 or POSIX `chmod` | `nox.crypto.sha256_file` (`v2.8.2`), `nox.fs.set_mode` (`v2.2.198`) | `compute_file_sha256_hex()` / `verify_file_sha256()` & `write_sealed_file()` (`0600`) |
| `noxc publish` required CLI flags for metadata | Declarative `nox.json` + `--dry-run --json` (`v2.8.0`) | Full metadata + `"publish": {"ref": "v{version}"}` in `nox.json` |
| Upstream QBE 1.3 `phicopyref` miscompile on amd64 | Patched QBE 1.3 + `noxc` selftest guard (`v2.9.1`) | Enforced automatically before QBE compilation in `noxc 2.9.11` |
