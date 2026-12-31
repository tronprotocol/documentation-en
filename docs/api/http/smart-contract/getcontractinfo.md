# /wallet/getcontractinfo

Get the full runtime info for a contract (includes runtime code, state, and energy info).

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/GetContractInfoServlet.java`
- Method: `GET` / `POST`
- Response: `protocol.SmartContractDataWrapper` (`smart_contract.proto`)

## Request parameters

GET reads these fields from URL query parameters. POST accepts a JSON request body or an `application/x-www-form-urlencoded` form.

| Field | Method | Type | Required | Description |
|---|---|---|---|---|
| `value` | GET / POST | string | No | Contract address; omitted uses empty bytes for the lookup and returns `{}` |
| `visible` | GET / POST | bool | No | Address format |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getcontractinfo \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "value": "41eca9bc828a3005b9a3b909f2cc5c2a54794de05f"
}
'
```
## Response

| Field | Type | Description |
|---|---|---|
| `smart_contract` | SmartContract | Contract metadata (same as [`/wallet/getcontract`](getcontract.md)) |
| `runtimecode` | string(hex) | On-chain runtime bytecode (proto field name has no underscore) |
| `contract_state` | ContractState | Contract state: `energy_usage`, `energy_factor`, `update_cycle` |

Response example (Nile TetherToken, one ABI entry shown, bytecode abbreviated):

```json
{
  "smart_contract": {
    "origin_address": "4165fa68800fff5a10346d1a3aa1fb2ce92f2e2971",
    "contract_address": "41eca9bc828a3005b9a3b909f2cc5c2a54794de05f",
    "abi": {
      "entrys": [
        {
          "outputs": [{ "type": "string" }],
          "constant": true,
          "name": "name",
          "stateMutability": "View",
          "type": "Function"
        }
      ]
    },
    "bytecode": "60806040526000600260146101000a81548160ff021916908315150217905550...",
    "name": "TetherToken",
    "origin_energy_limit": 1000000000,
    "code_hash": "1c32379f645df32d2a8e45de37319983d01d47185588337985aeefb4672a91f2"
  },
  "runtimecode": "608060405234801561001057600080fd5b50d3801561001d57600080fd5b50d28...",
  "contract_state": {
    "energy_usage": 236150,
    "update_cycle": 256749
  }
}
```

> `contract_state.energy_factor` is omitted when 0 (proto default values are not serialized).

Returns `{}` if not found.

### Error responses

| Method | Trigger | Response |
|---|---|---|
| GET / POST | Request body exceeds [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413 or HTTP 200 with `Error` |
| GET / POST | `visible=true` and a 34-character `value` contains a non-Base58 character | `{"Error": "INVALID address"}` |
| GET / POST | `visible=true` and `value` has the wrong length, a bad checksum, or an invalid decoded address | `{}` |
| GET / POST | `value` cannot be decoded as hex (`visible=false`) | `{"Error": "<line>:<column>: INVALID hex String"}` |
| POST | Malformed JSON body | `{"Error": "INVALID JSON body"}` |
| POST | Malformed URL-encoded form | `{"Error": "INVALID form body"}` |
| GET / POST | Unexpected server error | `{"Error": "internal server error"}` |
