<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sama-fi/.github/HEAD/profile/logo-dark.svg">
  <img alt="SAMA" src="https://raw.githubusercontent.com/sama-fi/.github/HEAD/profile/logo-light.svg" width="280">
</picture>

### Don't swap alone.

**Swap tokenized stocks and rebalance your portfolio on Solana, matched wallet to wallet.**


[Website](https://samafi.xyz) &nbsp;·&nbsp; [App](https://app.samafi.xyz) &nbsp;·&nbsp; [Docs](https://docs.samafi.xyz)
[![Solana](https://img.shields.io/badge/Solana-devnet-000000?logo=solana&logoColor=white)](https://explorer.solana.com/address/DS2jsGXHzJGdovHDCzMBjDeNY3UHBX9jA9icwxjiLTxm?cluster=devnet)
![Anchor](https://img.shields.io/badge/Anchor-Rust-363636?logo=rust&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)

</div>

---
<img width="1600" height="900" alt="X Post — iPhone duo 16_9" src="https://github.com/user-attachments/assets/1918c6a1-c560-4b3c-8cf3-91496456820f" />

<img width="1448" height="959" alt="Group 1" src="https://github.com/user-attachments/assets/21174e1c-1541-4cb6-aa15-35a4cfa995e9" />

<img width="1600" height="900" alt="X Post — Rebalance in one tap" src="https://github.com/user-attachments/assets/6329ef13-c854-41eb-982f-66794c0dedfc" />
<img width="1600" height="900" alt="X Post — 0 00% price impact" src="https://github.com/user-attachments/assets/0e666bf3-2a7a-4234-beb7-8c994472a758" />


## What is SAMA?

A normal swap trades against a pool, and you pay the pool's spread and price impact. Often another wallet is making the opposite trade at the same moment, but the two of you never meet.

**SAMA matches those wallets with each other first**, at one shared reference price, and the Solana program moves the tokens directly between them. Only the part that finds no match is left for a market.

*The name is Indonesian. "Sama" means "the same", and "bersama" means "together": two wallets that hold the same stocks but trade in opposite directions settle together.*

## Why it matters

Moving from one tokenized stock to another usually goes through a pool and a stablecoin. Each hop costs a pool fee, price impact and a network fee. A rebalance is a set of sells and buys, so you pay those costs several times over. Many tokenized-stock pools are thin, so price impact adds up quickly.

## How it works

1. **Sign in.** Use an email or social account, and SAMA creates an embedded Solana wallet for you. Or connect your own wallet, such as Phantom, Solflare or Backpack. SAMA never asks for your seed phrase or private key.
2. **Get test tokens.** Claim test USDC and stock tokens from the in-app **Faucet**. Keep a little Devnet SOL for network fees.
3. **Swap or rebalance.** Use **Swap** when you know what to sell and what to receive. Use **Rebalance** when you have a target mix: SAMA waits until a holding drifts out of its band, then proposes the orders that close the gap.
4. **Sign the order.** One transaction approves exactly the amount you sell and places the order in the current round, together with the minimum you accept. Your tokens stay in your wallet.
5. **Match and settle.** Rounds last about 30 seconds. When a round ends, SAMA looks for orders that fit together at one reference price, including rings of up to four wallets. Each ring settles in **one atomic transaction**.
6. **Finish the rest.** If only part of your order matched, the rest is a leftover. Place a new order in a later round, or use **Swap the rest** to finish it in one transaction you sign yourself.

**Example.** Rina sells TSLAx for NVDAx, Dimas sells NVDAx for GOOGLx, and Sari sells GOOGLx for TSLAx. No two of them fit, but together they close a ring. SAMA settles all three trades in one transaction, directly between their wallets, with no pool involved.

## What you can do

- **Markets.** Look up any token: its price chart, figures and news.
- **Swap.** Exchange one token for another and see your minimum before you sign.
- **Rebalance.** Set a target mix, and get proposed orders when a holding drifts outside its band.
- **Smart advice.** Ask about prices, indicators and news in plain words. It explains and proposes, but it never signs or trades.
- **Circles.** A Circle groups the activity for one pair: 24-hour matched volume, swaps, active wallets and recent matches. You can open a Circle for a pair nobody has started yet, for a one-time $1 fee.
- **Activity and Explorer.** Follow every order, round, ring and transfer.
- **Send and Receive.** Works on mobile, in light and dark mode.

## Safety and trust

- **Non-custodial.** SAMA has no vault and no balance. Tokens move directly from one wallet to the next.
- **Limited approval.** An order approves only the amount you sell. Nothing else in your wallet is approved.
- **Your minimum holds.** The program rejects any settlement that gives you less, scaled down for a partial fill.
- **All or nothing.** Every leg of a ring settles in one transaction. If one leg fails, nothing moves.
- **Price guard.** Every settlement must stay within 5% of the round's CoinGecko reference price (10% while the US stock market is closed).
- **Exits always work.** You can cancel while the round is open, and close an ended or expired order without SAMA's help.
- **You sign every order.** Nothing trades for you, including the AI.
- **Open program.** The SAMA program on Devnet is [`DS2j…LTxm`](https://explorer.solana.com/address/DS2jsGXHzJGdovHDCzMBjDeNY3UHBX9jA9icwxjiLTxm?cluster=devnet).

Some things still depend on trusting SAMA: a keeper posts the prices, the matcher picks the rings, and order details are not private. The [security model](https://docs.samafi.xyz/security/) explains each one.

## Fees

- **Protocol fee:** none at present.
- **Network fees:** normal Solana fees, paid in SOL.
- **Leftover swaps:** the venue's own fee and price impact (a Meteora pool on Devnet, Jupiter on mainnet).
- **New Circle:** a one-time $1 fee.

## Status

SAMA runs on **Solana Devnet**. A **Devnet** badge in the top bar shows which network you are on.

- Tokens are test tokens with no market value.
- Test agents place most of the orders, so volume and Circle figures reflect test traffic, not real demand.
- Orders are limited to between $1 and $10,000 on Devnet.
- The settlement program has **not been externally audited**. Mainnet needs its own deployment, real asset mints, an audit and a multisig.

Read [Limits and honest status](https://docs.samafi.xyz/limitations/) before relying on any number you see.

## Getting started

You need:
- An email or social account, or a Solana wallet such as Phantom, Solflare or Backpack.
- A little Devnet SOL from the [Solana faucet](https://faucet.solana.com/), and test tokens from the SAMA Faucet.

The Faucet has a human check, and each token has its own 24-hour cooldown plus daily limits.

**[Open the app →](https://app.samafi.xyz)** &nbsp;·&nbsp; **[Follow the quickstart →](https://docs.samafi.xyz/quickstart/)**

## Questions

<details>
<summary><b>What if nobody matches my trade?</b></summary>

Nothing moves, and your tokens stay in your wallet. That is a valid result, not an error. An order settles only in the round it was placed in, so you can place a new order in a later round, or finish a partial fill with **Swap the rest**.
</details>

<details>
<summary><b>Do I pay fees?</b></summary>

SAMA currently charges no protocol fee. You pay Solana network fees in SOL. A leftover swap pays the venue's fee and price impact, and opening a new Circle costs a one-time $1.
</details>

<details>
<summary><b>Can SAMA take my tokens?</b></summary>

No. The program can move only the amount you approved, and only inside a settlement that gives you at least your minimum.
</details>

<details>
<summary><b>Are my orders private?</b></summary>

No. The token you sell and the amount are public on chain, and the operator sees every order detail.
</details>

<details>
<summary><b>Is SAMA audited?</b></summary>

Not yet. SAMA is early-stage and runs on Devnet only.
</details>

<details>
<summary><b>Is this investment advice?</b></summary>

No. SAMA coordinates the trades you choose, and Smart advice only explains and proposes. Neither gives investment advice. SAMA is not available in restricted regions.
</details>

## Links

| | |
|---|---|
| **Website** | [samafi.xyz](https://samafi.xyz) |
| **App** | [app.samafi.xyz](https://app.samafi.xyz) |
| **Docs** | [docs.samafi.xyz](https://docs.samafi.xyz) · [How matching works](https://docs.samafi.xyz/matching/) · [Security model](https://docs.samafi.xyz/security/) |
| **Code** | [sama-frontend](https://github.com/sama-fi/sama-frontend) · [sama-backend](https://github.com/sama-fi/sama-backend) |
| **Support** | [support@samafi.xyz](mailto:support@samafi.xyz) |

---

<div align="center">

Built by **NGDKLabs**

</div>
