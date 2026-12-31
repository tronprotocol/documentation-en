# /wallet/getdelegatedresourceaccountindex

> **Legacy lookup**: Returns only Stake 1.0 delegation counterparty index; does not work with V2 data. There is no version gate in the source, so it can still be called after V2 is enabled to look up legacy V1 positions. For new use cases, use [`/wallet/getdelegatedresourceaccountindexv2`](../stake-v2/getdelegatedresourceaccountindexv2.md).

Query the list of delegation counterparties for an account, both as lender and receiver (Stake 1.0).

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/GetDelegatedResourceAccountIndexServlet.java`
- Method: `GET` / `POST`
- Response: `protocol.DelegatedResourceAccountIndex`
- Solidity endpoint: `/walletsolidity/getdelegatedresourceaccountindex`

## Request parameters

GET reads these fields from URL query parameters. POST accepts a JSON request body or an `application/x-www-form-urlencoded` form. If `value` is omitted, the query returns `{}`.

| Field | Method | Type | Required | Description |
|---|---|---|---|---|
| `value` | GET / POST | string | No | Account address to query |
| `visible` | GET / POST | bool | No | Address format |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getdelegatedresourceaccountindex \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "value": "41dd791d6b49e190062d650e6a23c575510d35f2f9"
}
'
```
## Response

| Field | Type | Description |
|---|---|---|
| `account` | string | Queried account |
| `fromAccounts` | repeated string | Accounts that delegate resources to me |
| `toAccounts` | repeated string | Accounts to which I delegate resources |

Response example (the example account has no V1 counterparties; proto default empty arrays are not serialized):

```json
{
  "account": "41dd791d6b49e190062d650e6a23c575510d35f2f9"
}
```

Response when V1 counterparties exist:

```json
{
  "account":      "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "toAccounts":   ["4192ad11c1bf16b3b14b0bd6b5c7e2db73a0b5e83a"]
}
```

For any 21-byte query address, the response still includes `account` even when no delegation records are found. Empty `fromAccounts` / `toAccounts` lists are omitted. The endpoint returns `{}` if the address is empty or its decoded length is not 21 bytes.

### Error responses

| Method | Trigger | Response |
|---|---|---|
| GET / POST | Request body exceeds [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413 or HTTP 200 with `Error` |
| POST | Malformed JSON body | `{"Error": "INVALID JSON body"}` |
| POST | Malformed URL-encoded form | `{"Error": "INVALID form body"}` |
| GET / POST | `visible=true` and a 34-character address contains an invalid Base58 character | `{"Error": "INVALID address"}` |
| GET / POST | `visible=true` and the address has an invalid length, checksum or decoded prefix | `{}` |
| GET | `visible=false` and the address cannot be decoded as hex | `{"Error": "internal server error"}` |
| POST | `visible=false` and the address cannot be decoded as hex | `{"Error": "<line>:<column>: INVALID hex String"}` |
| POST | Other protobuf field decoding error | `{"Error": "<decoder message>"}` |
| GET / POST | Unexpected server error | `{"Error": "internal server error"}` |
