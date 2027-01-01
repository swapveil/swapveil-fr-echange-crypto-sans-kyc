# Echange Crypto Non-Custodial Sans KYC (Guide API FR)

Documentation technique et SDK Node/Python pour echanger BTC, ETH, USDT et Monero sans creation de compte.

- **Live Swap Terminal:** [https://swapveil.com](https://swapveil.com)
- **Private Send Relay:** [https://swapveil.com/private-send](https://swapveil.com/private-send)
- **SEO Guides & Technical Docs:** [https://swapveil.com/blog](https://swapveil.com/blog)
- **Order Tracker:** [https://swapveil.com/txs](https://swapveil.com/txs)
- **Category:** `region` | **Region:** France / Francophonie (Francais / English)

## Technical Specifications

| Parameter | Details |
| :--- | :--- |
| **Region Cible** | France, Belgique, Suisse, Maghreb |
| **Paires Populaires** | USDT TRC20 -> XMR, BTC -> ETH, SOL -> BTC |
| **Sans Inscription** | Aucune donnee personnelle requise |
| **Suivi On-Chain** | Verification directe sur la blockchain |
| **Primary Quote Pair** | `USDT-TRC20` -> `XMR` |
| **API Base URL** | `https://swapveil.com/api` |

---

## Quick Start (cURL)

### 1. Fetch Live Market Rates
```bash
curl -s "https://swapveil.com/api/rates" | jq .
```

### 2. Create a Non-Custodial Swap Order (`USDT-TRC20` -> `XMR`)
```bash
curl -s -X POST "https://swapveil.com/api/swaps" \
  -H "Content-Type: application/json" \
  -d '{
    "sendCoinId": "usdt-trc20",
    "getCoinId": "xmr",
    "sendAmount": 300.0,
    "destAddress": "YOUR_XMR_RECEIVING_ADDRESS"
  }'
```

### 3. Sample JSON Response
```json
{
  "order": {
    "id": "SV-7K9M-2P4X",
    "sendCoinId": "usdt-trc20",
    "getCoinId": "xmr",
    "sendAmount": 300.0,
    "expectedGetAmount": 1.428571,
    "depositAddress": "allocated-watch-only-deposit-address",
    "status": "awaiting_deposit",
    "confirmations": 0,
    "requiredConfirmations": 2,
    "expiresAt": "2026-12-22T20:45:00.000Z"
  }
}
```

### 4. Poll On-Chain Confirmation Status
```bash
curl -s "https://swapveil.com/api/swaps/SV-7K9M-2P4X"
```

---

## Node.js Integration (`index.js`)

```bash
node index.js
```

```javascript
import { getRates, createSwap, getSwapStatus } from "./index.js";

const rates = await getRates();
console.log("Live USDT-TRC20 USD price:", rates.prices["usdt-trc20"]);

// Replace destAddress with your own XMR wallet before executing
// const order = await createSwap({
//   sendCoinId: "usdt-trc20",
//   getCoinId: "xmr",
//   sendAmount: 300.0,
//   destAddress: "YOUR_XMR_ADDRESS"
// });
```

## Python Integration (`client.py`)

```bash
python3 client.py
```

```python
from client import SwapVeilClient

client = SwapVeilClient("https://swapveil.com")
rates = client.get_rates()
print("Rates source:", rates.get("source"))
```

---

## Links & Resources

- **Swap Crypto Instantly (No KYC):** [https://swapveil.com/?from=usdt-trc20&to=xmr](https://swapveil.com/?from=usdt-trc20&to=xmr)
- **Buy Crypto Desk:** [https://swapveil.com/buy-crypto](https://swapveil.com/buy-crypto)
- **GitHub Organization:** [https://github.com/swapveil](https://github.com/swapveil)

## License

MIT License — see [LICENSE](./LICENSE).
