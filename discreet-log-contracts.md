---
layout: default
title: "What Are Discreet Log Contracts"
description: "What discreet log contracts are: Bitcoin contracts settled on an oracle outcome. The oracle need not know the contract exists."
permalink: /discreet-log-contracts/
topic_page: true
---

# What Are Discreet Log Contracts

Discreet log contracts are a contract protocol in which two or more parties agree to exchange money based on the outcome of an event, as an oracle (or several oracles) determines that outcome. After the event, the oracle publishes a commitment to the outcome, and the winning party uses that commitment to claim the funds. The oracle does not need to know the terms of the contract, or that a contract was made. That description is [Bitcoin Optech's](https://bitcoinops.org/en/topics/discreet-log-contracts/).

## Why they can stay private

Optech says the transactions that create and settle the contract can be made indistinguishable from many other Bitcoin transactions, or they can be executed inside a Lightning channel. That is the privacy claim, and the efficiency claim, relative to other known oracle-based contract methods. Optech also says they are arguably more secure than earlier oracle-based methods, because an oracle that commits to a false result generates clear evidence of fraud. The word is arguably. This page does not drop it.

## The spelling

The name is spelled discreet, not discrete. Optech calls it a play on the discrete-log problem, which gives the protocol its security, and on the contract staying private. The spelling used by the idea's original author and by the DLC interoperability specification is discreet log contracts.

## What this page does not cover

The funding transaction, the pre-signed payout transaction, and the refund if the oracle never signs are on [How Discreet Log Contracts Work](/how-discreet-log-contracts-work/). Specs, talks, and implementations stay on the [directory](/).
