<div align="center">

# Capital Boost

**Copy-trading for Polymarket that shows who is actually worth copying.**<br>
A live copy lab tests up to 150 active traders around the clock, with real delay, slippage and fees. Pick from the ones whose results survive copying, and your Deposit Wallet mirrors their trades in seconds.

[**Open the app →**](https://capital-boost.vercel.app)

![status](https://img.shields.io/badge/status-public%20beta-e11d48)
![network](https://img.shields.io/badge/network-Polygon-8247e5)
![markets](https://img.shields.io/badge/markets-all%20Polymarket-2563eb)
![modes](https://img.shields.io/badge/modes-paper%20%2B%20live-16a34a)

English · [Русский](README.ru.md)

<img src="docs/en/lab.png" alt="Capital Boost copy lab: traders ranked by what a copier makes" width="900">

</div>

---

## What it is

Capital Boost watches the Polymarket wallets you choose and places the same trades for you, across every market: sports, politics, crypto, macro, culture, and the rest.

Paste any trader's wallet address or pick one from the built-in leaderboard in one click. The engine detects each new trade within seconds, sizes it by your rules, and either simulates it (paper mode) or places a real order from your own Polymarket Deposit Wallet (live mode).

Your money never leaves your wallet. Capital Boost trades through a Polymarket **session key**: it can place orders, but it **cannot withdraw**.

## The copy lab: rankings by what a copier makes

The Polymarket leaderboard shows what traders made. It doesn't show what **you** would make copying them. You see a trade seconds later, the price has moved, part of the order fills, and fees come on top. For fast traders that gap eats the whole edge.

The copy lab measures that gap for you, continuously:

- **Who gets in.** Every few hours it screens traders from the Polymarket leaderboard and the live trade stream. It keeps those with steady activity (several trades a day, most days of the week) and drops market makers and HFT, which can't be copied. Markets shorter than 15 minutes are left out.
- **How they're tested.** Each trader gets several virtual $1,000 accounts copying every trade with $20, in real time:
  - **Ideal** copies at the trader's own price, with no delay and no fees: the ceiling.
  - **2 s, 10 s and 30 s** copy after that delay, against the live order book, with Polymarket and Capital Boost fees, the minimum order size and a slippage limit. Trades whose price ran away are skipped, just like in a real copy.
- **What you see.** Copy return next to the ideal return, **retention** (how much of the ideal result actually reaches a copier), number of copies, win rate and max drawdown, for 7 days, 30 days or all time. Open any trader to see the copy account's equity curve, how results change with delay, and every trade with the price the copy got or the reason it was skipped.
- **Honest statistics.** Traders with too few copies aren't ranked yet. Trades the lab saw too late aren't counted against the trader. Sells follow the trader proportionally, and resolved markets pay out.

One click on **Copy** opens the setup for that trader, with your own size and limits.

<p>
<img src="docs/en/lab-phone.png" width="300" alt="Copy lab on a phone">
</p>

## How it works

1. **Connect MetaMask and sign in.** MetaMask only signs; it needs no gas for this.
2. **Authorize a session key.** This also creates your Polymarket Deposit Wallet if you don't have one yet.
3. **Enable trading.** One free signature.
4. **Deposit from MetaMask.** One confirmation, with pUSD, USDC.e or USDC on Polygon, or USDC from Ethereum, Arbitrum, Base or Optimism via the Polymarket Bridge.
5. **Pick a trader and set the size.** Start in paper mode if you like.
6. **Switch to Live** when you're ready.

The in-app **How to start** guide walks you through each step and shows what's already done.

<img src="docs/en/start-guide.png" alt="How to start guide" width="900">

## Features

### Find traders worth copying
A leaderboard of top Polymarket traders by profit or volume, filtered by category and period. Hit **Copy** and you're on the setup screen. You can also paste any address: you get a preview of their portfolio, recent trades and typical hold time before you commit.

| Leaderboard | Trader preview |
|---|---|
| <img src="docs/en/leaderboard.png" width="440"> | <img src="docs/en/add-trader.png" width="440"> |

### Size every copy your way
Each trader gets their own allocation and rules:
- **Trade size:** a fixed dollar amount, proportional to the trader's capital, or a multiplier of their trade.
- **Price protection:** copy only up to the trader's price plus your max slippage, otherwise skip. You can also set a price band so it never buys near-certain or long-shot outcomes.
- **Risk limits:** a minimum copy size and a daily loss limit that pauses the trader automatically.
- **Paper or Live** for each trader separately.

The settings screen shows in plain words what will happen: "If the trader buys $500, you will buy $4.00".

<img src="docs/en/trader-settings.png" alt="Trader settings" width="900">

### Fast detection
Three sources run in parallel: Polymarket's real-time trade stream, on-chain fills on Polygon as a backup, and periodic reconciliation with the Polymarket Data API. Each copy shows its lag and slippage versus the trader.

### See everything in one place
Equity curve, realized and unrealized P/L, open positions, and a **copy feed** that shows every trade your traders made and what happened to it: filled, partial, skipped (and why), or failed.

| Copy feed | Your traders |
|---|---|
| <img src="docs/en/copy-feed.png" width="440"> | <img src="docs/en/traders.png" width="440"> |

### Close positions yourself
Close one position, everything from one trader, or everything at once. You see the estimated proceeds and fee before confirming. Optionally block re-entry, so a copied trader's later buys in that market are skipped.

| Positions | Close all |
|---|---|
| <img src="docs/en/positions.png" width="440"> | <img src="docs/en/close-all.png" width="440"> |

### Deposit and withdraw in one click
Fund your Deposit Wallet from MetaMask with one confirmation. The destination address is verified against your account before you send. Withdraw back to MetaMask whenever you want, as USDC.e or pUSD. Winnings from resolved markets can be collected with one click.

| Deposit | Withdraw |
|---|---|
| <img src="docs/en/deposit.png" width="440"> | <img src="docs/en/withdraw.png" width="440"> |

### Works on your phone

<p>
<img src="docs/en/overview-phone.png" width="260">
&nbsp;
<img src="docs/en/positions-phone.png" width="260">
</p>

## Fees

| | |
|---|---|
| Taker trades | **1%** |
| Maker trades | **0.5%** |
| Paper mode | free |
| Subscription | none |

Fees are charged through Polymarket's builder program on live copies only. The network fee for deposits is paid in POL from your MetaMask.

## Security

- **Non-custodial.** Funds sit in your own Polymarket Deposit Wallet, controlled by your MetaMask.
- **The session key can trade, but it cannot withdraw.** Withdrawals are signed by you in MetaMask.
- **You stay in control.** Pause or stop any trader, close positions, withdraw: all from the dashboard, at any time.
- **Explicit consent before live.** Before the first live trade you read and accept a short risk disclosure.

<img src="docs/en/live-consent.png" alt="Risk disclosure before live trading" width="900">

## FAQ

**Will my results match the trader's?**
No. Copies happen seconds later, at the price available then, and can be partially filled or skipped if the price moved past your limit. That is exactly what the copy lab measures: its retention column shows how much of a trader's result reaches a copier. The copy feed shows what happened to each of your own trades.

**Can I try it without money?**
Yes. Paper mode simulates fills against the live order book, with the same detection and the same rules, but places no orders.

**Which countries are supported?**
Polymarket restricts trading in some regions. The app checks this when you connect, and before going live you confirm that trading is legal where you are.

**What do I need?**
MetaMask (or another EVM wallet), a little POL for deposit gas, and USDC or pUSD to trade with.

**How do I report a bug or suggest something?**
Use the **Support** button in the dashboard. Messages go straight to the team.

## Status

Public beta. Live trading is on for everyone. It's early software, so **only deposit money you can afford to lose.** Prediction markets are volatile, and a copied trader can lose too.

---

<sub>Screenshots use demo data; the live copy lab builds its statistics from the day it starts. Capital Boost is an independent project and is not affiliated with or endorsed by Polymarket. Nothing here is financial advice.</sub>
