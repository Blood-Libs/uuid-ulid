# Changelog

All notable changes to `uuid_ulid` are documented in this file.

## [0.2.0] - 2026-12-30

### Performance
- **Zero-allocation streaming MD5 for `Uuid.v3` (`md5_fast.blood`):** Eliminated temporary `Vec<u8>` heap allocations for names longer than 48 bytes (from 2,000 heap allocations per benchmark call down to **0**), pre-loaded all 16 block words once per 64-byte block, and assembled `(hi, lo)` directly from chaining words with SIMD/word-widened copies (`copy_bytes_fast`).
- **One-shot batched SHA-1 fast path for `Uuid.v5`:** Names up to 112 bytes now feed a single stack buffer directly to `std.crypto.sha1_into`, batching 2-block messages into a single SHA-NI / 2-block SIMD compression call while preserving zero-alloc streaming `std.crypto.Sha1` for arbitrarily long names.
- **SIMD `u8x32` / `u8x16` UUID parsing & formatting (`uuid.blood`):** Replaced per-nibble loops in `parse_hyphenated_bytes`, `parse_simple_bytes`, and `write_hyphenated_at` with branchless 32-lane SIMD hex validation/packing and 16-lane SIMD swizzle formatting + single-word `has_urn_prefix`; added 512-byte `HEX_ENCODE_PAIR_{LOWER,UPPER}` wide-store formatting for `write_simple_bytes`, direct `[u8; 16]` emission in `to_bytes`, and bulk UTF-8 append in `push_ascii_bytes`.
- **Unrolled direct-const ULID codec (`ulid.blood`):** Eliminated the 256-byte `CROCKFORD_DECODE` stack copy on every `Ulid.parse_ascii`/`from_str`/`from_str_strict` call, unrolled all 26 lookups with a single combined validation + overflow branch, added `@overflow(wrap)` fast paths to `try_increment`/`increment`, 4 wide stores in `write_bytes`, and zero-copy direct array emission in `encode_bytes` and `to_bytes`.
- **100% proved hot-path bounds checks:** Eliminated remaining checked bounds/overflow traps in hot paths (`253 proved, 0 checked` via `blood profile --prove`).

### Verification
- Expanded `@budget(max_heap_allocs: 0)` proofs across `Uuid.parse_ascii` (hyphenated, simple, braced, URN), `write_*_bytes`, `v7`/`v7_from_bytes`, `v3` (short, medium, and 260B long), `v5` (short, medium, and 260B long), `Ulid.parse_ascii`, `from_str_strict`, `from_parts`, `write_bytes`, `encode_bytes`, `increment`, and `try_increment`.
- Added exhaustive 18-length block-boundary differential tests verifying `Uuid.v3` and `Uuid.v5` against `std.crypto.md5` and `std.crypto.sha1`.

### Compatibility
- 100% backward-compatible public API (`v0.1.0` -> `v0.2.0`), `caps: []`, `0 unsafe`, `0` external dependencies, native + BIR VM + freestanding `wasm32-unknown-unknown`.

## [0.1.0] - 2026-12-30

- Initial pure-Blood release covering RFC 9562 UUID (v1–v8, nil, max), ULID, KSUID, Snowflake, NanoID, and deterministic PRNGs (`SplitMix64`, `Xoroshiro128++`).
