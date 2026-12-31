# /wallet/triggerconstantcontract

Read-only contract call (does not go on-chain). Used to read view/pure functions or simulate transactions.

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/TriggerConstantContractServlet.java`
- Method: `POST`
- Contract: `protocol.TriggerSmartContract`
- Response: `api.TransactionExtention`
- Solidity endpoint: `/walletsolidity/triggerconstantcontract`

## Request parameters

| Field | Type | Required | Description |
|---|---|---|---|
| `owner_address` | string | Yes | Caller address (`msg.sender` in the contract) |
| `contract_address` | string | Conditional | Target contract address; `contract_address` or `data` must be provided |
| `function_selector` | string | No | Function signature |
| `parameter` | string | No | ABI-encoded parameters (hex) |
| `data` | string | No | Call data (hex); use either this or `function_selector` |
| `call_value` | int64 | No | TRX (sun) sent with the call |
| `token_id` | int64 | No | TRC-10 token id sent with the call |
| `call_token_value` | int64 | No | TRC-10 amount sent with the call |
| `extra_data` | string | No | Transaction memo; plain text when `visible=true`, hex when `visible=false` |
| `Permission_id` | int32 | No | Multi-sig permission ID. See [Common conventions](../index.md#common-conventions) |
| `visible` | bool | No | Format for addresses and text fields (response includes `result.message`, which is affected by `visible`) |

The required-field constraint is `owner_address AND (contract_address OR data)`. To simulate deployment, supply `data` and omit both `contract_address` and `function_selector`.

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/triggerconstantcontract \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address":    "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "contract_address": "41eca9bc828a3005b9a3b909f2cc5c2a54794de05f",
  "function_selector": "balanceOf(address)",
  "parameter":         "000000000000000000000000dd791d6b49e190062d650e6a23c575510d35f2f9"
}
'
```

## Response

`TransactionExtention`:

| Field | Type | Description |
|---|---|---|
| `transaction` | Transaction | Unsigned transaction (context only — should not be signed and broadcast) |
| `transaction.txID` | string(hex) | Transaction hash |
| `constant_result` | repeated bytes(hex) | Raw VM return data in hex. On success, decode using the function's return ABI. On revert, the data may encode `Error(string)`, `Panic(uint256)`, a custom error, or be empty |
| `result` | Return | API request status. A simulation that returns normally, including a revert, has `result.result=true`; check `transaction.ret[0].ret` for execution failure. `result.message` carries revert or exception details when present |
| `energy_used` | int64 | Estimated energy consumed |
| `energy_penalty` | int64 | Energy penalty (if any) |
| `logs` | repeated TransactionLog | Event logs (if emitted) |
| `internal_transactions` | repeated InternalTransaction | Internal calls (if any) |

!!! note "Understanding simulation results"
    The execution context used for this simulation includes the state view available to the node when it processes the request and the TVM rules in effect at that time. Because the node continuously processes blocks and pending transactions and may run other constant calls concurrently, a transaction submitted later may execute on-chain in a different execution context, and its result may differ from the result of this simulation. This is an expected characteristic of point-in-time simulation.

    The execution context used for a simulation is primarily affected by the following:

    - **Processing blocks:** A node executes the transactions in a block sequentially, updating accounts, contract storage, resources, and chain parameters as it proceeds. A simulation initiated during this process uses the data visible to the node at that moment.
    - **Processing pending transactions:** `/wallet` provides a view of the latest state. While a node validates or replays pending transactions, this view may include local state updates and may continue to change as transactions are included in blocks or new blocks arrive.
    - **Other constant calls:** `/wallet` and `/walletsolidity` may see different proposal activation states. Each call has a thread-local TVM configuration snapshot, but constant calls share a mutable operation table. If concurrent calls apply different settings to this table, they may affect one another's simulation results.

    `constant_result`, `energy_used`, `logs`, and `internal_transactions` are produced by the current simulation. If the simulation reads different state or applies different TVM rules, the contract may follow a different execution path, and the values returned in these fields may also differ. The top-level `result` reports the status of the API request, while `transaction.ret[0].ret` reports the TVM execution result of the simulation.

    Choose the endpoint based on the state view you need: `/wallet` provides the latest state, whereas `/walletsolidity` provides a slightly older, solidified state. When preparing a transaction, treat the simulation results as a reference and leave an appropriate margin in `fee_limit` to account for changes in Energy consumption as state changes. After broadcasting the transaction, rely on the transaction receipt for the actual on-chain execution result.

