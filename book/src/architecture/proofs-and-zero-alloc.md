# Formal Proofs & Zero-Allocation Contract

## Purity Split (`fun[exp]` vs `pro[exp]`)

`libcode` separates pure computation from side effects and in-place mutation:

- **`fun[exp]`**: Every pure encode, decode, validate, length calculation, bit conversion, format, parse, comparison, ZigZag transform, UUID v5 derivation, and deterministic/seeded generator (`uuid::v4_from_bytes`, `uuid::v7_from_parts`, `ulid::from_parts`, `nanoid::generate_seeded`, `nanoid::generate_from_bytes`).
- **`pro[exp]`**: In-place buffer writers (`*_into` taking `out[mut, bor]: vec[u8]`), monotonic clock-advancing generators (`uuid::v7_monotonic`, `ulid::new_monotonic`), and OS-entropy / wall-clock wrappers (`uuid::v4`, `uuid::v7`, `ulid::new`, `nanoid::generate`).

## Dual-Tier API & Transactional Rollback

Every streaming binary-to-text codec provides two tiers:

1. **Tier 0 (`pro[exp]` zero-alloc buffer writers):** `encode_into` (and `base64::encode_slice_into`) reserves exact or upper-bound capacity once and appends directly into caller-owned `[mut, bor] vec[u8]`.
2. **Tier 1 (`fun[exp]` value helpers):** Ergonomic `encode` / `decode` functions operating on `str` and `vec[u8]`.

Every `decode_into` procedure enforces **transactional rollback**: before writing any decoded bytes it saves `saved_len = .len(out)`. On any decode, padding, canonicality, or overflow error, `rollback_vec(out, saved_len)` restores `out` to its exact pre-call contents before reporting `CodeError`.

## 256-Byte Reverse Lookup Tables

`hex`, `base64`, `base32`, `base58`, `base85`, `bech32`, and `ulid` use fixed `arr[u8, 256]` reverse tables indexed by `.widen(byte)` with uniform sentinels:

- `0..N-1`: decoded symbol value
- `255` (`0xFF`): invalid byte
- `254` (`0xFE`): padding character (`'='`)
- `253` (`0xFD`): ignorable whitespace (Base64 MIME/lenient) or hyphen separator (Crockford Base32)

## Kernel-Verified `thm[exp]` Proofs

`libcode` ships **21 machine-checked theorems** verified by the Lean 4 kernel during `oslo make check` (zero `admit;`, zero `thm[axm]`), erased completely before codegen:

| Module | Theorems | Property Verified |
|---|---|---|
| `hex` | `encoded_len_exact`, `encode_nibble_lower_ascii`, `encode_nibble_upper_ascii`, `byte_in_lut_bounds` | `encoded_len(n) == 2 * n >= 0`; output nibbles strictly printable ASCII hex; every `u8` widens inside `[0..255]` |
| `base64` | `encoded_len_padded_nonneg_and_mod4`, `encoded_len_unpadded_nonneg` | Padded encoded length is non-negative and always a multiple of 4; unpadded length is non-negative |
| `base32` | `encoded_len_padded_nonneg_and_mod8`, `encoded_len_unpadded_nonneg` | Padded encoded length is non-negative and always a multiple of 8; unpadded length is non-negative |
| `base85` | `z85_encoded_len_mult5` | For any non-negative multiple of 4, Z85 output length is non-negative and a multiple of 5 |
| `varint` (ZigZag) | `zigzag_i32_roundtrip`, `zigzag_i32_parity_nonneg`, `zigzag_i32_parity_neg`, `zigzag_i64_roundtrip`, `zigzag_i64_parity_nonneg`, `zigzag_i64_parity_neg` | Exact round-trip bijectivity across full `i32` and `i64` ranges (including `MIN`/`MAX`) and sign-to-parity mapping |
| `varint` (QUIC) | `quic_encoded_len_valid`, `quic_encoded_len_overflow`, `quic_encoded_len_thresholds`, `quic_peek_len_valid` | `v <= 2^62 - 1` maps strictly to `{1, 2, 4, 8}`, `> 2^62 - 1` maps to `0`, all 8 exact threshold edges match RFC 9000, and every `first_byte` peeks `{1, 2, 4, 8}` |
| `uuid` | `set_version_byte_preserves_version`, `set_variant_byte_rfc9562` | Top nibble of byte 6 equals `ver` (`0..15`) and top 2 bits of byte 8 equal `0b10` (RFC 9562 variant) |
