# Canonical Types & Error Diagnostics

## Zero `ali[exp]` Root-Type Architecture

In FOL `0.8.1`, `ali[exp]` creates a nominal type distinct from its target. To preserve exact type identity across all modules and downstream packages, every shared cross-module record and tagged entry is declared once in `src/types.fol` under the canonical `libcode::` root namespace:

- **Error model:** `CodeErrorKind`, `CodeError`, `err_new`, `err_kind_tag`, `err_kind_eq`, `err_kind_name`, `err_format`
- **Codec configurations & results:** `PadMode`, `Base64Config`, `Base32Alphabet`, `Base32Config`, `Base58Alphabet`, `Base85Variant`, `Bech32Variant`, `Bech32Decoded`, `MultibaseEncoding`, `MultibaseDecoded`, `PercentSet`, `VarintResult`, `SignedVarintResult`
- **Allocation-free stack IDs & clocks:** `Uuid` (`arr[u8, 16]`), `Ulid` (`arr[u8, 16]`), `UuidV7Clock` (`last_ms`, `seq`, `initialized`), `UlidClock` (`last_ms`, `last_rand`, `initialized`)

Leaf submodules (`hex`, `base64`, `base32`, `base58`, `base85`, `bech32`, `punycode`, `percent`, `varint`, `multibase`, `uuid`, `ulid`, `nanoid`) are accessed directly as `libcode::<module>::*` without wrapper aliases. Internal helpers (integer narrowing, buffer rollback, RFC 3174 SHA-1, SHA-256 bridge) are isolated inside `src/detail/lib.fol` so the root `libcode::` namespace stays clean.

> Note on `uuid` and `ulid` namespaces: because FOL resolves root scope names case-insensitively, `src/uuid/` and `src/ulid/` are resolved natively as child namespaces (`libcode::uuid::*`, `libcode::ulid::*`) alongside the canonical root types `libcode::Uuid` and `libcode::Ulid`.

## Structured Error Diagnostics (`CodeError`)

`CodeError` is a flat stack record with zero heap allocation on construction:

```fol
typ[exp] CodeError: rec = {
    kind: CodeErrorKind,
    offset: int,
    byte_val: u8,
};
```

Human-readable messages are formatted lazily via `libcode::err_format([bor]e)` (for example, `"invalid byte at offset 7 (byte 0x7a)"`). For `InvalidByte` and `UnsupportedPrefix`, the hex byte suffix is always emitted — including `(byte 0x00)` for NUL bytes.

### `CodeErrorKind` Variants

| Variant | Meaning |
|---|---|
| `InvalidByte` | Byte outside the codec alphabet, malformed `%XX` hex digit, or invalid UTF-8 scalar |
| `InvalidLength` | Invalid input or remainder length (odd hex, Base64 `rem == 1`, Base32 `rem` in `{1, 3, 6}`, Z85 non-multiple of 4/5, UUID/ULID length mismatch, NanoID `len < 1`) |
| `InvalidPadding` | Misplaced `'='`, missing required padding (`PadMode::Canonical`), or forbidden padding (`PadMode::None`) |
| `NonCanonical` | Non-zero trailing bits in Base64/Base32, mixed-case Bech32, overlong LEB128/QUIC varint, or non-zero `convert_bits` padding |
| `InvalidChecksum` | Base58Check double-SHA256 mismatch, Crockford mod-37 check mismatch, or Bech32/Bech32m `polymod` mismatch |
| `UnexpectedEof` | Truncated varint, truncated `%X` escape, unclosed Ascii85 `<~` frame, truncated Punycode delta, or insufficient NanoID entropy |
| `Overflow` | `> 64`-bit LEB128, `> 2^62 - 1` QUIC varint, `> 0xFFFFFFFF` Base85 block, `> 128`-bit ULID (`>= '8'` leading char), `>= 2^48` ms UUID v7 or ULID timestamp, or Punycode delta overflow |
| `InvalidHrp` | Bech32 HRP empty, `> 83` chars, missing separator `'1'`, or byte outside ASCII `33..126` |
| `UnsupportedPrefix` | Unknown Multibase prefix byte or unexpected prefix in `decode_with_expected` |
| `InvalidAlphabet` | NanoID alphabet `< 2` or `> 255` bytes, contains non-ASCII bytes (`>= 0x80`), or contains duplicate bytes |
| `ClockOverflow` | Monotonic UUID v7 sequence rollover at max 48-bit ms (`2^48 - 1`), or monotonic ULID 80-bit random component exhausted (`0xFF × 10`) within the same millisecond |

## Flat 16-Byte Identifier Layouts

Both `libcode::Uuid` and `libcode::Ulid` store raw big-endian bytes inline (`arr[u8, 16]`):

- Zero heap allocations to create, copy, compare (`cmp`/`eq`), or convert (`ulid::to_uuid` / `ulid::from_uuid`).
- Unsigned bytewise `cmp` matches lexicographic string ordering for both UUID v7 and ULID.
