# UUID v4/v5/v7, ULID & NanoID

## `libcode::uuid` (RFC 9562)

`libcode::Uuid` is a flat 16-byte stack record (`bytes: arr[u8, 16]`).

### Constants & Standard Namespaces

- `nil()` (`00000000-0000-0000-0000-000000000000`) and `max()` (`ffffffff-ffff-ffff-ffff-ffffffffffff`)
- `ns_dns()`, `ns_url()`, `ns_oid()`, `ns_x500()` (RFC 9562 §6.6)

### Versions & Monotonic v7 Clock

- **UUID v4 (`v4()`, `v4_from_bytes(rand16)`):** 122 bits of OS CSPRNG entropy with version `4` and RFC 9562 variant `10xx` stamped.
- **UUID v5 (`v5(ns, [bor]name)`, `v5_str(ns, name)`):** Deterministic RFC 3174 SHA-1 hash of `ns || name`, version `5`, variant `10xx`.
- **UUID v7 (`v7()`, `v7_from_parts(unix_ms, rand10)`):** 48-bit big-endian Unix millisecond timestamp + 12-bit `rand_a` + 62-bit `rand_b`. `v7_from_parts` returns `Uuid / CodeError` and rejects `unix_ms >= 2^48` (`281474976710656`) with `Overflow`.
- **Monotonic v7 (`v7_clock_new()`, `v7_monotonic([mut, bor]clk)`, `v7_monotonic_at([mut, bor]clk, unix_ms, rand10)`):** Returns `Uuid / CodeError` implementing RFC 9562 §6.2 Method 1 (dedicated 12-bit counter in `rand_a`):
  - On first call (`not clk.initialized`, including `unix_ms == 0`) or when `unix_ms > clk.last_ms`, seeds `clk.seq` with 11 random bits (`0..2047`, MSB `0`).
  - When `unix_ms <= clk.last_ms`, increments `clk.seq`; on rollover past `4095`, increments `clk.last_ms` and resets `clk.seq = 0`, reporting `ClockOverflow` if `clk.last_ms` is already at the 48-bit maximum (`2^48 - 1`).

### Inspection, Formatting & Parsing

- `version([bor]u)` (`0..15`), `variant([bor]u)` (`0` NCS, `2` RFC 9562, `6` MS, `7` Future), `timestamp_ms([bor]u): opt[u64]` (`unix_ms` for v7, `nil` otherwise), `eq`, `cmp`.
- Formatters: `to_hyphenated`, `to_hyphenated_upper`, `to_simple` (32-hex), `to_urn` (`urn:uuid:...`), `to_braced` (`{...}`).
- `parse(text)` accepts all four formats (case-insensitive hex and `urn:uuid:` prefix, reporting exact mismatch byte offsets `0..8` on invalid URN prefixes).

## `libcode::ulid` (`ulid/spec`)

`libcode::Ulid` is a flat 16-byte stack record storing a 48-bit big-endian Unix ms timestamp in `bytes[0..6]` and 80 bits of randomness in `bytes[6..16]`.

- **Direct 26-char Crockford bit-slicing:** `to_str` and `format_into` slice the 128 bits directly into 26 characters in O(1) without bignum division.
- **Strict overflow guards:** `from_parts` rejects `unix_ms >= 2^48` (`281474976710656`) with `Overflow`; `parse` rejects any leading character decoding `> 7` (such as `"80000000000000000000000000"`) with `Overflow` at offset `0`.
- **Monotonic clock (`clock_new`, `new_monotonic`, `new_monotonic_at`):** Tracks `initialized: bol` (so first calls at `unix_ms == 0` seed from `rand10`) and performs big-endian 80-bit `+1` carry across `last_rand[9..0]` within the same millisecond; reports `CodeErrorKind::ClockOverflow` if all 80 bits are `0xFF`.
- **Lossless UUID bridge:** `to_uuid([bor]u)` and `from_uuid([bor]u)` convert in O(1) by preserving all 128 raw bytes.

## `libcode::nanoid` (`ai/nanoid`)

Generates compact URL-safe or custom-alphabet identifiers using **unbiased power-of-two bitmask rejection sampling** (`mask = (2 << floor(log2(alpha_len - 1))) - 1`, accepting `b & mask < alpha_len`):

- Presets: `DEFAULT_LEN = 21`, `URL_SAFE_ALPHABET` (64 chars), `ALPHANUMERIC` (62 chars), `LOWERCASE_ALPHANUMERIC` (36 chars), `NO_LOOKALIKES` (49 chars).
- Generators: `generate()`, `generate_len(len)`, `generate_custom(len, alphabet)`, deterministic `generate_seeded(rng, len, alphabet)`, and `generate_from_bytes(len, alphabet, [bor]entropy)`.
- Validation rejects `len < 1` (`InvalidLength`) and alphabets with `< 2` bytes, `> 255` bytes, any non-ASCII byte (`>= 0x80`, preventing invalid UTF-8 splits), or duplicate bytes (`InvalidAlphabet`, reporting exact offending byte offset).
