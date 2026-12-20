# 💵 Payout terms: every firm Christopher trades
> Runbook section · Added Dec 20, 2026 by Alfred (Claude Code, Opus 5.5) at Christopher's request · Fortuna keeps it from here
> Every figure below comes from the firm's rules file in this folder, with the link and the date it was read or written.
> Where our notes say nothing, this page says "not in our notes". Firms change their rules often: check the firm's
> own page before acting on any figure here.

A prop firm (proprietary trading firm) lets a trader use the firm's capital, simulated at first, once the trader has
shown they can follow its rules. The firm earns its money from fees. The trader earns a share of the profit, paid out
only when every rule below is met. Getting funded is the first half; **staying funded and getting paid is the second,
and it has rules of its own.**

## Three roads to a funded account

1. **A cheaper evaluation, a monthly subscription, and an activation fee once you pass.** The lowest stake if the
   evaluation fails, which is why Christopher chose this road most often (Apex legacy, Take Profit Trader's classic
   plan, Legends). The rules are stricter and the payout caps are larger. The subscription keeps the evaluation alive
   while it renews; cancel it and the account ends with the paid month.
2. **No activation fee, but a deadline to pass, usually 30 days, at a higher price up front.** Cheaper overall for a
   trader who passes quickly; money lost for one who doesn't (Apex's newer plans, TopOne Elite ACCESS, IQ Capital's
   challenges bought before Oct 22, 2026).
