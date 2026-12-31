# /wallet/gettransactionfrompending

Fetch a transaction from the pending pool by transaction ID.

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/GetTransactionFromPendingServlet.java`
- Method: `GET` / `POST`
- Request: `api.BytesMessage`

## Request parameters

GET reads these fields from URL query parameters. POST accepts a JSON request body or an `application/x-www-form-urlencoded` form.

| Field | Method | Type | Required | Description |
|---|---|---|---|---|
| `value` | GET / POST | string | Yes | Transaction ID hex (32 bytes) |
| `visible` | GET / POST | bool | No | Format for addresses and text fields |

Example:

```bash
# First call /wallet/gettransactionlistfrompending to get a pending txID, then use it for value
curl --request POST \
     --url https://nile.trongrid.io/wallet/gettransactionfrompending \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "value": "7a265c89822d2dd9ee2187a728db3f273784943d588fd7b79ce972fc14a3f1de"
}
'
```
## Response

Returns `protocol.Transaction` (same structure as [`/wallet/gettransactionbyid`](gettransactionbyid.md)).

Response example (pending contract call, same structure as `gettransactionbyid`):

```json
{
  "signature": ["..."],
  "txID": "<pending transaction ID>",
  "raw_data": {
    "contract": [ /* see /wallet/gettransactionbyid example */ ],
    "ref_block_bytes": "...",
    "ref_block_hash": "...",
    "expiration": 1777445400000,
    "timestamp": 1777445307000
  },
  "raw_data_hex": "..."
}
```

> Pending transactions are typically packed into blocks within ≈ 3 seconds; in practice they almost always disappear from pending instantly, so this call most often returns `{}`.

Returns `{}` if the transaction is not in pending (already packed or expired).

### Error responses

| Method | Trigger | Response |
|---|---|---|
| GET / POST | Request body exceeds [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413 or HTTP 200 with `Error` |
| GET | `value` cannot be decoded as hex | `{"Error": "internal server error"}` |
| POST | `value` cannot be decoded as hex | `{"Error": "<line>:<column>: INVALID hex String"}` |
| GET / POST | `value` is missing or decodes to a length other than 32 bytes | `{"Error": "internal server error"}` |
| POST | Malformed JSON body | `{"Error": "INVALID JSON body"}` |
| POST | Malformed URL-encoded form | `{"Error": "INVALID form body"}` |
| POST | Protobuf field decoding fails | `{"Error": "<decoder message>"}` |
| GET / POST | Unexpected server error | `{"Error": "internal server error"}` |
