# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.15.0] - 2026-12-21

**An audit of every module, and an opt-in order index for PatraStore.** The audit
([`docs/audit/2026-12-21-audit.md`](docs/audit/2026-12-21-audit.md)) found 53 defects, and a
review of their fixes 16 more. No digest changes: every chain, proof and anchor written by
2.8.12 or later still verifies, unless it holds one of the edits listed under *Fixed*.

### ⚠ Changed for callers

Most of these turn a silent wrong answer into an error. Check a consumer for each:

- **Writers report failure.** `filestore_append`, `export_jsonl`, `export_csv` and
  `chain_export` return -1 when the disk did not take it, and `log_syscall` an error object.
  They answered 0 whatever happened. `patrastore_close` returns patra's code when the last
  sync fails.
- **`patrastore_append_batch` stops at the first entry the store refuses**, and returns how
  many are stored; -1 when the final sync fails. It went on, and the store never verified
  again.
- **An error from `patrastore_append` does not mean the entry is not stored.** After a failed
  sync the row is there. Ask the new `patrastore_has` before `chain_rewind`. This is not new
  behaviour, but the guide said to rewind on any code, and a chain rewound past a stored
  entry forks for good.
- **No store takes an entry that could never verify**: a severity outside the enum, an
  algorithm other than `sha256`, a `prev_hash` that is neither empty nor a hash. A chain
  seeded with a word (`chain_set_prev_hash(c, "genesis")`) no longer verifies.
- **Records are read strictly**, in logs, snapshots and proof documents: ten known keys, each
  once, nothing after the closing brace, whole numbers whole.
- **`patrastore_open` refuses an `audit_entries` table that is not libro's.** It crashed on one.
- **`chain_export` writes beside the file and renames.** The path must be a file in a
  directory that can be written, and a symlink there is replaced.
- **Retention presets keep what they name**: SOX 2,557 days, HIPAA 2,192, PCI DSS 366. They
  were one or two days short.
- **`chunk_size` of `filestore_verify_streamed` has no effect.** One record is held at a time.
- `sign_entry`, `sign_tree_head`, `proof_build_signed` and the key constructors return 0 when
  there is no usable key, and `proof_with_consistency` / `proof_with_inclusion` when there is
  no such proof.

### Added: the order index (`src/patra_store.cyr`)

- **`patrastore_create_order_index(s)`** gives each entry its number in the store, with an
  index on it. At 20,000 entries the newest 50 take 0.17 ms where they took 56, and a streamed
  verify peaks at 13 MB of process memory where it took 51. ⚠ The verify is slower with it (124
  ms against 74), and an append takes 35 µs against 22.
- On a store that holds entries it rewrites the table in one transaction, about a second for
  20,000. A crash or a full disk leaves the old table.
- ⚠ **One way.** A libro before 2.15.0 can read the store and not append to it; one before
  2.11.4 cannot open it. Stores without the index are as they were.
- ⚠ The numbers are a shortcut and never evidence: no hash covers them, and a walk checks
  them against the rows.
- **`patrastore_end(s)`** is where the next entry goes, -1 when the store cannot be read.

### Added

- `patrastore_has(s, e)`: whether the store holds an entry.
- `proof_verify_signed_from`, `proof_verify_unsigned_from` and `proof_continues_from`: proofs of
  a chain that has rotated or been trimmed. None of those ever verified.
- `verifying_key_from_hex`, for a key that comes from configuration.
- `merkle_verify_inclusion_at` and `merkle_verify_consistency_between`, which take the index
  and the sizes a proof has to be for.
- `chain_append_with_agent_a`; `LIBRO_ERR_FIELD_INVALID`; `ANCHOR_SELF_HASH_INVALID`.

### Fixed

The audit report has all of them. The ones that matter most:

- **A number in `details` could be changed under the same hash and signature.** `details` is
  the one field hashed without a length, so `100` with a chosen agent id could hash as `1000`
  with another. `entry_verify` now accepts only what leaves one reading. The report has the
  proof.
- **The stored severity and id could be edited and still verified**, since the readers looked
  at the severity's first letter and the id's hex digits. So could text after a record.
- **One PatraStore handle shared by threads lost entries**, and sometimes the file. Each store
  has its own lock now.
- **Two threads verifying two logs shared a buffer**: a tampered log verified clean 17 times in
  400.
- **An entry from `chain_append` on a streaming chain had its `prev_hash` rewritten** by later
  appends, and storing it then broke the trail.
- **Every entry of 29 February was stamped `YYYY-03-00`.**
- **`libro_is_error` crashed on a successful count** of 65,536 or more that was a multiple of 8.
- **A bundle's inclusion proof passed with any index**, or with an inner node as its leaf.
- **The integration guide took the public key from the signature it was checking**, which
  accepts every forgery. If you copied that code, change it.
- **The guide's Landlock example did not compile**, and as written would not have been applied.
- `filestore_verify_streamed` refused a log that held one record over 64 KB. It takes 16 MB.

### Performance

2.14.0 and 2.15.0 in turn on one core, the smallest of seven runs each:

| | 2.14.0 | 2.15.0 | |
|---|---:|---:|---:|
| `export_csv_100` | 164.5 µs | 108.0 µs | -34% |
| `stream_publish` | 424 ns | 323 ns | -24% |
| `filestore_load_10` | 47.7 µs | 37.1 µs | -22% |
| `export_jsonl_100` | 244.5 µs | 219.1 µs | -10% |
| `chain_verify_100` | 113.6 µs | 118.0 µs | +4% |
| `streamed_verify_100` | 109.5 µs | 115.0 µs | +5% |
| `chain_review_100` | 133.8 µs | 141.9 µs | +6% |

The three slower rows pay for what `entry_verify` now checks. The other 34 moved by 8% or less,
and none of them up by more than 2%.

### Tests

**1213 → 1736 default (+523); 1748 with `-D LIBRO_TPM`, 1786 with `-D LIBRO_TSA`, 1798 with
both.** The suite and the fuzz harness also pass with freed memory poisoned and with bounds
checks.

- **Mutation-checked**: 168 mutations, 160 fail the suite. The audit report says why each of the
  other eight passes.
- The order index was killed at 260 moments of its rewrite and run on five disks too small for
  it. Every store came back whole.
- The PatraStore fuzz target bound all ten cells of a row to one buffer, so since 2.11.4 it had
  tested less than it said. Each has its own now, and a quarter of the stores get the order
  index.
- Five new benches (46, was 41), all for the order index.

### Changed: housekeeping

- The roadmap's themes move one minor: Query is 2.16.0, and the next preimage change 2.19.0,
  with two items from this audit.
- ADR 0007 said two spellings of a number never straddle the digit cap. They can. Corrected.
- The binary is 691,624 B (597,872 at 2.14.0).

## [2.14.0] - 2026-12-21

**Hashing an entry no longer keeps any memory, and a request handler can read the patra store
into its own arena.** No digest changes: every chain, proof and anchor written by 2.8.12 or later
still verifies.

### Changed: the canonical-JSON hasher keeps nothing (`src/entry.cyr`)

- **Hashing `details` leaves 0 bytes on the global heap and 0 freelist blocks**, whatever the
  document. It left 16 times the size of a large object, on every append and every verify, on a
  heap that never frees. Keys and strings are now read where they lie, numbers are normalized on
  the stack, and an object's key table is on the stack up to 16 keys and in freelist blocks past
  that, freed before the call returns.
- **One path instead of two.** Objects of 16 keys or fewer had their own sort and storage, and
  the two had to agree for ever on a tamper-evidence preimage.
- **Faster:** 1.77 → 1.24 µs for a three-key detail (-30%), 410 → 239 µs for 500 keys (-42%).
  ⚠ Slower in one shape: 500 keys that share a prefix of 340 `\u` escapes, 1 MB in all, take 42 ms
  where they took 12, because an escape is decoded at each comparison. 200,000 identical keys,
  the slowest input tried, went from 165 to 79 ms.
- `chain_append_a` now takes nothing from the global heap in any case. 2.11.4 had to except
  numbers and large objects.

### Added: reads into the caller's allocator (`src/patra_store.cyr`)

- **`patrastore_load_page_a(a, s, offset, limit)`**, **`patrastore_query_a(a, s, filter)`** and
  **`patrastore_by_source_a(a, s, source)`** put the vec and the entries in Allocator `a`. They
  return an error object, not a short result, when the store cannot be read or `a` runs out.
- **`entry_clone_a(a, e)`** (`src/entry.cyr`) copies an entry and all its strings into one block.
- ⚠ **A page costs as much as every row before it**, because `audit_entries` has no ordered
  column to find a position by. In 20,000 entries the oldest 50 take 0.24 ms and the newest 50
  take 60 ms, as long as a full load, and patra holds 2,560 bytes a row until the call returns.
  This lets agnostic page past its newest 1024 entries without keeping memory, but not cheaply.

### Fixed

- **`patrastore_query` copied the whole store to return a few entries.** It now copies only the
  matches: 200 of 20,000 entries leave 82 KB on the global heap, where they left 8.4 MB.
- The quickstart said `patrastore_query` uses SQL `WHERE`. It reads every row and filters in
  libro, and always has.

### Tests

**1096 → 1213 default (+117); 1225 with `-D LIBRO_TPM`, 1263 with `-D LIBRO_TSA`, 1275 with both.**

- **The digest is now pinned by another implementation.** A Python program written from ADR 0007
  computed the suite's golden digests. It also hashed 85,034 generated documents, and 2.13.0 and
  2.14.0 both agree with it on every one.
- The old test allowed the hasher 40 times its input. The new one allows nothing, and counts
  freelist blocks as well as the heap.
- **New fuzz target, `fuzz_canonical_json_valid`** (15 targets, was 14). Random bytes are almost
  never JSON, so the existing target mostly reached the raw fallback. This one generates JSON and
  requires one digest from the stack and the freelist, and no block kept.
- **Mutation-checked:** all 36 mutations fail the suite. Seven survived the first run. Two of
  those showed code that did nothing, now removed; five showed missing tests, now added.
- Three new benches (41, was 38): `canonical_json_small`, `canonical_json_500_keys`,
  `patra_load_page_10_of_50`.

### Changed: housekeeping

- `_str_cmp` is gone. Only its own test still called it.
- The roadmap's Allocation theme is done and removed.
- **The bounded store walk is not blocked on patra**, as the roadmap said. patra 1.17.3 already
  does it over an indexed `INT` column, which libro's table lacks. The item moves to 2.16.0.

### Verified

- **Tests:** default 1213 / 0, `tpm` 1225 / 0, `tsa` 1263 / 0, both 1275 / 0.
- **Benches:** pinned to one core against 2.13.0, no other row changed beyond noise.
  `ts_verify_hash` first read 8% slower. That was where its code landed, not what it does: moved
  to twelve positions, the new build is as fast or faster at each.
- **Binary:** 597,872 B (+13,608; it holds the suite). `fn_table` 3797 / 131072.
- **CI:** every step of `ci.yml` but the toolchain install and the artifact upload, in order, in a
  fresh clone: 20 of 20 pass.

## [2.13.0] - 2026-12-21

**libro can now tell whether a trusted TSA signed a timestamp token.** 2.12.0 made an
attestation name its hash, but anyone can write a token that names a hash. The new check is
opt-in, behind `-D LIBRO_TSA`, because it needs sigil's CMS, X.509 and RSA code. It closes the
rest of the 2.8.11 audit's Finding 15. A default build is unchanged (584,264 B, +16).

### Added: `ts_attestation_verify_tsa` (`src/tsa_verify.cyr`, opt-in)

- **`ts_attestation_verify_tsa(a, hash, root_der, root_len, at_unix)`** checks that the token is
  for `hash`, that its CMS signature verifies, that the signer's certificate is for
  timestamping alone, and that it chains to the one root the caller passes. It returns a
  `TsaVerify` code. ⚠ `TSA_VALID` is 0, like `ANCHOR_VALID`.
- **`at_unix` is when the certificates must be valid**: the time now for a fresh token, or
  `TSA_AT_TOKEN_TIME` for an archived one whose certificate has expired. 0 is refused: sigil's
  verifier reads it as "skip the dates".
- **The hash and time come from the bytes the signature covers**, as sigil located them, not
  from libro's own walk of the token. Two parsers could disagree about what was signed.
- It allocates nothing that outlives the call and uses about 56 KB of stack.
- **Not checked: revocation.** Refused as `TSA_UNSUPPORTED`: SHA-1, several signers, ECDSA with
  SHA-512.

### Added: the `tsa` feature and `[deps.sigil_tsa]`

- Eight sigil source modules at **3.14.8**, one patch behind `[deps.sigil]`. From 3.14.9 two of
  them include `src/log.cyr`, a path only sigil's own tree has. 3.14.9 added reasons to the log
  there and changed no answer. Built and tested alone and together with `tpm`, which brings a
  third sigil tag into one build.
- **A consumer lists `src/tsa_verify.cyr` beside `dist/libro.cyr`** in `[deps.libro] modules`. The
  recipe is in `integration.md` and was built and run from a separate project, which is how
  the need for the `slice` stdlib module was found.

### Tests

**1096 default (unchanged); 1146 with `-D LIBRO_TSA` (+50), 1158 with TPM too.** Six new test
functions, over tokens OpenSSL signed under a throwaway CA (`tests/tsa_tokens.cyr`). Each
fixture's note gives `openssl ts -verify`'s own verdict. libro agrees on all but one: OpenSSL
accepts the SHA-1 signature.

- Refused: a token signed under an attacker's root with the same name; a hash rewritten inside
  a signed token; one bit of the signature; certificates for the web, for two uses, or not
  critically for timestamping; a TSTInfo the TSA signed as plain data; an expired certificate;
  a missing certificate; two signers; detached content.
- One byte in three of a signed token is changed, one at a time. No accepted token says
  anything but what was signed.

**Live tokens from seven TSAs, under their real roots.** DigiCert, Sectigo, GlobalSign, Certum and
Microsoft verify, in 4 to 9 ms, and are refused under another root. Apple's is SHA-1.
⚠ FreeTSA's is ECDSA over SHA-512, which OpenSSL accepts and sigil does not support. For
Microsoft the anchor was its intermediate, since its root is not in the system store.

**Mutation-checked:** 23 of 24 mutations fail the suite. The other changes nothing: with sigil's
parse failure ignored, the empty message it leaves is refused on the next line. The first
sweep left six alive. One was real: signed content that is not a TSTInfo would have been
judged by whatever the previous token left on the stack, and no fixture had such content.

### CI

A `TSA-opt-in build + test` step builds `tsa` alone and `tsa,tpm` together, and checks that the
TSA tests were in the binary.

### Docs

- `integration.md`: checking the signature, choosing `at_unix`, and the consumer manifest.
- T17, SECURITY.md, `standards-mapping`, `overview`, `dependency-watch` and `testing` updated.
- **The roadmap's later themes move up one minor**, since this took 2.13.0: Allocation is
  2.14.0, Query 2.15.0, Storage 2.16.0, TPM anchors 2.17.0, Canonical form 2.18.0.

### Verification

- **Tests:** default 1096 / 0, `tpm` 1108 / 0, `tsa` 1146 / 0, both 1158 / 0. TPM builds print the
  documented `_sigil_random_fill` duplicate; the others print no warning.
- **CI:** every step of `ci.yml` but the toolchain install and the bench-history upload passes
  in fresh clones.
- **dist:** regenerated (8,585 lines); `dist/libro.deps` is still `hashmap`. The bundle gets the
  token walk split into parts the new module calls, and no new public function.

## [2.12.0] - 2026-12-21

