# Roadmap

Forward work only. Release detail lives in
[CHANGELOG.md](../../CHANGELOG.md); doc currency lives in
[`doc-health.md`](../doc-health.md).

**Current release: 2.14.0** (cyrius 6.7.24, sigil 3.14.9, patra 1.17.3).

Every open item has a target version:

- **2.11.x patches**: documentation, test hygiene and dependency tracking. No API change.
- **2.15.0 – 2.18.0**: one theme per minor.
- **2.x.x**: items blocked upstream. Each names its unblocker.

The items were collected from this file, the four audit reports, the CHANGELOG's deferrals
since 2.8.0, the guides and `dependency-watch.md`, and each was re-checked against the
2.11.0 tree.

---

## 2.11.x — Dependency tracking

Patch releases as upstream lands.

- [ ] **`[deps.sigil_tpm]` back in lockstep with `[deps.sigil]`.** It is held at 3.13.15
  because two sigil bundles from 3.14.9 on do not compile together (2.11.4 CHANGELOG, *The
  TPM pin stays behind*), so the TPM build runs without sigil 3.14.1's TPM repairs.
  **Unblocker: sigil**, a guard around the body of `log.cyr` (filed 2026-12-21), expected
  with cyrius 6.8.1 at the earliest.
- [ ] **`_patrastore_ensure_table`'s existence probe after patra 1.16.1.** patra 1.16.1
  checks the table name before the 63-table cap, so a full database that holds
  `audit_entries` now answers `PATRA_ERR_EXISTS`, and the `SELECT COUNT(*)` probe runs only
  when `CREATE TABLE` fails some other way. It is not redundant: per patra 1.16.2 an
  autocommit statement whose sync fails answers `PATRA_ERR_IO` and has still been applied,
  and the probe then finds the table and opens the store. Whether a store should open in
  that state is open. (The other half of the 2.10.8 filing, `patra_initialized()`, was
  adopted in 2.11.1.)
- [ ] **Re-measure appends when patra makes its WAL probe free.** patra 1.16.0's
  per-statement recovery probe costs libro +5–7% on `patra_append_50_*` (2.11.0
  CHANGELOG). 1.16.1–1.16.6 do not change it (2.11.1's A/B: −1.2% / −2.0%, ranges
  overlapping). The fix is on patra's roadmap.

## 2.15.0 — Query

