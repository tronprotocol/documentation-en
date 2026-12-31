# /wallet/listwitnesses

Get the list of all SR candidates.

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/ListWitnessesServlet.java`
- Method: `GET` / `POST`
- Response: `api.WitnessList`
- Solidity endpoint: `/walletsolidity/listwitnesses`

## Request parameters

For both GET and POST, pass `visible` in the URL query. The servlet does not parse a JSON request body.

| Field | Method | Type | Required | Description |
|---|---|---|---|---|
| `visible` | GET / POST | bool | No | Address format (`url` in the response is a proto `string` and is not affected by `visible`) |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/listwitnesses \
     --header 'accept: application/json'
```
## Response

| Field | Type | Description |
|---|---|---|
| `witnesses` | repeated Witness | Candidate list |

`Witness` (`Tron.proto`) fields:

| Field | Type | Description |
|---|---|---|
| `address` | string | Candidate address |
| `voteCount` | int64 | Stored vote count. For totals that include vote changes in the current cycle, use [`/wallet/getpaginatednowwitnesslist`](getpaginatednowwitnesslist.md). |
| `pubKey` | string(hex) | Public key |
| `url` | string | Candidate URL |
| `totalProduced` | int64 | Cumulative blocks produced |
| `totalMissed` | int64 | Cumulative missed blocks |
| `latestBlockNum` | int64 | Latest produced block height |
| `latestSlotNum` | int64 | Latest slot |
| `isJobs` | bool | Whether currently an active SR (top 27) |

Response example (Nile, one candidate shown):

```json
{
  "witnesses": [
    {
      "address": "419c7c7049d26108be0dcb5f78479c6ff27ba101d1",
      "voteCount": 2320142029,
      "url": "http://sr-15.com",
      "totalProduced": 1897834,
      "totalMissed": 252,
      "latestBlockNum": 66987961,
      "latestSlotNum": 592482103,
      "isJobs": true
    }
  ]
}
```

### Error responses

| Method | Trigger | Response |
|---|---|---|
| GET / POST | Request body exceeds [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413 from the shared handler |
| GET / POST | Unexpected server error | `{"Error": "internal server error"}` |
