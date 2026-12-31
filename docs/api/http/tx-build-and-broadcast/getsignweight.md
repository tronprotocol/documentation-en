# /wallet/getsignweight

Validate a partially-signed multi-sig transaction; returns the current weight and whether it has reached the threshold.

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/GetTransactionSignWeightServlet.java`
- Method: `POST`
- Response: `api.TransactionSignWeight` (`api.proto`)

## Request parameters

Pass the JSON form of `protocol.Transaction` directly (with the collected `signature`s):

| Field | Type | Required | Description |
|---|---|---|---|
| `raw_data` | object | Yes | Same as the [`createtransaction`](createtransaction.md) response. `raw_data.contract` must contain exactly one contract |
| `raw_data_hex` | string | No (node ignores) | Same as [`broadcasttransaction`](broadcasttransaction.md): client display helper, not used for signature verification |
| `signature` | string[] | No | Each hex signature must decode to `65`–`68` bytes. If omitted, `current_weight` remains `0` |
| `visible` | bool | No | Controls address / bytes-field formatting; `result.message` is a protobuf string and remains JSON text regardless of `visible` |

Example: the request body is a Transaction JSON with `signature`, structured the same as [`/wallet/broadcasttransaction`](broadcasttransaction.md).

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getsignweight \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "raw_data":     { "...": "..." },
  "raw_data_hex": "0a02...",
  "signature":    ["b8c0...01"]
}
'
```

> The above is a placeholder. The endpoint also accepts an empty or omitted `signature` array. In that case, `current_weight` defaults to `0` and is omitted from JSON.

## Response

| Field | Type | Description |
|---|---|---|
| `permission` | Permission | The currently effective permission |
| `current_weight` | int64 | Currently accumulated weight |
| `result.code` | enum | `ENOUGH_PERMISSION` / `NOT_ENOUGH_PERMISSION` / `SIGNATURE_FORMAT_ERROR` / `COMPUTE_ADDRESS_ERROR` / `PERMISSION_ERROR` / `OTHER_ERROR` |
| `result.message` | string | Error description as JSON text, independent of `visible` |
| `transaction` | TransactionExtention | The submitted transaction with the original signature bytes, even if address recovery or permission checks fail. Early errors below omit this field |
| `approved_list` | repeated bytes | base58 address array when `visible=true`; hex (21 bytes, `41` prefix) when `visible=false` |

Response example:

```json
{
  "permission": {
    "type":            "Active",
    "id":              2,
    "permission_name": "active",
    "threshold":       2,
    "keys": [
      { "address": "41dd791d6b49e190062d650e6a23c575510d35f2f9", "weight": 1 },
      { "address": "4192ad11c1bf16b3b14b0bd6b5c7e2db73a0b5e83a", "weight": 1 }
    ]
  },
  "current_weight": 1,
  "approved_list":  ["41dd791d6b49e190062d650e6a23c575510d35f2f9"],
  "result":         { "code": "NOT_ENOUGH_PERMISSION" },
  "transaction": {
    "txid":        "<computed from raw_data>",
    "result":      { "result": true },
    "transaction": { "...": "..." }
  }
}
```

When `current_weight >= permission.threshold`, the result code is `ENOUGH_PERMISSION` (the default enum value, omitted from JSON). This confirms only the selected permission's signature threshold. Broadcast still checks signature length, TAPOS, expiration, and transaction validity.

This query uses strict ECDSA validation to recover signer addresses even when [chain parameter 100](../witness-and-governance/getchainparameters.md) is disabled.

The protobuf JSON parser also accepts a single hex string for `signature` as a one-element list; a non-array value does not always cause a parse error. Use the documented array form for normal requests.

### Error responses

The node reports validation failures in `result.code` and `result.message` (HTTP 200).

- If `raw_data.contract` has more than one entry or the signature count exceeds the network limit, the node returns `OTHER_ERROR` without `transaction`.
- If any decoded signature is shorter than `65` bytes or longer than `68` bytes, the node returns `SIGNATURE_FORMAT_ERROR` without `transaction`.
- After these checks, an empty `raw_data.contract` array returns `OTHER_ERROR` with `Invalid transaction: no valid contract` and includes `transaction`. This also applies if the node drops the only contract because it cannot decode `parameter.value`.

Errors decoding the request body or the outer transaction fields use a top-level `Error` field.

| Trigger | Response |
|---|---|
| Request body exceeds [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413 or HTTP 200 with `Error` |
| Malformed JSON body | `{"Error": "INVALID JSON body"}` |
| Malformed URL-encoded form | `{"Error": "INVALID form body"}` |
| Missing or null `raw_data` | `{"Error": "Field 'raw_data' is missing"}` |
| Missing or null `raw_data.contract` | `{"Error": "Field 'contract' is missing"}` |
| Wrong type for `raw_data` or `raw_data.contract` | For example, `{"Error": "Field 'raw_data' is not an object"}` or `{"Error": "Field 'contract' is not an array"}`. The node also accepts strings containing the expected JSON structure |
| Invalid signature hex | `{"Error": "<line>:<column>: INVALID hex String"}` |
| A `raw_data` field fails to decode during the final protobuf parse | `{"Error": "<decoder message>"}` |
| Unexpected server error | `{"Error": "internal server error"}` |
