# /wallet/proposaldelete

Cancel a proposal you created (proposer only).

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/ProposalDeleteServlet.java`
- Method: `POST`
- Contract: `protocol.ProposalDeleteContract`

## Request parameters

| Field | Type | Required | Description |
|---|---|---|---|
| `owner_address` | string | Yes | Proposer address |
| `proposal_id` | int64 | Yes | Proposal ID |
| `Permission_id` | int32 | No | Multi-sig permission ID. See [Common conventions](../index.md#common-conventions) |
| `visible` | bool | No | Address format |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/proposaldelete \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address": "419c7c7049d26108be0dcb5f78479c6ff27ba101d1",
  "proposal_id":   1
}
'
```

## Response

In [`/wallet/listproposals`](listproposals.md), an omitted `state` means `PENDING`. Choose a pending proposal that has not expired and whose `proposer_address` matches `owner_address`. If the example account is not the proposer, the node returns the following error.

```json
{"Error": "Proposal[1] is not proposed by 419c7c7049d26108be0dcb5f78479c6ff27ba101d1"}
```

Example unsigned `protocol.Transaction` for the proposer to cancel proposal `1` while it is pending (`txID` / `ref_block_*` / `expiration` / `timestamp` / `raw_data_hex` semantics are the same as [`/wallet/createtransaction`](../tx-build-and-broadcast/createtransaction.md)):

```json
{
  "visible": false,
  "txID": "<computed from raw_data>",
  "raw_data": {
    "contract": [
      {
        "parameter": {
          "value": {
            "owner_address": "41217179d498883cdbda5699402905d1feb258796c",
            "proposal_id":   1
          },
          "type_url": "type.googleapis.com/protocol.ProposalDeleteContract"
        },
        "type": "ProposalDeleteContract"
      }
    ],
    "ref_block_bytes": "<reference block selected by trx.reference.block; default: solid>",
    "ref_block_hash":  "<reference block selected by trx.reference.block; default: solid>",
    "expiration":      "<head block timestamp + trx.expiration.timeInMilliseconds (default interval: 60_000 ms)>",
    "timestamp":       "<construction wall-clock time>"
  },
  "raw_data_hex": "<protobuf encoding of raw_data>"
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
| Proposal ID exceeds the latest ID or is missing from storage | `{"Error": "Proposal[<id>] not exists"}` |
| `owner_address` does not match the proposal's `proposer_address` | `{"Error": "Proposal[<id>] is not proposed by <address>"}` |
| Proposal expired | `{"Error": "Proposal[<id>] expired"}` |
| Proposal canceled | `{"Error": "Proposal[<id>] canceled"}` |
| Unexpected server error | `{"Error": "internal server error"}` |
