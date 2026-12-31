# /wallet/getReward

Query an account's total claimable rewards in sun.

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/GetRewardServlet.java`
- Method: `GET` / `POST`
- Solidity endpoint: `/walletsolidity/getReward`

## Request parameters

GET reads `address` from the URL query. For POST, send `address` in a JSON or URL-encoded form body and set the matching `Content-Type`.

| Field | Method | Type | Required | Description |
|---|---|---|---|---|
| `address` | GET / POST | string | Yes | Voter or SR address in Base58Check or 42-character hex starting with `41` |
| `visible` | GET / POST | bool | No | Ignored. The node detects the address format automatically. |
| `int64_as_string` | GET | bool | No | GET only; when `true`, returns `reward` as a JSON string |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getReward \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "address": "419c7c7049d26108be0dcb5f78479c6ff27ba101d1"
}
'
```
## Response

| Field | Type | Description |
|---|---|---|
| `reward` | int64 | Total claimable rewards; unit: sun (1 TRX = 1e6 sun) |

Response example (Nile, sr-15 currently accumulated reward, ~29994831 TRX):

```json
{ "reward": 29994831460307 }
```

A valid address with no claimable rewards returns `{"reward": 0}` (or `{"reward": "0"}` with `int64_as_string=true` on GET).

With `?int64_as_string=true` on a GET request:

```json
{ "reward": "29994831460307" }
```

Withdraw via [`/wallet/withdrawbalance`](withdrawbalance.md).

### Error responses

| Method | Trigger | Response |
|---|---|---|
| GET / POST | Request body exceeds [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413 or HTTP 200 with `Error` |
| GET / POST | `address` is missing, blank, or invalid in Base58Check or hex format | `{"Error": "INVALID address"}` |
| POST | Malformed JSON body | `{"Error": "INVALID JSON body"}` |
| GET / POST | Unexpected server error | `{"Error": "internal server error"}` |
