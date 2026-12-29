# Hex, Base64 & Base32

All three RFC 4648 codecs share 256-byte reverse LUTs, zero-allocation `encode_into`/`decode_into` procedures with transactional rollback, and strict canonical validation by default.

## `libcode::hex` (RFC 4648 Base16)

```fol
fun[exp] encoded_len(byte_len: int): int;
fun[exp] decoded_len(hex_len: int): int / CodeError;
pro[exp] encode_into(out[mut, bor]: vec[u8], data[bor]: vec[u8], upper: bol): non;
pro[exp] decode_into(out[mut, bor]: vec[u8], src[bor]: vec[u8]): int / CodeError;
fun[exp] encode(data[bor]: vec[u8]): str;
fun[exp] encode_upper(data[bor]: vec[u8]): str;
fun[exp] encode_str(text: str): str;
fun[exp] decode(text: str): vec[u8] / CodeError;
fun[exp] decode_bytes(src[bor]: vec[u8]): vec[u8] / CodeError;
fun[exp] validate(text: str): bol;
```

- `decode` accepts lowercase, uppercase, and mixed-case ASCII hex.
- Odd input lengths report `InvalidLength` at offset `len`; invalid bytes report `InvalidByte` at the exact offending byte offset.

## `libcode::base64` (RFC 4648 Standard, URL-Safe, Unpadded, MIME, Lenient)

### Presets

| Preset | Alphabet | Pad Encode | `PadMode` | `canonical_bits` | Whitespace | Wrap |
|---|---|---|---|---|---|---|
| `cfg_standard()` | `A-Za-z0-9+/` | `true` | `Canonical` | `true` | `false` | `0` |
| `cfg_standard_no_pad()` | `A-Za-z0-9+/` | `false` | `None` | `true` | `false` | `0` |
| `cfg_url_safe()` | `A-Za-z0-9-_` | `true` | `Canonical` | `true` | `false` | `0` |
| `cfg_url_safe_no_pad()` | `A-Za-z0-9-_` | `false` | `None` | `true` | `false` | `0` |
| `cfg_mime()` | `A-Za-z0-9+/` | `true` | `Canonical` | `true` | `true` | `76` (CRLF) |
| `cfg_lenient()` | `A-Za-z0-9+/` | `true` | `Indifferent` | `false` | `true` | `0` |

### Canonical Trailing-Bit Validation

When `canonical_bits = true`, decoders reject non-zero unused low bits in partial trailing quanta:
- 2-character tail (`XX==`): requires `(v1 & 0x0F) == 0` (rejects `"Zh=="` with `NonCanonical` at offset `1`).
- 3-character tail (`XXX=`): requires `(v2 & 0x03) == 0` (rejects `"Zm9="` with `NonCanonical` at offset `2`).
- Single orphan character (`rem == 1`): always rejected with `InvalidLength`.

### Slice-Appending Hot Path

`base64::encode_slice_into([mut, bor]out, [bor]data, start, end_ex, [bor]cfg)` encodes a sub-slice `[start, end_ex)` directly into `out` without copying or creating intermediate strings (ideal for 4096-byte Kitty graphics chunks).

## `libcode::base32` (RFC 4648 Standard, Base32Hex, Crockford)

### Presets

- `cfg_standard()` / `cfg_standard_no_pad()`: RFC 4648 §6 (`A-Z2-7`)
- `cfg_hex()`: RFC 4648 §7 Base32Hex (`0-9A-V`)
- `cfg_crockford()`: Douglas Crockford alphabet (`0-9A-HJKMNP-TV-Z`), unpadded, case-insensitive, normalizes `O`/`o` → `0` and `I`/`i`/`L`/`l` → `1`, skips `'-'` separators

### Canonical Trailing-Bit Validation

Remainder lengths `1`, `3`, and `6` are rejected with `InvalidLength`. When `canonical_bits = true`, unused low bits must be zero for remainder lengths `2` (`& 0x03`), `4` (`& 0x0F`), `5` (`& 0x01`), and `7` (`& 0x07`), otherwise `NonCanonical` is reported at the exact symbol offset.

### Crockford `u64` & Mod-37 Check Symbols

```fol
var tag: str = libcode::base32::encode_crockford_u64(36, true);   // "14U"
var val: u64 = libcode::base32::decode_crockford_u64(tag, true) || 0;
```

Check symbols map `val % 37` to the 32 Crockford digits plus `*` (32), `~` (33), `$` (34), `=` (35), and `U`/`u` (36). Corrupted check symbols return `CodeErrorKind::InvalidChecksum`; values exceeding `u64::MAX` return `CodeErrorKind::Overflow`.
