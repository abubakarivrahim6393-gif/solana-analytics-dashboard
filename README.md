# SafeSol - Check Any Solana Token Before You Buy

Many people lose money buying fake Solana tokens. SafeSol solves this.

Paste any Solana token address, SafeSol checks it and gives a Safety Score out of 100.

## Live Demo
https://abubakarivrahim6393-gif.github.io/solana-analytics-dashboard/

## How It Works
- User pastes Solana token address
- SafeSol fetches live price + 7-day chart from CoinGecko API
- Checks Mint Authority, Freeze Authority, Holder Concentration via RugCheck
- Checks Liquidity + Volume via DexScreener
- Calculates SafeSol Score: USDC 88/100 SAFE, SOL 80/100 SAFE, BONK 72/100 SAFE

## CoinGecko API - Core Part
CoinGecko API is core to SafeSol:
- /coins/{id}/market_chart - 7-day price chart
- /simple/price - Live SOL price
- /onchain/networks/solana/tokens - Token info

Data by CoinGecko API.

## Solana Integration
Built for Solana only. Checks Solana on-chain data: Mint Authority, Freeze Authority, Holder Distribution.

## Compare Mode (v9.2)
Compare 2 tokens side by side to see which is safer before you buy.

## How To Run
1. Clone repo
2. Open index.html in browser
3. Paste any Solana address and click Check

No API key in code. No wallet needed.
Built during Long Tail Hackathon, 1-15 Dec 2026.
