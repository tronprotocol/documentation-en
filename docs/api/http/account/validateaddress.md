# /wallet/validateaddress

Validate the format of an address (auto-detects hex / base58check / base64). **Does not query the chain** — only checks encoding + checksum.

- Source: `framework/src/main/java/org/tron/core/services/http/servlets/ValidateAddressServlet.java`
- Method: `GET` / `POST`

## Request parameters

GET reads these fields from URL query parameters; POST reads them from a JSON request body.

| Field | Method | Type | Required | Description |
|---|---|---|---|---|
| `address` | GET | string | Yes | Address to validate; format is detected by length: 42 chars hex / 34 chars base58check / 28 chars base64 |
| `address` | POST | string | No | Address to validate. If omitted, the node returns `result=false` and `message="Invalid address"` |

Example:

```bash
curl --request POST \
     --url https://nile.trongrid.io/wallet/validateaddress \
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '
{ "address": "41dd791d6b49e190062d650e6a23c575510d35f2f9" }
'
```
## Response

| Field | Type | Description |
|---|---|---|
| `result` | bool | Whether the address is valid |
| `message` | string | `Hex string format` / `Base58check format` / `Base64 format` / `Length error` / `Invalid address` |

Response example:

```json
{ "result": true, "message": "Hex string format" }
```

### Error responses

Address validation failures return `result=false` and a `message`. If the node cannot parse the JSON body, it skips address validation.

| Method | Trigger | Response |
|---|---|---|
| GET / POST | Request body exceeds [`node.http.maxMessageSize`](../index.md#request-limits) | HTTP 413 or HTTP 200 with an empty body |
| GET / POST | Address length differs from all three supported lengths | `{"result": false, "message": "Length error"}` |
| GET / POST | Missing address, decoding failure, invalid prefix or bad checksum | `{"result": false, "message": "Invalid address"}` |
| POST | Malformed JSON body | HTTP 200 with an empty body |
