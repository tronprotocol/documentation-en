# /wallet/getblock

Query a block by number or hash, optionally returning the full transaction list. Unified replacement for `getnowblock` / `getblockbynum` / `getblockbyid`.

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/GetBlockServlet.java`
- Method: `GET` / `POST`
- Request: `api.BlockReq`
- Solidity endpoint: `/walletsolidity/getblock`

## Request parameters

GET reads these fields from URL query parameters. POST accepts a JSON request body or an `application/x-www-form-urlencoded` form.

| Field | Method | Type | Required | Description |
|---|---|---|---|---|
| `id_or_num` | GET / POST | string | No | Block number (decimal string) or block hash hex; empty returns the latest block |
| `detail` | GET / POST | bool | No | Whether to return full `transactions`; if false only the header is returned (default false) |
| `visible` | GET / POST | bool | No | Format for addresses and text fields |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getblock \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{ "id_or_num": "66987565", "detail": false }
'
```
## Response

Returns `protocol.Block` (whether `transactions` is populated depends on `detail`); fields are the same as [`/wallet/getnowblock`](getnowblock.md).

Response example (`detail=false`, `transactions` omitted):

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
  }
}
```

Returns `{}` if not found.

### Error responses

| Method | Trigger | Response |
|---|---|---|
| GET / POST | Request body exceeds [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413 or HTTP 200 with `Error` |
| POST | Malformed JSON body | `{"Error": "INVALID JSON body"}` |
| POST | Malformed URL-encoded form | `{"Error": "INVALID form body"}` |
| POST | Protobuf field decoding fails | `{"Error": "<decoder message>"}` |
| GET / POST | `id_or_num` is a negative block number | `{"Error": "num must be non-positive number."}` |
| GET / POST | A nonempty `id_or_num` is neither an `int64` nor a 64-character hex hash | `{"Error": "id must be legal block hash."}` |
| GET / POST | The hash encodes a negative height or a height above the chain head | `{"Error": "id must be legal block hash."}` |
| GET / POST | Unexpected server error | `{"Error": "internal server error"}` |
