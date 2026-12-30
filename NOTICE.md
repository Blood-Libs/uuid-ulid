# Third-Party Notices and Attribution

This package (`uuid_ulid`) is an independent, clean-room implementation of RFC 9562 UUIDs
(versions 1, 3, 4, 5, 6, 7, 8, nil, and max), ULIDs (Crockford Base32), KSUIDs (Segment Base62),
64-bit Snowflake IDs, NanoID, and deterministic PRNGs (`SplitMix64` and `Xoroshiro128++`) written
in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero I/O, zero external dependencies,
compatible with native targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream References Studied

### 1. `uuid-rs/uuid`
- **Repository:** <https://github.com/uuid-rs/uuid>
- **Commit studied:** `44ed7c2a5ad6cb5535bdb681fb9f2c4a6f452e53`
- **Original License:** Dual-licensed under Apache-2.0 OR MIT
- **Original Copyright:**
  - Copyright (c) 2013-2014 The Rust Project Developers
  - Copyright (c) 2018 The Uuid Project Developers (Ashley Mannix, Christopher Armstrong, Dylan DPC, Hunar Roop Kahlon)

RFC 9562 version layouts, Gregorian 100ns timestamp encoding/decoding, Microsoft mixed-endian GUID
field conversions, standard namespace constants, parser edge cases, and v1/v3/v5/v6/v7/v8 test
vectors were studied from `uuid-rs/uuid` and re-implemented idiomatically in pure Blood.

### 2. `dylanhart/ulid-rs`
- **Repository:** <https://github.com/dylanhart/ulid-rs>
- **Commit studied:** `6018cb8d158a74092d386b529a1402ef0ae919e5`
- **Original License:** MIT
- **Original Copyright:** Copyright (c) 2017 Dylan Hart

Crockford Base32 encoding tables, 80-bit monotonic random increment and overflow saturation rules,
UUID conversion semantics, and ULID test vectors were studied from `dylanhart/ulid-rs` and
re-implemented idiomatically in pure Blood.

## Specifications & Algorithms Implemented Clean-Room

- **RFC 9562** — Universally Unique IDentifiers (UUIDs), including Appendix A & B conformance vectors.
- **ULID Specification** (<https://github.com/ulid/spec>) and **Douglas Crockford Base32** encoding/decoding.
- **Segment KSUID Specification** (<https://github.com/segmentio/ksuid>) — 160-bit epoch-adjusted Base62 identifiers.
- **Twitter & Discord Snowflake** — 64-bit time-ordered distributed identifiers with configurable epochs and bit layouts.
- **NanoID** — unbiased power-of-two bitmask rejection sampling over arbitrary alphabets.
- **SplitMix64 & Xoroshiro128++** — public-domain algorithms by David Blackman and Sebastiano Vigna.
