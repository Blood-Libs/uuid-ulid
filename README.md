# uuid_ulid

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/uuid-ulid/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/uuid-ulid/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/uuid-ulid@v0.2.0 --name uuid_ulid`
> **Docs & Benchmarks:** [blood-libs.github.io/uuid-ulid/](https://blood-libs.github.io/uuid-ulid/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Data, Formats & Docs

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.734 ms | 1.038 ms | **Blood 1.41× faster** |
| WASM32 `Oz` gz | 9.5 KiB | 12.7 KiB | -25% |
| Native ELF / RSS | 169.5 KiB / 2376 KiB | 312.4 KiB / 2440 KiB | -46% ELF |
| LLVM Tests | 36/36 passed (1.85s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood `v0.0.26` modern identifier toolkit covering **RFC 9562 UUID (v1–v8, nil, max)**, **ULID (Crockford Base32)**, **KSUID (Segment Base62)**, **64-bit Snowflake (Twitter, Discord, custom)**, **NanoID (unbiased rejection sampling)**, and deterministic **PRNGs (`SplitMix64`, `Xoroshiro128++`)**.

- **`caps: []` and `0 unsafe`** — 100% pure, zero host capabilities, zero OS/JS syscalls, zero external dependencies.
- **Freestanding `wasm32-unknown-unknown` first** — unlike Rust `uuid` / `ulid`, which fail on freestanding WASM without `getrandom`/`js` feature flags, every constructor accepts explicit caller-supplied timestamps and entropy bytes (plus deterministic `caps: []` generators for tests and simulations).
- **Compact `@derive(Copy)` value types** — `Uuid` and `Ulid` pack into `(hi: u64, lo: u64)` big-endian order so derived `std.Ord` matches both binary byte order and canonical string sort order; `Ksuid` packs into `(ts: u32, payload_hi: u64, payload_lo: u64)`; `Snowflake` wraps a single `u64`.
- **Zero-allocation hot paths** — 256-byte O(1) decode lookup tables (hex, Crockford Base32, Base62), stack-array encoders (`[u8; 36]`, `[u8; 26]`, `[u8; 27]`), direct `std.text.Builder` writers, and verified `@budget(max_heap_allocs: 0)` tests.

## Installation

```sh
blood pkg add github:Blood-Libs/uuid-ulid@v0.2.0 --name uuid_ulid
```

## Quick Start

### RFC 9562 UUID (v1, v3, v4, v5, v6, v7, v8)

```blood
// Name-based UUIDs (MD5 v3, SHA-1 v5, SHA-256 v8) — zero heap allocations for v5/v8 and <=48B v3
let dns_v3: uuid_ulid.Uuid = uuid_ulid.Uuid.v3_str(uuid_ulid.NAMESPACE_DNS, "www.example.com")
assert dns_v3.to_hyphenated() == "5df41881-3aed-3515-88a7-2f4a814cf09e"

let dns_v5: uuid_ulid.Uuid = uuid_ulid.Uuid.v5_str(uuid_ulid.NAMESPACE_DNS, "www.example.com")
assert dns_v5.to_hyphenated() == "2ed6657d-e927-568b-95e1-2665a8aea6a2"

// Time-ordered UUIDv7 (RFC 9562 §5.7) with explicit timestamp + entropy (caps: [])
let v7: uuid_ulid.Uuid = uuid_ulid.Uuid.v7(1_645_557_742_000u64, 0x0cc3u16, 0x18c4_dc0c_0c07_398fu64)
assert v7.to_hyphenated() == "017f22e2-79b0-7cc3-98c4-dc0c0c07398f"
assert v7.timestamp_ms() == .Some(1_645_557_742_000u64)

// Parse any standard format (hyphenated, simple, braced, URN, case-insensitive)
let parsed: uuid_ulid.Uuid = uuid_ulid.Uuid.parse("URN:UUID:017F22E2-79B0-7CC3-98C4-DC0C0C07398F")?
assert parsed == v7

// Microsoft mixed-endian GUID roundtrip
let guid_bytes: [u8; 16] = parsed.to_bytes_le()
assert uuid_ulid.Uuid.from_bytes_le(guid_bytes) == parsed

// Zero-intermediate-alloc formatting into std.text.Builder or [u8; 36]
let b: std.text.Builder = std.text.Builder.with_capacity(64u64)
parsed.write_hyphenated(mut b)
let stack_ascii: [u8; 36] = parsed.encode_hyphenated()
```

### ULID (128-bit Sortable Crockford Base32)

```blood
let u: uuid_ulid.Ulid = uuid_ulid.Ulid.from_str("01ARYZ6S41TSV4RRFFQ69G5FAV")?
assert u.timestamp_ms() == 1_469_918_176_385u64
assert u.to_str() == "01ARYZ6S41TSV4RRFFQ69G5FAV"

