# /wallet/broadcasttransaction

Broadcast a signed transaction.

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/BroadcastServlet.java`
- Method: `POST`
- Response: `api.Return` + `txid`

## Request parameters

Pass the JSON form of `protocol.Transaction` directly (i.e., the response from `createtransaction`-style endpoints plus signatures):

| Field | Type | Required | Description |
|---|---|---|---|
| `raw_data` | object | Yes | Same as the [`createtransaction`](createtransaction.md) response. `raw_data.contract` must contain exactly one contract. Omit `raw_data.auths` or leave it empty. The node re-serializes `raw_data` into protobuf bytes for SHA256 signature verification |
| `raw_data_hex` | string | No (node ignores) | Client-side display helper — the protobuf encoding of `raw_data`. **Not a proto field of `protocol.Transaction`**; `JsonFormat.merge` skips it during parse, so the node neither reads it nor cross-checks it against `raw_data`. Clients usually SHA256 it to derive `txID` when signing, but whether it matches or is even valid hex when broadcast does not affect processing |
| `signature` | string[] | No | Optional at JSON/Protobuf parsing time. Each hex-encoded signature must decode to `65`–`68` bytes (normally `130`–`136` hex characters); a supplied signature outside this range is rejected immediately with `SIGERROR`. An ordinary transaction normally needs one valid signature to broadcast successfully, while multi-sig transactions must satisfy the selected permission threshold. A missing or cryptographically invalid signature normally results in `SIGERROR` when signature validation is reached |
| `visible` | bool | No | Format of address / text fields |

The same signature-length validation is applied to transactions submitted through the gRPC `BroadcastTransaction` method and other API endpoints that use the node's transaction broadcast path.

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/broadcasttransaction \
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

> The example above is a placeholder; before actually calling, replace `raw_data` / `raw_data_hex` / `signature` with the signed content of a real unsigned transaction returned by [`/wallet/createtransaction`](createtransaction.md) etc.

## Response

| Field | Type | Description |
|---|---|---|
| `result` | bool | Whether this broadcast attempt succeeded; `false` is a protobuf default and is omitted from JSON. A failed P2P broadcast can occur after the transaction has entered the pool |
| `code` | enum | `SUCCESS` (default, omitted from JSON) / `SIGERROR` / `CONTRACT_VALIDATE_ERROR` / `CONTRACT_EXE_ERROR` / `BANDWITH_ERROR` / `DUP_TRANSACTION_ERROR` / `TAPOS_ERROR` / `TOO_BIG_TRANSACTION_ERROR` / `TRANSACTION_EXPIRATION_ERROR` / `SERVER_BUSY` / `NO_CONNECTION` / `NOT_ENOUGH_EFFECTIVE_CONNECTION` / `BLOCK_UNSOLIDIFIED` / `OTHER_ERROR` |
| `message` | string | Failure reason; UTF-8 text when `visible=true`, hex of UTF-8 bytes when `visible=false` |
| `txid` | string | Transaction hash. Empty (`""`) if `raw_data.contract` contains more than one entry |

`result: true` only means the node received and pooled the transaction; whether it ultimately makes it on-chain must be confirmed via [`/wallet/gettransactioninfobyid`](../block-and-tx-query/gettransactioninfobyid.md).

Response example:

```json
{
  "result": true,
  "txid": "d5ec749ecc2a615399d8a6c864ea4c74ff9f8453eaa44d6b1e2f0b7b3e2f3b6a"
}
```

The protobuf JSON parser also accepts a single hex string for `signature` as a one-element list; a non-array value does not always cause a parse error. Use the documented array form for normal requests.

### Error responses

Business-level errors use `code` / `message` / `txid`; the default `result=false` is omitted. The following examples assume `visible=true`, so the messages are text:

```json
{ "code": "DUP_TRANSACTION_ERROR", "message": "Dup transaction.", "txid": "..." }
```

```json
{ "code": "SIGERROR", "message": "Validate signature error: <details>", "txid": "..." }
```

```json
{ "code": "TAPOS_ERROR", "message": "Tapos check error.", "txid": "..." }
```

With `visible=false` (the default), `message` is hex-encoded; for example, `Dup transaction.` becomes `447570207472616e73616374696f6e2e`. Successful responses omit the default `code=SUCCESS`.

`code` semantics:

| code | Meaning |
|---|---|
| `SIGERROR` | Signature verification failed, or a supplied signature is shorter than `65` bytes or longer than `68` bytes |
| `CONTRACT_VALIDATE_ERROR` | Contract validation failed, for example due to insufficient balance or invalid parameters. The transaction pool also rejects nonempty `raw_data.auths` and [`AccountCreateContract`](../account/createaccount.md) transactions with an account type other than `Normal` |
| `CONTRACT_EXE_ERROR` | Failed during execution |
| `BANDWITH_ERROR` | Insufficient bandwidth |
| `DUP_TRANSACTION_ERROR` | Duplicate transaction |
| `TAPOS_ERROR` | `ref_block_*` not on chain (most often due to expiration or an out-of-sync chain) |
| `TOO_BIG_TRANSACTION_ERROR` | Transaction body too large |
| `TRANSACTION_EXPIRATION_ERROR` | Expiration precedes the next block slot, is at or before the head block timestamp, or is more than 24 hours after the head block timestamp |
| `SERVER_BUSY` | The node has too many pending transactions, has reached its separate limit for pending shielded transactions, or is preparing for a scheduled shutdown. |
| `NO_CONNECTION` / `NOT_ENOUGH_EFFECTIVE_CONNECTION` | When `node.rpc.minEffectiveConnection` is nonzero (default: `1`): no active peers, too few peers that have finished syncing, or P2P broadcasting reached no peers |
| `BLOCK_UNSOLIDIFIED` | With the unsolidified-block check enabled, the gap between the head and solidified block heights has reached the configured `maxUnsolidifiedBlocks` threshold, so broadcast is rejected |
| `OTHER_ERROR` | Other |

If `raw_data.contract` has more than one entry, the node returns `CONTRACT_VALIDATE_ERROR` with an empty `txid` before parsing the individual contracts.

If the array is empty or the node drops the only contract because it cannot decode `parameter.value`, the node still computes `txid`. If earlier broadcast checks pass, it returns `CONTRACT_VALIDATE_ERROR` with the message `Contract validate error : No contract!` (hex by default, text with `visible=true`).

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
