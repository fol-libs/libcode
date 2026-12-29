# Acknowledgments

`libcode` is a clean-room, pure-FOL implementation grounded in authoritative Internet standards, cryptocurrency specifications, open-source reference libraries, and prior work across the `fol-libs` and `libzig` ecosystems.

## Standards & RFCs

- **RFC 4648** (*The Base16, Base32, and Base64 Data Encodings*, S. Josefsson, 2006) — Base16 (Hex), Base32, Base32Hex, Base64, and Base64URL alphabets, padding rules, and Section 10 test vectors.
- **RFC 1924** (*A Compact Representation of IPv6 Addresses*, R. Elz, 1996) — RFC 1924 Base85 85-character alphabet.
- **RFC 3174** (*US Secure Hash Algorithm 1 (SHA1)*, D. Eastlake & P. Jones, 2001) — Internal SHA-1 digest used exclusively for RFC 9562 UUID v5 name-based derivation.
- **RFC 3492** (*Punycode: A Bootstring encoding of Unicode for Internationalized Domain Names in Applications (IDNA)*, A. Costello, 2003) — Bootstring parameters, bias adaptation, ACE `xn--` labeling, and Section 7.1 multilingual test vectors.
- **RFC 3986** (*Uniform Resource Identifier (URI): Generic Syntax*, T. Berners-Lee, R. Fielding, L. Masinter, 2005) & **WHATWG URL Standard** — Percent-encoding character sets (`Unreserved`, `Path`, `PathSegment`, `Query`, `Form`, `UserInfo`, `Component`) and canonical uppercase `%XX` encoding.
- **RFC 9000 §16** (*QUIC: A UDP-Based Multiplexed and Secure Transport*, J. Iyengar & M. Thomson, 2021) — 1/2/4/8-byte variable-length integer encoding (`0..2^62-1`), Appendix A.1 vectors, and non-minimal decoding semantics.
- **RFC 9562** (*Universally Unique IDentifiers (UUIDs)*, K. Davis, B. Peabody, P. Leach, 2024) — Nil/Max constants, standard namespaces (`DNS`, `URL`, `OID`, `X500`), UUID v4/v5/v7 layouts, §6.2 Method 1 monotonic sub-millisecond counter, and Appendix A.4/A.6 vectors.

## Community Specifications & Reference Designs

- **BIP-173** (*Base32 address format for native v0-16 witness outputs*, Pieter Wuille & Greg Maxwell, 2017) & **BIP-350** (*Bech32m format for v1+ witness addresses*, Pieter Wuille, 2020) — 30-bit BCH `polymod` checksum, HRP validation, mixed-case rejection, 5↔8-bit `convert_bits`, and valid/invalid test corpora.
- **Bitcoin Core `base58.cpp`** (Satoshi Nakamoto / Pieter Wuille) & **IETF `draft-msporny-base58`** — Base58BTC, Flickr, and Ripple alphabets, leading-zero preservation, and Base58Check 4-byte double-SHA256 framing.
- **Douglas Crockford Base32 Specification** (`crockford.com/base32.html`) — Human-readable Base32 alphabet, visual alias normalization (`O/o→0`, `I/i/L/l→1`), hyphen skipping, and mod-37 check symbols (`*~$=U`).
- **ZeroMQ RFC 32 (Z85)** (Pieter Hintjens) & **Adobe PostScript / `btoa` Ascii85** — Z85 JSON/shell-safe 85-character alphabet and `"HelloWorld"` vector; Adobe `<~...~>` framing and `z`/`y` shortcuts.
- **DWARF v5 §7.6** (DWARF Standards Committee) & **Protocol Buffers Wire Specification** — 64-bit ULEB128/SLEB128 encoding rules and ZigZag signed-to-unsigned bijection.
- **Multiformats Multibase Specification** (`multiformats/multibase`) & **W3C `did:key` v0.7** — Self-describing single-byte prefix dispatch (`f`/`F`, `b`/`B`, `v`/`V`, `z`/`Z`, `m`/`M`, `u`/`U`) and Ed25519 `z6Mk...` interop.
- **[`marshallpierce/rust-base64`](https://github.com/marshallpierce/rust-base64)** (MIT / Apache-2.0) — Strict canonical trailing-bit rejection (`canonical_bits`), padding mode semantics (`Canonical`, `None`, `Indifferent`), and buffer-appending API ergonomics.
- **[`ulid/spec`](https://github.com/ulid/spec)** (Alizain Feerasta, MIT) — 128-bit big-endian ULID binary layout, 26-character Crockford encoding, 128-bit overflow guard, and monotonic 80-bit increment with `ClockOverflow`.
- **[`ai/nanoid`](https://github.com/ai/nanoid)** (Andrey Sitnik, MIT) — Unbiased power-of-two bitmask rejection sampling and default 21-character URL-safe alphabet.

## Ecosystem Extractions

`libcode` consolidates and replaces ad-hoc encoding primitives across sibling repositories:

- **`libftui`**: Base64 slice/buffer encoding (Kitty graphics, OSC 52/5522) and OSC 7 URI path percent-encoding.
- **`libzig/libself`**: Base58BTC encoding (`base58btc.zig`), `did:key` Multibase `z` framing, and hex `NodeId` formatting.
- **`libzig/libfast`**: RFC 9000 §16 QUIC variable-length integer codec (`varint.zig`) with lsquic-compatible lenient decoding and strict canonical validation.
