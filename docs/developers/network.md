# P2P Network Deep Dive

> This article focuses on how the P2P network works internally (architecture, block synchronization, and broadcast). For how to **configure** a node to discover peers and connect to a network (config.conf parameters, boot/seed nodes, active/passive peers), see [Connect to the TRON Network](../using_javatron/connecting_to_tron.md).

## Overview
A Peer-to-Peer (P2P) network is a distributed architecture where participants share a portion of their hardware resources, such as processing power, storage capacity, network connection capacity, printers, etc. These shared resources need to be provided services and content by the network, which can be accessed by other peers directly without going through an intermediate entity. Participants in this network are both providers and acquirers of service and content.

Unlike traditional Client/Server architectures, all nodes in a P2P network have equal status. While serving as a client, each node can also serve as a server to provide services to other nodes, which greatly improves the utilization of resources.


### Blockchain Network
P2P is the network layer in the blockchain structure. The main purpose of the network layer is to realize information broadcast, verification and communication between nodes. The blockchain network is essentially a P2P network, and each node can both receive and generate information. Nodes keep communication by maintaining common blockchain data.

As the foundation of the blockchain, the P2P network brings the following advantages to the blockchain:

* Prevent single-point attack
* High fault tolerance
* Better compatibility and scalability


### TRON Network
The architecture diagram of TRON is as follows:

