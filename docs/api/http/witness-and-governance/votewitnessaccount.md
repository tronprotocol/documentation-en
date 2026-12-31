# /wallet/votewitnessaccount

Build an unsigned transaction to vote for Super Representative (SR) candidates. When executed, the transaction replaces all of the account’s previous votes.

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/VoteWitnessAccountServlet.java`
- Method: `POST`
- Contract: `protocol.VoteWitnessContract` (`witness_contract.proto`)

## Request parameters

| Field | Type | Required | Description |
|---|---|---|---|
| `owner_address` | string | Yes | Voter account address |
| `votes` | `array<Vote>` | Yes | Vote list (1–30 entries) |
| `votes[].vote_address` | string | Yes | SR candidate address |
| `votes[].vote_count` | int64 | Yes | Positive vote count. Each vote requires 1 TRON Power. |
| `Permission_id` | int32 | No | Multi-sig permission ID. See [Common conventions](../index.md#common-conventions) |
| `visible` | bool | No | Address format |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/votewitnessaccount \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "votes": [
    {
      "vote_address": "419c7c7049d26108be0dcb5f78479c6ff27ba101d1",
      "vote_count": 100
    }
  ]
}
'
```

## Response

The total number of votes must not exceed the account's TRON Power. If the account has no TRON Power, the example request for 100 votes fails. The error shows the total vote count multiplied by 1,000,000.

```json
{"Error": "The total number of votes[100000000] is greater than the tronPower[0]"}
```

When validation passes, returns an unsigned `protocol.Transaction`. Structure outline (`txID` / `ref_block_*` / `expiration` / `timestamp` / `raw_data_hex` semantics are the same as [`/wallet/createtransaction`](../tx-build-and-broadcast/createtransaction.md)):

```json
{
  "visible": false,
  "txID": "<computed from raw_data>",
  "raw_data": {
    "contract": [
      {
        "parameter": {
          "value": {
            "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9",
            "votes": [
              {
                "vote_address": "419c7c7049d26108be0dcb5f78479c6ff27ba101d1",
                "vote_count": 100
              }
            ]
          },
          "type_url": "type.googleapis.com/protocol.VoteWitnessContract"
        },
        "type": "VoteWitnessContract"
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
| `votes` list is empty | `{"Error": "VoteNumber must more than 0"}` |
| `votes` has more than 30 entries | `{"Error": "VoteNumber more than maxVoteNumber 30"}` |
| Decoded `votes[].vote_address` is invalid | `{"Error": "Invalid vote address!"}` |
| `votes[].vote_count <= 0` | `{"Error": "vote count must be greater than 0"}` |
| Candidate address has no corresponding account | `{"Error": "Account[<address>] not exists"}` |
| Address is not an SR candidate | `{"Error": "Witness[<address>] not exists"}` |
| Owner account does not exist | `{"Error": "Account[<address>] not exists"}` |
| Total votes exceed the account's TRON Power | `{"Error": "The total number of votes[<n>] is greater than the tronPower[<m>]"}` |
| Overflow when adding the votes or multiplying the total by 1,000,000 | `{"Error": "<overflow message>"}` |
| Unexpected server error | `{"Error": "internal server error"}` |
