---
title: "Discreet Log Contracts"
description: "Discreet log contracts are Bitcoin contracts settled on an oracle's outcome. The oracle need not know the contract exists; on-chain it can look ordinary."
permalink: /
---

# Discreet Log Contracts

## What are Discreet Log Contracts?

Discreet log contracts (DLCs) are Bitcoin contracts in which two or more parties exchange money based on an event an oracle attests to. After the event, the oracle publishes a commitment to the outcome, and the winning party uses that commitment to claim the funds. The oracle does not need to know the contract terms, or that a contract was made. The transactions that create and settle the contract can look like ordinary Bitcoin transactions, or they can settle inside a Lightning channel.

The name is spelled *discreet*, not *discrete*: a play on the discrete-log problem and on the contract staying private. Tadge proposed the scheme in the original DLC paper.

Two longer notes on this site: [What Are Discreet Log Contracts](https://dlc.wiki/discreet-log-contracts/) and [How Discreet Log Contracts Work](https://dlc.wiki/how-discreet-log-contracts-work/).

## Where to start

Read [the whitepaper](https://adiabat.github.io/dlc.pdf) first if you're comfortable with cryptography. Otherwise start with the [Introduction to Discreet Log Contracts](https://github.com/discreetlogcontracts/dlcspecs/blob/master/Introduction.md) on GitHub for intuition. For protocol implementations, the [dlc-specs repo](https://github.com/discreetlogcontracts/dlcspecs) is the canonical reference.

The short definition is [What Are Discreet Log Contracts](https://dlc.wiki/discreet-log-contracts/). Funding, the pre-signed payout, and the refund if the oracle never signs are on [How Discreet Log Contracts Work](https://dlc.wiki/how-discreet-log-contracts-work/). What the oracle signs, and why it need not know the contract exists, is on [Discreet Log Contract Oracles](https://dlc.wiki/discreet-log-contract-oracles/).

This list tracks specs, libraries, oracle implementations, and tools in the DLC ecosystem.

## Reading
* [Introduction to Discreet log contracts](https://github.com/discreetlogcontracts/dlcspecs/blob/master/Introduction.md)
* [Discreet log contracts @ MIT](https://dci.mit.edu/smart-contracts)
* [Discreet Log Contracts: invisible smart contracts on the Bitcoin blockchain](https://medium.com/@gertjaap/discreet-log-contracts-invisible-smart-contracts-on-the-bitcoin-blockchain-cc8afbdbf0db)
* [P2P Protocol Based Crypto Asset Derivative Settled in Bitcoin on Discreet Log Contracts](https://medium.com/crypto-garage/p2p-protocol-based-crypto-asset-derivative-settled-in-bitcoin-on-discreet-log-contracts-13c823448ae8)
* [Discreet Log Contracts Part 1: What is a Discreet Log Contract?](https://web.archive.org/web/20241226172219/https://suredbits.com/discreet-log-contracts-part-1-what-is-a-discreet-log-contract/)
* [Discreet Log Contracts Part 2: How They Work](https://web.archive.org/web/20241005223714/https://suredbits.com/discreet-log-contracts-part-2-how-they-work-adaptor-version/)
* [Discreet Log Contracts Part 3: Why They Are Great](https://web.archive.org/web/20241209121312/https://suredbits.com/discreet-log-contracts-part-3-why-they-are-great/)
* [Discreet Log Contracts Part 4: Security and Trust Model](https://web.archive.org/web/20241005230741/https://suredbits.com/discreet-log-contracts-part-4-security-and-trust-model/)
* [skew. & Crypto Garage trade peer-to-peer Bitcoin-settled S&P500 derivatives](https://medium.com/crypto-garage/skew-crypto-garage-trade-peer-to-peer-bitcoin-settled-s-p500-derivatives-f9958db011dd)
* [Crypto Hedging With Discreet Log Contracts](https://web.archive.org/web/20241005220758/https://suredbits.com/crypto-hedging-with-discreet-log-contracts/)
* [Discreet Log Contract Demonstration](https://web.archive.org/web/20241113031007/https://suredbits.com/discreet-log-contract-demonstration/)
* [DLC by Optech](https://bitcoinops.org/en/topics/discreet-log-contracts/)
* [Discreet Log Contract by River](https://river.com/learn/terms/d/discreet-log-contract-dlc/)
* [DLC on Lightning](https://medium.com/crypto-garage/dlc-on-lightning-cb5d191f6e64)
* [A Layperson's Guide to Discreet Log Contracts](https://atomic.finance/blog/discreet-log-contracts/)
* [Bitcoin Oracle Contracts: Discreet Log Contracts in Practice](https://ieeexplore.ieee.org/document/9805512)
* [Oracle-based Conditional payments on Bitcoin](https://blog.lnmarkets.com/oracle-based-conditionnal-payment-on-bitcoin-2/)
* [DLCVM: Generalized, Unboundedly Scalable Computation on Bitcoin](https://web.archive.org/web/20240303192914/https://dlcvm.tiiny.site/)
* [DLCtix: ticketed DLCs](https://github.com/conduition/dlctix) - Ticketed Discreet Log Contracts (DLCs) to enable instant buy-in for wager-like contracts on Bitcoin. 

## Talks and podcasts

* [Tadge Dryja at Dev++ 2017](https://www.youtube.com/watch?v=FU-rA5dkTHI)
* [Tadge Dryja on MIT OpenCourseWare](https://www.youtube.com/watch?v=P6AX8KdXAts)
* [Tadge Dryja at the MIT Bitcoin Expo 2020](https://livestream.com/accounts/2261474/events/9019383/videos/202643580) (starts at 49:26)
* [https://www.youtube.com/watch?v=a3rsFRLUQK0](https://www.youtube.com/watch?v=a3rsFRLUQK0)
* [DLCs - Programmable Real World Events - Bitcoin 2022](https://www.youtube.com/watch?v=w7uoFXsAR6Y)
* [What you should know about bitcoin DLCs - Stephan Livera podcast](https://stephanlivera.com/episode/219/)
* [Discreet Log Contracts - Bitcoin Explained](https://podcasts.google.com/feed/aHR0cHM6Ly9uYWRvYnRjLmxpYnN5bi5jb20vcnNz/episode/YTc0ZGY5MzEtMDE3Yy00ZTQ2LTkzNjgtZTQ2N2JmZDQxYWQz)
* [Getting to the Bottom of Discreet Log Contracts](https://podcasts.google.com/feed/aHR0cHM6Ly9hbmNob3IuZm0vcy83MmNhYmJlOC9wb2RjYXN0L3Jzcw/episode/NmE0YzVlNWYtYmJhYi00NjUyLWI1ZTItNzA2MjFkYmJmM2Yx)
* [DLCs are on Bitcoin! New Functionality & Potential (Ben Carman)](https://podcasts.google.com/feed/aHR0cHM6Ly9hbmNob3IuZm0vcy84MGQ1Y2ZjL3BvZGNhc3QvcnNz/episode/MjBhZTJkZDgtODI1ZC00NzNkLWE5NTktMTE5N2MxNWQzN2U4)
* [Shehzan Maredia on Building Lava, Bitcoin-Native Borrowing, and Improving Self-Custody UX](https://www.stacksats.how/podcasts/e107-shehzan-maredia-on-building-lava-bitcoin-native-borrowing-and-improving-self-custody-ux) 

## Specs
* [dlc-specs](https://github.com/discreetlogcontracts/dlcspecs)
* [whitepaper](https://adiabat.github.io/dlc.pdf)


## Implementations 
* [dlc-fast-prototyping](https://github.com/alfonzii/dlc-fast-prototyping)![stars](https://img.shields.io/github/stars/alfonzii/dlc-fast-prototyping.svg?style=social) - Lightweight framework for fast prototyping and benchmarking of Discreet Log Contracts (DLCs) on Bitcoin
* [NDLC](https://github.com/dgarage/NDLC)![stars](https://img.shields.io/github/stars/dgarage/NDLC.svg?style=social). DLC implementation by Nicolas Dorier
* [rust-dlc](https://github.com/p2pderivatives/rust-dlc)![stars](https://img.shields.io/github/stars/p2pderivatives/rust-dlc?style=social), Rust library for working with Discreet Log Contracts 
* [cfd-dlc](https://github.com/p2pderivatives/cfd-dlc)![stars](https://img.shields.io/github/stars/p2pderivatives/cfd-dlc?style=social), Library for creating and managing Discreet Log Contracts (DLC) 
* [bitcoin-s](https://github.com/bitcoin-s/bitcoin-s)![stars](https://img.shields.io/github/stars/bitcoin-s/bitcoin-s.svg?style=social), Bitcoin Implementation in Scala 
* [node-dlc](https://github.com/AtomicFinance/node-dlc)![stars](https://img.shields.io/github/stars/AtomicFinance/node-dlc.svg?style=social), Bitcoin DLC Protocol in Node.js runtime
* [javascript-dlc](https://github.com/PrivAtlas/javascript-dlc)![stars](https://img.shields.io/github/stars/PrivAtlas/javascript-dlc.svg?style=social) - Javascript library for working with Discreet Log Contracts and Lightning Network
* [P2P Derivatives-Client](https://github.com/p2pderivatives/p2pderivatives-client)![stars](https://img.shields.io/github/stars/p2pderivatives/p2pderivatives-client.svg?style=social), Bitcoin DLC Protocol Implementation in Typescript
* [P2P Derivatives DLC](https://github.com/p2pderivatives/dlc)![stars](https://img.shields.io/github/stars/p2pderivatives/dlc.svg?style=social), Bitcoin DLC Protocol Implementation in Go
* [Maia](https://github.com/comit-network/maia)![stars](https://img.shields.io/github/stars/comit-network/maia.svg?style=social), A library for CFDs on Bitcoin which uses DLCs
* [Schnorr related examples](https://github.com/yuntai/schnorr-examples)![stars](https://img.shields.io/github/stars/yuntai/schnorr-examples?style=social),Schnorr, BN, MuSig, discreet log contracts in Phyhton
* [Dart DLC](https://github.com/Horus-Org/dart-dlc)![stars](https://img.shields.io/github/stars/Horus-Org/dart-dlc?style=social), A Dart Library for DLCs
* [Docker DLC](https://github.com/Horus-Org/docker-dlc/)![stars](https://img.shields.io/github/stars/Horus-Org/docker-dlc?style=social) -  Docker source for DLCs
* [DLC Dev Kit](https://github.com/bennyhodl/dlcdevkit)![stars](https://img.shields.io/github/stars/bennyhodl/dlcdevkit?style=social)  - Application tooling for dlc contracts
* [dlc-btc-lib](https://web.archive.org/web/20251115134545/https://github.com/DLC-link/dlc-btc-lib), Library for interacting with DLC.Link smart contracts and the Bitcoin blockchain
* [dlc-solidity](https://github.com/DLC-link/dlc-solidity)![stars](https://img.shields.io/github/stars/DLC-link/dlc-solidity?style=social), EVM compatible smart contracts and examples for the DLC.Link system
* [cbtc-lib](https://github.com/DLC-link/cbtc-lib)![stars](https://img.shields.io/github/stars/DLC-link/cbtc-lib?style=social), A library of helper functions to Mint, Burn, and Transfer CBTC tokens on the Canton Network
* [canton-lib](https://github.com/DLC-link/canton-lib)![stars](https://img.shields.io/github/stars/DLC-link/canton-lib?style=social), Public Canton related Rust library
* [Taproot DLC Bridge](https://github.com/Avecci-Claussen/Taproot-based_Discreet_Log_Contracts)![stars](https://img.shields.io/github/stars/Avecci-Claussen/Taproot-based_Discreet_Log_Contracts?style=social), Trustless atomic swap bridge between Bitcoin and Fractal Bitcoin using Taproot-based DLCs
- [sibyls](https://github.com/briefgaming/sibyls) - oracle implementation for numeric discreet log contracts
- [ddk-ffi](https://github.com/bennyhodl/ddk-ffi) - Rust bindings for dlcdevkit and rust-dlc in Node, browsers, and React Native

## Applications 
* [10101](https://github.com/get10101/10101)![stars](https://img.shields.io/github/stars/get10101/10101?style=social), lightning and DLC wallet with trading derivatives
* [P2PDerivatives client ](https://github.com/p2pderivatives/p2pderivatives-client)![stars](https://img.shields.io/github/stars/yuntai/schnorr-examples?style=social), Infrastructure for DLCs
* [Itchy Sats](https://github.com/itchysats/itchysats)![stars](https://img.shields.io/github/stars/yuntai/schnorr-examples?style=social), CFD trading on Bitcoin - non-custodial, peer-to-peer, Bitcoin only enabled by DLCs
* [Atomic Finance](https://atomic.finance/), Yield on-chain with DLCs
* [Lava](https://www.lava.xyz/),  Self custody with Bitcoin and DLCs
* [Kruut](https://krutt.fi/), Hedge against Hype
* [DLC Markets](https://dlcmarkets.com/) -  Trustless OTC derivatives trading 
* [Sovereign Citadel Terminal](https://github.com/hamzajapan/Sovereign-Citadel-Terminal)![stars](https://img.shields.io/github/stars/hamzajapan/Sovereign-Citadel-Terminal?style=social), Bitcoin-native financial OS with non-custodial DLC trading and AI risk agents
* [BlockOracle BTC](https://github.com/barboss2000/blockoracle-btc)![stars](https://img.shields.io/github/stars/barboss2000/blockoracle-btc?style=social), Decentralized prediction game on Bitcoin L1 using DLCs and Taproot
- [dlctix](https://github.com/tee8z/dlctix)![stars](https://img.shields.io/github/stars/tee8z/dlctix.svg?style=social) - Ticketed Discreet Log Contracts to enable instant buy-in for wager-like contracts on Bitcoin.
- [SatsHedgeZero](https://github.com/patrickdugan/SatsHedgeZero)![stars](https://img.shields.io/github/stars/patrickdugan/SatsHedgeZero.svg?style=social) - Non-custodial Lightning DLC DEX for BTC/USD derivatives settled on Bitcoin.


## Oracles
* [suredbits oracle explorer](https://web.archive.org/web/20230921092459/https://oracle.suredbits.com/),
* [krystal bull](https://github.com/bitcoin-s/krystal-bull)![stars](https://img.shields.io/github/stars/bitcoin-s/krystal-bull?style=social), a full featured DLC Oracle
* [dlc-oracle-nodejs](https://github.com/mit-dci/dlc-oracle-nodejs)![stars](https://img.shields.io/github/stars/mit-dci/dlc-oracle-nodejs?style=social),  A library for making Discreet Log Contracts oracles in NodeJS 
* [sibyls](https://web.archive.org/web/20250414004600/https://github.com/lava-xyz/sibyls), an oracle implementation for numerical events based on rust-dlc
* [p2pderivatives-oracle](https://github.com/p2pderivatives/p2pderivatives-oracle)![stars](https://img.shields.io/github/stars/p2pderivatives/p2pderivatives-oracle?style=social), and oracle implementation for numerical event written in golang
* [Cassandra (conduition.io oracle)](https://conduition.io/code/cassandra/)
* [kormir](https://github.com/bennyhodl/kormir)![stars](https://img.shields.io/github/stars/bennyhodl/kormir.svg?style=social), a basic DLC Oracle written in rust.
* [tee8z/noaa-oracle](https://github.com/tee8z/noaa-oracle) - NOAA data oracle, queryable from browser and can attest to events for a Bitcoin DLC in dlctix style
* [Pythia](https://github.com/dlc-markets/pythia)![stars](https://img.shields.io/github/stars/dlc-markets/pythia?style=social), Rust implementation of p2p-derivative-oracle for DLC trading
* [Mycelia Signal](https://github.com/jonathanbulkeley/Mycelia-Signal-Sovereign-Oracle)![stars](https://img.shields.io/github/stars/jonathanbulkeley/Mycelia-Signal-Sovereign-Oracle?style=social), Sovereign oracle protocol with DLC attestations over Lightning sats and USDC on Base
* [pow-attest](https://attest.powforge.dev), GitHub event oracle (PR-merged / issue-closed) emitting BIP-340 Schnorr attestations; `/announcement` endpoint exposes R-point + outcome_hash for DLC CET adaptor signing; PoW-gated, no account; oracle pubkey `2bc78390c94d8bbb96ac3e6940462ba2812418d871e701c1a845fdb1dfd4a0e5`

## Community 
* [dlc-dev mailing list](https://mailmanlists.org/mailman/listinfo/dlc-dev)
* [Lightning Dev Kit discord DLC chat](https://discord.gg/5AcknnMfBw)
* [DLC telegram group](https://t.me/BitcoinDLCs)

## Related Resources

To explore other aspects of the Bitcoin and freedom tech ecosystem, check out these additional resource directories:
- [nostr.net](https://www.nostr.net) - A complete guide to Nostr - projects, implementations, developer tools and all other resources
- [liquidnetwork.wiki](https://liquidnetwork.wiki) - A curated list of Liquid Network resources, libraries, tools and applications
- [pubky.tech](https://pubky.tech) - Pubky, an open protocol for censorship resistant web applications
- [dlc.wiki](https://www.dlc.wiki) - Everything you need to know about Discreet Log Contracts
- [ungovernable.tech](https://ungovernable.tech) - A collection of resources on encryption, privacy tools, and decentralized technologies
- [lightning-network.tech](https://www.lightning-network.tech/)  - Essential tools, guides, and communities for Bitcoin Lightning Network node operators.
- [ark-protocol.com](https://ark-protocol.com) - A directory of Ark protocol resources, libraries, tools and applications


## Contributing

If you'd like to add something to this list, please submit a [Pull Request on GitHub](https://github.com/aljazceru/discreet-log-contracts).

This directory is maintained by [aljaz](https://disobey.dev/contact/). Your contributions help keep this information up-to-date and valuable.

## Contributors

<a align="center" href="https://github.com/aljazceru/discreet-log-contracts/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=aljazceru/discreet-log-contracts"/>
</a>
