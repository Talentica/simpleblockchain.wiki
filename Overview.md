## What is simpleblockchain

Simpleblockchain is a modular framework to build your own permissioned blockchain and build applications on top of that.
The framework is written in Rust programming language. User can write smart contracts in Rust using this framework. Examples of smart contracts could be cryptocurrency application or a game of battleship etc.

## Architectural components
These are the architecture components of the framework
* Networking component - Using p2p networking component, blockchain nodes communicate to each other.
Based on the functionality there are 3 types of nodes possible
  * Full node
  * Validator node
  * light node
  
  These nodes and their functionalities will be described in later section

* Storage component - The current implementation uses RocksDB object datastore to persist the blockchain state. Transactions in blocks are stored as [Patricia tree](https://github.com/ethereum/wiki/wiki/Patricia-Tree). The global blockchain state is also stored in another Patricia tree. Root hash of these are added to the block header.

  Block has this structure
\
  Block = block header + block data
\
  Block header = block number + prev block number + signer pub key + TODO (aggregated signature of validators)/consensus outcome + txn patricia tree root + state patricia tree root + custom data by smart contract/service (patricia tree root)
\
  Block data = block header + header signature + transactions + custom data by smart contract

Smart contract\
REST APIs\
Consensus\
Storage




## Modularity
Smart contract module\
Pluggable consensus\
Crypto library\
Keystore

## Processing
Transaction structure\
Serialization mechanism\
Network and messaging\
Block structure\
Consensus\
Finality and fork resolution

## Threat model/Possible attacks
Sybil attack
Replay attack
