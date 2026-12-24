# Resource Model

## Introduction to the Resource Model

The TRON network's core system resources consist of three components: TRON Power (TP), Bandwidth, and Energy. Their definitions and functions are as follows:

- **TRON Power (TP):** Used exclusively for voting for Super Representatives (SRs) and Super Representative Partners. It serves as the credential for users to participate in network governance and is obtained by staking TRX.
- **Bandwidth:** Measures the byte size of a transaction on the blockchain. Every type of transaction, from a simple transfer to a contract interaction, must consume Bandwidth.
- **Energy:** Measures the computational resources consumed by the TRON Virtual Machine (TVM) to execute a smart contract. It can be understood as a "CPU processing fee." Energy is only consumed when deploying or triggering a smart contract.

## TRON Power (TP)

Before voting for Super Representatives, an account must first acquire TRON Power (TP).

* **How to Obtain:** When you stake TRX for either Bandwidth or Energy, you simultaneously receive an equivalent amount of TRON Power. This is the only way to get TP. For staking instructions, refer to the [Staking on TRON](#staking-on-tron) section.
* **Conversion Ratio:** The staking-to-TP ratio is 1:1. Staking 1 TRX grants you 1 TP.
* **Accumulation:** You can stake TRX in multiple, separate transactions. The TP acquired from all stakes is automatically added to your account's total TP pool.
* **Querying:** You can check your account's total and used TP at any time using the `wallet/getaccountresource` API endpoint.

## Bandwidth

The Bandwidth consumed by a transaction is based on its billable size. For a standard transaction awaiting broadcast, this is the Protobuf-serialized size of the fully signed transaction, plus 64 bytes reserved for the transaction result. Each byte of the billable size consumes 1 Bandwidth.

For example, a fully signed transaction with a serialized size of 200 bytes has a billable size of 264 bytes and consumes 264 Bandwidth.

> **Note:** Because the total staked funds in the network and an individual account's staked funds can change at any time, the amount of Bandwidth an account possesses is not a fixed value.

### Obtaining Bandwidth

There are three ways to obtain Bandwidth:

* **Staking TRX:** Users share a fixed total Bandwidth pool in proportion to the amount of TRX they have staked for Bandwidth.

    ```text
    Bandwidth Share = (TRX Staked for Bandwidth / Total TRX Staked for Bandwidth Network-Wide) * Total Bandwidth Limit
    ```

    **Total Bandwidth** is a network parameter that can be modified through a committee proposal ([\#62](https://tronscan.io/#/sr/committee)) and is currently set to 43,200,000,000.

    Staking for Bandwidth (`wallet-cli` example):

    ```text
    freezeBalanceV2 frozen_balance [ResourceCode:0 BANDWIDTH,1 ENERGY]
    ```

* **Delegation from Others:**
    Another account can delegate their Bandwidth to you. 
    
    Delegating Bandwidth (`wallet-cli` example):

    ```text
    delegateResource [OwnerAddress] balance ResourceCode(0 BANDWIDTH,1 ENERGY), ReceiverAddress [lock]
    ```
    
* **Daily Free Allowance:** Every account receives a fixed daily allowance of free Bandwidth, which can be modified through a committee proposal [#61](https://tronscan.io/#/sr/committee) and is currently set to 600.

### How Bandwidth is Consumed

All transactions, except for query operations, consume Bandwidth. When you initiate a transaction, the system deducts the Bandwidth fee according to a strict priority order based on the transaction type.

**Scenario 1: Standard Transactions**

The system attempts to pay the Bandwidth fee in the following order:

1.  **Staked Bandwidth:** Uses the initiator's Bandwidth obtained through staking or delegation if it can cover the full Bandwidth cost.
2.  **Free Bandwidth:** Otherwise, attempts to cover the full cost using the initiator's remaining daily free Bandwidth.
3.  **TRX Burning:** If both attempts fail, burns the initiator's TRX to pay the entire Bandwidth fee.
    - *Burn Fee = Billable Transaction Size (bytes) × 1,000 sun*

Staked and free Bandwidth cannot be combined to pay for a transaction.

**Scenario 2: New Account Creation Transactions**

Transactions that create a new account follow a special rule and do not use the daily free allowance:

1.  **Staked Bandwidth:** First, attempts to cover the full Bandwidth cost using the initiator's Bandwidth obtained through staking or delegation.
2.  **TRX Burning:** If staked Bandwidth is insufficient, directly burns 0.1 TRX to complete the account creation.

**Scenario 3: TRC-10 Token Transfers**

TRC-10 token transfers have a unique consumption logic that introduces the "token issuer" as a potential fee payer:

1.  **Issuer's Bandwidth (Highest Priority):** The system first attempts to consume the Bandwidth prepaid by the token issuer. This requires all three of the following conditions to be met (only if all three checks pass will the issuer's Bandwidth be deducted; otherwise, the cost falls to the transaction initiator):
      * The token issuer has a sufficient total free Bandwidth allowance.
          * Query Method: [/wallet/getassetissuebyaccount](../api/http/asset/getassetissuebyaccount.md)
          * Formula: `public_free_asset_net_limit - public_free_asset_net_usage`
          * Description: The remaining quota the token issuer can pay for this token's transfers.
      * The transaction initiator has a sufficient Bandwidth allowance for that specific token.
          * Query Method: [/wallet/getaccountnet](../api/http/account/getaccountnet.md) 
          * Formula: `assetNetLimit['assetID'] - assetNetUsed['assetID']`
          * Description: The free Bandwidth quota provided by the issuer that the token holder can still use.
      * The token issuer has sufficient staked Bandwidth. 
          * Query Method: [/wallet/getaccountnet](../api/http/account/getaccountnet.md)
          * Formula: `NetLimit - NetUsed`
          * Description: The amount of available Bandwidth the issuer has obtained through staking or delegation.
2.  **Initiator's Staked Bandwidth:** Attempts to cover the full Bandwidth cost using the initiator's Bandwidth obtained through staking or delegation.
3.  **Initiator's Free Bandwidth:** If staked Bandwidth is insufficient, attempts to cover the full cost using the initiator's remaining daily free Bandwidth.
4.  **TRX Burning:** If all the above attempts fail, burns the initiator's TRX to pay the entire Bandwidth fee.
      * *Burn Fee = Billable Transaction Size (bytes) × 1,000 sun*

### Automatic Bandwidth Recovery

An account's consumed free Bandwidth and staked Bandwidth will gradually recover over a 24-hour period.

### Querying Bandwidth Balance

You can query an account's current resource status by calling the `wallet/getaccountresource` HTTP endpoint. In the returned JSON data, use the following formulas to calculate the remaining Bandwidth:

```text
Remaining Free Bandwidth = freeNetLimit - freeNetUsed
Remaining Staked Bandwidth = max(NetLimit - NetUsed, 0)
```

For example, after unstaking, `NetUsed` may temporarily exceed `NetLimit`; in this case, the remaining staked Bandwidth is `0`.

*Note: If any of these parameters are absent from the API response, their value is `0`.*

## Energy

Energy is the unit of measurement for the computational resources consumed by the TRON Virtual Machine (TVM) when executing the instructions of a smart contract. This section provides a comprehensive overview of Energy focusing on the following three aspects:

- [The acquisition, consumption, and recovery of Energy](#acquiring-and-consuming-energy)
- [How to set the key parameter, `fee_limit`](#set-fee-limit)
- [The TRON network's overall consumption mechanism](#energy-consumption-mechanism)

### Acquiring and Consuming Energy { #acquiring-and-consuming-energy }

Energy can be acquired in two primary ways:

- By Staking TRX: Users can obtain Energy by staking the TRX they hold.
- By Receiving Delegation: Users can receive Energy delegated to them from other accounts.

#### Staking for Energy (`wallet-cli` example)

```text
freezeBalanceV2 frozen_balance [ResourceCode:0 BANDWIDTH,1 ENERGY]
```

#### Delegating Energy (`wallet-cli` example)

```text
delegateResource [OwnerAddress] balance ResourceCode(0 BANDWIDTH,1 ENERGY), ReceiverAddress [lock]
```

#### Querying Energy Balance

You can query an account's current Energy status using the `wallet/getaccountresource` HTTP endpoint. In the returned JSON data, calculate the remaining Energy using the following formula:

```text
Remaining Energy = EnergyLimit - EnergyUsed
```

*Note: If these parameters are absent from the API response, their value is `0`.*

#### Calculating your Energy Share

The amount of Energy you receive is a dynamic value calculated in real-time based on your stake relative to the total network stake for Energy:

```text
Your Energy Share = (TRX Staked for Energy / Total TRX Staked for Energy Network-Wide) * Total Energy Limit
```

Total Energy Limit is a network parameter set by the committee ([#19](https://tronscan.io/#/sr/committee)), currently at 180,000,000,000, and can be modified via proposals.

_**Calculation Example**_

Because your share is tied to the network's total stake, your available Energy will fluctuate as other users stake or unstake.

```text
Assume only two users, A and B, have staked 2 TRX each.

Their respective Energy shares are:
A: 90,000,000,000
B: 90,000,000,000

When a third user, C, stakes 1 TRX, the shares are adjusted:
A: 72,000,000,000
B: 72,000,000,000
C: 36,000,000,000
```

#### Energy Consumption

_**Payment Priority**_

When a contract transaction consumes Energy, the system deducts the cost in the following order:

1.  **Staked Energy:** First, the system consumes the Energy obtained by the transaction initiator from staking TRX.
2.  **TRX Burning:** If staked Energy is insufficient to cover all instructions, the system automatically burns the initiator's TRX to cover the difference. The current price is 0.0001 TRX per unit of Energy.

_**Fee Deduction for Exceptions**_

Contract execution can be interrupted for various reasons, with different rules for Energy deduction:

* **Normal Interruption (`REVERT`):** If a contract exits due to a `REVERT` instruction without an accompanying exception, such as a timeout, only the Energy for the instructions executed up to that point is deducted.
* **Exceptional Interruption:** Errors that terminate transaction execution, such as timeouts or invalid instructions, consume the transaction's entire Energy budget. An exception is `TRANSFER_FAILED`, which consumes only the Energy used before the failure. Users can limit the caller's Energy consumption by setting the transaction's `fee_limit`.

#### Energy Recovery

Consumed Energy resources gradually recover over a 24-hour period.

### How to Set `fee_limit` (Essential for Users) { #set-fee-limit }

!!! Note
    In this section, "developer" refers to the person who develops and deploys the contract, while "caller" refers to the user or contract that invokes it.
    Since the Energy consumed by a contract can be converted to TRX (or sun), this section uses "Energy" and "TRX" interchangeably to refer to the resource cost. The terms are distinguished only when referring to specific numerical units.

`fee_limit` is a critical safety parameter when calling a smart contract. A properly set `fee_limit` ensures that a transaction can execute successfully while preventing excessive TRX consumption if the contract requires unexpectedly high Energy.

Before setting `fee_limit`, understand these concepts:

1.  A valid `fee_limit` is an integer ranging from 0 to 15,000,000,000 sun (equivalent to 15,000 TRX). The `fee_limit` upper bound is a network parameter that can be modified by committee proposals ([#47](https://tronscan.io/#/sr/committee)), and its current value is 15,000 TRX.
2.  Contracts of varying complexity consume different amounts of Energy. The same contract generally consumes a similar amount of Energy per execution[^1], but with the dynamic energy model, popular contracts may require more Energy at different times. For details, see the [Dynamic Energy Model](#dynamic-energy-model) section. During execution, Energy is deducted instruction by instruction. If execution requires more Energy than the transaction's total Energy budget, it fails, and the Energy already consumed is not refunded.
3.  The `fee_limit` is denominated in sun and limits the caller's total Energy consumption, valued at the current Energy unit price. This includes both Energy obtained through staking or delegation and Energy paid for by burning TRX. It does not represent the amount of TRX that will necessarily be burned. Energy contributed by the contract deployer is accounted for separately[^2].
4.  The caller's Energy budget cannot exceed `floor(fee_limit / Energy unit price)`, regardless of how that Energy is supplied.
5.  Through the [Energy sharing mechanism](https://developers.tron.network/docs/energy-consumption-mechanism#tron-energy-sharing-mechanism), a developer may cover a percentage of the Energy cost (e.g., 90%). The developer's contribution is limited by both their available Energy and the contract's `origin_energy_limit`, which is measured in Energy units. The caller pays any remaining Energy cost. Within the `fee_limit`, if the caller's Energy is also insufficient, an equivalent amount of TRX will be burned.

**Example:**
Here's how to estimate the `fee_limit` for executing a contract `C`:

- Assume contract C consumed 18,000 Energy during its last successful execution. By calling the [estimateenergy](../api/http/smart-contract/estimateenergy.md) API to get a pre-execution estimate, let's assume the upper limit of Energy consumption for this transaction is approximately 20,000 Energy.
- When burning TRX, since the unit price of Energy is currently 100 sun, 10 TRX can be exchanged for a fixed 100,000 Energy units.
- Assume the developer has committed to covering 90% of the Energy cost. The developer has at least 18,000 Energy available, and the contract's `origin_energy_limit` is at least 18,000 Energy.

The `fee_limit` estimation method is as follows:

- **Step 1: Calculate the Total Transaction Fee**: Calculate the total potential cost of the transaction by multiplying the estimated maximum Energy consumption by the current Energy price: `20,000 Energy * 100 sun = 2,000,000 sun (equivalent to 2 TRX)`.
- **Step 2: Determine the User's Share**: Calculate the portion of the fee the user is responsible for. Given the developer commits to covering 90%, the user's share is 10%: `2,000,000 sun * 10% = 200,000 sun`.
- **Step 3: Set the Final `fee_limit`**: The recommended `fee_limit` for the user to set is 200,000 sun.

### Energy Consumption Mechanism { #energy-consumption-mechanism }

**Basic Energy Consumption Rules**

When executing smart contract transactions, the system calculates and deducts the Energy required for each instruction sequentially. The consumption of Energy in an account follows these priority principles:

1. Available Energy (obtained through staking or renting) in the account is first used.
2. If that part of Energy is insufficient, the remaining part will be covered by burning TRX from the account at a fixed rate (0.0001 TRX per Energy unit).

**Contract Energy Sharing Mechanism**

For smart contract calls, to reduce the caller's costs, TRON allows contract deployers to bear a portion of the Energy consumption. For specific details, please refer to the Contract Energy Sharing Mechanism section.

Energy Deduction Rules:

- Portion borne by the contract deployer:
    - Directly deducted from the available Energy in the deployer's account. TRX in the deployer's account will not be burned.
- Portion borne by the contract caller:
    - Available Energy in the caller’s account is consumed first.
    - If insufficient, the remaining part will be covered by burning TRX from the caller's account at a fixed rate.

## Dynamic Energy Model { #dynamic-energy-model }

The Dynamic Energy Model is a resource-balancing mechanism on the TRON network. It dynamically adjusts the Energy consumption of each contract based on its resource usage, promoting a more equitable distribution of Energy and preventing network resources from being excessively concentrated on a few popular contracts. For more details, see the [Introduction to Dynamic Energy Model](https://medium.com/tronnetwork/introduction-to-dynamic-energy-model-31917419b61a).

### How It Works

If a contract consumes an excessive amount of Energy within a maintenance period (currently 6 hours), transactions calling that same contract will incur additional Energy costs in the next period. When the contract's resource usage returns to a reasonable level, the Energy cost for calling it will gradually return to normal.

Each contract has an `energy_factor`, which is a multiplier for its base Energy consumption. The initial value is `0`.

- An `energy_factor` of `0` means the contract is using resources reasonably, and calls will incur no extra Energy cost.
- An `energy_factor` greater than `0` indicates it is a popular contract, and calls will consume additional Energy. You can query a contract's `energy_factor` via the `getcontractinfo` API endpoint.

The `energy_factor` returned by `getcontractinfo` is scaled by 10,000. Divide this value by 10,000 before using it in the formulas below. For example, `34000` represents an `energy_factor` of `3.4`.

For a single contract's execution, Energy consumption can be approximated as:

```text
Energy Consumption ≈ Base Energy Consumption * (1 + energy_factor)
```

During the execution of a contract call transaction, internal calls to other contracts may involve different energy factors. The transaction's total Energy consumption includes the Energy consumed by the entry contract and its internal calls.

The dynamic energy model introduces three network parameters that control the `energy_factor`:

* `threshold`: The threshold for a contract's base Energy consumption. If a contract exceeds this threshold in a maintenance period, its Energy cost will increase in the next period.
* `increase_factor`: The rate at which `energy_factor` increases when the threshold is exceeded.
* `max_factor`: The maximum possible value for `energy_factor`.

There is also a `decrease_factor` used to lower the `energy_factor`:

* `decrease_factor`: Set to **one-fourth** of the `increase_factor`. When a contract's base Energy consumption falls below the threshold, its `energy_factor` is reduced by this rate.

**`energy_factor` Adjustment Formulas:**

- When the base energy consumption of a contract exceeds the `threshold` within a maintenance period, its `energy_factor` will increase during the next maintenance period, but will not exceed `max_factor`. The formula for this calculation is:

    ```text
    energy_factor = min((1 + energy_factor) * (1 + increase_factor) - 1, max_factor)
    ```

- When the base energy consumption of a contract falls to or below the `threshold` within a maintenance period, its `energy_factor` will decrease during the next maintenance period, but not below a minimum of `0`. The formula for this calculation is:

    ```text
    energy_factor = max((1 + energy_factor) * (1 - decrease_factor) - 1, 0)
    ```

The dynamic energy model is active on Mainnet with the following parameters:

* `threshold`: 5,000,000,000
* `increase_factor`: 0.2
* `max_factor`: 3.4

Since the Energy cost for popular contracts can vary between maintenance periods, it is crucial to set an appropriate `fee_limit` for transactions.

## Staking on TRON { #staking-on-tron }

### How to Stake for System Resources

On the TRON network, staking TRX is the unified mechanism for obtaining the three core resources: Energy, Bandwidth, and TRON Power (TP).

#### How to Stake

* **HTTP API:** Call the `wallet/freezebalancev2` endpoint.
* **Smart Contract:** Use the [Stake 2.0 Solidity API](https://developers.tron.network/docs/stake-20-solidity-api) within a contract.

When you unstake, the corresponding resources (Energy/Bandwidth) and TP are released and reclaimed simultaneously.

### How to Delegate Resources

After an account obtains Energy or Bandwidth through staking, it can choose to delegate these resources to other TRON accounts. This allows accounts with a surplus of resources to help those with insufficient resources complete transactions.

**Delegation Rules and Key Restrictions**

Before delegating, you must understand the following key rules:

* **Delegable Resources:** Only Energy and Bandwidth can be delegated. TP cannot.
* **Source of Resources:** Only available resources obtained through Stake 2.0 are eligible for delegation.
* **Recipient:** The recipient must be an activated external account, not a contract address.

**Time Lock Option**

When delegating, you can choose to enable a time lock, which affects when you can reclaim the resources.

* **With Time Lock:** The resources are locked for a period. You must wait for this period to end before you can undelegate.
    **Important:** If you make another locked delegation of the same resource to the same recipient before the existing lock expires, the new lock period must be at least as long as the remaining lock time. The new lock expiration time applies to both the existing and newly delegated amounts.
* **Without Time Lock:** You can undelegate at any time and reclaim the resources immediately.

**Related API Endpoints**

* `delegateresource`: Delegate resources.
* `undelegateresource`: Undelegate (reclaim) resources.
* `getcandelegatedmaxsize`: Query the maximum amount of staked TRX available for resource delegation, in sun.

### How to Unstake

After staking TRX, you can initiate an unstake operation at any time using the `unfreezebalancev2` API. However, this process has a time delay and follows specific rules.

After staking TRX, you can initiate an unstake operation at any time using the `unfreezebalancev2` API. After initiating an unstake, your TRX enters a 14-day pending period. This pending period is TRON network parameter [#70](https://tronscan.io/#/sr/committee) and can be changed in the future through network governance. After the 14-day period has ended, you can withdraw the funds to your account balance using the `withdrawexpireunfreeze` API.


!!! Important Notes
    
    * **Delegated Resources Cannot Be Unstaked:** You cannot unstake TRX corresponding to resources that are currently delegated. You must first reclaim the resources using `undelegateresource` before you can unstake that portion of TRX.
    * **Resource Reclamation:** Unstaking will cause the resources (Energy or Bandwidth) and TRON Power (TP) corresponding to the staked TRX to be synchronously reclaimed by the system. As a result, you will lose the respective Energy or Bandwidth and an equivalent amount of TP.
    * **Concurrent Operation Limit:** You can have a maximum of 32 unstake operations in the 14-day pending period at any one time. Use the `getavailableunfreezecount` endpoint to check your remaining unstake capacity.

**Automatic Effects of Unstaking**: Calling `unfreezebalancev2` not only initiates a new unstaking process, but it also automatically withdraws any TRX that has already completed its 14-day pending period.

**How to Verify Withdrawn Amount**: To find out exactly how much unstaked TRX was automatically withdrawn during a specific unstaking operation, you can query the details of that unstake transaction using the `gettransactioninfobyid` API and look for the field `withdraw_expire_amount`, which shows the amount of matured unstaked TRX that was automatically withdrawn in this transaction.

#### Reclaiming TRON Power

Under Stake 2.0, unstaking TRX simultaneously reclaims an equivalent amount of TRON Power (TP). If the amount of TP to be reclaimed exceeds your account's idle (unvoted) TP, the system will proportionally revoke your cast votes.

_**TP Reclamation Priority**_: When the system reclaims TP, it follows the following two-step process:

1.  **Reclaim Idle TP First:** The system first reclaims all of your account's TP that is not currently being used for voting.
2.  **Cancel Votes as Needed:** If the idle TP is insufficient to meet the reclamation demand, the system will begin to revoke your cast votes to reclaim the remaining required TP.

_**Rules for Calculating Vote Revocation**_

If the account's total TP after unstaking is less than its total votes, the remaining votes for each SR or SR Partner are calculated as follows:

- *Formula:*

    ```text
    Remaining Votes = floor((Original Votes / Original Total Votes) * Remaining TP)
    Revoked Votes = Original Votes - Remaining Votes
    ```

    Here, `Original Votes` is the number of votes cast for the given SR or SR Partner before unstaking, and `Original Total Votes` is the account's total votes before unstaking. `Remaining TP` is the account's total TP after unstaking, including TP still used for voting.

    Remaining votes are rounded down separately for each SR or SR Partner. As a result, the total number of votes revoked may exceed the TP shortfall, leaving some TP unused.

- *Example:*

    Assume User `A`'s initial account state is:
    
      * Total Staked: 2,000 TRX
      * Total TP: 2,000 TP
      * Votes Cast: 1,000 TP (600 for SR1, 400 for SR2)
      * Unused TP: 1,000 TP
    
    Now, User `A` unstakes 1,500 TRX.
    
    *System Process:*
    
    1.  Reclamation Demand: The system needs to reclaim 1,500 TP.
    2.  Reclaim Unused TP: First, it reclaims all 1,000 idle TP.
    3.  Calculate Shortfall: A remaining `1,500 - 1,000 = 500 TP` must be reclaimed by revoking votes.
    4.  Calculate the remaining votes using the account's `2,000 - 1,500 = 500 TP` after unstaking:
          * SR1: `floor((600 / 1000) * 500) = 300` votes remain, so `600 - 300 = 300` votes are revoked.
          * SR2: `floor((400 / 1000) * 500) = 200` votes remain, so `400 - 200 = 200` votes are revoked.
    5.  Final State: User A successfully unstakes 1,500 TRX. Their voting state is updated to: 300 votes for SR1 and 200 votes for SR2.

!!! Note
    Stake 1.0 vs. Stake 2.0
    
    Although Stake 2.0 is the current standard, TRX staked via the legacy Stake 1.0 system is still valid and can be redeemed using its corresponding `wallet/unfreezebalance` API. Unstaking TRX from Stake 1.0 will revoke **all** of the account's votes.

### How to Cancel All Unstaking Requests

If you initiate an unstake but change your mind, Stake 2.0 provides an efficient "cancel" feature. You can use the `cancelallunfreezev2` API to immediately cancel all pending unstake requests, bypassing the 14-day pending period, and get your resources back immediately.

**Please note**: this endpoint cancels all of your account's unstaking requests that are currently in the 14-day pending period.

* **TRX Status:** The canceled TRX is immediately re-staked.
* **Resource Type:** The re-staked funds will acquire the same resource type (Energy or Bandwidth) as the original stake.

**Additional Effect - Automatic Withdrawal**: This operation will also automatically withdraw any unstaked TRX that has already completed its 14-day pending period and is awaiting withdrawal.

**How to Verify the Result**

You can query the transaction details using `gettransactioninfobyid` and check the following fields:

* `cancel_unfreezeV2_amount`: A map of resource types to the amounts of TRX re-staked by this operation, in sun.
* `withdraw_expire_amount`: The total amount of matured unstaked TRX that was automatically withdrawn to your account balance.


### Resource Reclamation Upon Undelegation

**Note**: In the TRON network, the amount of resources an account receives depends on the proportion of its TRX staked relative to the total TRX staked across the entire network. When a delegator delegates resources to a recipient, it essentially lends a portion of its own staked TRX to the recipient. In resource quota calculations, the system does not distinguish between the sources of TRX. TRX staked by the account itself and TRX delegated from other accounts are aggregated and treated uniformly as the weighting basis for resource allocation. So, unless otherwise specified, the term “staked amount” in this chapter refers to the total staked TRX of an account, including both self-staked TRX and TRX delegated from other accounts, without distinguishing their sources.


When a Delegator initiates resource delegation, a certain amount of staked TRX is lent to the Recipient, granting them the right to use the corresponding resources. When the Delegator cancels the resource delegation, the system not only reclaims the corresponding staked TRX, but also reclaims a proportional amount of the Recipient’s unrecovered resources.


#### Reclamation Logic for Unrecovered Resources

##### 1. Calculation Formula

The system proportionally reclaims the Recipient's unrecovered resources based on the amount of TRX being undelegated according to the following formula:

```text
Reclaimed unrecovered resources = (Canceled delegated TRX amount / Recipient’s total staked TRX amount for that resource) * Recipient’s unrecovered resource amount
```

**Note**: The reclaimed unrecovered resources **must not exceed** the maximum resource capacity corresponding to the undelegated TRX amount, calculated in real time based on the total network staking.

* **Canceled delegated TRX amount**: The amount of staked TRX reclaimed in the cancel delegation transaction.
* **Recipient's Total Staked TRX Amount for that resource**: The total staked TRX used by the recipient to obtain a specific resource (Energy or Bandwidth), including self-staked TRX (Stake 1.0 and Stake 2.0) and delegated TRX from others. This can be queried via the [wallet/getaccount](../api/http/account/getaccount.md) API.
* **Recipient's Unrecovered Resource Amount**: The amount of resources that have already been consumed and are currently in the recovery period on the recipient’s account. This can be queried via [wallet/getaccount](../api/http/account/getaccount.md) or [wallet/getaccountresource](../api/http/account/getaccountresource.md).

##### 2. Account State Changes

After resource undelegation, the effective resource-related states of both accounts are changed as follows.
The following expressions describe the changes at a logical level. The term “staked amount” represents a computed value rather than a single on-chain field.

**Delegator**

```text
Staked amount = Original staked amount + Canceled delegated TRX amount

Unrecovered resource amount = Original unrecovered resource amount + Reclaimed unrecovered resource amount
```

**Recipient**

```text
Staked amount = Original staked amount - Canceled delegated TRX amount

Unrecovered resource amount = Original unrecovered resource amount - Reclaimed unrecovered resource amount
```

**Note on Recovery:** Resources recover linearly over a **24-hour period**. If an account uses resources again or reclaims delegated resources during this period, the system performs a weighted merger of the existing recovery progress and the new recovery cycle. 

#### Example

Assume the current network resource conversion ratio is **1 TRX Staked = 0.2 Energy**, and the total network staking amount remains unchanged. User X delegated **200 TRX** worth of Energy to User Y. Before the delegation is canceled, the account states are:

| Account | Role | Total Staked TRX (for Energy) | Total Energy | Unrecovered Energy |
| --- | --- | --- | --- | --- |
| X | Delegator | 1000 TRX | 200 Energy | 75 Energy |
| Y | Recipient | 500 TRX | 100 Energy | 50 Energy |

When User X cancels the Energy delegation of **200 TRX** to User Y:

```text
Reclaimed unrecovered Energy amount = (200 / 500) * 50 = 20 Energy
```

After reclamation, the account states become:

| Account | Role | Total Staked TRX (for Energy) | Total Energy | Unrecovered Energy |
| :--- | :--- | :--- | :--- | :--- |
| **X** | Delegator | 1200 TRX (1000+200) | 240 Energy | 95 Energy (75+20) |
| **Y** | Recipient | 300 TRX (500-200) | 60 Energy | 30 Energy (50-20) |


### Relevant API Endpoints

| API Endpoint | Description |
| :--- | :--- |
| `wallet/freezebalancev2` | Stake TRX. |
| `wallet/unfreezebalancev2` | Unstake TRX. |
| `wallet/delegateresource` | Delegate resources. |
| `wallet/undelegateresource` | Undelegate resources. |
| `wallet/withdrawexpireunfreeze` | Withdraw unstaked TRX that has passed the pending period. |
| `wallet/getavailableunfreezecount` | Check the remaining number of unstake operations allowed. |
| `wallet/getcanwithdrawunfreezeamount` | Check the amount of withdrawable unstaked TRX. |
| `wallet/getcandelegatedmaxsize` | Query the maximum amount of staked TRX available for resource delegation, in sun. |
| `wallet/getdelegatedresourcev2` | Check resources delegated from one address to another. |
| `wallet/getdelegatedresourceaccountindexv2` | Check an account's delegation and received delegation status. |
| `wallet/getaccount` | Check account stake, resources, unstake, and voting status. |
| `wallet/getaccountresource` | Check resource totals, usage, and available amounts. |
| `wallet/cancelallunfreezev2` | Cancel all pending unstake requests. |

[^1]:
    If a developer is unsure about a contract's stability, they should not set the user's cost share to 0%. Otherwise, if the execution is deemed malicious, all of the developer's Energy will be deducted.

[^2]:
    Therefore, it is recommended that developers set the user's share of the cost to be between 10% and 100%.