// Monotonic increment within the same millisecond (fails UlidOverflow if 80 random bits saturate)
let next_u: uuid_ulid.Ulid = u.increment()?
assert u < next_u && u.to_str() < next_u.to_str()

// Lossless 128-bit UUID interop
let as_uuid: uuid_ulid.Uuid = u.to_uuid()
assert uuid_ulid.Ulid.from_uuid(as_uuid) == u

// Deterministic monotonic batch generator (caps: [])
let gen: uuid_ulid.UlidGenerator = uuid_ulid.UlidGenerator.seeded(42u64)
let batch: Vec<uuid_ulid.Ulid> = gen.next_batch(1_700_000_000_000u64, 16u64)?
```

### KSUID (20-byte / 27-char Base62)

```blood
let k: uuid_ulid.Ksuid = uuid_ulid.Ksuid.from_str("0ujtsYcgvSTl8PAuAdqWYSMnLOv")?
assert k.timestamp() == 1_507_608_047u64
assert k.to_str() == "0ujtsYcgvSTl8PAuAdqWYSMnLOv"

let built: uuid_ulid.Ksuid = uuid_ulid.Ksuid.from_parts(1_507_608_047u64, k.payload())?
assert built == k
```

### Snowflake (Twitter, Discord, Custom Epochs)

```blood
let gen: uuid_ulid.SnowflakeGenerator = uuid_ulid.SnowflakeGenerator.twitter(42u64)?
let id1: uuid_ulid.Snowflake = gen.generate(1_700_000_000_000u64)?
let id2: uuid_ulid.Snowflake = gen.generate(1_700_000_000_000u64)?
assert id1 < id2
assert gen.extract_timestamp_ms(id1) == 1_700_000_000_000u64
assert gen.extract_worker_id(id1) == 42u64
assert gen.extract_sequence(id2) == 1u64
```

### NanoID & Deterministic PRNGs

```blood
// Unbiased bitmask rejection sampling from caller-supplied bytes (caps: [])
let id: str = uuid_ulid.nanoid_from_bytes(uuid_ulid.NANOID_ALPHABET_URL_SAFE, 4u64, [0u8, 1u8, 63u8, 64u8])?
assert id == "_-Z_"

