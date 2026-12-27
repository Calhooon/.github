<img alt="Calhooon: thin and correct. Five layers stacked with air between them: bedrock with one green line at the base, a metal plate, glass above it, and a single sheet of light on top." src="https://raw.githubusercontent.com/Calhooon/.github/main/profile/banner.jpg" width="100%">

**An open Rust stack for building on BSV, from the node's own rules up to a deployed, paid service.**

An application built on this stack should be thin and correct. What it believes about the chain (this coin can be spent, this transaction is mined, this payment was made) is kept true by a library below it, so the application does not have to work it out again.

## How the pieces fit

<img alt="The stack, layer by layer. At the base, bsv-script-lean: the node's own rules, written as a definition that runs. Above it, bsv-rs (keys, Script, transactions, BEEF and SPV), checked against those rules before every release. Then bsv-tracker (one word for each transaction) and chaintracks-cloudflare (the chain of block headers). Then the wallet (bsv-wallet-cli, bsv-wallet-toolbox-rs), sign-in and payment (bsv-middleware-cloudflare, bsv-middleware-rs) and the services (wallet storage, overlay, file storage, message box). On top, your application: thin and correct." src="https://raw.githubusercontent.com/Calhooon/.github/main/profile/stack.jpg" width="100%">

## What is here

Everything is built on `bsv-rs`. The table runs from the chain up to the application.

| You want to | Use | Crates |
|---|---|---|
| Know exactly what the node accepts | [bsv-script-lean](https://github.com/Calhooon/bsv-script-lean): the consensus rules of the bitcoin-sv node at v1.2.3 as a Lean 4 definition that runs, every rule cited to the node's source, with a harness that reports a disagreement as a witness transaction | (Lean 4) |
| Build, sign and verify transactions | [bsv-rs](https://github.com/Calhooon/bsv-rs): keys and cryptography, Script, transactions, BEEF and SPV, the BRC-100 wallet interface. No `unsafe`. Native and `wasm32`. Its Script interpreter is checked against the Lean definition before every release | [`bsv-rs`](https://crates.io/crates/bsv-rs) |
| Follow the chain of block headers | [chaintracks-cloudflare](https://github.com/Calhooon/chaintracks-cloudflare): a block header service on Cloudflare Workers | [`bsv-chaintracks-cloudflare`](https://crates.io/crates/bsv-chaintracks-cloudflare) |
| Know where a transaction stands | [bsv-tracker](https://github.com/Calhooon/bsv-tracker): one word for each transaction, derived only from the headers and proofs its host supplies | [`bsv-tracker`](https://crates.io/crates/bsv-tracker) |
| Run a wallet | [bsv-wallet-cli](https://github.com/Calhooon/bsv-wallet-cli): a self-hosted wallet and BRC-100 server in one binary, wire-compatible with MetaNet Client | [`bsv-wallet-cli`](https://crates.io/crates/bsv-wallet-cli) |
| Build a wallet into your own program | [bsv-wallet-toolbox-rs](https://github.com/Calhooon/bsv-wallet-toolbox-rs): storage, signing and services for a wallet, the Rust implementation of `@bsv/wallet-toolbox` | [`bsv-wallet-toolbox-rs`](https://crates.io/crates/bsv-wallet-toolbox-rs) |
| Keep a wallet's records on a server | [bsv-wallet-infra-cloudflare](https://github.com/Calhooon/bsv-wallet-infra-cloudflare): a wallet storage server on Cloudflare Workers, a self-hosted alternative to a hosted storage service | [`bsv-wallet-infra-cloudflare`](https://crates.io/crates/bsv-wallet-infra-cloudflare) |
| Put sign-in and payment on an HTTP service | [bsv-middleware-cloudflare](https://github.com/Calhooon/bsv-middleware-cloudflare) for Cloudflare Workers, [bsv-middleware-rs](https://github.com/Calhooon/bsv-middleware-rs) for any Rust server | [`bsv-middleware-cloudflare`](https://crates.io/crates/bsv-middleware-cloudflare), [`bsv-middleware-core`](https://crates.io/crates/bsv-middleware-core), [`bsv-middleware-rs`](https://crates.io/crates/bsv-middleware-rs) |
| Sell an API for micropayments | [bsv-agent-template](https://github.com/Calhooon/bsv-agent-template): a Worker with sign-in and payment already wired. Fork it and add your endpoint | (a template) |
| Pass messages between identities | [bsv-messagebox-cloudflare](https://github.com/Calhooon/bsv-messagebox-cloudflare): a message service on Cloudflare Workers | [`bsv-messagebox-cloudflare`](https://crates.io/crates/bsv-messagebox-cloudflare) |
| Store files by their content hash | [bsv-storage-cloudflare](https://github.com/Calhooon/bsv-storage-cloudflare): a UHRP file storage server on Cloudflare Workers | [`bsv-storage-cloudflare`](https://crates.io/crates/bsv-storage-cloudflare) |
| Run overlay services | [bsv-overlay-cloudflare](https://github.com/Calhooon/bsv-overlay-cloudflare): a Rust port of `@bsv/overlay-express` for Cloudflare Workers | [`bsv-overlay-engine`](https://crates.io/crates/bsv-overlay-engine), [`bsv-overlay-discovery`](https://crates.io/crates/bsv-overlay-discovery), [`bsv-overlay-cloudflare`](https://crates.io/crates/bsv-overlay-cloudflare) |

## How it is held to the truth

- **The node decides.** For what the chain accepts, the reference is the bitcoin-sv node at a pinned version, written down in `bsv-script-lean` as a definition that runs. The Script interpreter in `bsv-rs` is checked against it before every release.
- **The published standards decide the wire.** Each service is written to a BRC and to a named reference implementation, so that wallets and services written in other languages can talk to it. Each repository says which.
- **A difference is written down.** Where a piece knowingly answers differently from its reference, its repository says where and why: see `docs/DIVERGENCES.md` in `bsv-rs` and in `bsv-wallet-infra-cloudflare`.

## Where to start

- To build and sign transactions: `cargo add bsv-rs`.
- To run a wallet on your own machine: `cargo install bsv-wallet-cli`.
- To charge for an API: use `bsv-agent-template` as a template.

## State

Every crate is published on crates.io and is before 1.0. `bsv-rs` says what its 1.0 means in its `docs/NORTH-STAR.md`.

## Reporting a security problem

Privately, through "Report a vulnerability" on the repository's Security tab. Please do not open a public issue for it.

## Licence

Apache-2.0, MIT, or both, as each repository says. In `bsv-script-lean` the definition itself is under the Open BSV License Version 5, as material derived from the node, and its tooling is under Apache-2.0.
