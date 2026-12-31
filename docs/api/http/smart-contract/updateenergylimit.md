# /wallet/updateenergylimit

Update a contract's `origin_energy_limit` (deployer only).

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/UpdateEnergyLimitServlet.java`
- Method: `POST`
- Contract: `protocol.UpdateEnergyLimitContract`

## Request parameters

| Field | Type | Required | Description |
|---|---|---|---|
| `owner_address` | string | Yes | Deployer address |
| `contract_address` | string | Yes | Contract address |
| `origin_energy_limit` | int64 | Yes | Deployer's energy limit |
| `Permission_id` | int32 | No | Multi-sig permission ID. See [Common conventions](../index.md#common-conventions) |
| `visible` | bool | No | Address format |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/updateenergylimit \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address":       "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "contract_address":    "41eca9bc828a3005b9a3b909f2cc5c2a54794de05f",
  "origin_energy_limit": 10000000
}
'
```

## Response

The example `owner_address` does not match the contract's `origin_address` (the deployer's address).

```json
{"Error": "Account[41dd791d6b49e190062d650e6a23c575510d35f2f9] is not the owner of the contract"}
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
              "owner_address":       "4165fa68800fff5a10346d1a3aa1fb2ce92f2e2971",
              "contract_address":    "41eca9bc828a3005b9a3b909f2cc5c2a54794de05f",
              "origin_energy_limit": 10000000
          },
          "type_url": "type.googleapis.com/protocol.UpdateEnergyLimitContract"
        },
        "type": "UpdateEnergyLimitContract"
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
| Latest block height is below the configured ENERGY_LIMIT activation height (`enery.limit.block.num`) | `{"Error": "contract type error, unexpected type [UpdateEnergyLimitContract]"}` |
| Decoded `owner_address` is invalid | `{"Error": "Invalid address"}` |
| Owner account does not exist | `{"Error": "Account[<address>] does not exist"}` |
| `origin_energy_limit <= 0` | `{"Error": "origin energy limit must be > 0"}` |
| Contract address does not exist | `{"Error": "Contract does not exist"}` |
| Owner is not the contract deployer | `{"Error": "Account[<address>] is not the owner of the contract"}` |
| Unexpected server error | `{"Error": "internal server error"}` |
