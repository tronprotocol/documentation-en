# /wallet/getcanwithdrawunfreezeamount

Query the unfreeze amount the account can withdraw at a given timestamp (Stake 2.0).

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/GetCanWithdrawUnfreezeAmountServlet.java`
- Method: `GET` / `POST`
- Response: `api.CanWithdrawUnfreezeAmountResponseMessage`
- Solidity endpoint: `/walletsolidity/getcanwithdrawunfreezeamount`

## Request parameters

GET reads these fields from URL query parameters. POST accepts a JSON request body or an `application/x-www-form-urlencoded` form. Both methods return `{}` if `owner_address` is missing.

| Field | Method | Type | Required | Description |
|---|---|---|---|---|
| `owner_address` | GET / POST | string | No | Account address |
| `timestamp` | GET / POST | int64 | No | Cutoff timestamp (ms); when missing or `0`, uses latest block time; when negative, returns `{}` |
| `visible` | GET / POST | bool | No | Address format |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/getcanwithdrawunfreezeamount \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{
  "owner_address": "41dd791d6b49e190062d650e6a23c575510d35f2f9",
  "timestamp":     1900000000000
}
'
```
## Response

| Field | Type | Description |
|---|---|---|
| `amount` | int64 | Total unfreeze amount withdrawable up to that timestamp (sun). The node omits `amount` if the withdrawable amount is zero. |

If no funds are withdrawable at the specified timestamp, the node returns an empty object.

```json
{}
```

If 1,500 TRX is withdrawable at the specified timestamp, the node returns the amount in sun.

```json
{"amount": 1500000000}
```

### Error responses

| Method | Trigger | Response |
|---|---|---|
| GET / POST | Request body exceeds [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413 or HTTP 200 with `Error` |
| POST | Malformed JSON body | `{"Error": "INVALID JSON body"}` |
| POST | Malformed URL-encoded form | `{"Error": "INVALID form body"}` |
| GET | `timestamp` cannot be parsed as an int64 | `{"Error": "internal server error"}` |
| GET | `visible=true` and a 34-character address contains an invalid Base58 character | `{"Error": "INVALID address"}` |
| GET | `visible=true` and the address has an invalid length, checksum or decoded prefix | `{}` |
| GET | `visible=false` and the address cannot be decoded as hex | `{"Error": "internal server error"}` |
| POST | Invalid Base58Check in `owner_address` (`visible=true`): illegal characters, invalid length, a bad checksum, or an invalid decoded prefix | `{"Error": "<line>:<column>: invalid address for field: protocol.CanWithdrawUnfreezeAmountRequestMessage.owner_address"}` |
| POST | `visible=false` and the address cannot be decoded as hex | `{"Error": "<line>:<column>: INVALID hex String"}` |
| POST | Other protobuf field decoding error | `{"Error": "<decoder message>"}` |
| GET / POST | Unexpected server error | `{"Error": "internal server error"}` |
