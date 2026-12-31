# /wallet/triggersmartcontract

Build an unsigned smart-contract transaction and return its construction status. When the contract's on-chain ABI marks the function as `view` or `pure`, or sets the legacy `constant` flag to `true`, this endpoint executes a constant call and returns its simulation result.

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/TriggerSmartContractServlet.java`
- Method: `POST`
- Contract: `protocol.TriggerSmartContract`
- Response: `api.TransactionExtention`

## Request parameters

| Field | Type | Required | Description |
|---|---|---|---|
| `owner_address` | string | Yes | Caller address |
| `contract_address` | string | Yes | Target contract address |
| `function_selector` | string | No | Function signature (e.g. `transfer(address,uint256)`); pair with `parameter` |
| `parameter` | string | No | ABI-encoded parameters (hex, without function selector) |
| `data` | string | No | Pre-built call data (hex); use either this or `function_selector` |
| `call_value` | int64 | No | TRX (sun) sent with the call |
| `token_id` | int64 | No | TRC-10 token id sent with the call |
| `call_token_value` | int64 | No | TRC-10 amount sent with the call |
| `fee_limit` | int64 | No | Transaction fee limit (sun); omitted defaults to `0` |
| `Permission_id` | int32 | No | Multi-sig permission ID. See [Common conventions](../index.md#common-conventions) |
| `visible` | bool | No | Format for addresses and text fields (response includes `result.message`, which is affected by `visible`) |

Send `call_value`, `token_id`, and `call_token_value` as JSON integers. `fee_limit` also accepts a numeric string of up to 64 characters that converts exactly to an `int64`.

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/triggersmartcontract \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address":    "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "contract_address": "41eca9bc828a3005b9a3b909f2cc5c2a54794de05f",
  "function_selector": "transfer(address,uint256)",
  "parameter":         "000000000000000000000000088a2bfcb1c7271029fd69a66859d555608958840000000000000000000000000000000000000000000000000000000000000064",
  "fee_limit":  100000000,
  "call_value": 0
}
'
```

## Response

`TransactionExtention`:

| Field | Type | Description |
|---|---|---|
| `transaction` | Transaction | Unsigned transaction |
| `transaction.txID` | string(hex) | Transaction hash |
| `constant_result` | repeated bytes(hex) | Populated only when the contract's on-chain ABI marks the function as `view` or `pure`, or sets the legacy `constant` flag to `true`; ordinary state-changing calls are not simulated |
| `result` | Return | Status |
| `energy_used` | int64 | Populated only on the constant-call path; not returned for ordinary state-changing calls |
| `energy_penalty` | int64 | Energy penalty (if any) |

Response example (real Nile capture):

```json
{
  "result": { "result": true },
  "transaction": {
    "visible": false,
    "txID": "8c621a0dc9bd4d405b20d0a43143955b9f546f98bbfde1aec295a65b0f925629",
    "raw_data": {
      "contract": [
        {
          "parameter": {
            "value": {
              "data":             "a9059cbb000000000000000000000000088a2bfcb1c7271029fd69a66859d555608958840000000000000000000000000000000000000000000000000000000000000064",
              "owner_address":    "41dd791d6b49e190062d650e6a23c575510d35f2f9",
              "contract_address": "41eca9bc828a3005b9a3b909f2cc5c2a54794de05f"
            },
            "type_url": "type.googleapis.com/protocol.TriggerSmartContract"
          },
          "type": "TriggerSmartContract"
        }
      ],
      "ref_block_bytes": "28c3",
      "ref_block_hash":  "ce6d340282788569",
      "fee_limit":       100000000,
      "expiration":      1777447227000,
      "timestamp":       1777447168009
    },
    "raw_data_hex": "0a0228c32208ce6d34028278856940f89cf1c0dd335aae01081f12a9010a31747970652e676f6f676c65617069732e636f6d2f70726f746f636f6c2e54726967676572536d617274436f6e747261637412740a1541dd791d6b49e190062d650e6a23c575510d35f2f9121541eca9bc828a3005b9a3b909f2cc5c2a54794de05f2244a9059cbb000000000000000000000000088a2bfcb1c7271029fd69a66859d5556089588400000000000000000000000000000000000000000000000000000000000000647089d0edc0dd33900180c2d72f"
  }
}
```

> `txID` / `ref_block_*` / `expiration` / `timestamp` / `raw_data_hex` and other ephemeral fields share semantics with [`/wallet/createtransaction`](../tx-build-and-broadcast/createtransaction.md). The state-changing path does not populate `txid` / `constant_result` / `energy_used`; for a simulated execution result, use [`/wallet/triggerconstantcontract`](triggerconstantcontract.md).

> For simulation only (no on-chain effect), use [`/wallet/triggerconstantcontract`](triggerconstantcontract.md); for energy estimation only, use [`/wallet/estimateenergy`](estimateenergy.md).

> When the contract's on-chain ABI marks the target function as `view` or `pure`, or sets the legacy `constant` flag to `true`, this endpoint is
> dispatched through the constant-call path and is therefore subject to
> [`vm.constantCallTimeoutMs`](../../../using_javatron/configuration.md#tvm-and-constant-call-configuration).

### Error responses

The servlet reports errors in the `result` field of `TransactionExtention`. The table shows decoded messages. The node omits `result.result` when false and encodes `result.message` as hex unless it reads `visible=true`.

If the servlet detects an oversized request body, it returns `OTHER_ERROR` in `result.code`. See [Request limits](../index.md#request-limits) for HTTP 413 and rate-limit responses.

| Trigger | `result.result` | `result.code` | `result.message` |
|---|---|---|---|
| Malformed JSON body | false | `OTHER_ERROR` | `class org.tron.core.exception.InvalidHttpParameterException : INVALID JSON body` |
| A `fee_limit` string exceeds 64 characters or cannot be converted exactly to `int64` | false | `OTHER_ERROR` | `class org.tron.core.exception.InvalidHttpParameterException : invalid key [fee_limit]: expect a 64-bit integer` |
| `Permission_id` fails the 32-bit integer check | false | `OTHER_ERROR` | `class org.tron.core.exception.InvalidHttpParameterException : invalid Permission_id: expect a 32-bit integer` |
| Empty `owner_address` / `contract_address` (`InvalidParameterException`) | false | `OTHER_ERROR` | `class java.security.InvalidParameterException : owner_address isn't set.` etc. |
| `contract_address` does not point to an existing smart contract | false | `CONTRACT_VALIDATE_ERROR` | `No contract or not a valid smart contract` |
| Other (hex parsing, proto merge, etc.) | false | `OTHER_ERROR` | `<exceptionClass> : <message>` (`"` → `'`) |
