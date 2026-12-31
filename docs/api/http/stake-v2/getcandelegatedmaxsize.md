# /wallet/getcandelegatedmaxsize

Query the maximum amount of resource an account can currently delegate (Stake 2.0).

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/GetCanDelegatedMaxSizeServlet.java`
- Method: `GET` / `POST`
- Response: `api.CanDelegatedMaxSizeResponseMessage`
- Solidity endpoint: `/walletsolidity/getcandelegatedmaxsize`

## Request parameters

GET reads these fields from URL query parameters. POST accepts a JSON request body or an `application/x-www-form-urlencoded` form. Both methods return `{}` if `owner_address` is missing.

| Field | Method | Type | Required | Description |
|---|---|---|---|---|
| `owner_address` | GET / POST | string | No | Account address |
| `type` | GET / POST | int32 | No | `0` for Bandwidth (default) or `1` for Energy. Other int32 values return `{}`. |
| `visible` | GET / POST | bool | No | Address format |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getcandelegatedmaxsize \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "type": 1
}
'
```
## Response

| Field | Type | Description |
|---|---|---|
| `max_size` | int64 | Maximum frozen amount that can be delegated (sun). The node omits `max_size` if less than 1 TRX is available. |

With less than 1 TRX available for delegation, the node returns an empty object.

```json
{}
```

With 5,000 TRX available for delegation, the node returns the amount in sun.

```json
{"max_size": 5000000000}
```

### Error responses

| Method | Trigger | Response |
|---|---|---|
| GET / POST | Request body exceeds [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413 or HTTP 200 with `Error` |
| POST | Malformed JSON body | `{"Error": "INVALID JSON body"}` |
| POST | Malformed URL-encoded form | `{"Error": "INVALID form body"}` |
| GET | `type` cannot be parsed as an int32 | `{"Error": "internal server error"}` |
| GET | `visible=true` and a 34-character address contains an invalid Base58 character | `{"Error": "INVALID address"}` |
| GET | `visible=true` and the address has an invalid length, checksum or decoded prefix | `{}` |
| GET | `visible=false` and the address cannot be decoded as hex | `{"Error": "internal server error"}` |
| POST | Invalid Base58Check in `owner_address` (`visible=true`): illegal characters, invalid length, a bad checksum, or an invalid decoded prefix | `{"Error": "<line>:<column>: invalid address for field: protocol.CanDelegatedMaxSizeRequestMessage.owner_address"}` |
| POST | `visible=false` and the address cannot be decoded as hex | `{"Error": "<line>:<column>: INVALID hex String"}` |
| POST | Other protobuf field decoding error | `{"Error": "<decoder message>"}` |
| GET / POST | Unexpected server error | `{"Error": "internal server error"}` |
