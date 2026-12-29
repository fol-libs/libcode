# Variable-Length Integers (LEB128, ZigZag & QUIC)

`libcode::varint` covers all three systems/wire variable-length integer families with overflow-free 64-bit arithmetic and 10 kernel-verified `thm[exp]` proofs.

## ZigZag Encoding (`i32 <-> u32`, `i64 <-> u64`)

Maps signed integers of small magnitude to small unsigned integers (`0 -> 0, -1 -> 1, 1 -> 2, -2 -> 3, ..., MIN -> uN::MAX`) so negative values encode compactly with ULEB128:

```fol
fun[exp] zigzag_encode_i32(v: i32): u32;
fun[exp] zigzag_decode_u32(v: u32): i32;
fun[exp] zigzag_encode_i64(v: i64): u64;
fun[exp] zigzag_decode_u64(v: u64): i64;
```

All four routines avoid signed-shift undefined behavior and handle `i32::MIN` and `i64::MIN` without overflow. Six `thm[exp]` proofs verify bijectivity and parity (`x >= 0` even, `x < 0` odd) across the entire 32-bit and 64-bit domains.

## DWARF / Protobuf ULEB128 & SLEB128

7-bit little-endian continuation encoding up to `LEB128_MAX_BYTES = 10` bytes:

```fol
fun[exp] uleb128_encoded_len(v: u64): int;
fun[exp] sleb128_encoded_len(v: i64): int;
pro[exp] uleb128_encode_into(out[mut, bor]: vec[u8], v: u64): int;
pro[exp] sleb128_encode_into(out[mut, bor]: vec[u8], v: i64): int;
fun[exp] uleb128_decode_at(buf[bor]: vec[u8], offset: int): VarintResult / CodeError;
fun[exp] uleb128_decode_canonical_at(buf[bor]: vec[u8], offset: int): VarintResult / CodeError;
fun[exp] sleb128_decode_at(buf[bor]: vec[u8], offset: int): SignedVarintResult / CodeError;
fun[exp] sleb128_decode_canonical_at(buf[bor]: vec[u8], offset: int): SignedVarintResult / CodeError;
```

- **Overflow protection:** On the 10th byte (`shift == 63`), ULEB128 rejects any byte `> 1` and SLEB128 rejects any byte not in `{0x00, 0x7F}` with `CodeErrorKind::Overflow`.
- **Canonical validation:** `*_decode_canonical_at` rejects overlong encodings (multi-byte ULEB128 ending in `0x00`, or multi-byte SLEB128 whose final byte duplicates the sign bit of the previous byte) with `CodeErrorKind::NonCanonical`.
- **Truncation:** Out-of-bounds offset or missing terminator reports `CodeErrorKind::UnexpectedEof`.

## RFC 9000 §16 QUIC Varints

Big-endian 1/2/4/8-byte prefix-tagged integers supporting `[0 .. QUIC_MAX_VARINT]` (`2^62 - 1 = 4611686018427387903`):

| 2-Bit Prefix | Width | Range |
|---|---|---|
| `00` (`0x00..0x3F`) | 1 byte | `0 .. 63` |
| `01` (`0x40..0x7F`) | 2 bytes | `0 .. 16,383` |
| `10` (`0x80..0xBF`) | 4 bytes | `0 .. 1,073,741,823` |
| `11` (`0xC0..0xFF`) | 8 bytes | `0 .. 4,611,686,018,427,387,903` |

- `quic_decode_at` accepts non-minimal wire encodings as permitted by RFC 9000 §16 (for example `[0x40, 0x25] -> 37`, matching `lsquic`).
- `quic_decode_canonical_at` enforces minimal length (`quic_encoded_len(value) == consumed`), reporting `CodeErrorKind::NonCanonical` for `[0x40, 0x25]`.
- `quic_peek_len(first_byte)` returns `{1, 2, 4, 8}` in O(1) for packet framing lookahead.
