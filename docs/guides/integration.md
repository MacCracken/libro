# Integration Patterns

How AGNOS ecosystem consumers use libro for audit logging.

Daimon and stiva pin `[deps.libro]`; aegis reaches libro through nein
rather than pinning it (checked 2026-10-28). sigil and ark do not consume
libro; their sections below show the same patterns with those names as
event sources.

## Daimon — Agent Lifecycle

```cyrius
var audit = chain_new();

# Agent registration
chain_append(audit, SEV_INFO, str_from("daimon"), str_from("agent.register"),
    str_from("{\"agent_id\":\"web-01\",\"sandbox\":\"landlock\"}"));

# Agent sandbox applied
chain_append(audit, SEV_INFO, str_from("daimon"), str_from("agent.sandbox"),
    str_from("{\"agent_id\":\"web-01\",\"policy\":\"network-only\"}"));

# Agent deregistration
chain_append(audit, SEV_INFO, str_from("daimon"), str_from("agent.deregister"),
    str_from("{\"agent_id\":\"web-01\",\"reason\":\"shutdown\"}"));
```

## Aegis — Security Events

```cyrius
var audit = chain_new();

# Policy violation
chain_append(audit, SEV_WARNING, str_from("aegis"), str_from("policy.violation"),
    str_from("{\"agent\":\"web-01\",\"policy\":\"fs-read\",\"path\":\"/etc/passwd\"}"));

# Intrusion attempt
chain_append(audit, SEV_SECURITY, str_from("aegis"), str_from("intrusion.detected"),
    str_from("{\"source\":\"10.0.0.5\",\"port\":22,\"attempts\":5}"));

# Query security events for incident response
var q = query_new();
query_min_severity(q, SEV_SECURITY);
var incidents = chain_query(audit, q);
```

## Stiva — Container Lifecycle

```cyrius
var audit = chain_new();

chain_append(audit, SEV_INFO, str_from("stiva"), str_from("container.create"),
    str_from("{\"id\":\"ctr-abc\",\"image\":\"nginx:1.25\"}"));

chain_append(audit, SEV_INFO, str_from("stiva"), str_from("container.start"),
    str_from("{\"id\":\"ctr-abc\",\"pid\":12345}"));

chain_append(audit, SEV_WARNING, str_from("stiva"), str_from("container.oom"),
    str_from("{\"id\":\"ctr-abc\",\"rss_mb\":512}"));

chain_append(audit, SEV_INFO, str_from("stiva"), str_from("container.stop"),
    str_from("{\"id\":\"ctr-abc\",\"exit_code\":137}"));
```

## Sigil — Trust Decisions

```cyrius
var audit = chain_new();

# Sign and anchor the chain for third-party verification
var sk = signing_key_generate();

chain_append(audit, SEV_INFO, str_from("sigil"), str_from("key.rotate"),
    str_from("{\"old_key\":\"abc...\",\"new_key\":\"def...\"}"));

chain_append(audit, SEV_INFO, str_from("sigil"), str_from("signature.verify"),
    str_from("{\"package\":\"daimon-1.2.0\",\"result\":\"valid\"}"));

# Build integrity proof for external audit
var ip = proof_build_signed(audit, sk);
proof_with_all_inclusions(ip);
var tree = iproof_tree(ip);
var anchor = anchor_new(tree, audit);
proof_with_anchor(ip, anchor);

# Verify proof independently
var vk = verifying_key_from_signing(sk);
var pv = proof_verify_signed(ip, vk);
# pv_is_valid(pv) == 1

# ⚠ That is a proof of a WHOLE log. When the chain has rotated or been trimmed, its first
# entry links to an archived one, and the reader says which (2.15.0):
#   proof_verify_signed_from(ip, vk, last_hash_of_the_archive)
# proof_continues_from(ip) is what the bundle itself says it continues from. Passing that
# back accepts any start: whoever holds the key could have left the oldest entries out.
```

## Ark — Package Operations

```cyrius
var audit = chain_new();

chain_append(audit, SEV_INFO, str_from("ark"), str_from("package.install"),
    str_from("{\"name\":\"nginx\",\"version\":\"1.25.3\",\"hash\":\"a1b2c3...\"}"));

chain_append(audit, SEV_INFO, str_from("ark"), str_from("package.update"),
    str_from("{\"name\":\"nginx\",\"from\":\"1.25.3\",\"to\":\"1.25.4\"}"));

chain_append(audit, SEV_WARNING, str_from("ark"), str_from("package.vulnerability"),
    str_from("{\"name\":\"openssl\",\"cve\":\"CVE-2026-1234\",\"severity\":\"high\"}"));

# Export for compliance audit
var fd = file_open("package-audit.csv", O_WRONLY | O_CREAT | O_TRUNC, 0x1A4);
if (export_csv(chain_entries(audit), fd) != 0) {
    # not all of it was written (2.15.0; it answered 0 whatever happened)
}
file_close(fd);
```

## Streaming Pattern — Cross-Module

