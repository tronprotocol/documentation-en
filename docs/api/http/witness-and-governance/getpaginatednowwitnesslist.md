# /wallet/getpaginatednowwitnesslist

Paginated query of all SR candidates, sorted by their current vote totals. These totals include vote changes in the current cycle; the results are not restricted to the 27 active SRs or to candidates with `isJobs=true`.

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/GetPaginatedNowWitnessListServlet.java`
- Method: `GET` / `POST`
- Response: `api.WitnessList`
- Solidity endpoint: `/walletsolidity/getpaginatednowwitnesslist`

## Request parameters

GET reads these fields from URL query parameters. POST accepts a JSON request body or an `application/x-www-form-urlencoded` form.

| Field | Method | Type | Required | Description |
|---|---|---|---|---|
| `offset` | GET | int64 | Yes | Starting offset |
| `offset` | POST | int64 | No | Starting offset; Protobuf default is `0` |
| `limit` | GET | int64 | Yes | Page size, capped at 1000 |
| `limit` | POST | int64 | No | Page size, capped at 1000; Protobuf default is `0`, which returns `{}` |
| `visible` | GET / POST | bool | No | Address format |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getpaginatednowwitnesslist \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "offset": 0,
  "limit": 2
}
'
```
## Response

Same fields as [`/wallet/listwitnesses`](listwitnesses.md), but `voteCount` includes the current cycle's vote changes before sorting and pagination. `/wallet/listwitnesses` returns the stored vote counts.

`limit <= 0`, `offset < 0`, or an offset beyond the candidate list returns `{}`. Values of `limit` above 1000 are silently reduced to 1000; advance the offset by the number of entries actually returned.

Response example (Nile, limit=2; `voteCount`, `latestBlockNum`, `latestSlotNum` change over time):

```json
{
  "witnesses": [
    {
      "address": "41608e7e1c6f6dcc1679ea512503e41ca0254e0948",
      "voteCount": 5405850746,
      "url": "http://sr-8.com",
      "totalProduced": 1891250,
      "totalMissed": 456,
      "latestBlockNum": 66987972,
      "latestSlotNum": 592482114,
      "isJobs": true
    },
    {
      "address": "4139e58c94e9877bbe5556ee7acc6d6d428a3929e9",
      "voteCount": 2322234750,
      "url": "http://sr-27.com",
      "totalProduced": 1896883,
      "totalMissed": 619,
      "latestBlockNum": 66987973,
      "latestSlotNum": 592482115,
      "isJobs": true
    }
  ]
}
```

### Error responses

| Method | Trigger | Response |
|---|---|---|
| GET / POST | Request body exceeds [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413 or HTTP 200 with `Error` |
| GET | `offset` or `limit` is missing or cannot be parsed as an int64 | `{"Error": "internal server error"}` |
| POST | Malformed JSON body | `{"Error": "INVALID JSON body"}` |
| POST | Malformed URL-encoded form | `{"Error": "INVALID form body"}` |
| POST | Protobuf field decoding fails | `{"Error": "<decoder message>"}` |
| GET / POST | The FullNode queries the latest block state during maintenance | `{"Error": "Service temporarily unavailable during maintenance period. Please try again later."}` |
| GET / POST | Unexpected server error | `{"Error": "internal server error"}` |
