Node architecture looks like

***
![Layered Architecture](https://github.com/pdmendki/simpleblockchain/blob/master/Layered%20Architecture.svg)
***
This document lists down the literature survey links for every layer

##  Frameworks for P2P layer
How blockchain uses P2P network, is explained here
[P2P Network Introduction](https://bitcoin.org/en/p2p-network-guide#introduction) and [this presentation](http://itcourses.eu/files/blockchainseminar/p2p_in_blockchain.pdf)

[Libp2p](https://github.com/libp2p) provides p2p implementation in multiple languages. This has been widely used by projects like [Exonum](https://github.com/exonum/exonum), [Substrate](https://github.com/paritytech/substrate).

Types of messages between nodes
* Propose a new transaction (valid state change)
* Propose a new block

##  Storage
Rocksdb (https://github.com/facebook/rocksdb) is used to persist the data locally in nodes.
This has been used by blockchain implementations like libra and exonum.
Rust bindings are available for rocksdb (https://github.com/rust-rocksdb/rust-rocksdb)

##  Consensus
Set of consensus algorithms can be implemented, we are going to start with these two
* Proof of Authority (PoA)
* Practical Byzantine Fault Tolerance - PBFT (http://pmg.csail.mit.edu/papers/osdi99.pdf)

##  Application Layer
Application layer will consume the REST APIs to interact with the blockchain.