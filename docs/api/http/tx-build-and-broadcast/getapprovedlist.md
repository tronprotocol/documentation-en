# /wallet/getapprovedlist

Return the transaction's signing addresses after validating all signatures against the account's current permissions. If validation fails, return an error without an approved-address list.

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/GetTransactionApprovedListServlet.java`
- Method: `POST`
- Response: `api.TransactionApprovedList` (`api.proto`)

## Request parameters

Same body as [`/wallet/getsignweight`](getsignweight.md):

| Field | Type | Required | Description |
|---|---|---|---|
| `raw_data` | object | Yes | Same as the [`createtransaction`](createtransaction.md) response. `raw_data.contract` must contain exactly one contract |
| `raw_data_hex` | string | No (node ignores) | Same as [`broadcasttransaction`](broadcasttransaction.md): client display helper, not used for signature verification |
| `signature` | string[] | No | Each hex signature must decode to `65`–`68` bytes. If omitted, the approved-address list is empty when the account and permission checks pass |
| `visible` | bool | No | Controls address / bytes-field formatting; `result.message` is a protobuf string and remains JSON text regardless of `visible` |

Example: the request body is a Transaction JSON with `signature`, structured the same as [`/wallet/broadcasttransaction`](broadcasttransaction.md).

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getapprovedlist \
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

> The above is a placeholder. A real permission check normally uses a multi-sig transaction JSON produced by [`/wallet/createtransaction`](createtransaction.md) and then signed, but the endpoint also accepts an empty or omitted `signature` array and returns no approved addresses if the account and permission checks pass.

## Response

| Field | Type | Description |
|---|---|---|
| `approved_list` | repeated bytes | Signed addresses; base58 array when `visible=true`, hex (21 bytes, `41` prefix) when `visible=false` |
| `result.code` | enum | `SUCCESS` / `SIGNATURE_FORMAT_ERROR` / `COMPUTE_ADDRESS_ERROR` / `OTHER_ERROR` |
| `result.message` | string | Error description as JSON text, independent of `visible` |
| `transaction` | TransactionExtention | The submitted transaction with the original signature bytes, even if address recovery or permission checks fail. Early errors below omit this field |

On success, `result.code` has the protobuf default `SUCCESS` and is omitted from JSON, so the result object is `{}` when there is no message.

Response example:

```json
{
  "approved_list": ["41dd791d6b49e190062d650e6a23c575510d35f2f9"],
  "result":       {},
  "transaction": {
    "txid":        "<computed from raw_data>",
    "result":      { "result": true },
    "transaction": { "...": "..." }
  }
}
```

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
