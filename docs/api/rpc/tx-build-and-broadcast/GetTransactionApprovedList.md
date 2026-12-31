# GetTransactionApprovedList

Return the transaction's signing addresses after validating all signatures against the account's current permissions. If validation fails, return an error without an approved-address list.

- Service: `Wallet` only

```protobuf
rpc GetTransactionApprovedList (Transaction) returns (TransactionApprovedList) {}
```

`raw_data.contract` must contain exactly one entry. If the contract count check fails, the node sets `result.code` to `OTHER_ERROR`.

This method follows the same rules as [`GetTransactionSignWeight`](GetTransactionSignWeight.md) for strict signature validation and for returning `transaction` on failure.

See the corresponding HTTP endpoint at [/wallet/getapprovedlist](../../http/tx-build-and-broadcast/getapprovedlist.md).