```cyrius
var stream = stream_new();

# Each consumer subscribes to its topic hierarchy
var daimon_sub = stream_subscribe(stream, "libro/daimon/#");
var security_sub = stream_subscribe(stream, "libro/aegis/#");
var all_sub = stream_subscribe(stream, "libro/#");

# Any append publishes to matching subscribers
chain_append(audit, SEV_SECURITY, str_from("aegis"), str_from("alert"),
    str_from("{\"type\":\"brute-force\"}"));
var e = vec_get(chain_entries(audit), chain_len(audit) - 1);
stream_publish(stream, e);

# security_sub and all_sub receive it; daimon_sub does not
```

## RFC 3161 Timestamps: `ts_attestation_for_request` (2.12.0)

libro builds the request and checks the response; sending it to a TSA
(HTTP POST, `Content-Type: application/timestamp-query`) is the
consumer's.

```cyrius
var tree = merkle_build(chain_entries(audit));
var req = ts_request_new(merkle_tree_root(tree));    # SHA-256
if (ts_request_generate_nonce(req) == 0) {
    # no random bytes: do not send
}
var der = ts_request_to_der(req);                    # a Str: bytes and length
# ... POST der, read the reply into body / body_len ...

var resp = ts_response_from_der(body, body_len);
var att = ts_attestation_for_request(req, TS_MERKLE_ROOT, resp);
if (att == 0) {
    # not granted, for another hash, or a replay
}

# The TSA's time. ts_attestation_created_at is libro's own clock.
var info = ts_token_info_parse(ts_attestation_token(att));
str_println(ts_token_info_gen_time(info));           # 2026-12-22T05:21:26Z
```

Use `ts_attestation_for_request`, not `ts_attestation_new`, whenever the
request is at hand: only it can check the nonce. Both refuse a response
whose token names another hash.

⚠ **Up to here, anyone could have written the token.** The checks above are
about what it says. Whether a TSA said it is the next section.

### Checking the TSA's signature: `ts_attestation_verify_tsa` (2.13.0, opt-in)

It checks the token's signature, that the signer's certificate is for
timestamping alone, and a path from it to a root certificate you trust.
Libro ships no roots: get the TSA's from the TSA, and pin it.

```cyrius
var v = ts_attestation_verify_tsa(att, merkle_tree_root(tree), root_der, root_len, get_epoch_secs());
if (v != TSA_VALID) {
    # TSA_UNTRUSTED, TSA_BAD_SIGNATURE, TSA_NOT_BOUND, ... (the reason is logged)
}
```

⚠ **`TSA_VALID` is 0**, as `ANCHOR_VALID` is. Compare with it; do not write
`if (v)`.

The last argument is when the certificates must be valid. For a token you just
received, pass the time now. For an archived one whose TSA certificate has
expired since, pass `TSA_AT_TOKEN_TIME`, which judges them at the time in the
token. That trusts that the TSA's key was not stolen after it expired, since a
thief can write any time. Re-stamp long-lived evidence before the certificate
runs out if that matters to you.

The TSA must have sent its certificates, which libro's requests ask for.
Revocation is not checked. RSA, and ECDSA P-256 / P-384 with SHA-256 or
SHA-384, are supported; SHA-1 is refused. Checked against live tokens from
DigiCert, Sectigo, GlobalSign, Certum and Microsoft, 4 to 9 ms each. FreeTSA
(ECDSA over SHA-512) and Apple (SHA-1) answer `TSA_UNSUPPORTED`. A thread that
calls it needs 56 KB of free stack.

**In a consumer's `cyrius.cyml`**, list the module beside the bundle, sigil's
modules for it, and `slice` in the stdlib list:

```toml
[deps]
stdlib = [ "...", "slice" ]

[deps.libro]
git = "https://github.com/MacCracken/libro.git"
tag = "2.15.0"
modules = ["dist/libro.cyr", "src/tsa_verify.cyr"]

[deps.sigil_tsa]
git = "https://github.com/MacCracken/sigil.git"
tag = "3.14.8"           # not 3.14.9 or later: see libro's cyrius.cyml
modules = ["src/sha384.cyr", "src/bignum.cyr", "src/ecdsa_p384.cyr", "src/ec_ct.cyr",
           "src/ecdsa_p256.cyr", "src/x509.cyr", "src/rsa.cyr", "src/cms.cyr"]
```

That needs `[deps.sigil]` with libro's own thin module list, not the full sigil
bundle, which already carries this code. Inside libro it is
`--features tsa -D LIBRO_TSA`.

Without the module, keep the token (`ts_attestation_token`, hex DER) and check it
with `openssl ts -verify -digest <hash> -token_in -in token.der -CAfile tsa-ca.pem`.

## Portable Chain Snapshot — `chain_export` / `chain_import`

