> **This is a fork, not upstream.** The `xbt-patches` branch is
> [`bitcoindevkit/rust-esplora-client`](https://github.com/bitcoindevkit/rust-esplora-client) **v0.12.3**
> with one change: it also reads block headers of the Bitcoin BLAKE2b chain (XBT), which are 164 bytes from the
> activation height instead of 80 (`src/xbt.rs`, used by `get_header_by_hash` and `get_merkle_block`).
> Every changed line is marked `// FORTIS XBT`. Behaviour for 80-byte Bitcoin headers is unchanged. It is not
> proposed upstream; use [upstream](https://github.com/bitcoindevkit/rust-esplora-client) unless you need XBT.
> Not endorsed by the Bitcoin Dev Kit project. Used with the
> [`donaldevine/rust-lightning`](https://github.com/donaldevine/rust-lightning/tree/xbt-patches) and
> [`donaldevine/ldk-node`](https://github.com/donaldevine/ldk-node/tree/xbt-patches) forks by the
> [Fortis wallet](https://github.com/fortistechlabs/fortis).

# rust-esplora-client

Bitcoin Esplora API client library. Supports plaintext, TLS and Onion servers. Blocking or async.

<p>
    <a href="https://crates.io/crates/esplora-client"><img alt="Crate Info" src="https://img.shields.io/crates/v/esplora-client.svg"/></a>
    <a href="https://github.com/bitcoindevkit/rust-esplora-client/blob/master/LICENSE"><img alt="MIT Licensed" src="https://img.shields.io/badge/license-MIT-blue.svg"/></a>
    <a href="https://github.com/bitcoindevkit/rust-esplora-client/actions/workflows/cont_integration.yml"><img alt="CI Status" src="https://github.com/bitcoindevkit/rust-esplora-client/actions/workflows/cont_integration.yml/badge.svg?branch=release/0.12.x"></a>
    <a href='https://coveralls.io/github/bitcoindevkit/rust-esplora-client?branch=master'><img src='https://coveralls.io/repos/github/bitcoindevkit/rust-esplora-client/badge.svg?branch=master' alt='Coverage Status' /></a>
    <a href="https://docs.rs/esplora-client"><img alt="API Docs" src="https://img.shields.io/badge/docs.rs-esplora--client-green"/></a>
    <a href="https://blog.rust-lang.org/2022/08/11/Rust-1.63.0.html"><img alt="Rustc Version 1.63.0+" src="https://img.shields.io/badge/rustc-1.63.0%2B-lightgrey.svg"/></a>
    <a href="https://discord.gg/d7NkDKm"><img alt="Chat on Discord" src="https://img.shields.io/discord/753336465005608961?logo=discord"></a>
</p>

## Minimum Supported Rust Version (MSRV)

This library should compile with any combination of features with Rust 1.63.0.

To build with the MSRV you will need to pin dependencies:

```shell
bash ci/pin-msrv.sh
```
