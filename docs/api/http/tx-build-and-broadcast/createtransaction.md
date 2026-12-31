# /wallet/createtransaction

Create an unsigned TRX transfer transaction (`TransferContract`).

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/TransferServlet.java`
- Method: `POST`
- Contract: `protocol.TransferContract` (`balance_contract.proto`)

## Request parameters

| Field | Type | Required | Description |
|---|---|---|---|
| `owner_address` | string | Yes | Sender address |
| `to_address` | string | Yes | Recipient address |
| `amount` | int64 | Yes | Amount in sun (1 TRX = 1e6 sun) |
| `Permission_id` | int32 | No | Multi-sig permission ID. See [Common conventions](../index.md#common-conventions) |
| `extra_data` | string | No | Written into `raw_data.data`; plain text when `visible=true`, hex when `visible=false` |
| `visible` | bool | No | Address format |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/createtransaction \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "to_address":    "4192ad11c1bf16b3b14b0bd6b5c7e2db73a0b5e83a",
  "amount":        1000000
}
'
```

## Response

Returns an unsigned `protocol.Transaction` (with `txID`, `raw_data`, `raw_data_hex`; `signature` is empty). Response example (real Nile capture):

```json
{
  "visible": false,
  "txID": "6303c7639f591407ef9f34a7ac8c9c9a21151f5a6af21924502515734fc267ab",
  "raw_data": {
    "contract": [
      {
        "parameter": {
          "value": {
            "amount":        1000000,
            "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9",
            "to_address":    "4192ad11c1bf16b3b14b0bd6b5c7e2db73a0b5e83a"
          },
          "type_url": "type.googleapis.com/protocol.TransferContract"
        },
        "type": "TransferContract"
      }
    ],
    "ref_block_bytes": "2927",
    "ref_block_hash":  "939ece39d08a7abe",
    "expiration":      1777447527000,
    "timestamp":       1777447470038
  },
  "raw_data_hex": "0a0229272208939ece39d08a7abe40d8c483c1dd335a67080112630a2d747970652e676f6f676c65617069732e636f6d2f70726f746f636f6c2e5472616e73666572436f6e747261637412320a1541dd791d6b49e190062d650e6a23c575510d35f2f912154192ad11c1bf16b3b14b0bd6b5c7e2db73a0b5e83a18c0843d70d68780c1dd33"
}
```

> These fields vary with construction time. `ref_block_bytes` / `ref_block_hash` use `trx.reference.block`: `solid` (the default) selects the latest solidified block; other values, including `head`, select the head block. `expiration` is the head block timestamp plus `trx.expiration.timeInMilliseconds` (default `60_000` ms). The transaction `timestamp` independently records the construction wall-clock time. `raw_data_hex` is the protobuf encoding of `raw_data`; `txID` is its SHA256 hash, which is signed. Other transaction-construction endpoints use the same reference-block and timestamp rules.

### Error responses

| Trigger | Response |
|---|---|
| Request body exceeds [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413 or HTTP 200 with `Error` |
| Malformed JSON or a non-object JSON value | `{"Error": "INVALID JSON body"}` |
| Field type mismatch or address decoding failure | `{"Error": "<decoder message>"}` |
| `Permission_id` fails the 32-bit integer check | `{"Error": "invalid Permission_id: expect a 32-bit integer"}` |
| `extra_data` cannot be decoded as hex when `visible=false` | `{"Error": "internal server error"}` |
| Decoded `owner_address` is not a valid 21-byte address | `{"Error": "Invalid ownerAddress!"}` |
| Decoded `to_address` is not a valid 21-byte address | `{"Error": "Invalid toAddress!"}` |
| `to_address == owner_address` | `{"Error": "Cannot transfer TRX to yourself."}` |
| `owner_address` does not exist on chain | `{"Error": "Validate TransferContract error, no OwnerAccount."}` |
| `amount <= 0` | `{"Error": "Amount must be greater than 0."}` |
| `to_address` is a contract and the `ForbidTransferToContract` proposal is enabled | `{"Error": "Cannot transfer TRX to a smartContract."}` |
| `to_address` is a v1 contract, `AllowTvmCompatibleEvm` is enabled, and `ForbidTransferToContract` is disabled | `{"Error": "Cannot transfer TRX to a smartContract which version is one. Instead please use TriggerSmartContract "}` |
| Insufficient balance for `amount + fee` (when the receiver is a new account, `fee` includes the account creation fee set by the chain parameter `getCreateNewAccountFeeInSystemContract`, in sun) | `{"Error": "Validate TransferContract error, balance is not sufficient."}` |
| `amount + fee` or the recipient's new balance overflows `int64` | `{"Error": "long overflow"}` |
| Unexpected server error | `{"Error": "internal server error"}` |
