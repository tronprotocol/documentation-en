# /wallet/undelegateresource

Undelegate resources (Stake 2.0) and reclaim the delegated amount.

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/UnDelegateResourceServlet.java`
- Method: `POST`
- Contract: `protocol.UnDelegateResourceContract`

## Request parameters

| Field | Type | Required | Description |
|---|---|---|---|
| `owner_address` | string | Yes | Delegator address |
| `receiver_address` | string | Yes | Receiver address |
| `balance` | int64 | Yes | Positive amount in sun, up to the unlocked balance for this resource |
| `resource` | enum | No | `BANDWIDTH` / `ENERGY` |
| `Permission_id` | int32 | No | Multi-sig permission ID. See [Common conventions](../index.md#common-conventions) |
| `visible` | bool | No | Address format |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/undelegateresource \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address":    "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "receiver_address": "4192ad11c1bf16b3b14b0bd6b5c7e2db73a0b5e83a",
  "balance":          1000000000,
  "resource":         "ENERGY"
}
'
```

## Response

If the owner has no Stake 2.0 delegation to the receiver, the node returns the following error.

```json
{"Error": "delegated Resource does not exist"}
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
            "receiver_address": "4192ad11c1bf16b3b14b0bd6b5c7e2db73a0b5e83a",
            "balance":          1000000000,
            "resource":         "ENERGY"
          },
          "type_url": "type.googleapis.com/protocol.UnDelegateResourceContract"
        },
        "type": "UnDelegateResourceContract"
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
| Chain has not enabled resource delegation | `{"Error": "No support for resource delegate"}` |
| Chain parameter #70 (`UNFREEZE_DELAY_DAYS`) is `0` or less | `{"Error": "Not support unDelegate resource transaction, need to be opened by the committee"}` |
| Decoded `owner_address` is invalid | `{"Error": "Invalid address"}` |
| Owner account does not exist | `{"Error": "Account[<address>] does not exist"}` |
| Decoded `receiver_address` is invalid | `{"Error": "Invalid receiverAddress"}` |
| `receiver_address == owner_address` | `{"Error": "receiverAddress must not be the same as ownerAddress"}` |
| No Stake 2.0 delegation from the owner to the receiver | `{"Error": "delegated Resource does not exist"}` |
| `balance <= 0` | `{"Error": "unDelegateBalance must be more than 0 TRX"}` |
| Insufficient unlocked Bandwidth | `{"Error": "insufficient delegatedFrozenBalance(BANDWIDTH), request=<n>, unlock_balance=<m>"}` |
| Insufficient unlocked Energy | `{"Error": "insufficient delegateFrozenBalance(Energy), request=<n>, unlock_balance=<m>"}` |
| `resource = TRON_POWER` | `{"Error": "ResourceCode error.valid ResourceCode[BANDWIDTH、Energy]"}` |
| Unexpected server error | `{"Error": "internal server error"}` |