Response example (real Nile capture):

```json
{
  "result": { "result": true },
  "energy_used": 935,
  "constant_result": ["0000000000000000000000000000000000000000000000000000000040cfcc00"],
  "transaction": {
    "ret": [{}],
    "visible": false,
    "txID": "cff6488e738ce77f7325572fe0aa2470f87dbf1c95eeeb2c25feec59d5afa35c",
    "raw_data": {
      "contract": [
        {
          "parameter": {
            "value": {
              "data":             "70a08231000000000000000000000000dd791d6b49e190062d650e6a23c575510d35f2f9",
              "owner_address":    "41dd791d6b49e190062d650e6a23c575510d35f2f9",
              "contract_address": "41eca9bc828a3005b9a3b909f2cc5c2a54794de05f"
            },
            "type_url": "type.googleapis.com/protocol.TriggerSmartContract"
          },
          "type": "TriggerSmartContract"
        }
      ],
      "ref_block_bytes": "28c0",
      "ref_block_hash":  "9eabbe133123b34c",
      "expiration":      1777447218000,
      "timestamp":       1777447160779
    },
    "raw_data_hex": "0a0228c022089eabbe133123b34c40d0d6f0c0dd335a8e01081f1289010a31747970652e676f6f676c65617069732e636f6d2f70726f746f636f6c2e54726967676572536d617274436f6e747261637412540a1541dd791d6b49e190062d650e6a23c575510d35f2f9121541eca9bc828a3005b9a3b909f2cc5c2a54794de05f222470a08231000000000000000000000000dd791d6b49e190062d650e6a23c575510d35f2f970cb97edc0dd33"
  }
}
```

> `txID` / `ref_block_*` / `expiration` / `timestamp` / `raw_data_hex` and other ephemeral fields share semantics with [`/wallet/createtransaction`](../tx-build-and-broadcast/createtransaction.md). Constant calls do not go on-chain; the `transaction` field is provided only as context.

> **Execution timeout:** This endpoint uses the node's constant-call execution
> deadline. `vm.constantCallTimeoutMs = 0` uses the network's
> `MAX_CPU_TIME_OF_ONE_TX` limit; a positive value sets a constant-call-only
> deadline in milliseconds. See
> [TVM and constant-call configuration](../../../using_javatron/configuration.md#tvm-and-constant-call-configuration).

### Error responses

The servlet reports errors in the `result` field of `TransactionExtention`. The table shows decoded messages. The node omits `result.result` when false and encodes `result.message` as hex unless it reads `visible=true`.

If the servlet detects an oversized request body, it returns `OTHER_ERROR` in `result.code`. See [Request limits](../index.md#request-limits) for HTTP 413 and rate-limit responses.

| Trigger | `result.result` | `result.code` | `result.message` | Other |
|---|---|---|---|---|
| Malformed JSON body | false | `OTHER_ERROR` | `class org.tron.core.exception.InvalidHttpParameterException : INVALID JSON body` | — |
| `Permission_id` fails the 32-bit integer check | false | `OTHER_ERROR` | `class org.tron.core.exception.InvalidHttpParameterException : invalid Permission_id: expect a 32-bit integer` | — |
| `contract_address` is set but the contract does not exist | false | `CONTRACT_VALIDATE_ERROR` | `Smart contract is not exist.` | — |
| The node has constant-call support disabled | false | `CONTRACT_VALIDATE_ERROR` | `this node does not support constant` | — |
| EVM revert / failed `require` | true | default (`SUCCESS`, omitted) | `REVERT opcode executed` | `transaction.ret[0].ret="FAILED"`; `constant_result[0]` contains the raw revert data, possibly empty |
| Top-level VM execution exception (e.g. out of energy, illegal opcode, or timeout) | false | `OTHER_ERROR` | `<exceptionClass> : <message>` (`"` → `'`) | — |
| Other (hex parsing, missing parameters, proto merge, etc.) | false | `OTHER_ERROR` | `<exceptionClass> : <message>` (`"` → `'`) | — |

On revert, `result.message` contains the generic `REVERT opcode executed` text. Inspect `constant_result[0]` for additional information. Only when its first four bytes are `08c379a0` should you decode the remaining bytes as the ABI argument of `Error(string)`. Decode `Panic(uint256)` or custom errors using their corresponding selector and ABI. Empty revert data provides no encoded reason.
