# /wallet/unfreezebalance

> **Legacy still active**: Unlike `freezebalance`, this endpoint **still works after Stake 2.0 is enabled** — `UnfreezeBalanceActuator` has no `supportUnfreezeDelay` gate, and legacy V1 positions still need to be unfrozen through it. For new use cases, use [`/wallet/unfreezebalancev2`](../stake-v2/unfreezebalancev2.md).

Unfreeze matured Stake 1.0 assets.

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/UnFreezeBalanceServlet.java`
- Method: `POST`
- Contract: `protocol.UnfreezeBalanceContract`

## Request parameters

| Field | Type | Required | Description |
|---|---|---|---|
| `owner_address` | string | Yes | Account to unfreeze |
| `resource` | enum | No | `BANDWIDTH` / `ENERGY`; `TRON_POWER` is also accepted when the chain enables the new resource model. Default `BANDWIDTH` |
| `receiver_address` | string | No | Delegation target address (when undelegating) |
| `Permission_id` | int32 | No | Multi-sig permission ID. See [Common conventions](../index.md#common-conventions) |
| `visible` | bool | No | Address format |

Use `TRON_POWER` only for the owner's stake when the new resource model is enabled. Delegated stakes support `BANDWIDTH` and `ENERGY`.

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/unfreezebalance \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "resource":      "BANDWIDTH"
}
'
```

## Response

If the account has no Stake 1.0 balance frozen for Bandwidth, the example request returns the following error.

```json
{"Error": "no frozenBalance(BANDWIDTH)"}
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
          "type_url": "type.googleapis.com/protocol.UnfreezeBalanceContract"
        },
        "type": "UnfreezeBalanceContract"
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
| `owner_address` is not a valid 21-byte address | `{"Error": "Invalid address"}` |
| `owner_address` does not exist on chain | `{"Error": "Account[<addr>] does not exist"}` |
| `receiver_address == owner_address` | `{"Error": "receiverAddress must not be the same as ownerAddress"}` |
| `receiver_address` is not a valid 21-byte address | `{"Error": "Invalid receiverAddress"}` |
| `receiver_address` is set but `AllowTvmConstantinople=0` and the receiver account does not exist | `{"Error": "Receiver Account[<addr>] does not exist"}` |
| `receiver_address` is set but no delegation record exists from owner→receiver | `{"Error": "delegated Resource does not exist"}` |
| Undelegating `BANDWIDTH` but the delegation record's bandwidth frozen amount is 0 | `{"Error": "no delegatedFrozenBalance(BANDWIDTH)"}` |
| Undelegating `ENERGY` but the delegation record's energy frozen amount is 0 | `{"Error": "no delegateFrozenBalance(Energy)"}` |
| The receiver's recorded delegated balance is below the delegated amount. This check applies when `AllowTvmConstantinople=0` or when `AllowTvmSolidity059!=1` and the receiver is an existing non-contract account. | `{"Error": "AcquiredDelegatedFrozenBalanceFor<Resource>[<X>] < delegated<Resource>[<Y>]"}` |
| Undelegating but the delegation has not yet matured | `{"Error": "It's not time to unfreeze."}` |
| Self-unfreeze `BANDWIDTH` but no BANDWIDTH freeze on the account | `{"Error": "no frozenBalance(BANDWIDTH)"}` |
| Self-unfreeze `BANDWIDTH` but none of the records have matured | `{"Error": "It's not time to unfreeze(BANDWIDTH)."}` |
| Self-unfreeze `ENERGY` but no ENERGY freeze on the account | `{"Error": "no frozenBalance(Energy)"}` |
| Self-unfreeze `ENERGY` but not yet matured | `{"Error": "It's not time to unfreeze(Energy)."}` |
| No frozen TRON Power under the new resource model | `{"Error": "no frozenBalance(TronPower)"}` |
| The TRON Power stake has not matured | `{"Error": "It's not time to unfreeze(TronPower)."}` |
| `resource = TRON_POWER` for an existing delegation, or for a self-stake when the new resource model is disabled | `{"Error": "ResourceCode error.valid ResourceCode[BANDWIDTH、Energy]"}` |
| Unexpected server error | `{"Error": "internal server error"}` |
