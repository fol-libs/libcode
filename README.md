# libcode

Pure-FOL (`fol` 0.11.1 or newer, `fol_model = "memo"`, bundled `std` only) library for binary-to-text encodings, variable-length integers, and compact sortable identifiers.

## Features

- **13 cohesive modules** with zero external dependencies beyond FOL's bundled `std` and static 256-byte reverse LUTs.
- **Dual-tier API:** zero-allocation buffer writers (`encode_into` / `decode_into` over `[mut, bor] vec[u8]` with transactional rollback on error) paired with pure `fun[exp]` value helpers.
- **Byte-accurate diagnostics:** flat `CodeError` (`kind: CodeErrorKind`, `offset: int`, `byte_val: u8`) with lazy `err_format` (including NUL `0x00` bytes).
- **Strict canonical validation by default:** rejects non-zero trailing bits in Base64/Base32, mixed-case Bech32, overlong varints, 32-bit Base85 overflow, 48-bit UUID v7 / 128-bit ULID overflow, and non-ASCII NanoID alphabets.
- **25 kernel-checked `thm[exp]` proofs** verified by `fol code check` (zero `admit;`, zero `thm[axm]`).

## Modules

| Module | Coverage |
|---|---|
| `hex` | RFC 4648 Base16 (lower/upper, 256B reverse LUT, zero-alloc `*_into`) |
| `base64` | RFC 4648 Standard, URL-safe, unpadded, MIME 76-char CRLF, lenient, `encode_slice_into` |
| `base32` | RFC 4648 Standard, Base32Hex, Crockford (`O/I/L` aliases, hyphens, `u64` + mod-37 check) |
| `base58` | Base58BTC, Flickr, Ripple, and Base58Check (4-byte double-SHA256, constant-time verify) |
| `base85` | Adobe Ascii85 (`<~...~>`, `z`/`y`), ZeroMQ Z85 (RFC 32), RFC 1924, 32-bit overflow guard |
| `bech32` | BIP-173 Bech32, BIP-350 Bech32m, 30-bit BCH `polymod`, `convert_bits`, `*_limit` / `*_bytes_limit` |
| `punycode` | RFC 3492 Bootstring, strict pure-FOL UTF-8 scalar codec, `xn--` labels & domains |
| `percent` | RFC 3986 / WHATWG sets (8 sets incl. `Fragment`), custom safe tables (`encode_custom*`), strict & lossy decode |
| `varint` | ZigZag 32/64, DWARF ULEB128/SLEB128 (canonical & lenient), RFC 9000 §16 QUIC varints |
| `multibase` | Multiformats prefix dispatch (`f`/`F`, `b`/`B`, `v`/`V`, `z`/`Z`, `m`/`M`, `u`/`U`) & `did:key` |
| `uuid` | RFC 9562 flat 16B `Uuid`: Nil/Max, standard namespaces, v4, v5 (SHA-1), fallible v7 + monotonic clock |
| `ulid` | Flat 16B `Ulid`: 26-char Crockford, 128-bit overflow guard, monotonic clock, `Uuid` bridge |
| `nanoid` | Unbiased power-of-two bitmask rejection sampling (ASCII alphabets; OS CSPRNG, seeded `Rng`, raw bytes) |

## Installation

Add `libcode` in `build.fol`:

```fol
build.add_dep({
    alias = "libcode",
    source = "git",
    target = "git+https://github.com/fol-libs/libcode.git",
    version = "tag:v0.1.0",
});
```

## Quick Example

```fol
use std: pkg = {"std"};
use libcode: pkg = {"libcode"};

pro[] example(): non = {
    // Base64 & hex encoding
    var empty: vec[u8] = {};
    var b64: str = libcode::base64::encode_str("foobar");
    var raw: vec[u8] = libcode::base64::decode(b64) || [cln]empty;
    var hx: str = libcode::hex::encode([bor]raw);

    // RFC 9000 QUIC varint into a reusable buffer
    var[mut] wire: vec[u8] = {};
    var _n: int = libcode::varint::quic_encode_into([mut, bor]wire, 15293) || 0;

    // Monotonic RFC 9562 UUID v7
    var[mut] clk: libcode::UuidV7Clock = libcode::uuid::v7_clock_new();
    var id: libcode::Uuid = libcode::uuid::v7_monotonic([mut, bor]clk) || libcode::uuid::nil();
    var text: str = libcode::uuid::to_hyphenated([bor]id);
    std::io::echo_str(hx + " " + text);
    return;
};
```

## Build & Verification

Build recipes live in `.make.lua` for [oslo](https://github.com/termworks/oslo):

```sh
oslo make fmt       # format all FOL sources
oslo make check     # typecheck and verify all 25 Lean-4 kernel proofs
oslo make test      # run all 13 module + 1,000-iter fuzz test suites
oslo make verify    # fmt-check + check + test
oslo make build     # build release static library (.fol/install/lib/liblibcode.a)
```

## Documentation & Attribution

- Full guide & API reference: [`book/`](book/src/SUMMARY.md) (build locally with `mdbook build book`)
- Standards, RFCs, and upstream attributions: [ACKNOWLEDGMENT.md](ACKNOWLEDGMENT.md)
- License: MIT — see [LICENSE](LICENSE)
