# ODIN Masternode Introduction

## What are Masternodes?
A Masternode is a specialized wallet/node that plays a specific part in ensuring the integrity of a coin network. 
One part of a being a Masternode is hosting an entire copy of the ledger for a cryptocurrency. The majority of wallets already do this, but this does help secure the network by verifying the history. The second part of being a Masternode is running specific cryptographic instructions to allow the use of the ZeroCoin/ZeroCash protocol.

The ZeroCoin/ZeroCash protocol is implemented in ODIN as zODIN. In simple terms, zODIN allows peer-to-peer value transfer anonymously by burning ODIN in exchange for a "ticket" that can be redeemed at a later date or transferred to another wallet. This history of that transaction is thus broken and creates an anonymous exchange.

#### [› More about ZeroCoin/ZeroCash](http://zerocash-project.org/paper)

## ODIN Masternodes

Masternodes on the ODIN network are similar to other cryptocurrencies with Masternode implementations. There are a couple prerequisites that must be accounted for before starting your own Masternode:

1. Each Masternode requires a collateral of 25,000 Ø;
2. Each Masternode must be available 24/7 with a limit of 1 hour connection loss;
3. Each Masternode must meet the minimum of 1 GB RAM, 20 GB Storage, and handle possibly 1 TB Bandwidth a month;

We recommend setting up a Virtual Private Server (*"VPS"*) to run a Masternode remotely. Some versions of Raspberry Pi may be suitable for running a Masternode but we cannot verify this currently.

#### [› Masternode Installation](/odinblockchain/wiki/wiki/Masternode-Installation)