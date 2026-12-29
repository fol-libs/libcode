# Acknowledgments

`libcode` is a clean-room pure-FOL implementation built on the specifications, test vectors, and algorithms established by the following standards and projects:

## RFCs & Formal Standards

- **RFC 4648** (*The Base16, Base32, and Base64 Data Encodings*, S. Josefsson, 2006)
- **RFC 1924** (*A Compact Representation of IPv6 Addresses*, R. Elz, 1996)
- **RFC 3174** (*US Secure Hash Algorithm 1 (SHA1)*, D. Eastlake & P. Jones, 2001)
- **RFC 3492** (*Punycode: A Bootstring encoding of Unicode for IDNA*, A. Costello, 2003)
- **RFC 3986** (*URI Generic Syntax*, T. Berners-Lee et al., 2005) & **WHATWG URL Standard**
- **RFC 9000 §16** (*QUIC Transport Protocol — Variable-Length Integer Encoding*, J. Iyengar & M. Thomson, 2021)
- **RFC 9562** (*Universally Unique IDentifiers (UUIDs)*, K. Davis, B. Peabody, P. Leach, 2024)

## Community Specifications & Reference Libraries

- **BIP-173 & BIP-350** (Pieter Wuille & Greg Maxwell) — Bech32 and Bech32m
- **Bitcoin Core `base58.cpp`** (Satoshi Nakamoto / Pieter Wuille) & **IETF `draft-msporny-base58`** — Base58BTC and Base58Check
- **Douglas Crockford Base32 Specification** — Crockford Base32 and mod-37 check symbols
- **ZeroMQ RFC 32 (Z85)** (Pieter Hintjens) & **Adobe PostScript Ascii85**
- **DWARF v5 §7.6** (LEB128/SLEB128) & **Protocol Buffers Wire Spec** (ZigZag)
- **Multiformats Multibase** & **W3C `did:key` v0.7**
- **[`marshallpierce/rust-base64`](https://github.com/marshallpierce/rust-base64)** — strict canonical bit validation and padding mode design
- **[`ulid/spec`](https://github.com/ulid/spec)** (Alizain Feerasta) — ULID binary layout and monotonic specification
- **[`ai/nanoid`](https://github.com/ai/nanoid)** (Andrey Sitnik) — unbiased bitmask rejection sampling

## Ecosystem Extractions

Prior implementations consolidated into `libcode`: `libftui` (Base64 and OSC 7 percent-encoding), `libzig/libself` (`base58btc.zig` and `did:key` framing), and `libzig/libfast` (`varint.zig` QUIC varints).

See the repository-root `ACKNOWLEDGMENT.md` for full attribution notes.