// Seeded Xoroshiro128++ NanoID generator
let ng: uuid_ulid.NanoIdGenerator = uuid_ulid.NanoIdGenerator.seeded(777u64)
let token: str = ng.next() // 21-char URL-safe NanoID
```

## Architecture

| File | Responsibility |
|---|---|
| `error.blood` | `ParseError`, `UlidOverflow`, `ClockError`, `NanoIdError`, and `.format()` diagnostics |
| `lut.blood` | 256-byte O(1) decode LUTs (hex, Crockford Base32 normal/strict, Base62) & big-endian word helpers |
| `prng.blood` | `SplitMix64` and `Xoroshiro128` (`Xoroshiro128++` with `jump()`, `fill_bytes`, zero-state guard) |
| `uuid.blood` | RFC 9562 `Uuid` (v1–v8, nil/max, namespaces, GUID LE, zero-alloc LUT parse/format, `UuidGenerator`) |
| `ulid.blood` | 128-bit `Ulid` (Crockford Base32 encode/decode, `increment`, UUID interop, `UlidGenerator`) |
| `ksuid.blood` | 160-bit `Ksuid` (Segment epoch, chunked radix-`62^5` Base62 codec with overflow check, `KsuidGenerator`) |
| `snowflake.blood` | 64-bit `Snowflake`, `SnowflakeConfig` (Twitter/Discord/custom), monotonic `SnowflakeGenerator` |
| `nanoid.blood` | Rejection-sampled `nanoid_from_bytes`, standard alphabets, Unicode support, `NanoIdGenerator` |

## Parity Matrix vs Upstream Rust Crates

| Feature | `uuid-rs/uuid` / `dylanhart/ulid-rs` | `Blood-Libs/uuid-ulid` | Notes |
|---|---|---|---|
| Freestanding `wasm32-unknown-unknown` | Requires `js` / `getrandom` config | Native out of the box (`caps: []`) | Zero host syscalls or JS glue required |
| RFC 9562 UUID v1, v3, v4, v5, v6, v7, v8, nil, max | Yes (behind Cargo features) | Yes (all included) | Verified against RFC 9562 Appendix A & B vectors |
| Standard namespaces (DNS, URL, OID, X500) | Yes | Yes | Plus `v3_str`, `v5_str`, `v8_sha256` |
| UUID parsing (hyphenated, simple, braced, URN) | Yes | Yes | Zero-alloc 256-byte LUT + strict format parsers |
| UUID formatting (lower/upper × 4 forms + Builder/array) | Yes | Yes | Single-buffer `std.text.Builder` + `[u8; N]` stack encoders |
| Microsoft mixed-endian GUID (`from_bytes_le`/`to_bytes_le`) | Yes | Yes | Plus `from_fields_le` / `to_fields_le` |
| UUID v1 <-> v6 reordering & monotonic v7 | Partial | Yes | `v1_to_v6`, `v6_to_v1`, `next_v7`, `UuidGenerator` |
| ULID Crockford Base32 + `I`/`L`/`O` decoding + overflow check | Strict only in `ulid-rs` | Both (`from_str` & `from_str_strict`) | First-char `<= '7'` overflow check in both modes |
| ULID monotonic increment & lossless UUID interop | Yes | Yes | Explicit `UlidOverflow` carrying next-ms state |
| Segment KSUID (20B / 27-char Base62 + overflow check) | Separate crate | Built-in | Exact `2^160 - 1` max and `2^160` overflow check |
| Snowflake (Twitter / Discord / custom + rollback guard) | Separate crate | Built-in | Both strict `generate` and rollover `generate_monotonic` |
| NanoID (unbiased bitmask rejection sampling) | Separate crate | Built-in | ASCII fast path + UTF-8 scalar fallback |
| Built-in OS RNG / wall clock calls | Optional `std`/`rng` features | Explicit-entropy design (`caps: []`) | Caller passes `std.sys.Random`/`std.sys.Clock` or PRNG |

## Explicit-Entropy (`caps: []`) Design Note

By design, `uuid_ulid` declares `caps: []` and performs **zero ambient I/O** — it never reads the OS clock or OS CSPRNG directly. This guarantees:
1. **100% freestanding `wasm32-unknown-unknown` compatibility** without host imports or JS shims.
2. **Deterministic, reproducible tests and simulations** via `SplitMix64`, `Xoroshiro128`, `UuidGenerator`, `UlidGenerator`, `KsuidGenerator`, and `NanoIdGenerator`.
3. **Clear security boundaries:** `SplitMix64` and `Xoroshiro128` are fast **non-cryptographic** PRNGs. For security-sensitive production tokens or unguessable IDs, obtain entropy from your host's CSPRNG (such as `std.sys.Random.bytes`) and pass it to `Uuid.v4_from_bytes`, `Uuid.v7_from_bytes`, `Ulid.from_parts`, `Ksuid.from_parts`, or `nanoid_from_bytes`.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `uuid-rs/uuid` 1.30 + `dylanhart/ulid-rs` 3.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`10695200056386755406`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** Parse & hyphenate 400 RFC 9562 UUIDs (v1–v8, simple/braced/URN/hyphenated), derive 200 UUIDv3 (MD5) + 200 UUIDv5 (SHA-1) namespace hashes, and parse, monotonically increment, and Crockford Base32 encode 400 ULIDs.

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.734 ms/call | 1.038 ms/call | **Blood 1.41× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2376 KiB | 2440 KiB | -3% |
| **Native ELF binary** (stripped release) | 169.5 KiB | 312.4 KiB | -46% |
| **Release build time** (cold) | 1.4s | 6.4s | 4.6× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.013 ms/call | 1.202 ms/call | **Blood 1.19× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 32.7 KiB / **11.5 KiB** | 32.4 KiB / 13.3 KiB | -14% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 23.9 KiB / **9.5 KiB** | 29.1 KiB / 12.7 KiB | -25% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=36 executed=36 passed=36 failed=0 skipped=0 refused=0` (1.85s) | — | 0 failed, 0 refused |

> **Honest note:** With `0 unsafe`, `0` external deps, and `@budget(max_heap_allocs: 0)` zero-alloc hot paths, Blood beats Rust `uuid` + `ulid` by **1.41× natively** (`0.734 ms` vs `1.038 ms`) and **1.19× faster in WASM32**, compiling down to **`9.5 KiB`** `Oz` gzipped WASM (-25%), -46% ELF, and -3% RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for upstream attribution and specification credits.
