---
layout: default
title: "Discreet Log Contract Oracles"
description: "What a discreet log contract oracle signs: an event outcome, not the contract. It need not know a contract exists."
permalink: /discreet-log-contract-oracles/
topic_page: true
---

# Discreet Log Contract Oracles

The [DLC introduction](https://github.com/discreetlogcontracts/dlcspecs/blob/master/Introduction.md) defines an oracle as an entity that signs messages in reaction to real-world events. Before the event, it advertises a public nonce, the R-value, that it will later use to sign. Its public key must be known in advance and does not have to be unique to the event. After the event, it releases a signed message over the outcome, using that nonce and key.

## What the oracle does not see

The introduction says oracle signatures can be used without an explicit request from the contract parties, and that this can let the parties hide traces of the contract from the oracle, depending on the implementation. [Bitcoin Optech](https://bitcoinops.org/en/topics/discreet-log-contracts/) says the oracle does not need to know the terms of the contract, or that a contract was made.

## What the oracle cannot sign twice

The introduction says an oracle cannot create two different signatures on two different outcomes of a single event without revealing its private key. Optech says an oracle that commits to a false result generates clear evidence of fraud. The introduction says the current version of the specification does not offer protection against a party colluding with an oracle.

A discreet log contract is the agreement the parties set up around that signature. The short definition is [What Are Discreet Log Contracts](/discreet-log-contracts/). Funding, the pre-signed payout, and the refund if the oracle never signs are on [How Discreet Log Contracts Work](/how-discreet-log-contracts-work/). Specs, talks, and implementations stay on the [directory](/).