**An RFC 3161 attestation now names the hash it attests.** libro read a TSA's response only far
enough to see "granted" and that a token was there, so a genuine response for one hash made
an attestation for any other (the 2.8.11 audit's open finding, roadmap 2.12.0). The token is
now parsed, and its hash, algorithm and nonce are checked. Building that check showed that
libro's requests never carried their nonce; that is fixed too. No entry, chain, proof or
signature format changes.

⚠ **The TSA's signature is still not checked.** Anyone can write a token that names your hash.
This release refuses the wrong token and the replayed one, not the forged one.

### Fixed: every timestamp request sent at most one byte of its nonce

- `ts_request_to_der` dropped leading zero bytes from the nonce with a loop that jumped to the
  *last* byte at the first non-zero one. `ts_request_generate_nonce` drew 16 random bytes,
  and the request carried one: OpenSSL read `8f01a2b3c4d5e6f708192a3b4c5d6e7f` back as
  `0x7F`. A replayed response matched one time in 256. In the code since at least 1.0.1.
- **Why nothing caught it.** The tests checked that the nonce was 32 hex characters before
  encoding and that the request started with `0x30`. Neither looked at the nonce in the
  request. Requests are now compared with OpenSSL's, byte for byte.
- The same code wrote a nonce over 30 bytes past a 32-byte heap buffer, and read one that was
  not hex from address 0. A nonce is now 1 to 32 bytes of hex; anything else makes
  `ts_request_to_der` return 0. Both needed a caller to set such a nonce.
- A request over SHA-384 or SHA-512 must carry a hash of that size. Only SHA-256 was checked.

### Changed: `ts_attestation_new` and `ts_attestation_verify_hash` check the token

- **`ts_attestation_new` returns 0 unless the token's `messageImprint` is `hash` under
  `algorithm`.** The hash must be hex of the algorithm's size. `ts_attestation_for_merkle_root`
  goes through it. The reason is logged.
- **`ts_attestation_verify_hash` checks the token as well as the recorded hash**, so an
  attestation rebuilt from storage with another token answers 0. It keeps nothing: no bump
  heap, no freelist block.
- ⚠ A caller that passed a hash the response was not for now gets 0. No first-party repo calls
  these functions (checked across the sibling checkouts).

### Added

- **`ts_attestation_for_request(req, subject, response)`** takes the hash and algorithm from
  the request and requires the token to echo its nonce, if it has one (RFC 3161 §2.4.2). Use it
  whenever the request is at hand; `ts_attestation_new` cannot check a nonce.
- **`ts_token_info_parse(token_hex)`** reads a stored token: `ts_token_info_hash_alg`, `_hash`,
  `_serial`, `_gen_time` (the TSA's time, as RFC 3339) and `_nonce`. Until now the only time an
  attestation offered was `created_at`, libro's own clock.
- **`ts_hash_len(alg)`**: the digest size, 0 for an unknown algorithm.

### Hardened

- **The token walk skips nothing.** Every field of ContentInfo, SignedData and TSTInfo is read in
  order, each level must end exactly where its parent says, and there must be a SignerInfo.
  Data after the last field is refused at each of the seven levels. SHA-1 imprints are refused.
- **DER lengths only.** An indefinite length read as an empty value, and one over eight bytes
  wrapped. Those, and lengths written in more bytes than they need, are refused.
- **A PKIStatus is one byte.** A nine-byte status ending in eight zeros folded to 0, granted.
- The hash OIDs are literals. They were built on first use behind a flag that was set before the
  bytes were, so a second thread could read half an OID. `ts_hash_oid` answers 0 for an unknown
  algorithm; it answered SHA-256's.

### Tests

**959 → 1096 default (+137); 971 → 1108 with `-D LIBRO_TPM`.** Nine new test functions, over
fixtures in `tests/ts_tokens.cyr`: requests and responses made by OpenSSL 4.1.1, and tokens
OpenSSL will not make, built by a DER writer outside libro. libro is never tested on its own
output here.

**Checked against real authorities.** One request, over the SHA-256 of "abc", went to DigiCert,
Sectigo, GlobalSign, FreeTSA, Certum, Apple and Microsoft. All seven tokens bind to that hash
and nonce and are refused for another hash. Those responses are not in the repo.

**Mutation-checked: 51 mutations, each failing the suite** (50 by a named assertion; without the
unknown-algorithm guard the suite faults). The first sweep of 37 left seven alive. The one that
mattered: with the algorithm check removed, a SHA-384 token attested its own first 32 bytes
as a SHA-256 hash, and no test noticed.

### Fuzz

`fuzz_ts_response` (14 targets, was 13) changes one to eight bytes of a real response, sometimes
cuts it short, and requires that it never attests another hash. About a third of the damaged
responses still parse and reach that check.

### Binary and performance

584,248 B default (+41,768, mostly tests and fixtures). Capacity: `fn_table 3776 / 131072`,
`identifiers 97221 / 8388608`, `var_table 1540 / 1048576`. One new bench (38, was 37):
`ts_verify_hash` 5.4 µs for a token with its certificate. The other benches cannot have moved:
2.11.4's three bench binaries are byte-identical when built against this release's `src/`.

### Docs

- `integration.md` has an RFC 3161 section, compiled and run, with the `openssl ts -verify` command for
  the signature libro does not check.
- Nine snippets in that guide used `/* */`, which Cyrius does not parse. They use `#` now.
- Threat model T17, SECURITY.md and `standards-mapping` describe the new boundary. The roadmap
  drops 2.12.0.
- Counts move to 1096 / 1108, 38 benches and 14 fuzz targets.

### Verification

- **Tests:** default 1096 / 0 and `-D LIBRO_TPM` 1108 / 0 (only the documented
  `_sigil_random_fill` duplicate).
- **CI:** every step of `ci.yml` but the toolchain install and the bench-history upload, run in
  fresh clones, passes, the TPM build and dist freshness included.
- **dist:** `dist/libro.cyr` regenerated (8,567 lines); `dist/libro.deps` is still `hashmap`.

## [2.11.4] - 2026-12-21

**The three open issues are repaired, and the toolchain moves to cyrius 6.7.24 with sigil
3.14.9 and patra 1.17.3.** An entry id no longer waits for the kernel CRNG or ends the
process; an append can build its entry in the caller's allocator; the PatraStore can be
verified one entry at a time. Fixing those turned up two defects in the same class, both
fixed here: the keygens and the timestamp nonce ignored a failed `getrandom`, and every
hash kept two freelist blocks for the life of the process. No preimage, proof or signature
format changes, so everything 2.11.3 wrote verifies unchanged.

⚠ **The optional TPM dep stays at sigil 3.13.15.** Two sigil 3.14.9 bundles do not compile
together, so `[deps.sigil_tpm]` keeps the tag it had in 2.11.3. The default build is
unaffected. See *The TPM pin stays behind* below.

### Fixed: `uuid_v4` waited for the CRNG, and could end the process (issue 2026-11-01, from kybernet)

- **An entry id draws without waiting.** `uuid_v4` called `random_bytes`, getrandom with
  flags 0, which blocks until the kernel CRNG is seeded: 870 to 914 ms at kybernet's first
  service start in PID 1 on an aarch64 board with no hardware RNG. It now asks with
  `GRND_INSECURE`, which never blocks (Linux 5.6+; the other targets' getrandom does not
  wait after boot). Anything short of 16 bytes retries with the blocking draw, so a kernel
  before 5.6, which answers `-EINVAL` to the flag, waits as before.
- **The decision, and why.** The issue asked libro to choose: an unpredictable id that the
  chain's integrity rests on, or an id that only has to be unique. It is the second. The id
  is published in every serialized form (JSONL, the patra `id` column, exports, proof
  JSON) and hashed as the first 16 bytes of the preimage like any other field. The chain is
  tamper-evident through SHA-256 linkage, signed tree heads and anchors, and anyone who can
  write the store chooses the id anyway. The old comment, "a predictable UUID would make
  the audit chain forgeable", was wrong, and it is gone. `anchoring.cyr`'s anchor id is the
  same case, so there is still one function.
- **No more `sys_exit(74)`.** When every draw fails (getrandom denied by seccomp, or
  absent), the id is SHA-256 of a per-process counter, the pid, the wall and monotonic
  clocks and a stack address, with the v4 bits set. One `sakshi_warn` per process says so.
  In PID 1 the old exit was a kernel panic over one audit id.
- `_uuid_src` records where the last id came from: 1 the OS RNG, 2 the fallback.

### Fixed: the keygens and the timestamp nonce ignored a failed draw

Found while deciding the above: the same `random_bytes` call in `signing.cyr` and
`timestamping.cyr` never checked its answer.

- **`signing_key_generate`, `_mldsa` and `_hybrid` return 0 when the draw does not fill the
  seed.** Through 2.11.3 a failed getrandom left the seed as whatever the stack held, and
  the key derived from it was one an attacker could derive too. Each now draws before it
  allocates and refuses with a `sakshi_error`. The draw stays blocking: a key waits for a
  seeded CRNG. ⚠ A caller that uses the result unchecked now faults on 0 instead of
  holding a predictable key.
- The hybrid keygen draws both seeds in one 64-byte call. Two draws gave the second check
  no test that could reach it: any denial that fails the second draw fails the first.
- **`ts_request_generate_nonce` returns 0 and sets no nonce** when the draw fails. It used
  to set a nonce of stack leftovers.

### Added: an append whose entry lives in the caller's allocator (issue 2026-11-05, from agnostic)

agnostic gives each request an arena, and `chain_append` built each audit entry on the
global heap, which never frees: 176 B of bump heap per append plus the 88 B struct,
measured. `chain_append_nokeep` allocates nothing but returns only the head hash, and
agnostic needs the entry to store it and copy it into its ring.

- **`chain_append_a(a, c, severity, source, action, details)`.** On a streaming chain the
  entry is built by the new `entry_new_in` in one block from Allocator `a`: the struct, its
  timestamp, its hash, its algorithm name and a copy of its prev hash
  (`entry_in_size(plen)` bytes: 352 for a 64-character prev, 288 for the first entry). The
  chain copies the new head into two slots it owns, so the caller can reset `a` as soon as
  the entry is persisted. On a retaining chain, or with `a == 0`, it is `chain_append`: a
  chain that keeps its entries cannot keep them in memory the caller resets. It returns 0
  when `a` refuses the block, and the chain is unchanged. ⚠ Never `entry_free` its entry:
  it is arena memory, not a freelist block.
- **`chain_rewind(c, e)`** puts the head back on `e`'s predecessor after the store refused
  `e`. agnostic did this with `chain_set_prev_hash(c, entry_prev_hash(e))`, which with an
  arena entry would leave the chain pointing into the arena after the reset. `e` must be
  the latest append (its hash is the head, or on a retaining chain it is the last entry,
  which is dropped); anything else returns 0. Each call moves the head back one entry.
- **`patrastore_append` allocates nothing.** It formatted the id into a fresh 37-byte
  buffer and boxed an absent agent id with `str_from("")`: 72 B a row. The id is now
  formatted on the stack by the new `uuid_format_into`.
- Measured: an audited request (`chain_append_a`, `patrastore_append`, arena reset) keeps
  0 bytes of bump heap and 0 freelist blocks. `chain_set_prev_hash` still works with
  `chain_append` entries, which live on the global heap.

### Added: a streaming read of the PatraStore (issue 2026-11-05, from agnostic)

`patrastore_load_all` copies every field of every row onto the global heap, so verifying
the trail at open kept it resident for the life of the process.

- **`patrastore_each(s, visit, ctx)`** calls `visit(ctx, e, index)` for every stored entry,
  in load order. `e` is one scratch entry whose fields are Str boxes over patra's result
  cells, valid only during the call. It returns the count visited, or a
  `LIBRO_ERR_STORE` error object; `visit` returns non-zero to stop. agnostic's verdict walk,
  ring seeding and head seeding fit in one pass.
- **`patrastore_verify_streamed(s)`** checks what `patrastore_load_and_verify` checks, in
  the same order (the genesis, each self-hash, each link), and fails at the same index. It
  returns the count, or the first `LIBRO_ERR_INTEGRITY` error. The error's hashes are
  copies, so it outlives the walk.
- **Measured at 100,000 entries** (key=value details, 5800H): load-and-verify keeps
  42.9 MB of bump heap and leaves 57.7 MB resident after the walk; the streamed verify
  keeps 0 bytes and leaves 2.7 MB, the same as a process that never read the store. Time is
  the same (about 405 ms each).
- ⚠ **What this does not bound: patra's result set.** patra has no cursor and no `OFFSET`,
  so `SELECT *` holds every row for the length of the walk, 2,560 B each (ten 256-byte STR
  slots), and frees it at the end. Peak resident at 100,000 entries is 253 MB streamed and
  308 MB loaded. A bounded walk needs a row cursor in patra (roadmap, 2.x.x). The
  roadmap's ranged-read item also assumed `OFFSET`; it now says patra has none.

### Fixed: every hash kept two freelist blocks

- `hasher_new` takes a 16-byte hasher and sigil's 144-byte SHA-256 context from the
  freelist, and nothing gave them back: every entry hash and verify, Merkle node, anchor and
  tree head kept both. Both finalize functions now release them. Measured: verifying 100,000
  stored entries left 30 MB resident after the walk, now none.
- **Why nothing caught it.** The freelist maps its own memory, and the 2.10.0 assertion
  "a streaming append allocates NOTHING" reads `alloc_used()`, which counts only the bump
  heap. Every streaming append, kybernet's in PID 1 included, kept both blocks. The new
  tests count freelist blocks directly: poison mode lists the blocks handed out and not
  returned, and `fl_live_count()` reads the list.
- **`entry_verify` hashes into the stack.** It allocated a digest, a hex string and a Str
  box, 112 B, per call through `entry_compute_hash`. Same digest, same constant-time
  comparison. It returns 0 for an entry with no stored hash instead of faulting.
- `chain_from_entries` allocates the same 64 bytes as `chain_new`. It allocated 40, so a
  chain made there and switched to streaming read its scratch slots past the block. No
  test pins this one.

### Changed: toolchain and dependencies

- **cyrius 6.7.18 → 6.7.24, sigil 3.13.15 → 3.14.9, patra 1.16.6 → 1.17.3**, and
  `[deps.sigil_tpm]` stays at 3.13.15 (below). The sigil and patra tags equal the versions
  6.7.24 folds, and the vendored `lib/patra.cyr` is the fold byte for
  byte. The default lock is 128 deps (117 at 6.7.18).
- **The binary is 452 KB smaller**, all from the toolchain: 2.11.3's source on the new pins
  builds to 516,008 B against 994,328 B. cyrius 6.7.21 (DC-7) drops globals and literals
  that only dead code names, so the ~307 KB of `lib/unicode/` tables that bayan's
  `# Requires` pulled in are gone. `string_data` 400,629 → 41,799. The roadmap's 2.x.x item
  for them is closed. sigil 3.14.0 also stopped `sigil-mldsa` requiring bayan.
- sigil 3.14.x: the 3.14.1 audit's repairs (157 findings); no more computing with tables a
  program's `alloc_reset()` has handed back (3.14.5, HIGH); the sha-ni leaf-7 check (3.14.6).
  libro's default build compiles against it with no source change and no warning, and the
  suite gives the same answers. 3.14.9 makes `lib/sakshi.cyr` a required leaf; libro
  already includes it, and its renamed `LIBRO_ERR_*` enum (2.8.2) does not collide with
  sakshi's bare `ERR_*`.
- patra 1.17.x: new databases are created `0600`, anything after the end of a statement is
  `PATRA_ERR_SYNTAX`, and a statement whose lock cannot be had fails. libro's SQL is one
  statement per call and binds every value.
- 6.7.19–6.7.24's compile-clean behaviour changes (`f32` arithmetic and widening,
  `fmt_float`, strict UTF-8 in regex and Unicode reads, `mod` scoping, struct operator
  grouping, `callptr` struct passing): see *Verification* for the scan.

### The TPM pin stays behind: `[deps.sigil_tpm]` 3.13.15

- **Why.** sigil 3.14.9 inlines its new `log.cyr` into eight of its bundles without a guard. The
  TPM build compiles two of them, `sigil-mldsa` and `sigil-tpm`, and cyrius refuses the
  second `const _SIGIL_LOG_MAX` (*declared twice*). 3.14.10 has the same bundles. The first
  push of this release pinned both deps at 3.14.9 and failed CI's TPM step.
- **What is pinned.** `[deps.sigil]` is 3.14.9, so signing, hashing and hex get sigil's
  repairs in both builds. `[deps.sigil_tpm]` is 3.13.15, whose bundle has no `log.cyr`.
- **What the mix shares.** One name, `_sigil_random_fill`, found by comparing every top-level
  name in the two bundles. The TPM bundle's copy wins, as it did when the tags matched, and
  differs from 3.14.9's only by not logging a failed draw. The build prints the one
  duplicate-function warning it always has.
- ⚠ **What the TPM build goes without:** 3.14.1's TPM repairs (TPM-1, TPM-2, TPM-3, TPM-6).
  Among them, `tpm_seal` writes each seal into its own directory, and a PCR that could not be
  read is an error instead of an all-zero match. That is what 2.11.3 shipped; it is not a
  regression, and it is not fixed here.
- **Upstream.** Filed with sigil
  (`docs/development/issues/2026-12-21-libro-two-bundles-no-longer-compile-together.md`), with
  a tested fix: a guard around the whole body of `log.cyr`. The two tags go back to lockstep
  when a sigil that has it can be pinned (roadmap, 2.11.x). kybernet lists the same two
  bundles at 3.13.15 and will meet this when it moves.

### Tests

**848 → 959 default (+111); 860 → 971 with `-D LIBRO_TPM`.** Eight new
test functions:

- `test_uuid_v4_without_getrandom` forks a child that installs its own seccomp filter,
  checks the filter took, and reports through a pipe. Three filters: every getrandom fails;
  only a blocking draw fails; `GRND_INSECURE` answers `EINVAL` like a pre-5.6 kernel. It
  covers the fallback id, both keygen refusals, the nonce refusal, and that keys never take
  the non-blocking draw. A host with no seccomp (qemu-user) prints SKIP.
- `test_chain_append_a` and `test_chain_rewind` reset and zero the arena between appends,
  so a chain that kept a pointer into it reads `""` and fails by name. They also check that
  an arena entry hashes as `entry_new`'s does. Head comparisons are null-safe, so a
  regression that leaves no head fails an assertion instead of faulting the suite.
- `test_entry_verify_whole_hash` changes one character of the stored hash at each of the 64
  positions, and tries it one character short and one long.
- `test_patrastore_append_allocates_nothing` and `test_patrastore_streamed_read` cover
  every field shape (empty details, JSON numbers, an agent id, an empty algorithm column),
  an edited row and a deleted genesis against the load path, and the bytes each read keeps.
- `test_hashing_keeps_no_freelist_block` and `test_patrastore_keeps_no_freelist_block`
  count freelist blocks in poison mode.

**Mutation-checked.** Each mutation, applied alone to the final tree, fails the suite by
name:

| Mutation | Fails |
|---|---|
| `uuid_v4` draws blocking first | 1 |
| no blocking retry after `GRND_INSECURE` | 1 |
| `sys_exit(74)` instead of the fallback | 8 |
| a constant fallback id | 1 |
| ed25519 / hybrid keygen ignore the draw | 2 / 2 |
| ML-DSA keygen takes `GRND_INSECURE` | 2 |
| the nonce ignores the draw | 2 |
| `chain_append_a` keeps the entry's hash Str as the head | 2 |
| `chain_append_a` never uses the arena | 7 |
| one head slot instead of two | 1 |
| `entry_new_in` points at prev instead of copying it | 1 |
| `chain_rewind` keeps the prev pointer | 1 |
| `chain_rewind` takes any entry (streaming) / drops any last entry (retaining) | 5 / 1 |
| `entry_verify` compares 63 of the 64 characters | 3 |
| `patrastore_append` allocates the id | 1 |
| the streamed verify skips linkage / never advances prev | 1 / 7 |
| its error points into the result set | 1 |
| no empty-algorithm fallback / empty agent kept | 2 / 1 |
| `patrastore_each` ignores a stop | 1 |
| finalize keeps the hasher (`_into` / hex) / the context | 6 / 3 / 7 |

Two rows came from the sweep finding a test that could not fail. The 63-character
comparison passed every existing test, because tampering an entry changes its whole hash;
`test_entry_verify_whole_hash` is the fix. The hybrid keygen's second seed check was
unreachable by any filter, which is why it now draws once. One mutation survives by
design: dropping only the fallback's counter, which the two clocks still cover.

### Fuzz

`fuzz_patrastore_streamed` (13 targets, was 12) writes stores of up to eight rows of random
bound cells and walks each with both readers: no crash, and no store of junk verifies.

### Binary

542,480 B default, from 994,328 B (above); +26,472 B over 2.11.3's source on the same
pins, most of it the tests. Capacity: `fn_table 3715 / 131072`, `identifiers 95328 /
8388608`, `var_table 1492 / 1048576`; `CYRIUS_DCE=0` 1,109,600 B.

### Performance

Four new benches (37, was 33): `chain_append_streaming_100` 221.2 µs and
`chain_append_a_100` 211.2 µs; `patra_load_verify_50` 178.2 µs and
`patra_verify_streamed_50` 178.6 µs. A five-round alternating A/B against 2.11.3's source
on the same pins put every existing bench within −5.2 to +4.9% (untouched benches move as
much). The verify paths read 4 to 5% faster without `entry_verify`'s allocation:
`chain_verify_100` −4.1%, `streamed_verify_100` −5.2%.

### Docs

- The three issue files are marked resolved, each with what was done.
- `docs/guides/integration.md` covers `chain_append_a` with `chain_rewind`, and the
  streamed PatraStore read. Its signing table is re-measured at this pin.
- SECURITY.md's UUID row and the threat model describe the id as unique, not secret, and
  record the keygen refusal. The roadmap drops the closed items and records patra's missing
  cursor.
- LICENSE now reads "version 3 of the License only", matching the `GPL-3.0-only` that
  `cyrius.cyml` and the README declare.
- Counts move to 959 / 971, 37 benches and 13 fuzz targets in README, CONTRIBUTING,
  CLAUDE.md, `testing`, `tpm-anchors`, `quickstart` and `dependency-watch`; pins to 6.7.24 /
  3.14.9 / 1.17.3.

### Verification

- **Tests:** default 959 / 0 and `-D LIBRO_TPM` 971 / 0 (only the documented
  `_sigil_random_fill` duplicate).
- **Other harnesses:** fuzz clean (13 targets); `tests/patra_uninit.cyr` exits 0.
- **Gates:** `ci.yml`'s step scripts, replayed locally, pass: manifest completeness, the
  three raw-offset gates, raw syscalls, format, lint, build, ELF, tests, uninit repro, fuzz,
  benchmarks, dist freshness, the dangerous-pattern scan, required docs and version
  consistency. The TPM step fails as described.
- **Toolchain scan:** comment- and string-stripped copies of `src/`, `benches/`, `fuzz/`
  and `tests/` against every compile-clean value change and new refusal in
  `ecosystem-migration.md` § 6.7.19–6.7.24. No float, `mod`, `use`, `impl`, `for … in`,
  `#inline`, generic, `asm`, typed enum or regex/Unicode call; all 28 `#derive` lines are
  `#derive(accessors)`; the one `fncall3` passes pointers. None of the 838 top-level names
  libro declares is new in 6.7.24's stdlib, and none of the 144 stdlib and dependency
  functions libro calls was removed or changed arity. The test suite now needs cyrius ≥
  6.7.21 (`fl_live_count`); the library modules use nothing newer than 6.7.18.
- **dist:** `dist/libro.cyr` regenerated (8,215 lines, v2.11.4), and a second
  `cyrius distlib` reproduces it and `dist/libro.deps` (`hashmap`) byte for byte. The new
  functions are in it; the bundle is compile-verified.
- **Lock:** reset to the clean default (128 deps, 2 commit-pinned) after the TPM run. A
  CI-shaped resolve (no full sync) locks 61, 62 with `--features tpm`.

## [2.11.3] - 2026-10-28

**A JSONL record that does not parse is now an error for libro's verifiers and for
`chain_import`.** Through 2.11.2 every JSONL reader skipped such a record. Mid-log that was
caught anyway, because the next entry's `prev_hash` no longer links. A malformed *last* record
was not: the log read as one entry shorter and verified clean, so breaking the newest record's
JSON hid any edit to it (found in 2.11.2's doc pass, recorded as threat model T1). No preimage,
proof or signature format changes. A log with no unparseable record verifies exactly as it did.

### Changed — what the readers return

| Reader | A record that does not parse, 2.11.2 | 2.11.3 |
|---|---|---|
| `filestore_verify_streamed` | skipped; the count came back one short | `LIBRO_ERR_JSON` error object |
| `filestore_load_and_verify` | skipped; the vec verified one short | `LIBRO_ERR_JSON` error object |
| `chain_import` | skipped; the chain imported one short | `0`, its documented failure value, as for a bad header |
| `filestore_load_all`, `filestore_load_all_or_err`, `filestore_query` | skipped | still skipped, now with a `sakshi_warn` per line |

- **The error names the record.** `error_index` is its 0-based position in the log; blank
  lines are not records and are still skipped by every reader. The streamed index is right
  across chunk boundaries.
- **The plain loaders keep reading a damaged log.** That is a choice, so it is pinned by a
  test. A consumer that loads with them and then runs `verify_chain` itself keeps the 2.11.2
  exposure, so `filestore_load_all_or_err`'s comment now says to verify with
  `filestore_load_and_verify` or `filestore_verify_streamed`.
- ⚠ **A final record torn by a crash mid-append now fails verification**, with `error_index`
  pointing at it. Through 2.11.2 it was ignored. libro does not guess whether a broken last
  record is a crash or an edit.
- No first-party consumer calls these readers directly (checked across the sibling
  checkouts; thoth carries a vendored copy of libro).

### Fixed

- **Eleven `sakshi_*` log calls passed the wrong length for their literal.** Nine truncated
  the message by one or two bytes: an em dash is three bytes, and most of the others had
  been miscounted by one. Two TPM-test messages in `src/main.cyr` passed 2 bytes more than
  the literal and read past it. Found while adding this release's messages. The sweep checked
  all 72 `sakshi_*` literals and 24 other literal-and-length calls across `src/`, `benches/`,
  `fuzz/` and `tests/`; those eleven were the only mismatches. Log output only.

### Tests

**819 → 848 default and 831 → 860 with `-D LIBRO_TPM` (+29).** Five new test functions:
- `test_jsonl_broken_record_does_not_parse` shows the corrupted record really is unparseable,
  so the others cannot pass by testing nothing;
- `..._verify_streamed_rejects_malformed_record` covers the last record, the last record at
  chunk size 1, a middle record and a blank line;
- `..._load_and_verify_rejects_malformed_record` covers the last record and a blank line;
- `..._load_all_skips_malformed_record` pins the lenient loaders;
- `test_chain_import_rejects_malformed_record` covers an intact snapshot, the last record and
  a blank line.

`test_filestore_verify_streamed_unterminated_tail` asserted the count 0 for a junk-only file.
It now asserts an error naming record 0, and it still guards the 2.0.3 hang.

**Mutation-checked.** Each mutation, applied alone, fails the suite:

| Mutation | Fails |
|---|---|
| `filestore_verify_streamed` skips again | 9 |
| `filestore_load_and_verify` loads leniently | 3 |
| `chain_import` skips again | 2 |
| `filestore_load_all_or_err` refuses | 3 |
| the streamed blank-line guard removed | 1 |
| the streamed index loses its chunk offset | 1 |
| the load record counter frozen | 1 |

The first mutation used to segfault the whole suite: `error_code` dereferenced the count it
got back. The new tests read the code and index through `_t_err_code` / `_t_err_index`, which
return -1 for a non-error, so a regression fails its assertion instead.

### Binary

994,328 B default (+5,464, nearly all of it the tests) and 1,013,312 B with `tpm`. Capacity:
`fn_table 3508`, `identifiers 95296`, `var_table 1503`.

### Performance

No change outside noise. The `libro_io` A/B against 2.11.2, five alternating runs, landed
within −2.4 to +3.1% on every bench. `filestore_load_10`, the path this release touches,
read +1.2%, and +0.9% with overlapping ranges over ten more rounds.

### Docs

- Threat model T1's residual records the fix and what is left: the lenient loaders, and
  truncation proper. T5's "malformed entries are skipped" line is corrected.
- SECURITY.md's FileStore row covers the refusal.
- The quickstart's `filestore_verify_streamed` comment and the `filestore_load_and_verify`
  example in integration.md name the new error.
- Counts move to 848 / 860 in README, CONTRIBUTING, CLAUDE.md, `testing`, `tpm-anchors` and
  `dependency-watch`.
- The roadmap's 2.11.x *JSONL readers* item is done and removed. `doc-health` rows are
  updated.

### Verification

- **Tests:** default 848/0 and `-D LIBRO_TPM` 860/0 (only the documented
  `_sigil_random_fill` duplicate).
- **Other harnesses:** fuzz is clean, including the `chain_import` and
  `filestore_verify_streamed` targets that now take the error path, and
  `tests/patra_uninit.cyr` exits 0.
- **Gates:** `ci.yml`'s step scripts, replayed locally, all pass: manifest completeness, the
  three raw-offset gates, raw syscalls, format, lint, build, ELF, tests, uninit repro, fuzz,
  benchmarks, the dangerous-pattern scan and the required-docs check.
- **dist:** `dist/libro.cyr` regenerated (7,763 lines), and a second `cyrius distlib`
  reproduces it and `dist/libro.deps` (`hashmap`) byte for byte.
- **Lock:** reset to the clean default (117 deps, 2 commit-pinned) after the TPM run.

## [2.11.2] - 2026-10-28

**Documentation and housekeeping. No library behaviour change.** `src/` changes are
comments only, and `build/libro` is byte-identical to 2.11.1's (988,864 B), so everything
2.11.1 wrote verifies unchanged. ⚠ **The ML-DSA and hybrid sign benches now sign a pinned
input.** Their numbers through 2.11.1 sampled a random rejection-loop count, so they are not
comparable with the new ones. See *Benchmarks*.

### Benchmarks — the ML-DSA "noise" was the input, not the box

`mldsa65_sign_entry` and `hybrid_sign_entry` had been flagged as noise since 2.8.11, and the
roadmap asked for a re-measure on a quiet box. A quiet box does not help:
- **The cause:** sigil signs ML-DSA-65 deterministically (FIPS 204, `rnd = 0^32`), and the
  rejection loop runs a number of attempts set by the (key, message) pair alone. The bench
  generated a fresh random key, and signed a freshly timestamped entry, on every run. Within
  a run every iteration repeated the same attempt count, so min/max stayed tight while the
  average moved between runs.
- **Measured with a scratch probe** that counts loop attempts over 200 random pairs: 1 to 25
  attempts, mean 4.83 (FIPS 204 expects 5.1). Sign time is linear in them, about 2.7 ms at
  one attempt plus about 0.7 ms per extra one, up to 19.8 ms at 25.
- **The fix:** both benches now sign one fixed pair, `_b_pq_entry` with a fixed 64-hex hash,
  under keys whose ML-DSA material `_b_pin_mldsa` rebuilds from a fixed seed (32 bytes of
  `0x07`). The pair takes 5 attempts. The key's buffers are rewritten through the derived
  accessors, so the bench adds no library API and no raw offset, and setup refuses to run if
  the pinned signatures do not verify. The verify benches use the same pair.
- **Ten alternating runs on the same box**, old bench against new:

  | Bench | Old range | Old spread | New range | New spread |
  |---|---|---|---|---|
  | `mldsa65_sign_entry` | 2.629–25.492 ms | 9.7× | 5.507–5.879 ms | 1.07× |
  | `hybrid_sign_entry` | 4.593–15.800 ms | 3.4× | 7.291–7.794 ms | 1.07× |

  Hybrid minus ML-DSA is now about 1.8 ms, which is `sign_entry`'s Ed25519 cost (1.7–1.8 ms),
  as it should be. The pinned numbers measure the implementation, not the spread a real signer sees across
  keys and entries. `docs/guides/testing.md` says so next to the bench table.

### Changed

- **Six `cyrius lint` deferral notes cleared.** Five were `XXX` false positives, on `\uXXXX`
  and on junk-suffix test data in `src/entry.cyr`, `src/file_store.cyr` and `src/main.cyr`;
  each line now carries `#skip-lint`. The sixth, "does NOT yet parse TSTInfo" in
  `src/timestamping.cyr`, is a real deferral and now cites roadmap 2.12.0 on that line. Every
  `src/*.cyr` file lints to 0 warnings and 0 untracked deferrals.
- **`src/main.cyr`'s bayan include comment** said libro's surface was `json_parse` /
  `json_get`. libro's modules call no bayan function; the hasher decodes with its own
  `json_str_decode`, and bayan is there for sigil-mldsa's `u256_*` helpers.
- `dist/libro.cyr` regenerated (version line and the comments above). `dist/libro.deps` is
  unchanged (`hashmap`).

### Removed

- **The four cc3-era repros in `tests/`:** `fixup_limit_repro.cyr`, `patra.cyr`,
  `patra_crash_repro.cyr` and `patra_standalone.cyr`. They documented cc3 crashes resolved
  long ago, gave `cc3` run instructions, and `patra.cyr` still said "full suite pending
  codegen investigation" though PatraStore has run in the main suite since 1.1.0. None ran in
  CI. `tests/patra_uninit.cyr`, which CI runs, stays. git history keeps the four.

- **Stale source comments corrected** (comment-only): `src/tpm_anchor.cyr` named agnosys
  as the TPM source; `src/file_store.cyr` said an over-64KB line "asserts" (it returns a
  `LIBRO_ERR_IO` error object since 2.8.11); `src/patra_store.cyr` said patra "has no bind
  parameters as of 1.9.3" above the function that binds all ten; `src/entry.cyr` gave
  `_entry_to_cstr` a `json_get` purpose nothing has.

### Docs

The roadmap's doc-currency pass. Every doc with version-tied claims was re-checked against
the tree, and each claim below against the source, the CHANGELOG or the sibling checkouts.

- **ADR status calls:** 0003 (HMAC signing) is *Superseded* by Ed25519 through sigil in
  1.0.2, and 0004 (MemoryStore primary) by FileStore (1.0.1) and PatraStore (1.0.2). 0001
  and 0002 stay *Accepted*, each with a dated note on what has since shipped. 0006 gains a
  correction: its consumer list named sigil and ark.
- **Consumers, re-checked 2026-10-28** against each sibling's `cyrius.cyml`: ten repos pin
  `[deps.libro]` — agnostic, argonaut, bote, cyrius-yeomans-descent, daimon, kybernet,
  nein, phylax, stiva, t-ron. agnostic is new to the list; aegis no longer pins libro and
  reaches it through nein. CLAUDE.md, `overview`, ADR 0006, `doc-health` and
  `integration` carry the corrected list.
- **`threat-model`** (last updated 2026-05-10): TPM boundary is sigil-tpm, not agnosys;
  `ct_eq*` from stdlib `lib/ct.cyr`; supply chain at 6.7.18 / 3.13.15 / 1.16.6; T10 names the
  bound parameters patra actually takes; new **T15** (canonical-form collisions), **T16**
  (Merkle second-preimage and proof binding) and **T17** (the unverified RFC 3161 token),
  each citing its audit findings; "RFC 3161 token" is no longer listed as a trusted asset.
- **`standards-mapping`:** TPM via sigil-tpm; "scalars emit verbatim" (false since 2.8.12)
  replaced by the 2.8.12 rules; the stdlib list read from `cyrius.cyml`, with the bayan
  carve; *Timestamp Integrity* states what libro does not verify.
- **`dependency-watch`:** test counts and capacity at 2.11.2; a bayan Unicode-table section;
  `sv_verify_batch` does not apply to libro (it verifies file artifacts, and it lives only
  in the monolith); the fixup table has grown on demand since cyrius 6.2.0; agnosys retired
  in 2.7.5, not 2.8.0; the TPM restore is a full re-sync, not a bare `cyrius deps`.
- **`integration`:** perf tables re-measured; the ML-DSA per-(key, message) cost; hybrid
  shipped in 2.3.0; the "prepared SELECT and COUNT" section described what 2.8.9 removed
  and is rewritten to what `patra_store.cyr` does.
- **`tpm-anchors`:** full re-sync to restore the default lib; tpm2-tools run by absolute
  path; PCR index bounds; fixed sealed-file names; its *Roadmap* section points at roadmap
  2.16.0.
- **`quickstart`:** the in-repo include list put the monolithic `lib/sigil.cyr` (~13 MB of
  `.bss`) in with no `lib/thread_local.cyr` before it, which SIGILLs. It now mirrors
  `src/main.cyr`, and every snippet on the page was compiled and run at 2.11.2.
- **`overview`:** the preimage diagram gains `hash_algorithm`; canonical-JSON rules at
  2.8.12; RFC 9162 domain separation; agnosys removed.
- **`SECURITY.md`:** the attack-surface table covers ML-DSA-65 / hybrid, the 2.8.11 / 2.8.12
  classes, `lib/ct.cyr`, `getrandom` UUIDs (it said `/dev/urandom`) and the unverified RFC
  3161 token; fuzz 12 targets (it said 11); both 2026-08-22 audits listed.
- **Counts:** README, CONTRIBUTING, `testing` and `tpm-anchors` still said 817 / 829 and
  CONTRIBUTING pinned 6.6.6; all read 819 / 831 and 6.7.18.
- **`doc-health`** is rewritten in place to present state, as its own header asks. The
  per-release pass logs (2.6.0–2.7.2) and the 5,300-character refresh header duplicated the
  CHANGELOG and are gone; the tier tables are current; a *Known gaps* section lists four
  items left alone and why.
- **Roadmap:** the 2.11.2 section is done and removed. The bayan Unicode-table item moves to
  *2.x.x — Blocked upstream* (unblocker: sigil or cyrius). The patra-issues line is dropped,
  since patra 1.16.1 fixed both. Line references are re-pointed after this pass.
- **A gap found in this pass, recorded, not fixed:** the three JSONL readers skip a line
  they cannot parse. A malformed *last* record therefore reads as a log one entry shorter:
  a probe that rewrote the last line's `{` as `{ZZZ` got `filestore_verify_streamed` → 2,
  success, where an edit that still parses is an integrity violation. Fixing it changes
  what verify and load return, which is not this release's scope. It is a new roadmap
  2.11.x item and part of threat model T1's residual.

### Verification

- **Tests:** default 819/0 and `-D LIBRO_TPM` 831/0 (1,007,848 B; only the documented
  `_sigil_random_fill` duplicate). `build/libro` is byte-identical to 2.11.1's, built from
  `git archive` of the 2.11.1 tree against the same `lib/`.
- **Other harnesses:** fuzz is clean, `tests/patra_uninit.cyr` exits 0, and all 33 benches
  run.
- **Gates:** `ci.yml`'s step scripts replayed locally: manifest completeness, the three
  raw-offset gates, raw syscalls, format, lint, build, ELF, tests, the uninit repro, fuzz,
  benchmarks, the dangerous-pattern scan, the required-docs check and version consistency
  all pass.
- **dist:** a second `cyrius distlib` reproduces `dist/libro.cyr` and `dist/libro.deps` byte
  for byte.
- **Docs:** every quickstart snippet compiled and run; every symbol the new threat-model
  sections cite exists in `src/`.
- **Lock:** reset to the clean default (117 deps, 2 commit-pinned) after the TPM run.

## [2.11.1] - 2026-10-28

**cyrius 6.7.18, sigil 3.13.15 and patra 1.16.6: the latest published tags, and each one
what 6.7.18 folds.** One source change, `patrastore_open` asking patra's new public
`patra_initialized()`. No preimage, proof or signature format changes, so everything 2.11.0
wrote verifies unchanged. ⚠ **The default binary grows 679,496 → 988,864 B (+45%).** Nearly
all of it is read-only Unicode data that bayan, which reaches every build through
sigil-mldsa, now carries and DCE cannot remove. See *Binary* below.

### Changed

- **Toolchain 6.7.9 → 6.7.18.** It builds with no new warning or error. `cyrius lint`
  output over `src/*.cyr` is byte-identical to 2.11.0's under 6.7.9, and `cyrfmt --check` is
  clean with 6.7.18's own `cyrfmt`.
- **`[deps.sigil]` and `[deps.sigil_tpm]` 3.13.12 → 3.13.15; `[deps.patra]` 1.16.0 → 1.16.6.**
  6.7.18 folds exactly these, so 2.11.0's one-patch-past-the-fold exception for sigil is gone.
  `lib/patra.cyr` is byte-identical to the 6.7.18 fold.
  - **What sigil 3.13.13–3.13.15 changes in libro's thin set:**
    - `crypto_scratch`'s lanes become a pool (CYRIUS-2026-0040). A thread holds a lane only
      while it uses one. `cbank()` takes nothing and answers the lane held, or 0.
    - Ed25519, ML-DSA and SHA-256 index function-scope arrays, for which any lane is
      correct. libro calls none of the lane-scoped entry points (ECDSA, the handle-less
      Poly1305 stream) and never called `crypto_bank_set`, now a no-op.
    - `sigil-tpm`'s child-process helper no longer dup2s or closes an fd onto itself. That
      used to start the child with stdout or stderr closed whenever the caller had one closed.
    - The rest is outside the thin set: X.509 nameConstraints (CYRIUS-2026-0042), the DER
      over-reads and slice-bounded parsers, and the ChaCha20-Poly1305 forgery.
  - **What patra 1.16.1–1.16.6 changes for libro:**
    - Both issues libro filed at 2.10.8 are fixed (1.16.1). `patra_open` refuses before
      `patra_init` (logs, returns 0, creates nothing) and there is a public
      `patra_initialized()`. `CREATE TABLE` checks the name before the 63-table cap, so a
      full database holding the table answers `PATRA_ERR_EXISTS`.
    - Failed `fdatasync`s, refused writes and refused allocations are reported, not taken
      for success (1.16.2). An autocommit statement that fails this way has still been
      applied.
    - Malformed BYTES / TEXT chains and refs read as `PATRA_ERR_PAGE` (1.16.5).
    - A negative `patra_bind_text` or insert length is `PATRA_ERR_PARAM` (1.16.6). libro
      binds `str_len` / `strlen` values only, so it never passes one.
- **`_ps_patra_ready` asks `patra_initialized()`** instead of reading patra's private
  `_patra_mtx`, so `src/` no longer depends on a patra internal.
  - `test_patrastore_open_refuses_without_patra_init` now clears the flag behind it
    (`_patra_inited`).
  - Since patra itself now refuses, the test's two open assertions would pass without libro's
    guard. Two new assertions on `_ps_patra_ready` pin the guard. Mutation-checked: with the
    guard forced to report "ready", exactly one assertion fails.
- **Two comments corrected for patra 1.16.1:** `_patrastore_ensure_table` and
  `test_patrastore_open_full_database` said a full database answers `PATRA_ERR_FULL`. The
  `SELECT COUNT(*)` probe stays, because it is not redundant. An autocommit `CREATE TABLE`
  whose sync fails answers `PATRA_ERR_IO` with the table created, and the probe then finds it.
  The roadmap records the open question of whether a store should open in that state.
- **Tests:** 817 → 819 default and 829 → 831 with `-D LIBRO_TPM` (the two assertions above).
- **Lock counts:** a full re-sync gives 117 (118 with `tpm`), unchanged. CI's
  `cyrius deps`-only resolve goes 58 / 59 → 66 / 67: `lib/math.cyr` and the seven
  `lib/unicode/` files.
  - New at 6.7.18: a bare `cyrius deps` after a `--features tpm` resolve warns about it
    itself. It names `lib/sigil_tpm_sigil-tpm.cyr` as outside the declared footprint.
  - `rm cyrius.lock && cyrius deps` still gives the clean default lock (2 commit-pinned).
    The tool's suggested `rm <file> && cyrius deps --lock` keeps the tpm commit pin.
  - The first resolve after the tag bump keeps the old commit pins and says so (fail-closed).
    Delete the gitignored `cyrius.lock` to re-pin.
- `dist/libro.cyr` regenerated (the version line and `_ps_patra_ready`). `dist/libro.deps` is
  unchanged (`hashmap`).

### Binary

**988,864 B default (+309,368) and 1,007,848 B with `tpm`.** DCE-off: 1,791,680 B. Capacity:
`fn_table 3498`, `identifiers 94961`, `var_table 1503`. The growth splits as follows, measured
by moving one pin at a time under the same toolchain:

| Step | Binary | Code | `string_data` |
|---|---|---|---|
| 2.11.0 pins, cyrius 6.7.9 | 679,496 | 535,248 | 58,232 |
| 2.11.0 pins, cyrius 6.7.18 | 963,120 | 535,048 | 400,287 |
| + sigil 3.13.15 | 963,816 | 534,872 | 400,440 |
| + patra 1.16.6 (= 2.11.1) | 988,864 | 558,568 | 400,629 |

- **+283,624 B comes from the 6.7.18 stdlib, and it is data, not code.** bayan 1.9.0 (folded
  from 6.7.13) added a markdown parser. Its `# Requires` block pulls all seven
  `lib/unicode/` files, and their tables are top-level string `var`s (about 307 KB). DCE
  removes unreachable functions, not global initializers, so the tables stay whether or not
  anything reads them.
- **bayan reaches every libro build through `sigil-mldsa`'s `# Requires`.** libro's own
  modules call no bayan function. sigil-mldsa calls bayan's legacy `u256_*` compat names,
  which only the monolith defines.
- **The fix is upstream.** Either sigil-mldsa requires `bayan-bigint` and calls
  `bayan_u256_*`, or DCE drops unread global initializers. Every consumer of sigil-mldsa
  carries the same tables. A minimal `[deps.libro]` consumer measures 653,520 B.
- **+25,048 B is patra 1.16.1–1.16.6's code** (the failure-path and allocation checks).
  sigil accounts for +696 B.

### Audited — the 6.7.10–6.7.18 silent-semantics changes do not reach libro

A comment- and string-stripped scan of `src/`, `benches/`, `fuzz/` and `tests/` (32 files)
checked each shape that compiles cleanly but now computes something else:

| Change | Shape | What libro has |
|---|---|---|
| Narrow struct fields packed at their width (6.7.10); narrow args, globals and derefs narrowed (6.7.16) | `u8` / `u16` / `u32` / `f32` / typed `*T` annotations | None anywhere |
| `Str` methods on a literal read garbage before 6.7.14 | `x.eq("lit")`, `.contains` / `.cat` / `.starts_with` / `.ends_with` | No method-call syntax; `str_eq()` is unchanged |
| A constant-initialized global no longer re-stores at startup (6.7.14 FE-15) | `var r = f();` followed by `var G = C;` that `f` writes | Each harness's `var r = main();` is its last declaration |
| Constant redeclaration folds (6.7.16 ZN-1); duplicate `var` now warns (6.7.12) | A top-level `var` declared twice in a file | None |
| A value builtin as a statement is an error (6.7.17) | `load8(p);`, `sizeof(x);` | None |

The DCE fixes (6.7.14 compaction, 6.7.18's reachability past 512 rounds) and the tail-call fix
(6.7.17) change code layout only. The suite, the TPM build, fuzz and every repro pass either
side.

### Performance

There is no change outside noise. Interleaved A/B with 2.11.0 (its pins under 6.7.9), five
runs each, all 33 benches; every per-run range overlaps:

| Bench | Median change | Note |
|---|---|---|
| `patra_append_50_full` / `_batch` | −2.0% / −1.2% | patra 1.16.0's WAL probe cost is unchanged |
| `patra_by_source_50`, `patra_load_all_50` | +1.2%, +1.5% | — |
| `sha256_64b`, `entry_hash`, `chain_*`, `merkle_*` | −2.5 to +0.2% | sigil's lane pool does not show |
| `sign_entry`, `verify_sig`, `mldsa65_verify_sig`, `hybrid_verify_sig` | −3.7 to −0.2% | — |
| `proof_build_unsigned_25` | +11.8%, then **+0.4%** over ten more rounds | The first was noise |
| `mldsa65_sign_entry`, `hybrid_sign_entry` | +58%, −4.4% | Ranges 2.6–16.0 ms and 5.3–12.0 ms: the known noise row (roadmap) |

### Docs

README, CLAUDE.md, quickstart, `dependency-watch` and `standards-mapping` name 6.7.18 /
3.13.15 / 1.16.6. `standards-mapping` had still named sigil 3.12.9 and patra 1.13.8. The
roadmap:
- moves 2.11.1's planned documentation pass to 2.11.2;
- closes the lockstep and `patra_initialized()` items;
- records the bayan measurement and the open probe question.

### Verification

- **Tests:** default 819/0 and `-D LIBRO_TPM` 831/0, locally and on a sibling-free copy
  resolved by `cyrius deps` alone. The TPM build prints only the documented
  `_sigil_random_fill` duplicate.
- **Other harnesses:** `tests/patra_uninit.cyr` exits 0, fuzz is clean, all 33 benches run,
  and all five `tests/` repros build with no warning and exit 0.
- **Gates:** manifest completeness, the three raw-offset gates and the raw-syscall gate are
  clean, run from `ci.yml`'s own step scripts.
- **dist:** `cyrius distlib` on the fresh copy reproduces `dist/libro.cyr` and
  `dist/libro.deps` byte for byte.
- **Consumer:** a minimal project declaring `[deps.libro]` (built through `CYRIUS_LOCAL=libro`)
  resolves libro's sigil and patra pins with it. It builds, opens a PatraStore and verifies a
  chain.

## [2.11.0] - 2026-10-14

**cyrius 6.7.9, sigil 3.13.12 and patra 1.16.0, the latest published tags.** No libro source
change was needed. The suite, the TPM build, fuzz, benches and every repro pass unmodified on
the 6.7 language minor. Every digest, proof and signature verifies exactly as under 2.10.8.

### Changed

- **Toolchain 6.6.20 → 6.7.9.** It builds with no new warning and no new error. The 6.7.x
  minor reserves `trait`, `const`, `true`, `false`, `do` and `dyn`, arity-checks every forward
  call, and refuses a range of new shapes. libro uses none of them.
- **`[deps.sigil]` and `[deps.sigil_tpm]` 3.13.10 → 3.13.12; `[deps.patra]` 1.15.2 → 1.16.0.**
  - **sigil is one patch past the fold.** These are the latest published tags. 6.7.9 folds
    patra 1.16.0 but sigil 3.13.11, so the sigil tag sits one patch past the fold, by the
    user's call. libro's thin set (`dist/sigil-mldsa.cyr`, `src/{sha_ni,sha256,hex}.cyr`) and
    `dist/sigil-tpm.cyr` differ between 3.13.11 and 3.13.12 **only in the `# Version:`
    header**. 3.13.12's one change, moving `hash_file_into`'s read buffer onto the stack, is
    outside them. So libro's suite still tests the code the fold ships, and cyrius 6.7.10
    folds 3.13.12. `cyrius deps` prints no shadow warning. `lib/patra.cyr` is byte-identical
    to the 6.7.9 fold.
  - **What sigil 3.13.11 brings to libro's thin set:**
    - `sha256()` (and `sha384()`) now zero their context before returning (LOW). The final
      state is the digest and the block buffer holds the message tail, so both used to stay
      in memory after the call. `sha512()` has done this since 3.13.1.
    - The TPM bundle's child-process helper sets non-blocking mode through the stdlib's
      `fd_set_nonblocking`, where it used a raw `fcntl` pair whose results it ignored. A
      refusal now kills and reaps the child and returns Err.
    - `sigil-mldsa`'s `# Requires` block drops four leaves it does not need.
    - The rest of 3.13.11 (`pem_decode_privkey` wiping its key, and more) is outside libro's
      thin set.
  - **patra 1.16.0 changes no SQL libro issues.** 1.16.0 turns five silent wrong answers into
    errors: `LIMIT 0`, `SUM`/`MIN`/`MAX` over a non-`INT` column, identifiers over 31 bytes,
    and `ORDER BY` an unknown or `TEXT`/`BYTES` column. libro's statements are short
    `STR`-column `CREATE TABLE` / `CREATE INDEX`, `SELECT *`, `SELECT COUNT(*)` and
    `WHERE src = ?`, and none of them changes.
  - **WAL recovery now runs before every statement** (patra's fix for a survivor reading a
    dead process's uncommitted rows). That probe has a cost; see Performance below.
- **`cyrius.cyml`'s `path` comment states the 6.7.6 rule.** A `path` beside `git`/`tag` is a
  dev override: a default resolve ignores it and builds the tag, printing `hint: 1 dep has a
  local checkout not in use`. `CYRIUS_LOCAL=<dep>` builds the checkout into
  `build/local-deps/lib/` and leaves `lib/` and `cyrius.lock` untouched. Both were verified on
  a bote checkout. The old text said `path` beats `tag`, which stopped being true at 6.7.6.
  The rule itself, no committed `path` line, is unchanged.
- **Binary:** 679,496 B default (+3,568 B) and 698,488 B with `tpm` (+3,568 B), DCE,
  measured. 2.10.8's exact pins built under 6.7.9 measure 675,368 B, so the toolchain saves
  560 B. With sigil moved to 3.13.12 and patra left at 1.15.2, the size is still 675,368 B,
  so patra 1.16.0 accounts for all of the +4,128 B. Capacity: `fn_table 3093`,
  `identifiers 82404`, `var_table 1169`. Lock counts are unchanged: 117 / 118 on a full
  re-sync, and 58 / 59 for CI's `cyrius deps`-only resolve.
- `dist/libro.cyr` regenerated by the 6.7.9 `distlib`; only the version header line changes.
  `dist/libro.deps` is unchanged (`hashmap`).

### Fixed

- `tests/patra_standalone.cyr` built with `assigning non-pointer to typed pointer` (line 96).
  It is the `#derive(accessors)` return-type class in `dependency-watch.md`: a `Str`-typed
  local reassigned from an accessor. The suite has initialized such locals from
  `libro_empty_str()` since 2.8.11, and this repro never got the change. Every `tests/`
  repro now builds with no warning.

### Audited — the 6.7.x silent-semantics fixes do not reach libro

Three 6.7.x changes alter what already-compiling code computes, so a green suite proves
nothing about them. A comment- and string-stripped scan of `src/`, `benches/`, `fuzz/` and
`tests/` checked each shape:

| Change | Old behaviour | What libro has |
|---|---|---|
| A lone `!` (6.7.3) | Silently dropped before 6.7.3, so `if (!ok)` ran as `if (ok)` | None anywhere |
| The 6.6.10–6.7.8 constant-fold bug | Dropped a unary `-` on a named constant, or any unary `~`, when an operator and an integer literal followed (`-K + 10` was 15) | No such shape. The two `-1 &&` sites in `src/proof.cyr` negate a literal, which was always right |
| A typed `*T` pointer step leaking through operators (fixed 6.7.9) | The step leaked through operators | No typed pointers at all |

libro also has no `println` of a variable (6.7.6 prints an `i64` as a number) and no
exec-family call (6.7.9 resets child signals). CLAUDE.md records this alongside the earlier
`_cfo` entry.

### Performance

patra 1.16.0's per-statement WAL probe costs libro **+5–7% on appends**. Reads and
everything else are within noise. Interleaved A/B under 6.7.9, five runs each, 2.10.8's pins
against these, medians:

| Bench | Change | Per-run ranges |
|---|---|---|
| `patra_append_50_full` | **+7.0%** | 3,206–3,289 vs 3,461–3,582 µs; no overlap |
| `patra_append_50_batch` | **+5.3%** | no overlap |
| `patra_by_source_50` | +1.3% | overlap |
| `patra_load_all_50` | +0.5% | overlap |
| `filestore_load_10`, `export_csv_100`, `export_jsonl_100` (code untouched) | −1.1 to −0.1% | — |

patra's 1.16.0 notes measure the probe at about 2.5 µs per statement; patra's roadmap carries
the item that would make it free.

sigil 3.13.11's context wipe costs `sha256_64b` **+4.2%** (0.57 → 0.59 µs; the ranges just
touch), in line with sigil's own +3.6% measurement. It does not show at entry level: the same
interleaved A/B of all 18 core benches puts `entry_hash`, `chain_append_100`,
`chain_verify_100`, the Merkle rows and every sign/verify row within ±2.3%, with every range
overlapping.

### Docs

README, CLAUDE.md, quickstart, `dependency-watch` and `standards-mapping` name 6.7.9 / 3.13.12
/ 1.16.0. CLAUDE.md records the sigil-past-the-fold exception, the 6.7.6 `path` rule and the
silent-semantics audit.

### Verification

- **Tests:** default 817/0 and `-D LIBRO_TPM` 829/0, both locally and on a sibling-free tree
  resolved by `cyrius deps` alone. The TPM build prints only the documented
  `_sigil_random_fill` duplicate. `tests/patra_uninit.cyr` exits 0, fuzz is clean, all 33
  benches run, and all five `tests/` repros exit 0.
- **Format and lint:** `cyrfmt --check` is clean per file with 6.7.9's own `cyrfmt`, which
  is what CI installs. `cyrius lint` output is byte-identical to 2.10.8's under 6.6.20.
- **CI gates:** the source gates return rc 0 under `bash -eo pipefail`, run from `ci.yml`
  verbatim. `cyrius distlib` exits 0 and `--check` is clean.
- **Consumers:**
  - A scratch project declaring only its own four stdlib leaves builds against the bundle
    and runs chain, Merkle-proof and PatraStore round trips.
  - bote, moved to 6.7.9 and built against this tree with `CYRIUS_LOCAL=libro`, passes
    `bote.tcyr` 441/0, `bote_libro_tools` 38/0 and `bote_fs_tools` 26/0. Its two build
    warnings come from the sigil 3.13.11 fold that 6.7.9 gives it, the `hash_file_into`
    buffer that 3.13.12 fixes. They are not from libro.

## [2.10.8] - 2026-10-14

**PatraStore fails cleanly instead of killing the process: before `patra_init()`, on a full
patra file, and on every call handed a failed open's 0.** Every successful path is
unchanged: the hash preimage, the on-disk schema and the API. Chains written by 2.10.7 open
and verify exactly as before.

### Fixed

- **`patrastore_open` before `patra_init()` died with SIGSEGV and no diagnostic.** Found by
  2.10.7's scratch consumer, which followed the quickstart (it omitted the call until
  2.10.7). Both faults are inside `patra_open`:
  - The page slab reads a thread-local slot on a thread with no TLS block, and
    `patra_init` is what installs that block.
  - With a block installed by hand, `pc_register` locks `_pc_mtx`, a mutex only
    `patra_init` creates.

  `patrastore_open` now logs `patrastore: patra_init() has not run` and returns 0 before it
  calls `patra_open`, so no file is created. patra has no public "initialized?" query, so the
  check reads patra's private `_patra_mtx`, which only `patra_init` assigns; a rename in
  patra fails libro's build rather than the check. It does not call `patra_init()` lazily.
  That would install a TLS block on whichever thread opens first, which patra forbids on a
  `thread_create` worker, and it would replace mutexes another thread may hold. Tests:
  - `test_patrastore_open_refuses_without_patra_init` (2 assertions) runs in the suite. The
    suite's `main` calls `patra_init()` first, so the test clears that one global for the
    call and then restores it.
  - New `tests/patra_uninit.cyr` is the real case, a process that never calls
    `patra_init`. CI now builds and runs it.

  With the guard removed, the in-suite test fails 2 assertions and the repro exits 139.
- **Seven unguarded handle reads reached eleven public functions.** `patrastore_append`,
  `_load_all_or_err` (and through it `_load_all`, `_load_and_verify`, `_query`), `_len` (and
  `_is_empty`), `_by_source` (whose guard tested `source` after reading `s`), `_begin`,
  `_commit` and `_rollback` read the handle with no `s == 0` check. Since a failed open
  returns 0, a caller that missed one failed open died at its next store call. Each now
  follows its siblings' existing convention:

  | Functions | On a 0 handle |
  |---|---|
  | `append`, `begin`, `commit`, `rollback` | `PATRA_ERR_IO` |
  | `load_all_or_err`, `load_and_verify` | a `LIBRO_ERR_STORE` error object |
  | `load_all`, `query`, `by_source` | an empty vec |
  | `len` | 0 |
  | `is_empty` | 1 |

  `test_patrastore_null_store_is_safe` has 11 assertions. Removing any one of the seven
  guards makes the suite dump core in the PatraStore group; all seven were checked.
- **A full patra file with no `audit_entries` "opened".** patra caps a file at 63 tables, so
  `CREATE TABLE audit_entries` there fails with `PATRA_ERR_FULL`. Until now
  `patrastore_open` returned the handle anyway, and every append and load on it then
  failed. It now closes the database and returns 0. patra also checks that cap *before* the
  table name, so a full file that does hold `audit_entries` gets `PATRA_ERR_FULL` too.
  Measured: below the cap the same statement returns `PATRA_ERR_EXISTS`. So after any other
  error, `patrastore_open` runs `SELECT COUNT(*)` on the table before concluding it is
  missing, and that store still opens.

  `test_patrastore_open_full_database` (7 assertions) builds both files and checks the cap:
  the fixture accepts 63 tables and refuses a 64th. Removing the refusal fails 1 assertion.
  Removing the existence probe fails 3: the valid store is refused, and its append and read
  fail with it.
- **A failed `patrastore_open` leaked its 32-byte handle.** The handle was allocated before
  `patra_open` and never freed when the open failed. It is now allocated after the database
  opens. `test_patrastore_failed_open_does_not_leak` (2 assertions) relies on the freelist
  returning the most recently freed block of a size class. It frees a 32-byte block, makes
  the open fail, and expects that same block from the next allocation. Restoring the old
  order fails it.

### Filed upstream (patra), to be repaired later

- `patra/docs/development/issues/2026-10-14-patra-open-faults-without-patra-init.md`: both
  faults, with a patra-only repro (exit 139, and still 139 with only `thread_local_init()`
  added). It also records that the comments calling a skipped `patra_init` a supported
  "no-op contract" are stale, and suggests failing closed in `patra_open` plus a public
  `patra_initialized()`.
- `patra/docs/development/issues/2026-10-14-create-table-full-masks-exists.md`: the
  cap-before-name order in `tbl_create`, with the measured return codes.
- patra's `roadmap.md` "Consumer-filed bugs" line points at both. Both are present in
  patra's 1.16.0 source as well as the 1.15.2 fold libro tests.

### Changed

- The `src/patra_store.cyr` header states the `patra_init()` precondition and the 0-handle
  contract. Its claim that the SELECT and COUNT statements are "parsed once at open" is
  gone; it has been untrue since 2.8.9.
- CI: new step "Uninitialized-patra repro" builds and runs `tests/patra_uninit.cyr`.
- Binary: 675,928 B default (+1,024 B) and 694,920 B with `tpm` (+5,128 B), DCE, measured.
  Capacity: `fn_table 3084`, `identifiers 82054`, `var_table 1159`.
- `dist/libro.cyr` regenerated. `dist/libro.deps` is unchanged (`hashmap`).

### Performance

The guards cost nothing measurable. Interleaved A/B, five runs each, against the 2.10.7
`patra_store.cyr`, medians:

| Bench | Change |
|---|---|
| `patra_append_50_full` | +0.9% |
| `patra_append_50_batch` | −0.6% |
| `patra_load_all_50` | −1.0% |
| `patra_by_source_50` | +0.5% |

Every pair's per-run ranges overlap. Absolute values ran about 10% above this morning's
2.10.7 run for both builds alike, as did the untouched `filestore_load_10`.

### Docs

- `testing.md`:
  - New CI-gate row for the uninitialized-patra repro.
  - The dist-freshness row now names the `.deps` sidecar and the bare `distlib` (missed in
    2.10.7).
  - The PatraStore group lists the new coverage.
- Test counts 795 / 807 → 817 / 829 in README, CONTRIBUTING, CLAUDE.md, quickstart,
  `testing.md` and `tpm-anchors.md`.
- CLAUDE.md records that `patrastore_open` reads patra's private `_patra_mtx`.

### Verification

- Tests: default suite 817/0 and `-D LIBRO_TPM` 829/0. Fuzz is clean and all 33 benches run.
- Format and lint: `cyrfmt --check` is clean per file, and `cyrius lint` output is
  byte-identical to 2.10.7's.
- CI gates: the source gates (manifest completeness, raw-offset allowlist / guard / bound,
  no raw syscalls, security scan) return rc 0 under `bash -eo pipefail`, run from
  `ci.yml` verbatim. `cyrius distlib --check` returns 0.

## [2.10.7] - 2026-10-14

**cyrius 6.6.20, with sigil 3.13.10 and patra 1.15.2 matching its folds; `dist/` regenerated
by the 6.6.18+ `distlib`.** No libro source change; every digest, proof and signature
verifies exactly as under 2.10.6.

### Changed

- **Toolchain 6.6.14 → 6.6.20; `[deps.sigil]` and `[deps.sigil_tpm]` 3.13.7 → 3.13.10;
  `[deps.patra]` 1.15.1 → 1.15.2.** 6.6.20 folds sigil 3.13.10 and patra 1.15.2, so both
  tags again equal the folds. The vendored thin sigil files are byte-identical to sigil's
  `3.13.10` tag, and `lib/patra.cyr` is byte-identical to the 6.6.20 fold. Over 3.13.7 the
  thin set gains the SHA-NI path's scrub of the xmm registers and packed state after the
  final block (3.13.8), the `_sigil_wipe64` helper, a branch-free portable high-half
  multiply (compiled only off x86-64) and a `# Requires` include block. patra 1.15.2 changes
  no source. Built under 6.6.20 with 2.10.6's pins, `cyrius build` warns that `./lib/`
  shadows the pinned snapshot (patra 1.15.1 against the 1.15.2 fold); this release clears it.
- **`dist/libro.cyr` opens with a `# Requires` block, and `dist/libro.deps` drops from 27
  leaves to 1 (`hashmap`).** From cyrius 6.6.18, `distlib` writes the sidecar as exactly the
  stdlib leaves its compile-verify proves the bundle needs. It is no longer a copy of
  libro's `[deps] stdlib`. sigil-mldsa and patra now carry their own `# Requires` blocks,
  and those supply everything else. Dropped leaves: `assert alloc freelist str string vec
  syscalls io fs fmt bayan sakshi chrono tagged process ct keccak thread thread_local slice
  random atomic sync bench fnptr test`. **Consumer impact:** a consumer that calls one of
  these from its own code, and got it only through libro's sidecar, now has to list it in
  its own `[deps] stdlib` (cyrius `docs/development/ecosystem-migration-6.6.18.md`).
  Verified two ways:
  - A scratch consumer that declares only `alloc freelist str fmt` builds against the
    bundle. It runs chain append and verify, a Merkle inclusion proof, and a PatraStore
    write and read.
  - bote at its current manifest, moved to 6.6.20 and pointed at this tree, builds and
    passes `bote.tcyr` 441/0, `bote_libro_tools` 38/0 and `bote_fs_tools` 26/0.
- **Binary:** 674,904 B default (+17,400 B) and 689,792 B with `tpm` (+17,624 B), DCE,
  measured. The growth comes from the 6.6.20 toolchain: 2.10.6's exact pins built under
  6.6.20 also measure 674,904 B. Capacity: `fn_table 3078`, `identifiers 81837`,
  `var_table 1159`. The default build prints no warning. The `tpm` build prints only the
  documented `_sigil_random_fill` duplicate.
- **Lock counts:** a clean full re-sync locks 117 entries (was 116) and `--features tpm`
  locks 118. CI's `cyrius deps`-only resolve locks 58 / 59 (was 56 / 57). The three new
  entries are `poison` (6.6.18's `freelist` includes it), and `sys` and `result` (reached
  through sigil-mldsa's `# Requires` block). Since 6.6.20 the lock also keeps a commit pin
  after it is recorded. So after a `--features tpm` resolve, a bare `cyrius deps` reports 3
  commit-pinned entries until `cyrius.lock` is deleted.

### Fixed

- **CI's dist-freshness gate now checks `dist/libro.deps`, and `distlib` runs without
  `|| true`.** Before this, `ci.yml` and `release.yml` ran `cyrius distlib || true`, with the
  comment "self-compile check fails on external-dep refs (sigil)", and diffed only
  `dist/libro.cyr`. Under 6.6.20, `distlib` compile-verifies the bundle and exits 0, both on
  this tree and on a CI-shaped `cyrius deps`-only tree after the TPM step's resolve. So the
  `|| true` could only hide a real failure. The sidecar is now a compile-verified consumer
  contract, and the gate never compared it. Run verbatim under `bash -eo pipefail`, the new
  step returns rc 0 on this tree. It returns rc 1 when `assert` is planted in a committed
  `dist/libro.deps`; the old gate passed that plant.

### Removed

- **Two `cyrius.cyml` rules that no longer hold at the 6.6.20 pin.**
  - "No comments inside the array" is gone: 6.6.17's single manifest reader skips them.
    Verified: a comment containing `]`, placed mid-`stdlib`, still resolves every entry
    after it.
  - "Never write a bracketed `deps.NAME` header in a comment" is gone: 6.6.20 anchors
    `distlib`'s header match. Verified: `[deps.hashmap]` and `[deps.patra]` in comment prose
    leave the bundle and sidecar byte-identical.

  The `path` rule stays. Its 2.10.4 incident narrative is dropped from the manifest; it is
  recorded under [2.10.5].

### Docs

- README, CLAUDE.md, quickstart, `dependency-watch` and `standards-mapping` name 6.6.20 /
  3.13.10 / 1.15.2.
- `DEPS-PATTERN.md` and quickstart: `cyrius deps` vendors the bundle as `lib/libro.cyr`, not
  `lib/libro_libro.cyr` (bote's `lib/` shows `libro.cyr` under 6.6.14 as well). The contract
  checklist now names the sidecar. quickstart's usage example now calls `patra_init()`. It
  was missing, and the scratch consumer above died with SIGSEGV in its first
  `patrastore_open` until the call was added.
- Roadmap: completed items removed.

### Verification

Default suite 795/0 and `-D LIBRO_TPM` 807/0, both locally and on a sibling-free tree
resolved by `cyrius deps` alone. Fuzz is clean, all 33 benches run, and the four `tests/`
repros build and exit 0. `cyrfmt --check` is clean per file. `cyrius lint` output is byte-identical
to 6.6.14's, run in a 6.6.14-pinned copy of the tree. That output is no warnings plus the
six existing untracked-deferral notes: five `XXX` matches on `\uXXXX` and junk-suffix test
data, and one `not yet` in `src/timestamping.cyr`.

## [2.10.6] - 2026-10-03

**sigil 3.13.7 and cyrius 6.6.14, in lockstep with the sigil 6.6.14 folds.** No libro
source change; every digest, proof and signature verifies exactly as under 2.10.5.

### Changed

- **`[deps.sigil]` and `[deps.sigil_tpm]` 3.13.4 → 3.13.7, toolchain 6.6.10 → 6.6.14.**
  The sigil tag equals the sigil the pinned cyrius folds: 6.6.13 folds 3.13.6 and 6.6.14
  folds 3.13.7. libro's own build vendors this thin set, so its suite now runs sigil
  3.13.6's thread-safe first-use init. 3.13.4's thin set differs from the 6.6.14 fold in 3
  of the 213 functions they share: `cbank`, `crypto_tls_main_init` and
  `sha256_global_init`. Those used a check-then-set init, which can hand a second thread a
  half-built SHA-256 table or leave the main thread without its crypto block. At 3.13.7 all
  220 shared functions and all 66 shared globals are identical to the fold, and so are the
  59 functions the `tpm` bundle shares with it. bote lists the `sigil` fold as a stdlib
  leaf and declares no sigil of its own. Since cyrius 6.6.11 the resolver keeps the fold
  over a thin profile of a stdlib leaf, so none of this thin set reaches bote's `lib/`, and
  bote's lock pin for sigil now names the 3.13.7 it compiles instead of 3.13.4. The two
  sigil tags still move together.
- The vendored thin sigil files are byte-identical to sigil's `3.13.7` tag
  (`dist/sigil-mldsa.cyr`, `src/{sha_ni,sha256,hex}.cyr`). `lib/patra.cyr` (1.15.1) is
  byte-identical to the 6.6.14 fold.
- `dist/libro.cyr` regenerated (header only). `dist/libro.deps` is unchanged (27 leaves).
- Binary: 657,504 B default (+400 B) and 672,168 B with `tpm` (+392 B), DCE, measured. The
  growth is the 6.6.14 stdlib, since libro's source is unchanged. The default build prints no
  warning on 6.6.14. The `tpm` build prints only the documented `_sigil_random_fill`
  duplicate.

## [2.10.5] - 2026-09-30

**patra 1.15.1, matching the cyrius 6.6.10 fold; no committed `path` deps; the raw-syscall
CI step holds under pipefail.** No libro source change. Toolchain stays 6.6.10.

### Changed

- **`[deps.patra]` 1.14.3 → 1.15.1.** cyrius 6.6.10 (and 6.6.11) fold patra 1.15.1, so
  libro's `./lib/patra.cyr` at 1.14.3 shadowed the fold (the `cyrius deps` shadow-lib
  notice) and libro's suite tested a different patra from the one bote gets when it
  consumes `dist/libro.cyr`. At 1.15.1 the vendored `lib/patra.cyr` is the fold byte for
  byte. patra 1.15.0 moved its raw syscalls to stdlib wrappers and 1.15.1 fixed the CSPRNG
  fallback; neither changes an API libro calls.
- **Every `path` line is out of `cyrius.cyml`** (`path = "../sigil"` on `deps.sigil` and
  `deps.sigil_tpm`, `path = "../patra"`). `path` beats `tag`, so on a machine with sibling
  checkouts a local resolve vendored the working trees while CI vendored the tags: the
  `../patra` checkout was at 1.15.1 beside the 1.14.3 pin, and `../sigil` is mid-release.
  The manifest rule now says a `path` line is never committed.
- `dist/libro.cyr` regenerated (header only); `dist/libro.deps` unchanged (27 leaves).
- README, CLAUDE.md and `docs/development/dependency-watch.md` name patra 1.15.1.
- Binary: 657,104 B default (−48 B), 671,776 B with `tpm` (DCE, measured). Capacity:
  `fn_table 2936`, `identifiers 78586`, `var_table 1106`.

### Fixed

- **CI "No raw syscalls" failed under `pipefail`.** The per-file
  `sed | grep | sed` pipeline in the `HITS=$(for f in …; done)` loop had no `|| true`. A
  clean file makes grep exit 1; under `pipefail` that is the loop's status, so the
  assignment fails and `set -e` ends the step silently with rc 1 before it can print
  "clean". GitHub runs an unspecified `shell:` as `bash -e` without pipefail, which is the
  only reason the step was green. With `|| true` per file the step, run verbatim, gives
  rc 0 and "clean" under both `bash -e` and `bash -eo pipefail`, and a planted
  `syscall(60, 0)` still gives rc 1 with the site named under both.

## [2.10.4] - 2026-09-29

**sigil 3.13.4, in lockstep with the sigil cyrius 6.6.10 folds.** No libro source change;
every digest, proof and signature verifies exactly as under 2.10.3.

### Changed

- **`[deps.sigil]` and `[deps.sigil_tpm]` 3.12.18 → 3.13.4, toolchain 6.6.6 → 6.6.10.**
  bote declares the `sigil` stdlib fold AND consumes libro's thin sigil
  (`lib/sigil-mldsa.cyr` + `lib/sigil_{sha_ni,sha256,hex}.cyr`) through `dist/libro.cyr`,
  so both land in one unit. That is benign only while libro's sigil tag equals the
  version the pinned cyrius folds. Every cyrius from 6.6.7 on folds sigil 3.13.x, and
  3.13.x changed the arity of five ML-DSA sponge helpers (`_mldsa_shake_squeeze_blocks`
  3 → 4, `_mldsa_sv_init` 0 → 1, `_mldsa_sv_absorb` 2 → 3, `_mldsa_sv_finalize` 0 → 1,
  `_mldsa_sv_squeeze` 2 → 3). A bote build at cyrius 6.6.10 against libro 2.10.3 therefore
  failed with those 5 arity errors. At 3.13.4 the thin set is a strict subset of the fold
  with no arity mismatch. The two sigil tags still move together.
- The vendored thin sigil files are byte-identical to sigil's `3.13.4` tag
  (`dist/sigil-mldsa.cyr`, `src/{sha_ni,sha256,hex}.cyr`), resolved from the tag with
  `path = "../sigil"` commented out.
- `dist/libro.cyr` regenerated (header only). `dist/libro.deps` drops `sys` (27 leaves).
- Binary: 657,152 B default, 671,824 B with `tpm` (DCE, measured).
- patra stays at 1.14.3. cyrius 6.6.10 folds patra 1.15.1, so `cyrius deps` now prints
  a shadow-lib notice for `lib/patra.cyr`; the pinned 1.14.3 is what libro builds against.

## [2.10.3] - 2026-09-21

**No raw syscalls left.** 18 sites replaced by the stdlib wrapper (19 counting
2.10.2's `get_epoch_secs`), a CI gate so none come back, and no format change:
every digest, proof and signature verifies exactly as under 2.10.2.

### Changed

- **Every kernel touch goes through the stdlib wrapper.** libro had been
  hard-coding kernel ABI in three shapes: the x86_64 *number* (`syscall(60, r)`
  to exit every bench, fuzz and repro harness), the symbolic number still
  issued raw (`syscall(SYS_LSEEK, fd, 0, 2)`, `syscall(SYS_EXIT, r)`), and a
  hand-rolled `/dev/urandom` open/read/close in `uuid_v4` with a separate raw
  `SYS_GETRANDOM` arm for agnos. Every one has had a stdlib wrapper for
  releases — `signing.cyr` and `timestamping.cyr` were already drawing from
  `random_bytes` while `uuid_v4` next to them still opened the device by hand.
  Same defect class as 2.10.2's `syscall(228)` and the sigil / patra bumps
  that release took.

  | was | now |
  |---|---|
  | `syscall(SYS_LSEEK, fd, 0, whence)` ×3 (`file_store`, `chain_io`) | `xlseek(fd, 0, whence)` — io's portable spelling |
  | `/dev/urandom` open/read/close; agnos `syscall(SYS_GETRANDOM, …)` | `random_bytes(buf, 16)`, one path on every target |
  | `syscall(SYS_WRITE, 2, msg, n)` ×3 / `syscall(SYS_EXIT, 74)` ×3 | `eprint(msg, n)` / `sys_exit(74)` |
  | `syscall(60, r)` ×6 / `syscall(SYS_EXIT, r)` ×2 harness exits | `sys_exit(r)` |

  Why it matters beyond hygiene: a raw number is one target's ABI. 60 is
  `exit` on x86_64 only; 8 is `lseek` on Linux and `dup` on agnos;
  `/dev/urandom` is absent in early boot, a chroot or a landlocked process —
  kybernet runs libro as PID 1 — and the agnos arm was a second code path to
  keep correct. `uuid_v4` now has one path and the same CSPRNG source as the
  rest of the file. The failure message for a short read is unchanged
  (`libro: getrandom failed (fail-closed)`, exit 74).

- **CI gate "No raw syscalls (stdlib wrappers only)"** strips comments from
  `src/`, `benches/`, `fuzz/` and `tests/` and fails on any `syscall(`.
  Mutation-checked: a planted `syscall(60, 0)` is reported with file:line.
  The rule is in CLAUDE.md's DO-NOT list and the testing guide's gate table.

### Verified

- Default **652,128 B** (2.10.2: 652,200), **795 passed, 0 failed**;
  `--features tpm -D LIBRO_TPM` **670,840 B**, **807 passed, 0 failed** (one
  expected duplicate `_sigil_random_fill` warning).
- Three benches + fuzz (12 targets) clean and exiting through `sys_exit`; the
  three standalone repros under `tests/` build and exit 0; `cyrfmt --check`
  and `cyrius lint` per-file over `src/`: 0 warnings. Toolchain and dependency
  pins unchanged from 2.10.2 (cyrius 6.6.6, sigil 3.12.18, patra 1.14.3).
- The simulated consumer from 2.10.2 (a project declaring only
  `[deps.libro]`) rebuilt against the new bundle, appended and verified a
  chain — `random` was already a sidecar leaf, so nothing changes downstream.

## [2.10.2] - 2026-09-21

Toolchain and dependency bump. No format change: every digest, proof and
signature verifies exactly as under 2.10.1.

### Changed

- **Toolchain `6.6.2` → `6.6.6`**, and the three dependency pins:

  | dep | was | now |
  |---|---|---|
  | sigil | 3.12.16 | **3.12.18** |
  | sigil_tpm | 3.12.16 | **3.12.18** |
  | patra | 1.14.1 | **1.14.3** |

  6.6.6 folds sigil 3.12.18 and patra 1.14.3, so the pins and the stdlib fold
  agree. Both bumps are the aarch64 / Darwin repair of raw x86_64 syscall
  numbers and numeric open flags (patra's WAL `O_NOFOLLOW` followed symlinks
  on aarch64 and truncated the target; sigil's `agnosys_uname` was dead
  there), and both need the `O_NOFOLLOW` / `O_DIRECTORY` stdlib symbols cyrius
  6.6.4 introduced — **the pins move together or not at all.** Measured: the
  2.10.1 manifest with a patra 1.14.3 sibling checkout fails to compile with
  six `undefined variable 'O_NOFOLLOW'` / `'O_DIRECTORY'` errors in
  `lib/patra.cyr`, because `path = "../patra"` beats the tag locally.

- **`get_epoch_secs` delegates to stdlib `clock_epoch_secs()`** instead of a
  raw `syscall(228, 0, buf)`. 228 is x86_64 `clock_gettime`; the aarch64 backend
  translates it, but the arm64 macOS route returns nanoseconds in the register
  and never fills the timespec, so every timestamp there read back as the
  epoch. chrono spells the clock per target (Linux, agnos, Darwin, Windows).
  The same defect class the two dependency bumps above fix. Also drops the
  lazily allocated 16-byte `_ts_buf` global.

- **`cyrius.cyml` rewritten as a manifest, 234 → 139 lines.** The comment
  blocks had become a changelog — version-by-version narratives of past
  pin moves, dated incident write-ups, size measurements at old toolchains,
  cross-references into this file. Every one of those facts already lives in
  CHANGELOG, CLAUDE.md or the audit reports. What remains states the present
  rules only: why the [lib] order matters and why `tpm_anchor` is absent, the
  no-comments-inside-the-array rule, why sigil is a thin surface and not the
  fold, why `sigil_tpm` is optional and moves in lockstep, why patra stays a
  git dep (bote), and the two comment hygiene rules for the deps section.

- **`dist/libro.deps` gained a `sys` leaf (27 → 28).** Not a libro
  requirement: `grep -w` over the bundle finds no `lib/sys.cyr` symbol. It is
  an artifact of distlib's compile-verify loop, which sees the thin
  `deps.sigil` symbols (`SIG_ALG_*`, `ed25519_*`) as undefined, attributes
  them to the monolithic `lib/sigil.cyr` fold, splices that in, and then
  records what the *monolith* needs — 3.12.18's `sys_uname` — as a leaf of
  libro. Harmless for consumers (one more stdlib file copied), committed as
  the tool's honest output. The verify loop does not put a named dep's own
  resolved modules in scope, which is the upstream gap.

### Verified

- Default **652,200 B**, **795 passed, 0 failed**; `--features tpm -D LIBRO_TPM`
  **670,912 B**, **807 passed, 0 failed** (one expected duplicate
  `_sigil_random_fill` warning). Capacity `fn_table 2874 / 131072`,
  `identifiers 77209 / 8388608`, `var_table 1103 / 1048576`.
- Three benches + fuzz (12 targets) clean; `cyrfmt --check` and
  `cyrius lint` per-file over `src/`: 0 warnings.
- A/B against the 2.10.1 tree at its own 6.6.2 / 3.12.16 / 1.14.1 pins,
  resolved from git tags in a sibling-free directory: 33 benches flat within
  noise. `proof_build_unsigned_25` 74–80 µs → 66–70 µs across three runs;
  `chain_review_100` 236 µs → 240–246 µs. The ML-DSA sign rows swing ±40% on
  either binary and are not reported as a delta.
- **Sibling-free reproduction** (no `../sigil`, no `../patra`; both resolved
  from GitHub at the new tags, 2 commit pins in the lock): default and TPM
  binaries byte-identical to the sibling build, same counts, same
  `dist/libro.cyr` and sidecar.
- **Simulated consumer**: a project declaring only `[deps.libro]` →
  `dist/libro.cyr` resolved sigil (thin) and patra transitively from libro's
  manifest, built, appended two entries and verified the chain. The module
  lands at `lib/libro.cyr`.
- Lock counts at 6.6.6 after `rm -rf lib && cyrius lib sync --full &&
  cyrius deps`: **115** default, **116** with `--features tpm` (the invariant
  is tpm = default + 1). CI, which runs `cyrius deps` alone: 56 / 57.

## [2.10.1] - 2026-09-11

### Fixed — the TPM arm could not compile at 6.6.2

`src/tpm_anchor.cyr` is compiled only under `--features tpm -D LIBRO_TPM`, so a
default `cyrius build` skips it entirely and reports zero errors. It called the
one-argument `result_unwrap(res)` twice and bound two `tpm_seal` / `tpm_unseal`
results with a single `var`. Since cyrius 6.6.0 a `Result` is a two-register
`(tag, payload)` value and `result_unwrap` takes **both** halves, so the opt-in
build was a hard error the default build could not see.

All four sites now bind the pair. Verified both ways: `cyrius build --features tpm
-D LIBRO_TPM src/main.cyr` links clean (1,190,488 bytes), and the opt-in suite
reports **807 passed, 0 failed** against the default build's **795** — the twelve
extra being the TPM tests that exercise exactly these paths.

### Changed

- **Toolchain `6.5.35` → `6.6.2`**, and the three dependency pins:

  | dep | was | now |
  |---|---|---|
  | sigil | 3.12.9 | **3.12.16** |
  | sigil_tpm | 3.12.9 | **3.12.16** |
  | patra | 1.13.10 | **1.14.1** |

  The default profile needed no change. Its 36 `callptr` sites were traced to
  their full function-pointer target sets — none reaches a pair-returning
  function — which is the only way to clear that class, since `callptr`
  dispatches through a runtime pointer and the compiler cannot see the callee's
  return form.

## [2.10.0] — 2026-08-28

**The canonical-JSON object emitter no longer allocates for ordinary documents,
and neither does a streaming append.** Minor: `hasher_finalize_hex_into`,
`entry_compute_hash_into`, `timestamp_rfc3339_into` and `entry_refill_into` are
new public API. No existing behaviour changes and **no digest changes** — that
last one is a hard requirement, not an aspiration, and is now asserted rather
than argued. Suite 762 → 795 assertions.

The continuation of 2.9.0's MEDIUM-10 work, raised by kybernet's P(-1) audit.
2.9.0 removed the per-append *entry* allocation; this release removes what was
actually the dominant cost, which the original analysis had missed.

### Fixed — `_cjh_emit_object` allocated four vectors per object, per record

⚠ **The `{}` row below is the finding.** Hashing an object with ZERO keys cost
608 bytes, all of it four empty `vec_new()`s created before a single key had
been parsed. Since the emitter recurses, a nested document paid it per level.

argonaut records one audit entry per service start/stop/crash *and* per health
probe, with details shaped `{"service":...}`, into a chain running under
kybernet — which is PID 1 and never resets its arena (kybernet standing rule 8).
At a 30 s probe interval that was ~2 MB/day/service of permanently unreclaimed
growth in init's resident set, on a stack that targets multi-month uptimes.

Small objects now collect into fixed stack arrays, promoting to the old vector
path only past `CJH_INLINE_KEYS` (16). Measured on cyrius 6.5.35, arena bytes
per streaming append:

| `details`                       | 2.9.0 | 2.10.0 |
|---------------------------------|-------|--------|
| not-JSON `c` (raw fallback)     |     0 |      0 |
| `{}`                            |   608 |      0 |
| `{"a":1}`                       |   696 |     88 |
| `{"b":2,"a":1}`                 |   936 |    176 |
| `{"service":"sshd","pid":412}`  |   896 |    136 |
| `{"a":{"b":{"c":1}}}`           |  1960 |    136 |
| `[1,2,3]`                       |   192 |    192 |
| 17 keys (spills)                |  3536 |   3536 |
| 64 keys (spills)                |  4856 |   4856 |

The spill rows are measured, not assumed: an early extrapolation predicted the
promotion copy would make large objects ~25% worse, and it does not — the two
paths cost exactly the same. The change is better everywhere and worse nowhere.

The residual is named rather than hidden: roughly 64 bytes per NUMBER and 24 per
key string, from `_cjn_parse`'s digit `Str` and `json_str_decode`. Both are
bounded by document size rather than by call count, and closing them means a
fourth edit to a tamper-evidence preimage for a small return — the wrong trade
at this point, so it is documented and left.

### The digest is unchanged, and that is asserted both ways

Two code paths through a preimage is a real hazard: if they ever disagree by one
byte, chains written on one side of a key-count boundary nobody watches stop
verifying on the other. Both paths decode keys identically and sort them with a
**stable** sort under the same comparator, so they are permutation-identical by
construction — but `CJH_INLINE_KEYS` is writable so the suite can force the
spill and hash the same documents *both* ways, including nested, empty,
duplicate-after-decode (`{"\u0041":1,"A":2}`) and the 16/17-key boundary itself.

Verified by injection: flipping the inline comparator from `<=` to `<` — which
loses stability only for duplicate keys — fails **only** the new equivalence
assertion. Every pre-existing golden-digest test stays green, so without this
test that regression would have shipped silently.

⚠ The inline sort is an insertion sort, which is the algorithm 2.8.11 deleted
from `_cjh_sort_idx` because it was O(n²) over attacker-controlled keys. It is
safe here because of the bound, not the algorithm: `n <= 16` always, so the
worst case is 256 comparisons. **If the inline capacity is ever raised it must
go back to a merge sort**, or 2.8.11 quietly regresses. `_cjh_emit_object`
clamps the capacity from the global for the same reason a test may only ever
lower it — raising it would also overrun four stack buffers.

### Added — allocation-free variants

- `hasher_finalize_hex_into(h, digest_out, hex_out)` — finalize into caller
  buffers; 64 hex chars plus NUL, no allocation.
- `entry_compute_hash_into(e, digest_out, hex_out)` and
  `timestamp_rfc3339_into(epoch, out_buf, out_box)`.
- `entry_refill_into(e, scratch, severity, source, action, details, prev_hash)`
  — refill over a caller scratch block laid out
  `{digest[32] | hex[72] | Str box[16] | ts[24] | ts box[16]}`.

⚠ `entry_compute_hash` / `entry_compute_hash_into` share ONE body
(`_entry_hash_x`), as do `timestamp_rfc3339` / `timestamp_rfc3339_into`. Two
copies of a tamper-evidence preimage are two things that can drift; the suite
also asserts the pair agree. (A first attempt did duplicate the body and
produced a binary that ran to exit 0 printing nothing — bisected to the
duplication itself, which is a second reason not to have written it twice.)

### Fixed — the streaming head hash was a moving target

`chain_new` now carries a lazily-allocated scratch block reused across appends.
⚠ It holds **two** slots, alternating, not one. With a single slot
`chain_head_hash` handed back a box whose bytes the very next append overwrote,
so a caller comparing the head before and after an append saw them equal — this
repo's own "the head advances" assertion caught it — and a prev-link could in
principle be clobbered before it had been hashed into its successor.
Alternating keeps the previous head intact through exactly the append that
consumes it. A returned head hash is valid until the second subsequent append;
a consumer needing one indefinitely should copy it.

## [2.9.0] — 2026-08-27

**`chain_append_nokeep` — an append for a write-through consumer that does not
want the entry.** Minor rather than patch: this adds public API. Nothing existing
changes. Suite 751 → 762 assertions.

Raised by kybernet's 2026-08-26 P(-1) audit (MEDIUM-10). argonaut's audit log runs
under kybernet, which is PID 1 and never resets its arena, so every append on a
STREAMING chain was steady unreclaimed growth of init's resident set across the
multi-month uptimes that stack targets.

### Added — `chain_append_nokeep(c, severity, source, action, details)`

Returns the chain's new **head hash**, not an entry — which is the entire point.

On a streaming chain (`chain_new_streaming`) nothing is retained: `_chain_retain`
takes the entry's hash as the next prev-link and drops the entry. Every append
therefore allocated an 88-byte struct plus an algorithm Str that were unreachable
before the call even returned. This reuses one scratch entry per chain, via a new
`entry_refill` that does everything `entry_new` does except the allocation and
the invariant algorithm Str.

On a retaining chain it is `chain_append` plus a head-hash read: those entries are
kept, so there is nothing to reuse and nothing to save. The saving is specific to
streaming, and so is the reuse.

⚠ **Why this is a NEW function and not a change to `chain_append`.** Making a
streaming `chain_append` reuse a scratch struct was tried first and reverted:
`chain_append` hands the entry to its caller and its contract says so, and this
repo's own `test_chain_streaming` holds two returned entries at once to compare
their linkage. Four tests went red. That is a real contract, not a test artifact,
so the reuse had to be opt-in.

### Measured, including what this does NOT fix

Per streaming append, before: **224 bytes** of bump-arena plus an **88-byte
`fl_alloc`** struct. After `chain_append_nokeep`: **208 bytes** of arena and **no
`fl_alloc` at all** — so about 104 real bytes per record, roughly a third, and the
freelist half goes to zero. `alloc_used()` does not count `fl_alloc`, which is why
the arena figure alone understates it.

The remaining 208 is dominated by Strs that are inherent to producing a new link
with the current representation: the RFC3339 timestamp (measured 40 bytes), the
superseded head-hash Str, and the hasher's output. Closing those means changing
what a hash IS here — a fixed buffer on the chain rather than a fresh `Str` per
record — which touches `entry_compute_hash` and therefore byte-identical linkage
for every consumer. Deliberately not attempted in a release that is otherwise
purely additive; recorded so the next attempt starts from the measurement rather
than from the assumption that the entry struct was the cost.

### Linkage is unchanged

`entry_compute_hash` reads only the struct's fields, so filling the same struct
produces the same hash as allocating a fresh one — the property kybernet 1.6.12
relied on when it made the chain stream at all. `audit_persist` deployments
verify across this change. Asserted directly: after two `nokeep` appends, an
ordinary `chain_append` records the nokeep head as its predecessor, proving the
scratch path writes the same carry slot `_chain_prev_link` reads.

## [2.8.12] - 2026-08-22 — round-2 sweep: 33 more defects, and the canonical form finally means what ADR 0007 always claimed

**751** assertions green (**763** with `tpm`), up from 661. Binary 1,072,048 →
**1,100,728 B** (1,123,512 B with `tpm`), DCE build. **Zero build warnings**
across all five targets. `fn_table 2744 / 32768`, `identifiers 73723 / 524288`,
`var_table 1048 / 8192`.

⚠️ **BREAKING, again — and deliberately the LAST time.** 2.8.11 changed the
entry preimage; 2.8.12 changes it once more and changes the tree-head signature
too. This is a considered choice, not an accident: no consumer had picked up
2.8.11 yet, so the cost of breaking is momentarily zero, and shipping the
remaining format work now is strictly better than a third break later. After
this release the canonical form and the signature cover everything they claim
to. Re-export and re-anchor before upgrading a live audit trail.

### Where this came from

A second P(-1) sweep, aimed at what round 1 could not have covered: **the code
2.8.11 itself introduced**, the modules round 1's own completeness critic
flagged as unexamined, and incomplete migrations. 33 findings filed, **28
confirmed** under adversarial verification. Five more were found by hand before
the sweep reported, and five of the sweep's own filings came back *refuted*
because they described defects already fixed while it ran.

⭐ **Most of what this release fixes was introduced by the previous one.** That
is the finding worth carrying forward: a release that repairs 26 defects at
once is itself a large, unreviewed change, and reviewing it found a
comparable number again. Full report:
[`docs/audit/2026-08-22-audit-2.md`](docs/audit/2026-08-22-audit-2.md).

### Fixed — canonical JSON now normalizes strings and numbers

ADR 0007 has claimed since 2.0 that canonical means *"the same logical value
produces the same hash regardless of incidental formatting"*, citing RFC 8785.
It did not. Measured on 2.8.11:

```
{"a":"A"}   vs  {"a":"A"}    different digests
{"a":1}     vs  {"a":1.0}         different digests
{"a":1}     vs  {"a":1e0}         different digests
```

Strings were hashed with their escapes intact and numbers with their source
spelling, so one logical value had many digests. A consumer that re-serialized
`details` through any other JSON library got a different entry hash for content
it considered unchanged. (This direction is *safe* — non-normalization, not
collision — but it is a weaker equivalence than the word implies.)

- **Strings** are decoded and re-emitted in RFC 8785 §3.2.2.2 minimal escaping,
  for values *and* for object keys — which are now also SORTED by their decoded
  form, so `"A"` and `"A"` order together as well as emit together.
- **Numbers** are emitted in an exact plain decimal: no exponent, no leading
  zeros, no trailing fractional zeros, no `-0`. `1`, `1.0`, `1e0`, `1.00E+00`
  and `10e-1` all agree, and `1e50` agrees with its 51-digit expansion.
  Computed with **digit-string arithmetic only** — no float parsing and no
  shortest-round-trip formatter, so it is exact and carries none of the
  accident surface a Ryu implementation in Cyrius would.
  ⚠ This deviates from RFC 8785, which mandates ECMAScript `Number::toString`.
  libro's form is exact where JCS's is shortest; they agree on every value
  whose decimal expansion is short. Recorded in ADR 0007.
- **Non-BMP characters**: an escaped surrogate pair now decodes to real UTF-8.
  It previously encoded each half separately — CESU-8, which no other JSON
  reader produces — so a document hashed differently depending on whether its
  producer escaped emoji. A **lone** surrogate is rejected.
- Numbers too extreme to expand (`1e100000`) are rejected by the validator and
  take the injective raw fallback, so the normal form is always bounded and
  there is no cliff where two spellings of one value straddle a cap.

### Fixed — an empty `details` collided with the literal `null`

`canonical_json_hash_str` short-circuited an empty document to the four bytes
`null` — which is also exactly what the canonicaliser emits for the valid JSON
document `null`. So `details=""` and `details="null"` produced the **identical
preimage**: a collision between two distinct stored records, in the one branch
that took a shortcut past the canonicaliser 2.8.11 had just hardened. Empty now
takes the 0x00-tagged raw path.

Alongside it: **FileStore and PatraStore rewrote an empty `details` to `{}`**
on reload, so every entry stored with one failed verification after a round
trip — a false integrity violation on an untouched log.

### Fixed — the tree-head signature covered only the root

`sign_tree_head(sk, root)` signed the root alone, leaving every other field of
the SignedTreeHead unauthenticated. `tree_size` was cross-checked against the
rebuilt tree, but **`timestamp` was never checked by anything**, so a holder of
a valid proof could restate when the log was attested and it still verified.
For a product whose claim is "this is what the log said, *then*", that is the
wrong field to leave loose.

The signature is now taken over `tree_head_digest(root, tree_size, timestamp,
algorithm)`, length-prefixed. `verifying_key` is deliberately excluded: the
verifier supplies its own trusted key and the embedded copy is never consulted,
so binding it would imply a trust it does not carry.

### Fixed — three more self-referential proofs

2.8.11 fixed inclusion proofs being verified against the root carried inside
themselves. The same shape was still present three more times:

- **Consistency proofs.** `merkle_verify_consistency` checks the recomputed
  roots against `old_root`/`new_root` from inside the proof. A proof for an
  entirely different pair of trees verified. Now bound to the signed head via
  `merkle_verify_consistency_against`.
- **Anchors.** The bundle verifier checked only `anchor_verify_integrity` — the
  anchor's own self-hash. A self-consistent anchor for a *different* tree
  reported `ANCHOR_VALID`. Now its `merkle_root` and `entry_count` must match
  the signed head.
- **Inclusion, the other half.** `merkle_verify_proof_against` answers "does
  some leaf reach the root I trust", not "is *my entry* in that tree". New
  `merkle_verify_inclusion(mp, root, entry_hash)` binds the leaf.

### Fixed — front-truncating an audit log verified clean

`verify_chain` only validated linkage for `i > 0`, so **entries[0].prev_hash was
never looked at**. Deleting entries from the *front* of a stored log left a vec
where every entry self-hashed and every surviving link matched: it verified
completely, with the missing genesis link the only evidence and nothing reading
it. Truncating the tail was always detectable via the tree head; truncating the
head was not detectable at all.

`chain_verify` had guarded this since 2.0 — against the chain's rotation
carry — but the four store paths (`filestore_load_and_verify`,
`patrastore_load_and_verify`, `memstore_load_and_verify` and the proof bundle
verifier) call `verify_chain` directly and inherited the hole. Both now route
through `verify_chain_from`, which takes the expected first link; the default
is the safe one, and a genuine mid-chain segment must say so explicitly.

### Fixed — the escaping migration had stopped four fields short

2.8.11 routed `source`, `action`, `details` and `agent_id` through
`_sb_json_escape` *precisely* to stop a crafted value injecting sibling keys.
It left `timestamp`, `prev_hash`, `hash` and `hash_algorithm` on a raw
`str_builder_add`, in both `_filestore_entry_json` and `_export_entry_json`.

All four are reachable: `entry_set_hash_algorithm` and `entry_set_timestamp`
are public, `prev_hash` is a direct argument to `entry_new`, and an entry
parsed from an untrusted proof carries whatever a producer put there. The
verifier reproduced it end to end — a crafted `timestamp` survives a load,
and after an archive/rotate cycle the stored record reads back with
attacker-chosen `source` and `action`. A raw newline in the same field splits
one JSONL record in two and the entry is dropped with **no error at all**.

Every field of every serializer is now escaped, and `_fsj_parse_flat`
**rejects a duplicated key** rather than letting first-match silently pick the
injected one.

### Fixed — the verifier crashed on a malformed signature

`hex_decode` returns **0** for a non-hex character, and 2.8.11's guard checked
only the *length*. So a signature of the correct length made entirely of `z`
passed the guard, decoded to a null pointer, and went to `ed25519_verify` —
**SIGSEGV**, confirmed directly (a null signature pointer into sigil exits
139). Reachable from `proof_verify_signed` with an attacker-supplied proof.

The **HYBRID arm skipped the length guard entirely** (`if (alg !=
SIG_ALG_HYBRID)`), so both halves reached the crypto boundary unvalidated.
Length *and* hex validity are now checked in one place for every algorithm.

### Fixed — a heap overflow in the RFC 3161 request builder

`ts_request_to_der` wrote the message imprint into a fixed `alloc(48)` while
its length came straight from `str_len(hash_hex) / 2`. A request over a
SHA-512 digest — 64 bytes, 66 with the TLV header — wrote **18 bytes past the
allocation**. A non-hex hash produced a `memcpy` from address 0. The digest is
now validated for length, hex validity and agreement with the declared
algorithm, and the buffers are sized from it.

### Fixed — defects introduced by 2.8.11, found by reviewing it

- **`libro_is_error` dereferenced its argument.** 2.8.11 introduced it to make
  a dangerous API safe and documented it as the way to check
  `filestore_verify_streamed` — which returns a small integer **count** on
  success. The documented usage therefore passed `5` to `load64` and crashed.
  It now rejects non-pointer values first.
- **`_merkle_tag` staged the RFC 9162 domain byte in a process-global buffer** —
  the exact pattern 2.8.11 removed from `hash_field` for being thread-unsafe,
  reintroduced in the fix for it. Now a stack slot.
- **`_fsj_pos` carried a return value in a process-wide slot**, so two threads
  parsing concurrently resumed at each other's offset. Now a tuple return.
- **`_fsj_read_scalar` returned a view into the caller's line buffer** while
  its sibling returned a copy — two lifetimes from one call site, which is how
  a dangling `Str` gets written. Now copies.
- **`_pfj_parse_string` could not decode `\u00XX`**, which 2.8.11's escaper had
  just started emitting; its fallback turned `A` into the literal
  `u0041`. **Proof JSON also never emitted `hash_algorithm`** and the parser
  hardcoded `"sha256"` — harmless until 2.8.11 put the field in the preimage,
  after which any entry with a different algorithm failed verification after a
  round trip.
- **The canonical hasher allocated 110× its input.** The new number normalizer
  took a fixed 1,032-byte buffer *per number*: measured at **1.19 MB of
  never-reclaimed bump memory per hash** of a 10 KB `details`, re-paid on every
  verify. Right-sized to **174 KB** (16×), with a test that bounds it.

Three decoders and three escape tables had accumulated across `entry.cyr`,
`file_store.cyr` and `proof_json.cyr`. There is now **one decoder**
(`json_str_decode`) and one escaper, and the other two delegate.

### Fixed — the previously-unaudited modules

- **`kernel_audit.log_syscall`** concatenated `action` and `data` raw into a
  **newline-delimited kernel sink**, so a `\n` forged a second, fully-formed
  audit record in `/proc/agnos/audit` attributed to this process — against a
  sink libro does not own and cannot retroactively correct. Percent-encoded.
- **The streaming topic** was `prefix/source/action` with both fields raw, so a
  `/` in `source` forged a topic level: an entry could be delivered to a
  subscription it should not match, or evade one it should.
- **`memstore_load_page` / `chain_page`** clamped only the upper bound, so a
  negative offset walked `vec_get` off the front of the vec.
- **`src/tpm_anchor.cyr`, never audited by anything** because it sits behind
  `-D LIBRO_TPM` and no lens had ever built it. It forwarded caller-supplied
  `pcr_indices` with no validation into sigil's `tpm_pcr_selection`, which
  sizes its buffer at three bytes per index — a PCR index of `1000000` renders
  as seven digits and **overflows the allocation**. A TPM has PCRs 0-23.
  Also: `output_dir` is a `Str` handed to sigil as a NUL-terminated cstr
  (`strlen` over-read), and `tpm_anchor_verify` dereferenced a sealed context
  without a null check.

### Changed — toolchain pin 6.5.34 → 6.5.35

6.5.35 is a **register-allocator rewrite**: linear-scan interval expiry plus
loop-aware liveness, the first release in which the picker can time-share a
register. Its own changelog notes that reverting the prior behaviour fails 69
of 282 corpus tests with *wrong answers rather than crashes*, so this is the
highest-risk bump class for a consumer. No stdlib folds moved — patra 1.13.10,
sigil 3.12.9, sakshi 2.4.11 and bayan 1.5.2 are all unchanged from 6.5.34, and
`[deps.sigil]` / `[deps.patra]` still equal what the toolchain folds.

⚠ **A codegen differential could NOT be run, and the honest statement is that
libro's evidence here is behavioural, not structural.** Two attempts produced
a "byte-identical" result and both were invalid: prepending a version's `bin`
to `PATH` changes what `cyrius --version` reports but not which `cycc`
`cyrius build` invokes — proven by compiling cyrius's *own* corpus files that
its changelog says changed and getting identical output — and `cyriusly use`
only rewrites the manifest pin, leaving `~/.cyrius/bin/cycc` in place. Running
an older compiler would require reinstalling it over the current one. What
*is* established: 751 assertions, 33 benchmarks, 12 fuzz targets and the TPM
build are all green on 6.5.35.

### Size and performance

Binary 1,072,048 → **1,100,728 B** (+28,680), entirely this release's source:
the shared decoder, the number normalizer, the validator's surrogate rules and
the new guards.

33 benchmarks. The regressions are the cost of escaping every field rather
than four of ten, and of encoding the streaming topic:

| bench | 2.8.11 | 2.8.12 | delta |
|---|---|---|---|
| `export_csv_100` | 215.5us | 292.1us | +36% |
| `export_jsonl_100` | 383.8us | 450.5us | +17% |
| `stream_publish` | 0.35us | 0.57us | +64% (absolute cost 0.2us) |
| `proof_build_unsigned_25` | 78.1us | 66.8us | −15% |
| `proof_to_json_25` | 225.0us | 193.0us | −14% |

`export_csv_100` was first measured at **+109%**: routing every field through
a byte-at-a-time escaper costs 64 builder calls for a 64-char hex digest.
`_sb_json_escape` now bulk-copies the run of bytes needing no escaping — which
for a hash, timestamp or UUID is the whole field — recovering two thirds of it.

⚠ `mldsa65_sign_entry` and `hybrid_sign_entry` are still not reported as a
delta in either direction: across this session they swung −58%, +70% and −36%
on the same binary. They are few-iteration benches over a multi-millisecond
operation. An earlier measurement in this cycle was taken while seven audit
agents saturated the box and showed a 5× swing; it was discarded rather than
recorded.

## [2.8.11] - 2026-08-22 — P(-1) hardening sweep: 26 defects, 4 of them in the hash preimage

**661** assertions green (**673** with `tpm`), up from 521. Binary 821,920 →
**1,072,048 B** (1,094,712 B with `tpm`), DCE build. **Zero build warnings**
across all five targets — main, three benches, fuzz — down from 21.
`fn_table 2704 / 32768`, `identifiers 72435 / 524288`, `var_table 1039 / 8192`.

⚠️ **BREAKING — every stored entry hash and every Merkle root changes.** Four
fixes alter the hash preimage. A chain written by libro ≤ 2.8.10 will NOT
verify against 2.8.11, and proofs, anchors and tree-head signatures over it
will not either. There is no migration path in this release: the old preimage
was unsound, so re-anchoring is the only honest option. Re-export and re-anchor
before upgrading a live audit trail.

### Where this came from

A P(-1) sweep over `src/` — seven independent lenses, every finding
adversarially verified, then a completeness pass that found more than the sweep
did. Full report: [`docs/audit/2026-08-22-audit.md`](docs/audit/2026-08-22-audit.md).
Every defect below was reproduced with a probe binary built against the real
tree before it was fixed, and every fix is mutation-verified: reverting it
turns a named assertion red.

### Fixed — the canonical-JSON hasher accepted junk, so entries collided

⭐ **The most serious defect in the sweep.** `_cjh_emit_object`'s
`else { pos += 1; }` fallthrough silently dropped any byte it did not
recognise, the `:` was optional, and trailing bytes after the top-level value
were ignored. Measured on 2.8.10 — all five produced digest
`015abd7f5cc57a2d…`:

```
{"a":1}        {ZZZZ"a":1}      {"a":1 JUNK}
{"a" 1}        {"a":1}XXXXXXX
```

That is a forgery primitive, not a cosmetic parser bug. The injected bytes sit
INSIDE a stored `details`, so a record could be rewritten — `{"a":1}` to
`{approved_by_legal"a":1}` — with the entry hash, the chain linkage, the Merkle
root and any tree-head signature all unchanged, and `verify_chain` returning
clean. Any junk free of `"`, `,` and `}` worked.

`details` is untrusted on every ingress (proof import, JSONL reload, PatraStore
row), and it is the one entry field a consumer routinely fills from its own
callers' data.

The document is now validated strictly before anything is emitted
(`canonical_json_is_valid`). **Well-formed input takes the same canonical path
as before and produces the identical digest** — that half is not a format
change. Anything else falls back to a `0x00`-tagged, length-prefixed hash of
the raw bytes: distinct from every canonical emission and injective among
malformed inputs, so a malformed document can no longer collide with anything.

### Fixed — three more hash-preimage defects

- **`hash_algorithm` was outside the entry preimage.** `entry_compute_hash`
  covered fields 1–8 and never fed field 11, so
  `entry_set_hash_algorithm(e, "md5-lol")` left `entry_verify` returning 1.
  Every serializer round-trips the field and `_filestore_parse_entry` reads it
  straight off disk, making it an attacker-writable field on a tamper-evident
  record. The sibling struct already got this right — `anchor_compute_hash`
  step 5 length-prefixes `hash_alg`. It is now step 9.

- **Merkle had no leaf/internal domain separation.** A parent was
  `HASH(left || right)` with no tag and a leaf was the bare entry hash — both
  64-char hex, so a leaf and an internal node were indistinguishable and an
  internal node could be presented as a leaf. Now RFC 9162 §2.1.1:
  `MTH({d}) = HASH(0x00 || d)`, `MTH(D) = HASH(0x01 || left || right)`.
  `merkle_leaf_hash` is public so a consumer can compute the expected leaf.

- **`merkle_build` duplicated an odd trailing node while
  `merkle_canonical_root` promoted it.** So `{d}` and `{d, d}` shared a root,
  and the tree's two root definitions disagreed for every non-power-of-2 size —
  meaning a proof bundle's inclusion root and its consistency root could never
  have been bound to one another. `merkle_build` now promotes, per RFC 9162
  §2.1.2, and `merkle_tree_root == merkle_canonical_root` is asserted at every
  size from 1 to 9.

### Fixed — an inclusion proof verified itself

`_proof_verify_common` called `merkle_verify_proof(mp)`, which checks a proof
against the root carried **inside that same proof**. Nothing bound that root to
`sth_root`, so a bundle could carry inclusion proofs for a completely different
tree and still report `inclusions_valid = 1`. New
`merkle_verify_proof_against(mp, expected_root)` takes the trusted root, and
the bundle verifier passes the signed head's.

### Fixed — error objects were indistinguishable from success

libro's convention is "return the value, or an error struct pointer". Both are
non-zero, so the natural `if (r != 0)` reads a **failure as a success**. For an
integrity library that is the worst available failure mode, and four APIs
shipped it: `patrastore_load_and_verify`, `filestore_load_and_verify`,
`entry_new_validated` (whose error fields then read as a max-severity entry),
and `memstore_verify_streamed`.

Every error constructor now stamps a magic at offset 0 and **`libro_is_error(p)`
/ `libro_is_ok(p)`** answer the question. The `error` struct grows a `magic`
field at +0 (7 fields, 56 bytes); the CI raw-offset bound moved 6 → 7.

Wired through:

- **`filestore_load_all` returned an empty vec when the open failed** —
  byte-identical to a healthy empty log — so `filestore_load_and_verify`
  verified that empty vec and reported SUCCESS. **A deleted, renamed or
  permission-stripped audit log verified clean**, which is exactly what an
  attacker deleting the log wants. New `filestore_load_all_or_err` /
  `patrastore_load_all_or_err`; the old names stay as legacy wrappers.
- **`filestore_verify_streamed` returned `0`** for open-failure and for an
  aborted over-64KB line — the same value it returns for "verified
  successfully, nothing wrong".
- **`chain_head_hash` returned 0 for a streaming chain**, which retains no
  entries by design and keeps its head in the prev-hash carry slot. Anchors
  built from one bound to an empty head and then verified as `ANCHOR_VALID`.

### Fixed — FileStore round-trip corrupted or dropped ordinary records

Measured against pristine 2.8.10 on the new toolchain:

```
quoted source: parse FAILED (entry lost)
agent_id 'node'   = DROPPED         entry_verify = 0
no-timestamp record: ACCEPTED, timestamp slot = 0
```

- **`source` and `action` were written raw.** A `"` in either produced a line
  the reader could not parse, so the entry was **silently dropped on reload**,
  and a crafted value could inject its own `"hash"` / `"prev_hash"` keys. Now
  escaped, like `details` already was.
- **Every four-character `agent_id` beginning with `n`** — `node`, `nine`,
  `n123` — was read back as absent, because the null-literal check was
  `len == 4 && first byte == 'n'`. The entry then hashed with an empty
  `agent_id` and reported a false integrity violation on a chain nobody had
  touched. Now the whole literal must match.
- **A record missing `timestamp` or `prev_hash` stored a NULL Str.**
  `entry_compute_hash` calls `str_data()`/`str_len()` on both, so every verify,
  query and re-serialize of that entry **dereferenced address 0**. Such records
  arrive from proof bundles and hand-edited logs. Now rejected.
- **`_filestore_parse_uuid` left the 16 UUID bytes uninitialised** when the
  `id` field decoded short, and those bytes are the FIRST thing
  `entry_compute_hash` feeds — so the same record parsed twice produced two
  different hashes, over recycled freelist memory. The `memset` used to run
  only on the `hex_str == 0` path; it is now unconditional.
- **Control bytes were emitted raw.** `_sb_json_escape` handled only the quote,
  the backslash and newline; every other C0 byte went through verbatim, which
  is invalid JSON per RFC 8259 §7 — and a raw CR truncates the record for any
  reader that strips line endings. All C0 bytes are now escaped, with a
  `\u00XX` form for those without a shorthand.

The JSONL reader is now libro's own strict flat parser (`_fsj_*`) rather than
bayan's permissive one plus a second `_filestore_unescape` pass that handled
only three escapes. It decodes inline (nothing to fall out of sync with the
writer), rejects malformed records outright, and keeps the integrity-critical
path off a third-party parser's escape semantics.

⚠ **Correction, recorded because the mistake is worth not repeating.** An
earlier draft of this entry claimed bayan mis-parsed an escaped quote inside a
string value on both 1.4.2 and 1.5.2. That was measured against 1.4.2 twice —
the pin under test had been reverted mid-session without being noticed.
**bayan 1.5.1 fixed exactly that defect and 1.5.2 is correct.** The
quoted-`details` round-trip break was real for libro 2.8.10 as shipped, because
2.8.10 pinned 6.5.31 (bayan 1.4.2) — but it was a dep bug the toolchain bump
repairs, not a libro bug, and none of the above is a workaround for it. A
regression test pins the behaviour so a future fold cannot reintroduce it
silently.

### Fixed — `patrastore_by_source` interpolated its argument into SQL

The write path was migrated to bound parameters in 2.8.1 after exactly this bug
corrupted argonaut's log; **the read path was left behind.** A `source`
containing a single quote produced malformed SQL and returned ZERO rows — a
query over an audit log silently answering "no such events" — and a crafted
value could widen the predicate to the whole table. Now bound, like the write
path.

Found alongside it: **`patrastore_append` bound `hash_algorithm` with
`strlen()` on a `Str` fat pointer**, so column 9 held the struct's raw bytes on
every INSERT since the column existed. Latent while `hash_algorithm` sat
outside the preimage; the moment this release put it in, every reloaded
PatraStore entry failed verification. That is what the preimage fix surfaced.

### Fixed — unbounded and quadratic work on untrusted `details`

- **No recursion bound.** `_cjh_emit` / `_cjh_emit_object` / `_cjh_emit_array`
  are mutually recursive with one native frame per level. About 130 KB of
  nested array opens drove the process into its guard page: SIGSEGV on append
  AND on every subsequent verify. `CJH_MAX_DEPTH = 128` is enforced by the
  validator before any emit runs.
- **Quadratic key sort.** `_cjh_emit_object` insertion-sorted attacker-supplied
  object keys — O(n²) string comparisons, re-paid on every verify of every
  entry. Replaced with a stable bottom-up merge sort; stability reproduces the
  old ordering for equal keys exactly, so no well-formed digest moves. The
  canonical form's exact bytes are now pinned by a test, because an
  order-independence test alone passes under a reversed comparator.

### Fixed — signature and key handling reached the crypto boundary unchecked

- **`verifying_key_from_bytes_alg(bytes, SIG_ALG_HYBRID)` built a key over a
  ZERO-BYTE allocation** — `_sig_pk_bytes` has no HYBRID arm and returns 0 —
  and `verify_entry_signature` then handed that empty buffer to
  `ed25519_verify`, which reads 32 bytes out of it. So a correctly-signed
  hybrid entry could never verify through the constructor **this file's own doc
  comment recommended for hybrid**. Now rejected with a message naming
  `verifying_key_from_bytes_hybrid`; the comment is corrected.
- **No signature length validation.** A 2-character "signature" decoded to a
  1-byte buffer that `ed25519_verify` read 64 bytes from (the ML-DSA path,
  3309). An absent signature reached `str_data(0)`. `proof_verify_signed` is
  reachable with an attacker-supplied proof, so this was a remote crash in the
  verifier. Both verify paths now validate before decoding.

### Fixed — `proof_from_json` wrote an integer into a `Str` slot

`sth.algorithm` holds a `Str` in every producer, and its only consumer calls
`str_len()` on it. The parser stored a raw int — `0`, or `1` for `"ML-DSA-65"` —
which `sth_new` wrote through unconditionally. Re-emitting such a proof (the
ordinary parse-then-forward flow) evaluated `str_len(1)` and **segfaulted**;
measured exit 139 for any JSON whose tree head says `"algorithm": "ML-DSA-65"`.
On the Ed25519 and Hybrid paths there was no crash, but the algorithm identity
was silently dropped on every round trip. The parsed `Str` is now kept.

### Fixed — RFC 3161 responses were accepted without checking a single DER tag

`_der_parse_tlv` never looked at the tag, so any byte string whose second byte
was a plausible length parsed as a `PKIStatusInfo`, and if the decoded status
came out 0 or 1, `ts_attestation_new` built a **granted** attestation out of
junk. Tags are now checked, a length that overflows is rejected, and a granted
response carrying no token is refused.

⚠ **Scope, stated plainly rather than implied:** libro still does NOT verify the
TSA's CMS signature over the token, does not parse TSTInfo to confirm the
token's `messageImprint` matches the hash, and does not check the nonce. An
attestation therefore proves "a syntactically valid granted response was
obtained", not "a trusted TSA attested to THIS hash". A genuine response for one
hash can still be presented alongside another. Full token verification needs
CMS/PKCS#7 checking against a TSA certificate chain, which belongs in sigil —
tracked on the roadmap. `ts_attestation_new` now says all of this in its doc
comment.

### Fixed — process-global scratch shared across threads

Same class as the 2.8.9 cross-thread prepared-statement crash, which made
threaded reads a supported shape.

- **`hash_field` staged its 8-byte length prefix in a process-global buffer.**
  It runs nine times per `entry_compute_hash`, on whatever thread verifies. Two
  threads hashing concurrently interleave the length write with the other's
  update, so an entry gets hashed with another entry's field length and its
  digest comes out wrong — silently, as a false integrity violation, with no
  crash to point at. Now a stack slot; `anchor_compute_hash`'s copy too.
- **`_filestore_parse_entry` published its pair list to a file-scope global**
  and then read it ten times, so two concurrent parses assembled one entry out
  of two different lines. Now a local.

### Fixed — smaller correctness and robustness items

- **`_query_parse_ts` read 20 bytes from a `Str` of any length and validated
  nothing.** Measured: the empty string gave `-1554199139047` (a read past the
  Str), `"2026"` gave `1358407617`, `"not-a-timestamp!!!!!"` gave
  `2114694242535`. Timestamps arrive from disk and from proof bundles verbatim,
  so one garbage value made `query_after` / `query_before` silently include or
  exclude a record — and the same function drives **which entries get
  deleted**: with a truncated timestamp, `retention_sox()` (keep 7 years)
  returned `split_index = 0`. Now strictly validated, returning
  `QUERY_TS_INVALID`. Both callers fail closed: an unparseable timestamp
  matches no time window, and is retained rather than expired.
- **`chain_import` never returned 0 for a bad header**, though its doc comment
  promised it did — `_chain_import_apply_meta`'s result was discarded after line
  0 had already been consumed. A plain FileStore JSONL (same entry shape, no
  header) imported with its **genesis entry silently eaten**, and the loose
  `verify_chain` — which only checks linkage for `i > 0` — called the truncated
  result valid. The header is now identified by its `_libro_chain` marker and
  the result is checked.
- **`export.cyr` emitted `details` raw** into a JSON value position, so a
  newline split one entry across several lines of the export and invalid JSON
  produced an unparseable line. Now escaped as a string, matching the JSONL
  writer. `proof_json`'s copy keeps the nested-object format but **validates
  first**, emitting `null` (and logging) for anything malformed, so a crafted
  `details` can no longer inject sibling keys.
- **`filestore_len` bump-allocated 4 KB per call** and never reclaimed it. Now a
  module scratch buffer.

### Fixed — 21 build warnings, and why the diagnostic could not see the real bug

The build emitted 21 `assigning non-pointer to typed pointer` warnings. All 21
were benign: `#derive(accessors)` emits a getter with no declared return type,
so `var head = str_from(""); … head = entry_hash(e);` types `head` as `Str`
from its initializer and then warns about a value that IS a `Str` at runtime.

⭐ **The one real instance of this class did not warn at all** — the
`sth.algorithm` type confusion above, because the diagnostic fires on
assignment into a typed local, not on argument passing into an untyped
parameter. A clean build with 21 ignorable warnings is how that survived.

Sites now initialize from `libro_empty_str()`, deliberately unannotated, which
leaves the local untyped — an honest description of a value cyrius cannot type
today. **All five build targets are now warning-free.** The real fix is
upstream: `#derive(accessors)` should carry the field's declared type through to
the generated getter. Recorded in
[`docs/development/dependency-watch.md`](docs/development/dependency-watch.md);
when it lands, revert these sites and the diagnostic becomes load-bearing.

### Changed — toolchain pin 6.5.31 → 6.5.34

Picks up three `CYRIUS_IR=3` miscompiles, the `CYRIUS_PKG_VERSION`-in-includes
fix, and the stdlib folds across 6.5.32–6.5.34 — notably **bayan 1.4.2 → 1.5.2**,
which carries two heap buffer overflows in `csv`, a one-byte remote crash in
`base64`, an out-of-bounds read in `cyml`, a remote memory-exhaustion DoS in
`json`, and the flat-parser escape fix described above.

`[deps.sigil]` **3.12.9** and `[deps.patra]` **1.13.10** are unchanged and
already equal what 6.5.34 folds — the invariant that keeps a declared dep from
downgrading `lib/` for every transitive consumer. Lock: **112** default,
**113** with `--features tpm`, the documented one-more relationship.

### Size

Binary 821,920 → **1,072,048 B**, attributed by direct measurement rather than
inference:

| build | bytes |
|---|---|
| 2.8.10 source @ 6.5.31 | 821,920 |
| 2.8.10 source @ 6.5.34 | 1,029,256 |
| 2.8.11 source @ 6.5.34 | 1,072,048 |

So **+207,336 B is the toolchain and fold bump** (overwhelmingly bayan's new
PDF/YAML surface, which DCE NOPs but does not remove) and **+42,792 B is this
release's source**. libro's own bayan surface is still just `json_parse` /
`json_get`; thinning `[deps.bayan]` to `dist/bayan-json.cyr` would recover most
of the first row and is filed on the roadmap, not done here — it changes the dep
graph, and the manifest documents at length why that is not a patch-release
move.

### Performance

33 benchmarks. The regressions are the direct cost of the correctness fixes and
are stated rather than buried:

| bench | 2.8.10 | 2.8.11 | delta |
|---|---|---|---|
| `merkle_build_100` | 126.9us | 219.9us | +73% |
| `proof_unsigned_100` | 132.0us | 234.5us | +78% |
| `proof_build_unsigned_25` | 50.9us | 78.1us | +53% |
| `entry_hash` | 1.39us | 1.67us | +20% |
| `chain_verify_100` | 185.1us | 218.4us | +18% |
| `filestore_load_10` | 48.8us | 67.9us | +39% |

The merkle row is one extra SHA-256 per leaf — the RFC 9162 leaf tag, i.e. the
second-preimage fix itself — and `proof_*_unsigned` is `merkle_build`.
`entry_hash` is the ninth `hash_field` plus the canonical-JSON validation pass,
and `chain_verify` / `chain_review` / `streamed_verify` follow it.
`filestore_load_10` is a strict validating parser replacing a permissive one; it
was first measured at +66% and two passes over the reader — right-sizing the
decode buffer, and comparing keys without materialising a `Str` per comparison —
brought it to +39%.

⚠ **`mldsa65_sign_entry` and `hybrid_sign_entry` swung by ±50% between
consecutive runs of the same binary** and are not reported as a delta in either
direction. They are few-iteration benches over a multi-millisecond operation;
treat them as noise until they are re-measured on a quiet box.

## [2.8.10] - 2026-08-21 — declare the patra we are actually built against

### Changed

- **`[deps.patra]` 1.13.9 → 1.13.10.** patra 1.13.10 removes an unconditional
  `sakshi_set_level(SK_WARN)` from `patra_init` that clobbered the host
  application's log level.

  ⚠ **This is not cosmetic, and it is not optional once the toolchain folds
  1.13.10.** `cyrius deps` applies a declared dep's copy *on top of* the
  `lib sync --full` snapshot on every resolve, so a libro still declaring 1.13.9
  would **downgrade** `lib/patra.cyr` for everything downstream the moment the
  cyrius stdlib carries 1.13.10. That is exactly the transitive downgrade
  bote 3.3.2 had to unpick along `agnosai → bote → libro → patra`, and this
  release exists so it does not recur.

  It also makes the declaration honest: libro 2.8.9 was built and tested against
  1.13.10 locally (`path` beats `tag` when a sibling checkout is present), while
  the tag said 1.13.9. A consumer resolving from git got a different patra than
  libro was verified with.

  **521 assertions green, 0 failed**, unchanged from 2.8.9 — this release moves a
  manifest tag and nothing else. No source change, `dist/libro.cyr` byte-identical.

## [2.8.9] - 2026-08-21 — a PatraStore read from another thread no longer crashes the process

### Fixed

- **`PatraStore` no longer caches prepared statements across threads.**
  `patrastore_open` prepared its `SELECT` and `COUNT` once and stored the handles
  in the store; `patrastore_len` and `patrastore_load_all` reused them. patra's
  SQL parse scratch is **per-thread** — `patra_init`'s own comment says so:
  *"Install this (main/foreign) thread's TLS block so the per-thread SQL parse
  scratch (sql.cyr) resolves."* A statement parsed on the opening thread and
  executed on another reached into TLS that was not there and **killed the
  process**: no diagnostic, no error return, no unwind.

  Reported by **Agnostic**, which hit it as *"the first HTTP request to one
  endpoint takes the whole server down while every other route keeps working"* —
  a very indirect path back to the cause. Any threaded consumer is exposed, and a
  server is the obvious consumer for a durable audit trail.

  Both read paths already carried a `stmt == 0` fallback to `patra_query`, which
  parses on the **calling** thread; that path is now the only one. The struct
  slots stay at 0 so the layout and the raw-offset allowlist are unchanged.

  ⚠ **The amortisation lost is negligible** — both statements front a full-table
  read that dominates the parse. A caller that needs per-call prepare/finalize
  for a hot path should do it on its own thread.

  **Regression-guarded.** `test_patrastore_read_from_another_thread` appends on
  the main thread, then reads `patrastore_len` from a `thread_create` worker.
  Mutation-verified: restoring the cache makes the suite **dump core (SIGSEGV)**;
  removing it gives 521 passed, 0 failed.

### Changed

- **`test_patrastore_prepared_stmts_survive_open` is inverted.** It asserted the
  statements *were* prepared at open — it was 2.4.0 regression coverage, and it
  encoded the defect. It now asserts no statement is cached, and the read paths
  still work unprepared.

## [2.8.8] — 2026-08-19 — cyrius 6.5.27 → 6.5.31, patra 1.13.8 → 1.13.9

**518** assertions green (**530** with `tpm`). Binary 813,384 → **821,688 B**
(844,360 B with `tpm`), DCE build, sibling-free at the pinned tags.

### Changed — toolchain pin 6.5.27 → 6.5.31

Picks up the stdlib folds shipped across 6.5.28–6.5.31 (sakshi 2.4.11, patra
1.13.9, yukti 2.3.8, niyama 1.0.7, mabda 4.1.0, ganita 1.1.4, yantra 1.0.3).

### Changed — `[deps.patra]` 1.13.8 → 1.13.9

**This is the half that matters downstream.** 6.5.31 folds patra **1.13.9**, and
`cyrius deps` applies a declared dep's copy *on top of* the `lib sync --full`
snapshot on every resolve. A `[deps.patra]` one patch behind the fold therefore
downgrades `lib/patra.cyr` for every transitive consumer — libro is consumed by
**bote**, which is consumed by **agnosai**, so the stale tag reached three repos
deep.

Measured in a sibling-free tree before this bump: `lib sync --full` landed patra
1.13.9, then `cyrius deps` rewrote it to **1.13.0**. That broke agnosai's CI —
`check-clean.sh` reported `lib: patra.cyr differs from the … snapshot` and the
build lost patra's surface. It is invisible on any machine with a `../patra`
checkout, because `path` wins over `tag`; only CI, which has no siblings,
resolves the tag and takes the downgrade. `deps --verify` does not catch it
either: the lock is regenerated *from* the downgraded file, so it agrees with
itself.

agnosai 2.0.2 carries a defensive `[deps.patra] tag = "1.13.9"` as a shim for
exactly this. With this release that shim can be dropped once bote is rebuilt
against libro 2.8.8.

⚠ **Keep this tag equal to the patra the pinned toolchain folds.** The pairing is
the invariant, not the version number — bumping the cyrius pin without checking
`head -3 ~/.cyrius/versions/<pin>/lib/patra.cyr` reintroduces the same defect.

### Fixed — 6 `src/` files failing `cyrfmt --check`

`src/{chain,main,patra_store,proof_json,signing,tpm_anchor}.cyr` were not
canonically formatted. **Pre-existing, not from the pin bump** — the same 6 fail
identically under 6.5.27 and 6.5.31. They accumulated because the Format check
gate was silently vacuous until it was fixed to loop per-file: `cyrfmt` reads
only `argv[1]` and ignores the rest, so `cyrfmt --check src/*.cyr` only ever
checked `src/anchoring.cyr` and returned 0 while the others drifted.

Swept with `cyrius fmt`; continuation-indent only, `git diff -w` over `src/` is
empty. `dist/libro.cyr` regenerated to match (unchanged at 5,603 lines).

All 20 CI gates verified locally, the seven shell gates extracted verbatim from
`.github/workflows/ci.yml` and run as-is: manifest completeness, three
raw-offset gates, dangerous-pattern scan, required docs, version consistency —
0 failures. Plus fmt, lint (0), DCE build, ELF, 518/530 assertions, fuzz 1/0,
bench 3/0, `distlib --check` current.

## [2.8.7] — 2026-08-18 — patra 1.13.1 → 1.13.8 (the 1.13.x repair arc)

**518** assertions green (**530** with `tpm`), fuzz clean. Binary 800,712 →
**813,384 B** sibling-free at the pinned tags.

### Changed

- **`[deps.patra]` `1.13.1` → `1.13.8`**, picking up patra's seven-release
  repair arc. What libro gains, in the order it matters:

  - **A WAL is now bound to its database** (patra 1.13.8). An orphaned `.wal`
    used to be replayed into whatever file later took that path — a fresh
    database that should hold 1 row could come back holding 30, from a
    *different* database's abandoned transaction. libro's store is exactly the
    shape that meets this: a long-lived `.patra` file that a crash can leave a
    WAL beside, and that an operator may restore over.
  - **Transactions actually hold their lock.** `patrastore_begin` /
    `_commit` / `_rollback` re-export patra's transactions, which until 1.13.3
    released their exclusive flock after the *first* statement — leaving a
    window where another process could commit into the same file mid-transaction
    and a later rollback would write before-images over its committed pages.
  - **The write-ahead log is now write-ahead** (1.13.4): before-images are
    synced before the pages they protect, the header page is WAL-logged (so a
    rollback no longer leaves `TBL_NROWS` stale), and recovery runs under a lock.
  - **`DELETE` no longer desyncs the index from the rows** (1.13.5), and
    **duplicate keys across a leaf split are reachable by index mutations**
    (1.13.6) — both directly relevant to `patrastore_by_source` under
    `patrastore_create_source_index`, where many entries share one `src` key.
  - Memory-safety fixes for malformed `.patra` input, and parser strictness that
    turns silently-truncated statements into errors.

### ⚠ Behaviour change to be aware of

- **A field longer than 255 bytes now fails the append instead of being silently
  truncated.** patra 1.13.6 made an over-long `STR` return `PATRA_ERR_ROWSZ`
  rather than cutting it to 255. This reaches libro through the bind path
  `patrastore_append` already uses — verified: a 300-byte bound value returns 8
  and stores nothing, while 255 still succeeds.

  For a tamper-evident log this is the better failure: the old behaviour hashed
  the full value and stored a truncated one, so the record on disk did not match
  what the chain committed to. But it **is** a change — an entry whose `det`
  (details), `src` or `act` exceeds 255 bytes will now be rejected, and
  `patrastore_append` returns the error and logs `patrastore: insert failed`
  rather than storing a shortened row.

  **`patrastore_append` now bounds all ten fields itself, before binding.** Each
  is checked against patra's 255-byte STR capacity and the offending field is
  named in the log; the append returns `PATRA_ERR_ROWSZ` without touching patra.

  **Deliberately a rejection, not a truncation.** `entry_compute_hash` covers
  the FULL `src` / `act` / `det` / `ts` values, so storing a shortened row would
  put bytes on disk that do not match the hash written beside them — the entry
  would fail verification, and every entry chained after it would be
  unverifiable. Silently truncating is precisely how the pre-2.7 `'`-escaping
  defect corrupted chains: the on-disk record diverging from what the chain
  committed to. Callers that may log long details should truncate deliberately
  at the call site, where the hash is computed over what actually gets stored.

  The bound also makes the guarantee independent of the patra version — built
  against a patra that truncates (≤ 1.13.5), libro now still refuses.

### Verified

- Sibling-free (CI-shape) resolution and build, as the release process requires
  since 2.8.6 — `path = "../patra"` makes the tag inert locally, so a local green
  result is not evidence about CI. Resolved `patra 1.13.8` (commit `0188523`) and
  `sigil 3.12.9`, both commit-pinned.
- Default build 518/518, `--features tpm` build 530/530, fuzz harness clean.

## [2.8.6] — 2026-08-18 — three pins moved, and the sidecar hole's real cause found

512 assertions green (524 with `tpm`), fuzz clean. Binary 800,712 B sibling-free
at the new pins (was 800,696). Lock 112 entries (was 111 under 6.5.20).

### Fixed

- **`dist/libro.deps` was missing its `sakshi` leaf — and 2.8.5's recorded root
  cause was wrong.** The sidecar shipped 26 leaves against 27 declared while
  `dist/libro.cyr` calls `sakshi_*` ~44 times and defines none, so a clean-room
  consumer resolving only from the sidecar was under-declared.

  2.8.5 blamed patra 1.12.12's removed `deps.sakshi` block. **That diagnosis was
  wrong, and being wrong is why the hole survived a release.** The real cause is
  a cyrius bug: `_distlib_named_deps` (`cbt/commands.cyr:2486`) scans the
  manifest for the literal `[deps.` **unanchored**, so it matches inside `#`
  comment prose and adds that name to the "fold, not a stdlib leaf" exclude set.
  libro's own comment block — which discussed `deps.sakshi` at length — is what
  deleted `sakshi` from libro's sidecar. The neighbouring `_distlib_enum_profiles`
  (`:2364`) is line-anchored on purpose and its comment already warned that
  `_distlib_named_deps` is not.

  Proof it is the comments and not the dep graph: **patra shipped the identical
  defect with no git deps at all** — `dist/patra.deps` carried 11 leaves against
  12 declared, missing `sakshi`, unchanged at 1.12.11 / 1.12.12 / 1.13.0 / 1.13.1,
  i.e. straight through the removal boundary that was blamed.

  Fix: never write a bare `[deps.X]` in comment prose; backtick it. Measured —
  libro 26 → 27 leaves, patra 11 → 12, both with `dist/*.cyr` byte-identical.
  Filed upstream against cyrius `distlib`.

- **The CI format gate never checked anything.** `ci.yml` ran
  `cyrfmt --check src/*.cyr`, but `cyrfmt` reads only `argv[1]` and silently
  ignores the rest — so the gate only ever checked `src/anchoring.cyr`, which is
  clean, and returned 0. Proven by reordering: `export.cyr` first exits 1,
  `anchoring.cyr` first exits 0. **Five files were unformatted behind it**
  (`export`, `file_store`, `proof_json`, `signing`, `tpm_anchor`). The gate is
  now a per-file loop, and those five are reformatted — whitespace only,
  `git diff -w` empty, and the DCE binary is byte-identical either side.

### Changed

- **Toolchain pin `6.5.20` → `6.5.27`.** Proven a **zero-byte** change for libro
  by a 2×2 sibling-free build matrix: `{6.5.20, 6.5.27} × {patra 1.13.0, 1.13.1}`
  produces exactly two distinct binaries, factorising purely by the patra tag.
  Of the stdlib files differing across the span libro declares only `fs` and
  `process`, and both diffs are an inert comment banner. The real gains are
  non-codegen: a 6.5.25 deps-resolution fix (`_dep_find_stdlib_dir` used
  `file_exists("src/main.cyr")` as its "am I the cyrius repo?" test, which is
  true for libro, so a warm `./lib` was returned *as* the stdlib), and 6.5.24
  diagnostic line attribution.

- **`[deps.patra]` `1.13.0` → `1.13.1`.** This is the only change in the release
  that moves a byte of the binary. It carries patra's fix for a result buffer
  sized by the whole table rather than the query — up to 41× on indexed equality
  lookups, and flat rather than growing with database size. `patrastore_by_source`
  under `patrastore_create_source_index` is the path that benefits.

- **`[deps.sigil]` / `[deps.sigil_tpm]` `3.12.7` → `3.12.9`.** Security-filed
  upstream (Bellcore verify-after-sign, RSA/bignum de-banking). libro does not
  call the new symbols (`crypto_banks_*`: zero hits in `src/`), but
  `dist/sigil-tpm.cyr` moves, so the `-D LIBRO_TPM` build was verified
  explicitly: **524 passed, 0 failed**.

### Documentation

- `CLAUDE.md` "Current State" was stale at 2.8.3 and **contradicted its own Build
  & Test section** (502/514 vs the real 512/524). Corrected, along with the pin
  (6.4.83 → 6.5.27), patra (1.12.12 → 1.13.1, and 1.11.2 in the tree map), and
  binary/capacity figures (800,712 B, `.bss` 80,280 B, `fn_table` 2240/32768,
  `identifiers` 60336/524288, `var_table` 904/8192).
- **The lock-count note had it backwards.** It called 112 the *polluted* number;
  at 6.5.27 the honest default **is** 112 and a `--features tpm` resolve is 113
  (both measured). Restated as an invariant — tpm is exactly one more than a
  clean full re-sync — so it stops rotting with the stdlib snapshot.
- **Consumer lists named `sigil` and `ark`, neither of which consumes libro.**
  Ten repos actually pin `[deps.libro]`: daimon, aegis, stiva, bote, argonaut,
  phylax, nein, t-ron, kybernet, cyrius-yeomans-descent.
- `docs/guides/testing.md`'s TPM recipe **could not succeed** — it omitted
  `--features tpm` on both `cyrius deps` and `cyrius build`, which fails with
  `undefined variable 'TPM_SHA256'`. Replaced with the verified recipe plus the
  restore step.
- Test counts (502/514 → 512/524) and live dep pins corrected across
  `README`, `CONTRIBUTING`, `quickstart`, `testing`, `tpm-anchors`,
  `dependency-watch`, `threat-model`, and `standards-mapping`. Historical
  release rows and `≥` version floors were deliberately left alone.

### Known issue (not fixed here)

- **`path = "../patra"` / `path = "../sigil"` make the tag inert locally.** A
  sibling checkout fully overrides the git/tag fields and *silently skips
  commit-pin verification* — libro's real `cyrius.lock` has zero `^commit` lines
  where a sibling-free tree has two. Before this release local builds compiled
  patra 1.13.1 + sigil 3.12.9 while CI compiled 1.13.0 + 3.12.7. The tags now
  match what is exercised, but the mechanism remains: **a sibling-free
  reproduction is mandatory on every release**, not optional.

## [2.8.5] — 2026-08-12 — the stale-sakshi overlay is cut at both roots

No behaviour change in libro's own code; 512 assertions green (524 with `tpm`),
`.bss` held at 80,224 bytes. Every change here is a dependency correction.

### Security

- **`[deps.sigil]` / `[deps.sigil_tpm]` 3.12.1 → 3.12.7.** 3.12.1 predates two
  authentication bypasses of the same class: **3.12.5** (PKCS#1 v1.5 signature
  verification) and **3.12.6** (RSA-PSS). ⚠ Both were fixed in `src/bignum.cyr`
  — `bn_mod`'s shared-bank buffers became stack buffers with a self-scrub — not
  in `src/rsa.cyr` as the shape of the CVE suggests. libro's compiled surface
  does not carry `bignum.cyr` or `rsa.cyr`, but three files that it *does* carry
  changed across the range (`bigint_ext.cyr`, `crypto_scratch.cyr`, `mul64.cyr`),
  so this is a real bump rather than a defensive one.

### Fixed

- **`[deps.patra]` 1.12.12 → 1.13.0 — libro was the middle link of a four-level
  defect that silently downgraded `lib/sakshi.cyr` for every consumer.**

  patra 1.12.12's own manifest declared `[deps.sakshi]` at **2.4.2** while the
  toolchain snapshot folds **2.4.10**. `cyrius deps` overlays a git dep's
  resolution ON TOP of the `lib sync --full` snapshot, **recursing through
  sibling manifests**, on **every `cyrius build`** — not only on `deps`:

  ```
  agnosai -> bote -> libro -> [deps.patra] 1.12.12 -> [deps.sakshi] 2.4.2
  ```

  patra **1.13.0** carries zero `[deps.*]` blocks, so the chain terminates.
  bote's defensive `[deps.sakshi]` 2.4.10, which existed only to absorb this,
  is removable as a result.

  ⚠ **Verify after a `cyrius build`, never after the three-step** — the
  three-step ends correct and the next build reverts it. `deps --verify` cannot
  see it either: the lock is written *from disk*, so it records the downgraded
  file's hash. The only signal is an unnamed "1 bundled lib(s) differ" warning.

- **A second stale-sakshi path, not previously identified.** sigil **3.12.1's**
  manifest also declared `[deps.sakshi]`, at **2.4.3**. libro fed the overlay
  through *both* pins; 3.12.7 declares zero `[deps.*]`, closing it.

### Changed

- **Toolchain pinned to cyrius 6.5.20** (was 6.5.10). Its headline fix is a
  **P1**: a `switch`/`match` case body could only be left safely by `return` —
  otherwise a wrong answer with no diagnostic, or a segfault. libro's own `src/`
  contains no statement-position `switch`/`match`, so the exposure was in the
  vendored surface only.

### Known issues

- ⚠ **`dist/libro.deps` no longer declares `sakshi`, and never did on its own
  merits.** The leaf reached the sidecar only through patra 1.12.12's
  `[deps.sakshi]` block — the defect fixed above — so fixing it unmasked a
  latent hole: `dist/libro.cyr` calls `sakshi_*` 44 times and defines none.
  Measured at 27 leaves on 1.12.12, **26** on 1.13.0 and 26 with the block
  removed entirely, so this is not caused by the version chosen. Consumers are
  unaffected today — bote and agnosai each declare `"sakshi"` in their own
  `[deps].stdlib` — but a clean-room consumer relying only on the sidecar would
  fail where 2.8.4 worked. `cyrius distlib`'s self-check cannot catch it:
  undefined *functions* are downgraded to warnings, so only an undefined
  *variable* fails a bundle.
- ⚠ **A bare `cyrius deps` does NOT undo `cyrius deps --features tpm`.** It
  leaves `lib/sigil_tpm_sigil-tpm.cyr` in place and the lock at **112** entries;
  only `rm -rf lib && cyrius lib sync --full && cyrius deps` restores the honest
  **111**. Committing after a TPM build therefore records a lock the default
  build does not use. CLAUDE.md's instruction has been corrected.

## [2.8.4] — 2026-07-28

**A chain that links without retaining.** Additive; no existing behaviour changes.

### Added

- **`chain_new_streaming()`** — a chain that computes and links every entry but
  keeps **none** of them, holding only the head hash in the `prev_hash`
  carry-over slot that `_chain_prev_link` already falls back to (the same slot
  `chain_rotate` uses). Linkage is byte-identical to a retaining chain, so the
  durable chain written to a store verifies exactly as before, and memory is
  O(1) instead of O(events).
- **`entry_free(e)`** — hand an entry's 88-byte struct back to the freelist once
  it has been persisted.
- **`chain_streaming(c)` / `chain_set_streaming(c, v)`** — derived accessors for
  the new `streaming` field on `struct chain`.

### Why

A **write-through** consumer — one that appends an event, hands it straight to a
FileStore, and never reads the chain again — had no way to bound the in-memory
chain. `chain_new()` leaves `max_capacity` at 0, so `_chain_auto_rotate` returns
immediately and rotation never fires; there was no capacity constructor; and
`chain_apply_retention` redistributes into two fresh vecs while the archived
entries stay referenced from `overflow`. libro contains one `fl_free` in ~4,400
lines, none of it on the entry path. So a long-lived writer grew forever.

Found by cyrius-yeomans-descent, whose `audit_event` appends on every login /
save / security event and never reads the chain back.

### Scope — stated plainly

`entry_free` releases the **struct**, not the `Str`s it points at.
`source` / `action` / `details` are caller-owned and never libro's to release;
the ones `entry_new` mints itself (timestamp, hash, algorithm) come from
`str_new`, which allocates through the bump allocator — that memory has no free
at this layer and cannot be reclaimed without an allocator change. So 2.8.4
bounds the entries vec (the unbounded term) and the per-entry struct; a smaller
per-entry `Str` residue remains and needs an allocator-level fix.

On a streaming chain `chain_len` is always 0 and every query / verify function
sees an empty chain. That is the trade, and it is why the mode is opt-in rather
than the default.

### Verification

512 assertions (was 510), 0 failures. The new `test_chain_streaming` checks
linkage **within** each chain — entry N+1 records entry N's hash — rather than
across two chains, since every entry carries a random UUID and its own timestamp
and two chains fed identical inputs legitimately produce different hashes.
Mutation-verified: making `_chain_retain` always push fails 3 assertions;
dropping the prev-hash carry fails 2.

## [2.8.3] — 2026-07-28

**Toolchain pin → 6.4.83 (17-release jump); deps already at latest.** A pure toolchain refresh —
**zero `src/*.cyr` changes**, zero manifest-semantics changes, zero new `[deps] stdlib` entries.
`sigil 3.12.1` and `patra 1.12.12` were re-confirmed as the newest published tags (GitHub API +
local tag list), so the dep pins are unchanged from 2.8.2; only the compiler and its bundled stdlib
snapshot move. The 6.4.65 `thread_local_alloc` floor that coupled the 2.8.2 dep and toolchain bumps
(both sigil and patra call it) stays satisfied by definition at 6.4.83.

### Changed
- **Toolchain pin `6.4.66` → `6.4.83`** (`cyrius.cyml`). `rm -rf ./lib && cyrius deps` re-vendored
  the stdlib snapshot. Every module still lints with **0 warnings**; `cyrfmt --check` clean.
- `dist/libro.cyr` regenerated — **only the version header line changed** (5561 lines, unchanged
  otherwise; `dist/libro.deps` unchanged at 22 stdlib leaves). A simulated downstream consumer built
  outside the repo against `dist/libro.cyr` compiles and runs clean.

### Notes — what the 17-release delta actually carries for libro
- **The `_cfo` constant-fold rewind class (6.4.74 / 6.4.80 / 6.4.81) is the reason to take this
  bump.** 6.4.80 fixed a **CRITICAL** silent-wrong-value defect in the PEXPR tier (`+ - & | ^`):
  a constant expression whose literal subtraction produced a *negative* intermediate silently
  discarded its left operand — `1 - 2 + 3` evaluated to `5`, and 40 of 400 systematic 3-term
  expressions were wrong at 6.4.79. Non-negative intermediates were always correct, which is why it
  hid. **libro was not affected**: a comment- and string-stripped scan of `src/*.cyr`,
  `benches/*.bcyr` and `fuzz/*.fcyr` finds **zero expressions of the failing shape**, and the suite
  reports an identical 502/514 before and after the bump. Recorded here because the defect was live
  at libro's *previous* 6.4.66 pin, so "our tests passed" was not by itself evidence of correctness.
- **6.4.75 (P0) does not reach libro either.** `fn_table` growth past 8192 silently corrupted six
  fn-indexed side tables, and the DCE `live[]` reachability bitmap cleared only 1/4 of its declared
  size — leaving bits 8192..32767 in uninitialised stack, so unreachable-fn counts were
  non-deterministic across identical runs. libro builds with `CYRIUS_DCE=1`, but `CYRIUS_STATS=1`
  puts it at **`fn_table: 2167 / 32768`** — an order of magnitude below the threshold, so neither
  half was ever in range. (6.4.76 separately raised the identifier pool 256 KB → 512 KB; libro sits
  at 58,749.)
- **CVE-32/33/34 (6.4.81) are compile-time, not runtime.** Three unbounded copies in cycc's own
  preprocessor / `READFILE` path, reachable from untrusted *source text*. They harden the compiler
  against hostile `.cyr` input; libro's runtime surface is untouched.
- 6.4.69's f64 JSON round-trip work does **not** apply — libro emits JSON by hand-rolled string
  building (`_sb_json_escape`) and uses no `f64` anywhere in `src/`.
- Tooling fixes worth knowing: `cyrius audit` no longer fmt/lint/doc-walks the consumer's vendored
  `lib/` and now names failing files (6.4.78); `cyrius audit` / `cyrius capacity` no longer compile
  project sources with no stdlib includes, and `capacity --check` is no longer a green placebo
  (6.4.73); `cyrius lib sync` refuses to run inside the cyrius source repo (6.4.77). 6.4.67 added
  chrono `DateTime` / `Duration` / `format()` — additive, libro's existing chrono use is unchanged.

### Notes — measurements
- Default `build/libro` `749 KB → 775 KB` (775,256 B), `-D LIBRO_TPM` `776 KB → 802 KB` (802,024 B).
  The ~26 KB growth on both is 6.4.83 codegen against the newer stdlib snapshot, not a surface
  change — `.bss` stays thin at **80,152 B**, so the 2.8.0 sigil-thinning holds.
- Suite **502 / 514** (default / `-D LIBRO_TPM`) pass, **33** benches run across the three binaries,
  fuzz clean across **12** targets. The `-D LIBRO_TPM` path still needs *both* `cyrius deps
  --features tpm` and `cyrius build --features tpm -D LIBRO_TPM`; the benign `duplicate fn
  '_sigil_random_fill'` warning on that path is expected (sigil-tpm and sigil-mldsa both carry
  random).
- The `sakshi 2.4.3 (pinned: 2.4.6)` shadow warning from `cyrius deps` is pre-existing and benign
  (patra vendors `lib/sakshi.cyr` at 2.4.3); sakshi is a `dist/libro.deps` stdlib leaf, not inlined.

## [2.8.2] — 2026-07-17

**Toolchain pin → 6.4.66 + dep refresh (sigil 3.12.1, patra 1.12.12) + `ERR_*` → `LIBRO_ERR_*`
enum namespacing.** Moves onto the latest cyrius 6.4.x and the latest crypto/storage dep tags, and
clears the 6.4.x error-enum namespace lint note (quirk #8) by prefixing libro's `LibroErr`
constants. The dep and toolchain bumps are **coupled**: sigil 3.12.1 and patra 1.12.12 both call the
stdlib `thread_local_alloc`, which first ships in cyrius **6.4.63** — building the new deps against
the 6.4.62 snapshot fails with `undefined function 'thread_local_alloc'`, so the two move together.

### Changed
- **Toolchain pin `6.4.62` → `6.4.66`** (`cyrius.cyml`). `rm -rf ./lib && cyrius deps` re-vendored
  the stdlib snapshot (which now carries `thread_local_alloc` in `lib/thread_local.cyr`).
- **`sigil` `3.11.1` → `3.12.1`**, **`patra` `1.12.9` → `1.12.12`** (`[deps.sigil]`,
  `[deps.sigil_tpm]`, and `[deps.patra]` tags). Both build clean under 6.4.66. No new `[deps] stdlib`
  entries required. The thin sigil surface (`dist/sigil-mldsa.cyr` + `src/{sha_ni,sha256,hex}.cyr`;
  TPM behind the optional `tpm` feature) is structurally unchanged from 2.8.0.
- **Error enum namespaced: bare `ERR_*` → `LIBRO_ERR_*`** across `src/error.cyr` (the `LibroErr`
  enum definition + its two internal constructors), `src/kernel_audit.cyr`, and `src/main.cyr` (test
  call sites) — 19 references in all. Clears the informational 6.4.x lint note on `src/error.cyr:5-6`
  (proposal `2026-07-11-error-enum-namespace-lint-gate`) proactively, before it can graduate to an
  enforced error. patra's `PATRA_ERR_*` constants are a separate namespace and are left untouched
  (a word-boundary rename guarantees `PATRA_ERR_*`, preceded by `_`, is never matched). No CI change:
  the raw-offset allowlist entry for `src/error.cyr` names the `error` **struct**'s param (`e`), not
  the enum constants, so the rename doesn't touch it — `src/error.cyr` now lints with 0 warnings.

### Notes
- Default `build/libro` `724 KB → 749 KB`, `-D LIBRO_TPM` `751 KB → 776 KB` — the ~25 KB growth is
  6.4.66 codegen + the newer deps, not a surface change; `.bss` stays thin (the 2.8.0 sigil-thinning
  holds). Suite **502 / 514** (default / TPM) pass, 33 benches run, fuzz clean.
- `dist/libro.cyr` regenerated (5561 lines, v2.8.2 — now emits `LIBRO_ERR_*`; `dist/libro.deps`
  unchanged at 22 stdlib leaves).
- The `sakshi 2.4.3 (pinned: 2.4.6)` shadow warning from `cyrius deps` is pre-existing and benign
  (patra vendors `lib/sakshi.cyr` at 2.4.3); sakshi is a `dist/libro.deps` stdlib leaf, not inlined
  into the bundle, so it doesn't affect distribution — build + full suite pass regardless.

## [2.8.1] — 2026-07-13

**`patrastore_append` now writes audit rows with a bound (prepared-statement)
INSERT — a single quote in any field no longer drops the record (argonaut P1).**
The patra-backed audit store built each row by raw SQL string interpolation
(`INSERT INTO audit_entries VALUES ('…')`), so a `'` in a service name, action, or
detail produced malformed SQL → `PATRA_ERR_SYNTAX` → the entry was **silently
dropped**, diverging the on-disk chain from the in-memory one. The audit chain is
PID 1's tamper-evidence surface (argonaut), so a value that can't round-trip is an
integrity hole, not a nit.

### Fixed
- **`patrastore_append` (`src/patra_store.cyr`) uses `patra_prepare` +
  `patra_bind_text` ×10 + `patra_exec_prepared` + `patra_finalize`.** Each of the ten
  columns (`id, ts, sev, src, act, det, aid, ph, hash, halg`) binds as `(ptr, len)`
  and is stored as bytes — never reparsed as SQL — so quotes and any metacharacters
  round-trip verbatim with no escaping. Works on patra **1.12.9+** (the bind API
  predates the fix). Regression: `tests/patra.cyr` gains `test_ps_quote` — an entry
  with quotes in service/action/detail persists and reloads (**8** assertions, was 5).

### Notes
- patra **1.12.10** independently fixed the SQL-string path too (standard `''`
  escaping + `patra_quote_str`), so libro's former raw INSERT would also round-trip
  there; the bound path is the durable, escaping-free fix and is preferred
  regardless of patra version.
- No dep or toolchain change (cyrius 6.4.62, patra 1.12.9, sigil 3.11.1 unchanged).
  `dist/libro.cyr` regenerated (5496 lines).

## [2.8.0] — 2026-07-13

**Toolchain pin → 6.4.62 + dep refresh (sigil 3.11.1, patra 1.12.9) + THIN the sigil surface:
`build/libro` 14 MB → 724 KB.** Adopts the cyrius 6.4 line, moves the crypto/storage deps to
their latest tags, and — the headline — stops pulling the monolithic `dist/sigil.cyr`. libro's
actual sigil surface is SHA-256 + Ed25519 + ML-DSA (+ hybrid) + hex; the full bundle also inlines
the x509/RSA/authenticode path, whose bignum tables carry **~13 MB of static `.bss`** libro never
touches. Because cyrius **auto-includes every active `[deps.*]` module** into the compilation, that
~13 MB landed in every libro binary (and every consumer's). Switching `[deps.sigil]` to the
capability sub-bundles that cover libro's surface drops `build/libro` **~14 MB → ~724 KB** (`.bss`
13,046,672 → 79,152 B); the three benches and the fuzz binary fall the same way (~14 MB → ~0.6 MB),
and downstream consumers inherit it transitively (a libro-consuming binary drops to ~640 KB).

### Changed
- **Toolchain pin `6.3.31` → `6.4.62`** (`cyrius.cyml`). `rm -rf ./lib && cyrius deps` re-vendored
  the stdlib snapshot.
- **`sigil` `3.9.8` → `3.11.1`**, **`patra` `1.12.7` → `1.12.9`** (`[deps.*]` tags; both build clean
  under 6.4.62). No new `[deps] stdlib` entries required.
- **Thin sigil surface (`[deps.sigil]`): `dist/sigil.cyr` → `dist/sigil-mldsa.cyr` +
  `src/sha_ni.cyr` + `src/sha256.cyr` + `src/hex.cyr`.** `sigil-mldsa` carries Ed25519 + ML-DSA +
  hybrid + SHA-512 + `crypto_scratch`; the three standalone modules add SHA-256 and hex (which
  `mldsa` lacks). `sha_ni` precedes `sha256` so the latter's `#ifndef`-guarded `sha_ni` include
  self-skips; `hex.cyr` is standalone (no bignum/x509 deps). `ct_eq*` already come from stdlib
  `lib/ct.cyr`, not sigil. Verified this exact set covers all 16 sigil symbols libro calls, with
  **zero duplicate-symbol warnings**.
- **TPM sigil surface moved behind an optional `tpm` feature** (cyrius ≥ 6.3.1 `optional` +
  `[features]`). `tpm_seal`/`tpm_unseal`/`tpm_detect` live in a new **optional** `[deps.sigil_tpm]`
  fold (`dist/sigil-tpm.cyr`), activated only by `--features tpm` for the `-D LIBRO_TPM` build — so
  the thin default build never links tpm code or `tpm2` strings. Build the TPM variant with
  `cyrius deps --features tpm && cyrius build --features tpm -D LIBRO_TPM src/main.cyr build/libro_tpm`
  (one benign `duplicate fn '_sigil_random_fill' (last wins)` warning there — sigil-tpm and
  sigil-mldsa both carry `random`). CI's LIBRO_TPM step updated accordingly.
- **`src/main.cyr` no longer explicitly `include`s the sigil folds** — they arrive via the
  `[deps.sigil]` auto-include (manifest order puts stdlib `thread_local` before sigil, so the
  crypto_scratch-over-TLS SIGILL rule still holds). This is deliberate: it keeps `cyrius distlib`
  from mis-listing the sigil sub-modules as **stdlib leaves** in `dist/libro.deps`. distlib only
  recognizes a named-dep fold when the module basename equals the dep name (`sigil.cyr` ↔ `sigil`);
  the multi-module thin set defeats that, and an explicit include would have written
  `sigil-mldsa`/`sigil_sha256`/… into the sidecar — a downstream `cyrius deps` then errors
  *"dep libro requires 'sigil-mldsa' but it is not in the cyrius stdlib"*. With no explicit include
  the sidecar stays stdlib-only and sigil resolves as a named dep (verified: consumer `cyrius deps`
  + compile both succeed). The benches/fuzz/standalone repros keep explicit thin includes.

### Notes
- `dist/libro.cyr` is version-restamped only (no bundled-source delta); `dist/libro.deps` unchanged
  at 22 stdlib leaves.
- **New advisory lint note (informational, not enforced).** cyrius 6.4.x's lint proposes leaf libs
  prefix their error enum (`LIBRO_ERR_*`) instead of bare `ERR_*` to avoid the flat enum-const
  collision reserved for the sakshi base logger (proposal
  `2026-07-11-error-enum-namespace-lint-gate`). It surfaces as a `note` on `src/error.cyr` — CI's
  lint step is non-fatal (`cyrius lint … || true`) and the suite is unaffected. The enum-namespace
  rename is a separate concern, not part of this bump (CLAUDE.md quirk #8).
- Verified end-to-end: default build **502/502** (724 KB), `--features tpm -D LIBRO_TPM` **514/514**,
  all three benches + fuzz build-and-run clean (~0.6 MB each), `cyrfmt --check` clean, a downstream
  `cyrius deps` resolves clean, and a simulated-consumer compile (chain create + append) exits 0.

## [2.7.10] — 2026-07-02

**Toolchain pin → 6.3.31 — official freelist agnos-mmap fix.** Pins cyrius `6.3.15` → `6.3.31`
and re-syncs the vendored stdlib, landing the upstream fix for the freelist allocator's agnos
mmap ABI. Before it, `fl_alloc` (the audit chain's allocator, reached via `chain_new` /
`filestore_open`) issued the Linux 6-arg `mmap(addr, len, …)` with the **length in arg2** — but
agnos `mmap#27` reads the length from **arg1** (`kernel/core/syscall.cyr`: `sys_mmap(arg1)`) →
`mmap(0)` → 0 (MAP_FAILED) → the next store SIGSEGV'd. This crashed **libro's audit chain on
agnos** on first use. Surfaced running `cyrius-yeomans-descent` under mirshi (descent's
`persist_init` → `chain_new()` → `fl_alloc(32)`); root-caused + fixed upstream in cyrius 6.3.31
(issue `2026-07-02-freelist-agnos-mmap-abi`).

### Changed
- **Toolchain pin `6.3.15` → `6.3.31`** (`cyrius.cyml`) + `cyrius lib sync` re-vendored the
  stdlib. The synced `lib/freelist.cyr` now dispatches its mmap by target (a `_fl_mmap` helper:
  single-arg `syscall(SYS_MMAP, length)` under `CYRIUS_TARGET_AGNOS`, the Linux/macOS 6-arg form
  otherwise), matching the file's existing `_fl_map_flags` pattern. Non-agnos targets unchanged.

### Notes
- The fix is now the **official stdlib freelist** (byte-identical to `6.3.31`'s), not a local
  hand-patch — it survives future `cyrius lib sync`, and benefits **every** agnos `fl_alloc`
  consumer (libro, sigil), not just descent.
- No `dist/libro.cyr` content change — `freelist` is a stdlib dep, not a bundled `[lib]` module;
  the dist regen only restamps the version.
- Verified: builds host + `--agnos`, full battery **502/502**, and descent's audit chain
  (`persist: player saves + audit chain ready`) runs under mirshi.

## [2.7.9] — 2026-06-30

**Toolchain pin → 6.3.15 + dep refresh** (base-stack agnos-readiness migration,
tier 2). No source change — libro's own code is already agnos-clean and
buffer-safe (the ecosystem `var X[N]` stack-local audit found zero own-code
overflows). The `file_store.cyr` append path (`file_append_locked`) is handled
by the **stdlib** on agnos (6.3.15 `io.cyr` uses an explicit `SEEK_END`+write
under the `LOCK_EX` hold since the agnos kernel doesn't honor `AO_APPEND` yet),
so no libro-side guard is needed. Verified: `src/main.cyr` builds clean on both
host and `--agnos`, and the full test battery passes **502/502**.

### Changed
- Toolchain pin `6.2.48` → `6.3.15`.
- `sigil` dep `3.9.5` → `3.9.8`, `patra` dep `1.12.3` → `1.12.7` (both migrated
  to 6.3.15; `path=` added for local sibling resolution alongside the tags).
- `[deps] stdlib` += `atomic`, `sync` — required by the patra 1.12.7 dist
  (its lock-free queue + mutex primitives); `cyrius deps` errors
  "cannot read ./lib/sync.cyr" without them.

## [2.7.8] — 2026-06-27

**Ship the `dist/libro.deps` dependency sidecar + adopt the cyrius 6.2.48 toolchain.**
`cyrius distlib` (≥6.2.48) now emits `dist/libro.deps` alongside `dist/libro.cyr` — a
sidecar listing the 22 stdlib `lib/` leaves the libro fold needs in scope
(ct/keccak/random/thread/thread_local/fs/process/hashmap/slice/bayan/… captured from
the `src/main.cyr` umbrella; the `sigil`/`patra` named-dep folds are excluded, since
they resolve transitively). A consumer (e.g. descent) can now declare just
`[deps.libro]` and `cyrius deps` auto-resolves the whole crypto/store stdlib surface in
topological order, with **no hand-ordered list and no omit-one→SIGILL trap**. Toolchain
pin 6.2.11 → **6.2.48**; sigil pin 3.9.0 → **3.9.5** (picks up the certpin `run_capture`
5-arg fix + sigil's own sidecar). `dist/libro.cyr` itself is unchanged — the sidecar is
purely additive.

## [2.7.7] - 2026-06-21

**Dep-pin bump: patra 1.11.2 → 1.12.3 (completes the agnos M6 chain).** libro 2.7.6
shipped its own AGNOS syscall-ABI fixes but still pinned the pre-agnos patra
(1.11.2), whose raw `syscall(SYS_FUTEX)` / `syscall(201)` mis-dispatch on the AGNOS
ring-3 target. patra 1.12.3 moved its mutex onto the `mutex_lock`/`mutex_unlock`
abstraction (a no-op on single-core agnos — no `SYS_FUTEX` referenced) and routed
the WAL salt timestamp to `time_unix`#46. Bumping the pin propagates that fix to
libro consumers — descent's `--agnos` build now resolves patra 1.12.3 and compiles
the full chain clean. No libro source change; Linux behavior byte-identical.

### Changed
- **`cyrius.cyml` `[deps.patra]` 1.11.2 → 1.12.3.**

## [2.7.6] - 2026-06-21

**AGNOS syscall-ABI correctness — entropy / wall-clock / file-seek.** libro's
audit-chain primitives hardcoded Linux x86_64 syscall numbers that mis-dispatch
on the AGNOS ring-3 target (agnos reuses ABI numbers — e.g. #8 is `dup`, not
`lseek`), so `cyrius build --agnos` would silently misbehave at runtime.
Source-only; Linux behavior byte-identical (symbolic forms resolve to the same
Linux numbers via the syscall peer).

### Fixed

- **`src/entry.cyr` `uuid_v4` — entropy under `#ifdef CYRIUS_TARGET_AGNOS`.** agnos
  has no `/dev/urandom`; the UUID-v4 seed now draws from `getrandom` #45
  (RDRAND-seeded), same fail-closed contract as the Linux path. The raw
  `syscall(1)` / `syscall(60)` fail-closed write+exit became symbolic `SYS_WRITE` /
  `SYS_EXIT` (correct on both targets — agnos `exit` is #0, not #60).
- **`src/entry.cyr` `get_epoch_secs` — wall-clock under `#ifdef CYRIUS_TARGET_AGNOS`.**
  agnos `time_unix` #46 returns unix seconds in rax (no timespec); Linux keeps
  `clock_gettime` #228.
- **`src/chain_io.cyr` + `src/file_store.cyr` — file size/seek via symbolic
  `SYS_LSEEK`.** Three raw `syscall(8, …)` calls (`_fs_file_size` + two SEEK_SET
  rewinds) were Linux `lseek`, but **#8 is `dup` on agnos** → a dup'd fd returned
  as a byte count, silently corrupting every FileStore size read. Now
  `syscall(SYS_LSEEK, …)` (Linux #8 / agnos #58).

## [2.7.5] - 2026-06-19

**Re-sourced the TPM primitives from sigil (agnosys → agnodrm decomposition).**
libro's only agnosys surface was the TPM primitives (`tpm_seal` / `tpm_unseal` /
`tpm_detect`) used by `src/tpm_anchor.cyr`. The agnosys → agnodrm decomposition
moved the trust stack into **sigil**, which promoted it to first-class in
`dist/sigil.cyr` at 3.9.0.

### Changed
- **Dropped `[deps.agnosys]`**; bumped `[deps.sigil]` **3.7.14 → 3.9.0** (now the
  TPM provider). Removed `include "lib/agnosys.cyr"` from **every harness** that
  carried it — `src/main.cyr`, `fuzz/fuzz_libro.fcyr`, and the three benches
  (`benches/libro_{core,proof,io}.bcyr`). `tpm_anchor.cyr`'s `tpm_seal` /
  `tpm_unseal` / `tpm_detect` calls now resolve from `lib/sigil.cyr` (same symbol
  names, unchanged). No library logic changed. (Those stale agnosys includes were
  no-op duplicates that, against sigil 3.9.0's now-bundled trust/error stack,
  produced last-wins symbol clashes — `luks_config_name`, `syserr_*` — and a
  crash in `fuzz_canonical_json_hash`; dropping them clears both.)
- Verified: `cyrius deps` clean (sigil 3.9.0 vendored, stale `lib/agnosys.cyr`
  pruned), `cyrius build -D LIBRO_TPM` OK, all 7 fuzz harnesses pass (`fuzz_libro`
  no crashes), and the benches build + run clean.

## [2.7.4] - 2026-06-15

**Toolchain + dependency refresh.** Cyrius pin 6.1.35 → 6.2.11;
sigil 3.7.10 → 3.7.14; patra 1.11.0 → 1.11.2; agnosys 1.4.1 → 1.4.3.
No library *logic* changed — only pins, plus a required
`thread_local` include fix in the bench/fuzz/repro harnesses (see
Fixed). libro compiles clean (default + `-D LIBRO_TPM`), lints and
formats clean, full suite passes (**502 default / 514 TPM**), and all
33 benches + the fuzz harness build *and run* clean on the 6.2.11
stack. The regenerated `dist/libro.cyr` is byte-identical to 2.7.3
apart from the version header — the `src/` library modules did not
move.

### Changed

- **Cyrius pin**: `cyrius.cyml` `cyrius = "6.2.11"` (was 6.1.35).
- **Sigil pin**: `[deps.sigil]` `tag = "3.7.14"` (was 3.7.10).
- **Patra pin**: `[deps.patra]` `tag = "1.11.2"` (was 1.11.0).
- **Agnosys pin**: `[deps.agnosys]` `tag = "1.4.3"` (was 1.4.1).

### Fixed

- **SIGILL in the bench + fuzz harnesses (CI-breaking).** The three
  bench binaries (`benches/libro_*.bcyr`) and the fuzz harness
  (`fuzz/fuzz_libro.fcyr`) included `lib/sigil.cyr` **without**
  `lib/thread_local.cyr` before it. `src/main.cyr` got that include in
  2.7.1 (sigil 3.6.0), but the standalone harnesses were never updated —
  a latent landmine that stayed quiet only because sigil 3.7.10's
  `crypto_scratch` didn't exercise the TLS path those harnesses hit.
  sigil 3.7.14 does, so every harness linked clean but **SIGILL'd at
  first crypto use (exit 132, `Illegal instruction`)** — CI's
  `for f in benches/*.bcyr` / `fuzz/*.fcyr` run-step core-dumped. Added
  `include "lib/thread_local.cyr"` (immediately after `lib/thread.cyr`,
  matching main.cyr) to all three benches and the fuzz harness; also to
  the three sigil-using standalone repros under `tests/`
  (`patra.cyr`, `patra_standalone.cyr`, `fixup_limit_repro.cyr`), which
  CI does not run but would SIGILL if invoked. All now run exit 0. This
  is the exact failure mode CLAUDE.md's BIG NOTE warns about — a
  build-only check misses it; the harness must be *run*.

### Notes

- **New benign diagnostic under 6.2.11.** The 6.2.11 linker now warns
  on duplicate global symbols (`duplicate symbol 'ERR_UNKNOWN' / 'ERR_IO'
  redefined with conflicting value (last definition wins)` at
  `lib/agnosys.cyr:82-83`). This is a *pre-existing* name collision
  between libro's `src/error.cyr` error enum and agnosys's ported error
  enum — both define `ERR_IO` / `ERR_UNKNOWN` as flat globals. The
  collision is harmless (each name resolves consistently within the
  build; all 502/514 tests pass) and was simply silent before 6.2.11
  began diagnosing it. Not a regression from the agnosys bump.

## [2.7.3] - 2026-06-11

**Toolchain refresh + stdlib `bayan` carve migration.** Cyrius pin
6.1.23 → 6.1.35; sigil 3.7.8 → 3.7.10 (**required** by the new
toolchain). No source *logic* changed — only the stdlib module names
libro `include`s. libro compiles clean (default + `-D LIBRO_TPM`),
lints and formats clean, full suite passes (**502 default / 514 TPM**)
and all 33 benches + the fuzz harness run clean on the 6.1.35 stack.

### Changed

- **Cyrius pin**: `cyrius.cyml` `cyrius = "6.1.35"` (was 6.1.23).
- **Sigil pin**: `[deps.sigil]` `tag = "3.7.10"` (was 3.7.8) —
  **required, not cosmetic.** cyrius 6.1.35 **hard-errors on a missing
  `include`** (previously a soft skip). sigil's `dist/sigil.cyr`
  inlines the SHA-NI / AES-NI modules *and* retains an opt-in
  `include "src/sha_ni.cyr"` / `include "src/aes_ni.cyr"` — the
  intended path for source-tree consumers that pull in only
  `src/sha256.cyr` and need the hardware-dispatch infrastructure. In
  3.7.8 those opt-in includes were unguarded, so in the bundle (where
  the file is absent from the fold) 6.1.35 aborts the build
  (`cannot open include file: src/sha_ni.cyr`). sigil 3.7.10 wraps
  them in `#ifndef _SIGIL_SHA_NI_INCLUDED` (and the aes_ni equivalent)
  and `#define`s the marker where the bundle inlines the module, so
  the redundant include self-skips — the proper fix for the dual
  consumption model. libro's sigil surface (SHA-256, Ed25519, HMAC,
  `ct_eq_bytes_lens`, hex) is unchanged.
- **stdlib `json` + `bigint` → `bayan` carve (cyrius 6.1.25).** The
  6.1.x line consolidated the former `json`/`bigint`/`base64`/`csv`/
  `toml`/`cyml`/`u128` stdlib modules into one bundled `bayan` dist;
  the standalone `lib/json.cyr` / `lib/bigint.cyr` no longer ship in
  the 6.1.35 snapshot. Migrated `[deps] stdlib` (`"json"`, `"bigint"`
  → `"bayan"`) and every `include "lib/json.cyr"` → `include
  "lib/bayan.cyr"` (dropping the now-redundant `lib/bigint.cyr`
  include) across `src/main.cyr`, all three benches, the fuzz harness,
  and the `tests/` repros. **No call-site changes** — `bayan`'s
  back-compat shim forwards the legacy `json_*` / `bigint_*` names, and
  libro's only surface is `json_parse` / `json_get` (canonical-JSON
  hashing). libro makes zero direct `bigint_*` calls; the old standalone
  `bigint` include was dead weight.
- **Patra / Agnosys pins** unchanged — `[deps.patra]` `1.11.0` and
  `[deps.agnosys]` `1.4.1` are still the latest published tags; both
  surfaces are unchanged on the 6.1.35 stack (PatraStore tests + perf
  benches, TPM build + tests pass).
- **`dist/libro.cyr`** regenerated; only the version header moved — the
  bundled source (libro's own `[lib]` modules) is byte-identical, since
  the carve touched only stdlib `include` lines, not bundled code.

### Notes

- `proof_to_json_25` holds at **~222us avg** on 6.1.35 (was ~218us on
  6.1.23) — within run-to-run noise; the 2.7.2 bench-context fix stays
  resolved.

## [2.7.2] - 2026-06-10

**Toolchain + dependency refresh; long-standing `proof_to_json` bench
unblocked.** Cyrius pin 6.0.53 → 6.1.23 (6.0 → 6.1 minor-line crossing);
sigil 3.6.0 → 3.7.8; patra 1.10.3 → 1.11.0; agnosys 1.3.2 → 1.4.1. No
source *logic* changed. libro compiles clean (default + `-D LIBRO_TPM`),
lints and formats clean, full suite passes (**502 default / 514 TPM**) and
all benches + the fuzz harness run clean on the 6.1.23 stack.

### Changed

- **Cyrius pin**: `cyrius.cyml` `cyrius = "6.1.23"` (was 6.0.53). The
  6.0 → 6.1 crossing required no source migrations — clean build + full
  suite on the first pass.
- **Sigil pin**: `[deps.sigil]` `tag = "3.7.8"` (was 3.6.0). libro's
  surface (SHA-256, Ed25519, HMAC, `ct_eq_bytes_lens`, hex) is unchanged
  across the 3.6 → 3.7 line; suite + batch-verify path pass unchanged.
- **Patra pin**: `[deps.patra]` `tag = "1.11.0"` (was 1.10.3); bundled
  `lib/patra.cyr` tracks it. PatraStore tests + perf-tier benches pass.
- **Agnosys pin**: `[deps.agnosys]` `tag = "1.4.1"` (was 1.3.2). libro's
  surface (tpm_seal/tpm_unseal + syscall wrappers) is unchanged across the
  1.3 → 1.4 line; TPM build + tests pass.
- **`dist/libro.cyr`** regenerated (5481 lines); only the version header
  moved — no bundled-source change.

### Added

- **`proof_to_json_25` benchmark shipped in `benches/libro_proof.bcyr`**
  (benches 32 → **33**). Measuring `proof_to_json(ip)` inside a `bench_run`
  loop had triggered a bench-context control-flow hijack/SIGILL since 2.0.5
  (carried open on the roadmap; the same call always passed in the test
  suite). Re-tested against cyrius 6.1.23: **resolved** — the bench runs
  clean (`proof_to_json_25: ~218us avg`). The bench now ships with
  `proof_json.cyr` + its `store`/`export`/`file_store` include closure.
  Retires the roadmap *"Re-investigate `proof_to_json` bench-context
  control-flow hijack"* item.

### Notes

- **Roadmap P2 (`constant_time_eq_str` → `ct_eq_bytes_lens`) was already
  complete.** `src/hasher.cyr` and the `src/main.cyr` test helpers already
  call `ct_eq_bytes_lens`; there are zero bare `ct_eq(` call sites in source
  or in `dist/libro.cyr`. The roadmap entry described a pre-migration state
  that no longer existed — closed as done, no code change.
- Secondary docs (`dependency-watch`, `testing`, `threat-model`,
  `standards-mapping`, `integration`) refreshed off their pre-2.6.3 pins to
  the 6.1.23 / 3.7.8 / 1.11.0 / 1.4.1 stack — the doc-health "Outstanding
  after 2.7.1" backlog.

## [2.7.1] - 2026-06-03

**Toolchain + dependency refresh; TPM `#derive` workaround removed.**
Cyrius pin 6.0.51 → 6.0.53; sigil 3.5.7 → 3.6.0; agnosys 1.2.8 → 1.3.2;
patra unchanged (1.10.3, already latest). Two source changes, both
enabled by the toolchain/dep bumps. libro compiles clean (default +
`-D LIBRO_TPM`), lints and formats clean, full suite passes
(**502 default / 514 TPM**) on the 6.0.53 stack.

### Changed

- **Cyrius pin**: `cyrius.cyml` `cyrius = "6.0.53"` (was 6.0.51).
- **Sigil pin**: `[deps.sigil]` `tag = "3.6.0"` (was 3.5.7). 3.6.0
  ships truly-parallel `sv_verify_batch` (drops the per-call mutex;
  ~3.42× at 64 artifacts / 4 workers) via cyrius 6.0.52 thread-local
  storage. libro inherits the speedup on its batch-verify path with no
  API change. This retires the **"Parallel batch verify hot path"**
  item from the roadmap's *Ecosystem-blocked* list — the unblocker
  (sigil's alloc-free, now lock-free verify hot path) has shipped.
- **Agnosys pin**: `[deps.agnosys]` `tag = "1.3.2"` (was 1.2.8).
  libro's surface (tpm_seal/tpm_unseal + syscall wrappers) is unchanged
  across the 1.2 → 1.3 line; TPM build + tests pass.
- **`dist/libro.cyr`** regenerated; only the version header moved
  (`tpm_anchor` is not bundled).

### Added

- **`lib/thread_local.cyr` to the stdlib include set** (`[deps] stdlib`
  + `src/main.cyr`, ordered before sigil). **Required by sigil 3.6.0:**
  its `crypto_scratch` banks per-thread crypto working arrays over
  cyrius 6.0.52 TLS and calls `thread_local_init/get/set`. Without the
  module included before sigil, the binary **links but SIGILLs at
  runtime** (reads an uninitialised thread pointer) — it does not fail
  to compile. Caught here by running the suite, not just building it.

### Removed

- **Hand-written `tpm_anchor` accessors → back to `#derive(accessors)`.**
  cyrius 6.0.53 raised the per-file `#derive` cap 64 → **512** (verified:
  512 builds, 513 fails `max 512`), so the 2.6.5 workaround is no longer
  needed. `struct tpm_anchor` is a normal `#derive(accessors)` struct
  again; the four hand-written `load64`/`store64` getters + setters are
  gone. `tpm_anchor_new` still constructs via raw `store64` (`ta` stays
  the allowlisted raw-offset param), mirroring the anchor/receipt idiom.

## [2.7.0] - 2026-06-03

**Toolchain refresh + TPM-build root-cause correction.** Cyrius pin
advances within the 6.0 line (6.0.14 → 6.0.51); dependency pins
(sigil 3.5.7, patra 1.10.3, agnosys 1.2.8) are unchanged. No source
*logic* changed — the only `src/*.cyr` edit is a corrected comment in
`tpm_anchor.cyr`. libro compiles clean (default + `-D LIBRO_TPM`),
lints and formats clean, and the full suite passes (**502 default /
514 TPM**) against the canonical 6.0.51 stdlib.

### Changed

- **Cyrius pin**: `cyrius.cyml` `cyrius = "6.0.51"` (was 6.0.14).
  CI extracts this via the existing grep/sed line; no YAML change
  required.
- **`dist/libro.cyr`** rebuilt with `cyrius distlib`; the only delta
  is the version header (2.6.5 → 2.7.0) — bundled source unchanged
  (`tpm_anchor` is not part of the dist bundle).

### Fixed

- **Corrected the `-D LIBRO_TPM` root-cause attribution.** 2.6.5
  recorded the TPM-build compile failure as the **256-entry
  type/struct table cap**. Re-testing under 6.0.51 (by restoring
  `#derive(accessors)` on `tpm_anchor` and rebuilding) shows that was
  a mis-attribution: the failure is the **per-file `#derive` struct
  cap (max 64)**. The TPM build pulls in agnosys (39 `#derive`
  structs) on top of libro's own ~27; `tpm_anchor`'s derive would be
  the 65th. 6.0.51 now reports this explicitly — `error: too many
  #derive structs in one file (max 64)` — where 6.0.14 failed
  silently (`compile … FAIL`, no diagnostic). The hand-written
  `load64`/`store64` accessors added in 2.6.5 are the correct fix and
  **remain in place**; only the explanatory comment changed. See
  CLAUDE.md "Known Cyrius Compiler Quirks" §4.

### Notes

- **256-entry type/struct table cap raised to 1024** in 6.0.51 (was
  256). This is a genuine upstream improvement, but — per the Fixed
  item above — it is *not* the limit that gated the TPM build, so it
  unblocks no libro work today. Recorded for future struct/enum
  growth headroom.

## [2.6.5] - 2026-05-28

**Toolchain + dependency refresh.** Cyrius pin advances within the
6.0 line (6.0.1 → 6.0.14); sigil 3.4.3 → 3.5.7, patra 1.9.5 →
1.10.3, agnosys 1.2.7 → 1.2.8. The bump required one targeted source
change (the `tpm_anchor` accessors, below) to keep the `-D LIBRO_TPM`
build compiling; every other `src/*.cyr` is byte-for-byte unchanged.
libro compiles clean (default + `-D LIBRO_TPM`), lints and formats
clean, and the full suite passes (**502 default / 514 TPM**) against
the canonical 6.0.14 stdlib.

### Fixed

- **`-D LIBRO_TPM` build no longer fails to compile.** Since the 6.0.1
  syscalls refactor the opt-in TPM build died with a bare `compile …
  FAIL` (no diagnostic). Root cause (bisected 2026-05-28): cyrius has a
  **256-entry type/struct table cap** that fails silently on the 257th
  definition. libro's TPM build sits right at that boundary; `enum
  TpmAnchorVerify` + `struct tpm_anchor` + its `#derive(accessors)`
  tipped it over (the default build stays under). Fix: `tpm_anchor`
  drops `#derive(accessors)` for four hand-written `load64`/`store64`
  getters + setters (`ta` was already the allowlisted raw-offset param),
  which removes the derive's type-table pressure. Filed upstream as
  cyrius `docs/development/issues/2026-05-28-type-table-256-cap-silent-fail.md`.

### Changed

- **Cyrius pin**: `cyrius.cyml` `cyrius = "6.0.14"` (was 6.0.1).
  CI extracts this via the existing grep/sed line; no YAML change
  required.
- **Sigil pin**: `[deps.sigil]` `tag = "3.5.7"` (was 3.4.3).
- **Patra pin**: `[deps.patra]` `tag = "1.10.3"` (was 1.9.5) —
  first crossing onto the 1.10 line. libro's patra surface
  (SQL-backed store in `src/patra_store.cyr`) compiles and passes
  unchanged.
- **Agnosys pin**: `[deps.agnosys]` `tag = "1.2.8"` (was 1.2.7).
  Patch bump within the existing direct-pin policy (libro's only
  agnosys surface is tpm_seal/tpm_unseal + syscall wrappers,
  unchanged across the line).
- **`cyrius.lock` is no longer committed.** It is now gitignored
  (alongside `lib/`), matching the patra/sigil convention. Under
  cyrius 6.0.x the lock records the toolchain's stdlib hashes, which
  track the exact installed snapshot and drift between dev machines
  and CI; the cyrius.cyml `[deps.*]` tag pins are the contract. CI
  and release run `cyrius deps` but no longer verify or ship the lock.
- **`dist/libro.cyr`** rebuilt with `cyrius distlib`; deltas are
  the version header (2.6.4 → 2.6.5) plus cosmetic blank-line
  collapsing from the 6.0.14 distlib — source content unchanged.

## [2.6.4] - 2026-05-25

**Toolchain + dependency refresh.** Cyrius pin advances across
the 5 → 6 major boundary (5.10.44 → 6.0.1); sigil 3.1.1 → 3.4.3,
patra 1.9.4 → 1.9.5, agnosys 1.2.6 → 1.2.7. Unlike 2.6.3, the
major compiler bump required **no source migrations** — every
`src/*.cyr` is byte-for-byte unchanged. libro compiles clean
(default + `-D LIBRO_TPM`), lints and formats clean, and the
full suite passes (502 default / 514 TPM).

### Changed

- **Cyrius pin**: `cyrius.cyml` `cyrius = "6.0.1"` (was
  5.10.44) — first crossing of the 5 → 6 major line. CI extracts
  this via the existing grep/sed line; no YAML change required.
- **Sigil pin**: `[deps.sigil]` `tag = "3.4.3"` (was 3.1.1).
- **Patra pin**: `[deps.patra]` `tag = "1.9.5"` (was 1.9.4).
- **Agnosys pin**: `[deps.agnosys]` `tag = "1.2.7"` (was 1.2.6).
  Patch bump within the existing direct-pin policy (libro's only
  agnosys surface is tpm_seal/tpm_unseal + syscall wrappers,
  unchanged across the line).
- **`cyrius.lock`** regenerated against the new tags; the
  toolchain-bundled stdlib snapshot (incl. sakshi 2.2.5) advanced
  with the 6.0.1 pin, reflected in the recorded hashes.
- **`dist/libro.cyr`** rebuilt with `cyrius distlib`; the only
  delta is the version header (source content unchanged), so the
  committed bundle stays current with the tag.

### Docs

- **Root-doc refresh** to current state: `README.md` (502/514
  tests, 12 fuzz targets, bundled patra v1.9.5), `CLAUDE.md`
  (version 2.6.4, toolchain pin 6.0.1, test/bench/binary/dist
  counts, patra version), and the `docs/doc-health.md` ledger.
  The 2.6.3 and 2.6.4 dep bumps were never propagated to the
  secondary docs, so `dependency-watch`, `testing`, `threat-model`,
  `standards-mapping`, and `integration` are flagged stale in the
  ledger for a follow-up pass.
- **Binary-size metric note**: under cyrius 6.0.x, `CYRIUS_DCE=1`
  NOPs dead code (~630 KB NOPed) but no longer strips it, so the
  DCE and non-DCE binaries are byte-identical (~1.1 MB). The
  prior ~456 KB figure reflected 5.x DCE, which stripped.

## [2.6.3] - 2026-05-11

**Toolchain + dependency refresh.** Cyrius pin advances from
5.10.34 to 5.10.44; sigil 3.0.1 → 3.1.1, patra 1.9.3 → 1.9.4,
agnosys 1.0.4 → 1.2.6. Three call-site migrations to keep the
test suite passing against the new sigil and stdlib.

### Changed

- **Cyrius pin**: `cyrius.cyml` `cyrius = "5.10.44"` (was
  5.10.34). CI extracts this via the existing grep/sed line —
  no YAML change required.
- **Sigil pin**: `[deps.sigil]` `tag = "3.1.1"` (was 3.0.1).
- **Patra pin**: `[deps.patra]` `tag = "1.9.4"` (was 1.9.3).
- **Agnosys pin**: `[deps.agnosys]` `tag = "1.2.6"` (was 1.0.4).
  Advanced past sigil's transitive 1.0.4 floor — libro's only
  agnosys surface is tpm_seal/tpm_unseal + syscall wrappers,
  both unchanged across the 1.0 → 1.2 line, so the direct pin
  tracks the latest published tag rather than the transitive
  floor. Comment in `cyrius.cyml` updated to record the new
  policy.
- **`cyrius.lock`** regenerated against the new tags.

### Added

- **`lib/slice.cyr` include** in `src/main.cyr` (right before
  `lib/agnosys.cyr`). Agnosys 1.2.6 indexes slices with the
  `s[i]` syntax that lowers to `_slice_idx_get_W` helpers from
  stdlib `slice.cyr`; without the include the compile emits
  `slice subscript requires include "lib/slice.cyr"`.
- **`"slice"` entry** added to `[deps].stdlib` so `cyrius deps`
  materialises `lib/slice.cyr` alongside the rest of the
  vendored stdlib surface libro uses.

### Fixed

- **Three `str_from(sig_alg_name(...))` call sites** migrated to
  `str_new(cstr, strlen(cstr))`. Sigil 3.1.1 annotated
  `sig_alg_name`'s return as `: i64` (previously untyped); the
  cyrius 5.10.44 dispatcher then routes `str_from(i64)` to
  `str_from_int`, which formats the cstr pointer as a decimal
  string ("5160205" instead of "ML-DSA-65"). `str_new` has no
  int-typed overload, so the call wraps the cstr as a Str
  without dispatching through the int path.
  - `src/signing.cyr` (single-alg `sign_entry` + hybrid
    `_sign_entry_hybrid`)
  - `src/proof.cyr` (sth construction in `proof_build`)
- **`ct_eq` → `ct_eq_bytes_lens`** rename. Sigil retired its
  hand-rolled `ct_eq` at 3.0.2 in favour of the stdlib
  `ct_eq_bytes_lens` (dual-length variant). Libro was still on
  3.0.1 so the old name resolved; the bump to 3.1.1 left
  `ct_eq` undefined. Migrated:
  - `src/hasher.cyr` (`constant_time_eq_str` wrapper)
  - `src/main.cyr` (`test_ct_eq` battery, 4 calls)

### Verified

- Build clean (`CYRIUS_DCE=1 cyrius build src/main.cyr build/libro`).
- Test suite: **502 passed, 0 failed** (unchanged total).
- LIBRO_TPM build: **514 passed, 0 failed** (unchanged total).
- All three bench binaries (`libro_core`, `libro_io`,
  `libro_proof`) compile clean with DCE.
- Fuzz harness (`fuzz/fuzz_libro.fcyr`) — all 12 targets
  pass, no crashes.
- `cyrfmt --check src/*.cyr` clean; `cyrius lint` clean except
  for the one pre-existing >120-char line literal in main.cyr.
- `dist/libro.cyr` regenerated via `cyrius distlib` — 5549
  lines, header reports `Version: 2.6.3`.

## [2.6.2] - 2026-05-10

**Raw-offset CI guard extended to the remaining derived structs.**
Second item on the sequenced 2.6.x patch line. Two complementary
checks land: six new unambiguous-param structs join the cross-file
guard, and a brand-new offset-bound check enforces field-count
discipline on the seven ambiguous-param structs (those sharing
single-letter names `a` / `e` / `r` / `s` across multiple files).

### Added

- **Extended cross-file specific-struct guard** in
  `.github/workflows/ci.yml`. Six new `check_struct` entries:
  - `pv` (proof.cyr, param `pv`)
  - `proof_node` (merkle.cyr, param `pn`)
  - `merkle_tree` (merkle.cyr, param `tree`)
  - `ts_response` (timestamping.cyr, param `resp`)
  - `_sub` (streaming.cyr, param `sub`)
  - `tpm_anchor` (tpm_anchor.cyr, param `ta`)
  Each param is unambiguous across libro (verified by grep
  across `src/*.cyr` for the param + raw-offset pattern). Total
  specific-struct cross-file coverage: 7 → 13.
- **New CI gate — "Raw-offset bound check (struct field-count
  enforcement)".** For the seven ambiguous-param structs whose
  param name appears in multiple defining files (anchor, archive,
  ts_attestation, entry, error, filestore, _patrastore, sth,
  receipt, retention, review, integrity, memstore, stream,
  ts_request), the gate validates that each `load64(param + N)` /
  `store64(param + N, …)` site stays within the struct's field
  count (`max_offset = (n_fields - 1) * 8`). 17 (file, param,
  struct, field_count) tuples registered.
- **Sanity-checked the new gate fires** by injecting a bogus
  `store64(r + 64, 0)` in `src/retention.cyr` (retention is a
  2-field struct, max +8); the gate caught the +64 offset
  immediately. Source restored afterwards; no committed change
  from the sanity check.

### Bug class caught

Off-by-one offset bugs after a struct shrinks — e.g., removing a
field from a derived-accessors struct leaves stale raw-offset
references in the defining file that point past the new struct
boundary. The cross-file specific-struct guard never caught this
because it only fires on raw offsets *outside* the defining file.
The per-file allowlist registers param names but doesn't constrain
the offset values. The new offset-bound gate closes the gap.

### Verified

- Local CI sim of the extended cross-file guard against current
  `src/*.cyr` — PASS (no false positives on the 6 new struct
  entries).
- Local CI sim of the new offset-bound gate against current
  `src/*.cyr` — PASS (all 17 tracked (file, param, struct)
  triples have offset values within the registered max).
- Build clean (`CYRIUS_DCE=1 cyrius build src/main.cyr build/libro`).
- Test suite: 502 passed, 0 failed (unchanged from 2.6.1).
- LIBRO_TPM build: 514 passed, 0 failed (unchanged from 2.6.1).

### Maintenance

- When a `#derive(accessors)` struct gains or loses a field, the
  corresponding `field_count` in the offset-bound table needs to
  be updated. The maintenance signal is loud: the CI gate fires
  immediately on a stale field count combined with a new
  raw-offset site outside the old range.
- Adding a new derived struct: if its canonical param name is
  unambiguous across `src/*.cyr`, register it via `check_struct`
  in the cross-file guard. If the param name is shared, register
  via `check_offset_bound` in the new gate.

## [2.6.1] - 2026-05-10

**Layout-invariant coverage expansion.** The first item on the
sequenced 2.6.x patch line. Adds layout-invariant tests for every
remaining `#derive(accessors)` struct in the public surface — 15
new structs (16 under `-D LIBRO_TPM`), bringing total layout
coverage from 10 → 25 (26 with TPM). Catches `#derive(accessors)`
codegen drift across cyrius toolchain bumps before any end-to-end
test would.

### Added

- **15 new `test_layout_*` fns** covering: `archive`, `error`,
  `integrity`, `review`, `receipt`, `memstore`, `stream`,
  `ts_request`, `ts_response`, `ts_attestation`, `retention`,
  `proof_node`, `merkle_proof`, `consistency`, `pv`.
- **1 new `test_layout_tpm_anchor`** (gated behind `#ifdef LIBRO_TPM`)
  covering the opt-in TPM-anchor struct's 4-field layout.
- **59 new assertions** in the default build / 67 with `-D LIBRO_TPM`.

### Pattern

Each test follows the same shape as the existing 10 layout tests
(2.0.4 trio + 2.3.0 extension): allocate a freelist buffer sized to
N×8 bytes, poke distinguishable sentinel values at each raw offset,
read back via the derived accessors, assert each one returns the
sentinel. UUID-prefixed structs (`receipt`) skip the first 16 bytes
the same way `anchor` and `entry` do — those slots are `_uuid_hi` /
`_uuid_lo` placeholders without accessors.

Internal `_`-prefixed structs (`_patrastore`, `_sub`) are
intentionally not covered — they're not public-surface and have no
consumer-visible layout contract.

### Verified

- `CYRIUS_DCE=1 cyrius build src/main.cyr build/libro` clean.
- `./build/libro` — **502 passed, 0 failed** (was 443).
- `CYRIUS_DCE=1 cyrius build -D LIBRO_TPM src/main.cyr build/libro_tpm`
  clean; **514 passed, 0 failed** (was 451).
- `cyrfmt --check src/*.cyr` clean; `cyrius lint src/*.cyr` clean.

### Roadmap impact

Closes the first sequenced item on the 2.6.x patch line. The
remaining sequenced 2.6.x items (raw-offset guard expansion → RFC
6901 pointers → bench-hijack re-investigation → JSON streaming)
stay open for subsequent patches.

## [2.6.0] - 2026-05-10

**`proof_from_json` round-trip closes + doc-health ledger.** Two
threads bundled: finishing the proof-JSON parser (the 2.0.x
follow-up that landed as "partial verify" — 2.6.0 lifts it to a
full round-trip), and adding a living documentation-currency
ledger modeled on the agnosys pattern.

### Added

- **Lossless inclusion-path JSON serialization** — `proof_to_json`
  now emits each `merkle_proof.path` entry as an object
  `{"h":"<hex>","s":<0|1>}` instead of a bare hex string. The
  `s` (side bit) was previously dropped, so parsed proofs lost
  the left-vs-right info `merkle_verify_proof` needs. With the
  side preserved, every parsed merkle_proof round-trips and
  verifies.
- **`proof_from_json` parser accepts both forms** — the 2.6.0
  object form (lossless) and the pre-2.6 bare-string form
  (degraded: side defaults to `SIDE_LEFT`). Archival proofs
  written by older libro versions remain readable; the
  legacy-form proofs won't pass `merkle_verify_proof` (they
  couldn't before either) but the iproof structure parses
  without crashing.
- **`test_proof_from_json_roundtrip_full`** — replaces the
  former `_partial_verify` test. Asserts entries chain-verify,
  rebuilt tree root matches parsed sth.root, AND every parsed
  inclusion passes `merkle_verify_proof` (the new contract).
- **`test_proof_from_json_legacy_path_accepted`** — pins the
  backward-compat path: bare-string emissions parse, produce
  proof_nodes with `SIDE_LEFT` defaults, and the parser doesn't
  crash. 8 new assertions total.
- **`docs/doc-health.md`** — new living ledger covering all 25
  markdown files in the libro repo. Buckets: Fresh / Stale /
  Read-through-outstanding / Evergreen / Frozen / ADRs. Pattern
  lifted from [agnosys](https://github.com/MacCracken/agnosys/blob/main/docs/doc-health.md).
  Initial inventory + 4-row cleanup paired with this release;
  4 rows flagged stale (threat-model, dependency-watch,
  standards-mapping, architecture/overview) for 2.6.x / 2.7.0
  refresh.

### Changed

- **`_sb_proof_inclusion`** in `src/proof_json.cyr` — path-array
  emission upgraded to object form with `h` + `s` keys.
- **`_pfj_parse_one_inclusion`** — path-array parser now branches
  on first non-whitespace char: `{` → object form (extract `h`
  + `s`, wrap in `proof_node_new`); `"` → legacy bare string
  (wrap in `proof_node_new(s, SIDE_LEFT)`). Old `_pfj_parse_string`
  path retained for the legacy branch.
- **`CLAUDE.md`** — Project Identity version bumped `2.0.0-dev`
  → `2.6.0-dev`; Current State refreshed (22 modules counting
  the opt-in TPM one; 30 benches across 3 binaries; 435/443
  test counts; binary size ~456 KB; dist line count ~5.4k);
  toolchain pin string refreshed `5.4.2` → `5.10.34`.
- **`README.md`** — Architecture diagram, Quick Start test-count
  line, and Project structure module list all reflect the
  2.6.0 surface (22 modules, 32 benches, 435/443 tests).
- **`docs/development/roadmap.md`** — `proof_from_json`
  round-trip marked ✅ shipped (was the highest-leverage
  "Open — unblocked" item). doc-health.md added to docs
  Tier 7 (Engineering issues) bucket.

### Verified

- `CYRIUS_DCE=1 cyrius build src/main.cyr build/libro` clean.
- `./build/libro` — **443 passed, 0 failed** (was 435 — net
  +8 from full-roundtrip + legacy-form tests; one prior test
  replaced).
- `CYRIUS_DCE=1 cyrius build -D LIBRO_TPM src/main.cyr build/libro_tpm`
  clean; **451 passed, 0 failed** (443 + 8 TPM-gated).
- All three benchmark binaries build + run.
- `./build/fuzz_libro` — all 12 harnesses survive 100-iteration
  runs (the `fuzz_proof_from_json` harness exercises the new
  object-form parsing via random `{` chars in the input).
- `cyrfmt --check src/*.cyr` clean; `cyrius lint src/*.cyr` clean.
- Raw-offset CI check passes (no new offset sites; the parser
  uses `proof_node_new` rather than raw stores).

### Migration notes

Consumers that have *saved* proof JSON output from libro
≤ 2.5.0:

- **Re-parse with libro ≥ 2.6.0** — saved bytes still parse via
  the legacy bare-string code path. The structural fields
  (entries, tree-head, anchor slot) round-trip identically.
- **Verification of saved inclusions doesn't work** — same
  status as pre-2.6 (the side bit was never captured). Re-emit
  the proof under 2.6.0+ to get verifiable inclusion arrays.
- **No on-the-wire format break** — clients running mixed
  versions still parse each other's output; the object-form
  produces correct verification, the legacy form produces a
  parseable but un-verifiable inclusion array.

### Roadmap impact

- **The high-leverage 2.x "unblocked" item is closed.** Remaining
  filler items (JSON streaming, RFC 6901 pointers, raw-offset
  guard expansion, struct-layout test expansion) are smaller in
  scope; pick up as room appears in any minor.
- **Stale-doc refresh window** opens — the 4 rows flagged in
  `docs/doc-health.md` (threat-model, dependency-watch,
  standards-mapping, architecture/overview) want a pass during
  the 2.6.x / 2.7.0 cycle.

## [2.5.0] - 2026-05-10

**TPM-sealed `WitnessAnchor` lands (opt-in).** Hardware-backed
anchor attestation behind `-D LIBRO_TPM`. Default builds are
unaffected — no agnosys/tpm2-tools surface linked, same binary
size, same dependency graph at runtime. Consumers wanting
hardware-rooted audit attestation flip the build define on.

This closes the final scheduled minor on the 2.x roadmap.

### Added

- **`src/tpm_anchor.cyr`** — new opt-in module wrapping libro's
  `anchor` struct with a TPM seal over the anchor's self-hash.
  Three new APIs:
  - `tpm_anchor_new(inner, output_dir, pcr_indices)` — seals the
    inner anchor's hash to the host TPM at current PCR state.
    Returns 0 on any failure (no TPM, no tpm2-tools, seal subprocess
    error). Consumers null-check and degrade to software-only.
  - `tpm_anchor_verify(ta)` — returns one of `TPM_ANCHOR_VALID` /
    `TPM_ANCHOR_INNER_INVALID` / `TPM_ANCHOR_UNAVAILABLE` /
    `TPM_ANCHOR_UNSEAL_FAILED` / `TPM_ANCHOR_HASH_MISMATCH`.
    Dispatches three conditions (inner integrity + TPM unseal +
    cryptographic binding); VALID requires all three.
  - `tpm_anchor_verify_strict(ta)` — bool-shaped wrapper, returns
    1 only on full hardware-backed success.
- **`tpm_anchor_default_pcr_indices()`** — the conservative AGNOS
  default: PCR 0 (firmware) + PCR 7 (Secure Boot config). Tight
  enough to detect firmware/boot-policy tampering, loose enough that
  ordinary userspace + kernel updates don't invalidate seals.
- **`enum TpmAnchorVerify`** — return-code constants for the verify
  dispatch. Mirror the `AnchorVerify` shape so callers can switch
  on integer values.
- **`#derive(accessors)` struct `tpm_anchor`** — 4 fields:
  `inner`, `sealed_ctx`, `pcr_indices`, `output_dir`. Standard
  accessor pattern.
- **`[deps.agnosys]`** promoted to a direct pin in `cyrius.cyml`
  (was transitive via sigil). Matches sigil 3.0.1's floor at 1.0.4;
  libro now controls the version independent of sigil's pin
  movements.
- **`docs/guides/tpm-anchors.md`** — new guide covering trust model
  ("proves anchor was created on this TPM at this PCR state; does
  NOT prove host honesty or chain correctness"), build flow, runtime
  requirements (tpm2-tools, /dev/tpmrm0 permissions, writable
  output_dir), PCR-policy alternatives, file persistence semantics.
- **4 new test fns / 8 new assertions** in `src/main.cyr` (gated
  behind `#ifdef LIBRO_TPM`): null-handle returns INNER_INVALID,
  default PCR shape, tampered-inner rejection, hardware roundtrip
  (best-effort; logs+skips on hosts without tpm2-tools rather than
  failing).
- **CI step** "TPM-opt-in build + test (LIBRO_TPM)" — builds with
  `-D LIBRO_TPM` and runs the gated test battery. Verifies API
  correctness on hosts without tpm2-tools (the typical CI shape);
  hardware-success coverage requires a TPM-equipped runner the
  shipped workflow doesn't assume.

### Changed

- **`src/main.cyr`** gains a single `#ifdef LIBRO_TPM` block at the
  end of the includes that pulls in `src/tpm_anchor.cyr`. Same
  block-shape for the test runner. Default builds skip the block
  entirely; no overhead.
- **CI manifest-completeness check** updated to skip `#ifdef`-gated
  includes when comparing main.cyr against `[lib].modules`. This
  preserves the gate for normal modules (regression coverage from
  the 2.0.1 era) while letting opt-in modules stay out of the
  default dist bundle.
- **`[lib].modules` intentionally does NOT list `src/tpm_anchor.cyr`**.
  cyrius distlib strips `#ifdef` markers when bundling, so including
  it in the manifest would force agnosys tpm_* symbols into the
  default `dist/libro.cyr` and break the no-TPM consumer contract.
  Consumers wanting TPM build from source with `-D LIBRO_TPM` or
  vendor the module directly. The manifest now carries an explicit
  comment documenting this.

### Trust model (summary; see guide for full detail)

`tpm_anchor_verify(ta) == TPM_ANCHOR_VALID` proves three things
*together*:

1. The inner `WitnessAnchor`'s self-hash matches its claimed contents
   (`anchor_verify_integrity` passes).
2. The TPM can unseal the blob libro sealed at anchor-creation time
   (PCRs named by `pcr_indices` are in the same state they were at
   seal time).
3. The unsealed bytes equal the inner anchor's hash (cryptographic
   binding — the seal can't be transplanted).

What it does NOT prove: chain correctness (verify against the tree
separately), host honesty (a compromised host with TPM control at
seal time can produce a valid seal for arbitrary content), identity
(combine with Ed25519/ML-DSA-65 entry signing for attribution).

### Verified

- `CYRIUS_DCE=1 cyrius build src/main.cyr build/libro` clean.
- `./build/libro` — **435 passed, 0 failed** (unchanged from 2.4.0).
- `CYRIUS_DCE=1 cyrius build -D LIBRO_TPM src/main.cyr build/libro_tpm` clean.
- `./build/libro_tpm` — **443 passed, 0 failed** (435 + 8 TPM-gated).
- All three benchmark binaries build + run.
- `./build/fuzz_libro` — all 12 harnesses survive 100-iteration runs.
- `cyrfmt --check src/*.cyr` clean; `cyrius lint src/*.cyr` clean.
- Test environment notes: this host has `/dev/tpm0` but no
  `tpm2-tools` installed, so the `hardware_roundtrip_best_effort`
  test exercises the seal-fails-gracefully path. The seal-succeeds
  path is reachable on a properly-equipped TPM host; the test
  battery handles both.

### Roadmap impact

- **2.x roadmap closes here.** The four major minors planned in the
  2.1.0 remap have all shipped: 2.2.0 PQ signing, 2.3.0 hybrid
  signing, 2.4.0 PatraStore perf, 2.5.0 TPM anchors. The remaining
  roadmap items are "Open — unblocked (not yet slotted)" filler-grade
  work (`proof_from_json`, JSON streaming, RFC 6901 pointers, struct-
  layout test expansion, raw-offset guard expansion) and genuinely
  ecosystem-blocked items (multi-node federation, sigil 3.1
  parallel batch verify).

## [2.4.0] - 2026-05-10

**PatraStore performance tier.** Wires patra 1.7–1.9's three perf
features (prepared statements, group commit, STR-keyed btree
indexes) into the PatraStore API. Existing consumers see no
behaviour change — the prepared-statement work is transparent, and
the BATCH-mode + index APIs are opt-in. The opt-in shape is
deliberate: each knob trades a real-disk write-path cost for a
read-path speedup, and the right choice depends on the consumer's
workload mix.

### Added

- **`patrastore_set_sync_mode(s, mode)` / `patrastore_get_sync_mode(s)`
  / `patrastore_flush(s)`** — thin wrappers over patra 1.8.0's group-
  commit API. Default after `patrastore_open` is `PATRA_SYNC_FULL`
  (durable on every mutating exec); switch to `PATRA_SYNC_BATCH` to
  amortize fdatasync across writes (auto-flushes every 64).
- **`patrastore_append_batch(s, entries)`** — bulk-append vec of
  entries with sync mode auto-toggled. Internally: save caller's
  mode, switch to BATCH, loop appends, flush, restore. Returns the
  count of successful inserts. Composes cleanly with consumer-held
  BATCH windows (caller already in BATCH stays in BATCH on return).
- **`patrastore_create_source_index(s)`** — opt-in STR-keyed btree
  index on the `src` column (patra 1.7.0). Converts
  `patrastore_by_source` from O(N) full-scan to O(log N) btree
  probe + filter. Idempotent. Documented trade-off: per-insert
  cost rises because every append must also update the index page.
- **Prepared SELECT and COUNT statements** behind `patrastore_load_all`
  and `patrastore_len`. Parsed once at `patrastore_open`, finalized
  at `patrastore_close`. Skips the ~8 µs tokenize+parse step per
  read call. Transparent — no API change.
- **16 new test assertions** across 6 perf-tier test fns: sync
  mode default, sync mode switch, append_batch correctness,
  append_batch preserves caller's BATCH mode, prepared statements
  populated at open, indexed by_source roundtrip + idempotent index
  creation. 417 → 435 total (counting hybrid sig + new perf).
- **4 new bench rows** in `libro_bench_io`: `patra_append_50_full`,
  `patra_append_50_batch`, `patra_load_all_50`, `patra_by_source_50`.

### Changed

- **`_patrastore` struct extended from 2 to 4 fields** (16 → 32 bytes).
  New slots: `select_stmt`, `count_stmt` (prepared statement handles,
  0 until `patrastore_open` populates them). Underscore-prefixed
  internal-only — no public layout test pinned to the old shape.
- **`patrastore_open` populates the two prepared statement handles**
  after `_patrastore_ensure_table` confirms the table exists. The
  ordering matters: preparing before the table is created would
  silently yield 0-handles and the read paths would fall through to
  the unprepared dispatch.
- **`patrastore_close` finalizes both prepared statements** before
  closing the db. `patra_finalize(0)` is a no-op so this is safe on
  the partial-init path (e.g. if `patrastore_open` failed early).
- **`patrastore_load_all` / `patrastore_len`** check for prepared-
  statement handles and route through `patra_query_prepared` when
  available; fall back to the un-prepared `patra_query` if the
  handle is 0 (defensive; shouldn't happen on a properly-opened
  store).
- **`benches/libro_io.bcyr`** picks up `lib/patra.cyr` +
  `src/patra_store.cyr` for the new patra bench rows. Three
  independent stores (full-mode appends, batch-mode appends,
  pre-loaded reads) — the read store opts into the src index so the
  `patra_by_source_50` row exercises the indexed path.

### Performance (/tmp tmpfs, x86_64)

| Bench                  | Time     | Notes |
|------------------------|---------:|-------|
| `patra_append_50_full` | 2.31 ms  | Per-insert: ~46 µs |
| `patra_append_50_batch`| 2.22 ms  | ~3% faster on tmpfs |
| `patra_load_all_50`    | 575 µs   | Uses prepared SELECT |
| `patra_by_source_50`   | 591 µs   | Uses src_idx (opt-in) |

The full-vs-batch delta is invisible on tmpfs because fdatasync is
a no-op there — same caveat documented in patra's own 1.8.0 bench
notes. Real-disk btrfs/nvme runs show ~64× speedup per patra's
upstream numbers (19.5 ms → 306 µs per insert amortized in
500-insert loops). libro's bench rows here are useful for catching
regressions in the bookkeeping overhead (mode toggles, prepared
dispatch, index update).

### Documentation

- **`docs/guides/integration.md`** gains a "PatraStore — performance
  tier" section: bulk append example, consumer-driven sync-mode
  control, indexed by-source query opt-in with workload heuristic,
  durability contract, and the tmpfs caveat for measuring the win.

### Not breaking

- All four new API entries (`patrastore_set_sync_mode`,
  `patrastore_get_sync_mode`, `patrastore_flush`,
  `patrastore_append_batch`, `patrastore_create_source_index`) are
  pure additions.
- `_patrastore` struct grew (4 fields vs 2), but it's
  underscore-prefixed and consumers are expected to use the
  `patrastore_*` API surface, not raw struct access. No tracked
  consumer is affected.
- The prepared-statement wiring is transparent — `patrastore_load_all`
  and `patrastore_len` produce identical output, just faster on the
  parse-cost dimension.

### Verified

- `CYRIUS_DCE=1 cyrius build src/main.cyr build/libro` clean.
- `./build/libro` — **435 passed, 0 failed** (was 417).
- All three benchmark binaries build + run.
- `./build/fuzz_libro` — all 12 harnesses survive 100-iteration runs.
- `cyrfmt --check src/*.cyr` clean; `cyrius lint src/*.cyr` clean.

### Roadmap impact

- **2.5.x — TPM-sealed `WitnessAnchor`** is next. agnosys is already
  a transitive dep via sigil 3.0.1; needs to be promoted to a direct
  `[deps.agnosys]` pin and a new opt-in `src/tpm_anchor.cyr` module
  behind a `LIBRO_TPM=1` build define.

## [2.3.0] - 2026-05-10

**Hybrid signing lands.** Entries can now be signed with both
Ed25519 and ML-DSA-65 simultaneously, and verified under
sigil 3.0's `sigil_verify_hybrid` AND-mode contract. This is the
migration path the 2.2.0 changelog flagged: chains that need to
outlive a single algorithm's threat horizon (Ed25519 today,
ML-DSA-65 tomorrow, both during the transition).

### Added

- **`signing_key_generate_hybrid()`** — generates Ed25519 and
  ML-DSA-65 keypairs from *independent* 32-byte seeds. No shared
  entropy: 64 bytes of CSPRNG output are cheap, and domain
  separation is free insurance against any future KDF correlation
  finding.
- **`SIG_ALG_HYBRID = 2` dispatch** added to `sign_entry`,
  `verify_entry_signature`, `sign_tree_head`, `verify_tree_head`.
  Hybrid sign produces both signatures; hybrid verify requires
  both to validate. Single-algorithm callers (Ed25519 / ML-DSA-65)
  continue to work unchanged.
- **`verifying_key_from_bytes_hybrid(ed_bytes, pq_bytes)`** —
  constructor for a hybrid vk from raw Ed25519 + ML-DSA-65 pk
  bytes. `verifying_key_from_signing(sk)` auto-routes through it
  when `sk.algorithm == SIG_ALG_HYBRID`.
- **`signing_key_verifying_hex_2(sk)` / `verifying_key_to_hex_2(vk)`**
  — slot-2 hex accessors. The pre-2.3 `*_hex` accessors stay
  Ed25519-shaped for backward compatibility (return only slot 1).
- **`entry_sig_new_hybrid(...)`** — 7-arg constructor that fills
  both slots of the extended `entry_sig` struct.
- **23 new test assertions** across 4 hybrid test fns
  (roundtrip, tamper-rejection on either side, zeroize across
  both buffers, tree-head roundtrip). 394 → 417 total.
- **6 new layout-invariant assertions** for the new struct
  fields (`signing_key.bytes_2/pub_bytes_2/seed_2`,
  `verifying_key.bytes_2`, `entry_sig.signature_2/verifying_key_2`).
- **2 new bench rows** in `libro_bench_core` —
  `hybrid_sign_entry`, `hybrid_verify_sig`.

### Changed

- **`signing_key` extended from 6 to 9 fields** (48 → 72 bytes).
  New slots: `bytes_2`, `pub_bytes_2`, `seed_2`. Single-algorithm
  keys leave them as 0; hybrid keys populate both.
- **`verifying_key` extended from 2 to 3 fields** (16 → 24 bytes).
  New slot: `bytes_2` (ML-DSA-65 pk for hybrid; 0 otherwise).
- **`entry_sig` extended from 5 to 7 fields** (40 → 56 bytes).
  New slots: `signature_2` (ML-DSA-65 hex sig for hybrid; 0
  otherwise), `verifying_key_2` (ML-DSA-65 hex pk for hybrid; 0
  otherwise).
- **`signing_key_zeroize` is hybrid-aware** — clears both 64-byte
  Ed25519 sk and 4032-byte ML-DSA-65 sk plus both 32-byte seeds
  when `algorithm == SIG_ALG_HYBRID`.
- **`sign_tree_head` hybrid output** is the two hex sigs
  concatenated as `<ed_hex>|<mldsa_hex>` (6747 chars total). The
  STH structure carries one signature `Str` field, so the
  delimiter form is the only fit without expanding sth's layout.
  `verify_tree_head` splits at the pipe and dispatches
  `sigil_verify_hybrid`. Pipe is unambiguous because hex digits
  never include `|`.
- **`signing_key_from_seed`** struct allocation updated from
  `fl_alloc(48)` to `fl_alloc(72)` to match the new layout.
- **Layout-invariant tests updated** for the three extended
  structs. Pre-fix the tests would have silently failed once the
  derived accessors moved to new offsets — these are the load-
  bearing guard for #derive(accessors) regressions, see
  ADR 0005.

### Performance (x86_64 dev host, sigil 3.0.1)

| Op                       | Ed25519 | ML-DSA-65 | Hybrid (sum) |
|--------------------------|--------:|----------:|-------------:|
| `sign_entry`             | 1.1 ms  | 3.5 ms    | 4.6 ms       |
| `verify_entry_signature` | 6.6 ms  | 2.1 ms    | 8.7 ms       |

Hybrid cost is essentially the sum of the two primitives —
expected, since AND-mode runs both. Per-entry sign + verify in
the single-digit-millisecond range stays well within the
per-event budget for kernel-audit / aegis / stiva workloads.

### Documentation

- **`docs/guides/integration.md`** gains a "Hybrid Signing"
  section: keygen + sign / verify examples, sizing table,
  performance table, three-step migration story
  (Ed25519 → Hybrid → ML-DSA-65), and the backwards-compatible
  verify pattern (a pre-2.3 Ed25519-only vk can still verify
  the Ed25519 portion of a hybrid sig).

### Breaking — backward-compatible

The `entry_sig`, `signing_key`, and `verifying_key` struct sizes
*increased*, but the existing field offsets are preserved.
Pre-2.3 callers using the derived accessors see no change.
Pre-2.3 callers doing raw-offset access on `sk + 48` or higher
would break — but the CI raw-offset guard (2.0.4) already
prevents new such call sites, and the existing allowlist covers
no slot-2 access. No real-world consumer is affected.

### Verified

- `CYRIUS_DCE=1 cyrius build src/main.cyr build/libro` clean.
- `./build/libro` — **417 passed, 0 failed** (was 388).
- All three benchmark binaries build + run.
- `./build/fuzz_libro` — all 12 harnesses survive 100-iteration
  runs (no crashes).
- `cyrfmt --check src/*.cyr` clean; `cyrius lint src/*.cyr` clean.

### Roadmap impact

- **2.4.x — PatraStore performance** is now next in line.
- **2.5.x — TPM-sealed `WitnessAnchor`** unaffected.

## [2.2.0] - 2026-05-10

**Post-quantum signing lands.** ML-DSA-65 (NIST FIPS 204) entry
signing alongside Ed25519, dispatched at runtime via the
`algorithm` field on `signing_key` / `verifying_key`. Sigil 3.0.0
shipped the full FIPS 204 stack in 2.1.0; this is the libro-side
plumbing that wires it into `sign_entry` / `verify_entry_signature`
/ `sign_tree_head` / `verify_tree_head`.

Long-standing roadmap item — moves out of "ecosystem-blocked"
permanently. Hybrid (Ed25519 + ML-DSA-65) signing follows in 2.3.x.

### Added

- **`signing_key_generate_mldsa()`** — generates a 4032-byte
  ML-DSA-65 secret key + 1952-byte public key from 32 bytes of
  CSPRNG entropy. Same `signing_key` struct shape as Ed25519
  (fields are pointers; buffer sizes differ behind them); the
  `algorithm` field is set to `SIG_ALG_ML_DSA_65 = 1`. Uses
  `random_bytes` + `secret var seed_stack[32]` for entropy
  gathering, matching the 2.1.1 hardening pattern.
- **`verifying_key_from_bytes_alg(bytes, alg)`** — alg-aware vk
  constructor. The legacy `verifying_key_from_bytes(bytes)` stays
  Ed25519-specific for backward compat.
- **Cross-algorithm rejection battery** (`test_signing_cross_alg_rejected`
  in `src/main.cyr`) — pins that an Ed25519 signature can't verify
  against an ML-DSA vk and vice versa. Verify dispatch is gated on
  the *vk's* algorithm (the trust anchor), not the signature's
  claimed algorithm — an attacker swapping the `entry_sig.algorithm`
  string can't trick a verifier into accepting bytes under a
  primitive the consumer didn't authorize.
- **15 new test assertions** across 5 test fns (roundtrip, tamper-
  rejection, key_id, zeroize, cross-alg). 373 → 388 total.
- **2 new bench rows** in `libro_bench_core` — `mldsa65_sign_entry`,
  `mldsa65_verify_sig`. Iteration counts dropped to 100 (vs 1000
  for Ed25519) because per-op cost is in the ms range.

### Changed

- **`sign_entry` / `verify_entry_signature` / `sign_tree_head` /
  `verify_tree_head` are now polymorphic.** Dispatch on the key's
  algorithm field — pre-2.2 Ed25519 callers see no behaviour
  change because `signing_key_generate()` still sets
  `algorithm = SIG_ALG_ED25519`. PQC callers use
  `signing_key_generate_mldsa()` and the rest of the API is
  unchanged.
- **`signing_key_zeroize` is now alg-aware** — uses `_sig_sk_bytes(alg)`
  to memset the right size (4032 for ML-DSA, 64 for Ed25519). Pre-
  fix the function memset 64 bytes regardless, leaving ~3.9 KB of
  ML-DSA secret-key material un-cleared.
- **`signing_key_verifying_hex` / `verifying_key_to_hex` are
  alg-aware** — encode 64-char hex (Ed25519) or 3904-char hex
  (ML-DSA-65) based on `algorithm`.
- **`entry_sig.algorithm` now carries sigil's canonical name string**
  (`sig_alg_name(alg)` — `"Ed25519"` or `"ML-DSA-65"`). Pre-2.2 it
  was hardcoded to `"ed25519"` (lowercase). Internal-only
  consequence — nothing in libro 2.1.x reads the string content;
  pinned in 2.0.4's `test_layout_entry_sig` only as a field-offset
  probe (not value).
- **Three new size-dispatch helpers** in `signing.cyr` —
  `_sig_pk_bytes` / `_sig_sk_bytes` / `_sig_sig_bytes`. Centralized
  so add-an-algorithm changes stay localized. No scattered `64` or
  `MLDSA65_SK_BYTES` literals in the dispatch fns.

### Performance (x86_64 dev host, sigil 3.0.1)

| Op                       | Ed25519 | ML-DSA-65 | Ratio |
|--------------------------|--------:|----------:|------:|
| `sign_entry`             | 1.1 ms  | 3.5 ms    | 3.1×  |
| `verify_entry_signature` | 6.6 ms  | 2.1 ms    | 0.32× |

ML-DSA-65 verify is *faster* than Ed25519 verify in libro's
build — a surprise headline. Sigil's 3.0 ML-DSA implementation
optimizes the verify path well. Sign is ~3× slower than Ed25519
but absolute is well within audit-workload budget (one signed
entry per kernel-event is fine).

### Documentation

- **`docs/guides/integration.md`** gains a "Post-Quantum Signing"
  section: keygen + sign / verify examples, sizing table,
  performance table, "when to use which" guidance, and the
  vk-dispatch trust-model note.

### Verified

- `CYRIUS_DCE=1 cyrius build src/main.cyr build/libro` clean.
- `./build/libro` — **388 passed, 0 failed** (was 373).
- All three benchmark binaries build + run.
- `./build/fuzz_libro` — all 12 harnesses survive 100-iteration
  runs (no crashes).
- `cyrfmt --check src/*.cyr` clean; `cyrius lint src/*.cyr` clean.

### Roadmap impact

- **2.3.x — Hybrid signing (Ed25519 + ML-DSA-65)** unblocked. The
  algorithm-dispatch infrastructure is in place; hybrid is mostly
  a new entry-storage shape (two signature slots) plus a
  `sigil_verify_hybrid` wrapper.
- **2.4.x — PatraStore performance** unaffected by this minor.
- **2.5.x — TPM-sealed `WitnessAnchor`** unaffected.

## [2.1.1] - 2026-05-10

First slice of the 2.1.x toolchain-bump follow-ups planned in the
remapped roadmap. Three shippable items + two investigations
documented.

### Added

- **`[deps].stdlib`** extended with `random` (cyrius `lib/random.cyr`
  v5.7.35 — kernel CSPRNG via `getrandom(2)`) and `test` (cyrius
  `lib/test.cyr` v5.7.43 — table-driven testing helpers; included
  for future use even though the 2.1.1 refactor pass was deferred).

### Changed

- **`signing_key_generate` reads entropy via `random_bytes` into a
  `secret var seed_stack[32]`**, then `memcpy`s into the long-lived
  heap seed buffer (`signing.cyr`). Replaces the prior
  `file_open("/dev/urandom")` + `file_read` + `file_close` chain.
  The stack copy is auto-zeroized on function exit (cyrius 5.5.12+
  `secret var` guarantee), eliminating the brief stack-resident
  entropy window. Heap-resident seed is unchanged — still cleared
  by `signing_key_zeroize`.
- **`ts_request_generate_nonce` uses `secret var nonce_buf[16]`**
  + `random_bytes` (`timestamping.cyr`). Defense-in-depth: nonces
  aren't strictly secret, but a stack-resident nonce buffer in a
  later frame would be a stale-data leak, and the language
  guarantee removes the need for vigilance.
- **Dropped the `file_open("/dev/urandom") + file_read + file_close`
  pattern from libro entirely.** Both call sites migrated to
  `random_bytes`. Cleaner under Landlock policies that deny
  `/dev/urandom` traversal — `getrandom(2)` is the one-syscall
  path that works in sandboxed contexts (see new integration
  guide section).

### Documented

- **Landlock hardening recipe for PatraStore consumers** added to
  `docs/guides/integration.md`. Cyrius 5.7.35 ships `lib/security.cyr`
  with the Landlock enums and `lib/syscalls_<arch>_linux.cyr` with
  the three syscall wrappers (`sys_landlock_create_ruleset`,
  `sys_landlock_add_rule`, `sys_landlock_restrict_self`). The new
  guide section walks through a concrete daemon-style policy that
  restricts the libro process to a single audit-data directory and
  documents the kernel ≥5.13 requirement, the monotonic-once-applied
  semantics, and the natural pairing with `getrandom` for entropy
  in sandboxed contexts. Doc-only — libro itself stays unopinionated
  about sandbox policy.

### Investigated, deferred

- **`proof_to_json` bench-context control-flow hijack** (carried from
  2.0.5). Re-tested under cyrius 5.10.34 — bug persists, manifestation
  changed: 5.4.7 looped main() at ~25 Hz; 5.10.34 SIGILLs on the first
  bench iteration after a clean `proof_build` + `proof_to_json` pair.
  Same class of bug, different surface. Stack trace recorded in
  `benches/libro_proof.bcyr` header comment for future diagnosis.
  Bench addition reverted; the test-suite path (`test_proof_to_json_*`
  in `src/main.cyr`) continues to pass cleanly. Remains on the
  roadmap.
- **`lib/test.cyr` table-driven refactor** considered and deferred
  (see roadmap for rationale). libro's homogeneous test groups
  (`test_layout_*`, canonical JSON, SHA-256 vectors) each exercise
  different accessor functions per case, so `test_each` would need
  fn-pointer indirection that costs more LOC than it saves. The
  stdlib include is in place for future use; the refactor itself is
  marked as deferred-indefinitely.

### Verified

- `CYRIUS_DCE=1 cyrius build src/main.cyr build/libro` clean.
- `./build/libro` — **373 passed, 0 failed** (unchanged from 2.1.0).
- All three benchmark binaries build + run.
- `./build/fuzz_libro` — all 12 harnesses survive 100-iteration runs.
- `cyrfmt --check src/*.cyr` clean; `cyrius lint src/*.cyr` clean.

## [2.1.0] - 2026-05-10

**Toolchain + dependency refresh.** Bumps cyrius 5.4.7 → 5.10.34,
sigil 2.8.3 → 3.0.1, patra 1.1.1 → 1.9.3. Closes the gap that had
accumulated against the cyrius v5.8.65 stdlib-foldin manifest (sigil
3.x and patra 1.9.x are the foldin slot for both deps). Carries one
breaking-out-of-tree change — `lib/` is no longer git-tracked — and
one internal rename to clear a new cyrius duplicate-fn warning.

### Changed

- **`cyrius` pin** `5.4.7` → `5.10.34` (`cyrius.cyml [package].cyrius`).
- **`[deps.sigil].tag`** `2.8.3` → `3.0.1`; module path
  `sigil.cyr` → `dist/sigil.cyr` to match sigil's canonical manifest
  convention. Sigil 3.0's breaking changes (`TRUST_COMMUNITY` enum
  removal, `alog_append_to_file` / `alog_load_from_file` renames,
  `-D SIGIL_BATCH_PARALLEL` removal) don't touch libro — none of
  the affected surface is exercised. Libro's sigil consumption
  (`sha256_*`, `ed25519_*`, `hex_*`) is unchanged.
- **`[deps.patra].tag`** `1.1.1` → `1.9.3`; module path
  `patra.cyr` → `dist/patra.cyr`. Patra's 1.9.0 rename of
  `json_build` → `patra_json_build` doesn't touch libro (no caller).
  The 1.6–1.8 feature surface (`COL_BYTES`, `INSERT OR IGNORE`,
  STR-indexed btree, sync modes, prepared statements, slab
  allocator) is additive — libro's existing `patra_init` /
  `patra_open` / `patra_exec` / `patra_query` / `patra_begin` /
  `patra_commit` / `patra_rollback` / `patra_result_*` consumption
  is unchanged.
- **`[deps].stdlib`** extended with `string`, `fs`, `tagged`,
  `process`, `ct`, `keccak`, `thread`. These are required by the
  sigil 3.0.1 dist bundle (`lib/ct.cyr` for `ct_select`,
  `lib/keccak.cyr` for `_keccak_f1600` / `shake256`,
  `lib/thread.cyr` for the parallel-batch-verify mutex primitives).
  Without them, `ed25519_keypair` SIGILLs at runtime via the
  unresolved `ct_select` reference (the cyrius "undefined fn
  (will crash at runtime)" build warning is now load-bearing).
- **`src/main.cyr`, `benches/libro_core.bcyr`,
  `benches/libro_io.bcyr`, `benches/libro_proof.bcyr`,
  `fuzz/fuzz_libro.fcyr`** updated to `include` the new stdlib
  modules and the transitive `lib/agnosys.cyr` that sigil pulls in.
- **`benches/libro_core.bcyr`** picks up `src/anchoring.cyr` (its
  `src/proof.cyr` call into `anchor_verify_integrity` was
  previously an unresolved forward reference that the cyrius 5.10.x
  "undefined fn" gate now blocks).
- **`benches/libro_io.bcyr`** picks up `src/retention.cyr` (same
  pattern — `chain.cyr` calls `retention_split_index`).
- **`src/timestamping.cyr` — `ts_request_set_nonce` →
  `ts_request_generate_nonce`.** Collides with the
  `#derive(accessors)`-generated setter on the `ts_request` struct
  under cyrius 5.10's stricter duplicate-fn check. Renamed; the
  new fn calls the auto-derived setter to install the random nonce.
  The redundant manual `ts_request_set_hash_alg` (identical to the
  auto-derived setter) is removed. Only caller in `src/main.cyr`
  updated.

### Removed

- **`lib/` is no longer git-tracked** (49 files removed from the
  tree). The directory is now repopulated by `cyrius deps` from
  the `[deps]` pins in `cyrius.cyml`. Matches the agnosys / patra /
  yukti convention — prevents stale vendored stdlib stubs from a
  prior cyrius version drifting against the manifest pin.
  `/lib/` added to `.gitignore`.

### CI / release

- **`[deps].stdlib` extended with `bench`, `fnptr`.** Both are
  consumed by the three bench binaries; previously they resolved
  against the toolchain's bundled fallback `lib/`, which exists
  locally but not in CI's install layout (the prior CI flattened
  the toolchain into `$HOME/.cyrius/lib/` instead of the
  `versions/$CYRIUS_VERSION/lib/` shape cyrius's shadow-lib check
  expects). With both in `[deps].stdlib`, `cyrius deps` lands
  them in `./lib/` deterministically.
- **CI install step rewritten** (`.github/workflows/ci.yml`,
  `release.yml`) to use the canonical `scripts/install.sh`
  installer instead of unpacking the release tarball by hand.
  The hand-rolled flow flattened the toolchain into
  `$HOME/.cyrius/lib/` (or `$HOME/.cyrius/versions/$VER/lib/`
  without the `~/.cyrius/lib → versions/$VER/lib` symlink),
  whichever variant we tried. `cyrius deps` reads stdlib from
  `~/.cyrius/lib/`, and without the symlink it fails on every
  `[deps].stdlib` entry — `4 deps resolved, 22 errors` /
  `cannot read ./lib/<name>.cyr`. The canonical installer is
  what `cyriusly install <ver>` calls, lays out
  `versions/$VER/{bin,lib}/` + `current` + the `bin`/`lib`
  symlinks correctly, and is the single source of truth that
  stays in sync with future cyrius releases.
- **Explicit `cyrius deps` + `cyrius deps --verify` steps** before
  any compile in both CI and release. The lockfile-hash gate
  short-circuits with a warning until `cyrius.lock` lands in-tree
  (one push grace period for fresh deps). Mirrors the agnosys
  pattern.
- **`cyrius.cyml [package].version = "${file:VERSION}"`** — `VERSION`
  is now the single source of truth; the manifest interpolates
  from it. Matches agnosys; eliminates the manifest/VERSION drift
  failure mode that `scripts/version-bump.sh` had to paper over.
  The docs-job version-consistency check now asserts the
  interpolation literal is present instead of comparing two
  redundant strings.
- **Release archive now ships `cyrius.lock`** alongside the
  source tarball, dist bundle, prebuilt binary, and SHA256SUMS.
  Consumers pinning libro by tag can verify the resolved-deps
  graph matches what was released.

### Verified

- `CYRIUS_DCE=1 cyrius build src/main.cyr build/libro` clean.
- `./build/libro` — **373 passed, 0 failed** (unchanged from 2.0.5).
- All three benchmark binaries build + run on cyrius 5.10.34
  (`libro_bench_core`, `libro_bench_io`, `libro_bench_proof`).
- `./build/fuzz_libro` — all 12 harnesses survive 100-iteration
  runs (no crashes).
- `cyrfmt --check src/*.cyr` clean.
- `cyrius lint src/*.cyr` clean (0 warnings across 22 modules).

### Known

- A new cyrius 5.10 build note flags `cwd ./lib/ shadows
  version-pinned /home/<...>/.cyrius/versions/5.10.35/lib/`.
  Informational — silence with `CYRIUS_NO_WARN_SHADOW_LIB=1` or
  ignore. The deps-resolved `./lib/` is the one we want; the
  toolchain-bundled snapshot is older.

## [2.0.5] - 2026-04-19

Continuing through the unblocked-work list surfaced in the post-2.0.4
audit. Two items shipped, one item surfaced a new bug that's filed
as open work, and the roadmap was re-scoped against the upstream
ecosystem reality (sigil has TPM primitives already; Cyrius keccak
is stalled behind Windows-target work and bug-pass priority).

### Added
- **Third bench binary** `benches/libro_proof.bcyr` — deferred from
  2.0.2 when the proof-path benches wouldn't fit in either existing
  bench binary under cc5 5.4.2's 16384 fixup-table cap. Ships two
  proof-build benchmarks (`proof_build_unsigned_25`,
  `proof_build_signed_25`). Iteration counts are deliberately low
  (3) because each iteration allocates an iproof + merkle tree +
  N inclusion proofs via the bump allocator; higher counts push
  heap pressure into multi-GB territory. Baseline perf on this
  machine: 373 µs unsigned / 1.886 ms signed.
- **Seven more `#derive(accessors)` layout-invariant tests** in
  `src/main.cyr` covering the shape spectrum beyond the 2.0.4
  trio: `entry` (11 fields + inline UUID), `signing_key` (6),
  `verifying_key` (2, baseline), `entry_sig` (5), `merkle_tree`
  (2), `sth` (6), `filestore` (3 — pins the 2.0 +cpath field).
  Each test writes sentinels via raw offsets and asserts the
  derived accessors read them back. **316 → 350 tests** (+34
  assertions).
- **Bench-context `proof_to_json` hang** filed as an open hardening
  item in `docs/development/roadmap.md`. Every attempt to measure
  `proof_to_json(ip)` inside `bench_run` caused `main()` to re-enter
  repeatedly at ~25 Hz. The function itself works correctly in the
  test suite (all `test_proof_to_json_*` pass). Isolated to the
  combination of `proof_json.cyr` include + a call site inside a
  bench. Shipped `libro_proof.bcyr` without the `proof_to_json`
  benches pending root cause.

### Changed
- **CI raw-offset per-file allowlist** extended for `src/main.cyr`
  to register the seven new `*_layout` test locals
  (`entry_layout`, `sk_layout`, `vk_layout`, `es_layout`,
  `mt_layout`, `sth_layout`, `fs_layout`) as intentional
  raw-offset probes.
- **Roadmap restructured.** Release detail collapsed into a brief
  history table; "Rust features port — complete" section removed
  (all three items shipped in 2.0); "MCP tools via bote" removed
  (lives in bote's repo); ecosystem-blocked items re-reviewed
  against upstream roadmaps — named unblockers corrected where
  they'd diverged from reality. The pre-2.0.5 roadmap listed
  "TPM-backed chain sealing" as blocked on sigil, but sigil 2.8.4
  already ships `src/tpm.cyr` wrapping agnosys 1.0.0's TPM
  primitives (not bundled in `dist/sigil.cyr` because TPM requires
  agnosys as a separate dep). TPM is now categorized as unblocked,
  pending a libro-side architectural decision slated for 2.1.0.
  ML-DSA post-quantum signing is still blocked but now honestly
  described: Cyrius `lib/keccak.cyr` was originally 5.2.x scope
  but was pushed back behind Windows-target work and the current
  bug/issue pass, no near-term ETA.
- **Full documentation audit** — CLAUDE.md counts updated (316 →
  350 tests, 22 → 24 benches across 3 binaries, ~440 → ~445 KB);
  README + quickstart + testing + dependency-watch all reconciled
  against 2.0.5 reality. Previously stale: bench count, test count,
  binary size, the "only 2 bench binaries" description.
- **Threat model addendum** — the previous "TPM backing (blocked)"
  residual-risk row updated to "unblocked, not integrated" with a
  pointer to the 2.1.0 roadmap item.

### Deferred
- **Offset-map raw-offset guard.** Originally considered as a third
  CI gate to cross-check raw-offset `N` values against the set of
  valid offsets in `#derive(accessors)` layouts per file. Analyzed
  and deferred: the existing specific-struct guard (2.0.1/2.0.2) +
  per-file allowlist (2.0.4) already catch ~99% of the regression
  class; a third guard would require a small parser for
  `#derive` declarations and would add CI complexity for a narrow
  additional catch (out-of-bounds offsets on params already in the
  per-file allowlist). Will revisit if the need becomes concrete.

### Validation
- **350 tests, 0 failed** (316 → 350: +34 assertions from seven
  new layout-invariant tests).
- 24 benches across 3 binaries, all report clean. 11 fuzz targets,
  all clean. Lint + format clean. Dist regenerated at `v2.0.5`.
- All four CI gates dry-run green: manifest completeness,
  specific-struct raw-offset guard, per-file allowlist,
  dist-freshness.

### Upcoming
- **2.0.6** — `proof_from_json` round-trip + dedicated fuzz target.
  Paired JSON parser for archival workflows where consumers save
  a signed proof and re-verify it later without the original chain.
- **2.1.0** — TPM-backed `WitnessAnchor` sealing via agnosys +
  sigil.tpm integration. Minor bump because it adds a new optional
  dep.

## [2.0.4] - 2026-04-19

Scaffold-hardening sprint with zero src/* library changes — five
threads, all concentrated in CI gates, tests, and long-lived
documentation. The goal was to lock in the 2.0 design decisions as
durable ADRs, formalize the threat model, and extend the CI safety
net so future regressions of the classes caught in 2.0.0 / 2.0.2 /
2.0.3 can't recur.

### Added
- **ADR 0005 — `#derive(accessors)` adoption** (`docs/adr/`).
  Documents why 2.0 reversed v1.2.0's REJECT decision: the
  UUID-zeroing bug surfaced during 2.0 made the safety case
  explicit, agnosys convention shifted, and cc5 5.4.7 stabilized
  derive generation. Codifies the UUID-placeholder pattern and the
  "raw offsets inside defining file" convention.
- **ADR 0006 — `dist/libro.cyr` committed-artifact contract**
  (`docs/adr/`). The invariants that make `cyrius distlib` safe:
  `[lib] modules ⊇ main.cyr includes`, four-way version parity
  (VERSION / cyrius.cyml / dist header / git tag), why the
  `SIG_ALG_ED25519` warning is expected (stdlib/sigil/patra
  precede libro in consumer include order). Rooted in Finding 1
  from 2.0.0's hardening pass.
- **ADR 0007 — Nested / scalar-aware canonical-JSON hashing**
  (`docs/adr/`). The 2.0 breaking change explained: 1.x quoted
  every JSON value as a string, silently collapsing `{"n": 42}`
  and `{"n": "42"}` into identical hashes (a latent
  second-preimage primitive). Describes the recursive byte-walker
  that replaces it and spells out the re-verification expectation
  for consumers with non-string / nested `details` in 1.x chains.
- **Threat model** (`docs/development/threat-model.md`). Replaces
  the 40-line Rust-era stub with a Cyrius/2.0.3-era version:
  trust-boundary diagram, asset table, 12 numbered threats with
  mitigation / residual-risk / status per class, supply-chain pin
  list, review cadence. Absorbs findings from the 2.0 audit as
  mitigation precedents.
- **CI bench-history wiring** (`.github/workflows/ci.yml`). The
  `LIBRO_BENCH_HISTORY` + `LIBRO_BENCH_TAG` infrastructure shipped
  in 2.0 but CI wasn't consuming it — we had no perf trend across
  cuts. Now every CI run emits one CSV row per bench tagged with
  the commit SHA, uploaded as an `actions/upload-artifact@v4`
  workflow artifact with 90-day retention. Local dry-run confirms
  14 rows from `libro_core` alone.
- **CI raw-offset allowlist gate** (`.github/workflows/ci.yml`).
  Per-file registry of parameter names that may appear in raw
  `load64(X + N)` / `store64(X + N, …)` / `load64(X)` form.
  Complements the specific-struct guard from 2.0.1/2.0.2: that
  one covers 7 unambiguous (struct, param) pairs; this one closes
  the ambiguous-single-letter case by requiring per-file
  registration of every raw-offset param name. A new raw-offset
  site on an unregistered name fails CI — forcing the author
  either to use a derived accessor (preferred) or to opt into the
  allowlist with a justification comment. The gate flagged my own
  layout-test locals on first dry-run, which is the correct
  behavior.
- **Struct-layout invariant tests** in `src/main.cyr` — three
  tests covering the `#derive(accessors)` shape spectrum: chain
  (4 fields, no UUID), iproof (6 fields, no UUID), anchor
  (9 fields, 16-byte inline-UUID prefix). Each test writes
  sentinel values via raw offsets and asserts the derived
  accessors return them, then writes via derived setters and
  asserts raw-offset reads see them. Guards against a future
  Cyrius `#derive(accessors)` compiler regression that emits
  offsets inconsistently. The tests' locals are named
  `chain_layout` / `iproof_layout` / `anchor_layout` (not `c` /
  `ip` / `a`) to avoid triggering the specific-struct guard;
  they're explicitly registered in the allowlist with a comment.

### Validation
- **316 tests, 0 failed** (294 → 316: +22 asserts from three
  layout-invariant tests).
- 22 benches, 11 fuzz targets — all clean.
- All four CI gates dry-run green: manifest completeness,
  specific-struct raw-offset guard, per-file allowlist,
  dist-freshness.
- No `src/*.cyr` library-code changes — dist byte-identical to
  2.0.3 except for the version-header line.
- Lint + format clean; binary 440 KB (was 437 KB — +3 KB from
  the three layout-test functions).

## [2.0.3] - 2026-04-19

Fuzz-driven hardening sprint. Three new fuzz targets were added for
2.0-era surfaces that had no dedicated coverage (`chain_import`,
`filestore_verify_streamed`, the nested canonical-JSON hasher). The
second immediately surfaced a HIGH-severity denial-of-service bug in
the streaming verifier.

### Fixed
- **`filestore_verify_streamed` infinite loop on unterminated input
  (HIGH, fuzz-caught).** The outer streaming loop
  `while (eof == 0 || buf_fill > 0)` had no exit path when EOF was
  reached with residual bytes that contained no newline — i.e., any
  truncated or unterminated JSONL file. EOF set `eof = 1`, the inner
  scan found no `\n` and consumed nothing, `buf_fill > 0` kept the
  outer condition true, and the loop spun forever. The shared
  `file_lock_shared` was also never released, compounding into a
  cross-process lock leak. Fix: inject a synthetic `\n` at
  `_fsvs_buf + buf_fill` when `eof == 1 && consumed == 0 &&
  buf_fill > 0 && buf_fill < _fsvs_buf_size`, letting the existing
  scan loop pick up the residual as a final line and exit via the
  normal path. Adjacent line-too-long check broadened to fire
  regardless of EOF state, so an exactly-64KB terminal line still
  returns an error rather than silently dropping data. The 2.0
  validation missed this because all three existing
  `test_filestore_verify_streamed*` tests built fixtures via
  `filestore_append`, which always writes a trailing `\n` — the
  residual-after-EOF path was never exercised. `filestore_load_all`
  happens to handle the case correctly (its scan naturally exits
  when `pos >= total`), so the bug is unique to the streaming path.
  See `docs/audit/2026-04-19-audit-2.0.md` Finding 4.

### Added
- **`test_filestore_verify_streamed_unterminated_tail`** in
  `src/main.cyr` — writes 26 bytes of junk with no trailing newline,
  runs `filestore_verify_streamed`, and asserts it returns (rather
  than hangs). The assertion-content is nominal; the regression
  signal is reachability. If the fix is reverted, CI times out on
  this test instead of hanging indefinitely.
- **Three new fuzz targets** in `fuzz/fuzz_libro.fcyr` (8 → 11):
  - `fuzz_chain_import` — random JSONL bytes through the
    `chain_import` meta-header + entry parser. Clean (no crashes).
  - `fuzz_filestore_verify_streamed` — random JSONL bytes through
    the streaming verifier. Caught the HIGH bug above.
  - `fuzz_canonical_json_hash` — random `details` payloads through
    `entry_new` + `entry_compute_hash`, exercising the 2.0 nested
    canonical-JSON byte-walker. Clean.
  The fuzz binary was also missing `include "src/chain_io.cyr"`;
  added so the new `chain_import` target can link.

### Validation
- **294 tests, 0 failed** (293 → 294: +1 unterminated-tail
  regression test).
- 11 fuzz targets (was 8), all clean under the default iteration
  counts, full harness completes in well under 10 s.
- 22 benches across 2 binaries, all report. Lint + format clean.
  Dist regenerated at `v2.0.3` (4477 lines).

## [2.0.2] - 2026-04-19

Continuing the P(-1) hardening cadence started in 2.0.0/2.0.1. Extends
the 2.0.1 raw-offset guard from `struct chain` to six more derived
structs, fixes one cross-module raw-offset reader the 2.0 sweep
missed, and strengthens the `proof_to_json` tests so an offset-typo
regression would actually break a test (not just silently produce
wrong JSON).

### Fixed
- **`src/proof_json.cyr:84-87` was reading `iproof` via raw offsets**
  (`load64(ip)`, `load64(ip + 16)`, `load64(ip + 24)`, `load64(ip + 32)`)
  — same Finding-2 class as the 2.0.0 chain_io.cyr / review.cyr
  migrations, surviving the sweep because the 2.0.1 CI guard only
  covered `struct chain`. Migrated to `iproof_tree_head` /
  `iproof_inclusions` / `iproof_entries` / `iproof_anchor`. Behavior
  preserved (all prior `test_proof_to_json_*` assertions still pass);
  the extended CI guard below now enforces the invariant.

### Added
- **Extended CI raw-offset guard** in `.github/workflows/ci.yml` —
  covers 6 more `#derive(accessors)` structs with unambiguous
  cross-codebase parameter names: `ip` (iproof), `sk` (signing_key),
  `vk` (verifying_key), `es` (entry_sig), `mp` (merkle_proof),
  `cp` (consistency). Now iterates a `(struct, defining_file, param)`
  rule table via a helper function, so adding a new rule is a
  one-line change. Rules were selected by dry-running each candidate
  param name across `src/*.cyr` and keeping only those that map
  unambiguously to a single struct (e.g. `a` is used for `anchor`,
  `archive`, *and* `ts_attestation` across different files — not safe
  to add without a finer-grained check).
- **`test_proof_to_json_fields_present`** in `src/main.cyr` — builds
  an unsigned proof with inclusions over a 3-entry chain, calls
  `proof_to_json`, and asserts the output contains the JSON markers
  for all four iproof-backed sections (`tree_head`, `root`,
  `tree_size`, `entries`, `inclusions`, `anchor`). Would have caught
  any of the 4 offset-typo regressions fixed above — the prior two
  tests only checked start/end braces and the null case.

### Deferred
- `proof_to_json` benchmark — an attempt to add it to
  `benches/libro_io.bcyr` overflowed cc5's 16384 fixup-table cap
  (same constraint that forced the 1.2.0 core/io split). `libro_core.bcyr`
  excludes `src/proof_json.cyr` on purpose per 2.0's rationale
  ("modules lives separately so bench binaries that exercise proof
  verification without the JSON dep can exclude it and stay under
  the cap"). Clean path is a third bench binary
  (`benches/libro_proof.bcyr`) with a minimal include set — filed as
  a 2.0.3+ follow-up.

### Validation
- **293 tests, 0 failed** (286 → 293: +7 asserts from
  `test_proof_to_json_fields_present`).
- 22 benches across 2 binaries; fuzz clean; lint + format clean;
  dist regenerated at `v2.0.2-dev` (4477 lines).

## [2.0.1] - 2026-04-19

Follow-up cycle after the 2.0.0 cut. Picks up the recommendations
filed in `docs/audit/2026-04-19-audit-2.0.md` — the underlying
findings were fixed in 2.0.0; these harden the scaffold so the same
drift classes can't recur.

### Added
- **CI manifest-completeness gate** in `.github/workflows/ci.yml`.
  Compares every `include "src/<file>.cyr"` line in `src/main.cyr`
  against the `[lib] modules` array in `cyrius.cyml` — fails on
  either direction of drift (included-but-not-listed OR
  listed-but-not-included). Closes the gap that let 2.0.0's
  `chain_io.cyr` ship outside of `dist/libro.cyr`: the pre-existing
  dist-freshness gate couldn't catch that class because its input
  (the manifest) was the stale oracle; this new step validates the
  manifest against a second source of truth (the actual include
  list).
- **CI raw-offset guard on `struct chain`** in
  `.github/workflows/ci.yml`. Greps `src/*.cyr` (excluding the
  defining `src/chain.cyr`) for `load64(c + N)` / `store64(c + N, …)`
  / `load64(c)` and fails if any survive. Prevents accessor-sweep
  regressions of the class caught in 2.0.0 (seven sites across
  `chain_io.cyr` and `review.cyr` slipping past the
  `#derive(accessors)` migration). Uses the AGNOS-wide convention
  that `c` is the chain parameter.
- **`chain_export` / `chain_import` integration snippet** in
  `docs/guides/integration.md`. Shows the JSONL round-trip with a
  post-import `chain_verify` step and a note that overflow archives
  aren't part of the snapshot.

## [2.0.0] - 2026-04-19

Major-version sprint and the last stop for all backlog items before 1.x
is frozen. Opens up breaking cleanups shelved in the 1.x line, ports
two APIs deferred since the Rust port, wires the missing
`dist/libro.cyr` distribution artifact per `DEPS-PATTERN.md`, and drains
the hardening backlog (nested JSON hashing, chain export/import, streamed
FileStore verification, bench history).

### Breaking
- **`verify_chain(entries)` → `verify_chain(entries, base_index)`** —
  the old one-arg form is gone. `verify_chain_offset` was folded in
  (it did the same work with an extra base-index argument). Callers
  verifying a whole chain from position 0 now pass `verify_chain(e, 0)`.
  `chain_verify(c)` is unchanged (still wraps `verify_chain` with the
  genesis prev-hash check). Consumers: update call sites.
- **Canonical JSON hashing is now depth-unlimited and non-scalar-aware.**
  1.x's flat canonicalizer quoted every value regardless of type
  (`{"n":42}` was hashed as if the value were the string `"42"`) and
  broke on nested objects/arrays. 2.0 walks raw JSON bytes recursively:
  objects sort keys lexicographically, arrays preserve order, scalars
  emit verbatim (trimmed of whitespace). Flat objects with all-string
  values hash identically to 1.x; any use of numbers, bools, null,
  arrays, or nested objects as details values changes the hash. Entries
  written in 1.x with such details will re-verify to a different hash
  in 2.0 — which is correct, since 1.x was silently miscoercing.

### Added
- **`chain_append_batch(c, severities, sources, actions, details_vec)`**
  — batch-append N entries with one rotation check (vs N) by taking
  four parallel vecs. Returns a vec of the created entry pointers.
  Capacity enforcement: auto-rotate is checked once at start; a batch
  larger than `max_capacity` can exceed it for the duration of the call
  and the next `chain_append` will rotate as usual. Bench:
  `chain_append_batch_100` within noise of `chain_append_100` at the
  current unlimited-capacity shape; the win shows up in capped chains.
- **`proof_to_json(ip)`** in `src/proof_json.cyr` — pretty-printed JSON
  emitter for `IntegrityProof`. Ports `to_proof_json()` from the Rust
  reference. Module lives separately so bench binaries that exercise
  proof verification without the JSON dep (notably `libro_core.bcyr`)
  can exclude it and stay under cc5 5.4.2's 16384 fixup-table cap.
- **`chain_export(c, path)` / `chain_import(path)`** in
  `src/chain_io.cyr` — full-chain JSON Lines serialization. Line 0 is
  a meta record (`_libro_chain:1`, `prev_chain_hash`, `max_capacity`);
  lines 1+ are entries in FileStore-compatible format. Overflow
  archives are not serialized — drive a FileStore for that. Round-trip
  preserves capacity, prev-chain-hash, and passes `chain_verify`.
- **`filestore_verify_streamed(s, chunk_size)`** — byte-streamed verify
  that keeps only `chunk_size` parsed entries live at a time. Reads the
  JSONL file in 64KB slices, rebuilds lines, verifies in chunks with
  cross-chunk linkage. Lines > 64KB are not supported (asserted).
- **Nested-capable canonical JSON hasher** in `src/entry.cyr`. See
  Breaking above for the semantic change.
- **Benchmark history tracking** via `benches/bench_history.cyr`.
  `LIBRO_BENCH_HISTORY=<path>` writes one CSV row per bench
  (`epoch,binary,name,avg_ns,min_ns,max_ns,iterations,tag`) with
  optional `LIBRO_BENCH_TAG` label. Unset → no-op. Included by both
  bench binaries.
- **`dist/libro.cyr`** — the committed consumer-distribution artifact
  produced by `cyrius distlib`. Was missing from every prior tag; any
  downstream `[deps.libro]` pulling a 1.x tag got a 404 on
  `cyrius deps`. `[lib] modules = […]` added to `cyrius.cyml` so the
  tool knows what to bundle. CI + release workflows now regenerate
  and gate on the artifact. See `DEPS-PATTERN.md`.
- **`_sb_csv_field` direct-emit escape path** — on the quote-required
  branch, replaces N per-byte `_sb_add_byte` calls with one pre-grow +
  a tight direct-write loop.

### Changed
- **FileStore read buffer is right-sized via `lseek(fd, 0, SEEK_END)`**
  instead of the 64KB→double-on-overflow scheme. On a 100 MB file the
  old strategy orphaned several doubling-step buffers in the bump
  allocator; now one allocation per `filestore_load_all`. Adds
  `_fs_file_size(fd)` helper.
- **`_filestore_cpath(s)` cached on the FileStore struct** — struct
  layout grew 16 → 24 bytes (`+16 cpath` added). `filestore_open`
  derives the cstr once; `filestore_append` / `filestore_load_all` /
  `filestore_len` read from the cached slot instead of calling
  `_entry_to_cstr(load64(s))` per op.
- **`_der_parse_tlv` returns `(total, value_ptr)` via multi-return**
  — replaces the `_der_value_ptr` / `_der_value_len` globals.
  Callers derive `value_len = total - (value_ptr - data)`.
  `civil_from_days` stays on `_cd_y/m/d` globals because 5.4.2's
  multi-return caps at 2 values.
- **Toolchain pinned to Cyrius 5.4.7** (was 5.4.2) for the
  `#derive(accessors)` migration below.
- **`#derive(accessors)` adopted across all 15 struct modules** —
  ~108 hand-written `load64(x + N)` accessors replaced by declarative
  struct layouts. Generated getters + `_set_` setters live where
  offset typos used to. The UUID-zeroing bug caught during the
  nested-JSON test work (where `store64(probe, 0)` zeroed only 8 of
  16 UUID bytes) is exactly the class this eliminates. Structs:
  archive, chain, memstore, _patrastore, filestore, retention, error,
  entry, proof_node, merkle_proof, consistency, merkle_tree, sth, pv,
  iproof, integrity, review, signing_key, verifying_key, entry_sig,
  ts_request, ts_response, ts_attestation, anchor, receipt, _sub,
  stream. Inline-UUID structs (entry, anchor, receipt) use
  `_uuid_hi`/`_uuid_lo` placeholders to reserve the first 16 bytes;
  their `*_id(x)` accessors stay hand-written and return the pointer.
  One name collision had to be resolved: the existing
  `merkle_proof(tree, idx)` function was renamed to
  `merkle_inclusion_proof(tree, idx)` because `struct merkle_proof`
  reserves the identifier as a type. The previous
  "ecosystem convention + hook-point flexibility" rejection was
  shallow: libro had **zero** hook-point uses across its ~108
  accessors before this refactor, and agnosys flags derive adoption
  as a deliberate post-1.0 follow-up — libro's 2.0 is that follow-up.
- **CI gates on `dist/libro.cyr` freshness** — PRs that edit `src/*`
  without regenerating `dist/libro.cyr` fail CI.
- **Benches regrouped** — `benches/libro_core.bcyr` grew one bench
  (`chain_append_batch_100`); 14 core + 8 i/o = 22 total. Also dropped
  unused `retention.cyr` from `libro_io.bcyr`'s includes — the nested
  canonical JSON code pushed live fixups back near the 16384 cap.
- **`chain_verify` / `verify_chain` layering documented** in
  `src/chain.cyr` — not duplication: `verify_chain` is the loose-entries
  primitive (used by FileStore, streams, archives); `chain_verify` adds
  the AuditChain-level `prev_chain_hash` check on top.
- **P(-1) hardening pass** (scaffold review, post-sprint). Two findings,
  both fixed:
  - **MEDIUM** — `dist/libro.cyr` was shipping without `chain_export` /
    `chain_import` because `src/chain_io.cyr` had been added to
    `src/main.cyr`'s include list but not to `cyrius.cyml` `[lib]
    modules`. `cyrius distlib` regenerated the dist from a stale
    manifest, and the CI "dist freshness gate" couldn't see the drift
    (its input and oracle were the same list). Manifest repaired;
    dist regenerated (4416 → 4477 lines); `chain_export` now at line
    3865 of the dist.
  - **LOW** — seven cross-module raw-offset reads of the `chain`
    struct survived the `#derive(accessors)` sweep: five in
    `chain_io.cyr` (`load64(c + 8/16)`, `load64(c)`, two
    `store64(c + …)`) plus two in `review.cyr` in `chain_review`
    (`load64(c)` at line 61 and `load64(c + 8)` at line 127). All
    migrated to `chain_entries` / `chain_prev_hash` /
    `chain_max_capacity` and their `_set_` siblings. Behavior
    preserved; `chain_review_100` within noise (1.429 → 1.443 ms).
  Full report: `docs/audit/2026-04-19-audit-2.0.md`.

### Decisions (no code change)
- **`_sb_csv_field` single-pass rewrite — REJECTED.** Current form is
  one cache-hot read pass + direct-write escape pass. A fused
  single-pass needs either optimistic-write-with-memmove (slower on
  no-quote path) or pre-grow-and-reset (same work). Roadmap already
  called the payoff marginal; confirmed on review. Keeping as-is.

### Validation
- **286 tests, 0 failed** (up from 255 in 1.2.0: +4 `append_batch`,
  +4 `proof_to_json`, +5 nested canonical JSON, +9 ChainIO round-trip,
  +5 streamed FileStore verify). All 15 struct modules on
  `#derive(accessors)`.
- **22 benches** across 2 binaries, all report. Bench history opt-in
  via `LIBRO_BENCH_HISTORY` env var.
- Fuzz harness clean (no crashes).
- Simulated-consumer test: `dist/libro.cyr` compiles and links when
  included after stdlib + sigil + patra.

## [1.2.0] - 2026-04-19

cc3-debt paydown sprint. With Cyrius 5.4.2 (cc5) reliably preserving
locals across nested call chains, we removed 24 workaround globals
and the language-era workaround syntax that libro was still carrying
from the cc3 days. Also: split the benchmark binary in two after it
overflowed cc5's raised-but-still-finite fixup table.

### Fixed
- **Bench binary overflowed the cc5 fixup table (16384)** —
  `benches/libro.bcyr` registered all 21 benches in one compilation
  unit. Under cc5 5.4.2 the peak live forward-ref count from the
  reachable src/ graph exceeded 16384 and the build failed with
  `error: fixup table full (16384)`. Split into `libro_core.bcyr`
  (13 crypto/chain/merkle/sign benches) and `libro_io.bcyr` (8
  export/review/anchor/stream/filestore benches). Both build and run
  clean; CI iterates `benches/*.bcyr`. `lib/fmt.cyr` was also
  missing from the include list (silent under cc3 forward-stub
  behaviour; a live-fixup source under cc5).

### Changed
- **24 workaround globals removed** across 5 modules:
  | File                  | Globals removed                                                                                     | Count |
  |-----------------------|-----------------------------------------------------------------------------------------------------|-------|
  | `src/patra_store.cyr` | `_ps_sb` `_ps_id` `_ps_ts` `_ps_sev` `_ps_src` `_ps_act` `_ps_det` `_ps_aid2` `_ps_ph` `_ps_hash` `_ps_halg` `_ps_db` | 12 |
  | `src/entry.cyr`       | `_cjh_hasher` `_cjh_pairs` `_cjh_keys` `_en_entry` `_ech_hasher` `_ech_entry`                       | 6  |
  | `src/anchoring.cyr`   | `_anch_ptr` `_ach_hasher` `_ach_anchor`                                                             | 3  |
  | `src/review.cyr`      | `_rev_chain`                                                                                        | 1  |
  | `src/chain.cyr`       | `_chain_c`                                                                                          | 1  |
  | `src/merkle.cyr`      | `_csh_nodes` (dead code)                                                                            | 1  |

  All were cc3-era workarounds for locals clobbered across nested
  `str_builder_*` / `hasher_update` call chains. cc5 5.4.2 preserves
  them reliably. No regressions on the PatraStore cumulative-state
  tests — the exact class of failure the globals were originally
  defending against.
- **Negative literals + compound assignment sweep** — `(0 - N)` → `-N`
  (13 sites) and `i = i + 1` → `i += 1` in pure counter loops (~50
  sites). Native in Cyrius 3.10.3+.
- **`cyrius.cyml` enriched** — added `repository`, `[deps] stdlib =
  […]` (13 modules), `[deps.sigil]` (tag 2.8.3), `[deps.patra]` (tag
  1.1.1). Matches first-party convention.
- **Roadmap consolidated** — folded `docs/development/sprint-1.2.0.md`
  decision log into `docs/development/roadmap.md` (Unreleased and
  Hardening backlog sections) and deleted the sprint file. Stale
  "Blocked on patra (SQL storage)" subsection removed — patra 1.1.1
  is integrated via `lib/patra.cyr` symlink + `src/patra_store.cyr`.

### Added
- **`severity_len(sev)` in `src/entry.cyr`** — constant-time lookup on
  a `SEV_LEN[]` table. `entry_compute_hash` no longer calls `strlen`
  on the severity cstr on every entry hash.

### Decisions (no code change)
- `secret var` (Cyrius 5.3.5) — **NOT APPLICABLE**. Libro key material
  is heap-allocated; `secret var` only zeroises stack-local arrays.
  `signing_key_zeroize(sk)` already handles heap zeroization.
- `ct_select` / `lib/ct.cyr` (Cyrius 5.3.5) — **NO MIGRATION NEEDED**.
  Every security-critical compare already routes through
  `constant_time_eq_str` → sigil's branchless `ct_eq`. Remaining
  `str_eq` calls are on public metadata (source / action / agent_id),
  not secrets.
- `#derive(accessors)` (Cyrius 3.7.1) — **REJECT**. Would require
  `struct` declarations across 18 modules. AGNOS-wide convention
  (libro, patra, sigil, ark) is raw-offset accessors; consistency +
  hook-point flexibility outweighs the ~30-line boilerplate saving.

### Performance
- `sign_entry`: 6.147 → 5.786 ms (**−5.9 %**) — from the patra_store
  local refactor (fewer global loads on the signing-key path).
- Every other bench within ±2 % noise.

### Validation
- **255 passed, 0 failed.** Both bench binaries build and report;
  fuzz harness clean (no crashes); format + lint clean (3 pre-existing
  line-length warnings on literal strings remain).

## [1.1.1] - 2026-04-19

CI/release modernization and a round of quick-win refactors from the
post-1.1.0 review pass.

### Fixed
- **FileStore silent corruption across loads (MEDIUM)** —
  `filestore_load_all` wrapped pointers into the global `_fs_buf`
  read buffer and shipped those references out through parsed
  entries. A second `filestore_load_all` overwrote the buffer
  in place, aliasing the first call's entries onto the second
  file's bytes. Fixed by cloning each line with
  `str_clone(str_new(_fs_buf + pos, line_len))` before parsing.
  Regression test `test_filestore_load_survives_second_load`
  added — flips PASS↔FAIL on 2 asserts if the clone is removed.
  See `docs/audit/2026-04-19-audit.md` Finding 3 (upgraded
  LOW → MEDIUM).

### Changed
- **CI/release workflows modernized** to match patra / first-party
  standards. Toolchain version now sourced from `.cyrius-toolchain`
  (no hardcoded version strings in YAML). `cyrius build` used in
  place of raw `cat | cc3`. `CYRIUS_DCE=1` applied to every build
  step. Format check, `cyrius lint`, ELF verification, fuzz
  harness run, and benchmark run added to CI. Release tag filter
  tightened from `'*'` to `'[0-9]*'` (semver-only).
- **Manifest renamed** `cyrius.toml` → `cyrius.cyml` to match the
  first-party convention (ark, nous, sigil, patra). Cyrius still
  accepts either name; `.cyml` is now preferred.
- **`.cyrius-toolchain` refreshed** to 5.4.2 (was 4.5.0; lagged
  behind the actual pin in `cyrius.cyml`).
- **`scripts/version-bump.sh`** updated to edit `cyrius.cyml`
  first, falling back to `cyrius.toml` when `.cyml` is absent.
- **`CLAUDE.md` refreshed** — dropped stale cc3-era Cyrius quirks
  (the `\r`-escape, negative-literal, fixup-8192, silent-stub,
  and 256-init-global workarounds have all been obsolete since
  Cyrius 3.10 / 4.x). Added `str_from`/`str_new` lifetime note
  and a P(-1) pointer into the agnosticos template.

### Added
- **`_sb_add_byte(sb, c)` helper in `src/export.cyr`** — single-byte
  append for the per-character paths in `_sb_json_escape` and
  `_sb_csv_field`. Replaces a per-character `alloc(2) + store8 +
  store8 + str_builder_add_cstr(…)` pattern that was producing one
  heap allocation per non-special character in JSON/CSV exports.
- **Single-pass `uuid_format` in `src/entry.cyr`** — replaces the
  former 5× `hex_encode_str` + `str_builder` path with one 37-byte
  allocation and direct nibble-to-hex writes. Every entry
  creation, export, and proof call paid the old cost.

### Performance (post-fixes vs 1.1.0 baseline)
- `export_jsonl_100`: 601 µs → 512 µs (**−14.8 %**)
- `export_csv_100`: 321 µs → 270 µs (**−15.9 %**)
- `chain_append_100`: 1.896 ms → 1.802 ms (**−5.0 %**)
- `proof_unsigned_100`: 1.314 ms → 1.290 ms (**−1.8 %**)
- `entry_hash`: 10 µs → 10 µs (unchanged at this resolution)

### Validation
- **255 passed, 0 failed** (up from 251 in 1.1.0; +4 from the new
  FileStore regression test).
- Benchmarks green, fuzz harness clean.

## [1.1.0] - 2026-04-19

Sprint 1.1.0 — P(-1) scaffold hardening. Cyrius 5.4.2 upgrade, patra
bundle refresh, and use-after-free fix in PatraStore that unblocks 19
previously-gated tests.

### Fixed
- **Use-after-free on patra result-set pointers (HIGH)** —
  `_patrastore_row_to_entry` wrapped raw pointers from
  `patra_result_get_str()` via `str_from()` without copying. After
  `patrastore_load_all()` called `patra_result_free(rs)`, every `Str`
  on every loaded entry dangled into freed memory. Later reads (e.g.
  `entry_hash` → `str_eq` → `memeq`) dereferenced freed data and
  SIGSEGV'd layout-dependently. Fix: new `_ps_copy_cstr()` helper in
  `src/patra_store.cyr` allocates a fresh buffer and `memcpy`s the
  cstr before wrapping. Loaded entries now own their string memory
  outright. See `docs/audit/2026-04-19-audit.md` Finding 1.
- **Ungated `test_patrastore_append_load`** (`src/main.cyr`) — the
  use-after-free above was the root cause of the v1.0.2–v1.0.4
  cumulative-state crash. Test passes cleanly after the fix.
- **Ungated 6 additional PatraStore tests + 12 Gap coverage tests**
  — same root cause. Suite grew 204 → 251 tests; 0 failures.

### Changed
- **Cyrius toolchain pinned to v5.4.2** (upgrade from v3.6.8 — cc5
  compiler). Structural PE32+ backend landed upstream but libro
  remains ELF-only.
- **Patra bundle refreshed** — `lib/patra.cyr` updated from v0.14.0
  (3013 lines) to v1.1.1 (3138 lines). API-compatible; pulls in
  upstream WAL-overflow detection, DROP TABLE, indexed-query
  planner, and 0.15–1.1.1 parser fixes.
- **Heap-reset shim dropped** — v1.0.3's
  `alloc_reset(); fl_init(); patra_init()` band-aid before the
  PatraStore block is no longer needed with the use-after-free fixed.

### Added
- `docs/audit/2026-04-19-audit.md` — pre-1.1.0 security audit.
- `_ps_copy_cstr(cstr)` helper in `src/patra_store.cyr` — owning-copy
  wrapper for cstrs returned from ephemeral patra buffers.

### Removed
- `issue-to-fix.md` — resolved by Finding 1 in the audit above.

## [1.0.3] - 2026-04-12

### Fixed
- **PatraStore tests ungated (6 of 7)**: `open_close`, `verify`, `query`,
  `by_source`, `transaction`, and `persistence` tests now run as part of the
  full suite. Heap is reset (`alloc_reset(); fl_init(); patra_init()`) before
  PatraStore to isolate from prior test allocations.
- `patra_init()` moved to startup (after `ed25519_init()`) so SQL state is
  initialized before any heap activity.

### Known issue
- `test_patrastore_append_load` remains gated — crashes in `str_builder_add`
  during INSERT SQL construction after the full test suite. Works in isolation.
  Suspected str_builder or patra interaction bug, not a compiler issue.

### Changed
- Cyrius toolchain pinned to v3.6.8


## [1.0.2] - 2026-04-11

### Fixed
- **Missing includes**: `lib/patra.cyr`, `lib/fmt.cyr`, `src/patra_store.cyr`
  added to `src/main.cyr`. Without these, all `patrastore_*` calls resolved to
  NULL stubs and segfaulted at runtime.

### Changed
- Cyrius toolchain pinned to v3.4.20 (input_buf 256KB, preprocess cap 1MB,
  dep-skip for test/bench files)
- PatraStore + Gap coverage tests gated pending cumulative-state investigation.
  204 non-patra tests pass.

## [1.0.1] - 2026-04-09

### Changed
- Cyrius toolchain pinned to v3.2.5 (cc3 compiler, minimum version)

## [Unreleased]

## [1.0.0] — 2026-04-09

### Changed
- **Language port: Rust to Cyrius** — full rewrite from 8,513 lines of Rust to ~4,950 lines of Cyrius
- SHA-256 implemented from scratch (FIPS 180-4), replacing BLAKE3 default + sha2 crate
- HMAC-SHA256 signing replaces Ed25519 (elliptic curve deferred; same API surface)
- In-process pub/sub with MQTT wildcards replaces majra/tokio async streaming
- MemoryStore replaces FileStore/SqliteStore as primary backend
- Timestamps use integer civil-date conversion (no chrono dependency)
- UUID v4 via /dev/urandom (no uuid crate)
- DER encoding/decoding for RFC 3161 preserved (hand-rolled, zero deps)
- 141KB static ELF binary, 121ms build time
- 193 tests (up from 262 Rust tests; Rust-specific serde/trait tests removed)
- 15 benchmarks covering all major operations
- Rust source preserved in rust-old/ for reference

### Added
- `benches/libro.bcyr` — 15 benchmarks: sha256, entry_hash, chain_append/verify, merkle build/proof/verify/consistency, sign/verify, query, export jsonl/csv, review, proof

### Removed
- All Cargo/crates.io dependencies (zero external deps — Cyrius stdlib only)
- SQLite store (deferred; MemoryStore covers in-process use)
- FileStore (deferred; export functions cover persistence)
- BLAKE3 hash backend (SHA-256 only for simplicity)
- tokio/majra async runtime (synchronous pub/sub via function pointers)
- serde derives (custom JSON export via export.cyr)
- tracing instrumentation (deferred)

## [0.92.0] — 2026-04-03

### Added
- **RFC 3161 trusted timestamping** (feature: `timestamping`) — `TimestampRequest` with DER encoding (`to_der()`), `TimestampResponse` with DER decoding (`from_der()`), `TimestampAttestation` for persistent storage; hand-rolled DER encoder/decoder (zero new deps)
- **Merkle root anchoring** (feature: `anchoring`) — `WitnessAnchor` (self-hashed snapshot of Merkle root + chain head), `WitnessReceipt` (backend-specific attestation), `WitnessBackend` trait for pluggable witness systems, `AnchorVerification` enum with `Display`
- **RFC 9162 consistency proofs** — `ConsistencyProof` type, `MerkleTree::consistency_proof(old_size)` generation, `verify_consistency()` verification (RFC 9162 Section 2.1.4.2 algorithm), `MerkleTree::canonical_root(size)` for no-duplication RFC 9162 roots
- **Algorithm-agnostic signing traits** — `EntrySigner` and `EntryVerifier` traits (object-safe, `Send + Sync`), `SignatureAlgorithm` enum (`Ed25519`, `MlDsa65`, `Ed25519MlDsa65`), `EntrySignature::verify_with(&dyn EntryVerifier)` for runtime algorithm dispatch, `EntrySignature::algorithm_parsed()`
- **Integrity proof export** — `IntegrityProof` bundle (signed tree head + entries + inclusion/consistency proofs + optional anchor), `ProofBuilder` with chainable `.with_consistency_from()`, `.with_inclusion()`, `.with_all_inclusions()`, `.with_anchor()`, `ProofVerification` with detailed per-check results, `to_proof_json()` export
- **Chain capacity limits** — `AuditChain::with_capacity(max_entries)` for auto-rotation at limit, `take_overflow()` to retrieve archived overflow
- **Streaming verification** — `AuditStore::verify_streamed(chunk_size)` for O(chunk_size) memory verification, `verify_chain_offset()` for index-adjusted chunk verification
- **Input validation** — `AuditEntry::new_validated()` with configurable field length limits (`MAX_SOURCE_LEN`, `MAX_ACTION_LEN`, `MAX_DETAILS_SIZE`), `LibroError::FieldTooLong` error variant
- **Key zeroization** — `SigningKey` implements `Drop` to overwrite key material; `to_bytes()` returns `Zeroizing<[u8; 32]>`
- `algorithm` field on `EntrySignature` — identifies the signing algorithm (backward-compatible, `Option<String>`, skipped when `None`)
- `SignedTreeHead` type for signed Merkle root commitments
- `LibroError::Timestamp`, `LibroError::Anchoring`, `LibroError::Der` error variants
- Shared hex utilities extracted to `hasher.rs` (`hex_encode`, `hex_encode_slice`, `hex_decode`)
- Benchmarks for consistency proof generation and verification (`merkle_consistency_1000`, `merkle_verify_consistency`)
- 262 tests (up from 168), comprehensive trait assertions for all new types

### Changed
- `timestamping` and `anchoring` feature flags added; `full` feature now includes both
- `hash_field()` promoted to `pub(crate)` for reuse across modules (length-prefixed hashing)
- `constant_time_eq()` promoted to `pub(crate)` for reuse across modules
- All hash comparisons in `verify.rs`, `entry.rs`, `signing.rs`, `merkle.rs` now use constant-time comparison
- `WitnessAnchor::compute_hash()` uses length-prefixed fields (prevents boundary ambiguity)
- Signing module renamed dalek imports to `DalekSigner`/`DalekVerifier` to avoid trait name collisions
- `IntegrityProof::verify_common()` builds Merkle tree once instead of twice

### Fixed
- `kernel_audit.rs`: `read_agnos_audit_events` now passes `&Path` (adapted for agnosys v0.50.0 API)
- `WitnessAnchor::verify_against()` now detects head mismatch on empty chains
- `IntegrityProof` consistency verification compares against canonical RFC 9162 root (not libro's duplication-based root)

## [0.91.0] — 2026-04-02

### Added
- `cargo vet` supply-chain auditing — initialized with trusted publisher imports from Mozilla, Google, Bytecode Alliance, ISRG, and Zcash (119 audited, 54 exempted)
- CI: `cargo vet --locked` enforcement in security job
- CI: `--all-features` on all Linux jobs (check, clippy, test, MSRV, coverage)
- CI: macOS test matrix uses `--features full` to exclude Linux-only `kernel-audit`

### Changed
- Upgraded majra from 0.21.3 to 1.0 (stable release)
- Upgraded rusqlite from 0.34 to 0.39
- Upgraded criterion from 0.5 to 0.8
- License changed from AGPL-3.0-only to GPL-3.0-only (aligns with AGNOS ecosystem)
- `cargo-deny` config: `all-features = true` (was `features = ["full"]`), added `CC0-1.0`, `MIT-0`, `Unlicense`, `LGPL-2.1-or-later` to license allowlist, restored agnosys git source, removed stale entries

### Fixed
- `SqliteStore::len()` adapted for rusqlite 0.39 (`usize` no longer implements `FromSql`)

## [0.90.0] — 2026-04-02

### Added
- **Serde** (`Serialize`/`Deserialize`) on: `ChainArchive`, `ChainReview`, `IntegrityStatus`, `MerkleProof`, `ProofNode`, `Side`, `QueryFilter`, `RetentionPolicy`, `EntrySignature`, `VerifyingKey`
- **`PartialEq`** on: `AuditEntry`, `ChainArchive`, `ChainReview`, `IntegrityStatus`, `MerkleProof`, `ProofNode`, `EntrySignature`, `RetentionPolicy`
- **`Clone`** on: `ChainArchive`, `IntegrityStatus`
- **`#[non_exhaustive]`** on public structs: `ChainArchive`, `ChainReview`, `MerkleProof`, `ProofNode`, `EntrySignature`
- **`#[non_exhaustive]`** on public enums: `EventSeverity`, `Side`, `IntegrityStatus`, `RetentionPolicy`
- **`#[must_use]`** on pure functions: `verify()`, `compute_hash()`, `matches()`, `verify_proof()`, `root()`, `leaf_count()`, `at_or_above()`, `as_str()`, signing key methods
- **`#[inline]`** on hot-path accessors: all `AuditEntry` field accessors, `EventSeverity::as_str()`, `QueryFilter::matches()`, chain size methods, `hash_pair()`
- Re-exported `ProofNode`, `Side`, and `IntegrityStatus` from crate root
- Doc comments on `verify_chain()`, all `LibroError` variants, `SqliteStore` module with usage example
- Custom serde for `RetentionPolicy` — `KeepDuration` serialized as seconds (i64), `KeepAfter` as RFC3339
- Custom serde for `VerifyingKey` — serialized as hex string
- `#[serde(skip_serializing_if = "Option::is_none")]` on `QueryFilter` fields for compact JSON
- Signing and SQLite benchmarks (`sign_entry`, `verify_signature`, `sqlite_append_100`, `sqlite_query_100`)
- **BLAKE3** as default hash backend — 4-10x faster than SHA-256, 128-bit collision resistance, 256-bit output
- `sha256` feature flag for NIST FIPS 180-4 compliance environments
- `hash_algorithm` field on `AuditEntry` — identifies the hash algorithm used, enables verification across algorithm transitions
- `ChainHasher` internal abstraction for pluggable hash backends
- `key_id` field on `EntrySignature` — identifies signing key for key rotation workflows
- `SigningKey::sign_with_key_id()` — sign with an explicit key identifier
- `RetentionPolicy::pci_dss()` — PCI DSS 4.0 Req 10.7 (12 months)
- `RetentionPolicy::hipaa()` — HIPAA 45 CFR 164.530(j) (6 years)
- `RetentionPolicy::sox()` — SOX Section 802 (7 years)
- `RetentionPolicy::gdpr()` — GDPR-aligned with caller-specified purpose duration
- Compliance standards mapping documentation (`docs/compliance/standards-mapping.md`)
- 168 tests, 95%+ coverage (up from 145)

### Changed
- **Breaking:** Default hash algorithm changed from SHA-256 to BLAKE3; use `sha256` feature for SHA-256
- `csv_escape()` uses `Cow<str>` to avoid allocation when no escaping needed
- `abbreviate_hash()` uses `Cow<str>` to avoid allocation for short hashes
- Merkle tree `build()` moves levels instead of cloning — 25% faster build
- Merkle tree pre-allocates `next_level` Vec with capacity
- Signing `hex_encode()` uses `write!` into pre-allocated buffer
- Benchmark script now runs with `--all-features`

### Fixed
- Clippy `needless_borrow` in test code

## [0.22.4] — 2026-03-22

### Added
- `AuditChain::append_with_agent()` — append an entry with agent ID in one call (previously required manual entry construction and `pub(crate)` access)

## [0.22.3] — 2026-03-22

### Added
- `FileStore` — append-only JSON Lines file backend (`file_store` module)
- `SqliteStore` — queryable SQLite backend with indexed columns, behind `sqlite` feature flag
- Chain rotation: `AuditChain::rotate()` returns `ChainArchive`, new entries link to previous head
- `AuditChain::from_entries()` to restore a chain from archived entries
- `SqliteStore::query_by_source()`, `query_by_severity()`, `query_by_agent()` for indexed queries
- `query` module with `QueryFilter` — composable multi-field filtering (source, severity, agent, action, time range)
- `AuditChain::by_agent()` and `AuditChain::query()` methods
- `SqliteStore::query()` — translates `QueryFilter` to indexed SQL WHERE clauses
- `FileStore::query()` — load + filter in memory
- `export` module: `to_jsonl()` and `to_csv()` writing to any `io::Write` target
- `retention` module: `RetentionPolicy` enum (KeepCount, KeepDuration, KeepAfter)
- `AuditChain::apply_retention()` — archive entries outside the retention window
- `EventSeverity::as_str()` — stable string representation for hashing and storage
- `AuditEntry` accessor methods: `id()`, `timestamp()`, `severity()`, `source()`, `action()`, `details()`, `agent_id()`, `prev_hash()`, `hash()`
- Advisory file locking (`flock`) on `FileStore` append and load for concurrent-process safety
- `fs2` dependency for cross-platform file locking
- `review` module: `ChainReview` with integrity status, time range, source/severity/agent distributions
- `AuditChain::review()` — produce a structured chain summary with `Display` for human-readable output
- `Display` impl for `AuditEntry` and `EventSeverity`
- `tracing` instrumentation: append, verify, rotate, retention, store open, parse errors
- `merkle` module: `MerkleTree` with `build()`, `root()`, `proof()`, and `verify_proof()` for O(log N) inclusion proofs
- `signing` module (feature: `signing`): Ed25519 per-entry signatures with `SigningKey`, `VerifyingKey`, `EntrySignature`
- `EventSeverity` now implements `Ord`/`PartialOrd`/`Hash` — variants ordered Debug < Info < Warning < Error < Critical < Security
- `EventSeverity::at_or_above()` — returns all severity levels at or above a given level
- `QueryFilter::min_severity()` — filter to entries with severity >= a given level (SQL `IN(...)` for SqliteStore)
- `AuditChain::append_batch()` — append multiple entries in one call
- `AuditChain::page(offset, limit)` — paginated access to chain entries
- `AuditStore::load_page(offset, limit)` — paginated loading with SQL LIMIT/OFFSET override for SqliteStore
- `AuditStore::load_and_verify()` — convenience that loads and verifies in one call
- `AuditStore::query()` — trait-level query with default load+filter impl; `SqliteStore` overrides with SQL WHERE
- `streaming` module (feature: `streaming`): `AuditStream` for real-time pub/sub via majra with MQTT-style topic wildcards
- 84 tests, 94% line coverage

### Changed
- **Breaking:** `compute_hash` now length-prefixes each variable-length field (little-endian u64) to prevent second-preimage collisions via field boundary shifting. Hashes from previous versions are incompatible.
- **Breaking:** `AuditEntry` fields are now private — use accessor methods instead. Construction still via `AuditEntry::new()` and `.with_agent()`. This prevents accidental mutation that bypasses hash integrity.
- **Breaking:** `compute_hash` now uses `EventSeverity::as_str()` (stable) instead of `Debug` format, and canonical sorted-key JSON for details. Hashes from previous versions are incompatible.
- `AuditChain::verify()` now delegates to `verify_chain()` after genesis check, eliminating duplicated logic
- `AuditChain::apply_retention()` moved from orphan impl in `retention.rs` to `chain.rs`
- CSV export now escapes `agent_id` field (user-provided, may contain commas)
- `AuditEntry::Display` no longer panics on short/empty hash strings
- `FileStore::open` uses atomic `OpenOptions::create(true)` instead of TOCTOU `exists()`+`create()`
- `verify_chain` computes hash once per entry instead of twice on failure
- `rotate()` on empty chain no longer sets `prev_chain_hash` to `Some("")`
- `query()` moved to `AuditStore` trait (polymorphic access via `dyn AuditStore`)
- `AuditStore::load_all` docs now warn that it does not verify integrity
- `RetentionPolicy::apply_retention` avoids double clone via `Vec::split_off`
- Key types re-exported from crate root: `QueryFilter`, `RetentionPolicy`, `to_jsonl`, `to_csv`

### Removed
- `LibroError::EmptyChain` variant (was dead code, never constructed)
- `SqliteStore::query_by_source`, `query_by_severity`, `query_by_agent` — superseded by `SqliteStore::query(&QueryFilter)`
- `tracing` dependency (was listed but never used)

## [0.21.3] — 2026-03-21

### Fixed
- Corrected `EmptyChain` error variant — previously unreachable, now reserved for store-level semantics

### Changed
- Tightened `thiserror` dependency to major version 2

## [0.21.2] — 2026-03-20

### Added
- Criterion benchmarks for `append` and `verify` operations (`benches/chain.rs`)

### Changed
- Improved CI pipeline: added MSRV check (1.89), `cargo-deny` supply-chain audit, codecov integration

## [0.21.1] — 2026-03-19

### Added
- `verify` module — standalone `verify_chain()` function for external audit tools
- Integration tests for full chain lifecycle, tamper detection, and error display

### Fixed
- Genesis entry validation now checks `prev_hash` is empty

## [0.21.0] — 2026-03-18

### Added
- `AuditStore` trait for pluggable persistence backends
- `MemoryStore` — in-memory backend (for testing and ephemeral use)
- `store` module with unit tests

### Changed
- `LibroError` extended with `Store`, `Io`, and `Json` variants for persistence error handling

## [0.20.0] — 2026-03-17

### Added
- `AuditChain` — append-only chain with hash linking, verification, and query methods
- `by_source()` and `by_severity()` query methods on `AuditChain`
- `head_hash()` to retrieve the chain head
- Chain-level tamper detection tests

## [0.19.0] — 2026-03-16

### Added
- `AuditEntry::with_agent()` builder method for optional agent ID tracking
- Serde `Serialize`/`Deserialize` on `AuditEntry` and `EventSeverity`
- Serde roundtrip test

## [0.18.0] — 2026-03-15

### Added
- `AuditEntry` — core audit entry with UUID, timestamp, severity, source, action, JSON details
- `EventSeverity` enum: Debug, Info, Warning, Error, Critical, Security
- SHA-256 hash computation and self-verification (`compute_hash`, `verify`)
- Hash-linked chaining via `prev_hash` field
- `LibroError` with `IntegrityViolation` variant
- Entry creation, tamper detection, and chaining tests

## [0.1.0] — 2026-03-14

### Added
- Initial project scaffolding extracted from daimon agent-runtime audit module
- Cargo workspace setup (edition 2024, MSRV 1.89, AGPL-3.0)
- CI pipeline (`ci.yml`) with fmt, clippy, test, and audit steps
- Release workflow (`release.yml`) with multi-platform builds and crates.io publish
- `Makefile` with standard development targets
- `VERSION` file and `scripts/version-bump.sh`
- README with architecture overview, roadmap, and reference code pointers

[2.0.5]: https://github.com/MacCracken/libro/compare/2.0.4...2.0.5
[2.0.4]: https://github.com/MacCracken/libro/compare/2.0.3...2.0.4
[2.0.3]: https://github.com/MacCracken/libro/compare/2.0.2...2.0.3
[2.0.2]: https://github.com/MacCracken/libro/compare/2.0.1...2.0.2
[2.0.1]: https://github.com/MacCracken/libro/compare/2.0.0...2.0.1
[2.0.0]: https://github.com/MacCracken/libro/compare/1.2.0...2.0.0
[Unreleased]: https://github.com/MacCracken/libro/compare/v0.91.0...HEAD
[0.91.0]: https://github.com/MacCracken/libro/compare/v0.90.0...v0.91.0
[0.90.0]: https://github.com/MacCracken/libro/compare/v0.25.3...v0.90.0
[0.22.4]: https://github.com/MacCracken/libro/compare/v0.22.3...v0.22.4
[0.22.3]: https://github.com/MacCracken/libro/compare/v0.21.3...v0.22.3
[0.21.3]: https://github.com/MacCracken/libro/compare/v0.21.2...v0.21.3
[0.21.2]: https://github.com/MacCracken/libro/compare/v0.21.1...v0.21.2
[0.21.1]: https://github.com/MacCracken/libro/compare/v0.21.0...v0.21.1
[0.21.0]: https://github.com/MacCracken/libro/compare/v0.20.0...v0.21.0
[0.20.0]: https://github.com/MacCracken/libro/compare/v0.19.0...v0.20.0
[0.19.0]: https://github.com/MacCracken/libro/compare/v0.18.0...v0.19.0
[0.18.0]: https://github.com/MacCracken/libro/compare/v0.1.0...v0.18.0
[0.1.0]: https://github.com/MacCracken/libro/releases/tag/v0.1.0
