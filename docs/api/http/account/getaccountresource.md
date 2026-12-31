# /wallet/getaccountresource

Query an account's bandwidth (Net) + energy + TronPower usage.

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/GetAccountResourceServlet.java`
- Method: `GET` / `POST`

## Request parameters

GET reads these fields from URL query parameters. POST accepts a JSON request body or an `application/x-www-form-urlencoded` form.

| Field | Method | Type | Required | Description |
|---|---|---|---|---|
| `address` | GET | string | Yes | Account address |
| `address` | POST | string | No | Account address; omitted is converted to an empty address and returns `{}` |
| `visible` | GET / POST | bool | No | Address format |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getaccountresource \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "address": "41dd791d6b49e190062d650e6a23c575510d35f2f9"
}
'
```
## Response

Returns `api.AccountResourceMessage` (`api.proto`):

| Field | Type | Description |
|---|---|---|
| `freeNetUsed` | int64 | Free bandwidth used |
| `freeNetLimit` | int64 | The total free bandwidth allowance per account, set by a chain parameter that can be changed through governance proposals. Used free bandwidth gradually becomes available again over a 24-hour recovery window. |
| `NetUsed` / `NetLimit` | int64 | Staked bandwidth |
| `assetNetUsed` / `assetNetLimit` | map | Per-TRC-10 bandwidth |
| `TotalNetLimit` / `TotalNetWeight` | int64 | Network-wide bandwidth quota / total staked TRX |
| `EnergyUsed` / `EnergyLimit` | int64 | Energy |
| `TotalEnergyLimit` / `TotalEnergyWeight` | int64 | Network-wide energy quota / total staked TRX |
| `tronPowerUsed` / `tronPowerLimit` | int64 | Voting power |
| `TotalTronPowerWeight` | int64 | Network-wide total voting power |
| `storageUsed` / `storageLimit` | int64 | Storage (no longer used) |

Response example:

```json
{
  "freeNetUsed": 441,
  "freeNetLimit": 600,
  "assetNetUsed": [
    { "key": "1005416", "value": 0 }
  ],
  "assetNetLimit": [
    { "key": "1005416", "value": 10000 }
  ],
  "TotalNetLimit": 43200000000,
  "TotalNetWeight": 68305209098,
  "TotalEnergyLimit": 180000000000,
  "TotalEnergyWeight": 2411528185
}
```

Returns `{}` if `address` is missing or the account does not exist.

### Error responses

| Method | Trigger | Response |
|---|---|---|
| GET / POST | Request body exceeds [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413 or HTTP 200 with `Error` |
| GET / POST | `address` cannot be decoded as hex (`visible=false`) | `{"Error": "internal server error"}` |
| GET / POST | A 34-character `address` contains an invalid Base58 character (`visible=true`) | `{"Error": "INVALID address"}` |
| GET / POST | `address` has the wrong length, prefix or checksum (`visible=true`) | `{}` |
| POST | Malformed JSON body | `{"Error": "INVALID JSON body"}` |
| POST | Malformed URL-encoded form | `{"Error": "INVALID form body"}` |
| GET / POST | Unexpected server error | `{"Error": "internal server error"}` |
