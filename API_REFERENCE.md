# x402 API Reference

Base URL: `https://x402.pribado.dev`

All endpoints on this server follow the **x402 Protocol**. Authenticated requests must include a valid **X-Payment** header containing a signed Solana transaction.

---

## 💎 Pricing Model

Choose your payment model:

### Pay-Per-Call
| Network | Amount | Asset |
| :--- | :--- | :--- |
| **Solana Devnet** | 100 micro (0.0001 USDC) | USDC |
| **Ethereum Sepolia** | ~0.0001 ETH | Native ETH |
| **Base Sepolia** | ~0.0001 ETH | Native ETH |

### Subscription (Recommended for Heavy Users)
| Plan | Price | Duration | Access |
| :--- | :--- | :--- | :--- |
| **Unlimited** | $1 USDC | 24 hours | Unlimited API calls |

> **Tip**: If you make more than 10,000 calls/day, the subscription is more cost-effective!

---

## 🤖 AI Proxy
### Create Chat Completion
Proxies the request to Anthropic (Claude) guarding your identity.

*   **Endpoint**: `POST /v1/anthropic/chat/completions`
*   **Auth**: `x-api-key: <priv_key>`
*   **Payment**: Required (0.001 USDC)

**Example Request:**
```bash
curl -X POST "https://x402.pribado.dev/v1/anthropic/chat/completions" \
  -H "Content-Type: application/json" \
  -H "x-api-key: priv_YOUR_KEY" \
  -H "X-Payment: <SIGNED_SOLANA_TX_BASE64>" \
  -d '{
    "model": "claude-3-haiku-20240307",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

---

## 🔑 Key Management

### List My Keys
Returns all `priv_` keys associated with your paying Solana Wallet.

*   **Endpoint**: `GET /v1/keys`
*   **Auth**: Verified via `X-Payment` signer address.
*   **Payment**: Required (0.001 USDC)

**Example Request:**
```bash
curl -X GET "https://x402.pribado.dev/v1/keys" \
  -H "X-Payment: <SIGNED_SOLANA_TX_BASE64>"
```

**Response:**
```json
{
  "owner": "77LB...DT5S",
  "count": 2,
  "keys": [
    { "key": "priv_abc...", "provider": "anthropic", "createdAt": "..." },
    { "key": "priv_def...", "provider": "anthropic", "createdAt": "..." }
  ]
}
```

---

### Revoke Single Key
Permanently deletes a specific `priv_` key. Future requests with this key will return `401 Unauthorized` and will **not** charge you.

*   **Endpoint**: `DELETE /v1/revoke`
*   **Auth**: `x-api-key: <priv_key>` (The key to revoke)
*   **Payment**: Required (0.001 USDC)
*   **Note**: Requires both the key (for identification) and payment (for processing).

**Example Request:**
```bash
curl -X DELETE "https://x402.pribado.dev/v1/revoke" \
  -H "x-api-key: priv_TO_DELETE" \
  -H "X-Payment: <SIGNED_SOLANA_TX_BASE64>"
```

---

### Revoke All Keys
Panic button. Deletes **ALL** `priv_` keys associated with your paying wallet.

*   **Endpoint**: `DELETE /v1/revoke/all`
*   **Auth**: Verified via `X-Payment` signer address.
*   **Payment**: Required (0.001 USDC)

**Example Request:**
```bash
curl -X DELETE "https://x402.pribado.dev/v1/revoke/all" \
  -H "X-Payment: <SIGNED_SOLANA_TX_BASE64>"
```

---

## ⚠️ Error Codes

| Status Code | Description | Action |
| :--- | :--- | :--- |
| `200 OK` | Success | Transaction processed, request fulfilled. |
| `401 Unauthorized` | Invalid/Revoked/Expired Key | Do not retry. Key is invalid or older than 24h. Provision a new key. |
| `402 Payment Required` | Missing/Invalid Payment | Sign the challenge and retry with `X-Payment`. |
| `500 Internal Error` | Upstream Failure | Check provider status. You *may* have been charged if the tx was broadcast. |
