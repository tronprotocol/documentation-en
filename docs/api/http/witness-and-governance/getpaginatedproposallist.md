# /wallet/getpaginatedproposallist

Paginated query of proposals.

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/GetPaginatedProposalListServlet.java`
- Method: `GET` / `POST`
- Response: `api.ProposalList`

## Request parameters

GET reads these fields from URL query parameters; POST reads them from a JSON request body.

| Field | Method | Type | Required | Description |
|---|---|---|---|---|
| `offset` | GET | int64 | Yes | Query proposals starting from ID `offset + 1` |
| `offset` | POST | int64 | No | Query proposals starting from ID `offset + 1`; Protobuf default is `0` |
| `limit` | GET | int64 | Yes | Page size, capped at 1000 |
| `limit` | POST | int64 | No | Page size, capped at 1000; Protobuf default is `0`, which returns `{}` |
| `visible` | GET / POST | bool | No | Address format |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getpaginatedproposallist \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "offset": 0,
  "limit": 1
}
'
```
## Response

Same fields as [`/wallet/listproposals`](listproposals.md). Returns `{}` if `offset` is negative or at least the latest proposal ID, or if `limit` is zero or negative.

Response example (Nile, `limit=1`, only one approval shown):

```json
{
  "proposals": [
    {
      "proposal_id": 1,
      "proposer_address": "41217179d498883cdbda5699402905d1feb258796c",
      "parameters": [
        { "key": 9,  "value": 1 },
        { "key": 10, "value": 1 }
      ],
      "expiration_time": 1572597600000,
      "create_time": 1572596523000,
      "approvals": [
        "41217179d498883cdbda5699402905d1feb258796c"
      ],
      "state": "APPROVED"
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
| POST | Protobuf field decoding fails | `{"Error": "<decoder message>"}` |
| GET / POST | Unexpected server error | `{"Error": "internal server error"}` |
