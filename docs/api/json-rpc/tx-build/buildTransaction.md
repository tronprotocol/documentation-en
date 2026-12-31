# buildTransaction

Tron private extension. Constructs an **unsigned** Tron transaction; sign it and broadcast via HTTP [`/wallet/broadcasttransaction`](../../http/tx-build-and-broadcast/broadcasttransaction.md) or [`/wallet/broadcasthex`](../../http/tx-build-and-broadcast/broadcasthex.md) (JSON-RPC itself does not provide a broadcast endpoint).

- Source: `framework/src/main/java/org/tron/core/services/jsonrpc/TronJsonRpcImpl.java#buildTransaction`
- Ports: **FullNode `8545` only** (the Solidity port throws `-32601`)

## Request parameters

| Position | Type | Required | Description |
|---|---|---|---|
| `params[0]` | object | yes | `BuildArguments` |

`BuildArguments` fields (`framework/src/main/java/org/tron/core/services/jsonrpc/types/BuildArguments.java`):

| Field | Default | Description |
|---|---|---|
| `from` | required | Sender address: 20-byte hex or 21-byte Tron hex beginning with `41`, with or without `0x` (base58check is not accepted) |
| `to` | depends | Target address in the same hexadecimal formats as `from`; empty for contract deployment |
| `gas` | `0x0` | Maximum energy consumed by the transaction; ultimately `feeLimit = gas × eth_gasPrice` (sun) |
| `value` | null | TRX amount (sun, hex) |
| `data` | null | Contract bytecode (deployment) or calldata (trigger) |
| `input` | null | Alias for `data`; stricter hex validation, preferred when using execution-API-compatible clients |
| `tokenId` | `0` | TRC-10 token id (used for `TransferAssetContract`) |
| `tokenValue` | `0` | TRC-10 amount |
| `abi` | `""` | ABI JSON string for contract deployment (e.g. `[{...}]`) |
| `name` | `""` | Contract name. The VM enforces a 32-byte limit (UTF-8) at deployment |
| `consumeUserResourcePercent` | `0` | User-shared resource percentage (0–100) |
| `originEnergyLimit` | `0` | Deployer's max energy per call. Set a positive value for contract deployment. |
| `permissionId` | `0` | Multi-sig permission id |
| `extraData` | `""` | Memo data for TRX / TRC-10 transfers only; plain text when `visible=true`, hex when `visible=false` |
| `visible` | `false` | Whether output addresses use Base58Check and fields such as `asset_name` use UTF-8 text; contract deployment output always uses hex |

An explicit `null` preserves the defaults for `tokenId`, `tokenValue`, `consumeUserResourcePercent`, `originEnergyLimit`, `permissionId`, and `extraData`.

Use field names such as `name` and `inputs` in the embedded `abi` JSON. The node recognizes numeric field aliases (`"1"` through `"9"`) only when `node.allowNumericFieldAlias` is `true` (default `false`).

Contract type inference (`BuildArguments.getContractType`):

| Condition | ContractType |
|---|---|
| `to` empty + calldata non-empty | `CreateSmartContract` |
| `to` is a contract address | `TriggerSmartContract` |
| `to` is a regular account + `tokenId>0` + `tokenValue>0` + `value` is null, `""`, or `"0x0"` | `TransferAssetContract` |
| `to` is a regular account + `value` is non-empty + at least one of: `tokenId <= 0`, `tokenValue <= 0`, or `value != "0x0"` | `TransferContract` |
| Otherwise | throws `-32600 invalid json request` |

```bash
# Example: build a TRX transfer (1 TRX = 1e6 sun)
curl -X POST https://nile.trongrid.io/jsonrpc \
  -H 'Content-Type: application/json' \
  -d '{
    "jsonrpc":"2.0","id":1,"method":"buildTransaction",
    "params":[{
      "from":"0x41a614f803b6fd780986a42c78ec9c7f77e6ded13c",
      "to":"0x4112ab345eafdc9af9eaad7c97a2e9c3d4ddc0d7e1",
      "value":"0xf4240"
    }]
  }'
```

