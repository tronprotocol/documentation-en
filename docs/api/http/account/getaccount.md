# /wallet/getaccount

Query account information.

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/GetAccountServlet.java`
- Method: `GET` / `POST`
- Solidity endpoint: `/walletsolidity/getaccount`

## Request parameters

GET reads these fields from URL query parameters. POST accepts a JSON request body or an `application/x-www-form-urlencoded` form.

| Field | Method | Type | Required | Description |
|---|---|---|---|---|
| `address` | GET | string | Yes | Account address; hex (21 bytes, 0x41 prefix) when `visible=false`, base58check when `visible=true` |
| `address` | POST | string | No | Account address; omitted uses the Protobuf empty address and normally returns `{}` |
| `visible` | GET / POST | bool | No | Format for addresses and text fields |

POST example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getaccount \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "address": "41dd791d6b49e190062d650e6a23c575510d35f2f9"
}
'
```
## Response

Returns a `protocol.Account` (see `protocol/src/main/protos/core/Tron.proto`). Common fields:

| Field | Type | Description |
|---|---|---|
| `address` | bytes | Account address |
| `account_name` | bytes | Account name |
| `type` | enum | `Normal` / `AssetIssue` / `Contract` |
| `balance` | int64 | TRX balance (sun, 1 TRX = 1e6 sun) |
| `create_time` | int64 | Creation time, milliseconds |
| `votes` | repeated Vote | Vote records |
| `frozen` | repeated Frozen | Stake 1.0 freezes (bandwidth) |
| `frozenV2` | repeated FreezeV2 | Stake 2.0 freezes |
| `unfrozenV2` | repeated UnFreezeV2 | Stake 2.0 unfreezes in progress |
| `account_resource` | AccountResource | Energy-related |
| `asset` / `assetV2` | map\<string,int64\> | TRC-10 holdings |
| `allowance` | int64 | Unwithdrawn witness rewards |
| `latest_opration_time` | int64 | Time of the most recent operation |
| `owner_permission` | Permission | Owner permission configuration |
| `witness_permission` | Permission | Witness permission configuration (present for SR accounts) |
| `active_permission` | repeated Permission | Active permission configurations |

Response example:

```json
{
  "address": "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "balance": 1793227200,
  "create_time": 1776933207000,
  "latest_opration_time": 1777444809000,
  "free_net_usage": 441,
  "latest_consume_free_time": 1777431471000,
  "net_window_size": 28800000,
  "net_window_optimized": true,
  "account_resource": {
    "latest_consume_time_for_energy": 1777444809000,
    "energy_window_size": 28800000,
    "energy_window_optimized": true
  },
  "owner_permission": {
    "permission_name": "owner",
    "threshold": 1,
    "keys": [
      { "address": "41dd791d6b49e190062d650e6a23c575510d35f2f9", "weight": 1 }
    ]
  },
  "active_permission": [
    {
      "type": "Active",
      "id": 2,
      "permission_name": "active",
      "threshold": 1,
      "operations": "7fff1fc0033efb0f000000000000000000000000000000000000000000000000",
      "keys": [
        { "address": "41dd791d6b49e190062d650e6a23c575510d35f2f9", "weight": 1 }
      ]
    }
  ],
  "frozenV2": [
    {},
    { "type": "ENERGY" },
    { "type": "TRON_POWER" }
  ],
  "assetV2": [
    { "key": "1005416", "value": 100000000 }
  ],
  "free_asset_net_usageV2": [
    { "key": "1005416", "value": 0 }
  ],
  "asset_optimized": true
}
```

Returns `{}` if `address` is missing or the account does not exist.

### Error responses

| Method | Trigger | Response |
|---|---|---|
| GET / POST | Request body exceeds [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413 or HTTP 200 with `Error` |
| GET / POST | `address` cannot be decoded as hex (`visible=false`) | `{"Error": "<line>:<column>: INVALID hex String"}` |
| GET / POST | Invalid Base58Check `address` (`visible=true`): illegal characters, invalid length, incorrect prefix, or a bad checksum | `{"Error": "<line>:<column>: invalid address for field: protocol.Account.address"}` |
| POST | Malformed JSON body | `{"Error": "INVALID JSON body"}` |
| POST | Malformed URL-encoded form | `{"Error": "INVALID form body"}` |
| POST | Protobuf field decoding fails | `{"Error": "<decoder message>"}` |
| GET / POST | Unexpected server error | `{"Error": "internal server error"}` |
