# Bech32, Punycode & Percent-Encoding

## `libcode::bech32` (BIP-173 & BIP-350)

Implements both original Bech32 (`Bech32Variant::Bech32`, checksum constant `1`) and Bech32m (`Bech32Variant::Bech32m`, checksum constant `0x2bc830a3`) with a 30-bit BCH `polymod` checksum and `STANDARD_MAX_LEN = 90` (plus `encode_limit` / `decode_limit` for longer protocols like BOLT11, Age, or Nostr):

- **Strict validation:** HRP length `1..83` with bytes in ASCII `[33..126]` (`InvalidHrp`), separator at the last `'1'`, checksum at least 6 characters (`InvalidLength`), no mixed case anywhere (`NonCanonical`), excluded characters `1`/`b`/`i`/`o` rejected in data (`InvalidByte`), and HRP normalized to lowercase in `Bech32Decoded.hrp`.
- **Bit-group conversion:** `convert_bits([bor]src, from_bits, to_bits, pad)` converts arbitrary 1..8-bit groups. In unpadded decoding (`5 -> 8`, `pad = false`), excess padding groups (`bits >= from_bits`) or non-zero leftover bits are rejected with `CodeErrorKind::NonCanonical`.
- **Byte convenience helpers:** `encode_bytes(hrp, [bor]raw8, variant)` and `decode_bytes(text)` compose `convert_bits` with `encode`/`decode` under `STANDARD_MAX_LEN = 90`. For longer raw-byte payloads (such as Lightning BOLT-11 invoices or Age/Nostr keys), use `encode_bytes_limit(hrp, [bor]raw8, variant, max_len)` and `decode_bytes_limit(text, max_len)`.

## `libcode::punycode` (RFC 3492 Bootstring & IDNA Labels)

Pure-FOL RFC 3492 Bootstring implementation (`BASE=36, TMIN=1, TMAX=26, SKEW=38, DAMP=700, INITIAL_BIAS=72, INITIAL_N=128`) backed by a strict UTF-8 scalar codec (`encode` / `encode_bytes`) that rejects overlong UTF-8 sequences, invalid continuation bytes, UTF-16 surrogates (`0xD800..0xDFFF`), and scalars above `0x10FFFF`.

```fol
var p: str = libcode::punycode::encode("bücher") || "";          // "bcher-kva"
var u: str = libcode::punycode::decode(p) || "";                 // "bücher"
var d: str = libcode::punycode::encode_domain("münchen.de") || ""; // "xn--mnchen-3ya.de"
var b: str = libcode::punycode::decode_domain(d) || "";          // "münchen.de"
```

- `encode_label` leaves pure-ASCII labels untouched and prepends `ACE_PREFIX` (`"xn--"`) only when non-ASCII codepoints are present.
- `decode_label` strips case-insensitive `"xn--"` prefixes before decoding.
- `encode_domain` / `decode_domain` transform dot-separated labels while preserving trailing dots.
- Arithmetic checks guard every delta and weight multiplication against integer overflow (`CodeErrorKind::Overflow`).

## `libcode::percent` (RFC 3986 & WHATWG Percent-Encoding)

Always emits canonical uppercase `%XX` escapes and offers eight predefined encode sets plus caller-defined 256-byte safe tables:

| `PercentSet` | Unencoded Characters | Notes |
|---|---|---|
| `Unreserved` | `A-Za-z0-9-._~` | RFC 3986 §2.3 strictest set |
| `Path` | `Unreserved` + sub-delims + `:@/` | Ideal for URI paths and OSC 7 `file://` CWD |
| `PathSegment` | `Unreserved` + sub-delims + `:@` | Encodes `/` inside a single path segment |
| `Query` | `Unreserved` + sub-delims + `:@/?` | RFC 3986 §3.4 query characters |
| `Form` | `A-Za-z0-9-._*` | Encodes space `0x20` as `'+'` (`application/x-www-form-urlencoded`) |
| `UserInfo` | `Unreserved` + sub-delims + `:` | RFC 3986 userinfo |
| `Component` | `A-Za-z0-9-_.!~*'()` | WHATWG `encodeURIComponent` compatible |
| `Fragment` | `Unreserved` + sub-delims + `:@/?` | RFC 3986 §3.5 fragment characters |

### Custom Safe-Byte Tables

Build a custom 256-entry table starting from any preset via `safe_table_for(set)` and encode with `encode_custom(text, [bor]safe)`, `encode_custom_bytes([bor]data, [bor]safe)`, or zero-alloc `encode_custom_into([mut, bor]out, [bor]data, [bor]safe)`.

### Strict vs Lossy Decoding

- `decode` / `decode_bytes`: strict RFC 3986 — rejects truncated `%` / `%2` with `UnexpectedEof` and invalid hex `%ZZ` with `InvalidByte` at exact offset.
- `decode_form`: converts `'+'` to `' '` before strict percent-decoding.
- `decode_lossy`: preserves malformed `'%'` sequences literally (`"100% ok"` stays `"100% ok"`).
- `encode_into` / `decode_into`: zero-alloc buffer writers with transactional rollback on error.
