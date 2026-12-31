# /wallet/getblockbynum

Query a block by block number.

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/GetBlockByNumServlet.java`
- Method: `GET` / `POST`
- Request: `api.NumberMessage`
- Solidity endpoint: `/walletsolidity/getblockbynum`

## Request parameters

GET reads these fields from URL query parameters. POST accepts a JSON request body or an `application/x-www-form-urlencoded` form.

| Field | Method | Type | Required | Description |
|---|---|---|---|---|
| `num` | GET / POST | int64 | No | Block number; omitted defaults to `0` for both GET and POST |
| `visible` | GET / POST | bool | No | Format for addresses and text fields |

GET example: `/wallet/getblockbynum?num=66987565`

POST example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getblockbynum \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{ "num": 66987565 }
'
```
## Response

Returns `protocol.Block`; fields are the same as [`/wallet/getnowblock`](getnowblock.md).

Response example (`transactions` body omitted):

```json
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
  "transactions": [ /* see /wallet/gettransactionbyid for a single-transaction example */ ]
}
```

Returns `{}` if the block number does not exist.

### Error responses

| Method | Trigger | Response |
|---|---|---|
| GET / POST | Request body exceeds [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413 or HTTP 200 with `Error` |
| GET | `num` is present but is not a valid `int64` | `{"Error": "internal server error"}` |
| POST | Malformed JSON body | `{"Error": "INVALID JSON body"}` |
| POST | Malformed URL-encoded form | `{"Error": "INVALID form body"}` |
| POST | Protobuf field decoding fails | `{"Error": "<decoder message>"}` |
| GET / POST | Unexpected server error | `{"Error": "internal server error"}` |
