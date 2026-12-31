# /wallet/getdelegatedresource

> **Legacy lookup**: Returns only Stake 1.0 delegation records; does not work with V2 data. There is no version gate in the source, so it can still be called after V2 is enabled to look up legacy V1 positions. For new use cases, use [`/wallet/getdelegatedresourcev2`](../stake-v2/getdelegatedresourcev2.md).

Query all resource delegation records from→to (Stake 1.0).

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/GetDelegatedResourceServlet.java`
- Method: `GET` / `POST`
- Response: `api.DelegatedResourceList`
- Solidity endpoint: `/walletsolidity/getdelegatedresource`

## Request parameters

GET reads these fields from URL query parameters. POST accepts a JSON request body or an `application/x-www-form-urlencoded` form. Provide both `fromAddress` and `toAddress` to query a delegation. If either address is missing, the query returns `{}`.

| Field | Method | Type | Required | Description |
|---|---|---|---|---|
| `fromAddress` | GET / POST | string | No | Resource lender address |
| `toAddress` | GET / POST | string | No | Resource receiver address |
| `visible` | GET / POST | bool | No | Address format |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getdelegatedresource \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "fromAddress": "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "toAddress":   "4192ad11c1bf16b3b14b0bd6b5c7e2db73a0b5e83a"
}
'
```
## Response

| Field | Type | Description |
|---|---|---|
| `delegatedResource` | repeated DelegatedResource | Delegation record list |

`DelegatedResource` fields:

| Field | Type | Description |
|---|---|---|
| `from` | string | Delegator |
| `to` | string | Receiver |
| `frozen_balance_for_bandwidth` | int64 | Frozen amount delegated for bandwidth |
| `frozen_balance_for_energy` | int64 | Frozen amount delegated for energy |
| `expire_time_for_bandwidth` | int64 | Bandwidth delegation expiry |
| `expire_time_for_energy` | int64 | Energy delegation expiry |

Response example (no V1 delegation between the example accounts on Nile, returns empty object):

```json
{}
```

Response when V1 delegation exists:

```json
{
  "delegatedResource": [
    {
      "from": "41dd791d6b49e190062d650e6a23c575510d35f2f9",
      "to":   "4192ad11c1bf16b3b14b0bd6b5c7e2db73a0b5e83a",
      "frozen_balance_for_energy": 1000000000,
      "expire_time_for_energy":    1700000000000
    }
  ]
}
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
| POST | Invalid Base58Check in `fromAddress` or `toAddress` (`visible=true`): illegal characters, invalid length, a bad checksum, or an invalid decoded prefix | `{"Error": "<line>:<column>: invalid address for field: protocol.DelegatedResourceMessage.<field>"}` |
| POST | `visible=false` and the address cannot be decoded as hex | `{"Error": "<line>:<column>: INVALID hex String"}` |
| POST | Other protobuf field decoding error | `{"Error": "<decoder message>"}` |
| GET / POST | Unexpected server error | `{"Error": "internal server error"}` |
