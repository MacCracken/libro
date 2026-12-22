# Libro — Claude Code Instructions

> **READ `DEPS-PATTERN.md` AT REPO ROOT BEFORE TOUCHING BUILD OR
> RELEASE.** libro ships to downstream Cyrius projects via a
> committed `dist/libro.cyr` produced by `cyrius distlib`. That
> is the only distribution contract. Patra is the reference.
> Do not invent alternatives.

## Project Identity

**Libro** (Italian: book) — Cryptographic audit chain — tamper-proof SHA-256 hash-linked event logging and verification

- **Type**: Cyrius library (single-file compilation via `include`)
- **License**: GPL-3.0-only
- **Version**: 2.15.0 (2026-12-21)
- **Language**: [Cyrius](https://github.com/MacCracken/cyrius) 6.7.24 (pin in `cyrius.cyml` `cyrius = "..."` field)
- **Genesis repo**: [agnosticos](https://github.com/MacCracken/agnosticos)
- **Philosophy**: [AGNOS Philosophy & Intention](https://github.com/MacCracken/agnosticos/blob/main/docs/philosophy.md)
- **Standards**: [First-Party Standards](https://github.com/MacCracken/agnosticos/blob/main/docs/development/applications/first-party-standards.md)
- **Recipes**: [zugot](https://github.com/MacCracken/zugot) — takumi build recipes

## Consumers

Ten repos pin `[deps.libro]` directly (verified 2026-10-28 against the sibling checkouts' `cyrius.cyml`): agnostic, argonaut (audit), bote (storage), cyrius-yeomans-descent, daimon (audit), kybernet, nein, phylax, stiva (container lifecycle), t-ron. **aegis no longer pins libro** — it reaches it through nein. **sigil and ark do NOT consume libro** — an earlier list claimed they did.

## Current State

- **Source**: 21 library modules in `[lib] modules` + 2 opt-in modules (`src/tpm_anchor.cyr` behind `-D LIBRO_TPM`, `src/tsa_verify.cyr` behind `-D LIBRO_TSA`); `cyrius deps` resolves stdlib + sigil + patra (agnosys dropped at the agnosys → agnodrm decomposition — TPM now sourced from sigil ≥ 3.9.0)
- **Benchmarks**: 46 across three binaries (`libro_core.bcyr` 23 + `libro_io.bcyr` 20 + `libro_proof.bcyr` 3 — split under cc5 5.4.2's then-16384 fixup-table cap, which cyrius 6.2.0 made growable; `libro_proof` gained `proof_to_json_25` in 2.7.2 once cyrius 6.1.23 cleared the long-standing bench-context hijack)
- **Fuzz**: 1 harness (`fuzz/fuzz_libro.fcyr`, 15 targets)
- **Tests**: 1736 default / 1748 with `-D LIBRO_TPM` / 1786 with `-D LIBRO_TSA` / 1798 with both (all pass)
- **Binary**: 691,624 B default (2.15.0, measured; 845,184 B with `tsa`; 597,872 B at 2.14.0; 584,264 B at 2.13.0; 542,480 B at 2.11.4, 994,328 B at 2.11.3). Capacity headroom: `fn_table 3982 / 131072`, `identifiers 101206 / 8388608`, `var_table 1548 / 1048576` (`CYRIUS_STATS=1`). **libro's library modules call no bayan function** (the canonical-JSON hasher has its own decoder, `json_str_decode` in `src/entry.cyr`); only `fuzz/fuzz_libro.fcyr` calls `json_parse`. The 452 KB drop at 2.11.4 is the toolchain: cyrius 6.7.21 (DC-7) drops globals and literals only dead code names, so the ~307 KB of `lib/unicode/` tables that bayan's `# Requires` pulled in are gone (`string_data` 400,629 → 41,799), and sigil 3.14.0 stopped `sigil-mldsa` requiring bayan at all. 2.11.3's source on the new pins builds to 516,008 B. See quirk #9 for the auto-include mechanism (always isolate binary-size probes OUTSIDE the project dir).
- **Distribution artifact**: committed `dist/libro.cyr` + `dist/libro.deps` sidecar — produced by `cyrius distlib`, ~9.3k lines. Since cyrius 6.6.18 the bundle opens with a compile-verified `# Requires` block and the sidecar lists only the stdlib leaves the bundle needs beyond what sigil's and patra's own `# Requires` blocks bring (`hashmap` alone since 2.10.7). CI diffs both files. See `DEPS-PATTERN.md` for the contract.

## Dependencies

- **sigil** — SHA-256, Ed25519, ML-DSA (+ hybrid), hex. Pulled as a THIN sub-surface, NOT the monolithic `dist/sigil.cyr` (2.8.0): `[deps.sigil]` = `dist/sigil-mldsa.cyr` + `src/{sha_ni,sha256,hex}.cyr`; TPM (`tpm_seal`/`unseal`/`detect`) behind the optional `tpm` feature (`[deps.sigil_tpm]`). Constant-time compare (`ct_eq*`) comes from stdlib `lib/ct.cyr`, not sigil. See quirk #9. ⚠ **The two sigil tags differ: `[deps.sigil]` 3.14.9, `[deps.sigil_tpm]` 3.13.15.** From 3.14.9 on, sigil inlines an unguarded `log.cyr` into its bundles, so `sigil-mldsa` + `sigil-tpm` at one tag declare `const _SIGIL_LOG_MAX` twice, a hard error (3.14.10 too; filed with sigil 2026-12-21). The mix shares one name, `_sigil_random_fill`; compare every top-level name of the two bundles again before moving either tag, and **build default, `tpm`, `tsa` and `tsa,tpm` before calling a sigil bump done**, since CI does. ⚠ **`[deps.sigil_tsa]` is 3.14.8**: eight source modules (CMS, X.509, RSA, ECDSA) for `src/tsa_verify.cyr`, and from 3.14.9 two of them include `src/log.cyr`, a path only sigil has. 3.14.9 changed no answer in them. sigil's `cms_verify` reads a time of 0 as "skip the dates"; libro's one gate before it refuses anything below 1. sigil 3.14.9 also makes `lib/sakshi.cyr` a required leaf, harmless here since libro's enum is `LIBRO_ERR_*` (quirk #8).
- **patra** — SQL-backed storage (pinned v1.17.3 via `[deps.patra]` tag; resolved into `lib/patra.cyr` by `cyrius deps` from upstream `dist/patra.cyr` — `lib/` is gitignored, the tag pin is the contract). Both need the `O_NOFOLLOW` / `O_DIRECTORY` stdlib symbols of cyrius ≥ 6.6.4. **The sigil tag must equal the sigil version the pinned cyrius folds** (6.7.24 folds 3.14.9, the tag). Through cyrius 6.6.10 a consumer that also listed the `sigil` fold (bote) compiled both in one unit, and 3.13.x changed the arity of the ML-DSA sponge helpers — libro 2.10.3's 3.12.18 thin set against the 3.13.4 fold was 5 arity errors in bote. From 6.6.11 the resolver keeps the fold over a thin profile of a stdlib leaf, so such a consumer compiles only the fold, and libro's tag decides only the sigil commit its lock pins. The patra tag equals the patra version the pinned cyrius folds (6.7.24 folds 1.17.3), so the vendored `lib/patra.cyr` is the fold byte for byte and libro tests the same patra bote gets through `dist/libro.cyr`. No `path` line is committed in `cyrius.cyml`. Since cyrius 6.7.6 a default resolve ignores one and builds the tag (with a hint); `CYRIUS_LOCAL=<dep>` builds the sibling checkout into `build/local-deps/lib/`, leaving `lib/` and the lock untouched. **`patrastore_open` refuses before `patra_init()` has run** (2.10.8, `_ps_patra_ready`). Since 2.11.1 it asks patra's public `patra_initialized()` (patra ≥ 1.16.1), so `src/` reads no private patra global. patra 1.16.1 also made `patra_open` refuse in that state on its own, so the suite's `_ps_patra_ready` assertions, not the open assertions, are what pin libro's guard. The test clears patra's private `_patra_inited` to simulate the state.
- **sakshi** — structured tracing (Cyrius stdlib)

No external deps beyond the Cyrius toolchain.

## Build & Test

```bash
# Build (DCE matches CI/release)
CYRIUS_DCE=1 cyrius build src/main.cyr build/libro

# Run tests — expect "1736 passed, 0 failed"
./build/libro

# Benchmarks (three binaries — cc5 fixup table limit forced the core/io split
# in 1.2.0; libro_proof.bcyr was added to host proof-path benches without
# pushing the others over the cap)
CYRIUS_DCE=1 cyrius build benches/libro_core.bcyr  build/libro_bench_core  && ./build/libro_bench_core
CYRIUS_DCE=1 cyrius build benches/libro_io.bcyr    build/libro_bench_io    && ./build/libro_bench_io
CYRIUS_DCE=1 cyrius build benches/libro_proof.bcyr build/libro_bench_proof && ./build/libro_bench_proof

# TPM opt-in build — expect "1748 passed, 0 failed".
# Needs the `tpm` feature on BOTH commands: `cyrius deps` to resolve the
# optional [deps.sigil_tpm] fold, and `cyrius build` to compile it in.
# Omit it from `deps` and the build fails with `undefined variable 'TPM_SHA256'`.
# One benign `duplicate fn '_sigil_random_fill'` warning is expected here.
#
# ⚠ A bare `cyrius deps` does NOT undo this — corrected 2026-08-12, measured.
# It leaves lib/sigil_tpm_sigil-tpm.cyr in place, so the lock carries ONE extra
# entry; committing there records a lock the DEFAULT build does not use. Only a
# full re-sync restores the honest count. Read the "N deps locked" line to
# confirm: the invariant is that a `--features tpm` resolve is exactly one MORE
# than a clean full re-sync — do not memorise the literal, it moves with the
# stdlib snapshot. At cyrius 6.7.24 the honest default is 128 and tpm is 129.
# CI runs `cyrius deps` alone (no full sync) and sees 61 / 62. Since 6.7.18 a
# bare `cyrius deps` after a tpm resolve says so itself: "1 file in lib/ is
# outside the declared footprint", naming lib/sigil_tpm_sigil-tpm.cyr. Since 6.6.20 the
# lock also keeps the sigil_tpm commit pin once recorded (3 commit-pinned, not
# 2); `rm cyrius.lock && cyrius deps` gives the clean default lock.
cyrius deps --features tpm
CYRIUS_DCE=1 cyrius build --features tpm -D LIBRO_TPM src/main.cyr build/libro_tpm && ./build/libro_tpm
rm -rf lib && cyrius lib sync --full && cyrius deps   # restores the thin, tpm-free default

# TSA opt-in build — expect "1786 passed, 0 failed" (1798 with tpm too:
# --features tsa,tpm -D LIBRO_TSA -D LIBRO_TPM). Same re-sync afterwards.
cyrius deps --features tsa
CYRIUS_DCE=1 cyrius build --features tsa -D LIBRO_TSA src/main.cyr build/libro_tsa && ./build/libro_tsa

# Fuzz
CYRIUS_DCE=1 cyrius build fuzz/fuzz_libro.fcyr build/fuzz_libro && timeout 10 ./build/fuzz_libro

# Format + lint — per-file. cyrfmt reads only argv[1] and silently ignores the
# rest, so `cyrfmt --check src/*.cyr` only ever checks the FIRST glob entry and
# exits 0 with the others unformatted (that gate sat green over five unformatted
# files until 2.8.6). Always loop.
for f in src/*.cyr; do cyrfmt --check "$f" || echo "unformatted: $f"; done
for f in src/*.cyr; do cyrius lint "$f"; done
```

## Development Process

### P(-1): Scaffold Hardening (before any new feature work)

Defined in the first-party standards
[example_claude.md §P(-1)](https://github.com/MacCracken/agnosticos/blob/main/docs/development/applications/example_claude.md).
TL;DR: read roadmap + CHANGELOG + open issues → clean build + lint + tests
→ baseline benchmarks → internal deep review → external research → security
audit (file findings in `docs/audit/YYYY-MM-DD-audit.md`) → additional tests
from findings → post-review benchmarks → docs audit → repeat if heavy.

### Work Loop (continuous)

1. Work phase — roadmap item, feature, bug fix
2. Build check: `CYRIUS_DCE=1 cyrius build src/main.cyr build/libro`
3. Test: `./build/libro` — must report `0 failed`
4. Lint + format: per-file loops over `src/*.cyr` (see Build & Test — the glob form is a no-op)
5. Bench additions for new code
6. Run benchmarks, compare to baseline
7. Audit — perf, memory, security, correctness
8. Docs — CHANGELOG, roadmap, ADRs if applicable
9. Version sync — `VERSION`, `cyrius.cyml`, CHANGELOG header (`scripts/version-bump.sh`)
10. Back to step 1

### Task Sizing

- **Low/Medium**: batch freely — multiple items per cycle
- **Large**: one change at a time, verify each
- **If unsure**: treat as large

### Key Principles

- **Tests + benchmarks + fuzz are the way.** Numbers or it didn't happen.
- **Own the stack.** No deps beyond the Cyrius toolchain.
- **No magic.** Every op is measurable, auditable, traceable.
- **Sakshi tracing.** All key operations instrumented via sakshi (stderr profile).
- **`fl_alloc` for structs with individual lifetimes; `alloc` for long-lived collections.**
- **`alloc_used()` counts the bump heap only.** `fl_alloc` blocks live in the freelist's own mappings, invisible to it: every hash kept two of them (hasher + SHA-256 context) through 2.11.3 while a test asserted "a streaming append allocates NOTHING" from `alloc_used()`. To count freelist blocks, turn on poison mode (`fl_poison_enable()`), which lists every block handed out, and read `fl_live_count()` before and after (`_t_fl_live_begin` / `_t_fl_live_end` in `src/main.cyr`). Measure both before claiming a path keeps nothing. Since 2.14.0 hashing keeps nothing for any `details`: keep it that way (`test_canonical_hash_keeps_nothing`).
- **A PatraStore handle carries a lock (2.15.0).** Every public `patrastore_*` takes it; every `_ps_*` in `src/patra_store.cyr` expects it held unless its comment says otherwise; it is not held while a caller's visitor runs. patra's own lock does not cover a read on a handle another thread writes, nor anything inside a transaction, so a new function that calls patra without `_ps_lock` loses entries under threads and passes every single-threaded test.
- **An error from a writer does not say "not stored".** `patrastore_append` answers `PATRA_ERR_IO` when the row is written and the sync fails. Recovery asks `patrastore_has` before `chain_rewind`.
- **When a reader gets stricter, run its writer's extreme values through it.** 2.15.0's `chain_import` refused what `chain_export` still wrote (a capacity of 10^18, a negative one, a word as `prev_hash`), found only in review.
- **`details` is the one preimage field with no length in front.** `_entry_sound` (`src/entry.cyr`) is what keeps a number there from borrowing a digit from `agent_id`: algorithm `sha256`, `prev_hash` empty or a hash. Do not loosen either; `docs/audit/2026-12-21-audit.md`, finding 1, has the proof.
- **`str_from` / `str_new` wrap pointers, they don't copy.** If the cstr comes from an ephemeral buffer (patra result set, file-read buffer), copy before wrapping. See `_ps_copy_cstr` in `src/patra_store.cyr` and Finding 1 of `docs/audit/2026-04-19-audit.md`.
- **`match` is a reserved keyword** — don't use as a variable name.
- **Globals for workaround state.** cc3 clobbered locals across calls; cc5 is better but not perfect. When in doubt, global.

## Project Structure

```
src/main.cyr            Entry point — 324 test functions (1736 assertions; 1748 TPM, 1786 TSA) +
                        21 module includes (+ tpm_anchor / tsa_verify behind their defines)
src/*.cyr               Library modules (21 files: error, hasher, entry, verify,
                        query, retention, chain, store, export, review, merkle,
                        signing, anchoring, timestamping, proof, kernel_audit,
                        file_store, chain_io, patra_store, streaming, proof_json)
                        + src/tpm_anchor.cyr, src/tsa_verify.cyr (opt-in)
benches/libro_core.bcyr 23 core benchmarks (crypto/chain/merkle/sign/batch/streaming append/timestamp)
benches/libro_io.bcyr   20 i/o benchmarks (export/review/anchor/stream/filestore/patrastore/order index)
benches/libro_proof.bcyr 3 proof-path benchmarks (build unsigned/signed + to_json)
dist/libro.cyr          Consumer distribution artifact (cyrius distlib)
fuzz/fuzz_libro.fcyr    Fuzz harnesses (no-crash assertions)
tests/                  patra_uninit.cyr — standalone PatraStore-before-patra_init repro, run in CI
                        ts_tokens.cyr — RFC 3161 fixtures made by OpenSSL, included by the suite,
                        fuzz and the core bench
                        tsa_tokens.cyr — signed tokens and forgeries, -D LIBRO_TSA only
lib/                    Vendored Cyrius stdlib + patra v1.17.3 bundle
build/                  Compiled binaries (gitignored)
scripts/version-bump.sh Syncs VERSION + cyrius.cyml
docs/                   Architecture, guides, compliance, ADRs, audit reports
```

## Documentation Structure

```
Root files (required):
  README.md, CHANGELOG.md, CLAUDE.md, CONTRIBUTING.md,
  SECURITY.md, CODE_OF_CONDUCT.md, LICENSE, VERSION,
  cyrius.cyml

docs/ (required):
  architecture/overview.md — module map, data flow, consumers
  development/roadmap.md — completed, backlog, future
  guides/quickstart.md — getting started
  guides/testing.md — test + benchmark guide
  guides/integration.md — consumer patterns

docs/ (when earned):
  audit/YYYY-MM-DD-audit.md — security audit reports
  adr/ — architecture decision records
  development/threat-model.md, dependency-watch.md
  compliance/standards-mapping.md
```

## CI / Release

- **Toolchain pin**: `cyrius` field inside `cyrius.cyml` (currently `cyrius = "6.7.24"`). CI and release workflows extract it via `grep -E '^cyrius[[:space:]]*=' cyrius.cyml | sed ...` — no separate toolchain file, no hardcoded version strings in YAML.
- **Manifest**: `cyrius.cyml` (was `cyrius.toml` through v1.0.4; renamed in 1.1.0 to match first-party convention).
- **DCE**: every `cyrius build` in CI and release runs with `CYRIUS_DCE=1`. Binary size is a release metric.
- **Tag filter**: release workflow triggers on `tags: ['[0-9]*']` — semver-only.
- **Version-verify gate**: release asserts `VERSION == cyrius.cyml version == git tag` before building.
- **Docs gate**: CI verifies VERSION matches cyrius.cyml and appears as `[x.y.z]` heading in CHANGELOG.

## DO NOT

- **Do not commit or push** — the user handles all git operations (commit, push, tag)
- **NEVER use `gh` CLI** — use `curl` to GitHub API only
- Do not add dependencies beyond the Cyrius toolchain
- **No raw `syscall(N, …)` anywhere** — not the x86_64 number, not the symbolic `SYS_*` number issued raw. Call the stdlib wrapper: `sys_*` (`lib/syscalls*.cyr`), the `x*` family in `lib/io.cyr` (`xlseek`, `xflock`), `random_bytes`, `eprint`, `clock_epoch_secs`. A raw number hard-codes one target's ABI (228 returns ns in a register on arm64 macOS; 8 is `dup` on agnos; 60 exits only on x86_64). CI gate "No raw syscalls" fails the build on any hit in `src/`, `benches/`, `fuzz/`, `tests/`; 2.10.2 + 2.10.3 removed the last 19.
- Do not skip benchmarks before claiming performance improvements
- Do not commit `build/`
- Do not hardcode Cyrius version in CI YAML — read the `cyrius = "..."` field from `cyrius.cyml`
- **Do not write history into `cyrius.cyml`.** It is a manifest, not a ledger or a changelog. Comments there state present rules only (why an order matters, why a dep is thin or optional); version narratives, incident write-ups, dated measurements and cross-references belong in CHANGELOG, this file or `docs/audit/`. Cleaned 234 → 139 lines at 2.10.2.

## Known Cyrius Compiler Quirks (6.7.24)

> ## ⚠️ BIG NOTE — sigil needs `lib/thread_local.cyr` before it (or SIGILL)
>
> **2.8.0 update:** libro no longer pulls `lib/sigil.cyr` (the monolith) —
> `[deps.sigil]` is the thin set `dist/sigil-mldsa.cyr` + `src/{sha_ni,sha256,hex}.cyr`
> (see quirk #9). The TLS crypto_scratch lives in **`sigil-mldsa`**, so the
> rule below now reads "thread_local before `sigil-mldsa`." In `src/main.cyr`
> the thin folds are **auto-included** via `[deps.sigil]` (no explicit include),
> and manifest order — `[deps] stdlib` (with `thread_local`) is declared before
> `[deps.sigil]` — keeps thread_local first. The **harnesses still `include`
> explicitly**, in the thin form, right after their own `lib/thread_local.cyr`.
> The SIGILL rule and "always run the suite" guidance are unchanged.
>
> Since 2.7.1 (sigil 3.6.0), `lib/thread_local.cyr` **must be in scope
> before the sigil crypto folds** (in `src/main.cyr` it's included right
> after `thread.cyr`, and listed in `[deps] stdlib`). sigil 3.6.0's
> `crypto_scratch` banks per-thread crypto working arrays over cyrius
> 6.0.52 TLS and calls `thread_local_init/get/set`. **Omit it and the
> binary LINKS FINE but SIGILLs at runtime** (exit 132, zero output) —
> it does NOT fail to compile, so a build-only check won't catch it.
> Always run the suite, not just build. If a future stdlib/sigil bump
> reintroduces a bare SIGILL on startup, a missing TLS-prerequisite
> include is the first suspect.
>
> **This applies to EVERY harness that includes `lib/sigil.cyr`, not
> just `src/main.cyr`.** The three benches (`benches/libro_*.bcyr`),
> the fuzz harness (`fuzz/fuzz_libro.fcyr`), and the standalone repro
> `tests/patra_uninit.cyr` each need their own
> `include "lib/thread_local.cyr"` before `lib/sigil.cyr` — they don't
> inherit main.cyr's. They went un-updated from 2.7.1 until **2.7.4**,
> when sigil 3.7.14 first exercised the TLS `crypto_scratch` path those
> harnesses hit and CI's bench/fuzz **run** step started core-dumping
> (build was always clean — the tell is `warning: undefined function
> 'thread_local_init/set/get'` in the build log just before the SIGILL).
> When adding a new sigil-using harness, copy main.cyr's
> `thread.cyr → thread_local.cyr → … → sigil.cyr` ordering.
>
> *(Resolved, for history: the `-D LIBRO_TPM` per-file `#derive` cap —
> see quirk #4. cyrius 6.0.53 raised it 64 → 512, so `tpm_anchor` is
> back to `#derive(accessors)` and the 2.6.5 hand-written-accessor
> workaround is gone as of 2.7.1.)*

> ## ⚠️ BIG NOTE — 2.8.12 is the LAST preimage change; 2.8.11's is superseded
>
> 2.8.11 changed the entry preimage and the Merkle construction. **2.8.12
> changes the preimage again AND changes the tree-head signature**, because no
> consumer had picked 2.8.11 up yet and breaking once more while it was free
> beat leaving a third break for later. Nothing pre-2.8.12 verifies. After this
> release the canonical form and the signature cover everything they claim to.
>
> What 2.8.12 added to the format: canonical-JSON **string** normalization
> (decode + minimal re-escape, keys sorted by decoded form), **number**
> normalization to an exact plain decimal (`1` == `1.0` == `1e0` == `10e-1`),
> surrogate pairs decoding to real UTF-8 instead of CESU-8, an empty `details`
> no longer colliding with the literal `null`, and
> `tree_head_digest(root, tree_size, timestamp, algorithm)` as what gets signed.
>
> ⭐ **The lesson from round 2, worth more than any single fix: most of what it
> found was introduced by round 1.** A release that repairs 26 defects at once
> is itself a large unreviewed change. Two shapes recurred — *a fix applied to
> most instances of a class* (escaping four of ten fields; fixing inclusion
> proofs but not consistency proofs or anchors) and *a new mechanism carrying
> the old one's flaw* (`_merkle_tag` reintroducing the process-global buffer
> that the same release had just removed from `hash_field`). Neither is caught
> by a green suite. **Audit the fix, not just the bug.**
>
> ⚠ **A surviving mutation means the TEST is wrong, not that the fix is
> unnecessary.** Four survived in this cycle and every one was a vacuous test:
> comparing a function against itself, asserting order-independence where a
> reversed comparator also passes, exercising only the branch with a shorthand,
> and an input rejected earlier than the guard under test. Two more were
> *ineffective* — mutating an initializer the next line overwrites, or an inner
> check an outer one still catches. Read what the mutation actually did before
> concluding anything.

> ## ⚠️ BIG NOTE — 2.8.11 changed the hash preimage; pre-2.8.11 chains do not verify
>
> Four fixes in 2.8.11 alter what goes into an entry hash and a Merkle root:
> `hash_algorithm` joined the entry preimage as step 9, the canonical-JSON
> hasher now rejects malformed `details` instead of silently skipping bytes,
> Merkle gained RFC 9162 `0x00`/`0x01` domain separation, and `merkle_build`
> promotes an odd trailing node instead of duplicating it. **A chain written by
> libro ≤ 2.8.10 will not verify against 2.8.11**, and neither will proofs,
> anchors or tree-head signatures over it. There is no migration path — the old
> preimage was unsound. Consumers re-export and re-anchor.
>
> ⭐ **What this cost to find, and the transferable lesson:** the canonical-JSON
> collision (`{"a":1}`, `{ZZZZ"a":1}`, `{"a":1 JUNK}`, `{"a" 1}` and
> `{"a":1}XXXXXXX` all hashing identically) survived 521 green assertions
> because **every in-tree `details` was produced by libro itself**. The hasher
> was never fed anything it had not written. If a parser is only ever tested on
> its own output, its tolerance is untested by construction — feed it junk.
>
> The same trap, on the encode side, held until 2.12.0: every RFC 3161 request
> libro built carried one byte of its nonce, and the only test checked that the
> request started with `0x30`. **Test an encoder against another
> implementation's bytes** (`tests/ts_tokens.cyr` is OpenSSL's), not its shape.
>
> ⚠ **Adding `hash_algorithm` to the preimage immediately turned PatraStore
> red**, exposing a latent bug: `patrastore_append` bound the column with
> `strlen()` on a `Str` fat pointer, so column 9 had held garbage on every
> INSERT since the column existed. Making a field load-bearing is a good way to
> find out nobody was checking it.

> ## ⚠️ BIG NOTE — the CI raw-offset gate scans COMMENTS, unanchored
>
> `.github/workflows/ci.yml`'s raw-offset allowlist greps for
> `(load64|store64)\(<ident>` with no anchoring, so **prose inside a `#`
> comment matches**. Writing `load64(p + 72)` or `store64(_hf_lebuf, len)` in an
> explanatory comment fails the gate on an unregistered param name. Hit twice
> while writing 2.8.11's comments. Describe the operation in words, or use a
> name already in that file's allowlist. `distlib`'s scan of `cyrius.cyml` for
> bracketed `deps.NAME` headers had the same unanchored shape through cyrius
> 6.6.19; 6.6.20 anchored it, and the matching manifest rule was dropped in
> 2.10.7.
>
> Stack buffers are exempt: `store64(&lebuf, len)` starts with `&`, which the
> gate's `[a-zA-Z_]` character class does not match, so it is skipped entirely.

Most cc3-era workarounds documented in earlier libro versions are now resolved.
Quirks still worth knowing:

1. **Local variable clobbering** — still possible across deeply nested call chains. Not a guaranteed bug, but if a local's value looks wrong after a function call, try promoting it to a global as a workaround. Several `_ps_*` globals in `src/patra_store.cyr` exist for this reason.
2. **Freelist vs bump allocator discipline** — `fl_alloc` + `fl_free` for individually-freed structs; `alloc()` for long-lived collections. Mixing them is correct but easy to reason about wrong.
3. **Single-pass compiler** — forward references across function boundaries work via fixups (a table that grows on demand since 6.2.0; 16384 in 5.4.2), but include order still matters for type/struct visibility.
4. **Per-file `#derive` struct cap — now 512 (was 64; raised in 6.0.53).** A single compilation unit (main.cyr + all its `include`s, flattened) may carry at most **512** `#derive(...)` structs. libro is nowhere near that. *History:* through 6.0.51 the cap was **64**, and libro's `-D LIBRO_TPM` build (agnosys's 39 `#derive` + libro's 27 + a derived `tpm_anchor`) tripped it, so 2.6.5 hand-wrote `tpm_anchor`'s accessors. 6.0.53 raised the cap to 512 (verified: 512 builds, 513 fails `error: too many #derive structs in one file (max 512)`), and 2.7.1 restored `#derive(accessors)` on `tpm_anchor` and dropped the workaround. *Footnote:* 2.6.5 originally mis-attributed the 64-cap failure to the separate 256-entry type/struct *table* cap (6.0.51 raised that one to 1024); the `#derive` cap was always the real blocker. Upstream record: cyrius `docs/development/issues/2026-06-03-derive-struct-cap-64-is-real-tpm-blocker.md` (resolved by the 64 → 512 raise); original mis-attribution archived at `archived/2026-05-28-type-table-256-cap-silent-fail.md`.
5. **TLS-backed stdlib modules must precede their consumers.** `lib/thread_local.cyr` (cyrius ≥ 6.0.52) installs per-thread storage via the CPU thread-pointer register; modules that bank state over it (sigil 3.6.0's `crypto_scratch`) must be `include`d *after* it. Wrong order links cleanly but SIGILLs at first use. See the BIG NOTE above.
6. **A missing `include` is now a HARD ERROR (cyrius ≥ 6.1.35).** Earlier toolchains soft-skipped an `include` whose file was absent; 6.1.35 aborts the build with `error: cannot open include file: <path>`. This surfaced in the 2.7.3 bump. sigil's `dist/sigil.cyr` *inlines* the sha_ni / aes_ni modules but **intentionally** retains an opt-in `include "src/sha_ni.cyr"` / `include "src/aes_ni.cyr"` — libs are opt-in: a source-tree consumer that includes only `src/sha256.cyr` relies on that line to pull in the hardware-dispatch infra. In sigil 3.7.8 those opt-in includes were **unguarded**, so inside the bundle (where the file is absent from the fold) they soft-skipped on 6.1.23 but hard-error on 6.1.35. **Fix is the sigil 3.7.10 bump** — it `#ifndef`-guards them (`_SIGIL_SHA_NI_INCLUDED` / aes_ni marker) and `#define`s the marker where the bundle inlines the module, so the redundant include self-skips. This is the correct fix for the dual consumption model, not a workaround — there is no distlib bug. If a future dep bump reintroduces `cannot open include file: src/*.cyr`, the dep shipped an *unguarded* opt-in include — bump the dep to a guarded release, don't vendor the missing file.
7. **stdlib `bayan` / `ganita` carves (cyrius 6.1.25+).** The 6.1.x line consolidated standalone stdlib modules into bundled dists: **`bayan`** absorbs `json` / `bigint` / `base64` / `csv` / `toml` / `cyml` / `u128`; **`ganita`** absorbs `matrix` / `linalg` / `math_advanced`. The old single-module files (`lib/json.cyr`, `lib/bigint.cyr`, …) no longer ship in the snapshot, so `include "lib/json.cyr"` fails (see quirk 6). libro `include`s `lib/bayan.cyr` and lists `"bayan"` in `[deps] stdlib` (2.7.3). Each bundle carries a `_compat.cyr` shim forwarding the **legacy `json_*` / `bigint_*` names**, so call sites need no change — but the shim is a deprecation-window courtesy; prefer the canonical `bayan_*` prefix for new code.
8. **Bare `ERR_*` error-enum names — duplicate-symbol warning (6.2.11) → namespace lint note (6.4.x) → RESOLVED by the 2.8.2 `LIBRO_ERR_*` rename.** libro's `src/error.cyr` enum was originally bare `ERR_*` (`ERR_IO`, `ERR_INTEGRITY`, …). (a) **6.2.11 linker** emitted `warning: duplicate symbol '<NAME>' redefined with conflicting value (last definition wins)` when the ported **agnosys** error enum defined the same names — benign; each resolved consistently within a build. **agnosys was dropped at the agnosys → agnodrm decomposition (TPM now sourced from sigil), so that specific collision is gone** and the warning no longer fires. (b) **6.4.x lint** emitted a `note` on `src/error.cyr:5-6` proposing leaf libs prefix their enum (`LIBRO_ERR_*`) to avoid the flat enum-const namespace reserved for the sakshi base logger (proposal `2026-07-11-error-enum-namespace-lint-gate`) — informational only (a `note`, CI lint non-fatal). **2.8.2 acted on it: renamed the enum `ERR_* → LIBRO_ERR_*`** across `src/error.cyr` (the `LibroErr` enum + its two internal constructors), `src/kernel_audit.cyr`, and `src/main.cyr` test call sites (19 refs total). `src/error.cyr` now lints with **0 warnings**. patra's `PATRA_ERR_*` constants are a separate namespace and were left untouched — the rename was word-boundary-anchored (`\bERR_`), so `PATRA_ERR_*` (preceded by `_`, a word char) never matched. **Correction to this note's pre-2.8.2 wording:** the rename did **not** touch the CI raw-offset allowlist. That `ALLOW[src/error.cyr]="e"` entry (and the `check_offset_bound src/error.cyr e error 6` bound) register the `error` **struct**'s param name and 6-field layout — unrelated to the enum constants. If a future dep re-introduces the same flat `ERR_*` collision, prefix its enum too.
9. **`cyrius build` auto-includes every active `[deps.*]` module — so a monolithic dep dist bloats EVERY binary. (This is why 2.8.0 thinned sigil: 14 MB → 724 KB.)** In a project dir, `cyrius build <anyfile>` auto-includes (deduped against explicit includes) all resolved `[deps.NAME] modules` DIST bundles — a bare zero-include `fn main` in the libro tree pulls the whole crypto/store surface. So a fat dep dist lands in the binary whether or not `src/*.cyr` includes it. libro used to pull the monolithic `dist/sigil.cyr`, whose inlined **x509/RSA/authenticode** path carries **~13 MB of static `.bss`** (bignum tables) libro never calls → `build/libro` was ~14 MB. **Diagnosing this is subtle: build EVERY isolation test OUTSIDE the project dir** (e.g. `/tmp`, no `cyrius.cyml`), or the manifest auto-include silently pulls the full surface into your "control" build and every measurement reads identical (~13 MB). Ground truth (clean, no manifest): `prelude` = 73 KB `.bss`, `prelude + full sigil.cyr` = 13.04 MB, `prelude + sigil-sha` sub-bundle = 75 KB, `prelude + sigil-mldsa` = 74 KB — i.e. the 13 MB is entirely the x509/RSA fold, not the sha/ed25519/mldsa libro uses. **Fix (2.8.0):** `[deps.sigil]` pulls only `dist/sigil-mldsa.cyr` + `src/{sha_ni,sha256,hex}.cyr`; TPM behind the optional `tpm` feature. Two gotchas that fall out of the auto-include model: (a) the optional dep is skipped entirely with the feature off — that is how the default build stays tpm-free; (b) main.cyr must NOT explicitly `include` the thin sigil folds, or `cyrius distlib` writes them into `dist/libro.deps` as *stdlib leaves* (it only treats a fold as a named dep when its basename equals the dep name), and a downstream `cyrius deps` then errors *"dep libro requires 'sigil-mldsa' but it is not in the cyrius stdlib"*. Rely on the `[deps.sigil]` auto-include instead (manifest order keeps `thread_local` before sigil, so the SIGILL rule still holds). Surfaced + fixed in 2.8.0 (6.4.62).

### Resolved (stop treating as bugs in 5.4.2)

- `\r` escape sequence — **works** since 4.x. Don't hand-emit byte 13.
- Negative literals `-1`, `-N` — **work** since 3.10.3. No need for `(0 - N)`.
- Compound assignment `+=`, `-=`, `*=`, etc. — **work** since 3.10.3.
- Undefined functions — now a **compile-time error**, not a silent NULL stub (was Bug #26 source).
- 256-initialized-global cap — **removed**.
- Fixup table cap — **raised to 16384** (was 8192), and **growable since 6.2.0**.
- 256-entry type/struct table cap — **raised to 1024** in 6.0.51 (was 256). Distinct from the per-file `#derive` cap in quirk 4; was never the TPM-build blocker.
- Per-file `#derive` cap — **raised to 512** in 6.0.53 (was 64). This *was* the real `-D LIBRO_TPM` blocker; the 2.6.5 `tpm_anchor` hand-written-accessor workaround was removed in 2.7.1. See quirk 4.
- **Constant-fold arithmetic (`_cfo` rewind class) — fixed across 6.4.74 / 6.4.80 / 6.4.81.** Through 6.4.79 a constant expression in the PEXPR tier (`+ - & | ^`) **silently discarded its left operand** whenever a literal subtraction produced a *negative* intermediate: `1 - 2 + 3` evaluated to `5`, `1 - 2 | 3` to `3`. Non-negative intermediates were always right, so it hid — 40 of 400 systematic 3-term expressions were wrong at 6.4.79, with every upstream gate green. 6.4.74 fixed the same mechanism one tier down (`PARSE_TERM`, 17 sites), 6.4.80 the PEXPR tier (16 sites), 6.4.81 a fourth occurrence under struct operator overloading. **libro was never affected** — a comment/string-stripped scan of `src/`, `benches/` and `fuzz/` at the 2.8.3 bump found zero expressions of the failing shape, and the suite reported an identical 502/514 either side. Worth remembering as a *method* note: the bug was found by running the compiler, not reading it, and a passing suite was not evidence — if you ever suspect miscompiled arithmetic, grep for the expression **shape**, don't trust the tests.
- **`fn_table` > 8192 side-table corruption + the 1/4-cleared DCE `live[]` bitmap** — P0, fixed in 6.4.75; the fn_table ceiling now reports against 32768. libro sits at `fn_table 2167 / 32768` (`CYRIUS_STATS=1`), so it was never in range, but any harness that grows past 8192 fns on a pre-6.4.75 toolchain had non-deterministic DCE and six corrupt fn-indexed tables.
- **Silent-semantics fixes in the 6.7.x line — libro never affected.** Three compile-clean changes that alter what existing code computes: (a) before 6.7.3 the lexer **dropped a lone `!`**, so `if (!ok)` ran as `if (ok)`; (b) 6.6.10–6.7.8 the run-time constant fold **dropped a unary `-` on a named constant** (enum or `const`) **or any unary `~`** when an operator and an integer literal followed — `-K + 10` was 15, `~5 * 2` was 10 (fixed 6.7.9; a unary minus on a literal, `-1 + x`, was always right); (c) 6.7.9 stopped a typed `*T` pointer's element step leaking through operators (`(p & ~7) + 1`). A comment- and string-stripped scan of `src/`, `benches/`, `fuzz/` and `tests/` at the 2.11.0 bump found no lone `!`, no unary `-` on a named constant before an operator, no unary `~` before one, and no typed `*T` at all. Same method as the `_cfo` entry above: grep the shape, because the suite passes either way.
- **Silent-semantics changes in 6.7.19–6.7.24 — libro never affected.** The 6.7.23 repair release changed values with no message: `f32` arithmetic beside a float literal and `f32`→`f64` widening, `fmt_float`'s digits, strict UTF-8 in regex / Unicode / niyama, `mod` covering globals and constants, struct `*` `/` chains grouping left to right, `callptr` passing structs. It also stops the build on an unknown `#derive(..)` word, `for x in` over a slice, or a `const` declared twice (that rule is what keeps `[deps.sigil_tpm]` below 3.14.9). The stripped scan at the 2.11.4 bump (`src/`, `benches/`, `fuzz/`, `tests/`) found no float, `mod`, `use`, `impl`, `for … in`, `#inline`, generic or `asm`; all 28 `#derive` lines are `#derive(accessors)`; the one `fncall3` passes pointers; no top-level name collides with 6.7.24's new stdlib names; none of the 144 functions libro calls changed arity. The suite needs cyrius ≥ 6.7.21 (`fl_live_count`).
- **Silent-semantics changes in 6.7.10–6.7.18 — libro never affected.** Compile-clean changes that alter what existing code computes: narrow (`u8`/`u16`/`u32`/`f32`) struct fields, args, globals and derefs now take their width (6.7.10, 6.7.16); `Str` methods on a literal (`x.eq("lit")`, `.contains`, `.cat`, `.starts_with`, `.ends_with`) read garbage before 6.7.14; a constant-initialized global no longer re-stores at startup, so a `var r = f();` *before* a `var G = C;` that `f` writes now keeps the write (6.7.14 FE-15); a constant redeclaration folds (6.7.16 ZN-1). The stripped scan at the 2.11.1 bump (32 files) found no narrow or typed annotation, no `Str` method-call syntax, no duplicate top-level `var`, and every harness's `var r = main();` as its file's last declaration.