- [ ] **RFC 6901 JSON Pointer queries** (`/entries/0/hash` etc.). Unblocked: `lib/bayan.cyr`
  exports `bayan_json_v_pointer` / `bayan_json_v_pointer_cstr`. Prefer the `bayan_*`
  prefix over the compat-shim names (CLAUDE.md quirk #7). It adds a public API surface
  that feeds `QueryFilter`, and it would be libro's first direct bayan call since the
  hasher took its own decoder.
- [ ] **Structured-audit query DSL.** `QueryFilter` is composable but code-only. A
  parseable string form would serve CLI tools and config-driven retention policies.
  JSON Pointers (above) are the substrate.

## 2.16.0 — Storage and archival

- [ ] **An explicit compaction tool**, driving `chain_apply_retention` and `chain_export`
  together for offline archival.
- [ ] **An ordered column in `audit_entries`, for cheap pages and a bounded walk.**
  `patrastore_load_page_a` (2.14.0) pays for every row before its page, so the newest page,
  the one agnostic shows, costs a full read. `patrastore_each` and
  `patrastore_verify_streamed` hold patra's whole result set, 2,560 B a row, for the walk:
  253 MB peak at 100,000 entries. patra needs no change. Measured on 1.17.3 alone, 20,000
  rows of libro's columns with an indexed `seq INT` added:
  - the newest 50 take 0.09 ms, against 34 ms for the full read;
  - the whole table reads in order 500 rows at a time, in 56 ms;
  - an insert goes from 18.8 to 23.5 µs, without a sync;
  - a range of 1,024 rows or more falls back to a full scan, so read in smaller ones.

  It changes the table on disk. How a store that exists gets the column, and whether an
  older libro can still append to it, are not worked out.
- [ ] **Column-family-style secondary indexes in PatraStore.** Today there is one index
  per query shape (`patrastore_create_source_index`). A generic model would support
  consumer-defined indexes. patra's STR indexes (1.7+) are the building block.

## 2.17.0 — TPM anchors

All of these are from `guides/tpm-anchors.md` and the threat model. They need
`-D LIBRO_TPM` and the `tpm` feature.

- [ ] **A re-seal API**: `tpm_anchor_reseal(ta, new_pcrs)`, for the firmware-update flow.
  Today consumers call `tpm_anchor_new` again against the same inner anchor.
- [ ] **PCR baseline integration.** Pair the seal with sigil's `pcr_measurement_new`
  baselines, so a verifier can tell a legitimate PCR change from an unexpected one.
- [ ] **Sealed-anchor JSON serialization.** `tpm_anchor` carries opaque sigil handles,
  which do not serialize, so sealed anchors cannot ship across hosts that share a TPM.
- [ ] **Key rotation and sealed-file cleanup.** There is no key-rotation API, and old
  sealed files are not removed (`tpm-anchors.md` :194-207). Per-key TPM sealing is listed
  in `threat-model.md` :268-274.
- [ ] **A real-TPM CI runner.** CI covers the API contract under "no TPM device" only; a
  `LIBRO_TPM` build on a TPM-equipped runner would cover the seal/unseal round trip.

## 2.18.0 — Canonical form, version 2

Both items change the hash preimage, so they ship together, and the discriminator ships
first. Through 2.8.12 every preimage change broke every existing chain at once (2.8.11 and
2.8.12 each forced a full re-export and re-anchor, by design: the old forms were unsound).

- [ ] **A preimage version discriminator.** A version field inside the preimage, so old and
  new entries verify side by side after a future correction instead of every consumer
  re-anchoring. It is unblocked, and nothing in the tree implements it yet.
- [ ] **Full RFC 8785 number formatting.** libro normalizes numbers to an *exact plain
  decimal* using digit-string arithmetic (2.8.12; ADR 0007 :65-69). JCS mandates
  ECMAScript `Number::toString`, the shortest round trip, which renders `1e100` as `1e+100`
  rather than 101 digits. The two agree on every short value, which covers every value an
  audit payload carries. Two things stand in the way:
  - **A guaranteed-shortest formatter.** The 6.7.9 stdlib has bayan's
    `bayan_f64_to_json`, Grisu2, which is documented as "shortest-or-near-shortest", not
    exact.
  - **A semantic decision.** JCS rounds through an IEEE double, so integers past 2^53 and
    long decimals would canonicalize to different, lossy values. libro's exact form does
    not do that.

## 2.x.x — Blocked upstream

- [ ] **TSAs that sign with ECDSA over SHA-512.** `ts_attestation_verify_tsa` (2.13.0)
  answers `TSA_UNSUPPORTED` for them: sigil's `cms_verify` takes ECDSA with SHA-256 and
  SHA-384 only. FreeTSA is one (checked 2026-12-21). **Unblocker: sigil**, filed
  2026-12-21 with a tested ten-line change.
- [ ] **`[deps.sigil_tsa]` past 3.14.8.** From 3.14.9 sigil's `x509.cyr` and `cms.cyr` include
  `src/log.cyr`, a path a consumer does not have. Nothing is missing at 3.14.8: 3.14.9 added
  reasons to the log and changed no answer. **Unblocker: sigil**, the same `log.cyr` guard as
  the TPM pin.
- [ ] **FIPS 140-3.** sigil is not a validated module (standards-mapping :164-176,
  POA&M). **Unblocker: sigil.**
- [ ] **JSON streaming for very large proofs.** `proof_to_json` builds in memory. The 6.7.9
  stdlib has no incremental JSON emitter: bayan's `json_stream_*` is a SAX-style
  *parser*. **Unblocker: a bayan emitter, or the call to write a libro-local
  incremental writer over the `_sb_*` path.** It is reactive: no consumer has reported
  memory pressure.
- [ ] **Typed `#derive(accessors)` getters.** Once a getter carries its field's type, the
  `libro_empty_str()` sites revert to `str_from("")` and the
  "assigning non-pointer to typed pointer" diagnostic becomes load-bearing.
  `dependency-watch.md` :28-56 also covers the argument-passing check that would have
  caught the 2026-08-22 audit's Finding 9. **Unblocker: cyrius.**
- [ ] **Per-entry `Str` residue on a retaining `chain_append`.** The streaming `nokeep`
  path closed it in 2.9.0 / 2.10.0. The retaining path needs an allocator-level fix
  (2.8.4 notes). **Unblocker: cyrius's allocator.**
- [ ] **Multi-node chain sync (federated audit).** **Unblocker: an AGNOS-level federation
  protocol.** libro would layer a second meta-chain over the existing `WitnessAnchor`
  primitive for cross-node consistency.
- [ ] **Conflict resolution for concurrent appends.** Follows multi-node sync. Today
  libro is single-writer per chain; FileStore's `flock` and PatraStore's patra-level
  locking handle single-node, multi-process use.

## Tracked in other repos

- **MCP tools (`libro_query`, `libro_verify`, `libro_export`)** live in bote.
