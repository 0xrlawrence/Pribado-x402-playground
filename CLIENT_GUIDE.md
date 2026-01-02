# Client Integration Guide

Integrating with a Pay-Per-Request API requires handling the `402 Payment Required` lifecycle. This logic ensures you only pay when necessary and that every payment is fresh and unique.

## The Payment Flow

1.  **Request**: Client sends a request **without** payment.
2.  **Challenge (402)**: Server responds with `402 Payment Required` and pricing instructions (Receiver Address, Amount, Asset).
3.  **Sign**: Client constructs a Solana Transaction, signs it, and encodes it into an `X-Payment` header.
4.  **Retry**: Client resends the request **with** the `X-Payment` header.
5.  **Success (200)**: Server broadcasts the transaction and fulfills the request.

## JavaScript Example (Node.js)

Here is a minimal function to handle the 402 flow using `@solana/web3.js`.

```javascript
const { Connection, Transaction, SystemProgram, PublicKey, Keypair, sendAndConfirmTransaction } = require('@solana/web3.js');
const bs58 = require('bs58');
const fetch = require('node-fetch');

// Configuration
const PRIVATE_KEY_BASE58 = "YOUR_WALLET_PRIVATE_KEY";
const TARGET_URL = "https://x402.pribado.dev/v1/anthropic/chat/completions";

async function makePaidRequest(payload) {
    // 1. Initial Request (Probe)
    let response = await fetch(TARGET_URL, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json', 'x-api-key': 'priv_YOUR_KEY' },
        body: JSON.stringify(payload)
    });

    if (response.status === 402) {
        // 2. Extract Payment Instruction
        const instructions = await response.json();
        const { amount, payTo } = instructions.accepts[0]; // e.g., amount="1000", payTo="..."

        console.log(`Payment Required: ${amount} Lamports to ${payTo}`);

        // 3. Construct Transaction
        const connection = new Connection('https://api.devnet.solana.com', 'confirmed');
        const wallet = Keypair.fromSecretKey(bs58.decode(PRIVATE_KEY_BASE58));

        const transaction = new Transaction().add(
            SystemProgram.transfer({
                fromPubkey: wallet.publicKey,
                toPubkey: new PublicKey(payTo),
                lamports: parseInt(amount), // 1000 micro-USDC (treated as Lamports for simplicity in this demo)
            })
        );
        
        transaction.recentBlockhash = (await connection.getLatestBlockhash()).blockhash;
        transaction.feePayer = wallet.publicKey;
        
        // 4. Serialize & Encode
        transaction.sign(wallet);
        const txBase64 = transaction.serialize().toString('base64');
        
        // Create X-Payment Header
        const paymentData = {
            network: 'solana:devnet',
            from: wallet.publicKey.toBase58(),
            payload: { transaction: txBase64 }
        };
        const xPaymentHeader = Buffer.from(JSON.stringify(paymentData)).toString('base64');

        // 5. Retry with Payment
        response = await fetch(TARGET_URL, {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
                'x-api-key': 'priv_YOUR_KEY',
                'X-Payment': xPaymentHeader
            },
            body: JSON.stringify(payload)
        });
    }

    return await response.json();
}
```

## Security Best Practices
*   **Sign Client-Side**: Never send your private key to the server. Always sign transactions locally.
*   **Check Auth First**: If you receive a `401 Unauthorized`, your key is invalid. Do **NOT** sign a transaction for a 401 response; the server will reject it anyway, but it's safer to stop immediately.
*   **Fresh Blockhash**: ensuring your transaction uses a strictly recent blockhash prevents replay attacks.
