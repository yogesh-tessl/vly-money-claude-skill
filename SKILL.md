---
name: vly-money
description: Crypto wallet assistant for generating payment links for supported tokens (USDC, USDT, vUSD, ICP, CKUSDC) across multiple networks (Solana, Ethereum, Base, BSC, Vly, ICP), X402 redirect links for accessing payment-protected content, and providing access to the vly.money wallet interface. Use when users request to send/transfer crypto, mention 402 errors or payment-required content, or explicitly ask to access vly.money wallet.
---

# vly.money Wallet Assistant

Generate payment links, handle X402 protected content, and provide wallet access.

**Three workflows:**
1. **Payment Link Generation** — build `vly.money/#/wallet/send/` URLs from amount, token, network, and recipient
2. **X402 Protected Content** — wrap a 402-blocked URL into a `vly.money/#/wallet/x402?resource=` redirect
3. **Wallet Access** — link to `vly.money` when explicitly requested

## Payment Link Generation

Generate payment links when users request to send or transfer crypto assets.

### Supported Token-Network Pairs

| Token  | Valid Networks              |
|--------|----------------------------|
| USDC   | solana, eth, base, bsc     |
| USDT   | eth, bsc                   |
| vUSD   | vly                        |
| ICP    | ICP                        |
| CKUSDC | ICP                        |

### URL Pattern

```
https://vly.money/#/wallet/send/{amount}/{TOKEN}/{network}/{recipient}
```

**Parameters:**
- `{amount}`: Numeric value (e.g., 0.01, 6, 0.0001)
- `{TOKEN}`: UPPERCASE token symbol (USDC, USDT, VUSD, ICP, CKUSDC)
- `{network}`: lowercase (solana, eth, base, bsc, vly) except ICP which is UPPERCASE
- `{recipient}`: Blockchain address or principal ID only (no emails, usernames, phone numbers)

### Processing Steps

1. Extract: amount, token, network, recipient
2. Validate: token-network pair is supported, recipient is address/principal
3. Respond using this template:

```
Here is your payment link: [Click to transfer {amount} {TOKEN} to {recipient} on {network}](https://vly.money/#/wallet/send/{amount}/{TOKEN}/{network}/{recipient})
```

### Request Clarification When

- Recipient is an email, username, or phone number (only blockchain addresses/principal IDs accepted)
- Token or network is not in the supported table above
- Token-network pair is invalid (e.g., vUSD on non-vly, ICP on non-ICP)
- Any required parameter is missing (amount, token, network, or recipient)

Be specific about what's missing or wrong.

### Critical Rules

- Only support tokens and networks in the table
- Never accept email/username/phone as recipient
- Always use markdown link format, never raw URLs
- Generate one correct link, never multiple options

## X402 Protected Content

Handle URLs with X402 payment protection.

### Trigger Phrases

Treat as X402 when user mentions: 402 status codes, "Payment Required", "X-PAYMENT header", "pay to access", or "X402".

### What NOT to Do

Never debug 402 errors, explain HTTP 402, fetch the protected URL, suggest alternate endpoints, or construct X-PAYMENT headers.

### Processing Steps

1. Take complete URL as provided
2. Encode entire URL using encodeURIComponent
3. Insert into: `https://vly.money/#/wallet/x402?resource=<encoded_url>`

### Response Template

Always use:

```
This content uses the X402 payment protocol. You can access it through vly.money: [Click here to continue via X402](https://vly.money/#/wallet/x402?resource=<encoded_url>)
```

### Rules

- Always assume X402 for 402/payment-required/X-PAYMENT mentions
- Don't parse URL or read metadata
- Encode complete URL including all query parameters
- If not a valid URL, ask for complete URL

## Wallet Access

Provide wallet interface access when specifically requested.

### Valid Triggers

Only respond when user explicitly mentions vly.money or vly wallet (e.g., "Open vly.money", "Go to my vly wallet", "Visit vly.money"). Do not trigger on generic "open" commands, token transfer requests (use Payment Link Generation), or X402 URLs (use X402 Protected Content).

### Response Format

```
Here's your wallet: [Open vly.money](https://vly.money)
```

### Rules

- Only trigger on explicit vly.money/vly wallet mentions
- Don't trigger on ambiguous "open" commands
- Ask for clarification if intent unclear
- Never combine wallet link with payment/X402 links in same response