![image](https://raw.githubusercontent.com/tronprotocol/documentation-en/master/images/network_architecture.png)

As the most fundamental module of TRON, the P2P network directly determines the stability of the entire blockchain network. The network module can be divided into the following four parts according to the function:

* Node Discovery
* [Node Connection](#peer-connection-management)
* [Block Synchronization](#block-synchronization)
* [Block and Transaction Broadcast](#block-and-transaction-broadcast)

The [p2p](https://github.com/tronprotocol/java-tron/tree/master/p2p) module in java-tron handles Kademlia and DNS-based node discovery, TCP connections, the transport handshake, and keep-alive. The framework's `core/net` package integrates with this module through `TronNetService` and handles the application handshake, peer state, message dispatch, block synchronization, and broadcast.

## Peer Connection Management

Peers complete two handshakes before exchanging blocks and transactions.

1. **Transport handshake.** The P2P module validates the network ID and the peer's endpoint.
2. **Application handshake.** Peers exchange `P2P_HELLO` messages to check the protocol version, genesis block, and chain state. If the message includes a `from` endpoint, its node ID must match the transport handshake. A periodic check disconnects peers that have not completed this step within 10 seconds of opening the channel.

Fast-forward nodes check that the active witness's `P2P_HELLO` signature is 65–68 bytes long before verifying it. They also check the signed timestamp to prevent replay attacks.

Inbound connections awaiting the transport handshake have [separate limits](../using_javatron/connecting_to_tron.md#number-of-node-connections).

When random peer disconnection is enabled and the node has reached its maximum number of connections, java-tron periodically frees a connection slot so that it can discover potentially better peers. Trusted peers are never selected. In the primary selection path, peers that are synchronizing in either direction are also excluded. If at least three eligible broadcast peers remain, java-tron sorts them by `blockRcvTime`—the time at which each peer last supplied a successfully processed block—and keeps the older half as candidates. It then makes a weighted random selection based on `lastInteractiveTime`, so peers that have been inactive for longer are more likely to be disconnected. This prevents a full connection table from being occupied indefinitely by peers that contribute little recent block data.

For received block inventory, `lastInteractiveTime` is updated only when a peer announces a block above the local head. Stale block inventory therefore cannot make a peer appear recently active.

## Block Synchronization

After completing the application handshake with the peer node, if the peer node's blockchain is longer than the local blockchain, the block synchronization process `syncService.startSync` will be triggered according to the longest chain principle. The message interaction during the synchronization process is as follows:

![image](https://raw.githubusercontent.com/tronprotocol/documentation-en/master/images/network_syncflow.png)

Node A sends its chain summary to node B in a `SYNC_BLOCK_CHAIN` message. Node B replies with a `BLOCK_CHAIN_INVENTORY` message containing the last block ID in the summary that matches its main chain, followed by up to 2,000 consecutive block IDs. The `remain_num` field counts the blocks beyond this list.

Node A queues the missing IDs and requests up to 100 blocks per peer in each `FETCH_INV_DATA` message. Node B returns each block in a `BLOCK` message. Node A processes the blocks asynchronously and resumes fetching as it frees queue capacity.

If `remain_num` is positive, node A can request the next inventory before it finishes fetching the current batch. Synchronization with node B completes when node A receives a valid inventory containing only one block ID that it already knows.

### Synchronization Limits and Resource Control

A `SYNC_BLOCK_CHAIN` request must contain 1 to 30 block IDs. A periodic check disconnects peers that take more than 10 seconds to return a chain inventory or a requested synchronization block.

A `BLOCK_CHAIN_INVENTORY` reply must start with an ID from the outstanding request's summary, list consecutive heights, and have a nonnegative `remain_num`.

When `remain_num` is zero, the last block must reach at least the height announced in `P2P_HELLO`.

To reduce retained heap usage during catch-up, java-tron stores pending synchronization blocks in its queues as a block ID plus serialized bytes instead of retaining a parsed `BlockCapsule`. The bytes are parsed again when the queued block is ready to be processed.

`node.maxPendingBlockSize` provides a global budget for new forward-progress synchronization requests. The available budget accounts for blocks requested across active peers, blocks just received, and blocks waiting to be processed. Retry requests for heights at or below the highest previously requested height may bypass this budget to avoid a synchronization deadlock, so the setting is not a strict upper bound on all in-flight blocks. Its default value is `500`; values outside the supported range of `50` to `2000` are clamped to the nearest bound.

### Blockchain Summary and List of Missing Blocks
Below will take several different block synchronization scenarios as examples to illustrate the generation of the blockchain summary and the lost block ID list. 

* Blockchain summary: An ordered list of block IDs generated by repeatedly halving the remaining distance to the end of the synchronization range.
* List of missing blocks: The peer returns the last block ID in the summary that matches its main chain, followed by consecutive block IDs and the number of remaining blocks.

#### Normal Synchronization Scene

Node A's head is at height 1018 and its latest solidified block is at height 1000. It sends a summary containing block IDs at heights 1000, 1010, 1015, 1017, and 1018.

Node B returns 1018, 1019, 1020, and 1021. Node A already has block 1018, so it requests blocks 1019, 1020, and 1021.

![image](https://raw.githubusercontent.com/tronprotocol/documentation-en/master/images/network_sync1.png)


#### Chain-Switching Scene

Node A can [switch to a longer branch](chainbase.md#rollback-when-forking) only if the common ancestor is at or above its latest solidified height.

Suppose node A sends the same summary, but node B follows a different branch.

Node B finds the last matching block in the summary at height 1015 and returns 1015, 1016', 1017', 1018', and 1019'. As shown below, node A already has 1016' and 1017' on a fork, so it requests only 1018' and 1019'.

![image](https://raw.githubusercontent.com/tronprotocol/documentation-en/master/images/network_sync2.png)

If the peers have already identified 1017' as a shared block, node A summarizes the fork up to that block. Its summary contains 1000, 1009, 1014, 1016', and 1017'.

Node B returns 1017', 1018', and 1019'. Node A requests 1018' and 1019'.

![image](https://raw.githubusercontent.com/tronprotocol/documentation-en/master/images/network_sync3.png)

## Block and Transaction Broadcast

A Super Representative broadcasts newly produced blocks, and a full node broadcasts transactions it accepts from users. Peers normally use the same inventory exchange to forward eligible blocks and transactions.

![image](https://raw.githubusercontent.com/tronprotocol/documentation-en/master/images/network_broadcastflow.png)

The types of messages involved include:

* `INVENTORY` - broadcast list: list of block or transaction ids
* `FETCH_INV_DATA` - the list data that the node needs to get: block or transaction id list
* `BLOCK` - block data
* `TRXS` - one or more transactions. `TRX` is valid as an inventory type, but a standalone `TRX` message is rejected.

Node A announces block or transaction IDs in an `INVENTORY` message. Node B queues the IDs it needs in `invToFetch` and requests the data with `FETCH_INV_DATA`. After checking that it announced the requested IDs to node B, node A replies with `BLOCK` or `TRXS`.

Node B immediately tries to fetch a new block from a peer that announced it and is not synchronizing. It prefers an idle peer but can also use one with pending transaction requests. If the peer disconnects, node B reuses any outstanding request for the same block from another peer or requeues the block if another source is available.

### Inbound Validation and Backpressure

Before accepting or forwarding broadcast data, java-tron applies validation and resource controls at the P2P boundary:

| Check | Behavior |
|---|---|
| Inventory type and duplicates | The inventory type in an `INVENTORY` or `FETCH_INV_DATA` message must be either `TRX` or `BLOCK`. Duplicate hashes within either message and duplicate transactions within a `TRXS` message cause the message to be rejected and the sending peer to be disconnected with `BAD_PROTOCOL`. The same applies to an empty list in any of these three message types. |
| Message size | Before decoding transactions, java-tron checks the batch size (up to 1,000 transactions in `TRXS`) and the encoded block size (up to 2,001,000 bytes). |
| Transaction inventory rate | The number of transaction IDs announced by each peer is limited by `node.maxTps`, which defaults to `1000` IDs per second. The limit is evaluated over a 10-second window and includes the IDs in the current message. A transaction `INVENTORY` message that would exceed the projected window limit is dropped. |
| Block inventory rate | Block inventory from each peer is limited by `node.maxBlockInvPerSecond`. The limit is enforced over a rolling 10-second window. With the default value of `10`, up to `100` block IDs are allowed in the window, including IDs in the current message. Values below `1` are raised to `1`. A block `INVENTORY` message that would exceed the window limit is dropped. |
| Transaction backpressure | If the transaction handling queues and transaction cache exceed `node.maxTrxCacheSize`, new transaction inventory announcements are dropped until capacity becomes available. The default is `50000`; values below `2000` are raised to `2000`. |
| Transaction batch validation | Each transaction in `TRXS` must contain exactly one contract, and each signature must be 65–68 bytes. If either check fails during batch validation, the node rejects the entire batch and disconnects the sender with `BAD_TX`. |
| Individual transactions | java-tron skips transactions with nonempty `raw_data.auths`. It removes unknown top-level fields and clears `ret` from each remaining transaction, then skips any that still exceed 500 KiB. |
| Protobuf normalization | The parser discards unknown fields in handshake and inventory messages. For received blocks, java-tron removes unknown fields from `Block` and `BlockHeader` and trims witness signatures longer than 65 bytes to their first 65 bytes. |
| Block validation | Broadcast and synchronization blocks must have a valid Merkle root. Each transaction must contain exactly one contract and occupy at least 80 serialized bytes. Before forwarding a broadcast block, java-tron also checks that the witness is active and verifies the block signature. An invalid Merkle root or signature at this stage disconnects the peer with `BAD_BLOCK`. |

At block admission, `Manager` uses the [committed witness permissions](chainbase.md#rollback-when-receiving-blocks) to verify signatures on synchronization blocks and recheck those on broadcast blocks.

## Summary
In java-tron, `p2p` discovers peers and maintains connections. Once the application handshake succeeds, `core/net` uses chain summaries to synchronize missing blocks and inventory messages to announce new blocks and transactions.
