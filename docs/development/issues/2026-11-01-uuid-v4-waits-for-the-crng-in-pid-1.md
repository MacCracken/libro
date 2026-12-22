# `uuid_v4` is the first thing in PID 1 that waits for the CRNG

**Filed:** 2026-11-01 (by kybernet, from its 1.9.0 roadmap) · **Severity:** LOW · **Status:** ✅
RESOLVED in libro 2.11.4 (2026-12-21); see *Resolution* at the end

**Where:** `src/entry.cyr:72`, `uuid_v4`, through the stdlib's `random_bytes`, which calls
`sys_getrandom(buf, len, 0)`. Flags 0 blocks until the kernel CRNG is seeded.

**What it costs.** argonaut's `audit_log_record` makes an entry on every service start, stop and
crash, and kybernet links it, so the first `init_start_service` in PID 1 stops there on a board with
no hardware RNG and no firmware seed.

| Measured | Where |
|---|---|
| 914 ms | kybernet 1.7.10, aarch64 under TCG, device-tree seed off |
| about 870 ms | kybernet 1.8.0 and 1.8.1, same setup |

`random: crng init done` lands inside that span, before the fork. Kernels from 5.4 bound the wait
with the jitter-entropy fallback, and kybernet needs 5.13 for Landlock, so this is a delay and not a
hang. Every service on such a board starts that much later.

cyrius 6.6.7 fixed the same wait in the stdlib hash seed by drawing with `GRND_INSECURE`, and the
wait moved here, one caller along. kybernet's `emergency_auth.cyr` refuses to draw entropy at phase
6c for the same reason.

**The decision is libro's, because of what the code says.** `uuid_v4`'s own comment reads "a
predictable UUID would make the audit chain forgeable". If that holds, this draw is doing the right
thing and the wait is the price: close this, and kybernet records it as a known boot delay. If the
chain's integrity rests on the hash linkage and the keys, and an entry id only has to be unique,
then `GRND_INSECURE` (with `GRND_NONBLOCK` before 5.6, as the stdlib's hash seed retries) removes the
wait without weakening anything.

Note `anchoring.cyr:35` calls `uuid_v4` too. If only some callers need the stronger draw, that may
be two functions.

**A second, smaller thing either way.** When `random_bytes` does not return 16, `uuid_v4` calls
`sys_exit(74)`. In PID 1 that is a kernel panic, not a failed audit record. kybernet has never hit
it: it needs `getrandom` itself to fail. It is worth deciding whether a library should end its host
over one audit id.

**Done means:** the comment and the draw agree with whichever answer is right; `test_uuid_v4` still
passes; and if the draw changes, a new release is tagged, then argonaut, then kybernet, whose
aarch64 boot gate asserts the CRNG seeds after phase 1 and will show where the wait goes next
(standing rule 51: fixing one caller moved it here).

## Resolution (libro 2.11.4)

**The answer is the second one: an entry id only has to be unique.** The id is public: every
serialized form carries it (JSONL, the patra `id` column, exports, proof JSON), and the preimage
hashes it like any other field. Integrity rests on SHA-256 linkage, signed tree heads and anchors;
anyone who can write the store chooses the id anyway. The comment that said otherwise is gone.

- `uuid_v4` draws with `GRND_INSECURE` first and never waits for the CRNG. Anything short of 16
  bytes retries with the blocking draw, so a kernel before 5.6 (which answers `-EINVAL` to the
  flag) waits as before. `anchoring.cyr` is the same case, so there is still one function.
- **No `sys_exit(74)`.** When every draw fails, the id is SHA-256 of a per-process counter, the pid,
  two clocks and a stack address, with the v4 bits set, and one `sakshi_warn` per process says so.
- Keys and nonces are a different case and now say so: the keygens and the timestamp nonce keep
  the blocking draw, and return 0 instead of using a seed of stack leftovers when it fails (they
  never checked).
- `test_uuid_v4` passes, and `test_uuid_v4_without_getrandom` runs the failure paths in a forked
  child under its own seccomp filter: no getrandom, no blocking getrandom, and a pre-5.6 kernel.

What is left is downstream, as the issue lays out: argonaut, then kybernet's aarch64 boot gate,
which will show where the wait goes next.
