# /wallet/getdelegatedresourcev2

Query the resource delegation records from→to (Stake 2.0).

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/GetDelegatedResourceV2Servlet.java`
- Method: `GET` / `POST`
- Response: `api.DelegatedResourceList`
- Solidity endpoint: `/walletsolidity/getdelegatedresourcev2`

## Request parameters

GET reads these fields from URL query parameters. POST accepts a JSON request body or an `application/x-www-form-urlencoded` form. Provide both `fromAddress` and `toAddress` to query a delegation. If either address is missing, the query returns `{}`.

| Field | Method | Type | Required | Description |
|---|---|---|---|---|
| `fromAddress` | GET / POST | string | No | Delegator address |
| `toAddress` | GET / POST | string | No | Receiver address |
| `visible` | GET / POST | bool | No | Address format |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getdelegatedresourcev2 \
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

Same fields as [`/wallet/getdelegatedresource`](../stake-v1/getdelegatedresource.md), but only contains Stake 2.0 delegation records. Locked and unlocked delegations are returned as separate records.

If no Stake 2.0 delegation exists between the specified accounts, the node returns an empty object.

```json
{}
```

Example response with an Energy delegation.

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
