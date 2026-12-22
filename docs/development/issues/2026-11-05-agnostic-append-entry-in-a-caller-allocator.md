# An append cannot build its entry in a caller's allocator — RESOLVED (2.11.4)

**Discovered:** agnostic 0.1.15, filed 2026-11-05. **Severity:** Low.
**Affects:** libro 2.11.3, `chain_append`, `chain_append_nokeep`. **Status:** ✅ RESOLVED in
libro 2.11.4 (2026-12-21).

`chain_append` builds an entry per append on the global heap, about 250 B, and a streaming chain keeps
only its hash. `chain_append_nokeep` reuses one scratch entry but returns only the head hash, and
agnostic needs the entry to store it (`patrastore_append`) and copy it into a ring.

**Ask:** an append that builds its entry in a caller's allocator, or a `nokeep` that hands back the
scratch entry for the duration of the call. It is the last byte agnostic's request paths keep.

## Resolution (libro 2.11.4)

- **`chain_append_a(a, c, severity, source, action, details)`** builds the entry in one block from
  Allocator `a` (`entry_new_in`): the struct, timestamp, hash, algorithm name and a copy of the prev
  hash. A streaming chain copies the new head into two slots it owns, so `a` can be reset once the
  entry is stored. On a retaining chain, or with `a == 0`, it is `chain_append`.
- **`chain_rewind(c, e)`** replaces the head restore agnostic does after a failed write.
  `chain_set_prev_hash(c, entry_prev_hash(e))` would leave the chain pointing into the arena once
  it is reset; `chain_rewind` copies the predecessor's hash into the chain's own slots. It refuses
  (0) an `e` that is not the latest append.
- **`patrastore_append` allocates nothing** (it kept 72 B a row: the formatted id and an empty
  agent-id box).
- **Every hash kept two freelist blocks**, which no bump-heap measure could see. Fixed in the same
  release; it was part of what each append kept.

Measured: `chain_append_a` + `patrastore_append` + an arena reset keeps 0 bytes of bump heap and 0
freelist blocks per audited request (`test_patrastore_keeps_no_freelist_block`).
