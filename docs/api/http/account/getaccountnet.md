# /wallet/getaccountnet

Query an account's bandwidth (Net) usage. **Deprecated** — prefer [`/wallet/getaccountresource`](getaccountresource.md).

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/GetAccountNetServlet.java`
- Method: `GET` / `POST`

## Request parameters

GET reads these fields from URL query parameters. POST accepts a JSON request body or an `application/x-www-form-urlencoded` form.

| Field | Method | Type | Required | Description |
|---|---|---|---|---|
| `address` | GET | string | Yes | Account address |
| `address` | POST | string | No | Account address; omitted uses the Protobuf empty address and returns `{}` |
| `visible` | GET / POST | bool | No | Address format |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getaccountnet \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "address": "41dd791d6b49e190062d650e6a23c575510d35f2f9"
}
'
```
## Response

Returns `api.AccountNetMessage` (`protocol/src/main/protos/api/api.proto`):

| Field | Type | Description |
|---|---|---|
| `freeNetUsed` | int64 | Free bandwidth used |
| `freeNetLimit` | int64 | The total free bandwidth allowance per account, set by a chain parameter that can be changed through governance proposals. Used free bandwidth gradually becomes available again over a 24-hour recovery window. |
| `NetUsed` | int64 | Staked bandwidth used |
| `NetLimit` | int64 | Staked bandwidth quota |
| `assetNetUsed` | map\<string,int64\> | Per-TRC-10 bandwidth used |
| `assetNetLimit` | map\<string,int64\> | Per-TRC-10 bandwidth quota |
| `TotalNetLimit` | int64 | Network-wide total bandwidth quota |
| `TotalNetWeight` | int64 | Network-wide total staked TRX for bandwidth |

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
  "TotalNetWeight": 68305209098
}
```

Returns `{}` if `address` is missing or the account does not exist.

### Error responses

| Method | Trigger | Response |
|---|---|---|
| GET / POST | Request body exceeds [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413 or HTTP 200 with `Error` |
| GET | `address` cannot be decoded as hex (`visible=false`) | `{"Error": "internal server error"}` |
| GET | A 34-character `address` contains an invalid Base58 character (`visible=true`) | `{"Error": "INVALID address"}` |
| GET | `address` has the wrong length, prefix or checksum (`visible=true`) | `{}` |
| POST | `address` cannot be decoded as hex (`visible=false`) | `{"Error": "<line>:<column>: INVALID hex String"}` |
| POST | Invalid Base58Check `address` (`visible=true`): illegal characters, invalid length, incorrect prefix, or a bad checksum | `{"Error": "<line>:<column>: invalid address for field: protocol.Account.address"}` |
| POST | Malformed JSON body | `{"Error": "INVALID JSON body"}` |
| POST | Malformed URL-encoded form | `{"Error": "INVALID form body"}` |
| POST | Protobuf field decoding fails | `{"Error": "<decoder message>"}` |
| GET / POST | Unexpected server error | `{"Error": "internal server error"}` |
