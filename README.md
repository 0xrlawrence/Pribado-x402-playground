# Pribado x402 Protocol

> **Privacy-preserving AI Proxy backed by Solana Micropayments.**

Pribado x402 is a "Pay-Per-Request" proxy server that shields your identity and API keys from AI providers. By decoupling your payment identity (Solana Wallet) from your usage identity (`priv_` key), you gain enhanced privacy and granular control over your AI consumption.

## 🌟 Features

*   **Shielded Identity**: Use `priv_` keys to interact with AI providers. Your real API key is encrypted and stored securely on the server.
*   **Pay-Per-Request**: No subscriptions. Pay exactly **0.001 USDC** per request using Solana Devnet micropayments.
*   **Revocable**: Instantly revoke a `priv_` key (or all keys) to cut off access, without changing your underlying API credentials.
*   **Auth-First Security**: Invalid or revoked keys are rejected immediately (401 Unauthorized) *before* asking for payment, ensuring you never pay for failed requests.

## 🚀 Quick Start

### 1. Provision a Shielded Key
To get started, you need to exchange your Real API Key (e.g., Anthropic `sk-ant-...`) for a Shielded Pribado Key (`priv_...`). This costs **0.001 USDC**.

**Node.js Client:**
```bash
# Set your Credentials
export PRIBADO_KEY="" # Leave empty to provision new
export PRIVATE_KEY="<YOUR_SOLANA_WALLET_PRIVATE_KEY_BASE58>" 
export TEST_API_KEY="<YOUR_REAL_ANTHROPIC_KEY>"

# Run the client
node client-provision.js
```
*Response:*
```json
{
  "pribado": {
    "proxyKey": "priv_822d4ab74a3d616482404d7a4b205b5b",
    "isNew": true,
    "message": "Save this proxyKey! Use it instead of your raw API key for future requests."
  }
}
```

### 2. Make a Shielded Request
Use your `priv_` key to chat. Every request requires a fresh **0.001 USDC** signed transaction.

```bash
export PRIBADO_KEY="priv_822d4ab7..."
node client-chat.js
```

## 📚 Documentation

*   [**API Reference**](./API_REFERENCE.md): Full list of endpoints, pricing, and error codes.
*   [**Client Integration**](./CLIENT_GUIDE.md): How to build an x402-compliant client and sign headers.
*   [**Security Model**](./SECURITY.md): How we protect your data and payment logic.

## 🌐 Dashboard

Visit the live explorer to view network stats and your transaction history:
**[https://x402.pribado.dev](https://x402.pribado.dev)**
