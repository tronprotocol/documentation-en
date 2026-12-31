# /wallet/listproposals

Get the list of all proposals.

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/ListProposalsServlet.java`
- Method: `GET` / `POST`
- Response: `api.ProposalList`

## Request parameters

For both GET and POST, pass `visible` in the URL query. The servlet does not parse a JSON request body.

| Field | Method | Type | Required | Description |
|---|---|---|---|---|
| `visible` | GET / POST | bool | No | Address format |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/listproposals \
     --header 'accept: application/json'
```
## Response

| Field | Type | Description |
|---|---|---|
| `proposals` | repeated Proposal | Proposals in descending order of creation time (same structure as [`/wallet/getproposalbyid`](getproposalbyid.md)) |

Response example (Nile, only proposal `1` and one of its approvals shown):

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
| GET / POST | Request body exceeds [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413 from the shared handler |
| GET / POST | Unexpected server error | `{"Error": "internal server error"}` |
