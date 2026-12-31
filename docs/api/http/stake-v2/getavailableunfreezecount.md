# /wallet/getavailableunfreezecount

Query the remaining number of unfreeze requests an account can initiate (Stake 2.0 allows up to 32 in-flight unfreezes per account).

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/GetAvailableUnfreezeCountServlet.java`
- Method: `GET` / `POST`
- Response: `api.GetAvailableUnfreezeCountResponseMessage`
- Solidity endpoint: `/walletsolidity/getavailableunfreezecount`

## Request parameters

GET checks the `ownerAddress` query parameter first, then `owner_address`. POST reads `owner_address` from a JSON request body or an `application/x-www-form-urlencoded` form and ignores `ownerAddress`. Both methods return `{}` if the address is missing.

| Field | Method | Type | Required | Description |
|---|---|---|---|---|
| `owner_address` | GET / POST | string | No | Account address |
| `visible` | GET / POST | bool | No | Address format |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getavailableunfreezecount \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9"
}
'
```
## Response

| Field | Type | Description |
|---|---|---|
| `count` | int64 | Remaining unfreeze count |

Only unfreeze requests that have not yet matured count toward the limit of 32. The endpoint returns `{}` if the remaining count is zero or the account does not exist.

Response example (no pending unfreeze requests, full 32-quota available):

```json
{ "count": 32 }
```

### Error responses

| Method | Trigger | Response |
|---|---|---|
| GET / POST | Request body exceeds [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413 or HTTP 200 with `Error` |
| POST | Malformed JSON body | `{"Error": "INVALID JSON body"}` |
| POST | Malformed URL-encoded form | `{"Error": "INVALID form body"}` |
| GET | `visible=true` and a 34-character address contains an invalid Base58 character | `{"Error": "INVALID address"}` |
| GET | `visible=true` and the address has an invalid length, checksum or decoded prefix | `{}` |
| GET | `visible=false` and the address cannot be decoded as hex | `{"Error": "internal server error"}` |
| POST | Invalid Base58Check in `owner_address` (`visible=true`): illegal characters, invalid length, a bad checksum, or an invalid decoded prefix | `{"Error": "<line>:<column>: invalid address for field: protocol.GetAvailableUnfreezeCountRequestMessage.owner_address"}` |
| POST | `visible=false` and the address cannot be decoded as hex | `{"Error": "<line>:<column>: INVALID hex String"}` |
| POST | Other protobuf field decoding error | `{"Error": "<decoder message>"}` |
| GET / POST | Unexpected server error | `{"Error": "internal server error"}` |
