# Take Profit Trader — Rules Reference
> Compiled from official TPT help center rule articles (all 6 rules).
> Source images: `TPT 50K.png`, `TPT 100K.png`
> Last updated: February 2026 · PRO inactivity rule added Dec 11, 2026 and corrected Dec 12, 2026 (section "PRO Account: Staying Active")

---

## Plan Comparison

| Account Size | Max Contracts (Micros) | Profit Target | Max Trailing Drawdown | Daily Loss Limit | Monthly Cost |
|--------------|------------------------|---------------|-----------------------|------------------|--------------|
| $25,000 | 3 (30 micros) | $1,500 | $1,500 | ~~$X~~ **REMOVED** | — |
| $50,000 | 6 (60 micros) | $3,000 | $2,000 | ~~$1,100~~ **REMOVED** | $170 |
| $75,000 | 9 (90 micros) | $4,500 | $2,500 | ~~$X~~ **REMOVED** | — |
| $100,000 | 12 (120 micros) | $6,000 | $3,000 | ~~$2,200~~ **REMOVED** | $330 |
| $150,000 | 15 (150 micros) | $9,000 | $4,500 | ~~$X~~ **REMOVED** | — |

> **Note:** Daily Loss Limit has been officially removed across all plans. EOD Trailing Drawdown is the primary risk control.
> **Micros:** 10x multiplier — e.g., $50K account = up to 60 micro contracts.

---

## Rule 1 — Hit Your Profit Target

- Each account has a fixed profit target (see table above)
- Profit target must be hit **with all other rules intact**
- Profit is measured net of commissions and fees

---

## Rule 2 — Do Not Exceed Maximum Position Size

- Maximum position size is a **static number of contracts** open at any one time
- Applies across all instruments simultaneously
- Micros allowed at **10x** the contract limit (e.g., $100K = 12 contracts OR 120 micros)
- Exceeding the limit results in order rejection and potential account action

---

## Rule 3 — EOD Trailing Drawdown ⚠️ ACCOUNT KILLER

### How It Works
- The trailing drawdown level updates **once per day at end of day** (based on your highest EOD balance)
- However, **liquidation triggers in real time** — any time your account drops to the Minimum Account Balance, whether through realized OR unrealized losses, the account is **immediately liquidated**
- In the dashboard (Control Center) this appears as **"Minimum Account Balance"**

### Trailing Mechanism
- Minimum Account Balance starts at: Account Size − Trailing Drawdown
  - Example ($100K): $100,000 − $3,000 = **$97,000 minimum**
- If your EOD balance grows, the minimum account balance trails upward by the same amount
- Once the minimum account balance reaches the **original starting balance**, it stops trailing and locks in permanently

### Example ($25K account)
| Day | EOD Balance | Min Account Balance |
|-----|------------|---------------------|
| Start | $25,000 | $23,500 |
| Day 1 (+$1,000) | $26,000 | $24,500 |
| Day 2 (+$500) | $26,500 | $25,000 ← **locks here, stops trailing** |

### Key Distinction from Apex
- **TPT:** Trailing level updates at EOD only, but liquidation is real-time (intraday)
- **Apex:** Trailing threshold moves with intraday peak, not just EOD

> ⚠️ **Critical:** An open losing trade that hits the Minimum Account Balance mid-session = immediate liquidation. This is what caused the account auto-liquidation. The "EOD" in the rule name refers to when the level *updates*, not when liquidation is enforced.

---

## Rule 4 — Trade Approved Products, During Approved Hours

### Approved Exchanges
- CME, CBOT, NYMEX, COMEX
- Most standard futures products on these exchanges are permitted
- If an order is rejected on a product you believe should be allowed, contact support

