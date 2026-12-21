# 🪐 OrbitSplit

**Split a group bill, settle everyone in one Stellar transaction.**

Live demo: https://jkislew.github.io/orbitsplit-stellar/ · Stellar **testnet** · Built for **Stellar Hacks: Full Orbit** (Dec 2026)

## The problem

Splitting a bill with friends (*patungan* in Indonesia) usually means one person fronts the money and then chases everyone, or sends N separate transfers and hopes none fail halfway. OrbitSplit turns weighted shares into payment operations inside **one atomic Stellar transaction** — either everybody gets paid, or nobody does.

## What it does

- **One-click judge demo** — creates a testnet wallet, funds it via Friendbot, creates two funded payees, splits 30 XLM 2:1, and settles in a single transaction (~20 seconds, no setup).
- **Weighted shares** — weights make shares proportional; amounts are computed in stroops so they always sum exactly to the total. Quick tip buttons (+5% / +10%).
- **Real Stellar payments** — multi-operation `payment` transaction signed locally with the Stellar JS SDK and submitted to Horizon testnet, with an on-chain text memo.
- **Shareable payment-request links** — the split is encoded in the URL hash; whoever opens the link sees the request pre-filled and can settle it from their own testnet wallet. No backend, no database.
- **On-chain verification** — paste any transaction hash to see ledger, fee, memo and every payment operation, or list your recent payments.
- **Keys never leave the browser.** Testnet only; never paste a mainnet secret into any website.

## How to run

No build step, no dependencies to install. Either:

1. Open the live demo: https://jkislew.github.io/orbitsplit-stellar/ and press **Run the full demo**, or
2. Clone this repo and open `index.html` in a browser (or serve it with any static server, e.g. `python3 -m http.server`).

The Stellar JS SDK is loaded from a CDN (with fallbacks). AI tools assisted in building this project during the hackathon.

## Proof it runs on Stellar testnet

Demo settlement (30 XLM split 20 / 10 in one transaction, 21 Dec 2026):

- Transaction: [`933e09b483fb960d007fb609298b3566c2eb234218c149901c7087d1585c08bf`](https://stellar.expert/explorer/testnet/tx/933e09b483fb960d007fb609298b3566c2eb234218c149901c7087d1585c08bf)
- Payer: `GCL56GE2NHZCMGUVGVF2ZIIQMIMMRVOIHWFVYWM4GGHB7BHLBRAJVE7X`
- Payees: `GAW7WNHGGVJTTBPEZSCSOOWGXXRX2XZQ26ANLVAXIPKC4XWEPVQJFVMS` (20 XLM), `GCHFYBR4WZQBYXM6YBEFAT2VQGCWT5MRTCESSK6RXJ3HZSAV6XFPI2FN` (10 XLM)

## Tech

Single-file vanilla HTML/CSS/JS (`index.html`), Stellar JS SDK, Horizon testnet API, Friendbot. Hosted on GitHub Pages.

## Roadmap

Mainnet with wallet signing (Freighter), USDC/stablecoin splits via path payments, SEP-7 payment URIs, and recurring group pots (arisan) with scheduled rounds.
