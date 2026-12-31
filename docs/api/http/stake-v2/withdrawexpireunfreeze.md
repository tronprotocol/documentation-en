# /wallet/withdrawexpireunfreeze

Withdraw matured unfreeze TRX to balance (Stake 2.0).

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/WithdrawExpireUnfreezeServlet.java`
- Method: `POST`
- Contract: `protocol.WithdrawExpireUnfreezeContract`

## Request parameters

| Field | Type | Required | Description |
|---|---|---|---|
| `owner_address` | string | Yes | Account address |
| `Permission_id` | int32 | No | Multi-sig permission ID. See [Common conventions](../index.md#common-conventions) |
| `visible` | bool | No | Address format |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/withdrawexpireunfreeze \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9"
}
'
```

## Response

If the account has no matured TRX to withdraw, the node returns the following error.

```json
{"Error": "no unFreeze balance to withdraw "}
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
          "type_url": "type.googleapis.com/protocol.WithdrawExpireUnfreezeContract"
        },
        "type": "WithdrawExpireUnfreezeContract"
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
| Protobuf field decoding fails | `{"Error": "<decoder message>"}` |
| `Permission_id` fails the 32-bit integer check | `{"Error": "invalid Permission_id: expect a 32-bit integer"}` |
| Chain parameter #70 (`UNFREEZE_DELAY_DAYS`) is `0` or less | `{"Error": "Not support WithdrawExpireUnfreeze transaction, need to be opened by the committee"}` |
| Decoded `owner_address` is invalid | `{"Error": "Invalid address"}` |
| Owner account does not exist | `{"Error": "Account[<address>] not exists"}` |
| No matured withdrawable unfreeze balance | `{"Error": "no unFreeze balance to withdraw "}` |
| Balance accumulation overflow | `{"Error": "<overflow message>"}` |
| Unexpected server error | `{"Error": "internal server error"}` |
