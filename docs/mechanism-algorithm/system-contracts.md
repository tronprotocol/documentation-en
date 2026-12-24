# System Contracts

The TRON network supports many different types of transactions, such as TRX transfers, TRC-10 transfers, smart contract creation and triggering and TRX staking. To create different types of transactions, you need to call different APIs. For example, the transaction type for smart contract deployment is `CreateSmartContract`, which requires calling the `/wallet/deploycontract` API. The transaction type for TRX staking is `FreezeBalanceV2Contract`, which requires calling the `/wallet/freezebalancev2` API. We collectively refer to the implementation of these different transaction types as system contracts.

## ContractType Overview

Every system contract is identified by a `ContractType` enum value defined in [`Tron.proto`](https://github.com/tronprotocol/java-tron/blob/master/protocol/src/main/protos/core/Tron.proto). The table below lists each `ContractType` together with its Proto Message, Actuator, current status, and the business it triggers.

| # | ContractType | Proto Message | Actuator | Status | Business Triggered |
|---|---|---|---|---|---|
| 0 | AccountCreateContract | AccountContract.AccountCreateContract | CreateAccountActuator | ✅ Enabled | Create an on-chain account |
| 1 | TransferContract | BalanceContract.TransferContract | TransferActuator | ✅ Enabled | TRX Transfer |
| 2 | TransferAssetContract | AssetIssueContractOuterClass.TransferAssetContract | TransferAssetActuator | ✅ Enabled | TRC-10 token transfer |
| 3 | VoteAssetContract | VoteAssetContractOuterClass.VoteAssetContract | | 🚫 Disabled (Actuator not implemented) | |
| 4 | VoteWitnessContract | WitnessContract.VoteWitnessContract | VoteWitnessActuator | ✅ Enabled | Vote for SRs using account's TronPower; refresh voting records (takes effect at next maintenance) |
| 5 | WitnessCreateContract | WitnessContract.WitnessCreateContract | WitnessCreateActuator | ✅ Enabled | Apply to become a SR |
| 6 | AssetIssueContract | AssetIssueContractOuterClass.AssetIssueContract | AssetIssueActuator | ✅ Enabled | Issue TRC-10 tokens; optionally lock issued tokens |
| 8 | WitnessUpdateContract | WitnessContract.WitnessUpdateContract | WitnessUpdateActuator | ✅ Enabled | Update the official website URL of a SR |
| 9 | ParticipateAssetIssueContract | AssetIssueContractOuterClass.ParticipateAssetIssueContract | ParticipateAssetIssueActuator | ✅ Enabled | Participate in a TRC-10 token issuance with TRX during the ICO period |
| 10 | AccountUpdateContract | AccountContract.AccountUpdateContract | UpdateAccountActuator | ✅ Enabled | Modify account name (subject to AllowUpdateAccountName constraint) |
| 11 | FreezeBalanceContract | BalanceContract.FreezeBalanceContract | FreezeBalanceActuator | 🚫 Disabled (rejected by chain after `supportUnfreezeDelay` is enabled) | Stake 1.0: Freeze TRX to gain Bandwidth/Energy; can be delegated to others |
| 12 | UnfreezeBalanceContract | BalanceContract.UnfreezeBalanceContract | UnfreezeBalanceActuator | ✅ Enabled | Stake 1.0: Unfreeze TRX after expiration; release resources and clear votes |
| 13 | WithdrawBalanceContract | BalanceContract.WithdrawBalanceContract | WithdrawBalanceActuator | ✅ Enabled | Withdraw SR block/voting rewards to account balance |
| 14 | UnfreezeAssetContract | AssetIssueContractOuterClass.UnfreezeAssetContract | UnfreezeAssetActuator | ✅ Enabled | Unfreeze TRC-10 token shares frozen during ICO |
| 15 | UpdateAssetContract | AssetIssueContractOuterClass.UpdateAssetContract | UpdateAssetActuator | ✅ Enabled | Update TRC-10 token description / url / free bandwidth quota |
| 16 | ProposalCreateContract | ProposalContract.ProposalCreateContract | ProposalCreateActuator | ✅ Enabled | Create an on-chain parameter proposal; written to ProposalStore for voting |
| 17 | ProposalApproveContract | ProposalContract.ProposalApproveContract | ProposalApproveActuator | ✅ Enabled | Approve or cancel a vote on a proposal |
| 18 | ProposalDeleteContract | ProposalContract.ProposalDeleteContract | ProposalDeleteActuator | ✅ Enabled | Withdraw the created proposal |
| 19 | SetAccountIdContract | AccountContract.SetAccountIdContract | SetAccountIdActuator | ✅ Enabled | Set a unique account_id for the account (can only be set once) |
| 20 | CustomContract | | | 🚫 Disabled (Actuator not implemented) | |
| 30 | CreateSmartContract | SmartContractOuterClass.CreateSmartContract | VMActuator | ✅ Enabled | Deploy a smart contract |
| 31 | TriggerSmartContract | SmartContractOuterClass.TriggerSmartContract | VMActuator | ✅ Enabled | Call/Trigger a smart contract |
| 32 | GetContract | | | 🚫 Disabled (Actuator not implemented) | |
| 33 | UpdateSettingContract | SmartContractOuterClass.UpdateSettingContract | UpdateSettingContractActuator | ✅ Enabled | Modify `consume_user_resource_percent` (percentage of energy borne by the user) |
| 41 | ExchangeCreateContract | ExchangeContract.ExchangeCreateContract | ExchangeCreateActuator | ✅ Enabled | Create a Bancor exchange pair; inject initial liquidity for two assets |
| 42 | ExchangeInjectContract | ExchangeContract.ExchangeInjectContract | ExchangeInjectActuator | ✅ Enabled | Inject liquidity into an existing exchange pair; deduct assets based on Bancor algorithm |
| 43 | ExchangeWithdrawContract | ExchangeContract.ExchangeWithdrawContract | ExchangeWithdrawActuator | ✅ Enabled | Withdraw both assets from the pair proportionally |
| 44 | ExchangeTransactionContract | ExchangeContract.ExchangeTransactionContract | ExchangeTransactionActuator | 🚫 Disabled | Asset exchange via Bancor exchange pair |
| 45 | UpdateEnergyLimitContract | SmartContractOuterClass.UpdateEnergyLimitContract | UpdateEnergyLimitContractActuator | ✅ Enabled | Update `origin_energy_limit` (max energy willing to pay per contract call) |
| 46 | AccountPermissionUpdateContract | AccountContract.AccountPermissionUpdateContract | AccountPermissionUpdateActuator | ✅ Enabled | Update account permissions: owner/witness/active |
| 48 | ClearABIContract | SmartContractOuterClass.ClearABIContract | ClearABIContractActuator | ✅ Enabled | Clear contract ABI |
| 49 | UpdateBrokerageContract | StorageContract.UpdateBrokerageContract | UpdateBrokerageActuator | ✅ Enabled | Adjust the percentage of rewards retained by the SR |
| 51 | ShieldedTransferContract | ShieldContract.ShieldedTransferContract | ShieldedTransferActuator | 🚫 Disabled (`getAllowShieldedTransaction` not enabled) | ZK-SNARK anonymous transfer (transparent in + shielded spend/receive + transparent out) |
| 52 | MarketSellAssetContract | MarketContract.MarketSellAssetContract | MarketSellAssetActuator | 🚫 Disabled (`getAllowMarketTransaction` not enabled) | Place a limit sell order on the built-in order book (sell/buy two assets + price) |
| 53 | MarketCancelOrderContract | MarketContract.MarketCancelOrderContract | MarketCancelOrderActuator | 🚫 Disabled (`getAllowMarketTransaction` not enabled) | Cancel own unexecuted market order; refund remaining assets |
| 54 | FreezeBalanceV2Contract | BalanceContract.FreezeBalanceV2Contract | FreezeBalanceV2Actuator | ✅ Enabled | Stake 2.0: Freeze TRX to gain Bandwidth/Energy; decouples resources from TronPower |
| 55 | UnfreezeBalanceV2Contract | BalanceContract.UnfreezeBalanceV2Contract | UnfreezeBalanceV2Actuator | ✅ Enabled | Stake 2.0: Initiate unstaking; enters unfreeze waiting period |
| 56 | WithdrawExpireUnfreezeContract | BalanceContract.WithdrawExpireUnfreezeContract | WithdrawExpireUnfreezeActuator | ✅ Enabled | Withdraw unfrozen TRX that has passed the waiting period to account balance |
| 57 | DelegateResourceContract | BalanceContract.DelegateResourceContract | DelegateResourceActuator | ✅ Enabled | Stake 2.0: Delegate own staked Bandwidth/Energy to other addresses (lock-up period optional) |
| 58 | UnDelegateResourceContract | BalanceContract.UnDelegateResourceContract | UnDelegateResourceActuator | ✅ Enabled | Stake 2.0: Reclaim previously delegated resources from others |
| 59 | CancelAllUnfreezeV2Contract | BalanceContract.CancelAllUnfreezeV2Contract | CancelAllUnfreezeV2Actuator | ✅ Enabled | Cancel all pending Stake 2.0 unfreezing requests; remaining shares are re-staked |

The protobuf message definition and field-level documentation of each contract are listed in the sections below.

## AccountCreateContract

```protobuf
    message AccountCreateContract {
      bytes owner_address = 1;
      bytes account_address = 2;
      AccountType type = 3;
    }
```

- `owner_address`: The address of the account creating the new account.
- `account_address`: The target address to create.
- `type`: The type assigned to the new account: `0` for a normal account (`Normal`), `1` for an `AssetIssue` account (used by genesis accounts), or `2` for a smart contract account (`Contract`). Only `Normal` (`0`) is accepted into the transaction pool for `AccountCreateContract`.

Setting `type` to `Contract` does not deploy a smart contract. Use `CreateSmartContract` for deployment; it also creates the contract account.

## TransferContract

```protobuf
    message TransferContract {
      bytes owner_address = 1;
      bytes to_address = 2;
      int64 amount = 3;
    }
```

- `owner_address`: The address of the account sending TRX.
- `to_address`: The target address to receive the transfer.
- `amount`: The amount of TRX to transfer.

## TransferAssetContract

```protobuf
    message TransferAssetContract {
      bytes asset_name = 1;
      bytes owner_address = 2;
      bytes to_address = 3;
      int64 amount = 4;
    }
```

- `asset_name`: The TRC-10 token ID to transfer.
- `owner_address`: The address of the account sending the TRC-10 token.
- `to_address`: The target address to receive the transfer.
- `amount`: The amount of token to transfer.

## VoteWitnessContract

```protobuf
    message VoteWitnessContract {
      message Vote {
        bytes vote_address = 1;
        int64 vote_count = 2;
      }
      bytes owner_address = 1;
      repeated Vote votes = 2;
      bool support = 3;
    }
```

- `owner_address`: The address of the account casting votes for SRs.
- `vote_address`: The SR address.
- `vote_count`: The votes number.
- `support`: Unused.

## WitnessCreateContract

```protobuf
    message WitnessCreateContract {
      bytes owner_address = 1;
      bytes url = 2;
    }
```

- `owner_address`: The address of the account applying to become a SR.
- `url`: The website url of the SR.

## AssetIssueContract

```protobuf
    message AssetIssueContract {
      message FrozenSupply {
        int64 frozen_amount = 1;
        int64 frozen_days = 2;
      }
      bytes owner_address = 1;
      bytes name = 2;
      bytes abbr = 3;
      int64 total_supply = 4;
      repeated FrozenSupply frozen_supply = 5;
      int32 trx_num = 6;
      int32 precision = 7;
      int32 num = 8;
      int64 start_time = 9;
      int64 end_time = 10;
      int64 order = 11; // useless
      int32 vote_score = 16;
      bytes description = 20;
      bytes url = 21;
      int64 free_asset_net_limit = 22;
      int64 public_free_asset_net_limit = 23;
      int64 public_free_asset_net_usage = 24;
      int64 public_latest_free_net_time = 25;
      string id = 41;
    }
```

- `owner_address`: The address of the account issuing the TRC-10 token.
- `name`: The token name to issue.
- `abbr`: The abbreviation of the token name.
- `total_supply`: The amount of token to issue.
- `frozen_supply`: A list of token amounts to lock. Each entry specifies `frozen_amount` and `frozen_days`. The lock expires at `start_time + frozen_days * 86400000` (milliseconds), and the tokens can then be released with `UnfreezeAssetContract`.
- `trx_num`: trx_num/num defines the token price.
- `num`: trx_num/num defines the token price.
- `start_time`: ICO starts time.
- `end_time`: ICO ends time.
- `order`: Deprecated.
- `vote_score`: Deprecated.
- `description`: The description of the token.
- `url`: The website url of the token.
- `free_asset_net_limit`: The free bandwidth limit each account owns when transfers asset.
- `public_free_asset_net_limit`: The free bandwidth limit all the accounts can use.
- `public_free_asset_net_usage`: The free bandwidth usage of all the accounts.
- `public_latest_free_net_time`: The latest bandwidth consumption time of token transfer.
- `id`: The unique token ID, generated sequentially by the system at issuance (incrementing from 1000001).

## WitnessUpdateContract

```protobuf
    message WitnessUpdateContract {
      bytes owner_address = 1;
      bytes update_url = 12;
    }
```

- `owner_address`: The address of the SR updating its URL.
- `update_url`: The website url of the SR.

## ParticipateAssetIssueContract

```protobuf
    message ParticipateAssetIssueContract {
      bytes owner_address = 1;
      bytes to_address = 2;
      bytes asset_name = 3;
      int64 amount = 4;
    }
```

- `owner_address`: The address of the account participating in the asset issue.
- `to_address`: The token owner's address.
- `asset_name`: The token id.
- `amount`: The amount of TRX to spend, in sun. The purchased token amount is `floor(amount * num / trx_num)`, in the token's smallest units.

## AccountUpdateContract

```protobuf
    message AccountUpdateContract {
      bytes account_name = 1;
      bytes owner_address = 2;
    }
```

- `owner_address`: The address of the account to update.
- `account_name`: Account name. When `AllowUpdateAccountName` is `0` (the current mainnet setting), the name must be unique, and an existing non-empty name cannot be changed.

## UnfreezeBalanceContract

```protobuf
    message UnfreezeBalanceContract {
      bytes owner_address = 1;
      ResourceCode resource = 10;
      bytes receiver_address = 15;
    }
```

- `owner_address`: The address of the account unstaking TRX.
- `resource`: The type of resource to unfree.
- `receiver_address`: The address that previously received the delegated Stake 1.0 resources. Specify it when unstaking delegated TRX; omit it when unstaking TRX for the owner's own resources. The unstaked TRX is returned to `owner_address`. This field is ignored when resource delegation is disabled. When used, it must differ from `owner_address`.

## WithdrawBalanceContract

```protobuf
    message WithdrawBalanceContract {
      bytes owner_address = 1;
    }
```

- `owner_address`: The address of the account withdrawing rewards.

## UnfreezeAssetContract

```protobuf
    message UnfreezeAssetContract {
      bytes owner_address = 1;
    }
```

- `owner_address`: The address of the token issuer.

## UpdateAssetContract

```protobuf
    message UpdateAssetContract {
      bytes owner_address = 1;
      bytes description = 2;
      bytes url = 3;
      int64 new_limit = 4;
      int64 new_public_limit = 5;
    }
```

- `owner_address`: The address of the token issuer.
- `description`: The description of the token.
- `url`: The website url of the token.
- `new_limit`: The bandwidth limit for each account transferring this TRC-10 token, covered by the token issuer.
- `new_public_limit`: The total bandwidth limit shared by all accounts transferring this TRC-10 token, covered by the token issuer.

If the issuer-provided bandwidth cannot cover the transaction, the sender's bandwidth or TRX is used instead.

## ProposalCreateContract

```protobuf
    message ProposalCreateContract {
      bytes owner_address = 1;
      map<int64, int64> parameters = 2;
    }
```

- `owner_address`: The address of the account creating the proposal.
- `parameters`: The proposal.

## ProposalApproveContract

```protobuf
    message ProposalApproveContract {
      bytes owner_address = 1;
      int64 proposal_id = 2;
      bool is_add_approval = 3; // add or remove approval
    }
```

- `owner_address`: The address of the account approving the proposal.
- `proposal_id`: The proposal id.
- `is_add_approval`: Whether to approve.

## ProposalDeleteContract

```protobuf
    message ProposalDeleteContract {
      bytes owner_address = 1;
      int64 proposal_id = 2;
    }
```

- `owner_address`: The address of the account deleting the proposal.
- `proposal_id`: The proposal id.

## SetAccountIdContract

```protobuf
    // Set account id if the account has no id. Account id is unique and case insensitive.
    message SetAccountIdContract {
      bytes account_id = 1;
      bytes owner_address = 2;
    }
```

- `owner_address`: The address of the account setting the account id.
- `account_id`: The account id.

## CreateSmartContract

```protobuf
    message CreateSmartContract {
      bytes owner_address = 1;
      SmartContract new_contract = 2;
      int64 call_token_value = 3;
      int64 token_id = 4;
    }
```

- `owner_address`: The address of the account deploying the contract.
- `new_contract`: the smart contract.
- `call_token_value` : The amount of TRC-10 tokens to send to the contract during deployment.
- `token_id` : The id of the TRC-10 token to be sent to the contract.

## TriggerSmartContract

```protobuf
    message TriggerSmartContract {
      bytes owner_address = 1;
      bytes contract_address = 2;
      int64 call_value = 3;
      bytes data = 4;
      int64 call_token_value = 5;
      int64 token_id = 6;
    }
```

- `owner_address`: The address of the account calling the contract.
- `contract_address`: The contract address.
- `call_value`: The amount of TRX to send to the contract when triggers.
- `data`: The data sent to the contract, typically consisting of a 4-byte function selector followed by the ABI-encoded function arguments.
- `call_token_value` : The amount of TRC-10 token to send to the contract when triggers.
- `token_id` : The id of the TRC-10 token to be sent to the contract.

## UpdateSettingContract

```protobuf
    message UpdateSettingContract {
      bytes owner_address = 1;
      bytes contract_address = 2;
      int64 consume_user_resource_percent = 3;
    }
```

- `owner_address`: The address of the contract deployer.
- `contract_address`: The address of the smart contract.
- `consume_user_resource_percent`: The percentage of resource consumption ratio.

## ExchangeCreateContract

```protobuf
    message ExchangeCreateContract {
      bytes owner_address = 1;
      bytes first_token_id = 2;
      int64 first_token_balance = 3;
      bytes second_token_id = 4;
      int64 second_token_balance = 5;
    }
```

- `owner_address`: The address of the account creating the exchange pair.
- `first_token_id`: First token id.
- `first_token_balance`: First token balance.
- `second_token_id`: Second token id.
- `second_token_balance`: Second token balance.

## ExchangeInjectContract

```protobuf
    message ExchangeInjectContract {
      bytes owner_address = 1;
      int64 exchange_id = 2;
      bytes token_id = 3;
      int64 quant = 4;
    }
```

- `owner_address`: The address of the account injecting liquidity (must be the pair's creator).
- `exchange_id`: The token pair id.
- `token_id`: The token id to inject.
- `quant`: The token amount to inject.

## ExchangeWithdrawContract

```protobuf
    message ExchangeWithdrawContract {
      bytes owner_address = 1;
      int64 exchange_id = 2;
      bytes token_id = 3;
      int64 quant = 4;
    }
```

- `owner_address`: The address of the account withdrawing liquidity (must be the pair's creator).
- `exchange_id`: The token pair id.
- `token_id`: The token id to withdraw.
- `quant`: The token amount to withdraw.

## UpdateEnergyLimitContract

```protobuf
    message UpdateEnergyLimitContract {
      bytes owner_address = 1;
      bytes contract_address = 2;
      int64 origin_energy_limit = 3;
    }
```

- `owner_address`: The address of the contract deployer.
- `contract_address`: The contract address.
- `origin_energy_limit`: The target energy limit to change.

## AccountPermissionUpdateContract

```protobuf
    message AccountPermissionUpdateContract {
      bytes owner_address = 1;
      Permission owner = 2;             //Empty is invalidate
      Permission witness = 3;           //Can be empty
      repeated Permission actives = 4;  //Empty is invalidate
    }
```

- `owner_address`: The address of the account whose permissions will be updated.
- `owner`: The owner permission of the account. Cannot be empty.
- `witness`: The witness permission. Required for SRs; must be empty for non-SRs.
- `actives`: The list of active permissions. Cannot be empty; at most 8 entries.

For more details, see [Account Permission Management](./multi-signatures.md).

## ClearABIContract

```protobuf
    message ClearABIContract {
      bytes owner_address = 1;
      bytes contract_address = 2;
    }
```

- `owner_address`: The address of the contract deployer.
- `contract_address`: The target contract address to clear ABI.

## UpdateBrokerageContract

```protobuf
    message UpdateBrokerageContract {
      bytes owner_address = 1;
      int32 brokerage = 2;
    }
```

- `owner_address`: The address of the SR adjusting its brokerage ratio.
- `brokerage`: The percentage of rewards retained by the SR, from 0 to 100. The remaining percentage is used for voter rewards. For example, `20` means the SR retains 20% and voters share the remaining 80%.

## FreezeBalanceV2Contract

```protobuf
     message FreezeBalanceV2Contract {
      bytes owner_address = 1;
      int64 frozen_balance = 2;
      ResourceCode resource = 3;
      }
```

* `owner_address`: The address of the account staking TRX.
* `frozen_balance`：TRX stake amount, the unit is sun
* `resource`： Resource type

## UnfreezeBalanceV2Contract

```protobuf
      message UnfreezeBalanceV2Contract {
       bytes owner_address = 1;
       int64 unfreeze_balance = 2;
       ResourceCode resource = 3;
      }
```

* `owner_address`: The address of the account unstaking TRX.
* `unfreeze_balance`：The amount of TRX to unstake, in sun
* `resource`： Resource type
   

## WithdrawExpireUnfreezeContract

```protobuf
      message WithdrawExpireUnfreezeContract {
        bytes owner_address = 1;
      }
```

* `owner_address`: The address of the account withdrawing expired unstaked TRX.
   
## DelegateResourceContract

```protobuf
      message DelegateResourceContract {
      bytes owner_address = 1;
      ResourceCode resource = 2;
      int64 balance = 3;
      bytes receiver_address = 4;
      bool  lock = 5;
      int64 lock_period = 6;
      }
```

* `owner_address`: The address of the resource delegator.
* `resource`： Resource type
* `balance`： Amount of TRX staked for resources to be delegated, unit is sun
* `receiver_address`：Resource receiver address
* `lock`：Whether to lock this delegation.
* `lock_period`：The lock duration when `lock=true`, in blocks (3 seconds per block). User-supplied values are only accepted after the `MAX_DELEGATE_LOCK_PERIOD` proposal takes effect; in that case `0` means use the default of 86400 blocks (3 days), and the upper bound is determined by the chain parameter `getMaxDelegateLockPeriod`. Before the proposal takes effect this field is ignored and the lock duration is fixed at 86400 blocks.
   
   
## UnDelegateResourceContract

```protobuf
      message UnDelegateResourceContract {
      bytes owner_address = 1;
      ResourceCode resource = 2;
      int64 balance = 3;
      bytes receiver_address = 4;
      }
```

* `owner_address`: The address of the account reclaiming previously delegated resources.
* `resource`： Resource type
* `balance`：undelegated TRX, unit is sun
* `receiver_address`：Resource receiver address


## CancelAllUnfreezeV2Contract

```protobuf
      message CancelAllUnfreezeV2Contract {
        bytes owner_address = 1;
      }
```

* `owner_address`: The address of the account canceling all pending Stake 2.0 unfreezing requests.



