# x402 Curl Cheat Sheet

A quick copy-paste reference for interacting with the x402 Bazaar.
*Note: You must replace `<SIGNED_TX>` and keys with your actual values.*

### 1. Check Server Health
```bash
curl https://x402.pribado.dev/health
```

### 2. Get Payment Requirements (Probe)
```bash
curl -i -X POST https://x402.pribado.dev/v1/anthropic/chat/completions \
  -H "x-api-key: priv_YOUR_KEY" \
  -d '{}'
```
*Expect: `402 Payment Required` header with instructions.*

### 3. Send Chat Request (Paid)
```bash
curl -X POST https://x402.pribado.dev/v1/anthropic/chat/completions \
  -H "Content-Type: application/json" \
  -H "x-api-key: priv_YOUR_KEY" \
  -H "X-Payment: <YOUR_BASE64_PAYMENT_HEADER>" \
  -d '{
    "model": "claude-3-haiku-20240307",
    "max_tokens": 1024,
    "messages": [
      {"role": "user", "content": "Explain quantum physics like I am 5."}
    ]
  }'
```

### 4. List My Keys (Paid)
```bash
curl -X GET https://x402.pribado.dev/v1/keys \
  -H "X-Payment: <YOUR_BASE64_PAYMENT_HEADER>"
```

### 5. Revoke a Key (Paid)
```bash
curl -X DELETE https://x402.pribado.dev/v1/revoke \
  -H "Content-Type: application/json" \
  -H "x-api-key: priv_KEY_TO_REVOKE" \
  -H "X-Payment: <YOUR_BASE64_PAYMENT_HEADER>"
```

### 6. Revoke ALL Keys (Paid - Panic Button)
```bash
curl -X DELETE https://x402.pribado.dev/v1/revoke/all \
  -H "X-Payment: <YOUR_BASE64_PAYMENT_HEADER>"
```
