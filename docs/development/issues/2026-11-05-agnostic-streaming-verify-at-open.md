# Verifying a chain at open holds the whole trail in memory — RESOLVED (2.11.4), one part upstream

**Discovered:** 2026-11-05, by agnostic's 0.2.2 audit. **Severity:** Low.
**Affects:** libro 2.11.3, `patrastore_load_all` and `chain_verify`, as agnostic calls them at open.
**Status:** ✅ RESOLVED in libro 2.11.4 (2026-12-21) for what libro holds; patra's result set is
still held for the length of the walk (below).

Measured: 589 B and about 16 µs per entry, so 100,000 entries take 1.4 s and 59 MB resident for the
life of the process, and a million about 14 s and 590 MB.

**Ask:** a streaming verify read that holds one entry at a time, beside the ranged read already
recorded in libro's roadmap.

## Resolution (libro 2.11.4)

- **`patrastore_each(s, visit, ctx)`** hands each stored entry to `visit(ctx, e, index)` as one
  scratch entry whose fields point into patra's result cells, valid only during the call. A verdict
  walk that records every break, the ring seed and the head seed fit in one pass.
- **`patrastore_verify_streamed(s)`** checks what `patrastore_load_and_verify` checks and fails at
  the same index, holding one entry and the previous hash.
- Measured at 100,000 entries: the load path keeps 42.9 MB of bump heap and leaves 57.7 MB
  resident after the walk; the streamed verify keeps nothing and leaves 2.7 MB. About 405 ms
  either way. (The 30 MB difference beyond the copies was a hasher leak, fixed in the same
  release.)

**Not bounded: patra's result set.** patra has no row cursor and no `OFFSET`, so `SELECT *` holds
every row (2,560 B each) until the walk ends; peak resident at 100,000 entries is 253 MB. A bounded
walk needs a cursor in patra; it is on libro's roadmap under *2.x.x, blocked upstream*. The ranged
read on the roadmap needs the same thing.
