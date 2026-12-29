# Ecosystem Migration Guide

`libcode` serves as the single canonical encoding, varint, and identifier dependency across `fol-libs` and ported `libzig` packages.

## `libftui`

| Previous Ad-Hoc Code | `libcode` Replacement |
|---|---|
| `src/core/util/base64.fol` (`b64_encode_slice_into`) | `libcode::base64::encode_slice_into([mut, bor]out, [bor]data, start, end_ex, [bor]cfg)` |
| `src/protocol/ctlseqs/lib.fol` (OSC 52 / OSC 5522 encode) | `libcode::base64::encode([bor]bytes)` / `encode_into` |
| `src/protocol/parser/osc.fol` (OSC 52 / OSC 5522 decode) | `libcode::base64::decode(text)` (strict canonical trailing-bit check) |
| `src/protocol/ctlseqs/lib.fol` (`write_uri_percent_encoded` for OSC 7) | `libcode::percent::encode_into([mut, bor]w.bytes, [bor]path_bytes, libcode::PercentSet::Path)` |

## `libself`

| Previous Zig Implementation | `libcode` Replacement |
|---|---|
| `lib/base58btc.zig` | `libcode::base58::encode` / `decode` |
| `did/key.zig` (`did:key:z6Mk...`) | `libcode::multibase::encode(libcode::MultibaseEncoding::Base58Btc, [bor]payload)` and `decode_with_expected(msid, libcode::MultibaseEncoding::Base58Btc)` |
| `node_id.zig` (`NodeId.toHex()`) | `libcode::hex::encode([bor]id_bytes)` |

## `libfast`

| Previous Zig Implementation | `libcode` Replacement |
|---|---|
| `lib/utils/varint.zig` (`QUIC_MAX_VARINT`, encode/decode/peek) | `libcode::varint::{QUIC_MAX_VARINT, quic_encoded_len, quic_encode_into, quic_decode_at, quic_decode_canonical_at, quic_peek_len}` |

Use `quic_decode_at` for RFC 9000 §16 / `lsquic`-compatible wire decoding (accepting non-minimal encodings such as `[0x40, 0x25] -> 37`), or `quic_decode_canonical_at` when strict minimal-width encoding is required.

## Downstream Libraries (`liburls`, `libwire`, `libclip`, `libnote`, `liblogs`, `libsqlt`, `libkval`)

- **`liburls`**: `libcode::percent` (all 7 sets + form `+` handling) and `libcode::punycode::{encode_domain, decode_domain}`.
- **`libwire`**: `libcode::varint::{uleb128_*, sleb128_*, zigzag_*}` for compact wire framing.
- **`libclip` & `libnote`**: `libcode::base64::{encode_into, encode_str, decode}` for OSC 52/5522/99 payloads.
- **`liblogs`, `libsqlt`, `libkval`**: `libcode::uuid::v7_monotonic` and `libcode::ulid::new_monotonic` for time-ordered correlation IDs and B-tree/LSM-friendly primary keys, plus `libcode::varint::uleb128_*` for length-prefixed storage records.
