# /wallet/unfreezebalancev2

Initiate an unfreeze request (Stake 2.0). The waiting period is set by the chain parameter `UNFREEZE_DELAY_DAYS`. After maturity, withdraw via [`/wallet/withdrawexpireunfreeze`](withdrawexpireunfreeze.md).

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/UnFreezeBalanceV2Servlet.java`
- Method: `POST`
- Contract: `protocol.UnfreezeBalanceV2Contract`

## Request parameters

| Field | Type | Required | Description |
|---|---|---|---|
| `owner_address` | string | Yes | Unfreezing account address |
| `unfreeze_balance` | int64 | Yes | Positive amount in sun, up to the undelegated stake for the selected resource |
| `resource` | enum | No | `BANDWIDTH` (default) or `ENERGY`. `TRON_POWER` is also available when the new resource model is enabled. |
| `Permission_id` | int32 | No | Multi-sig permission ID. See [Common conventions](../index.md#common-conventions) |
| `visible` | bool | No | Address format |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/unfreezebalancev2 \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address":    "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "unfreeze_balance": 1000000000,
  "resource":         "ENERGY"
}
'
```

## Response

If the owner has no undelegated Stake 2.0 balance for Energy, the example request returns the following error.

```json
{"Error": "no frozenBalance(Energy)"}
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
            "owner_address":    "41dd791d6b49e190062d650e6a23c575510d35f2f9",
            "unfreeze_balance": 1000000000,
            "resource":         "ENERGY"
          },
          "type_url": "type.googleapis.com/protocol.UnfreezeBalanceV2Contract"
        },
        "type": "UnfreezeBalanceV2Contract"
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
| Protobuf decoding fails, including for an unknown `resource` name or number | `{"Error": "<decoder message>"}` |
| `Permission_id` fails the 32-bit integer check | `{"Error": "invalid Permission_id: expect a 32-bit integer"}` |
| Chain parameter #70 (`UNFREEZE_DELAY_DAYS`) is `0` or less | `{"Error": "Not support UnfreezeV2 transaction, need to be opened by the committee"}` |
| Decoded `owner_address` is invalid | `{"Error": "Invalid address"}` |
| Owner account does not exist | `{"Error": "Account[<address>] does not exist"}` |
| `resource = BANDWIDTH` but no corresponding freeze | `{"Error": "no frozenBalance(BANDWIDTH)"}` |
| `resource = ENERGY` but no corresponding freeze | `{"Error": "no frozenBalance(Energy)"}` |
| `resource = TRON_POWER` (with new resource model) but no corresponding freeze | `{"Error": "no frozenBalance(TronPower)"}` |
| `resource = TRON_POWER` but new resource model not enabled | `{"Error": "ResourceCode error.valid ResourceCode[BANDWIDTH、Energy]"}` |
| `unfreeze_balance` is zero, negative or greater than the available stake | `{"Error": "Invalid unfreeze_balance, [<n>] is error"}` |
| The account already has 32 pending unfreeze requests | `{"Error": "Invalid unfreeze operation, unfreezing times is over limit"}` |
| Unexpected server error | `{"Error": "internal server error"}` |
