---
layout: default
title: "How Discreet Log Contracts Work"
description: "How discreet log contracts work: a funding transaction, pre-signed outcomes, an oracle signature, and a refund if the oracle never signs."
permalink: /how-discreet-log-contracts-work/
topic_page: true
---

# How Discreet Log Contracts Work

A discreet log contract is set up by the parties, not by the oracle. The [DLC introduction](https://github.com/discreetlogcontracts/dlcspecs/blob/master/Introduction.md) says Thaddeus Dryja proposed the scheme. The parties cooperatively build and sign the contract transactions. The oracle signs a message about a real-world event. It does not have to be asked by the contract, which is why the contract can stay hidden from it.

## Funding and outcomes

The parties lock collateral in a funding transaction. The introduction defines that as an on-chain transaction whose contract output can be spent only by mutual consent. It may also pay change back if someone put in more than the collateral.

For each outcome they pre-sign a contract execution transaction, a CET. The introduction defines a CET as a transaction spending from the funding transaction whose outputs are that outcome's payout. The introduction's oracle signs the event outcome. It does not describe the oracle as signing the CET the parties build. Before the event the oracle publishes a one-time public nonce, the R-value, that it will later use to sign the outcome. Its public key is known in advance and does not have to be unique to the event.

The introduction calls the encryption of the CET signature an adaptor signature: an encryption of the signature on a CET, using a signature point of the oracle, such that decrypting it produces a valid signature. When the oracle publishes the outcome signature, the winning party decrypts their adaptor signature and can broadcast the CET. The introduction says interaction between the parties is required only during setup, and that a party can then close the contract unilaterally.

## If the oracle never signs

A refund transaction spends the funding output and returns each party's collateral. It is time-locked to after the expected event, and it is there for a faulty oracle that does not produce a signature. The introduction says the parties do not have to trust each other for execution. It also says the current specification does not protect a party against the other party colluding with the oracle.

## What the oracle cannot do quietly

The introduction says an oracle cannot sign two different outcomes for the same event without revealing its private key. [Bitcoin Optech](https://bitcoinops.org/en/topics/discreet-log-contracts/) describes the same property from the outside: an oracle that commits to a false result generates clear evidence of fraud.

The short definition is [What Are Discreet Log Contracts](/discreet-log-contracts/). The directory of specs and implementations is the [homepage](/).
