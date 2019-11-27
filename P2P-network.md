[Libp2p](https://github.com/libp2p/rust-libp2p) is used to build the p2p layer for the simpleblockchain. These are the primary functions of this layer

* Setting up p2p network. This could be network among list of peers defined statically or peers can join/leave dynamically. There should be mechanism to get the list of peers connected to a node and to get the list of nodes in the network.
* This layer should also support messaging among the peers using publisher subscriber mechanism
* It should also support state/data sync-up among the nodes

### P2P network support
Statically defined peer list for the network. Peer discovery example in JS is given here, [peer discovery](https://github.com/libp2p/js-libp2p/tree/master/examples/discovery-mechanisms)

For dynamic peer discovery 

