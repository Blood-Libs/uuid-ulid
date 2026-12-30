# uuid_ulid

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/uuid-ulid@v0.1.0 --name uuid_ulid` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

Pure Blood `v0.0.26` modern identifier toolkit covering **RFC 9562 UUID (v1–v8, nil, max)**, **ULID (Crockford Base32)**, **KSUID (Segment Base62)**, **64-bit Snowflake (Twitter, Discord, custom)**, **NanoID (unbiased rejection sampling)**, and deterministic **PRNGs (`SplitMix64`, `Xoroshiro128++`)**.

- **`caps: []` and `0 unsafe`** — 100% pure, zero host capabilities, zero OS/JS syscalls, zero external dependencies.
- **Freestanding `wasm32-unknown-unknown` first** — unlike Rust `uuid` / `ulid`, which fail on freestanding WASM without `getrandom`/`js` feature flags, every constructor accepts explicit caller-supplied timestamps and entropy bytes (plus deterministic `caps: []` generators for tests and simulations).
- **Compact `@derive(Copy)` value types** — `Uuid` and `Ulid` pack into `(hi: u64, lo: u64)` big-endian order so derived `std.Ord` matches both binary byte order and canonical string sort order; `Ksuid` packs into `(ts: u32, payload_hi: u64, payload_lo: u64)`; `Snowflake` wraps a single `u64`.
- **Zero-allocation hot paths** — 256-byte O(1) decode lookup tables (hex, Crockford Base32, Base62), stack-array encoders (`[u8; 36]`, `[u8; 26]`, `[u8; 27]`), direct `std.text.Builder` writers, and verified `@budget(max_heap_allocs: 0)` tests.

## Installation

```sh
blood pkg add github:Blood-Libs/uuid-ulid@v0.1.0 --name uuid_ulid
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

## License

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for upstream attribution and specification credits.
