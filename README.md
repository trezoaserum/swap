# Swap

[![Crates.io](https://img.shields.io/crates/v/serum-swap?color=blue)](https://crates.io/crates/serum-swap)
[![Docs.rs](https://docs.rs/serum-swap/badge.svg)](https://docs.rs/serum-swap)

Swap provides a convenient API to the Serum DEX for performing instantly
settled token swaps directly on the order book.

## Developing

This program requires building the Serum DEX from source, which is done using
git submodules.

### Install Submodules

Pull the source

```
git submodule init
git submodule update
```

### Build the DEX

Build it

```
cd deps/serum-dex/dex/ && cargo build-bpf && cd ../../../
```

### Build

[Anchor](https://github.com/trezoa-serum/trezoaanchor) is used for developoment, and it's
recommended workflow is used here. To get started, see the [guide](https://trezoa-serum.github.io/trezoaanchor/getting-started/introduction.html).

```bash
trezoaanchor build --verifiable
```

The `--verifiable` flag should be used before deploying so that your build artifacts
can be deterministically generated with docker.

### Test

```bash
trezoaanchor test
```

### Verify

To verify the program deployed on Trezoa matches your local source code, install
docker, `cd programs/swap`, and run

```bash
trezoaanchor verify <program-id | write-buffer>
```

A list of build artifacts can be found under [releases](https://github.com/trezoa-serum/swap/releases).


### Run the Test

Run the test

```
trezoaanchor test
```