## Response

`{"transaction": {...}}` — directly maps to Tron `protocol.Transaction` (the hex field encoding matches the format returned by HTTP `/wallet/createtransaction`). The example below is the real response captured from the Nile testnet curl above:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "transaction": {
      "visible": false,
      "txID": "231371e531760758ea3a74dd4bce4934ad6d4cc71dfae1907f072c39de4c0c2f",
      "raw_data": {
        "contract": [
          {
            "parameter": {
              "value": {
                "amount": 1000000,
                "owner_address": "41a614f803b6fd780986a42c78ec9c7f77e6ded13c",
                "to_address": "4112ab345eafdc9af9eaad7c97a2e9c3d4ddc0d7e1"
              },
              "type_url": "type.googleapis.com/protocol.TransferContract"
            },
            "type": "TransferContract"
          }
        ],
        "ref_block_bytes": "1d00",
        "ref_block_hash": "081a3fe1f1440f1d",
        "expiration": 1777438164000,
        "timestamp": 1777438106738
      },
      "raw_data_hex": "0a021d002208081a3fe1f1440f1d40a088c8bcdd335a67080112630a2d747970652e676f6f676c65617069732e636f6d2f70726f746f636f6c2e5472616e73666572436f6e747261637412320a1541a614f803b6fd780986a42c78ec9c7f77e6ded13c12154112ab345eafdc9af9eaad7c97a2e9c3d4ddc0d7e118c0843d70f2c8c4bcdd33"
    }
  }
}
```

> `ref_block_bytes` / `ref_block_hash` use the reference block selected by `trx.reference.block` (default `solid`; configurable to `head`). `expiration` is the latest head block timestamp plus `trx.expiration.timeInMilliseconds` (default 60000 ms), while the transaction `timestamp` is the node's wall-clock time at construction. `txID` is the SHA-256 hash of serialized `raw_data`: it changes when `raw_data` changes.
>
> `feeLimit` = `gas × wallet.getEnergyFee()`, automatically written to `raw_data.fee_limit` only for `CreateSmartContract` / `TriggerSmartContract`; `TransferContract` / `TransferAssetContract` don't need `feeLimit` (this is why the `raw_data` above has no `fee_limit` field).

### Error responses

| Trigger | Code | message |
|---|---|---|
| The current node is not a FullNode (Solidity) | `-32601` | `the method buildTransaction does not exist/is not available in SOLIDITY` |
| `params[0]` is `null` on a FullNode | `-32602` | `invalid params` |
| `from` missing / invalid | `-32600` | `invalid json request` |
| Contract type inference fails (e.g. `to` + `data` + `value` all empty) | `-32600` | `invalid json request` |
| `to` non-empty but invalid hex / wrong length | `-32602` | passes through `addressCompatibleToByteArray` message |
| `input` is not strict hex | `-32602` | passes through `JsonRpcApiUtil.requireValidHex` validation message |
| `data` and `input` are both set but resolve to different bytes | `-32602` | `both "data" and "input" are set and not equal. Please use "input" to pass transaction call data` |
| `value` is not valid hex | `-32602` | `invalid param value: invalid hex number` |
| `gas` is not valid hex | `-32602` | `invalid param value: invalid hex number` |
| `gas × eth_gasPrice` overflows a signed 64-bit `feeLimit` | `-32602` | `invalid gas: fee limit overflow` |
| `abi` cannot be parsed for contract deployment | `-32602` | `invalid abi` |
| `name` cannot be encoded as UTF-8 when building a deployment transaction | `-32602` | `invalid name` |
| `tokenId` invalid after string conversion (TRC-10 path only) | `-32602` | `invalid param value: invalid tokenId` |
| Contract validation fails (`ContractValidateException`) | `-32600` | passes through message |
| Internal exception | `-32000` | passes through message |
