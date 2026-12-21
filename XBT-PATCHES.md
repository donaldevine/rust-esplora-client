# XBT patches to rust-esplora-client

`xbt-patches` is [`bitcoindevkit/rust-esplora-client`](https://github.com/bitcoindevkit/rust-esplora-client)
**v0.12.3** with one change: block headers of the Bitcoin BLAKE2b chain (XBT), which are 164 bytes from the
activation height instead of 80, are accepted. Bytes 0..80 are parsed as a normal `Header`; the block's id comes
from the index (the hash asked for), never from `Header::block_hash`. 80-byte Bitcoin headers behave as before.

## Changes

| Crate | File | Function / item | Reason |
|---|---|---|---|
| esplora-client | `src/xbt.rs` (new), `src/lib.rs` (`mod xbt`) | `header_from_bytes`, `merkle_block_from_bytes`, tests `parses_80_and_164_byte_headers`, `merkle_block_164_byte_header` | Headers of 80 or 164 bytes (the `Header` is bytes 0..80; any other length is `Error::InvalidResponse`). A merkle block proof is read with whichever header length makes its partial merkle tree commit to the header's merkle root (else the 80-byte reading's result, as upstream). Fixtures from regtest Knots. |
| esplora-client | `src/blocking.rs`, `src/async.rs` | `get_header_by_hash`, `get_merkle_block`; `get_response_hex`, `get_opt_response_hex` (`#[allow(dead_code)]`) | Parse through `crate::xbt`. Signatures unchanged; callers take the id from the hash they asked for or from the transaction's status. The two hex helpers are now unused |

## Running the tests

```
cargo test --features blocking,async --lib xbt::     # no server needed
```
