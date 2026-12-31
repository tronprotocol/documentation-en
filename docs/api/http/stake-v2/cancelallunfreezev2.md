# /wallet/cancelallunfreezev2

Cancel all pending unfreeze requests on the account; pending portions go back to frozen state, matured portions are auto-withdrawn to balance.

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/CancelAllUnfreezeV2Servlet.java`
- Method: `POST`
- Contract: `protocol.CancelAllUnfreezeV2Contract`

## Request parameters

| Field | Type | Required | Description |
|---|---|---|---|
| `owner_address` | string | Yes | Account address |
| `Permission_id` | int32 | No | Multi-sig permission ID. See [Common conventions](../index.md#common-conventions) |
| `visible` | bool | No | Address format |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/cancelallunfreezev2 \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9"
}
'
```

## Response

If the account has no unfreeze entries, the node returns the following error.

```json
{"Error": "No unfreezeV2 list to cancel"}
```

When validation passes, returns an unsigned `protocol.Transaction`. Structure outline (`txID` / `ref_block_*` / `expiration` / `timestamp` / `raw_data_hex` semantics are the same as [`/wallet/createtransaction`](../tx-build-and-broadcast/createtransaction.md)):

```json
{
  "visible": false,
  "txID": "<computed from raw_data>",
  "raw_data": {
    "contract": [
      {
        "parameter": {
          "value": {
            "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9"
          },
          "type_url": "type.googleapis.com/protocol.CancelAllUnfreezeV2Contract"
        },
        "type": "CancelAllUnfreezeV2Contract"
      }
    ],
    "ref_block_bytes": "<reference block selected by trx.reference.block; default: solid>",
    "ref_block_hash":  "<reference block selected by trx.reference.block; default: solid>",
    "expiration":      "<head block timestamp + trx.expiration.timeInMilliseconds (default interval: 60_000 ms)>",
    "timestamp":       "<construction wall-clock time>"
  },
  "raw_data_hex": "<protobuf encoding of raw_data>"
}
```

### Error responses

| Trigger | Response |
|---|---|
| Request body exceeds [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413 or HTTP 200 with `Error` |
| Malformed JSON body | `{"Error": "INVALID JSON body"}` |
| Malformed URL-encoded form | `{"Error": "INVALID form body"}` |
| Protobuf field decoding fails | `{"Error": "<decoder message>"}` |
| `Permission_id` fails the 32-bit integer check | `{"Error": "invalid Permission_id: expect a 32-bit integer"}` |
| Chain parameter #77 `ALLOW_CANCEL_ALL_UNFREEZE_V2` is not `1`, or #70 `UNFREEZE_DELAY_DAYS` is `0` or less | `{"Error": "Not support CancelAllUnfreezeV2 transaction, need to be opened by the committee"}` |
| Decoded `owner_address` is invalid | `{"Error": "Invalid address"}` |
| Owner account does not exist | `{"Error": "Account[<address>] not exists"}` |
| The unfreeze list is empty | `{"Error": "No unfreezeV2 list to cancel"}` |
| Unexpected server error | `{"Error": "internal server error"}` |
