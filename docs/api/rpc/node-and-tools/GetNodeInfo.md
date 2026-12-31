# GetNodeInfo

Return this node's status, version, CPU, memory, thread/JVM/OS information, latest block, and peer statistics.

- Service: `Wallet` only

```protobuf
rpc GetNodeInfo (EmptyMessage) returns (NodeInfo) {}
```

In `peerInfoList`, `isActive` is `true` for outbound connections and `false` for inbound connections. `needSyncFromPeer` indicates whether this node needs to sync blocks from the peer. `needSyncFromUs` indicates the reverse. `syncFlag` reflects whether the peer has disconnected and is normally `false` for listed peers.

The node no longer checks for deadlocks when serving this request. In `machineInfo`, the default `deadLockThreadCount` of `0` and an empty `deadLockThreadInfoList` do not rule out a deadlock.

See the corresponding HTTP endpoint at [/wallet/getnodeinfo](../../http/node-and-tools/getnodeinfo.md).
