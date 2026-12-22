# Architecture Overview

## Module Map

```
libro (Cyrius library, single-file compilation)
├── error          — Structured error types (field / index / expected-vs-actual)
├── hasher         — SHA-256 wrapper, hex encode/decode, length-prefixed hashing
│                    (sigil for SHA-256 + hex; stdlib lib/ct.cyr for ct_eq*)
├── entry          — AuditEntry, UUID v4, RFC 3339 timestamps, canonical JSON
├── verify         — Standalone verify_chain(entries, base_index) for loose entries
├── query          — QueryFilter: composable multi-field filtering (ANDed)
├── retention      — RetentionPolicy: count / duration / absolute; compliance presets
├── chain          — AuditChain: append, batch append, rotate, auto-rotate, verify,
│                    query, pagination; streaming chains append on the global heap,
│                    into a reused scratch (nokeep) or into a caller's allocator
│                    (chain_append_a, 2.11.4), and chain_rewind undoes an append
├── store          — MemoryStore: in-memory backend with streaming verification
├── export         — JSON Lines and CSV export with field escaping
├── review         — ChainReview: structured summary with integrity status
├── merkle         — MerkleTree: RFC 9162 leaf/node domain separation,
│                    inclusion and consistency proofs, canonical roots
├── signing        — Polymorphic signing dispatch: Ed25519 / ML-DSA-65 / hybrid
│                    via sigil; getrandom + secret-var entropy gathering
├── anchoring      — WitnessAnchor: self-hashing snapshots, anchor meta-chain
├── timestamping   — RFC 3161 DER encoding/decoding, timestamp attestations bound to
│                    the token's messageImprint and nonce (2.12.0)
├── proof          — IntegrityProof: signed tree heads, inclusion/consistency bundles
├── kernel_audit   — writes events to AGNOS /proc/agnos/audit
├── file_store     — Append-only JSON Lines backend with flock, streaming verify
├── chain_io       — chain_export / chain_import portable JSONL round-trip
├── patra_store    — SQL-backed backend via patra; prepared statements,
│                    sync-mode controls, opt-in STR src_idx, append_batch,
│                    a one-entry-at-a-time read (each / verify_streamed, 2.11.4),
│                    page / query / by_source into a caller's allocator (2.14.0)
├── streaming      — MQTT-style pub/sub with `*` and `#` wildcards
├── proof_json     — Pretty-printed JSON emitter + lossless round-trip parser
│                    (object-shape inclusion paths preserve side bit)
├── tpm_anchor     — [opt-in via -D LIBRO_TPM] TPM 2.0 sealed WitnessAnchor
│                    wrapper. Default builds skip this entirely.
└── tsa_verify     — [opt-in via -D LIBRO_TSA] the TSA's signature and certificate
                     chain on an RFC 3161 token, through sigil's CMS verifier
```

**21 default + 2 opt-in (TPM, TSA) library modules.** Authoritative
list in `cyrius.cyml` `[lib] modules`; CI enforces it matches the
non-#ifdef-gated include list in `src/main.cyr`. `tpm_anchor.cyr`
and `tsa_verify.cyr` are deliberately excluded from `[lib].modules`
so the default `dist/libro.cyr` bundle links neither sigil's tpm_*
surface nor its X.509 / RSA / CMS code. A consumer that wants one
lists it beside the bundle in `[deps.libro] modules`, with sigil's
modules for it (see `guides/integration.md` for the TSA recipe).

## Design Principles

- **Append-only** — entries cannot be modified or deleted after creation
- **Integrity by construction** — `entry_new` computes the hash at
  construction time; it cannot be skipped
- **Own the stack** — Cyrius stdlib + sigil (crypto; TPM behind the
  optional `tpm` feature) + patra (SQL); no third-party crates
- **Deterministic hashing** — nested scalar-aware canonical JSON
  (ADR 0007) + length-prefixed variable fields
- **Constant-time security-critical compares** — via stdlib
  `lib/ct.cyr`'s branchless `ct_eq_bytes_lens`, routed through
  `constant_time_eq_str`
- **Declarative struct layout** — every `struct` uses
  `#derive(accessors)` (ADR 0005); cross-module raw offsets are
  CI-forbidden
- **Polymorphic signing dispatch** — the `algorithm` field on
  `signing_key` / `verifying_key` is the trust anchor; verify
  routes to the right primitive at runtime (Ed25519 / ML-DSA-65 /
  hybrid AND-mode)
- **Opt-in hardware integration** — TPM sealing lives behind a
  build define so default builds stay deployable in sandboxed /
  rootless / non-Linux environments
- **Structured tracing** — sakshi instrumentation on all key operations

## Data Flow

