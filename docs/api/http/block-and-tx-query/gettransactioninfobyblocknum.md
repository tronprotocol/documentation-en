# /wallet/gettransactioninfobyblocknum

Return the array of `TransactionInfo` (execution results) for all transactions in the block, by block number.

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/GetTransactionInfoByBlockNumServlet.java`
- Method: `GET` / `POST`
- Request: `api.NumberMessage`
- Response: `api.TransactionInfoList`
- Solidity endpoint: `/walletsolidity/gettransactioninfobyblocknum`

## Request parameters

GET reads these fields from URL query parameters. POST accepts a JSON request body or an `application/x-www-form-urlencoded` form.

| Field | Method | Type | Required | Description |
|---|---|---|---|---|
| `num` | GET | int64 | Yes | Block number |
| `num` | POST | int64 | No | Block number; Protobuf default `0` returns `{}` |
| `visible` | GET / POST | bool | No | Format for addresses and text fields; when `visible=true` the servlet additionally rewrites `log[].address` (EVM 20 bytes) by prepending `0x41` and converting to base58 |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/gettransactioninfobyblocknum \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "num": 66987565
}
'
```
## Response

Returns a JSON array (equivalent to the original `TransactionInfoList.transactionInfo`); each element has the same structure as [`/wallet/gettransactioninfobyid`](gettransactioninfobyid.md).

> **Note**: To parse event logs from the returned transactions, please ensure each transaction's result is "success" first — this alignment is recommended for data consistency. 

Response example (block 66987565 contains 4 transactions; first 2 shown):

```json
[
  {
    "id": "ff44a2823a870c12f12a4ca6e7647650356bc2bb5e02c5855312cf2db4c950c1",
    "fee": 267000,
    "blockNumber": 66987565,
    "blockTimeStamp": 1777445121000,
    "contractResult": [""],
    "receipt": { "net_fee": 267000 }
  },
  {
    "id": "0419405287081aa44f4d78725e6fabac8d14e71abf9e28825ad4f4e61a5bccb7",
    "fee": 267000,
    "blockNumber": 66987565,
    "blockTimeStamp": 1777445121000,
    "contractResult": [""],
    "receipt": { "net_fee": 267000 }
  }
]
```

An empty block (no transactions) returns `[]`; `num <= 0` returns `{}`.

### Error responses

| Method | Trigger | Response |
|---|---|---|
| GET / POST | Request body exceeds [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413 or HTTP 200 with `Error` |
| GET | `num` is missing or is not a valid `int64` | `{"Error": "internal server error"}` |
| POST | Malformed JSON body | `{"Error": "INVALID JSON body"}` |
| POST | Malformed URL-encoded form | `{"Error": "INVALID form body"}` |
| POST | Protobuf field decoding fails | `{"Error": "<decoder message>"}` |
| GET / POST | Unexpected server error | `{"Error": "internal server error"}` |
