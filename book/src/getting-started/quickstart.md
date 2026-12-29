# Quickstart

This walkthrough covers encoding, strict error handling, zero-allocation buffer writing, variable-length integers, and sortable ID generation.

## Encoding & Strict Decoding

```fol
use std: pkg = {"std"};
use libcode: pkg = {"libcode"};

pro[] codec_demo(): non = {
    var payload: vec[u8] = .str_bytes("foobar");

    // Hex & Base64URL (unpadded)
    var hex_str: str = libcode::hex::encode([bor]payload);
    var url_str: str = libcode::base64::encode_url_no_pad([bor]payload);
    std::io::echo_str("hex=" + hex_str + " b64url=" + url_str);

    // Strict Base64 decode rejects non-zero trailing bits ("Zh==")
    var empty: vec[u8] = {};
    var _bad: vec[u8] = libcode::base64::decode("Zh==") || on(e) {
        std::io::echo_str("rejected: " + libcode::err_format([bor]e));
        [cln]empty
    };
    return;
};
```

## Zero-Allocation Buffer Appending (`*_into`)

When encoding into a pre-allocated frame or terminal escape buffer, use `encode_into` / `decode_into` to eliminate intermediate string allocations. If `decode_into` encounters malformed input mid-stream, it rolls `out` back to its entry length:

```fol
pro[] zero_alloc_demo(): non = {
    var raw: vec[u8] = .str_bytes("hello world");
    var cfg: libcode::Base64Config = libcode::base64::cfg_standard();

    var[mut] out: vec[u8] = .str_bytes("prefix:");
    libcode::base64::encode_into([mut, bor]out, [bor]raw, [bor]cfg);
    std::io::echo_str(.str_from_bytes(out));
    return;
};
```

## Variable-Length Integers

```fol
pro[] varint_demo(): non = {
    var[mut] wire: vec[u8] = {};
    var wrote: int = libcode::varint::quic_encode_into([mut, bor]wire, 494878333) || 0;
    var res: libcode::VarintResult = libcode::varint::quic_decode_canonical_at([bor]wire, 0) || on(e) {
        std::io::echo_str(libcode::err_format([bor]e));
        return;
    };
    std::io::echo_str("bytes=" + std::fmt::int_to_str(wrote)
        + " consumed=" + std::fmt::int_to_str(res.consumed));
    return;
};
```

## Sortable & Compact Identifiers

```fol
pro[] id_demo(): non = {
    // Monotonic RFC 9562 UUID v7
    var[mut] u7_clk: libcode::UuidV7Clock = libcode::uuid::v7_clock_new();
    var u7: libcode::Uuid = libcode::uuid::v7_monotonic([mut, bor]u7_clk) || libcode::uuid::nil();

    // Monotonic 26-char Crockford ULID
    var[mut] ulid_clk: libcode::UlidClock = libcode::ulid::clock_new();
    var ul: libcode::Ulid = libcode::ulid::new_monotonic([mut, bor]ulid_clk) || libcode::ulid::nil();

    // Unbiased 21-char URL-safe NanoID
    var nid: str = libcode::nanoid::generate();

    std::io::echo_str("uuid7=" + libcode::uuid::to_hyphenated([bor]u7));
    std::io::echo_str("ulid=" + libcode::ulid::to_str([bor]ul));
    std::io::echo_str("nanoid=" + nid);
    return;
};
```
