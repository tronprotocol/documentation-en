# /wallet/updateaccount

Set an account's name (`account_name`). When `getAllowUpdateAccountName` is `0`, account names must be unique and cannot be changed once set.

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/UpdateAccountServlet.java`
- Method: `POST` (`GET` is not implemented)
- Contract: `protocol.AccountUpdateContract` (`account_contract.proto`)

## Request parameters

| Field | Type | Required | Description |
|---|---|---|---|
| `owner_address` | string | Yes | Account address |
| `account_name` | string | No | New account name, encoded as hex when `visible=false` or UTF-8 text when `visible=true`. If omitted, it defaults to an empty value, which the validator permits. |
| `Permission_id` | int32 | No | Multi-sig permission ID. See [Common conventions](../index.md#common-conventions) |
| `visible` | bool | No | Format for addresses and text fields |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/updateaccount \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "account_name": "6e69636b6e616d65"
}
'
```

## Response

Returns an unsigned `protocol.Transaction`.

Response example (`txID`, `ref_block_*`, `expiration`, `timestamp`, and `raw_data_hex` vary by the moment of construction):

```json
{
  "visible": false,
  "txID": "cc4a646f211c1f92a6b1491ee625c7f6d055d031eba38e3fe8bfe2075ecc11c9",
  "raw_data": {
    "contract": [
      {
        "parameter": {
          "value": {
            "account_name": "6e69636b6e616d65",
            "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9"
          },
          "type_url": "type.googleapis.com/protocol.AccountUpdateContract"
        },
        "type": "AccountUpdateContract"
      }
    ],
    "ref_block_bytes": "2704",
    "ref_block_hash": "f6ca8374136773d8",
    "expiration": 1777445880000,
    "timestamp": 1777445820842
  },
  "raw_data_hex": "0a0227042208f6ca8374136773d840c0819fc0dd335a5b080a12570a32747970652e676f6f676c65617069732e636f6d2f70726f746f636f6c2e4163636f756e74557064617465436f6e747261637412210a086e69636b6e616d65121541dd791d6b49e190062d650e6a23c575510d35f2f970aab39bc0dd33"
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
| `account_name` exceeds 200 bytes | `{"Error": "Invalid accountName"}` |
| `owner_address` is not a valid 21-byte address | `{"Error": "Invalid ownerAddress"}` |
| `owner_address` does not exist on chain | `{"Error": "Account does not exist"}` |
| Account already has an `account_name` and `AllowUpdateAccountName=0` | `{"Error": "This account name is already existed"}` |
| The `account_name` is already taken by another account and `AllowUpdateAccountName=0` | `{"Error": "This name is existed"}` |
| Unexpected server error | `{"Error": "internal server error"}` |
