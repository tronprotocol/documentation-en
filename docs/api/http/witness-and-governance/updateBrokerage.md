# /wallet/updateBrokerage

A registered SR candidate can update its reward share ratio (brokerage). The updated brokerage takes effect in the next maintenance cycle.

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/UpdateBrokerageServlet.java`
- Method: `POST`
- Contract: `protocol.UpdateBrokerageContract` (`storage_contract.proto`)

## Request parameters

| Field | Type | Required | Description |
|---|---|---|---|
| `owner_address` | string | Yes | Address of a registered SR candidate |
| `brokerage` | int32 | No | New brokerage percentage 0–100; omitted defaults to `0`, which is valid |
| `Permission_id` | int32 | No | Multi-sig permission ID. See [Common conventions](../index.md#common-conventions) |
| `visible` | bool | No | Address format |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/updateBrokerage \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address": "419c7c7049d26108be0dcb5f78479c6ff27ba101d1",
  "brokerage": 20
}
'
```

## Response

Returns an unsigned `protocol.Transaction`.

Response example (`txID`, `ref_block_*`, `expiration`, `timestamp`, `raw_data_hex` vary with construction moment):

```json
{
  "visible": false,
  "txID": "63732aa3bc1e95227af2d09782d430f7032ee9500bf035d4fd82001f50744745",
  "raw_data": {
    "contract": [
      {
        "parameter": {
          "value": {
            "brokerage": 20,
            "owner_address": "419c7c7049d26108be0dcb5f78479c6ff27ba101d1"
          },
          "type_url": "type.googleapis.com/protocol.UpdateBrokerageContract"
        },
        "type": "UpdateBrokerageContract"
      }
    ],
    "ref_block_bytes": "27c9",
    "ref_block_hash": "c22bba19ac9d6cf3",
    "expiration": 1777446471000,
    "timestamp": 1777446411781
  },
  "raw_data_hex": "0a0227c92208c22bba19ac9d6cf340d88ac3c0dd335a55083112510a34747970652e676f6f676c65617069732e636f6d2f70726f746f636f6c2e55706461746542726f6b6572616765436f6e747261637412190a15419c7c7049d26108be0dcb5f78479c6ff27ba101d110147085bcbfc0dd33"
}
```

### Error responses

| Trigger | Response |
|---|---|
| Request body exceeds [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413 or HTTP 200 with `Error` |
| Malformed JSON body | `{"Error": "INVALID JSON body"}` |
| Malformed URL-encoded form | `{"Error": "INVALID form body"}` |
| Protobuf field decoding fails | `{"Error": "<decoder message>"}` |
| `Permission_id` fails the 32-bit integer check | `{"Error": "invalid Permission_id: expect a 32-bit integer"}` |
| ChangeDelegation proposal not enabled on the chain | `{"Error": "contract type error, unexpected type [UpdateBrokerageContract]"}` |
| Decoded `owner_address` is invalid | `{"Error": "Invalid ownerAddress"}` |
| `brokerage` not in [0, 100] | `{"Error": "Invalid brokerage"}` |
| `owner_address` is not registered as an SR candidate | `{"Error": "Not existed witness:<address hex>"}` |
| The witness record exists but the owner account does not | `{"Error": "Account does not exist"}` |
| Unexpected server error | `{"Error": "internal server error"}` |
