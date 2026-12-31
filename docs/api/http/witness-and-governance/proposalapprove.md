# /wallet/proposalapprove

A registered SR candidate can approve a proposal or withdraw a previous approval. Only approvals from active SRs count when the proposal is evaluated.

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/ProposalApproveServlet.java`
- Method: `POST`
- Contract: `protocol.ProposalApproveContract`

## Request parameters

| Field | Type | Required | Description |
|---|---|---|---|
| `owner_address` | string | Yes | Address of a registered SR candidate |
| `proposal_id` | int64 | Yes | Proposal ID |
| `is_add_approval` | bool | No | `true` = approve, `false` = withdraw approval; omitted defaults to `false` |
| `Permission_id` | int32 | No | Multi-sig permission ID. See [Common conventions](../index.md#common-conventions) |
| `visible` | bool | No | Address format |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/proposalapprove \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address":   "419c7c7049d26108be0dcb5f78479c6ff27ba101d1",
  "proposal_id":     1,
  "is_add_approval": true
}
'
```

## Response

Choose an unexpired, pending proposal from [`/wallet/listproposals`](listproposals.md). An omitted `state` means `PENDING`. Check `expiration_time` before submitting the request. If proposal `1` has expired, the node returns the following error.

```json
{"Error": "Proposal[1] expired"}
```

If you omit `is_add_approval`, the node builds a transaction to withdraw approval. The request fails if the candidate has not approved the proposal.

Example unsigned `protocol.Transaction` for approving proposal `1` while it is pending (`txID` / `ref_block_*` / `expiration` / `timestamp` / `raw_data_hex` semantics are the same as [`/wallet/createtransaction`](../tx-build-and-broadcast/createtransaction.md)):

```json
{
  "visible": false,
  "txID": "<computed from raw_data>",
  "raw_data": {
    "contract": [
      {
        "parameter": {
          "value": {
            "owner_address":   "419c7c7049d26108be0dcb5f78479c6ff27ba101d1",
            "proposal_id":     1,
            "is_add_approval": true
          },
          "type_url": "type.googleapis.com/protocol.ProposalApproveContract"
        },
        "type": "ProposalApproveContract"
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
| `owner_address` is not registered as an SR candidate | `{"Error": "Witness[<address>] not exists"}` |
| Proposal ID exceeds the latest ID or is missing from storage | `{"Error": "Proposal[<id>] not exists"}` |
| Proposal expired | `{"Error": "Proposal[<id>] expired"}` |
| Proposal canceled | `{"Error": "Proposal[<id>] canceled"}` |
| `is_add_approval=false` but no prior approval | `{"Error": "Witness[<address>]has not approved proposal[<id>] before"}` |
| `is_add_approval=true` but already approved | `{"Error": "Witness[<address>]has approved proposal[<id>] before"}` |
| Unexpected server error | `{"Error": "internal server error"}` |
