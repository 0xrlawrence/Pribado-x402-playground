# Security Model

Pribado x402 is designed to maximize privacy and minimize attack surface.

## 🛡️ Shielded Identity

Traditional APIs link every request to your Credit Card and Identity. x402 decouples this:

1.  **Provisioning Phase**: You exchange your Real Identity (API Key) for a **Shielded Key** (`priv_...`).
    *   The server stores `Hash(RealKey) -> ShieldedKey`.
    *   The server stores `ShieldedKey -> RealKey` (Encrypted at rest).
    
2.  **Usage Phase**: You proceed to use the API using only the `priv_` key.
    *   Your Solana Wallet pays 0.001 USDC per request.
    *   **The AI Provider (e.g. Anthropic) only sees the Server's IP and the Server's Shared API Key.** They do NOT see your Wallet Address or your Original API Key (if using a shared pool).
    
This creates a **firewall** between your financial identity (Solana) and your data consumption identity (AI Provider).

## 🔒 Auth-First Architecture

To protect you from wasting money, the server implements strict **"Auth-First"** logic:

1.  **Incoming Request**: Checks for `priv_` key.
2.  **Validation**: Verifies if `priv_` key exists and is active.
3.  **Authentication**: 
    *   **If Invalid**: Returns `401 Unauthorized`. **No Payment Requested.**
    *   **If Valid**: Proceed to Step 4.
4.  **Payment Challenge**: Server checks for `X-Payment`.
    *   **If Missing**: Returns `402 Payment Required`.
    *   **If Present**: Validates & Broadcasts Transaction.
    
**Result**: You are never charged for a request that would fail due to invalid credentials.

## ⏳ Key Expiration

To further minimize risk, all `priv_` keys are **Ephemeral**.

*   **TTL**: 24 Hours.
*   **Behavior**: Keys automatically expire 24 hours after creation.
*   **Renewal**: To continue using the service, you must provision a new key (Cost: 0.001 USDC).

This ensures that even if a key is leaked, the exposure window is strictly limited.

## 🚫 Revocation

If you suspect a `priv_` key is compromised:
1.  Call `DELETE /v1/revoke` (Cost: 0.001 USDC).
2.  The server securely erases the mapping from memory and disk.
3.  The `priv_` key becomes useless immediately.
4.  Standard attempts to use it will result in `401 Unauthorized` (Free), effectively neutralizing the threat.
