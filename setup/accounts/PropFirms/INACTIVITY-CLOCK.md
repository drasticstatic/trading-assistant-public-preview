# ⏱️ Inactivity Clock: every firm Christopher trades
> Runbook section · Added Nov 29, 2026 · Fortuna keeps it · The live dates per account sit in a private ledger, not here

Each firm closes or fails an account that goes too long without trading, and each one counts differently. Some count
any executed trade, some need a profit, and one needs profitable days. This page lists each rule, what resets it and
where it comes from. Fortuna keeps a dated ledger for every account in Christopher's copy groups and on the Perps desk,
and gives the next deadline in each check-in once one is within seven days.

**The rule this page serves:** a deadline is counted, never traded. No trade is placed just to keep an account alive
unless Christopher says so for that account, and when he does, it is the smallest size the firm counts.

## The rules

| Firm | Account stage | What keeps it alive | Window | If missed | Source in this repo |
|---|---|---|---|---|---|
| **TopOneFutures** | Every stage | At least one trade (and, by TopOne's separate rule, no trade shorter than 10 seconds) | **14 calendar days**, weekends and holidays included | **Hard breach**, closed for good | [`TopOneFutures/topone-rules.md`](./TopOneFutures/topone-rules.md) § Inactivity Rule |
| **Apex Trader Funding** | Performance Account (PA) | **2 trading days with ≥ $50 net profit** each | Rolling 30 calendar days | Closed for good, can't be reinstated. A day at breakeven or a small win doesn't count. | [`ApexTrader/apex-rules.md`](./ApexTrader/apex-rules.md) § Inactivity Rule |
| **Lucid** | Every stage | A trade that results in **≥ $1 net P&L** | 30 calendar days | Treated as abandoned and deleted. A breached account is also deleted 30 days after the breach unless it's reset. | [`Lucid/lucid-rules.md`](./Lucid/lucid-rules.md) § Inactivity Policy |
| **MyFundedPerps** | Evaluation | One executed trade (an order that doesn't fill doesn't count) | 30 calendar days | Failed | [`MyFundedPerps/myfundedperps-rules.md`](./MyFundedPerps/myfundedperps-rules.md) § Inactivity rules |
| **MyFundedPerps** | Funded | One executed trade | **7 calendar days** | Closed | same |
| **TakeProfitTrader** | Test (eval) | No inactivity rule found. The subscription renews every 30 days and progress carries over. | — | — | [`TakeProfitTrader/tpt-rules.md`](./TakeProfitTrader/tpt-rules.md). **PRO: not checked yet** (PRO Account Rules PDF) |
| **IQ Capital** | Every account | At least one trade (an open position also counts, per a rule-change tracker) | **8 calendar days** | Account ends | the firm's own [General Rules](https://www.iqcapital.io/general-rules) and [Terms of Use](https://www.iqcapital.io/terms-of-use) §09, read Nov 30, 2026 (changed Oct 25, 2026) |
| **Legends Trading** | Evaluation and Master | At least one trade | **Unconfirmed:** 30 consecutive days (TradeCopia's firm page), or 20 trading days / 30 calendar days, whichever comes first (a review site). Count the stricter **20 trading days.** | Deactivated or closed | Not found on the firm's own site (a third party says the same). Ask Legends support to confirm. |

TPT PRO is still to be checked from its PDF, and Legends from the firm itself.

## Rules that need money, not just a trade

Some rules count a trade only if it made money. A losing day or a breakeven day does nothing for them:

| Firm | What counts | Note |
|---|---|---|
| **Apex** (PA, funded) | **2 separate days, each closing ≥ $50 net profit,** in every rolling 30 days | A busy month of small losses still closes the account. Evaluations: no such rule in our notes. |
| **Lucid** | One trade with **≥ $1 net P&L** in 30 days | A scratch that pays fees doesn't count. |
| Every other firm above | Any executed trade | Size and result don't matter. |

## Time limits to pass an evaluation

Some evaluations have a deadline to pass, on top of any inactivity rule. This isn't an inactivity clock, but it ends an
account's road to funding just as surely:

| Firm | Account | Window | If missed |
|---|---|---|---|
| **TopOne** | Elite ACCESS evaluation (one-time $39 entry, no monthly fee) | **30 days** to reach the 6% target | The account can never be funded. It stays visible on the dashboard, which looks like it's still alive. ([`topone-rules.md`](./TopOneFutures/topone-rules.md) § Elite ACCESS; confirmed by TopOne's support agent to Christopher, Nov 30, 2026) |
| TopOne | Elite, Elite DAILY | no set limit | — |

Payout rules aren't activity rules. TopOne's five profitable days of $250 or more before a payout, for example,
decide when you can get paid, not whether the account stays open. They live in each firm's rules file.

## How to count

- **Day 0 is the day of the last trade that counts.** For TopOne, trade by day 13 to be safe. For the 30-day rules,
  trade by day 29.
- **Copy groups count per account, not per group.** A follower that was off, skipped by a limit, or flattened before
  its fill has no trade that day, even when the leader does. Check each account's own fills or TradeCopia's report.
- **The firm's rule decides what counts:** a trade (TopOne, MFP), a trade with ≥ $1 net (Lucid), or a ≥ $50 profit day
  (Apex PA). For Apex, only profit days reset the clock.
- **Fills older than the current session are not visible to Fortuna's Tradovate reader.** The ledger is updated from
  Christopher's TradeCopia screenshots, his word, or a TradeCopia report.

## Where the clock shows up

- **Check-ins:** within seven days of any deadline, the check-in ends with the account group, the deadline and the
  days left.
- **Perps desk:** the heartbeat reads MyFundedPerps fills itself (`list-fills`) and counts the Elite and the Select.
- **TradeCopia 3.2.2 (Nov 2026)** added AI Agents (beta), which can read accounts, reports and copy groups. If
  Christopher connects it, the ledger can come from TradeCopia directly instead of screenshots. Its write abilities
  (copying on or off, multipliers) would be denied to the headless passes, like every MFP write tool not on the card.