3. **Instant funding: no evaluation at all.** It costs the most, and pays off only for a trader who is already
   consistent. Not every firm offers it (TopOne's Ignite).

Whatever the road, every funded account has a clock: it closes if it goes too long without a trade, and some firms
count only profitable days. Those clocks are on their own page, [`INACTIVITY-CLOCK.md`](./INACTIVITY-CLOCK.md), and
they reach the menu bar every day through the Runbook tray
([drasticstatic/runbook-tray-public](https://github.com/drasticstatic/runbook-tray-public)). **Staying funded means
trading regularly and meeting each firm's consistency rule, not only passing once.** What each account cost is in the
Account Ledger at the bottom of the [gallery](../../../data/progression/gallery.html).

---

## Apex Trader Funding

**What he holds (Dec 20, 2026):** four legacy 50K evaluations, on the monthly subscription. He had a 100K
Performance Account (PA, the funded stage) from May to June 2026.

**Legacy PA, the rules his evaluations lead to** ([`apex-rules_legacy.md`](./ApexTrader/apex-rules_legacy.md),
compiled from Apex's own PDFs and pages, March 2026):

| Term | Legacy PA |
|---|---|
| Profit split | 100% of the first $25,000 per account, then 90%. After 5 approved payouts, the file says 100% from the 6th on |
| Days before a payout | 8 trading days since the last request, and on at least 5 of them a profit of $50 or more |
| Consistency | 30%: no single day may be more than 30% of the profit at the time of the request. It applies until the 6th payout |
| Largest payout, first 5 | $2,000 on a 50K ($2,500 on a 100K; $1,000 on a 100K Static). No maximum from the 6th payout |
| Smallest payout | $500 |
| Safety net | The drawdown plus $100, kept for the first 3 payouts. Minimum balance to ask on a 50K: $52,600 |
| Activation fee (Tradovate) | 50K: $160 for life, or $105 a month |
| To stay open | 2 separate days of at least $50 net profit in every rolling 30 days ([`INACTIVITY-CLOCK.md`](./INACTIVITY-CLOCK.md)) |

**Apex's newer plans (the two one-month accounts of June and July 2026)**
([`apex-rules.md`](./ApexTrader/apex-rules.md), March 2026): 100% split; 5 trading days, each above a minimum
profit (50K: $250 on the end-of-day path, $200 on the intraday path); a 50% consistency rule; a safety net for the
life of the account; **at most 6 payouts, then the account closes** (50K caps from $1,500 for the first payout to
$3,000 for the 6th). He went back to the legacy plan for this reason.

## Take Profit Trader (TPT)

**What he holds:** one PRO account (the funded stage) since Aug 29, 2026, from the classic plan. A first PRO account
(May 30, 2026) was lost.

| Term | PRO, from the classic plan |
|---|---|
| Withdrawals | From day one, daily, with no cap and no scaling plan (TPT's own Playbook, [`TPT Playbook.pdf`](./TakeProfitTrader/TPT%20Playbook.pdf)) |
| Profit split | 90% on PRO+ (the same Playbook). **The split on PRO is not in our notes:** our older comparison table ([`apex-vs-tpt-comparison.md`](./apex-vs-tpt-comparison.md)) says 100%, which TPT's own pages in this folder don't back |
| Days and consistency | To pass the test: at least 5 trading days, and no single day 50% or more of the net profit ([`tpt-rules.md`](./TakeProfitTrader/tpt-rules.md), Rule 5, Feb 2026). The comparison table applies the 50% rule to payouts too |
| Activation fee | None on the classic plan |
| Accounts | At most 5 active PRO or PRO+ accounts ([`tpt-rules.md`](./TakeProfitTrader/tpt-rules.md)) |
| To stay open | His PRO keeps the earlier rule: a trade every calendar week, Sunday to Friday ([`tpt-rules.md`](./TakeProfitTrader/tpt-rules.md), "PRO Account: Staying Active", Dec 12, 2026) |

## TopOne Futures

**What he holds:** two 50K Elite ACCESS funded accounts (since Aug 28, 2026), two Elite ACCESS evaluations past
their 30 days, and a 150K Ignite account (instant funding, since Dec 9, 2026).

**Elite ACCESS, funded** ([`topone-rules.md`](./TopOneFutures/topone-rules.md), from TopOne's help center, Aug 2026):

| Term | 50K Elite ACCESS |
|---|---|
| Profit split | 90% to the trader, 10% to the firm |
| Days before a payout | 5 profitable days of at least $250 each; they need not be in a row |
| Consistency | 40%: the largest winning day may be at most 40% of the profit in the payout cycle |
| Buffer | $2,000 stays in the account at all times; $2,500 of total profit before any request |
| Payout size | $500 to $1,500 per request |
| From the 2nd payout | At least half of the amount asked must be profit made since the last payout |
| To live capital | After 3 payouts a risk manager reviews; only the most profitable account moves to live |
| To stay open | One trade in every 14 calendar days, counted to the hour ([`INACTIVITY-CLOCK.md`](./INACTIVITY-CLOCK.md)) |

**Ignite 150K, instant funding** (the same file, "Ignite (Instant Funding)", read Dec 11, 2026; most rows are not yet
confirmed for his own account): a 15% consistency rule; a profit target of 5% per payout ($7,500 for the first);
$250 to $2,000 per request; no minimum days; 90/10 on the help pages (**the split on his account is not
confirmed**); a $6,000 end-of-day drawdown, which he confirmed; a $3,000 daily loss limit that pauses the day rather
than closing the account. Copying is allowed only between Ignite accounts of the same size.

## Legends Trading

**What he holds:** a 50K Apprentice evaluation, won in a giveaway (September 2026). A second one, bought on sale in
October, was let go in drawdown.

**Master account, the funded stage** ([`legends-rules.md`](./LegendsTrading/legends-rules.md), from the firm's help
center, read Dec 11, 2026):

| Term | 50K Master |
|---|---|
| Profit split | Not in our notes |
| Profit before a payout | $3,000 for the first, $2,000 for each after |
| Days | At least 7 trading days, and a day counts only with $200 or more of profit |
| Consistency | 35% |
| Largest payout | $1,200 |
| Drawdown | $2,000, end of day, stopping at the starting balance plus $100 |
| Activation fee | $99 (from the Apprentice table) |
| To stay open | Deactivated after more than 20 trading days or 30 calendar days without activity |

⚠️ The firm's marketing page shows other plan cards (a 30% consistency rule, 4 minimum days). Which set binds his
account is not confirmed (the same file).

## Lucid Trading

**What he holds:** a 25K LucidFlex evaluation, won on a PropFirmMatch stream (Sep 3, 2026).

**LucidFlex, funded** ([`lucid-rules.md`](./Lucid/lucid-rules.md), from Lucid's help center, Aug 2026, written before
he held the account):

| Term | 25K LucidFlex |
|---|---|
| Profit split | 90/10 |
| Days before a payout | 5 profitable days of at least $100 each, and a positive net profit for the cycle |
| Consistency | None once funded (50% to pass the evaluation) |
| Payout size | $500 minimum; at most half the profit, up to $1,000 |
| Buffer | None |
| How many | At most 5 payouts, then the trader is moved to live capital |
| To stay open | A trade with at least $1 of net profit or loss in every 30 days ([`INACTIVITY-CLOCK.md`](./INACTIVITY-CLOCK.md)) |

## IQ Capital

**What he holds:** a Core-DLL futures challenge (an evaluation), opened Oct 2, 2026. Bought before Oct 22, 2026, it
runs 30 days at a time and is extended by hand for $19.

**Payout terms** ([`iq-capital-rules.md`](./IQ%20Capital/iq-capital-rules.md), the firm's live page read Oct 28,
2026, and its Core-DLL page read Dec 12, 2026): the page claims up to a 90% split, payouts within 48 hours "or we pay
100% split on it", crypto (USDC) or bank payouts with no minimum, and up to 2 forgiven breaches. The challenge itself
has no consistency rule. **The funded stage's consistency rule and payout minimums are not in our notes.**

## MyFundedFutures (MFF)

**What he holds:** two Signature evaluations, a 2.5K that came free with the TradeCopia plan and a 5K bought
Dec 12, 2026.

**Payout terms** ([`myfundedfutures-rules.md`](./MyFundedFutures/myfundedfutures-rules.md), MFF support's answers of
Dec 4 to 12, 2026): no consistency rule at any stage on the Signature account, as MFF confirmed to Christopher. A
giveaway account expires 30 days after it is issued; a bought one has no expiry date. One trade in every 7 calendar
days keeps an account open. **The split, the days before a payout and the payout caps are not in our notes.**

## MyFundedPerps (MFP)

**What he holds:** an Elite 5K evaluation (80/20) and a bonus Select 1K evaluation, both since Oct 22, 2026, traded
on the Perps desk; and the free 100K account of the October 2026 competition, which has ended.

**Payout terms** ([`myfundedperps-rules.md`](./MyFundedPerps/myfundedperps-rules.md), "Funding & Payouts", from the
firm's documentation, Oct 23, 2026):

| Term | Elite | Select |
|---|---|---|
| Profit split | 80/20 or 90/10 (his is 80/20) | 80/20; 90/10 only if bought at checkout |
| Smallest request | 1% of the account size ($50 on a 5K) | $100 before the split |
| How often | On demand | Once per account per New York calendar day |
| Consistency or minimum days | None | None |
| Drawdown after the first payout | Never moves | Locks for good at the starting balance |

Across every account and model, **lifetime payouts are capped at $100,000 per person**, counted after the split. A
payout needs a flat account (no open position, no resting order).

---

*Kept with [`INACTIVITY-CLOCK.md`](./INACTIVITY-CLOCK.md) and [`RENEWALS.md`](./RENEWALS.md). When a firm's rules
change, change its rules file first, then this page, and date both.*
