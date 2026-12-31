# /wallet/gettransactioncountbyblocknum

Returns the number of transactions contained in a given block number.

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/GetTransactionCountByBlockNumServlet.java`
- Method: `GET` / `POST`
- Request: `api.NumberMessage`
- Solidity endpoint: `/walletsolidity/gettransactioncountbyblocknum`

## Request parameters

GET reads these fields from URL query parameters. POST accepts a JSON request body or an `application/x-www-form-urlencoded` form.

| Field | Method | Type | Required | Description |
|---|---|---|---|---|
| `num` | GET | int64 | Yes | Block number |
| `num` | POST | int64 | No | Block number; Protobuf default is `0` |
| `int64_as_string` | GET | bool | No | GET only; when `true`, returns `count` as a JSON string |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/gettransactioncountbyblocknum \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{ "num": 66987565 }
'
```
## Response

| Field | Type | Description |
|---|---|---|
| `count` | int64 | Number of transactions in the block; returns 0 if the block does not exist |

Response example:

```json
{ "count": 4 }
```

With `?int64_as_string=true` on a GET request:

```json
{ "count": "4" }
```

### Error responses

| Method | Trigger | Response |
|---|---|---|
| GET / POST | Request body exceeds [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413 or HTTP 200 with `Error` |
| GET | `num` is missing or is not a valid `int64` | `{"Error": "internal server error"}` |
| POST | Malformed JSON body | `{"Error": "INVALID JSON body"}` |
| POST | Malformed URL-encoded form | `{"Error": "INVALID form body"}` |
| POST | Protobuf field decoding fails | `{"Error": "<decoder message>"}` |
| GET / POST | Unexpected server error | `{"Error": "internal server error"}` |