```cyrius
var audit = chain_new();
chain_append(audit, SEV_INFO, str_from("daimon"), str_from("boot"),
    str_from("{\"host\":\"node-01\"}"));
chain_append(audit, SEV_WARNING, str_from("daimon"), str_from("quota"),
    str_from("{\"agent\":\"web-01\",\"used_mb\":512}"));

# Round-trip to a JSON Lines snapshot. Line 0 is the chain meta
# (prev_chain_hash + max_capacity); lines 1+ are entries in the
# same shape FileStore emits.
# 0, or -1 with the file that was there untouched: the snapshot is written
# beside it and renamed over it (2.15.0). The path is a file, not a device.
if (chain_export(audit, str_from("audit.jsonl")) != 0) {
    # not written
}

# Reload on a different host, or after a restart.
var restored = chain_import(str_from("audit.jsonl"));

# ⚠ chain_import returns 0 for a file that cannot be read, is empty, has a
# missing or invalid header, or holds a record that does not parse. Check it
# before anything else:
if (restored == 0) {
    # not a libro chain export
}

# It reads; it does not verify. Consumers forwarding snapshots between nodes
# verify before trusting the contents.
var verify_err = chain_verify(restored);
# verify_err == 0 on success; non-zero is an error object.

# Overflow archives (from capacity-capped rotation) are NOT part of
# the snapshot — drive a FileStore or PatraStore directly if you
# need full-history persistence across rotations.
```

## Telling an error from a result (2.8.11+)

libro's pervasive convention is "return the value on success, an error struct
pointer on failure". **Both are non-zero pointers**, so `if (r != 0)` reads a
failure as a success — which for an integrity library is the worst possible
direction. Since 2.8.11 every error object carries a magic word and there is a
predicate for it:

```cyrius
var entries = filestore_load_and_verify(fs);
if (libro_is_error(entries) == 1) {
    # An integrity violation, an unreadable log, or a record that does not
    # parse (LIBRO_ERR_JSON, 2.11.3; error_index names the record). Before
    # 2.8.11 the first two were indistinguishable from success — a DELETED
    # audit log verified clean, because load_all returned an empty vec.
    println(error_msg(entries));
} else {
    # entries is the vec
}
```

Same for `patrastore_load_and_verify` and `entry_new_validated`:

```cyrius
var e = entry_new_validated(SEV_INFO, source, action, details, prev);
if (libro_is_error(e) == 1) {
    # LIBRO_ERR_FIELD_TOO_LONG, or LIBRO_ERR_FIELD_INVALID (2.15.0): no such
    # severity, no source or action, or text that is not UTF-8.
    # error_field_name(e) says which field.
}
```

⚠ **Count-returning APIs are different.** `filestore_verify_streamed`,
`memstore_verify_streamed`, `patrastore_verify_streamed` and `patrastore_each`
return the NUMBER of entries verified or visited on success — and `0` is a
legitimate success for an empty log. Use `libro_is_error(r) == 0`, never
`libro_is_ok(r)`:

```cyrius
var n = filestore_verify_streamed(fs, 8);
if (libro_is_error(n) == 1) {
    # I/O failure, a record that does not parse, or a line of 16 MB
}
else {
    # n entries verified; n may legitimately be 0
}
```

`libro_is_error` is safe to call on any of these. It looks only at addresses an
error object has been handed out at. Through 2.14.0 it judged by size and
crashed on a count of 65,536 or more that was a multiple of 8.

**The writers answer too (2.15.0).** `filestore_append`, `export_jsonl`,
`export_csv` and `chain_export` return 0, or -1 when the disk did not take it;
they answered 0 whatever happened. An entry the log did not take has to leave
the chain, or the next one links to a record nobody has:

```cyrius
var e = chain_append(audit, SEV_INFO, source, action, details);
if (filestore_append(fs, e) != 0) {
    chain_rewind(audit, e);      # and tell someone the log is not being written
}
```

No store takes an entry that `entry_verify` could never accept: a severity outside
the enum, a `hash_algorithm` other than `sha256`, a `prev_hash` that is neither
empty nor a hash. So seed a chain (`chain_set_prev_hash`) with the hash of an entry,
or with nothing. `chain_export` refuses a chain seeded otherwise, and a file that is
read-only.

## Retention Pattern — Compliance

```cyrius
var audit = chain_new();
# ... append entries over time ...

# Apply PCI DSS retention (1 year)
var policy = retention_pci_dss();
var archive = chain_apply_retention(audit, policy);

if (archive != 0) {
    # Export archived entries before discarding
    var fd = file_open("archive.jsonl", O_WRONLY | O_CREAT | O_TRUNC, 0x1A4);
    if (export_jsonl(archive_entries(archive), fd) != 0) {
        # keep the archive: this file is not a copy of it
    }
    file_close(fd);
}
```

## Post-Quantum Signing — ML-DSA-65 (NIST FIPS 204)

libro 2.2.0 adds ML-DSA-65 entry signing alongside Ed25519. The
two algorithms share `sign_entry` / `verify_entry_signature` /
`sign_tree_head` / `verify_tree_head` — dispatch happens via
the `algorithm` field on the signing / verifying key, set at
keygen time.

