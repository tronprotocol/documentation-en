# Contract

## Introduction

Smart contract is a computerized transaction protocol that automatically implements its terms. Smart contract is the same as common contract, they all define the terms and rules related to the participants. Once the contract is started, it can executes as designed.

TRON smart contract support Solidity language in (Ethereum). You can find the latest solidity version in the [TRON solidity repository](https://github.com/tronprotocol/solidity/releases). Write a smart contract, then build the smart contract and deploy it to TRON network. When the smart contract is triggered, the corresponding function will be executed automatically.

## Features

TRON virtual machine is based on Ethereum solidity language, it also has TRON's own features.

### Definition of Smart Contract 

TRON VM is compatible with Ethereum's smart contract, using protobuf to define the content of the contract:

``` solidity
message SmartContract {
  message ABI {
    message Entry {
      enum EntryType {
        UnknownEntryType = 0;
        Constructor = 1;
        Function = 2;
        Event = 3;
        Fallback = 4;
        Receive = 5;
        Error = 6;
      }
      message Param {
        bool indexed = 1;
        string name = 2;
        string type = 3;
      }
      enum StateMutabilityType {
        UnknownMutabilityType = 0;
        Pure = 1;
        View = 2;
        Nonpayable = 3;
        Payable = 4;
      }

      bool anonymous = 1;
      bool constant = 2;
      string name = 3;
      repeated Param inputs = 4;
      repeated Param outputs = 5;
      EntryType type = 6;
      bool payable = 7;
      StateMutabilityType stateMutability = 8;
    }
    repeated Entry entrys = 1;
  }
  bytes origin_address = 1;
  bytes contract_address = 2;
  ABI abi = 3;
  bytes bytecode = 4;
  int64 call_value = 5;
  int64 consume_user_resource_percent = 6;
  string name = 7;
  int64 origin_energy_limit = 8;
  bytes code_hash = 9;
  bytes trx_hash = 10;
  int32 version = 11;
}
```

- `origin_address`: smart contract creator address
- `contract_address`: smart contract address
- `abi`: the api information of all the function of the smart contract
- `bytecode`: smart contract byte code
- `call_value`: amount of TRX transferred to the new contract during deployment, in sun
- `consume_user_resource_percent`: resource consumption percentage set by the developer
- `name`: smart contract name. It must not exceed 32 bytes. The limit is measured using UTF-8 encoding, not by the number of characters
- `origin_energy_limit`: energy consumption of the developer limit in one call, must be greater than 0. For old contracts that were deployed without this parameter, the stored value is 0 but the runtime substitutes a default of 10,000,000 energy (`CREATOR_DEFAULT_ENERGY_LIMIT`); developers can use the `updateEnergyLimit` api to update this parameter (the new value must be greater than 0)
- `code_hash`: the hash of the deployed contract's runtime bytecode. The node calculates this field automatically, so callers constructing `CreateSmartContract` must leave it empty. After the `VERSION_4_8_2_2` upgrade takes effect, supplying a non-empty value causes deployment to fail
- `trx_hash`: for a contract created through the TVM `CREATE2` opcode, the node sets this field to the root transaction ID. It remains empty for contracts created through `CREATE` or the `DeployContract` API. Callers constructing `CreateSmartContract` must leave it empty; after the `VERSION_4_8_2_2` upgrade takes effect, supplying a non-empty value causes deployment execution to fail
- `version`: smart contract version. When the network has activated the `ALLOW_TVM_COMPATIBLE_EVM` proposal, newly deployed contracts are stamped with version 1 so the runtime can gate EVM-compatible behavior to them, while older contracts (deployed before activation) keep version 0 and retain the original TVM semantics. As of writing this proposal is not active on mainnet, so all contracts on mainnet have version 0

Through other two grpc message types `CreateSmartContract` and `TriggerSmartContract` to create and use smart contract.

### Usage of the Function of Smart Contract 

#### constant function and non-constant function

There are two types of function according to whether any change will be made to the properties on the chain: constant function and non-constant function
Constant functions are marked with `view`/`pure`. When called through `triggerConstantContract`, they return the result directly from the node without broadcasting a transaction.
Non-constant functions can modify on-chain data, such as transferring TRX or changing internal contract variables. State changes take effect only after successful on-chain execution as a transaction.

`triggerConstantContract` can also simulate calls to non-`view`/`pure` functions locally without committing state changes or broadcasting a transaction.

**Note**: legacy contracts may use the deprecated `constant` function modifier. It is a compile-time annotation only and is not encoded into bytecode, so already-deployed contracts continue to run normally; however, recompiling such sources with the current TRON Solidity compiler will fail with a parser error — use `view`/`pure` for new contracts.

#### message calls

Message calls can call the functions of other contracts, also can transfer TRX to the accounts of contract and none-contract. Like the common TRON triggercontract, Message calls have initiator, recipient, data, transfer amount, fees and return attributes. Every message call can generate a new one recursively. Contract can define the distribution of the remaining energy in the internal message call. If it comes with `OutOfEnergyException` in the internal message call, it will return false, but not error. In the meantime, only the energy sent with the internal message call will be consumed; if an energy limit is not specified via `call.gas(x)` (chained syntax, removed in Solidity 0.7.0) or `{gas: x, value: ...}` (options syntax, since Solidity 0.6.2), all the remaining energy will be forwarded to the inner call.

#### delegate call/call code/library

There is a special type of message call, delegate call. The difference with common message call is the code of the target address will be run in the context of the contract that initiates the call, `msg.sender` and `msg.value` remain unchanged. This means a contract can dynamically loadcode from another address while running. Storage, current address and balance all point to the contract that initiates the call, only the code is get from the address being called. This gives Solidity the ability to achieve the 'lib' function: the reusable code lib can be put in the storage of a contract to implement complex data structure library.

#### CREATE command

This command will create a new contract with a new address. The primary difference from Ethereum is that the new TRON address is derived as `sha3omit12(rootTransactionId || nonce)` — the root transaction id concatenated with the 8-byte nonce, then hashed (the nonce itself is **not** pre-hashed); the final 21-byte address has a leading `0x41` TRON address prefix. Different from Ethereum (where nonce is the sender account's transaction nonce), here `nonce` is a per-root-transaction counter that increments on every internal action (internal call, transfer, `CREATE`, suicide, etc.), not only on `CREATE`. Refer to `TransactionUtil.generateContractAddress(byte[], long)` for the exact implementation.
**Note**: Different from creating a contract by grpc's `deployContract`, contract created by `CREATE` command does not store contract abi.

When `ALLOW_TVM_OSAKA` is active, `CREATE2` at the maximum call depth pushes
zero instead of attempting another contract creation.

#### built-in function and built-in function attribute

1. TVM is compatible with solidity language's transfer format, including:

    - accompany with constructor to call transfer
    - accompany with internal function to call transfer
    - transfer TRX using `transfer`, `send`, or a `call` carrying a nonzero `value`

    **Note**: TRON's smart contract differs from TRON's system contract.
    Before the SOLIDITY_059 upgrade (chain parameter `ALLOW_TVM_SOLIDITY_059`,
    activated by committee [proposal #29](https://tronscan.io/#/proposal/29)),
    a smart-contract transfer to a non-existent address would fail. Since
    then, the TVM auto-creates the target account on transfer, matching
    the system-contract behavior.

2. Voting for Super Representatives and withdrawing voting rewards from
   inside a contract. Enabled by the `ALLOW_TVM_VOTE` chain parameter,
   activated on mainnet by committee [proposal #84](https://tronscan.io/#/proposal/84).
   Provides `VOTEWITNESS` / `WITHDRAWREWARD` opcodes and related read-only
   precompiles. At execution time, TVM selects the `VOTEWITNESS` Energy
   calculation from the active chain parameters. When `ALLOW_TVM_OSAKA` is
   active, it uses `BigInteger` for dynamic-array offsets, lengths, and memory
   bounds to prevent 256-bit wraparound. Otherwise, it uses the
   energy-adjustment calculation when `ALLOW_ENERGY_ADJUSTMENT` is active, or
   the original calculation without the energy-adjustment and Osaka
   overflow-protection changes when neither parameter is active.

3. TRC-10 token operations: sending TRC-10 to a target address and querying
   the TRC-10 balance of an address. Enabled by the `ALLOW_TVM_TRANSFER_TRC10`
   chain parameter, activated on mainnet by committee
   [proposal #15](https://tronscan.io/#/proposal/15).

4. Staking TRX for resources (Stake 2.0), delegating / undelegating
   resources, and querying delegated balances from inside a contract.
   Enabled when the network supports the unfreeze-delay model (Stake 2.0),
   which is active on mainnet.

5. Compatible with most Ethereum built-in functions and precompiles
   (through the Constantinople, Istanbul, London, Shanghai and Cancun
   upgrades, each gated by its own `ALLOW_TVM_*` chain parameter — all
   active on mainnet via committee proposals
   [#18](https://tronscan.io/#/proposal/18),
   [#44](https://tronscan.io/#/proposal/44),
   [#72](https://tronscan.io/#/proposal/72),
   [#89](https://tronscan.io/#/proposal/89) and
   [#103](https://tronscan.io/#/proposal/103) respectively). The
   `ALLOW_TVM_COMPATIBLE_EVM` chain parameter has never been proposed, so
   the Ethereum-standard `RIPEMD160` and `BLAKE2F` precompiles are not yet
   enabled.

### Contract Address Used in Solidity Language 

Ethereum VM address is 20 bytes, but TRON's VM address is 21 bytes.

#### address conversion

Need to convert TRON's address while using in solidity (recommended):

```solidity
/**
     *  @dev    convert uint256 (HexString add 0x at beginning) TRON address to solidity address type
     *  @param  tronAddress uint256 tronAddress, begin with 0x, followed by HexString
     *  @return Solidity address type
*/

function convertFromTronInt(uint256 tronAddress) public view returns(address){
        return address(tronAddress);
}
```

This is similar with the grammar of the conversion from other types converted to address type in Ethereum.

#### address judgement

Addresses written directly in Solidity code must use the 20-byte hexadecimal form without TRON's `41` prefix and must pass the compiler's address checksum check. For example:

```solidity
function compareAddress(address tronAddress) public view returns (uint256){
        // if (tronAddress == 0x41ca35b7d915458ef540ade6068dfe2f44e8fa733c) { // compile error
        if (tronAddress == 0xCA35b7d915458EF540aDe6068dFe2F44E8fa733c) { // right
            return 1;
        } else {
            return 0;
        }
}
```

But if you are using wallet-cli, pass the 21-byte TRON address as a 32-byte ABI-encoded value (11 leading zero bytes followed by the 21-byte TRON address that starts with `41`), e.g. `000000000000000000000041ca35b7d915458ef540ade6068dfe2f44e8fa733c`.

#### variable assignment

The same 20-byte format and checksum requirements apply when assigning an address to a variable:

```solidity
function assignAddress() public view {
        // address newAddress = 0x41ca35b7d915458ef540ade6068dfe2f44e8fa733c; // compile error
        address newAddress = 0xCA35b7d915458EF540aDe6068dFe2F44E8fa733c;
        // do something
}
```

If you want to use a base58 TRON address string (e.g. `TLLM21wteSPs4hKjbxgmH1L6poyMjeTbHm`), convert it to the 20-byte hex form first via wallet-cli or a TRON SDK before assigning it to a Solidity `address`.

### Special Constants Differ from Ethereum 

#### Currency

The TRON Solidity compiler supports the currency units `trx` and `sun`, where `1 trx = 1,000,000 sun`. Unit names are case-sensitive and must be lowercase. We recommend [TronIDE](https://developers.tron.network/docs/tron-ide) for writing, compiling, and deploying TRON smart contracts.

#### Block Related

- `blockhash(uint blockNumber) returns (bytes32)`: specified block hash, can only apply to the latest 256 blocks and current block excluded. **Note**: the form `block.blockhash(uint)` was deprecated in upstream Solidity 0.4.22 and removed in 0.5.0; TRON's Solidity fork inherits the deprecation from `tv_0.4.24` and the removal from `tv_0.5.4` onwards — use the top-level `blockhash(...)` instead

    For access to older block hashes, the `ALLOW_TVM_PRAGUE` chain parameter
    (ID 95) deploys the
    [TIP-2935](https://github.com/tronprotocol/tips/blob/master/tip-2935.md)
    block-hash history contract at
    `0x0000F90827F1C53a10cb7A02335B175320002935`. This parameter requires
    `ALLOW_TVM_SHANGHAI` to be active first because the history contract
    bytecode uses `PUSH0`.

    The contract stores parent block hashes in an 8191-slot ring buffer. For a
    32-byte encoded block number `K`, the query is valid when `K` is in
    `[block.number - 8191, block.number - 1]`; a future block or a block outside
    that window causes the call to revert. Activation does not backfill hashes
    from earlier blocks, so the buffer fills progressively after the parameter
    takes effect.

    This contract supplements rather than changes the `BLOCKHASH` opcode.

- `block.basefee` (uint): returns the network energy fee from chain parameter (`getEnergyFee`); unlike Ethereum's per-block EIP-1559 base fee, this value only changes when a committee proposal modifies it. Available since the London upgrade (`ALLOW_TVM_LONDON`), activated on mainnet by committee [proposal #72](https://tronscan.io/#/proposal/72)
- `block.coinbase` (address): Super Representative address that produced the current block
- `block.difficulty` (uint): current block difficulty, not recommended, set 0
- `block.gaslimit` (uint): current block gas limit, not supported, set 0
- `block.number` (uint): current block number
- `block.timestamp` (uint): current block timestamp
- `gasleft() returns (uint256)`: remaining gas
- `msg.data` (bytes): complete call data
- `msg.gas` (uint): remaining gas - since 0.4.21, not recommended, replaced by `gasleft()`
- `msg.sender` (address): message sender (current call)
- `msg.sig` (bytes4): first 4 bytes of call data (function identifier)
- `msg.value` (uint): the amount of SUN send with message
- `now` (uint): alias for `block.timestamp`. Removed in Solidity 0.7.0; use `block.timestamp` instead
- `tx.gasprice` (uint): the gas price of transaction, not recommended, set 0
- `tx.origin` (address): transaction initiator


### Storage

When the `ALLOW_OPTIMIZE_TVM_STORAGE_KEY` chain parameter is enabled, TVM uses an optimized database key layout based on the full 32-byte storage slot key. This distinguishes slots that could map to the same database entry under the legacy layout. TVM reads the optimized layout first and falls back to legacy entries where applicable. Writes to contract storage use the optimized layout. Reading a legacy entry alone does not migrate it to the optimized layout.

With the `ALLOW_OPTIMIZE_TVM_STORAGE_KEY` chain parameter enabled, TVM also protects reads of legacy storage: if a read needs to fall back to the legacy layout, TVM has already recorded another storage slot using the same legacy database key during the current execution, and the corresponding legacy entry exists with a non-null value, TVM raises an out-of-time exception with the message `CPU timeout for storage check`.

When the `ALLOW_OPTIMIZE_TVM_STORAGE_KEY` chain parameter is disabled and the required protocol upgrade is active on the network, TVM checks whether distinct storage slots map to the same legacy database entry. If TVM detects that distinct storage slots accessed during contract execution map to the same legacy database entry, it raises an out-of-time exception with the message `CPU timeout for storage check`.

### Energy

Each command of smart contract consume system resource while running, we use `Energy` as the unit of the consumption of the resource.

### Execution Time Limit

The base execution time limit is governed by the `MAX_CPU_TIME_OF_ONE_TX` chain parameter, expressed in milliseconds and adjustable through committee proposals. The chain-parameter query API returns this value as `getMaxCpuTimeOfOneTx`.

The `vm.minTimeRatio` and `vm.maxTimeRatio` settings adjust the local execution time limit when a node re-executes a contract transaction to verify a block. The node multiplies the base limit by `vm.minTimeRatio` if the transaction's recorded result is `OUT_OF_TIME`, or by `vm.maxTimeRatio` otherwise.

For constant calls, a positive `vm.constantCallTimeoutMs` overrides the base limit; `0` uses the base limit. See [TVM and constant-call configuration](../using_javatron/configuration.md#tvm-and-constant-call-configuration) for details.

Internal contract calls share the top-level execution's deadline.

TVM checks this deadline before executing each instruction, including instructions executed by internally called contracts. When `ALLOW_ENERGY_ADJUSTMENT` is enabled, TVM performs an additional check after the top-level execution ends.

With `ALLOW_TVM_RESOURCE_OPTIMIZATION` enabled, TVM also checks the deadline after executing internally called contract code or the initialization code for `CREATE` or `CREATE2`.

Precompiled contract calls share the same execution deadline. Some precompiles, such as BN128 pairing, perform additional deadline checks during their internal computation.

Exceeding the deadline raises an out-of-time exception. For transactions, this consumes the remaining Energy allocated to the execution and rejects internal transactions. The result is normally `OUT_OF_TIME`. If the final check detects a timeout after a top-level `REVERT`, the result is `REVERT` when `ALLOW_TVM_RESOURCE_OPTIMIZATION` is disabled and `OUT_OF_TIME` when it is enabled. See [Energy consumption](../mechanism-algorithm/resource.md#energy-consumption) for the resource implications of a timeout.
