# GetTransactionSignWeight

Validate a partially-signed multi-sig transaction; returns the current accumulated weight and whether the threshold has been reached.

- Service: `Wallet` only

```protobuf
rpc GetTransactionSignWeight (Transaction) returns (TransactionSignWeight) {}
```

`raw_data.contract` must contain exactly one entry. If the contract count check fails, the node sets `result.code` to `OTHER_ERROR`.

Each supplied signature must be 65–68 bytes and pass strict ECDSA validation. The response omits `transaction` if there are multiple contracts, the signature count exceeds the chain limit, or a signature has an invalid length. Other validation failures still include `transaction`, so check `result.code` for the outcome.

See the corresponding HTTP endpoint at [/wallet/getsignweight](../../http/tx-build-and-broadcast/getsignweight.md).
