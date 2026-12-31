# /wallet/broadcasthex

Broadcast a signed transaction whose payload is the protobuf-hex encoding of `Transaction`. Smaller body than `/wallet/broadcasttransaction`.

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/BroadcastHexServlet.java`
- Method: `POST`

## Request parameters

| Field | Type | Required | Description |
|---|---|---|---|
| `transaction` | string | Yes | Hex of the protobuf serialization of a complete `protocol.Transaction`. After decoding, `raw_data.contract` must contain exactly one contract and `raw_data.auths` must be empty. Each signature must be `65`–`68` bytes or broadcast returns `SIGERROR` |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/broadcasthex \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{ "transaction": "0a8a010a02..." }
'
```

> The `transaction` field must be the hex of the entire signed Transaction protobuf — produced by signing the `raw_data_hex` returned by [`/wallet/createtransaction`](createtransaction.md) and re-serializing the full Transaction; the `0a8a010a02...` above is just a placeholder.

## Response

| Field | Type | Description |
|---|---|---|
| `result` | bool | Whether this broadcast attempt succeeded. A failed P2P broadcast can occur after the transaction has entered the pool |
| `code` | string | Same as `broadcasttransaction`, but emitted directly as the enum name |
| `message` | string | Failure reason (UTF-8) |
| `transaction` | string | The parsed Transaction JSON in **string form** (the servlet forces `visible=true` and calls `JsonFormat.printToString`, then puts the string into the response; clients need to JSON-parse this field again) |
| `txid` | string | Transaction hash, even when broadcast rejects a decoded transaction with multiple contracts |

Response example:

```json
{
  "result": true,
  "code": "SUCCESS",
  "message": "",
  "transaction": "{...}",
  "txid": "d5ec749ecc2a615399d8a6c864ea4c74ff9f8453eaa44d6b1e2f0b7b3e2f3b6a"
}
```

### Error responses

Both this endpoint and [`/wallet/broadcasttransaction`](broadcasttransaction.md) apply the same transaction pool admission rules. Business-level errors such as `SIGERROR`, `DUP_TRANSACTION_ERROR` and `TAPOS_ERROR` use `result`, `code` and `message`.

The node checks the decoded bytes before parsing the transaction.

| Trigger | Response |
|---|---|
| Request body exceeds [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413 or HTTP 200 with `Error` |
| Malformed JSON body | `{"Error": "INVALID JSON body"}` |
| `transaction` is missing, `null`, or `""` | The node decodes an empty transaction. If earlier broadcast checks pass, it returns `CONTRACT_VALIDATE_ERROR` with the message `Contract validate error : No contract!`. |
| `transaction` is not a string | The node converts the value to text before hex decoding. The same decoding and admission checks apply |
| `transaction` cannot be decoded as hex | `{"Error": "internal server error"}` |
| The protobuf admission check fails, for example due to malformed data or more than 50,000 field occurrences | `{"Error": "transaction rejected by admission check"}` |
| Protobuf parsing fails after the admission check, or an unexpected server error occurs | `{"Error": "internal server error"}` |
