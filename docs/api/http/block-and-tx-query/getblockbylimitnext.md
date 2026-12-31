# /wallet/getblockbylimitnext

Get the list of blocks in the range `[startNum, endNum)` (endNum is exclusive).

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/GetBlockByLimitNextServlet.java`
- Method: `GET` / `POST`
- Request: `api.BlockLimit`
- Solidity endpoint: `/walletsolidity/getblockbylimitnext`

## Request parameters

GET reads these fields from URL query parameters. POST accepts a JSON request body or an `application/x-www-form-urlencoded` form.

| Field | Method | Type | Required | Description |
|---|---|---|---|---|
| `startNum` | GET | int64 | Yes | Starting block number (inclusive) |
| `startNum` | POST | int64 | No | Starting block number (inclusive); Protobuf default is `0` |
| `endNum` | GET | int64 | Yes | Ending block number (exclusive) |
| `endNum` | POST | int64 | No | Ending block number (exclusive); Protobuf default is `0` |
| `visible` | GET / POST | bool | No | Format for addresses and text fields |

`endNum` must be positive and greater than `startNum`. The range can include at most 100 blocks.

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getblockbylimitnext \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{ "startNum": 66987565, "endNum": 66987567 }
'
```
## Response

Returns `api.BlockList`:

| Field | Type | Description |
|---|---|---|
| `block` | repeated Block | Block array |

Response example (`transactions` body omitted):

```json
{
  "block": [
    {
      "blockID": "0000000003fe262d52bfa4b2814f816fd2e57af5b98a33d60d8630a03a908e0e",
      "block_header": {
        "raw_data": {
          "number": 66987565,
          "txTrieRoot": "faf8fe3858339ead25cc892461c82a59b84dca4a51c45b026676bf3f45a352a2",
          "witness_address": "41b2f713d57dbcec679d93a8849fa0cd0e4db594ba",
          "parentHash": "0000000003fe262c85cd6b02033f4c3e5c1efa35de256a17bd906dc61fb1aeed",
          "version": 34,
          "timestamp": 1777445121000
        },
        "witness_signature": "5b3cf6cb15d52947989f7726f4907a144b39ccd667a1a0f98707b40cdfe65b96173ddf34ae8dcc5e78f136e0cf903a15c7128984aa2191f02333209d1879d3f900"
      },
      "transactions": [ /* ... */ ]
    },
    {
      "blockID": "0000000003fe262e...",
      "block_header": { /* ... */ },
      "transactions": [ /* ... */ ]
    }
  ]
}
```

An invalid range returns `{}`. A valid range with no available blocks returns `{"block":[]}`.

### Error responses

| Method | Trigger | Response |
|---|---|---|
| GET / POST | Request body exceeds [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413 or HTTP 200 with `Error` |
| GET | `startNum` or `endNum` is missing or is not a valid `int64` | `{"Error": "internal server error"}` |
| POST | Malformed JSON body | `{"Error": "INVALID JSON body"}` |
| POST | Malformed URL-encoded form | `{"Error": "INVALID form body"}` |
| POST | Protobuf field decoding fails | `{"Error": "<decoder message>"}` |
| GET / POST | Unexpected server error | `{"Error": "internal server error"}` |
