# /wallet/getBrokerage

Query the SR's current-cycle reward share ratio (brokerage).

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/GetBrokerageServlet.java`
- Method: `GET` / `POST`
- Solidity endpoint: `/walletsolidity/getBrokerage`

## Request parameters

GET reads `address` from the URL query. For POST, send `address` in a JSON or URL-encoded form body and set the matching `Content-Type`.

| Field | Method | Type | Required | Description |
|---|---|---|---|---|
| `address` | GET / POST | string | Yes | SR address in Base58Check or 42-character hex starting with `41` |
| `visible` | GET / POST | bool | No | Ignored. The node detects the address format automatically. |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getBrokerage \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "address": "419c7c7049d26108be0dcb5f78479c6ff27ba101d1"
}
'
```
## Response

| Field | Type | Description |
|---|---|---|
| `brokerage` | int | Percentage (0–100), default 20 |

Response example (Nile, sr-15):

```json
{ "brokerage": 100 }
```

`{"brokerage": 0}` means the SR keeps 0% of the rewards. A valid address with no brokerage record for the current cycle returns `{"brokerage": 20}`.

### Error responses

| Method | Trigger | Response |
|---|---|---|
| GET / POST | Request body exceeds [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413 or HTTP 200 with `Error` |
| GET / POST | `address` is missing, blank, or invalid in Base58Check or hex format | `{"Error": "INVALID address"}` |
| POST | Malformed JSON body | `{"Error": "INVALID JSON body"}` |
| GET / POST | Unexpected server error | `{"Error": "internal server error"}` |