```cyrius
# Ed25519 (default — pre-2.2 callers unchanged)
var sk_ed = signing_key_generate();
var sig   = sign_entry(sk_ed, entry);     # 64-byte signature
var vk_ed = verifying_key_from_signing(sk_ed);
verify_entry_signature(vk_ed, entry, sig);

# ML-DSA-65 (FIPS 204, 2.2.0+)
var sk_pq = signing_key_generate_mldsa();
var sig   = sign_entry(sk_pq, entry);     # 3309-byte signature
var vk_pq = verifying_key_from_signing(sk_pq);
verify_entry_signature(vk_pq, entry, sig);
```

### Sizing

| Field | Ed25519 | ML-DSA-65 | Ratio |
|-------|---------|-----------|------:|
| Public key (`sk.pub_bytes`) | 32 B | 1952 B | 61× |
| Secret key (`sk.bytes`)     | 64 B | 4032 B | 63× |
| Signature (raw)             | 64 B | 3309 B | 51× |
| Signature (hex in `entry_sig.signature`) | 128 chars | 6618 chars | 51× |

The `signing_key` and `verifying_key` struct *layouts* don't
change — those fields are pointers, and the buffers behind them
just allocate to the right size for the chosen algorithm.

### Performance (sigil 3.14.9 / cyrius 6.7.24, AMD Ryzen 7 5800H)

| Op | Ed25519 | ML-DSA-65 | Notes |
|----|--------:|----------:|-------|
| `sign_entry`         | 0.53 ms | 3.0 ms | ~6× Ed25519 sign for the bench's (key, message) pair; ML-DSA cost varies per pair (below) |
| `verify_entry_signature` | 0.87 ms | 0.99 ms | about even in this build |

(For reference, hybrid Ed25519+ML-DSA-65 on the same host: `sign_entry`
3.5 ms, `verify_entry_signature` 1.9 ms — both keys exercised.)

**ML-DSA-65 sign cost depends on the (key, message) pair.** sigil signs
deterministically (FIPS 204), and the rejection loop runs a number of
attempts set by the pair alone: over 200 random pairs it took 1 to 25
attempts (mean 4.83). The `mldsa65_sign_entry` and
`hybrid_sign_entry` benches sign one pinned pair that takes 5 attempts,
so a given entry can sign well under or well over the 3.0 ms shown.

Figures are the best of five `libro_core` bench rounds measured 2026-12-21
at 2.11.4 on an AMD Ryzen 7 5800H (powersave governor). The 2.11.2 figures
(cyrius 6.7.18, sigil 3.13.15) were two to six times higher; re-measure
with `CYRIUS_DCE=1 cyrius build benches/libro_core.bcyr build/libro_bench_core`
rather than trusting them across a dep bump.

Per-entry signing in the millisecond range is fine for audit
workloads (one entry per kernel-audit / aegis-event / stiva-state-
change). For batch signing of many entries the cost is linear.
Libro's own verify path is one entry at a time. sigil's parallel
`sv_verify_batch` verifies file artifacts against sigil's trust
store, not entry signatures, and is not part of libro's thin sigil
surface — a consumer verifying large chains can parallelize across
entries itself.

### When to use which

- **Ed25519** is the default — smaller signatures, well-understood
  threat model, and the right choice for chains that don't anchor
  long-lived audit trails into a post-quantum world.
- **ML-DSA-65** is the right choice when your audit retention
  window meaningfully overlaps with cryptographically-relevant
  quantum computers — i.e. PCI / SOX / HIPAA workloads with
  multi-year retention, or compliance regimes that explicitly
  flag PQ readiness (NIST CNSA 2.0, federal post-quantum mandates).
- **Hybrid (Ed25519 + ML-DSA-65)** shipped in 2.3.0 (next section).
  It produces both signatures per entry, lets verifiers accept the
  policy-required subset, and is the migration path for chains
  that need to outlive a single algorithm's threat horizon.

### Algorithm dispatch

`verify_entry_signature(vk, e, es)` dispatches on `vk.algorithm`,
not on the signature's claimed algorithm. This is intentional:
the verifying key is the trust anchor, and an attacker who could
swap the algorithm string in `entry_sig` shouldn't be able to
trick the verifier into accepting a signature under a primitive
the consumer didn't authorize.

A signature produced under algorithm A and verified against a vk
configured for algorithm B is rejected: B's primitive will fail
to decode the bytes (different layout) or fail to verify (wrong
math). The `test_signing_cross_alg_rejected` battery in
`src/main.cyr` pins this.

## Hybrid Signing — Ed25519 + ML-DSA-65 (2.3.0)

