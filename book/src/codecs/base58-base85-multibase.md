# Base58, Base85 & Multibase

## `libcode::base58` (Bitcoin, Flickr, Ripple & Base58Check)

Supports three 58-character alphabets (`Base58Alphabet::{Bitcoin, Flickr, Ripple}`) via 256-byte reverse LUTs with exact leading-zero preservation (`0x00` ↔ `alphabet[0]`):

```fol
var empty: vec[u8] = {};
var payload: vec[u8] = { 0, 0, 1, 2, 3, 4, 5, 255 };
var btc: str = libcode::base58::encode([bor]payload);          // "11W7LcU3Q"
var raw: vec[u8] = libcode::base58::decode(btc) || [cln]empty;
```

### Base58Check

`encode_check` appends the first 4 bytes of `SHA256(SHA256(data))` (via `std::hash`) before Bitcoin Base58 encoding. `decode_check` verifies the 4-byte checksum in constant time (`bytes_eq_ct`), reporting `InvalidLength` if decoded length `< 4` and `InvalidChecksum` on any bit flip.

## `libcode::base85` (Ascii85, Z85 & RFC 1924)

Every 4-byte big-endian `u32` block maps to 5 base-85 digits. Because $85^5 = 4{,}437{,}053{,}125 > 2^{32} - 1$, all decoders accumulate in 64-bit integers and reject any 5-character group exceeding `0xFFFFFFFF` (`4294967295`) with `CodeErrorKind::Overflow`:

- **Adobe Ascii85 (`encode_ascii85`, `decode_ascii85`):** ASCII `33 ('!') .. 117 ('u')`, optional `<~...~>` framing, whitespace skipping, `z` (`0x00000000`) and `y` (`0x20202020`) shortcuts (rejected as `InvalidByte` mid-group), and 1/2/3-byte trailing blocks. Maximum valid 32-bit block is `"s8W-!"`; `"s8W-\""` triggers `Overflow`.
- **ZeroMQ Z85 RFC 32 (`encode_z85`, `decode_z85`, `z85_encoded_len`):** JSON/shell-safe 85-character alphabet; strict multiple-of-4 byte inputs and multiple-of-5 character inputs (`InvalidLength` otherwise); no whitespace or shortcuts. `"%nSc0"` = `0xFFFFFFFF`; `"%nSc1"` triggers `Overflow`.
- **RFC 1924 (`encode_rfc1924`, `decode_rfc1924`):** 4-byte-chunk encoding over the RFC 1924 85-character alphabet (`"|NsC0"` = `0xFFFFFFFF`; `"|NsC1"` triggers `Overflow`).

## `libcode::multibase` (Multiformats Prefix Dispatch)

Self-describing single-byte prefix framing across 12 canonical Multibase encodings:

| `MultibaseEncoding` | Prefix | Format |
|---|---|---|
| `Base16Lower` / `Base16Upper` | `f` / `F` | Lowercase / uppercase hex (strict case on decode) |
| `Base32Lower` / `Base32Upper` | `b` / `B` | Unpadded RFC 4648 Base32 (strict case) |
| `Base32HexLower` / `Base32HexUpper` | `v` / `V` | Unpadded RFC 4648 Base32Hex (strict case) |
| `Base58Btc` / `Base58Flickr` | `z` / `Z` | Bitcoin / Flickr Base58 |
| `Base64` / `Base64Pad` | `m` / `M` | Standard Base64 unpadded / padded |
| `Base64Url` / `Base64UrlPad` | `u` / `U` | URL-safe Base64 unpadded / padded |

### W3C `did:key` Interoperability

```fol
// Ed25519 multicodec prefix [0xed, 0x01] + 32-byte public key -> "z6Mk..."
var msid: str = libcode::multibase::encode(libcode::MultibaseEncoding::Base58Btc, [bor]did_payload);
var key_bytes: vec[u8] = libcode::multibase::decode_with_expected(
    msid,
    libcode::MultibaseEncoding::Base58Btc,
) || report;
```

Decode errors from the payload have their `offset` shifted by `+1` so diagnostics point to the exact byte offset in the full prefixed string.
