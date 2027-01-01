# Introduction

`libcode` is a pure-FOL (`fol` 0.11.1 or newer, `fol_model = "memo"`) library providing binary-to-text encodings, variable-length integers, and globally unique sortable identifiers with zero external dependencies beyond FOL's bundled `std`.

## Scope & Design Principles

- **Single canonical encoding & ID layer:** Consolidates 13 cohesive modules (`hex`, `base64`, `base32`, `base58`, `base85`, `bech32`, `punycode`, `percent`, `varint`, `multibase`, `uuid`, `ulid`, `nanoid`) under one package root.
- **Strict canonical validation by default:** Rejects non-zero trailing padding bits in Base64 and Base32, mixed-case Bech32 strings, overlong varints, 32-bit Base85 overflow, 48-bit UUID v7 and 128-bit ULID overflow, and non-ASCII NanoID alphabets so security- and protocol-sensitive callers avoid encoding malleability.
- **Zero-allocation hot paths:** Every streaming codec exposes `encode_into` and `decode_into` procedures mutating caller-owned `[mut, bor] vec[u8]` buffers, backed by static 256-byte reverse lookup tables and transactional rollback on decode failure.
- **Byte-accurate diagnostics:** Structured `CodeError` values report the exact `CodeErrorKind`, 0-based byte `offset`, and offending `byte_val` instead of returning ambiguous empty strings.
- **Kernel-checked compile-time proofs:** 25 exported `thm[exp]` theorems verify encoded-length invariants, QUIC varint widths, ZigZag bijectivity/parity, LUT index safety, and UUID version/variant bit masks inside `fol code check` with zero runtime overhead.

## Comparison with Bundled `std::codec`

Bundled `std::codec` provides hex, Base64 and CRC-32 for `str` and for bytes (`hex_encode_bytes`, `base64_decode_bytes`, `crc32_bytes`, ...). `libcode` extends and supersedes the encoding routines whenever streaming into buffers, exact error positions or other protocols are required:

| Capability | Bundled `std::codec` | `libcode` |
|---|---|---|
| Binary `vec[u8]` payloads | One-shot `*_bytes` routines | Native `[bor] vec[u8]` and `[mut, bor] vec[u8]` buffer writers |
| Error reporting | `*_decode_bytes` report `std::codec::Error` with a message; the `str` forms return `""` | `T / CodeError` with exact `kind`, `offset`, and `byte_val` |
| Base64 trailing-bit malleability | Rejected | Rejected (`CodeErrorKind::NonCanonical`) by default |
| Base64URL / unpadded / MIME | Not supported | Full `Base64Config` presets + `encode_slice_into` |
| Base32, Base58, Base85, Bech32, Punycode, Percent, Multibase, Varints, IDs | Not present | Complete RFC/BIP-compliant pure-FOL implementations |
| Checksums (`crc32`) | Included in `std::codec` | Intentionally omitted (owned by `std::hash` / `libhash`) |

## Non-Goals

- General-purpose cryptographic hash suites, HMAC, or AEAD (`libhash`, `libsafe`). `libcode` includes only internal RFC 3174 SHA-1 and `std::hash::sha256_bytes_hex` helpers in `src/detail/lib.fol` for UUID v5 and Base58Check.
- Structured text formats like JSON, TOML, YAML, or CSV (`libdata`).
- Full URI resolution (`liburls`) or binary message schemas (`libwire`), which build directly on `libcode::percent`, `libcode::punycode`, and `libcode::varint`.
