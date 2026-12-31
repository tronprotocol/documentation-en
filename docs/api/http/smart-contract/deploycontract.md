# /wallet/deploycontract

Deploy a smart contract. Returns the unsigned deployment transaction.

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/DeployContractServlet.java`
- Method: `POST`
- Contract: `protocol.CreateSmartContract` (`smart_contract.proto`)

## Request parameters

| Field | Type | Required | Description |
|---|---|---|---|
| `owner_address` | string | Yes | Deployer address |
| `name` | string | No | UTF-8 contract name. Deployment enforces a 32-byte limit |
| `abi` | array or string | No | Contract ABI as a JSON array or a string containing that array |
| `bytecode` | string | Yes | Contract bytecode (hex) |
| `parameter` | string | No | Constructor parameters (hex, appended to bytecode) |
| `fee_limit` | int64 | No | Transaction fee limit (sun); omitted defaults to `0` |
| `call_value` | int64 | No | TRX (sun) sent with the deployment |
| `consume_user_resource_percent` | int64 | No | Caller-paid energy percentage 0–100; omitted defaults to `0` |
| `origin_energy_limit` | int64 | No | Deployer's energy limit; omitted defaults to `0` |
| `token_id` | int64 | No | TRC-10 token id sent with the deployment |
| `call_token_value` | int64 | No | TRC-10 amount sent with the deployment |
| `Permission_id` | int32 | No | Multi-sig permission ID. See [Common conventions](../index.md#common-conventions) |
| `visible` | bool | No | Address format |

All `int64` fields must convert exactly to a signed 64-bit integer. The 64-character limit applies to the original string or the normalized JSON number.

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/deploycontract \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "name": "MyContract",
  "abi":  "[]",
  "bytecode": "608060405234801561001057600080fd5b5060f78061001f6000396000f3fe6080604052348015600f57600080fd5b506004361060285760003560e01c80636d4ce63c14602d575b600080fd5b60336047565b604051603e9190606b565b60405180910390f35b6000600190565b6000819050919050565b6065816052565b82525050565b6000602082019050607e6000830184605c565b9291505056fea264697066735822122000000000000000000000000000000000000000000000000000000000000000006c6578706572696d656e74616cf564736f6c63430008100033",
  "fee_limit": 1000000000,
  "consume_user_resource_percent": 100,
  "origin_energy_limit": 10000000
}
'
```

## Response

Returns an unsigned `protocol.Transaction` (contract type `CreateSmartContract`).

When `Util.printTransactionToJSON` detects a `CreateSmartContract`, it adds a top-level `contract_address` in hex. The node hashes the protobuf-encoded transaction `raw_data` (SHA-256 for standard TRON transactions), concatenates that hash with the `owner_address` bytes, and applies `sha3omit12` to derive the address. Changing `raw_data` changes the predicted address. The contract is created at that address only if the signed deployment transaction executes successfully on-chain.

Response example (real Nile capture):

```json
{
  "visible": false,
  "txID": "7fe721c3f85b6c1c9491df43778c98903b565bc4210592f449f41342041729b3",
  "contract_address": "41584587b353166787b37d1b05a4a91e59c5370bcf",
  "raw_data": {
    "contract": [
      {
        "parameter": {
          "value": {
            "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9",
            "new_contract": {
              "origin_address":                "41dd791d6b49e190062d650e6a23c575510d35f2f9",
              "consume_user_resource_percent": 100,
              "name":                          "MyContract",
              "bytecode":                      "608060405234801561001057600080fd5b5060f78061001f6000396000f3fe6080604052348015600f57600080fd5b506004361060285760003560e01c80636d4ce63c14602d575b600080fd5b60336047565b604051603e9190606b565b60405180910390f35b6000600190565b6000819050919050565b6065816052565b82525050565b6000602082019050607e6000830184605c565b9291505056fea264697066735822122000000000000000000000000000000000000000000000000000000000000000006c6578706572696d656e74616cf564736f6c63430008100033",
              "abi":                           {},
              "origin_energy_limit":           10000000
            }
          },
          "type_url": "type.googleapis.com/protocol.CreateSmartContract"
        },
        "type": "CreateSmartContract"
      }
    ],
    "ref_block_bytes": "28c7",
    "ref_block_hash":  "b89ca57e9cbb96dd",
    "fee_limit":       1000000000,
    "expiration":      1777447239000,
    "timestamp":       1777447181980
  },
  "raw_data_hex": "0a0228c72208b89ca57e9cbb96dd40d8faf1c0dd335ae402081e12df020a30747970652e676f6f676c65617069732e636f6d2f70726f746f636f6c2e437265617465536d617274436f6e747261637412aa020a1541dd791d6b49e190062d650e6a23c575510d35f2f91290020a1541dd791d6b49e190062d650e6a23c575510d35f2f91a0022e101608060405234801561001057600080fd5b5060f78061001f6000396000f3fe6080604052348015600f57600080fd5b506004361060285760003560e01c80636d4ce63c14602d575b600080fd5b60336047565b604051603e9190606b565b60405180910390f35b6000600190565b6000819050919050565b6065816052565b82525050565b6000602082019050607e6000830184605c565b9291505056fea264697066735822122000000000000000000000000000000000000000000000000000000000000000006c6578706572696d656e74616cf564736f6c6343000810003330643a0a4d79436f6e74726163744080ade204709cbdeec0dd3390018094ebdc03"
}
```

> `txID` / `ref_block_*` / `expiration` / `timestamp` / `raw_data_hex` / `contract_address` vary by construction time; the other ephemeral-field semantics are the same as [`/wallet/createtransaction`](../tx-build-and-broadcast/createtransaction.md). `contract_address` is predicted locally from the transaction raw-data hash and `owner_address` as described above. The contract is created at this address only if the deployment transaction executes successfully.

### Error responses

| Trigger | Response |
|---|---|
| Request body exceeds [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413 or HTTP 200 with `Error` |
| Malformed JSON body | `{"Error": "INVALID JSON body"}` |
| Malformed URL-encoded form | `{"Error": "INVALID form body"}` |
| `visible=true` and a 34-character `owner_address` contains a non-Base58 character | `{"Error": "INVALID address"}` |
| `visible=true` and `owner_address` has the wrong length, a bad checksum, or an invalid decoded address | Construction can succeed without `owner_address`. Broadcast will fail. |
| `owner_address` (`visible=false`) or `bytecode` with any appended `parameter` cannot be decoded as hex | `{"Error": "internal server error"}` |
| ABI decoding fails | `{"Error": "<decoder message>"}` |
| `name` contains an unpaired surrogate | `{"Error": "Invalid name: contains an unpaired surrogate"}` |
| An `int64` value exceeds 64 characters or fails exact conversion | `{"Error": "invalid key [<field>]: expect a 64-bit integer"}` |
| `Permission_id` fails the 32-bit integer check | `{"Error": "invalid Permission_id: expect a 32-bit integer"}` |
| `consume_user_resource_percent` outside [0, 100] | `{"Error": "percent must be >= 0 and <= 100"}` |
| Unexpected server error | `{"Error": "internal server error"}` |

> Deployment-side errors (e.g. insufficient origin energy, oversized contract code or contract name, constructor revert) are only triggered during broadcast or block packing, not by this endpoint.
