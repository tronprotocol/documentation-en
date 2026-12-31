# BroadcastTransaction

Broadcast a signed transaction.

- Service: `Wallet` only

```protobuf
rpc BroadcastTransaction (Transaction) returns (Return) {}
```

Include exactly one entry in `raw_data.contract`. Omit `raw_data.auths` or leave it empty. If either check fails, the node returns `result = false` and `code = CONTRACT_VALIDATE_ERROR`.

See the corresponding HTTP endpoint at [/wallet/broadcasttransaction](../../http/tx-build-and-broadcast/broadcasttransaction.md).