libro 2.3.0 adds hybrid signing as the migration path for chains
that need to outlive a single algorithm's threat horizon. A hybrid
signing key carries *both* an Ed25519 keypair and an ML-DSA-65
keypair (independent seeds, no shared entropy). Each sign call
produces both signatures; verify requires *both* to validate
(AND-mode, matching sigil's `sigil_verify_hybrid` contract).

```cyrius
# Hybrid keygen — two independent 32-byte seeds, two keypairs.
var sk = signing_key_generate_hybrid();

# sign_entry produces an entry_sig carrying both signatures.
var sig = sign_entry(sk, entry);
# sig.signature       = Ed25519 hex   (128 chars)
# sig.signature_2     = ML-DSA-65 hex (6618 chars)
# sig.verifying_key   = Ed25519 pk hex
# sig.verifying_key_2 = ML-DSA-65 pk hex
# sig.algorithm       = "Hybrid(Ed25519+ML-DSA-65)"

# Verify dispatches on vk.algorithm == SIG_ALG_HYBRID and gates
# both primitives — Ed25519 verify AND ML-DSA-65 verify must pass.
var vk = verifying_key_from_signing(sk);
verify_entry_signature(vk, entry, sig);
```

### Why hybrid

A hybrid signature is a single audit-chain assertion under two
distinct cryptographic assumptions. If either algorithm is broken
in the future — Ed25519 by some discrete-log advance, ML-DSA-65
by a lattice-cryptanalysis breakthrough — the *other* still
witnesses the entry's authenticity. For audit chains with
multi-year retention windows, hybrid is the conservative choice
during the transition era.

The cost is roughly additive — both primitives run on every sign
and every verify. libro's `libro_core` bench averages, measured
2026-10-28 at 2.11.2 on an AMD Ryzen 7 5800H (powersave governor),
one run each; the ML-DSA-65 and hybrid sign rows sign the same
pinned 5-attempt pair, so they vary per (key, message) as described
under "Performance" above:

| Op | Ed25519 | ML-DSA-65 | Hybrid |
|----|--------:|----------:|-------:|
| `sign_entry`             | 1.8 ms | 5.7 ms | 7.5 ms |
| `verify_entry_signature` | 5.5 ms | 2.2 ms | 7.5 ms |

Per-entry sign + verify in the millisecond range stays well
within the per-event budget for kernel-audit / aegis / stiva
workloads.

### Migration story — Ed25519 → Hybrid → ML-DSA-65

A consumer worried about post-quantum threats but not ready to
abandon Ed25519 today follows this rotation:

1. **2.x today** — chain begins Ed25519-only. Consumers verify
   with Ed25519 vks. Existing code path.
2. **Rotate to hybrid** — at a chain boundary (e.g., a chain
   rotation under retention policy, or a fresh log file), switch
   to `signing_key_generate_hybrid()`. New entries carry both
   signatures; verifiers either upgrade to a hybrid vk (validates
   both) or keep using their Ed25519-only vk (validates the
   Ed25519 portion only — see "Backwards-compatible verify"
   below).
3. **Eventually rotate to ML-DSA-65 only** — once the consumer's
   threat model considers Ed25519 retired (a multi-year horizon),
   another chain boundary moves to `signing_key_generate_mldsa()`.
   Hybrid entries from step 2 remain valid under their hybrid vks
   indefinitely.

### Backwards-compatible verify

A hybrid `entry_sig` is structurally a superset of an Ed25519
`entry_sig`: slot-1 carries the same Ed25519 hex sig + pk a
pre-2.3 verifier expected. A consumer who has *not* upgraded to
a hybrid vk can still verify the Ed25519 portion of a hybrid
signature with the signer's Ed25519 public key:

```cyrius
# The key you were given for this signer: 64 hex characters, from your own
# configuration. 0 when it is not a key.
var vk_ed = verifying_key_from_hex(trusted_ed25519_hex, SIG_ALG_ED25519);
# vk_ed.algorithm == SIG_ALG_ED25519 → verify dispatches to ed25519_verify.
verify_entry_signature(vk_ed, entry, sig);
```

⚠ **Never build the key from the signature** (`entry_sig_verifying_key(sig)`), as
this guide showed until 2.15.0. Whoever forges a signature writes the key that
goes with it, so that check accepts every forgery.

This is the explicit single-algorithm fallback — useful while a
fleet rolls out the hybrid-aware verifier. It loses the PQ
guarantee for that consumer; the chain itself still has the
ML-DSA-65 signatures recorded for any verifier who *does* upgrade.

### Tree-head signature shape

`sign_tree_head` returns a single `Str` for backward compatibility
with pre-2.3 callers (proof.cyr's `iproof.tree_head.signature`
field is one Str, not two). For hybrid mode the two hex sigs are
concatenated with a `|` delimiter:

```
ed25519_hex_sig | mldsa65_hex_sig
```

`verify_tree_head` finds the pipe, splits, and dispatches
`sigil_verify_hybrid`. The pipe character is unambiguous because
hex digits never include `|`. Length: 128 + 1 + 6618 = 6747 chars.

## PatraStore — performance tier (2.4.0)

libro 2.4.0 wires patra 1.7–1.9's perf surface (prepared statements,
group commit, STR-keyed btree indexes) into the PatraStore API
without changing the existing call shape. Existing consumers see no
behaviour change; opt-in knobs unlock real-disk speedups on bulk
write and indexed read paths.

### Bulk append with batched fsync

