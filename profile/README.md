<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sama-fi/.github/HEAD/profile/logo-dark.svg">
  <img alt="SAMA" src="https://raw.githubusercontent.com/sama-fi/.github/HEAD/profile/logo-light.svg" width="280">
</picture>

### Find the other side of your rebalance.

**Wallet-to-wallet matching for tokenized stocks on Solana.**

[Website](https://samafi.xyz) &nbsp;·&nbsp; [App](https://app.samafi.xyz) &nbsp;·&nbsp; [Docs](https://docs.samafi.xyz)

[![Solana](https://img.shields.io/badge/Solana-devnet-000000?logo=solana&logoColor=white)](https://explorer.solana.com/address/DS2jsGXHzJGdovHDCzMBjDeNY3UHBX9jA9icwxjiLTxm?cluster=devnet)
![Anchor](https://img.shields.io/badge/Anchor-Rust-363636?logo=rust&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)

</div>

---
<img width="1448" height="959" alt="Group 1" src="https://github.com/user-attachments/assets/21174e1c-1541-4cb6-aa15-35a4cfa995e9" />

<img width="1600" height="900" alt="X Post — Rebalance in one tap" src="https://github.com/user-attachments/assets/6329ef13-c854-41eb-982f-66794c0dedfc" />
<img width="1600" height="900" alt="X Post — 0 00% price impact" src="https://github.com/user-attachments/assets/0e666bf3-2a7a-4234-beb7-8c994472a758" />


## What is SAMA?

When you rebalance your portfolio, you usually trade against a liquidity pool and pay its fees. But often someone else wants to make the exact opposite trade.

**SAMA finds that person.** It matches your rebalance with others heading the other way, even across three or four wallets, and swaps directly between you. What matches skips the pool entirely.

*"SAMA" means "the same" and "together" in Indonesian.*

## Why it matters

Tokenized US stocks (xStocks) now trade on Solana, but many of them trade in thin pools, and every wallet that rebalances pays the pool on its own. Even when two people want opposite trades, they never find each other, so both pay the pool.

## How it works

1. **Sign in** with your email (you get an embedded Solana wallet) or connect Phantom, Solflare or Backpack.
2. **Set your target mix.** Pick a preset or choose your own percentages.
3. **Pick a Circle.** A Circle is a pair of tokens, such as NVDAx and USDC. Everyone who wants to trade that pair meets there, so opposite trades find each other. You can also open a new Circle for a $1 fee.
4. **Place your order.** One signature approves exactly the amount you sell and seals the order in the open round. Nothing leaves your wallet yet.
5. **Match.** When the round closes, SAMA matches opposite orders, including loops of up to four wallets, and settles them in **one transaction**: either every transfer happens or none does.
6. **Decide what's left.** Anything that found no match can go to the next round or fill on Jupiter within the price limit you set.

**A simple example.** Rina wants to swap TSLAx for NVDAx, Dimas wants NVDAx for GOOGLx, and Sari wants GOOGLx for TSLAx. No two of them fit, but together they form a loop. SAMA settles all three trades directly between them, and nobody pays the pool.

## What you can do in SAMA

- **See your portfolio live.** Balances are read straight from Solana, with the gap to your target shown in dollars.
- **Rebalance in one review.** See every trade, the total traded and the price guard before you sign.
- **Browse Circles and markets.** Each stock has its own page with price chart, 24-hour volume and the Circles it trades in.
- **Open your own Circle.** Pay a $1 fee on-chain, and the Circle page shows who created it.
- **Explore the chain.** The built-in explorer shows rounds, wallets and transfers.
- **Keep your history.** Swaps, rebalances, transfers and faucet claims appear in Activity.
- **Use it your way.** Mobile-first, light and dark mode.

## Devnet and test tokens

SAMA currently runs on **Solana devnet**. The tokens are test tokens with no real value, and a **Devnet** badge in the top bar always shows which network you are on.

You can get free test tokens from the in-app **Faucet**. It gives a small amount per token, protected by a human check (Cloudflare Turnstile) and per-wallet limits. For more, write to support@samafi.xyz.

## Getting started

You need:
- An email address, or a Solana wallet such as Phantom, Solflare or Backpack.
- A little devnet SOL for network fees, and test tokens from the Faucet.

**[Open the app →](https://app.samafi.xyz)**

## Safety and trust

- **Non-custodial.** SAMA never holds your tokens and never sees your keys. Tokens move straight from wallet to wallet.
- **Exact approvals.** An order approves only the amount you sell, nothing open-ended, and it expires.
- **All or nothing.** A matched ring settles completely or not at all.
- **Price guard.** Fills are limited to a band around the reference price.
- **Open program.** The SAMA program on devnet is [`DS2j…LTxm`](https://explorer.solana.com/address/DS2jsGXHzJGdovHDCzMBjDeNY3UHBX9jA9icwxjiLTxm?cluster=devnet).

## Questions

<details>
<summary><b>What if nobody matches my trade?</b></summary>
Nothing moves, and that's a valid result. Only the part that finds an opposite order is sent. The rest stays in your wallet and can go to the next round or to Jupiter.
</details>

<details>
<summary><b>Do I pay fees?</b></summary>
The matched part pays no pool fee, spread or price impact. You pay normal Solana network fees in SOL. Opening a new Circle costs $1.
</details>

<details>
<summary><b>Can SAMA move my money?</b></summary>
No. You approve the exact amount of each order. Without your signature nothing is sent.
</details>

<details>
<summary><b>Is SAMA audited?</b></summary>
Not yet. SAMA is early-stage and runs on devnet only.
</details>

<details>
<summary><b>Is this investment advice?</b></summary>
No. SAMA coordinates the trades you choose. It gives no investment advice.
</details>

## Status

SAMA is early-stage. The program and app run on Solana devnet with test tokens. A mainnet launch needs an external audit first.

## Links

| | |
|---|---|
| **Website** | [samafi.xyz](https://samafi.xyz) |
| **App** | [app.samafi.xyz](https://app.samafi.xyz) |
| **Guide** | [docs.samafi.xyz](https://docs.samafi.xyz) |
| **Code** | [sama-frontend](https://github.com/sama-fi/sama-frontend) · [sama-backend](https://github.com/sama-fi/sama-backend) |

---

<div align="center">

Built by **NGDKLabs**

</div>