### Trading Hours
- **Trading window:** 6:00 PM Eastern → 5:00 PM Eastern (next day)
- **Day ends:** 17:00 ET
- **Updated policy (per TPT's rule-update notice, see `setup/prop-firm-rules.html`):** holding past 17:00 ET used to be an instant liquidation + failed account. **TPT now soft auto-closes any open position at 16:55 ET instead** — the account simply stays active for the next session, no more failed accounts for a missed manual close.
- Trades opened at or after 18:00 ET count toward the **next** trading day

### Holiday Rules
- Market hours change on holidays — **trader's responsibility** to monitor
- Missing a holiday-adjusted close time = account liquidation

> Note: TPT's auto-close is **16:55 ET**, not 16:59 ET like Apex. Know which account you're in.

### News Trading Restriction (PRO Account Rules #6 — "No Open Positions During Prohibited News")
> Source: [PRO Account Rules](https://takeprofittraderhelp.zendesk.com/hc/en-us/articles/15171769361053-PRO-Account-Rules), confirmed Sep 3, 2026. Applies to PRO accounts — Christopher's account (`TAKEPROFITPRO781112132`) is a PRO account by name.
- **All open positions and open orders must be closed 1 minute before, during, and 1 minute after** any prohibited news event
- **Prohibited for all products:** FOMC statements/announcements (Wednesdays 2:00 PM ET — FED speakers and FOMC meeting minutes are allowed), Non-Farm Payroll (NFP, monthly, Fridays 8:30 AM ET), Consumer Price Index (CPI)
- **Prohibited for specific instruments only:** Crude Oil Inventories → Crude Oil (CL/MCL) only; Bond Auctions → 10-Year Note and 30-Year Bond only
- Track via forexfactory.com (red folder, USD currency) or TPT's own trader calendar: takeprofittrader.com/user-info/calendar

---

## Rule 5 — Be Consistent

### Requirement 1: Minimum Trading Days
- **Minimum 5 trading days** required (a day = any day with at least one trade)
- No maximum time limit *on Rule 5 itself* — take as long as needed to hit the 5-day/50% consistency combination
- If profit target is hit in 2 days, still need 3 more active trading days

> **Correction, Sep 2026 — the "no maximum time limit" language is accurate, but only while the subscription keeps renewing.** Straight from TPT's own support AI (Mira), asked directly after a real account ended up disabled:
> > "If you don't reach the profit target within 30 days, your test does not automatically end. You may continue working toward it, and the subscription renews every 30 days until you cancel it. A subscription can include multiple attempts or resets under the same journey... If you already canceled your subscription, it should not renew or charge you again. Your test account remains available until the end of the current subscription period, after which it expires if you have not passed."
>
> So the real mechanic: a test/eval subscription auto-renews every 30 days by default, and each renewal carries the account's progress forward — genuinely "no maximum time limit" as long as billing keeps going, the same carry-forward behavior Apex Legacy renewals have (see `prop-firm-rules.html`'s Reset Economics section). **What actually disables an account is canceling the subscription** — once canceled, the account simply runs out at the end of its current already-paid period and expires/disables permanently, whether or not the profit target was ever hit. This is exactly what happened on one account: the subscription was canceled for lack of liquidity to renew (a different deal, 50AND3, was chosen for the next attempt instead of renewing under NOFEE40 — both come fully activated either way), and that account is now permanently disabled rather than reset. One side effect worth knowing: a passed-then-expired test still shows as "disabled" and its data stays visible in the dashboard, but a *failed* test's data appears to get wiped entirely — pull any PDF export or screenshots you want to keep before letting a subscription lapse.
>
> Separately and unrelated to the above: TPT's [Rules for Multiple Accounts](https://takeprofittraderhelp.zendesk.com/hc/en-us/articles/15172695563933-Rules-for-Multiple-Accounts) article also caps active PRO/PRO+ accounts at 5 and passed-test activations at 10 per rolling 30 calendar days — a queue-management rule for traders running several accounts at once, not what caused the disablement above, but worth knowing if running more than a couple of PRO/PRO+ accounts simultaneously.

### Requirement 2: Profit Consistency (50% Rule)
- **No single trading day may account for 50% or more of total net profits**
- Formula: `Highest Profit Day ÷ Net P/L < 50%`
- If this threshold is breached, the account is **not eligible for funding** — you must keep trading to dilute that day's percentage

### Auto-Adjusted Profit Goal
- Dashboard shows an **Updated Profit Goal** = `Net P/L × 2`
- This is the new minimum you must reach to get your highest day below 50%

### Example ($50K account, $3,000 target)
| | |
|---|---|
| Day 1 | +$2,000 |
| All other days | +$1,100 |
| Net P/L | $3,100 |
| Consistency % | $2,000 ÷ $3,100 = **65% — FAIL** |
| Updated goal | $3,100 × 2 = **$6,200** (keep trading) |
| At $4,001 net | $2,000 ÷ $4,001 = 49.9% ✅ |

> ⚠️ **Don't have one massive green day early in the eval.** It locks you into a higher profit requirement.

---

## Rule 6 — No Counter Positions

### Core Rule
- Cannot hold **opposite positions** (long on one account, short on another) in the same or closely related products across **any accounts under the same beneficial control**

### Related Contract Pairs (prohibited to trade opposite directions across accounts)
- ES ↔ MES
- NQ ↔ MNQ
- YM ↔ MYM
- *(List is not exhaustive — other correlated pairs may apply)*

### Consequences
- **Both accounts** are automatically liquidated
- All profits forfeited
- Repeated or severe violations = permanent ban
- TPT uses **near real-time detection technology** (CME Rules 432, 531, 533, 534, 539)

### Important Notes
- Applies even if positions are **unintentional** (e.g., misconfigured trade copier)
- **Trade copiers/automation:** Trader is fully responsible — TPT is not liable
- Multiple accounts are allowed, just never hold opposing positions across them
- Two people in the same household: allowed, as long as no coordinated opposite trades

---

## PRO Account: Staying Active (Inactivity Rule)

> Sources: Christopher, Dec 9 and Dec 12, 2026 (his legacy PRO account). TPT's [PRO Account Rules](https://takeprofittraderhelp.zendesk.com/hc/en-us/articles/15171769361053-PRO-Account-Rules), section 3 "Trade your Account", article updated Dec 4, 2026, read Dec 11, 2026 through the help center's public article feed (the page itself refuses a plain fetch).

| Account | What keeps it active | Window | Source |
|---|---|---|---|
| **PRO bought under the earlier rules (legacy)**: Christopher's account | A trade. **The day that counts is the day the trade is entered**, not the day it is closed | **Each calendar week** (Sunday to Friday): at least one trade. Not a rolling 7 days | Christopher, Dec 12, 2026. A PRO account keeps the rules in place when it was bought (Christopher, Dec 9, 2026) |
| PRO bought now | One traded day (a day with at least one round trip on a permitted instrument) | Each calendar month | TPT's page, updated Dec 4, 2026 |

- **Counted from entry.** A trade entered on one day and closed on the next counts for the day it was entered (Christopher, Dec 9, 2026, from how TPT counted one of his).
- **The page names no legacy rule.** It gives the calendar-month rule for every PRO account and says nothing about accounts bought earlier. The calendar week rests on Christopher's word and on how TPT treated his account. It is the stricter of the two, and the one that is counted.
- **Corrected Dec 12, 2026.** For one day this section said 7 days, counted from the last entry. Christopher, Dec 12: it is one trade per calendar week; he had planned for 7 days for a long time, to stay on the side of caution.
- **Not confirmed:** what TPT does when a week is missed.
- The page says a trader who cannot trade for a while may ask support for a temporary exception. It does not say what happens when the rule is missed.
- The dates for his account are in the private ledger, not here ([`../INACTIVITY-CLOCK.md`](../INACTIVITY-CLOCK.md)).

---

## Claude's Enforcement Checklist (TPT)

When reviewing any TPT trade, flag if:
- [ ] Position size exceeded plan max (100K = 12 contracts / 120 micros)
- [ ] Account balance approached Minimum Account Balance during session (intraday real-time risk)
- [ ] Trade held past **16:00 ET** (personal EOD target — firm auto-close is 16:55 ET, personal rule is more conservative)
- [ ] Position open or working order live within 1 min of FOMC (Wed 14:00 ET) / NFP (Fri 08:30 ET) / CPI, or CL within 1 min of Crude Oil Inventories, or 10Y/30Y within 1 min of a Bond Auction
- [ ] Single day P&L ≥ 50% of total net P/L (consistency violation risk)
- [ ] Fewer than 5 trading days completed before claiming profit target pass
- [ ] Counter/opposing positions detected across multiple TPT accounts
- [ ] Trade on non-approved instrument or outside approved hours
- [ ] Holiday schedule checked before session
- [ ] PRO (legacy): no trade entered yet this calendar week, Sunday to Friday (inactivity; the entry day is the day that counts)
- [ ] Emotional state suggests revenge trading or forced entry

---

## Notes / Open Items

**Active account (as of Apr 30, 2026):** TAKEPROFIT558167553 (reset-3) — 50K eval, reset Apr 1, 2026.
- Profit target: $53K (+$3K) · Min balance: $48K · Min days: 5 · Deadline: May 1, 2026

**Subscription renewal / carry-over — UNCONFIRMED as of Apr 30, 2026:**
Open question: does TPT carry balance and minimum trading days forward into the next billing cycle if the eval is not passed by the billing date? Christopher noted that the cost to reset ≈ the cost to renew. Apex carry-over is confirmed (balance, floor, and progress survive renewal). Whether TPT works the same way is not yet confirmed — verify directly with TPT support before making a decision based on assumption.

> 📝 Add approved instruments list confirmation from support if any non-standard products are traded
> 📝 Add account statement screenshots as accounts progress