```cyrius
# Replaces N individual patrastore_append calls in a loop:
var ok = patrastore_append_batch(ps, entries_vec);
# The fn internally toggles patra to SYNC_BATCH mode for the loop and
# flushes + restores the caller's prior sync mode before returning.
if (ok < 0) {
    # written, but the sync failed: they may not survive a crash
}
elif (ok < vec_len(entries_vec)) {
    # Entry `ok` was refused (a field over 255 bytes, a full disk) and nothing
    # after it was written. Take it and those after it off the chain, newest
    # first, and what is stored and the chain agree again.
    var i = vec_len(entries_vec);
    while (i > ok) {
        i -= 1;
        if (chain_rewind(chain, vec_get(entries_vec, i)) == 0) {
            # The chain has rotated since: that entry is in an archive, and this
            # chain cannot be put back. Go on with a new one.
        }
    }
}
```

⚠ Through 2.14.0 the batch went on past a refused entry. The ones after it then
linked to a row that was not there, and the store never verified again.

Patra's `SYNC_BATCH` mode amortizes fdatasync across multiple
mutating writes — auto-flushes every 64 writes (the `PATRA_BATCH_FLUSH_N`
threshold), on `patra_flush`, on `patra_close`, or on switch back to
`SYNC_FULL`. Documented speedup on real-disk btrfs/nvme is ~64×
(per the patra 1.8.0 changelog: 19.5 ms/insert SYNC_FULL → 306 µs/insert
SYNC_BATCH amortized for 500-insert bulk loops).

**Durability contract**: a `patrastore_append_batch` that returns the
length of the vec has synced every entry. If you hold `SYNC_BATCH` open
yourself, `patrastore_flush` or `patrastore_close` is what syncs the last
of them, up to 63: check that it returns `PATRA_OK`. `patrastore_close`
always answered 0 through 2.14.0.

**Tmpfs caveat**: on `/tmp` (tmpfs) fdatasync is a no-op and the
SYNC_FULL vs SYNC_BATCH delta vanishes. libro's bench rows
(`patra_append_50_full` / `patra_append_50_batch` in
`libro_bench_io`) run on `/tmp` and show well under 1% delta
(3.389 ms vs 3.375 ms per 50 appends, measured 2026-10-28 at 2.11.2
on an AMD Ryzen 7 5800H, one run) — that's bookkeeping overhead,
not the real-disk win. To measure the real win, point a bench at a
btrfs/nvme path.

### Consumer-driven sync-mode control

For workloads that bulk-import across multiple `patrastore_append_batch`
calls (e.g. a full-chain replay from an archive), the consumer can
hold the BATCH window open across calls:

```cyrius
patrastore_set_sync_mode(ps, PATRA_SYNC_BATCH);
patrastore_append_batch(ps, batch_1);    # preserves caller's BATCH
patrastore_append_batch(ps, batch_2);    # still in BATCH
patrastore_flush(ps);                    # one fdatasync for both
patrastore_set_sync_mode(ps, PATRA_SYNC_FULL);
```

`patrastore_append_batch` checks the caller's sync mode at entry and
restores it before returning, so it composes cleanly with this
pattern.

### Indexed by-source queries

By default PatraStore has no secondary indexes — every
`patrastore_by_source` call scans the table. For consumers that
filter by source frequently and have many entries, opt in to a
STR-keyed btree index:

```cyrius
# patra_init() must already have run; until it has,
# patrastore_open refuses and returns 0.
var ps = patrastore_open(path);
patrastore_create_source_index(ps);  # one-time setup; idempotent
# Subsequent by_source calls take the O(log N) btree path.
var kernel_rows = patrastore_by_source(ps, str_from("kernel"));
```

**Trade-off**: the index makes every subsequent
`patrastore_append` slower — every insert must also update the
btree page. Patra's published numbers (1.7.1 changelog) show ~21%
speedup on STR-equality SELECT at 500 entries; the per-insert
overhead is in the single-digit-µs range on real disk.

Heuristic for whether to opt in:

- Query-heavy + selective (`vec_len(by_source(...)) << total`): yes.
- Write-heavy + rare source filters: no — the index slows the
  write hot path without payoff.
- Mixed: bench both with your actual workload shape before deciding.

### Statements and threads (transparent)

`patrastore_append` and `patrastore_by_source` prepare, bind and
finalize a patra statement on every call. Each value passes as a
pointer and length and is never reparsed as SQL, so a `'` or any
other metacharacter in a field round-trips verbatim with no escaping
(the append path since 2.8.1, `by_source` since 2.8.11).

`patrastore_load_all` and `patrastore_len` parse their constant SQL
on the calling thread on every call; the store caches no statement.
patra's SQL parse scratch is per-thread, so a statement prepared on
one thread and run on another crashes the process — which is what
the cached SELECT / COUNT of 2.4.0–2.8.8 did when a consumer read the
store from a worker thread (fixed in 2.8.9). The parse cost is small
next to the full-table read behind both. No API change either way.

**One handle may be shared by threads (2.15.0).** Each call holds the store's own
lock while patra works. Until then a thread that read while another appended lost
entries, and sometimes the file: patra takes no lock for a read on a handle that
another thread writes. Two things are still yours:

- **The chain.** libro takes no lock for it, and an entry has to reach the store in
  the order the chain made it. Append to both under one lock of your own.