```
Event → entry_new() → hash computed → chain_append() / chain_append_batch()
                                              │
                                              ▼
                              ┌────────────────────────────────┐
                              │ AuditStore implementation       │
                              │ ├── MemoryStore (in-process)   │
                              │ ├── FileStore  (JSONL + flock) │
                              │ └── PatraStore (SQL via patra) │
                              └────────────────┬───────────────┘
                                               │
        ┌──────────────────────────────────────┼──────────────────────────────┐
        ▼                ▼                     ▼                      ▼
   verify_chain     chain_query           merkle_build            chain_review
   filestore_       chain_by_source      (inclusion +             (structured
    verify_streamed (range / severity /   consistency proofs)      summary)
                    agent filters)
                                               │
                                               ▼
                                   proof_build_unsigned /
                                   proof_build_signed (any sig alg)
                                               │
                                               ▼
                                        IntegrityProof
                                   (signed tree head + entries +
                                    inclusion/consistency proofs +
                                    optional WitnessAnchor)
                                               │
                                               ├── proof_to_json (pretty JSON)
                                               ├── proof_from_json (lossless RT, 2.6.0)
                                               └── proof_verify_* (end-to-end)
```

Side channels not shown: `chain_export` / `chain_import` for portable
snapshots; `src/streaming.cyr` for in-process pub/sub; kernel_audit for
AGNOS `/proc/agnos/audit` ingestion; `tpm_anchor` wraps an existing
`anchor` with a hardware seal under `-D LIBRO_TPM`.

## Signing Algorithm Dispatch (2.2.0+)

The `signing_key`, `verifying_key`, and `entry_sig` structs carry
an `algorithm` field that gates which sigil primitive the
sign/verify path uses. The struct layouts hold two slots so a
single shape covers single-algorithm and hybrid keys:

```
signing_key  { bytes, pub_bytes, algorithm, key_id, zeroized, seed,
               bytes_2, pub_bytes_2, seed_2 }
verifying_key { bytes, algorithm, bytes_2 }
entry_sig    { hash, signature, verifying_key, key_id, algorithm,
               signature_2, verifying_key_2 }

algorithm = SIG_ALG_ED25519 (0)     → slot 1 = Ed25519,  slot 2 = 0
algorithm = SIG_ALG_ML_DSA_65 (1)   → slot 1 = ML-DSA-65, slot 2 = 0
algorithm = SIG_ALG_HYBRID (2)      → slot 1 = Ed25519,  slot 2 = ML-DSA-65
```

`verify_entry_signature` dispatches on the *verifying-key's*
algorithm, not the signature's claimed algorithm — the vk is the
trust anchor. Hybrid verify wraps `sigil_verify_hybrid` in AND-mode:
both Ed25519 and ML-DSA-65 must validate. See
[`docs/guides/integration.md`](../guides/integration.md) for the
migration story (Ed25519 → Hybrid → ML-DSA-65) and the
backward-compatible verify pattern.

## Hash Algorithm

SHA-256 (FIPS 180-4) via sigil, with length-prefixed variable fields
and nested scalar-aware canonical JSON for `details`:

```
entry_hash = SHA-256(
    id (16 bytes, fixed UUID, no length prefix)
    || LE_u64(len(timestamp_rfc3339)) || timestamp_rfc3339
    || LE_u64(len(severity_str))      || severity_str
    || LE_u64(len(source))            || source
    || LE_u64(len(action))            || action
    || canonical_json(details)                       ← recursive byte-walker
    || LE_u64(len(agent_id))          || agent_id
    || LE_u64(len(prev_hash))         || prev_hash
    || LE_u64(len(hash_algorithm))    || hash_algorithm   ← 2.8.11
)
```

**Length prefixes** (LE u64 before each variable field) prevent
second-preimage via field-boundary shifting.

**Canonical JSON** for `details`, added in 2.0 (ADR 0007, with its
2.8.11 and 2.8.12 amendments), is a recursive byte-walker:
- Malformed `details` is rejected, not skipped (2.8.11): junk before a
  key, after a value, a missing colon or trailing bytes no longer hash
  like the well-formed object
- Objects sort keys by their decoded form and emit `"key":<value>`
  separated by `,`; arrays preserve source order
- Strings are decoded and re-escaped minimally, so `"\u0041"` and `"A"`
  hash alike; surrogate pairs decode to real UTF-8 (2.8.12)
- Numbers normalize to an exact plain decimal, so `1`, `1.0`, `1e0` and
  `10e-1` hash alike (2.8.12); bools and `null` keep their JSON type,
  with no coercion to string, and an empty `details` no longer collides
  with the literal `null`
- The 1.x string-quoting canonicalizer is superseded; it had a latent
  second-preimage primitive via value-type coercion (`{"n": 42}` and
  `{"n": "42"}` hashed identically). Flat all-string objects hash the
  same under 1.x and 2.x; everything else changes.

## Verification Layering

Two primitives, used together:

- **`verify_chain(entries, base_index)`** — loose-entries primitive;
  takes a vec of entries and an index offset. Checks self-hashes and
  prev_hash linkage. No notion of a chain's `prev_chain_hash` — the
  caller provides `base_index` so error reports can point at absolute
  positions. Used by FileStore, streams, archive-verify, and the
  streaming `filestore_verify_streamed`.
- **`chain_verify(c)`** — wraps `verify_chain` with the AuditChain's
  `prev_chain_hash` check (genesis entry must link to the chain's
  previous head, handling the empty-string case for a fresh chain).
  This is the primitive consumers usually call.

