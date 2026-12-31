# /wallet/delegateresource

Delegate already-frozen resources to another account (Stake 2.0).

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/DelegateResourceServlet.java`
- Method: `POST`
- Contract: `protocol.DelegateResourceContract`

## Request parameters

| Field | Type | Required | Description |
|---|---|---|---|
| `owner_address` | string | Yes | Delegator address |
| `receiver_address` | string | Yes | Receiver address |
| `balance` | int64 | Yes | Amount to delegate in sun, at least 1,000,000 (1 TRX) |
| `resource` | enum | No | `BANDWIDTH` / `ENERGY` |
| `lock` | bool | No | Whether the delegation is locked; defaults to `false`. When `true`, it cannot be undelegated before the lock expires |
| `lock_period` | int64 | No | Lock duration in blocks when `lock=true`; omitted or `0` uses `86_400` blocks (3 days). Delegation requires #70 `UNFREEZE_DELAY_DAYS` > `0`; custom periods additionally require #78 `MAX_DELEGATE_LOCK_PERIOD` > `86_400` |
| `Permission_id` | int32 | No | Multi-sig permission ID. See [Common conventions](../index.md#common-conventions) |
| `visible` | bool | No | Address format |

When `lock=true` and custom periods are enabled, `lock_period` must be nonnegative and must not exceed the value of #78 `MAX_DELEGATE_LOCK_PERIOD`. When `lock=true` and custom periods are disabled, `lock_period` is ignored and the 3-day default is used.

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/delegateresource \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address":    "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "receiver_address": "4192ad11c1bf16b3b14b0bd6b5c7e2db73a0b5e83a",
  "balance":          1000000000,
  "resource":         "ENERGY",
  "lock":             false
}
'
```

## Response

If the requested amount exceeds the owner's available Energy stake, the node returns the following error.

```json
{"Error": "delegateBalance must be less than or equal to available FreezeEnergyV2 balance"}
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
          "type_url": "type.googleapis.com/protocol.DelegateResourceContract"
        },
        "type": "DelegateResourceContract"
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
| Chain parameter #70 (`UNFREEZE_DELAY_DAYS`) is `0` or less | `{"Error": "Not support Delegate resource transaction, need to be opened by the committee"}` |
| Decoded `owner_address` is invalid | `{"Error": "Invalid address"}` |
| Owner account does not exist | `{"Error": "Account[<address>] not exists"}` |
| `balance < 1_000_000` (less than 1 TRX) | `{"Error": "delegateBalance must be greater than or equal to 1 TRX"}` |
| Insufficient delegatable BANDWIDTH | `{"Error": "delegateBalance must be less than or equal to available FreezeBandwidthV2 balance"}` |
| Insufficient delegatable ENERGY | `{"Error": "delegateBalance must be less than or equal to available FreezeEnergyV2 balance"}` |
| `resource = TRON_POWER` | `{"Error": "ResourceCode error, valid ResourceCode[BANDWIDTH、ENERGY]"}` |
| Decoded `receiver_address` is invalid | `{"Error": "Invalid receiverAddress"}` |
| `receiver_address == owner_address` | `{"Error": "receiverAddress must not be the same as ownerAddress"}` |
| Receiver account does not exist | `{"Error": "Account[<address>] not exists"}` |
| Effective `lock_period` out of range when `lock=true` and chain parameter #78 `MAX_DELEGATE_LOCK_PERIOD` enables custom periods | `{"Error": "The lock period of delegate resource cannot be less than 0 and cannot exceed <max>!"}` |
| When `lock=true` and custom lock periods are enabled, the new lock period is shorter than the remaining lock time for the same receiver and resource. | `{"Error": "The lock period for <Resource> this time cannot be less than the remaining time[<n>ms] of the last lock period for <Resource>!"}` |
| Receiver is a contract address | `{"Error": "Do not allow delegate resources to contract addresses"}` |
| Unexpected server error | `{"Error": "internal server error"}` |
