# /wallet/getchainparameters

Get the current values of all chain parameters.

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/GetChainParametersServlet.java`
- Method: `GET` / `POST`
- Response: `protocol.ChainParameters`

## Request parameters

GET and POST read `visible` from the URL query; the servlet does not parse the POST body. `int64_as_string` is honored only on GET by `RateLimiterServlet`.

| Field | Method | Type | Required | Description |
|---|---|---|---|---|
| `visible` | GET / POST | bool | No | Output format; the default is `false` |
| `int64_as_string` | GET | bool | No | When `true`, serializes int64 parameter values as JSON strings |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getchainparameters \
     --header 'accept: application/json'
```

## Response

| Field | Type | Description |
|---|---|---|
| `chainParameter` | `repeated {key, value}` | Chain parameters. If `value` is omitted, the parameter is `0`. |

Each `key` identifies a chain parameter. The table below lists selected parameters and their numeric indices. Use these indices in `parameters[].key` when creating a proposal via [`/wallet/proposalcreate`](proposalcreate.md).

| Index | Response key | Effect |
|---|---|---|
| 100 | `getAllowStrictEcdsaValidation` | `0 → 1` enables strict ECDSA validation for block and transaction signatures and for signature recovery in TVM precompiled contracts. [`getsignweight`](../tx-build-and-broadcast/getsignweight.md) and [`getapprovedlist`](../tx-build-and-broadcast/getapprovedlist.md) always use strict validation. |
| 101 | `getCloseExchange` | `0 → 1` disables Bancor exchange creation, liquidity deposits and swaps. `1 → 2` also disables withdrawals. At level `0`, swaps require `getAllowHardenExchangeCalculation` (index `98`) to be `1`. |
| 103 | `getAllowTvmVotePowerOptimization` | `0 → 1` updates how the TVM tracks a contract’s existing voting power when `getAllowNewResourceModel` is enabled. |
| 104 | `getAllowTvmResourceOptimization` | `0 → 1` updates TVM execution time checks, vote validation, and resource accounting. |

Response example (Nile, first 8 entries; the full list depends on the node version):

```json
{
  "chainParameter": [
    { "key": "getMaintenanceTimeInterval",        "value": 1800000 },
    { "key": "getAccountUpgradeCost",             "value": 9999000000 },
    { "key": "getCreateAccountFee",               "value": 100000 },
    { "key": "getTransactionFee",                 "value": 1000 },
    { "key": "getAssetIssueFee",                  "value": 1024000000 },
    { "key": "getWitnessPayPerBlock",             "value": 8000000 },
    { "key": "getWitnessStandbyAllowance",        "value": 100000000 },
    { "key": "getCreateNewAccountFeeInSystemContract", "value": 1000000 }
  ]
}
```

### Error responses

| Method | Trigger | Response |
|---|---|---|
| GET / POST | Request body exceeds [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413 from the shared handler |
| GET / POST | Unexpected server error | `{"Error": "internal server error"}` |
