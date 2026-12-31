# /wallet/proposalcreate

A registered SR candidate can propose changes to chain parameters.

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/ProposalCreateServlet.java`
- Method: `POST`
- Contract: `protocol.ProposalCreateContract` (`proposal_contract.proto`)

## Request parameters

| Field | Type | Required | Description |
|---|---|---|---|
| `owner_address` | string | Yes | Address of a registered SR candidate |
| `parameters` | array<{key, value}> | Yes | Proposal parameter entries; `key` is the parameter index, `value` is the target value |
| `Permission_id` | int32 | No | Multi-sig permission ID. See [Common conventions](../index.md#common-conventions) |
| `visible` | bool | No | Address format |

Proposal entries use numeric chain-parameter indices as `key` values. The [`/wallet/getchainparameters`](getchainparameters.md) response uses string parameter names instead; for example, proposal parameter `20` corresponds to `getAllowMultiSign` in the query response.

Once the network supports parameter `101` (`CLOSE_EXCHANGE`), proposals can raise `getCloseExchange` only one level at a time (`0 → 1 → 2`). A proposal may combine `101` with other valid parameters. If `getCloseExchange` is already `1` or `2`, new proposals cannot set `12` (`EXCHANGE_CREATE_FEE`) or `98` (`ALLOW_HARDEN_EXCHANGE_CALCULATION`).

> Send `parameters` as an array of `{"key": N, "value": V}` entries. A map such as `{"20": 1}` leaves the entry’s key and value at `0` and fails validation for parameter `0`.

Example (proposal that sets parameter 20 `getAllowMultiSign` to 1):

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/proposalcreate \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address": "419c7c7049d26108be0dcb5f78479c6ff27ba101d1",
  "parameters": [
    {"key": 20, "value": 1}
  ]
}
'
```

## Response

Returns an unsigned `protocol.Transaction`.

Response example (`txID`, `ref_block_*`, `expiration`, `timestamp`, `raw_data_hex` vary with construction moment):

```json
{
  "visible": false,
  "txID": "e7676fa5abbca3ad505d1272c6231246e0906bf49613b60e608455bcefb7da56",
  "raw_data": {
    "contract": [
      {
        "parameter": {
          "value": {
            "owner_address": "419c7c7049d26108be0dcb5f78479c6ff27ba101d1",
            "parameters": [
              { "key": 20, "value": 1 }
            ]
          },
          "type_url": "type.googleapis.com/protocol.ProposalCreateContract"
        },
        "type": "ProposalCreateContract"
      }
    ],
    "ref_block_bytes": "27e2",
    "ref_block_hash": "c4c88851291881b3",
    "expiration": 1777446546000,
    "timestamp": 1777446488573
  },
  "raw_data_hex": "0a0227e22208c4c88851291881b340d0d4c7c0dd335a58081012540a33747970652e676f6f676c65617069732e636f6d2f70726f746f636f6c2e50726f706f73616c437265617465436f6e7472616374121d0a15419c7c7049d26108be0dcb5f78479c6ff27ba101d112040814100170fd93c4c0dd33"
}
```

### Error responses

| Trigger | Response |
|---|---|
| Request body exceeds [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413 or HTTP 200 with `Error` |
| Malformed JSON body | `{"Error": "INVALID JSON body"}` |
| Protobuf field decoding fails | `{"Error": "<decoder message>"}` |
| `Permission_id` fails the 32-bit integer check | `{"Error": "invalid Permission_id: expect a 32-bit integer"}` |
| Decoded `owner_address` is invalid | `{"Error": "Invalid address"}` |
| Owner account does not exist | `{"Error": "Account[<address>] not exists"}` |
| `owner_address` is not registered as an SR candidate | `{"Error": "Witness[<address>] not exists"}` |
| `parameters` is empty | `{"Error": "This proposal has no parameter."}` |
| Other invalid parameter or unmet prerequisite | `{"Error": "<validation message>"}` |
| Unexpected server error | `{"Error": "internal server error"}` |