## Struct Layout (post-2.0)

Every libro struct is declared with `#derive(accessors)`:

```cyrius
#derive(accessors)
struct chain { entries; prev_hash; max_capacity; overflow; }
```

The compiler emits `chain_entries` / `chain_prev_hash` /
`chain_max_capacity` / `chain_overflow` getters and `chain_set_*`
setters. Inline-UUID structs (`entry`, `anchor`, `receipt`) reserve
the first 16 bytes with `_uuid_hi` / `_uuid_lo` placeholders; their
`*_id(x)` pointer-returning accessors stay hand-written.

**Cross-module readers must use the generated accessors.** Raw
`load64(x + N)` / `store64(x + N, …)` is convention-allowed only
inside the defining file. Two CI gates enforce this: a specific-
struct guard (registers 7 unambiguous param names: `c`, `ip`, `sk`,
`vk`, `es`, `mp`, `cp`) and a per-file allowlist (every raw-offset
param name must be registered per file). The per-file allowlist
was extended in 2.5.0 to register `ta` for `src/tpm_anchor.cyr`
under the same defining-file pattern. See ADR 0005.

## PatraStore Persistence Surface (2.4.0+)

`src/patra_store.cyr` exposes three perf knobs over patra's base
SQL backend, each opt-in to preserve the durable-by-default
contract:

- **`patrastore_set_sync_mode(s, mode)` / `_flush(s)`** — surface
  patra's group-commit API. Default is `PATRA_SYNC_FULL` (per-call
  fdatasync); switch to `PATRA_SYNC_BATCH` to amortize fsync across
  writes (auto-flush every 64). Real-disk speedup ~64× per patra's
  upstream bench numbers.
- **`patrastore_append_batch(s, entries)`** — bulk append with
  sync auto-toggled. Composes with consumer-held BATCH windows
  (caller already in BATCH stays in BATCH on return).
- **`patrastore_create_source_index(s)`** — opt-in STR-keyed
  btree index on the `src` column (patra 1.7.0). Trades per-insert
  cost for O(log N) `patrastore_by_source` queries.
- **`patrastore_each(s, visit, ctx)` / `patrastore_verify_streamed(s)`**
  (2.11.4) — read every row as one scratch entry over patra's result
  cells, copying nothing; the load paths copy every field onto the
  global heap. patra's result set is held for the walk, one `SELECT`
  of the whole table, or 256 rows at a time with the order index.
- **`patrastore_load_page_a` / `patrastore_query_a` /
  `patrastore_by_source_a`** (2.14.0) — the vec and the entries in the
  caller's allocator, one block an entry (`entry_clone_a`). Without the
  order index a page costs as much as every row before it.
- **`patrastore_create_order_index(s)`** (2.15.0) — opt-in `seq INT
  AUTOINCREMENT` column with a named index, for a page, the newest
  entry (`patrastore_end`) and a walk by number. On a store that holds
  entries it rewrites the table in one transaction. The numbers are a
  shortcut and never evidence: no hash covers them.

Hashing an entry keeps no memory, whatever its `details` (2.14.0). An
object's key table is on the stack up to 16 keys and in freelist blocks
beyond that, freed before the call returns.

One store may be shared by threads: every `patrastore_*` call holds the
store's own lock while patra works (2.15.0), and gives it up before any
caller's code runs. The chain has no lock, and a transaction belongs to the
handle, not the thread.

`patrastore_append` allocates nothing (2.11.4). Every read parses its
SQL on the calling thread; the store caches no statement, because a
statement parsed on one thread and run on another crashes the process
(2.8.9).

## TPM-Sealed Anchors (2.5.0+, opt-in)

`src/tpm_anchor.cyr` (gated `-D LIBRO_TPM`) wraps libro's `anchor`
struct with a TPM seal over the anchor's self-hash. Verification
requires three conditions all together:

1. The inner anchor's self-hash matches (`anchor_verify_integrity`).
2. The host TPM unseals the blob (PCR state today == PCR state
   when sealed, per the policy chosen by `pcr_indices`).
3. The unsealed bytes equal the inner anchor's hash.

Default PCR policy is PCR 0 (firmware) + PCR 7 (Secure Boot
configuration) — the AGNOS-aligned conservative default. See
[`docs/guides/tpm-anchors.md`](../guides/tpm-anchors.md) for the
trust model + when it does and doesn't apply.

## Consumers

Ten repos pin `[deps.libro]` (checked 2026-10-28): agnostic, argonaut
(audit), bote (storage, and the `libro_*` MCP tools),
cyrius-yeomans-descent, daimon (agent lifecycle audit), kybernet, nein,
phylax, stiva (container lifecycle) and t-ron. aegis (security events)
reaches libro through nein. sigil and ark do not consume libro.

Downstream consumers pull libro via `[deps.libro]` in their own
`cyrius.cyml`; `cyrius deps` fetches `dist/libro.cyr` at the pinned
tag. See [DEPS-PATTERN.md](../../DEPS-PATTERN.md) and
[ADR 0006](../adr/0006-dist-artifact-contract.md) for the
distribution contract.
