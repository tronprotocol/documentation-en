# java-tron JSON-RPC API Documentation

This directory holds request and response specifications for the JSON-RPC interfaces implemented under `framework/src/main/java/org/tron/core/services/jsonrpc/`. Each method is documented in its own Markdown file named after its `method` field (for example, `eth_blockNumber` maps to `eth_blockNumber.md`).

## Services and Default Ports

* **FullNode JSON-RPC**
  * **Default Port:** `8545` (configurable via `node.jsonrpc.httpFullNodePort`)
  * **Enable Switch:** `node.jsonrpc.httpFullNodeEnable`
  * **Data Source:** Full database (the latest unconfirmed chain head is visible)
* **Solidity JSON-RPC**
  * **Default Port:** `8555` (configurable via `node.jsonrpc.httpSolidityPort`)
  * **Enable Switch:** `node.jsonrpc.httpSolidityEnable`
  * **Data Source:** Solidified (irreversible) state only

Default values are declared in the `node.jsonrpc` block of `common/src/main/resources/reference.conf`. The HTTP endpoint path is always `/jsonrpc` (see `FullNodeJsonRpcHttpService.java`).

**Disabled by Default:** `reference.conf` sets both `node.jsonrpc.httpFullNodeEnable` and `node.jsonrpc.httpSolidityEnable` to `false`. You must explicitly set the corresponding switch to `true` in your node's external `config.conf` file to start the service. Additionally, the Solidity JSON-RPC service requires the process to run as a `FullNode` rather than a standalone `SolidityNode` (see `JsonRpcServiceOnSolidity.java`).

```hocon
node {
  jsonrpc {
    httpFullNodeEnable = true
    httpFullNodePort = 8545
    httpSolidityEnable = true
    httpSolidityPort = 8555
  }
}
```

**Security Note:** Never expose ports `8545` or `8555` directly to the public internet without an authenticating reverse proxy enforcing TLS, API key validation, method allowlisting, and per-IP rate limiting.

## Protocol Conventions

