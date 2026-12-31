# /wallet/gettransactionlistfrompending

Returns the list of all transaction IDs in the pending pool.

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/GetTransactionListFromPendingServlet.java`
- Method: `GET` / `POST`
- Response: `api.TransactionIdList`

## Request parameters

GET reads these fields from URL query parameters. POST accepts a JSON request body or an `application/x-www-form-urlencoded` form.

| Field | Method | Type | Required | Description |
|---|---|---|---|---|
| `visible` | GET / POST | bool | No | No effect (response has no bytes fields) |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/gettransactionlistfrompending \
     --header 'accept: application/json'
```
## Response

| Field | Type | Description |
|---|---|---|
| `txId` | repeated string | List of transaction ID hex strings |

Response example:

```json
{
  "txId": [
    "7a265c89822d2dd9ee2187a728db3f273784943d588fd7b79ce972fc14a3f1de",
    "93347d947c339a2a7df588d3a96a003ec8745a4e0ee93a8074db3f1a754f21b5"
  ]
}
```

An empty pool returns `{}`.

### Error responses

| Method | Trigger | Response |
|---|---|---|
| GET / POST | Request body exceeds [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413 or HTTP 200 with `Error` |
| POST | Malformed JSON body | `{"Error": "INVALID JSON body"}` |
| POST | Malformed URL-encoded form | `{"Error": "INVALID form body"}` |
| GET / POST | Unexpected server error | `{"Error": "internal server error"}` |
