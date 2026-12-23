# Xato — Rules Reference
> Compiled from Xato's own site: the rules page marked "Updated as of December 17, 2026", read live on December 23, 2026.
> The earlier copy of this file followed the page of August 20, 2026; **what changed since then is listed at the end.**
> Inevitrade's funding partner — Craig/Inevitrade partnered with Xato for initial testing, tailored to feedback from the community as the platform matures.
> Not currently an active Christopher account — reference doc, kept ahead of opening one. The waitlist opened in December 2026.
> Source: [xato.com/rules](https://xato.com/rules) · [xato.com](https://xato.com) · [Terms of Use](https://xato.com/terms-of-use)
> Nothing here is advice. Xato's own page and its account records are the authority; this is a reading of them on one day.

---

## What Xato Is

A one-step, single-account evaluation covering stocks, indices, commodities, and crypto together — not a futures-only firm like Apex/TPT/TopOne/Tradeify. All instruments trade as perpetual markets (Hyperliquid is the current reference source; stocks and commodities use Hyperliquid HIP-3 perpetual markets), so trading is available 24/7 including weekends. Balances in both the evaluation and funded stages are simulated — no trader capital is deposited. Funded payouts settle in real USDT (ERC-20, via Fireblocks).

**Important — trading is fully simulated, not routed to a live venue.** Xato's own words: "The trading engine records orders, positions, profit and loss, fees, funding, and account-rule outcomes internally. It does not route or copy trader orders to a live venue." No external venue is the trader's live counterparty and no venue holds trading capital. Hyperliquid is only the **reference source** for prices, instrument info, funding data, and best-bid/offer. Xato can add/remove/change its reference markets or execution model at any time, and prices on an external chart (e.g. TradingView pulling Hyperliquid data) may not match Xato's own terminal exactly — Xato's own account records are what govern program calculations, not the external chart.

**Instruments named on the rules page (Dec 17):** stocks AAPL, AMZN, GOOGL, INTC, META, MSFT, NVDA, TSLA; indices and commodities SP500, XYZ100, GOLD, SILVER, CL; plus crypto.

## Account Sizes, Fees & Core Limits

| Account size | Evaluation fee (Surge or Edge) | Profit target | Max drawdown (static, 6%) | Max daily loss |
|---|---|---|---|---|
| $5,000 | $55 | $500 (10%) | $300 | 3% of cash balance |
| $10,000 | $105 | $1,000 (10%) | $600 | 3% of cash balance |
| $25,000 | $270 | $2,500 (10%) | $1,500 | 3% of cash balance |
| $50,000 | $480 | $5,000 (10%) | $3,000 | 3% of cash balance |
| $100,000 | $960 | $10,000 (10%) | $6,000 | 3% of cash balance |

- **Evaluation stages:** one-step only — no Phase 1/Phase 2 split.
- **Time limit:** none — no minimum or maximum days to pass.
- **Minimum trading days / consistency rule:** none.
- **Daily profit cap:** none on any evaluation. On a **funded** account it depends on the trading plan (next section): none on Surge, 5% of account size on Edge.
- **Leverage:** set automatically to the lower of the provider's maximum for the instrument and Xato's 25x limit. The trader cannot change it. A fill keeps the leverage assigned at that fill.

## Trading Plans: Surge and Edge

Each evaluation is bought on one of two plans. The plan carries over to the funded account and **cannot be changed after purchase**. Fees to buy and all risk rules are the same on both.

| | Surge | Edge |
|---|---|---|
| Maker fee | 0.04% | 0% |
| Taker fee, crypto | 0.04% | 0.03% |
| Taker fee, stocks | 0.04% | 0.01% |
| Taker fee, indices and commodities | 0.04% | 0.001% |
| Daily profit cap | None | 5% of account size, **funded accounts only** |

- A maker fill is a limit order that rested before it filled. A taker fill is a market order, or a limit order that filled as soon as it was placed.
- The fee is charged on the notional of each opening and each closing fill. When Xato closes a position automatically, the taker rate applies.
- **Edge's daily profit cap:** reached when equity reaches the balance at the start of the trading day plus 5% of the account size. Open and pending orders are canceled, positions closed at the mark price with closing fees, and trading is disabled until the 00:30 UTC reset. **Reaching the cap is not a breach.** Payouts that day move the level the same way they move the daily-loss floor.
- Perpetual funding is variable and simulated, credited or deducted at the instrument's interval (hourly on the currently enabled Hyperliquid markets).

## Drawdown & Daily Loss Mechanics

- **Max drawdown is static**, not trailing — fixed at 6% of the original account size for the life of the account (evaluation and the funded account that follows). A payout does not move this floor.
- **Daily loss is 3% of the cash balance at 00:30 UTC**, recalculated every day. Cash balance excludes unrealized profit and loss. Xato's example: a cash balance of $105,000 at 00:30 UTC gives a floor of $101,850 until the next reset. So the allowance **varies with the balance**; it is not a fixed dollar amount from the original size.
- On a funded account, a payout debit lowers that day's daily-loss floor by the amount debited (a reversal raises it); the next reset uses the actual cash balance.
- Both limits apply continuously and at the same time, and **unrealized P&L counts toward both**. The thresholds are inclusive: reaching a floor is a breach. Fees, funding and slippage count, so a price-only calculation can leave less room than it seems.
- On a breach: open and pending orders are canceled, positions closed at the mark price, and the account is permanently disabled. On a funded account all profit not yet paid out is lost (see Payouts for the two exceptions).
- **No per-position liquidation price.** Equity is shared across positions. An order that adds exposure is refused if projected equity after the fill and its opening fee would reach either floor, even when margin is available.

## Passing & Funded Transition

Passing is automatic: once live equity reaches the profit target while the account stays compliant, Xato cancels open and pending orders, closes positions at the mark price, and marks the evaluation passed. It then creates a new **Xato Account** (funded) at the same size, margin model, risk rules and profit-split entitlement. The funded account starts at the original starting balance; evaluation profits, positions and orders are not carried over.

**The funded account cannot be traded until identity verification (KYC, via Sumsub) is approved and current and the funded-trader agreement is signed.** Passing alone does not enable funded trading. Neither is needed to trade the evaluation. Re-verification is required two years after the last approval, or earlier if the identity document expires; Xato gives 30 days' notice, and an account that misses the deadline becomes reduce-only with payouts paused (not a breach, and accrued profit share is not forfeited).

## Profit Split

- **Standard: 80% trader / 20% Xato**, included in the base evaluation fee above.
- **Enhanced 90/10 add-on**, selected at initial purchase only (locked for the account's lifetime, can't be added later) — adds 20% to the evaluation fee, the same on both plans:

| Account size | 80/20 (standard) | 90/10 (add-on) |
|---|---|---|
| $5,000 | $55 | $66 |
| $10,000 | $105 | $126 |
| $25,000 | $270 | $324 |
| $50,000 | $480 | $576 |
| $100,000 | $960 | $1,152 |

## Payouts

- On demand once eligible, weekends included — no scheduled cycle, no first-payout waiting period, no minimum trading or winning-day count, no consistency rule, no cooldown, no lifetime cap.
- Only realized profit above the funded starting balance is payable; unrealized P&L can't be withdrawn.
- Settles in USDT (ERC-20, Ethereum) via Fireblocks, 50 USDT minimum net payout, network fee paid separately by Xato.
- To request: an unbreached funded account, approved and current identity verification, a signed current funded-trader agreement, no open positions, no active executable orders, all due funding posted, no compliance hold, a valid Ethereum address, and enough realized profit for the payout and Xato's share.
- Every payout needs a recorded administrator approval before it goes to Fireblocks. A request does not guarantee immediate review or receipt.
- **A breach after a valid request does not cancel it:** the requested amount and Xato's share are set aside at submission.
- **A breach caused by an error on Xato's side** (a wrong price, a platform fault, a rule applied wrongly) does not lose the profit: Xato restores the account or pays the share that would reasonably have been received.
- The destination address is locked when the request is submitted. Assets sent to a wrong address or network may be lost.
- Evaluation purchases are processed by **Paysagi**, priced in USD — USDT is the payout asset only.

## Hedging, Copy Trading & Other Prohibited Practices

- **Net position per instrument, per account** — no simultaneous long and short in the same instrument within one account.
- **Cross-account hedging is prohibited** — opposing positions in the same or closely correlated instruments across multiple Xato accounts, multiple traders, or Xato and third-party accounts, when timing, price, size or pattern indicates a coordinated hedge.
- **Prohibited, in Xato's words:** "Account sharing, third-party account management, automated copying of another trader's orders, and coordinated trading intended to exploit the evaluation or payout rules". Also on the list: exploiting platform, pricing, latency, data or execution errors; inside information; front-running; market manipulation; trading that creates regulatory or counterparty risk for Xato; purchased or off-the-shelf strategies marketed to pass evaluations; arbitraging one Xato account against another or against an account at another firm; execution patterns that could not be replicated in live markets; sharing an account, credentials, device access or trading control; coordinating across traders, identities, households, devices, networks or firms to manufacture a guaranteed result.
- The page names copying **another trader's** orders. It does not say whether one trader mirroring their own accounts is allowed: that is a question for Xato before anyone relies on it (see `AUTOMATION-RULES.md`, which keeps Xato at "ask").
- **Multiple evaluations** per trader are allowed and assessed independently, **up to $200,000 of account size in open evaluations at once** (evaluations awaiting review count; funded accounts do not). Using them to hedge, copy, coordinate or arbitrage against each other is prohibited.
- Xato may review trading, device, network, timing, order and account data. A finding can end the account without refund; a warning is possible for an inadvertent, isolated event.

## News Event Trading

**Permitted**, subject to the availability of reliable market data, pricing and liquidity — no news-blackout window like TPT's 1-minute rule or TopOne's 2-minute rule. The equity limits and prohibited-practice rules still apply; spreads, slippage and funding can move fast around news.

## Weekend & Trading Hours

Stock, commodity and crypto positions may be held over the weekend; there is no mandatory weekend close. All three trade 24 hours a day, seven days a week: stocks and commodities use Hyperliquid HIP-3 perpetual markets and keep trading outside the hours of the underlying assets. Maintenance, provider outages and market halts can interrupt trading, and liquidity can be thin when an underlying market is closed.

## Order Types & Platform

Xato's own web trading terminal only — no third-party platform.

- **Limit orders are GTC (Good Til Canceled).** IOC and ALO (post-only) are **not currently supported** for ordinary limit orders. Touching the price on a chart does not guarantee a fill. The engine does not reproduce queue priority or depth-based partial fills.
- **Stop-loss and take-profit orders must be reduce-only.** Stop orders that would open or increase a position are not supported. They trigger on the instrument's **mark price**. A market trigger needs an executable quote within 8% of the trigger price on the adverse side; otherwise it can be rejected or canceled unfilled. A trigger price is not a guaranteed closing price or a maximum loss.
- Partial take-profit and partial close are supported (reduce-only, up to the open position size).
- **Size and count limits:** each instrument has a maximum position value in USD; at least $12 of order value for new orders and partial closes; at most 1,000,000 units per order submission; at most 512 open and pending orders per account. Resting orders that add exposure hold opening margin and a buffer of twice the taker fee (a hold, not an extra charge).
- Displayed buying power is an estimate; the terminal may shrink or reject an order. A rejected order is not a breach.

Charting can still be done on TradingView, with the caveat above: Xato's terminal and records govern, not the external chart.

## Minimum Age & Eligibility

18+, with legal capacity in the trader's jurisdiction. Eligibility by country is set out in the Terms of Use ("Who May Use Xato"). A VPN is permitted only when it is not used to hide or misrepresent location, identity, device, account control or eligibility.

## Notably Different From Christopher's Futures Firms

- One account spans stocks, indices, commodities and crypto instead of futures only — position-sizing and margin math won't map 1:1 onto Apex/TPT/TopOne mental models.
- Static (not trailing) drawdown from day one.
- A daily loss that moves with the cash balance, reset at 00:30 UTC, not at a futures session's close.
- Payouts in USDT rather than bank transfer.
- No consistency rule, no minimum trading days, no time limit.
- No inactivity rule is stated on the rules page (read Dec 23, 2026). Confirm in the Terms of Use before treating that as "none".

## What changed between the page of Aug 20 and the page of Dec 17, 2026

| Topic | Aug 20, 2026 | Dec 17, 2026 |
|---|---|---|
| Evaluation fees | $48 / $82 / $205 / $380 / $760 | $55 / $105 / $270 / $480 / $960 |
| 90/10 add-on | $57.60 / $98.40 / $246 / $456 / $912 | $66 / $126 / $324 / $576 / $1,152 |
| Trading plans | one fee, 0.04% a side | two plans, Surge (0.04% a side) and Edge (0% maker, lower taker fees) |
| Daily profit cap | none, evaluation or funded | none on evaluations; funded Edge accounts capped at 5% of account size a day (not a breach) |
| Daily loss | a fixed dollar amount below the 00:30 UTC equity snapshot | 3% of the cash balance at 00:30 UTC (unrealized P&L excluded from that balance) |
| Funded account | could be traded before identity verification | cannot be traded until KYC is approved and the agreement is signed |
| Re-verification | not stated | every two years; reduce-only and payouts paused if missed |
| Multiple evaluations | no combined cap | $200,000 of open evaluations at once |
| Limit orders | GTC, IOC, ALO | GTC only; IOC and ALO not currently supported |
| Stop orders | not described | reduce-only, mark-price trigger, 8% adverse-price limit |
| Order limits | "depends on the instrument" | $12 minimum, 1,000,000 units a submission, 512 open and pending orders |
| Hours for stocks and commodities | might follow the underlying market's hours | 24/7, on Hyperliquid HIP-3 perpetual markets |
| Payouts | as before | plus: recorded approval; a breach after a valid request does not cancel it; errors on Xato's side do not lose profit |
| Payment processor | Checkout.com | Paysagi |
| Prohibited list | as before | adds arbitrage against another firm's account, and trading that creates regulatory or counterparty risk |

*One slip in the earlier copy, fixed here: its add-on table was headed "80/10 (standard)". The standard split is 80/20.*