* **Transport:** HTTP `POST` only. The request body must conform to the [JSON-RPC 2.0](https://www.jsonrpc.org/specification) specification: `{"jsonrpc":"2.0","method":"...","params":[...],"id":1}`.
* **JSON Request Parsing Limits:** When parsing incoming JSON payloads, the node enforces a maximum nesting depth of `20` levels and at most `100,000` JSON parser tokens. Requests exceeding either threshold fail immediately during parsing.
* **HTTP Status Codes:** Once a request reaches `JsonRpcServlet`, JSON-RPC protocol and application errors are returned with **HTTP `200`** and an `error` object in the response body. Transport-level rejections—such as an oversized HTTP request body—return non-200 status codes (such as **HTTP `413`**) before servlet dispatch.
* **Numeric & Currency Unit Encoding:** Response quantities use `0x`-prefixed compact hex strings without leading zeroes (`0x0` for zero). Block-query selectors additionally accept non-negative decimal integers because `JsonRpcApiUtil.parseBlockNumber` supports both decimal and `0x`-prefixed hex inputs. Note that `eth_gasPrice` (Energy unit price) and `eth_getBalance` return values denominated in **`sun`** ($1\text{ TRX} = 10^6\text{ sun}$), not Ethereum `wei` ($10^{18}$).
* **Address Encoding:** State-query, contract-call, and transaction-building methods accept hexadecimal addresses only—either a **20-byte** EVM-style address or a **21-byte** TRON hex address prefixed with `41` (both with or without `0x`). Base58Check (`T...`) addresses are rejected by `JsonRpcApiUtil.addressCompatibleToByteArray`. Event log filters require **20-byte** hexadecimal addresses.
* **Call Data Fields (`data` vs. `input`):** `eth_call`, `eth_estimateGas`, and `buildTransaction` accept both `data` and `input`. `input` enforces strict execution-API hex formatting (`0x` prefix and an even number of hex digits; an empty string represents empty bytes), whereas `data` retains lenient parsing for backward compatibility.
* **Block Tags & State Scope:** Among standard Ethereum tags (`latest`, `earliest`, `pending`, `finalized`, `safe`), support is strictly method-dependent because `java-tron` FullNodes maintain only the current state trie rather than an arbitrary historical archive trie:
  * **Block-query methods** (such as `eth_getBlockByNumber` and `eth_getBlockReceipts`) accept `latest`, `earliest`, and `finalized`. `pending` and `safe` are explicitly unsupported and return `-32602 TAG pending not supported` or `-32602 TAG safe not supported`.
  * **State-query and simulation methods** (`eth_getBalance`, `eth_getStorageAt`, `eth_getCode`, `eth_call`) **support `latest` only** (resolving to the latest head on port `8545`, or the solidified head on port `8555`). Passing `earliest`, `pending`, `finalized`, or `safe` raises `-32602 TAG [earliest | pending | finalized | safe] not supported`, and passing a specific block height raises `-32602 QUANTITY not supported, just support TAG as latest`.
  * **Filter creation (`eth_newFilter`)** does not support `finalized` (raises `-32602 invalid block range params`) or `pending` / `safe` (raises the corresponding `TAG ... not supported` error).

## Error Responses

<!-- BEGIN GENERATED JSON-RPC ERROR CATALOG -->
### JSON-RPC Error Catalog

Catalog IDs and retry classifications are defined by `openrpc.json` under `x-tron-error-model`. They are machine-readable documentation classifications rather than wire fields returned by `java-tron`.

`Automatic retry` maps directly to catalog `retryable`: only `Yes` permits automatic replay of the same logical operation. Conditional retry classes remain `No` until the `Scope / action` precondition is satisfied.

Evaluate executable `sharedCatalogIds` matches first, then narrow method-declared candidates using the method's `x-tron-error-catalog`. `sourceException` is source metadata, not a wire field. If reused codes such as `-32000` or `-32005` still match multiple candidates, classify the response as `UNKNOWN` and do not retry automatically.

* **`JSON_RPC_PARSE_ERROR`**
  * **Wire Signal:** `error.code` = `-32700`
  * **Source Declaration:** —
  * **Meaning:** The request body is not valid JSON.
  * **Automatic Retry / Retry Class:** No (`AFTER_REQUEST_REBUILD`)
  * **Scope / Action:** Correct the JSON syntax or reduce constructs that exceed parser limits before resubmitting.
* **`JSON_RPC_INVALID_REQUEST`**
  * **Wire Signal:** `error.code` = `-32600`
  * **Source Declaration:** `JsonRpcInvalidRequestException`
  * **Meaning:** The JSON-RPC protocol structure is invalid, or method-level request or contract validation failed.
  * **Automatic Retry / Retry Class:** No (`AFTER_REQUEST_REBUILD`)
  * **Scope / Action:** Correct the JSON-RPC envelope, invalid batch item, method request, or contract parameters before resubmitting.
* **`JSON_RPC_METHOD_NOT_FOUND`**
  * **Wire Signal:** `error.code` = `-32601`
  * **Source Declaration:** `JsonRpcMethodNotFoundException`
  * **Meaning:** The requested method is unavailable or unsupported on this node or port.
  * **Automatic Retry / Retry Class:** No (`AFTER_STATE_CHANGE`)
  * **Scope / Action:** Use a compatible node/port, or wait for node availability or configuration to change.
* **`JSON_RPC_INVALID_PARAMS`**
  * **Wire Signal:** `error.code` = `-32602`
  * **Source Declaration:** `JsonRpcInvalidParamsException`
  * **Meaning:** Parameters could not be bound to the method signature or failed method validation.
  * **Automatic Retry / Retry Class:** No (`AFTER_REQUEST_REBUILD`)
  * **Scope / Action:** Correct parameter count, types, formats, block tags, or ranges before resubmitting.
* **`JSON_RPC_SERVLET_INTERNAL_ERROR`**
  * **Wire Signal:** `error.code` = `-32603` + `error.message` = `Internal error`
  * **Source Declaration:** —
  * **Meaning:** The JSON-RPC servlet caught an unexpected fallback exception.
  * **Automatic Retry / Retry Class:** No (`UNKNOWN`)
  * **Scope / Action:** Inspect node logs or switch to another healthy node; do not retry automatically from this fallback classification.
* **`JSON_RPC_CONTRACT_REVERT` (`java-tron v4.8.3+`)**
  * **Wire Signal:** `error.code` = `3` (with ABI-encoded revert payload in `error.data`)
  * **Source Declaration:** Contract execution `REVERT` in `eth_call` / `eth_estimateGas`
  * **Meaning:** Smart contract execution reverted during simulation or gas estimation.
  * **Automatic Retry / Retry Class:** No (`AFTER_REQUEST_REBUILD`)
  * **Scope / Action:** Decode `error.data` for the contract revert reason and adjust call parameters or state preconditions before retrying.
* **`JSON_RPC_RESPONSE_TOO_LARGE`**
  * **Wire Signal:** `error.code` = `-32003` + `error.message` starts with `Response exceeds the limit of `
  * **Source Declaration:** —
  * **Meaning:** The encoded JSON-RPC response exceeds `maxResponseSize` (or `maxMessageSize` during `v4.8.3+` batch truncation, where preceding completed items are preserved and truncated items return `-32003`).
  * **Automatic Retry / Retry Class:** No (`AFTER_REQUEST_REBUILD`)
  * **Scope / Action:** Narrow or split the query or batch so each encoded response fits within `maxResponseSize`.
* **`JSON_RPC_BATCH_TOO_LARGE`**
  * **Wire Signal:** `error.code` = `-32005` + `error.message` starts with `Batch size `
  * **Source Declaration:** —
  * **Meaning:** The request batch contains more entries than `maxBatchSize` permits.
  * **Automatic Retry / Retry Class:** No (`AFTER_REQUEST_REBUILD`)
  * **Scope / Action:** Split the batch so each request contains no more than `maxBatchSize` entries.
* **`JSON_RPC_FILTER_LIMIT_EXCEEDED`**
  * **Wire Signal:** `error.code` = `-32005`
  * **Source Declaration:** `JsonRpcExceedLimitException`
  * **Meaning:** The node has reached its active filter capacity limit.
  * **Automatic Retry / Retry Class:** No (`AFTER_STATE_CHANGE`)
  * **Scope / Action:** Retry only after filter capacity is released, or route requests to another node.
* **`JSON_RPC_TOO_MANY_RESULTS`**
  * **Wire Signal:** `error.code` = `-32005`
  * **Source Declaration:** `JsonRpcTooManyResultException`
  * **Meaning:** The log query would return more results than the node permits.
  * **Automatic Retry / Retry Class:** No (`AFTER_REQUEST_REBUILD`)
  * **Scope / Action:** Narrow the block range, filter addresses, or topics before resubmitting.
* **`JSON_RPC_UNDERLYING_INTERNAL_ERROR`**
  * **Wire Signal:** `error.code` = `-32001` + fallback match
  * **Source Declaration:** `JsonRpcInternalException`; message metadata `<underlying exception message>`
  * **Meaning:** Chain identity lookup failed with an underlying exception message.
  * **Automatic Retry / Retry Class:** No (`UNKNOWN`)
  * **Scope / Action:** Inspect the returned message and node context; do not retry automatically without confirming a transient cause.
* **`JSON_RPC_INTERNAL_ERROR`**
  * **Wire Signal:** `error.code` = `-32000`
  * **Source Declaration:** `JsonRpcInternalException`
  * **Meaning:** The method raised a `java-tron` JSON-RPC internal error.
  * **Automatic Retry / Retry Class:** No (`UNKNOWN`)
  * **Scope / Action:** Inspect `error.message` and node logs; do not retry automatically without a more specific classification.
* **`JSON_RPC_ITEM_NOT_FOUND`**
  * **Wire Signal:** `error.code` = `-32000`
  * **Source Declaration:** `ItemNotFoundException`
  * **Meaning:** A requested filter, block item, or cached item was not found.
  * **Automatic Retry / Retry Class:** No (`AFTER_STATE_CHANGE`)
  * **Scope / Action:** Recreate an expired filter, wait for the block/item to become available, or query a node holding the requested data.
* **`JSON_RPC_BAD_ITEM`**
  * **Wire Signal:** `error.code` = `-32000`
  * **Source Declaration:** `BadItemException`
  * **Meaning:** Log processing encountered an invalid underlying database item.
  * **Automatic Retry / Retry Class:** No (`UNKNOWN`)
  * **Scope / Action:** Inspect the invalid underlying item and query context; do not retry automatically.
* **`JSON_RPC_EXECUTION_ERROR`**
  * **Wire Signal:** `error.code` = `-32000`
  * **Source Declaration:** `ExecutionException`
  * **Meaning:** Asynchronous log-query execution failed.
  * **Automatic Retry / Retry Class:** No (`UNKNOWN`)
  * **Scope / Action:** Inspect the asynchronous execution failure and node logs before deciding whether to retry.
* **`JSON_RPC_INTERRUPTED`**
  * **Wire Signal:** `error.code` = `-32000`
  * **Source Declaration:** `InterruptedException`
  * **Meaning:** Log-query execution declared `InterruptedException`, which cannot be distinguished safely on the wire from other `-32000` failures.
  * **Automatic Retry / Retry Class:** No (`UNKNOWN`)
  * **Scope / Action:** Because the wire response is ambiguous with other `-32000` failures, do not retry automatically.
* **`JSON_RPC_PRUNED_HISTORY_UNAVAILABLE` (`java-tron v4.8.3+`)**
  * **Wire Signal:** `error.code` = `4444` (`Pruned history unavailable`)
  * **Source Declaration:** Lite FullNode historical range validation
  * **Meaning:** The requested block height or range falls below the Lite FullNode's retained snapshot boundary.
  * **Automatic Retry / Retry Class:** No (`AFTER_STATE_CHANGE`)
  * **Scope / Action:** Route historical queries to a standard FullNode retaining full history, or restrict queries to heights at or above the Lite FullNode's lowest available block.
* **`JSON_RPC_RATE_LIMITED`**
  * **Wire Signal:** HTTP `200` outside the JSON-RPC envelope + `$.Error` contains `lack of computing resources`
  * **Source Declaration:** —
  * **Meaning:** The shared servlet rate limiter rejected the request before a JSON-RPC envelope was written.
  * **Automatic Retry / Retry Class:** Yes (`SAFE_WITH_BACKOFF`)
  * **Scope / Action:** Retry automatically with exponential backoff and jitter; no `Retry-After` header is returned.
* **`JSON_RPC_REQUEST_TOO_LARGE`**
  * **Wire Signal:** HTTP `413` outside the JSON-RPC envelope
  * **Source Declaration:** —
  * **Meaning:** The HTTP request body exceeds `node.jsonrpc.maxMessageSize` before servlet dispatch.
  * **Automatic Retry / Retry Class:** No (`AFTER_REQUEST_REBUILD`)
  * **Scope / Action:** Reduce the HTTP request payload size before resubmitting.
<!-- END GENERATED JSON-RPC ERROR CATALOG -->

Example error response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32602,
    "message": "invalid hash value",
    "data": "{}"
  }
}
```

**Note:** `node.disabledApi` **does not affect JSON-RPC**. To disable a JSON-RPC service, set `node.jsonrpc.httpFullNodeEnable` or `node.jsonrpc.httpSolidityEnable` to `false`.

See [Node Configuration](../../using_javatron/configuration.md) for configuration precedence, all API service ports, and restart requirements.

## Node Info & Chain Identity

* [`web3_clientVersion`](node/web3_clientVersion.md) — Returns the current `java-tron` client version string.
* [`web3_sha3`](node/web3_sha3.md) — Computes the Keccak-256 hash of the given hex input.
* [`net_version`](node/net_version.md) — Returns the network ID (identical to `eth_chainId`).
* [`net_listening`](node/net_listening.md) — Indicates whether the node is actively listening for P2P connections.
* [`net_peerCount`](node/net_peerCount.md) — Returns the number of currently connected P2P peers.
* [`eth_chainId`](node/eth_chainId.md) — Returns the chain ID (derived from the last 4 bytes of the genesis block hash).
* [`eth_protocolVersion`](node/eth_protocolVersion.md) — Returns the protocol version recorded in the current block header.
* [`eth_syncing`](node/eth_syncing.md) — Returns the node's current block synchronization status (`false` when synced).
* [`eth_blockNumber`](node/eth_blockNumber.md) — Returns the latest block height (`8545`) or solidified block height (`8555`).
* [`eth_gasPrice`](node/eth_gasPrice.md) — Returns the current network Energy unit price in `sun`.

## Block & Transaction Query

* [`eth_getBlockByHash`](block-and-tx-query/eth_getBlockByHash.md) — Queries a block by its 32-byte block hash.
* [`eth_getBlockByNumber`](block-and-tx-query/eth_getBlockByNumber.md) — Queries a block by block height or supported tag (`latest`, `earliest`, `finalized`).
* [`eth_getBlockTransactionCountByHash`](block-and-tx-query/eth_getBlockTransactionCountByHash.md) — Returns the transaction count in a block identified by hash.
* [`eth_getBlockTransactionCountByNumber`](block-and-tx-query/eth_getBlockTransactionCountByNumber.md) — Returns the transaction count in a block identified by height or tag.
* [`eth_getTransactionByHash`](block-and-tx-query/eth_getTransactionByHash.md) — Queries transaction details by transaction hash (`txid`).
* [`eth_getTransactionByBlockHashAndIndex`](block-and-tx-query/eth_getTransactionByBlockHashAndIndex.md) — Queries a transaction by block hash and zero-based transaction index.
* [`eth_getTransactionByBlockNumberAndIndex`](block-and-tx-query/eth_getTransactionByBlockNumberAndIndex.md) — Queries a transaction by block height/tag and zero-based transaction index.
* [`eth_getTransactionReceipt`](block-and-tx-query/eth_getTransactionReceipt.md) — Queries the execution receipt for a transaction by `txid`.
* [`eth_getBlockReceipts`](block-and-tx-query/eth_getBlockReceipts.md) — Returns the full list of transaction receipts for an entire block.

## Account State

* [`eth_getBalance`](account/eth_getBalance.md) — Returns the account's native TRX balance in `sun` (`latest` only).
* [`eth_getStorageAt`](account/eth_getStorageAt.md) — Reads a 32-byte storage slot from a smart contract (`latest` only).
* [`eth_getCode`](account/eth_getCode.md) — Returns the deployed runtime bytecode of a smart contract (`latest` only).

## Smart Contract Calls

* [`eth_call`](smart-contract/eth_call.md) — Executes a read-only smart contract simulation (`latest` only; returns error code `3` on `REVERT`).
* [`eth_estimateGas`](smart-contract/eth_estimateGas.md) — Estimates the Energy consumption required for a contract call or deployment.

## Logs & Filters

* [`eth_getLogs`](filter/eth_getLogs.md) — Executes a one-shot event log query matching address, block range, and topic filters.
* [`eth_newFilter`](filter/eth_newFilter.md) — Registers a stateful event log filter on the node and returns its filter ID.
* [`eth_newBlockFilter`](filter/eth_newBlockFilter.md) — Registers a stateful new-block notification filter on the node.
* [`eth_uninstallFilter`](filter/eth_uninstallFilter.md) — Uninstalls an active log or block filter by filter ID.
* [`eth_getFilterChanges`](filter/eth_getFilterChanges.md) — Polls and drains newly matched logs or block hashes since the last poll.
* [`eth_getFilterLogs`](filter/eth_getFilterLogs.md) — Retrieves the full matching log set for an existing log filter without draining it.

### JSON-RPC Limits and Filter Defaults

The following parameters are defined in the `node.jsonrpc` block of `common/src/main/resources/reference.conf`:

* **`maxBlockRange`** (Default: `5000`) — Maximum `[fromBlock, toBlock]` span allowed in a single `eth_getLogs` or `eth_getFilterLogs` request.
* **`maxAddressSize`** (Default: `1000`) — Maximum number of contract addresses allowed in a single filter request.
* **`maxSubTopics`** (Default: `1000`) — Maximum number of OR-candidate topics allowed within a single topic slot.
* **`maxBlockFilterNum`** (Default: `50000`) — Maximum number of active block filters maintained concurrently on a single node.
* **`maxLogFilterNum`** (Default: `20000`) — Maximum number of active log filters maintained concurrently on a single node.
* **`maxBatchSize`** (Default: `100`) — Maximum number of sub-requests allowed in a single JSON-RPC batch array.
* **`maxResponseSize`** (Default: `26214400`) — Maximum encoded JSON-RPC response size in bytes (`25 MiB`).
* **`maxMessageSize`** (Default: `4194304`) — Maximum incoming JSON-RPC HTTP request body size in bytes (`~4 MiB`), enforced independently of HTTP/gRPC payload limits.

## Transaction Build

* [`buildTransaction`](tx-build/buildTransaction.md) — Constructs an unsigned TRON transaction (`FullNode` port `8545` only; supports TRX transfer, TRC-10 transfer, contract deployment, and contract trigger).

**Broadcast Note:** JSON-RPC does not expose a transaction broadcast method. After signing the transaction payload produced by `buildTransaction`, broadcast it via the FullNode HTTP API ([`/wallet/broadcasttransaction`](../http/tx-build-and-broadcast/broadcasttransaction.md) or [`/wallet/broadcasthex`](../http/tx-build-and-broadcast/broadcasthex.md)) or gRPC API.

## Compatibility Stub Methods

TRON uses DPoS consensus and has no PoW mining, uncle blocks, or miner rewards. The following methods return compatibility stubs:

* [`eth_coinbase`](stub/eth_coinbase.md)
  * **Returns:** The first address derived from the node's configured witness private keys that also appears in the active chain witness list.
  * **Behavior:** Requires witness mode (`--witness`); throws `-32000 etherbase must be explicitly specified` when no matching witness address is configured.
* [`eth_accounts`](stub/eth_accounts.md)
  * **Returns:** `[]` (empty array).
  * **Behavior:** `java-tron` nodes do not custody user account private keys over JSON-RPC.
* [`eth_getWork`](stub/eth_getWork.md)
  * **Returns:** `[blockHash, null, null]`.
  * **Behavior:** Returns the current block hash alongside two null placeholders for PoW client compatibility.