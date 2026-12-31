# /wallet/freezebalance

> **Stake 1.0 only.** When chain parameter #70 (`UNFREEZE_DELAY_DAYS`) is greater than `0`, this endpoint rejects new stakes. Use [`/wallet/freezebalancev2`](../stake-v2/freezebalancev2.md) instead.

Freeze TRX to obtain bandwidth or energy; can be delegated to others. On nodes with `block.checkFrozenTime=1`, the duration must be exactly 3 days.

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/FreezeBalanceServlet.java`
- Method: `POST`
- Contract: `protocol.FreezeBalanceContract` (`balance_contract.proto`)

## Request parameters

| Field | Type | Required | Description |
|---|---|---|---|
| `owner_address` | string | Yes | Freezing account address |
| `frozen_balance` | int64 | Yes | Amount in sun, at least 1,000,000 (1 TRX) |
| `frozen_duration` | int64 | No | Freeze duration in days; omitted defaults to `0`. Must be exactly `3` when `block.checkFrozenTime=1`. |
| `resource` | enum | No | `BANDWIDTH` / `ENERGY`; `TRON_POWER` is also accepted when the chain enables the new resource model. Default `BANDWIDTH` |
| `receiver_address` | string | No | Recipient address when resource delegation is enabled. Omit to stake for yourself. |
| `Permission_id` | int32 | No | Multi-sig permission ID. See [Common conventions](../index.md#common-conventions) |
| `visible` | bool | No | Address format |

Omit `receiver_address` when `resource=TRON_POWER`. TRON Power cannot be delegated.

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/freezebalance \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address":   "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "frozen_balance":  1000000000,
  "frozen_duration": 3,
  "resource":        "BANDWIDTH"
}
'
```

## Response

When Stake 2.0 is enabled, an otherwise valid request returns the following error.

```json
{"Error": "freeze v2 is open, old freeze is closed"}
```

On chains where Stake 1.0 freezing is enabled, a valid request returns an unsigned `protocol.Transaction`. Structure outline (`txID` / `ref_block_*` / `expiration` / `timestamp` / `raw_data_hex` semantics are the same as [`/wallet/createtransaction`](../tx-build-and-broadcast/createtransaction.md)):

```json
{
  "visible": false,
  "txID": "<computed from raw_data>",
  "raw_data": {
    "contract": [
      {
        "parameter": {
          "value": {
              "owner_address":   "41dd791d6b49e190062d650e6a23c575510d35f2f9",
              "frozen_balance":  1000000000,
              "frozen_duration": 3
          },
          "type_url": "type.googleapis.com/protocol.FreezeBalanceContract"
        },
        "type": "FreezeBalanceContract"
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
| Chain parameter #70 (`UNFREEZE_DELAY_DAYS`) is greater than `0` | `{"Error": "freeze v2 is open, old freeze is closed"}` |
| `owner_address` is not a valid 21-byte address | `{"Error": "Invalid address"}` |
| `owner_address` does not exist on chain | `{"Error": "Account[<addr>] not exists"}` |
| `frozen_balance <= 0` | `{"Error": "frozenBalance must be positive"}` |
| `0 < frozen_balance < 1_000_000` | `{"Error": "frozenBalance must be greater than or equal to 1 TRX"}` |
| Existing frozen-record count on the account is not in `{0,1}` | `{"Error": "frozenCount must be 0 or 1"}` |
| `frozen_balance > account balance` | `{"Error": "frozenBalance must be less than or equal to accountBalance"}` |
| `frozen_duration` is not `3` when `block.checkFrozenTime=1` | `{"Error": "frozenDuration must be less than <max> days and more than <min> days"}` |
| `resource = TRON_POWER` when the new resource model is disabled | `{"Error": "ResourceCode error, valid ResourceCode[BANDWIDTH、ENERGY]"}` |
| `resource = TRON_POWER` with the new resource model enabled and a nonempty `receiver_address` | `{"Error": "TRON_POWER is not allowed to delegate to other accounts."}` |
| `receiver_address == owner_address` | `{"Error": "receiverAddress must not be the same as ownerAddress"}` |
| `receiver_address` is not a valid 21-byte address | `{"Error": "Invalid receiverAddress"}` |
| `receiver_address` does not exist on chain | `{"Error": "Account[<addr>] not exists"}` |
| `receiver_address` is a contract address and `AllowTvmConstantinople` is enabled | `{"Error": "Do not allow delegate resources to contract addresses"}` |
| Unexpected server error | `{"Error": "internal server error"}` |