- **A transaction is the handle's, not the thread's.** What another thread appends
  between `patrastore_begin` and `patrastore_rollback` is undone with the rest, though
  its append answered `PATRA_OK`. Give a thread that needs a transaction of its own
  its own `patrastore_open`.

## A request arena: `chain_append_a`, `chain_rewind` and the streamed read (2.11.4)

A server that gives each request an arena can keep audit appends out of the
global heap, which never frees. On a **streaming** chain, `chain_append_a`
builds the entry, its timestamp, its hash and a copy of its prev hash in one
block from the arena, and the chain keeps its own copy of the head:

```cyrius
# At open: a streaming chain, its head seeded from the stored trail.
var chain = chain_new_streaming();

# Per request, under the caller's own lock (libro takes none):
var e = chain_append_a(req_arena, chain, SEV_INFO, source, action, details);
if (e == 0) {
    # the arena refused the block; the chain is unchanged
}
var rc = patrastore_append(store, e);       # allocates nothing
if (rc != PATRA_OK && patrastore_has(store, e) == 0) {
    # The store did not take e: put the head back on its predecessor, so
    # the next entry links to the last stored one. Not
    # chain_set_prev_hash(chain, entry_prev_hash(e)): that Str is in the
    # arena, and the chain would link to it after the reset.
    chain_rewind(chain, e);
}
# ... copy what must outlive the request, then reset the arena.
reset_via(req_arena);
```

⚠ **Ask `patrastore_has` before the rewind (2.15.0).** `PATRA_ERR_IO` does not say
that the entry is not stored: when the row is written and the sync after it fails,
that is the answer, and the row is there. A chain rewound past it forks. The next
entry links around the stored one, and the store never verifies again.
`patrastore_has(s, e)` is 1, 0, or -1 when the store cannot be read; it reads every
row, which only a failed append costs. This
guide rewound on any code until 2.15.0: check code that was written from it.

`source`, `action` and `details` stay the caller's, as with `chain_append`. On a
retaining chain `chain_append_a` builds on the global heap, because the chain
keeps the entry. ⚠ Do not `entry_free` an entry from a streaming
`chain_append_a`: it is arena memory, not a freelist block. A writer that used
`chain_append` + `entry_free` drops the free when it moves over.

To verify the store at open without loading it, walk it one entry at a time.
`patrastore_verify_streamed(s)` checks what `patrastore_load_and_verify` checks
and fails at the same index; `patrastore_each` hands each entry to a function of
yours, for a verdict that records every break instead of the first:

```cyrius
fn on_entry(ctx, e, i) {
    # e is a scratch entry, valid only during this call: copy what you keep.
    if (entry_verify(e) == 0) { note_break(i); }
    return 0;                     # non-zero stops the walk
}
var n = patrastore_each(store, &on_entry, my_ctx);
if (libro_is_error(n) == 1) {
    # the store could not be read
}
```

Neither keeps anything once it returns. At 100,000 entries a load-and-verify
keeps 42.9 MB on the global heap; the streamed verify keeps none, in the same
time. ⚠ While they run, both hold patra's result set, 2,560 bytes a row, because
the read is one `SELECT` of the whole table. With the order index (below) they
hold 256 rows at a time: verifying 20,000 entries peaks at 13 MB of process
memory, where it was 51.

### Reading entries into an arena (2.14.0)

`patrastore_load_all`, `patrastore_query` and `patrastore_by_source` put every
entry they return on the global heap. Three reads take an allocator instead, and
the vec and the entries all go back when you reset it:

```cyrius
# The newest 50 entries, oldest of them first.
var end = patrastore_end(ps);
if (end < 0) {
    # The store could not be read. (patrastore_len answers 0 then.)
    return 1;
}
var page = patrastore_load_page_a(request_arena, ps, end - 50, 50);
if (libro_is_error(page) == 1) {
    # The store could not be read, or the arena is too small.
    return 1;
}
# ... write the page out, then:
reset_via(request_arena);
```

- `patrastore_load_page_a(a, s, offset, limit)`: entries by position, from 0 in
  append order. A negative offset is 0, so the code above also works on a store
  with fewer than 50.
- `patrastore_query_a(a, s, filter)`: the entries that match; a filter of 0
  matches all of them.
- `patrastore_by_source_a(a, s, source)`: through the source index, if you made
  one.

An entry takes about 410 bytes of arena with short strings, more with longer ones. ⚠ Do
not `entry_free` these entries; reset the arena. `entry_clone_a(a, e)` copies one
entry the same way, to keep one that `patrastore_each` showed you.

⚠ **Without the order index, a page near the end costs as much as the whole
table**: the read asks for the first `offset + limit` rows and copies out the last
of them. In a store of 20,000 entries the oldest 50 take 0.13 ms and the newest 50
take 56 ms, with 2,560 bytes of patra's memory for each row it passed, freed before
the call returns.

### The order index: `patrastore_create_order_index` (2.15.0, opt-in)

Gives each entry its number in the store, 1, 2, 3, with an index on it, so that a
page, the newest entry and a walk are found by number:

```cyrius
var ps = patrastore_open(path);
var rc = patrastore_create_order_index(ps);     # at every open: cheap once it is there
if (rc != PATRA_OK) {
    # the store is as it was, and works as before
}
```

| | without | with |
|---|---:|---:|
| the newest 50 of 20,000 | 56 ms | 0.17 ms |
| `patrastore_end` | 22 ms | 0.02 ms |
| `patrastore_verify_streamed`, 20,000 | 74 ms, 51 MB peak | 124 ms, 13 MB peak |
| one append, without a sync | 22 µs | 35 µs |

So: worth it for a store whose newest page is shown, or whose size worries you, and a
cost for one that is only written and verified.

- **On a store that holds entries, it rewrites the table**, in one transaction: 20,000
  entries take about a second, 2,560 bytes of memory each, and as much room in the
  file again, which later appends use. Other threads and processes wait. A crash or a
  full disk leaves the old table: killed at 260 points of the rewrite, every store came
  back whole, with the index or without it, and so did five on disks that were too small.
- **It is one way.** A libro before 2.15.0 can read the store and not append to it, and
  one before 2.11.4 cannot open it. Move every process that writes the store first.
- **Make the source index after it**, not before: the rewrite does not carry it over.
- `patrastore_end(s)` is where the next entry goes, and -1 when the store cannot be
  read. It reads one entry; `patrastore_len` reads every row.
- ⚠ **The numbers are not evidence.** No hash covers them. A walk checks them against
  the rows and never leaves one out unsaid, but edited numbers can put the wrong
  entries on a page, and one edited to the largest there is ends the numbering: each
  append then answers `PATRA_ERR_FULL`. What proves the order is the chain:
  `patrastore_verify_streamed`.

## Hardening — Landlock sandbox for PatraStore

PatraStore opens `.patra` files at consumer-supplied paths. A
defense-in-depth measure for daemon-style deployments is to apply
a Linux Landlock policy that restricts the libro process to only
the audit-data directory tree, eliminating arbitrary file-read /
file-traversal as a post-compromise primitive.

Cyrius 5.7.35+ ships `lib/security.cyr` with the Landlock enums
and `lib/syscalls_<arch>_linux.cyr` with the three syscall
wrappers. This is consumer-side glue — libro itself stays
unopinionated about sandbox policy, since the right deny-list
depends on the consumer's deployment shape.

```cyrius
include "lib/security.cyr"
include "lib/syscalls.cyr"

# What the audit directory allows, and nowhere else does. REMOVE_FILE is for
# chain_export, which renames its snapshot into place.
var rights = LANDLOCK_ACCESS_FS_WRITE_FILE
  | LANDLOCK_ACCESS_FS_READ_FILE
  | LANDLOCK_ACCESS_FS_READ_DIR
  | LANDLOCK_ACCESS_FS_MAKE_REG
  | LANDLOCK_ACCESS_FS_REMOVE_FILE;
var attr[8];
store64(&attr, rights);
var ruleset_fd = sys_landlock_create_ruleset(&attr, 8, 0);
if (ruleset_fd < 0) {
    # kernel < 5.13 or syscall blocked
}

# Allow them beneath /var/lib/audit/ alone.
var dir_fd = sys_open("/var/lib/audit", O_RDONLY | O_DIRECTORY | O_CLOEXEC, 0);
var rule_attr[16];
store64(&rule_attr, rights);
store64(&rule_attr + 8, dir_fd);
sys_landlock_add_rule(ruleset_fd, LANDLOCK_RULE_PATH_BENEATH, &rule_attr, 0);
sys_close(dir_fd);

# Apply. The calling thread (and any clone()'d children) can no longer touch
# files outside /var/lib/audit, and this cannot be relaxed. ⚠ The kernel refuses
# it (-1) to a process without privileges that has not first given up gaining
# any (PR_SET_NO_NEW_PRIVS, 38). Check the answer: refused means no sandbox.
sys_prctl(38, 1, 0, 0, 0);
if (sys_landlock_restrict_self(ruleset_fd, 0) != 0) {
    # not sandboxed
}
sys_close(ruleset_fd);

# After this point, patrastore_open(...) inside /var/lib/audit/ works.
# patrastore_open(...) anywhere else fails with EACCES, and so does
# any incidental dlopen / config-file read attempt by transitively
# linked code.
```

Notes:

- Landlock restricts only the calling thread + descendants. Don't
  apply it before forking off helper processes that need broader
  access.
- The ruleset is monotonic — once applied, it cannot be widened.
  Apply it once at process start, after `patra_init()` (patra's, run
  by the caller before the first `patrastore_open`) has done any
  setup that needs unsandboxed fs access.
- Kernel 5.13+ required (`sys_landlock_create_ruleset` returns
  `-ENOSYS` on older kernels). Detect at runtime and degrade to
  unsandboxed operation if the consumer's deployment matrix
  spans older kernels.
- Pairs naturally with `getrandom` for entropy (already used by
  libro 2.1.1's `signing_key_generate` and
  `ts_request_generate_nonce`) — both work inside a sandboxed
  process where `/dev/urandom` might be denied by the ruleset.
