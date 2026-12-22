# ⏱️ Inactivity Clock: every firm Christopher trades
> Runbook section · Added Nov 29, 2026 · Fortuna keeps it · The live dates per account sit in a private ledger, not here
> Dec 11, 2026: the TakeProfitTrader, Legends and TopOne rows changed and a MyFundedFutures row was added, from Christopher's words of Dec 9 to 11 and the firms' own pages read that day (Alfred's helper)
> Dec 12, 2026: Christopher's answers. TakeProfitTrader's legacy PRO rule is one trade per calendar week, not 7 days; TopOne's 14 days apply to Ignite; IQ Capital's rule depends on when the account was bought; MyFundedFutures' 7 days were read on its own page
> Dec 12, 2026, later: from when TopOne's 14 days start (the firm's support, relayed by Christopher); renewals and extensions have their own page, [`RENEWALS.md`](./RENEWALS.md); the ledger follows his TradeCopia layout and may carry each firm's close time
> Dec 14, 2026: a pointer to the Runbook tray's public home, under "Where the clock shows up"
> Dec 20, 2026: weekends and closed days (the day to act on is never one without a session), a firm's own pause of its count, and MyFundedFutures' holiday pause of Dec 14, 2026 to Jan 3, 2027, from Christopher's words and screenshots of Dec 18 and 19 (Alfred)
> Dec 22, 2026: the holidays CME lists through 2027 have no session of their own, and a day that closes early is not a day to plan on ("How to count"). The ledger now carries MyFundedFutures' pause on its two Signature rows (`paused_through`, entered on Christopher's word).

Each firm closes or fails an account that goes too long without trading, and each one counts differently. Some count
any executed trade, some need a profit, and one needs profitable days. This page lists each rule, what resets it and
where it comes from. Fortuna keeps a dated ledger for every account in Christopher's copy groups and on the Perps desk,
and gives the next deadline in each check-in once one is within seven days.

**The rule this page serves:** a deadline is counted, never traded. No trade is placed just to keep an account alive
unless Christopher says so for that account, and when he does, it is the smallest size the firm counts.

## The rules

| Firm | Account stage | What keeps it alive | Window | If missed | Source in this repo |
|---|---|---|---|---|---|
| **TopOneFutures** | Every stage | At least one trade (and, by TopOne's separate rule, no trade shorter than 10 seconds) | **14 calendar days**, weekends and holidays included. Counted as **336 hours from the time of the last trade**, not from midnight (article dated Oct 16, 2026, read Dec 11, 2026) | **Hard breach**, closed for good | [`TopOneFutures/topone-rules.md`](./TopOneFutures/topone-rules.md) § Inactivity Rule |
| **TopOneFutures** | Ignite (instant funding) | At least one trade: the same clock as the row above (Christopher, Dec 12, 2026). The Ignite pages themselves state no inactivity rule | **14 calendar days**, to the hour and minute (336 hours). Before a first trade the count starts when the account is created, not when it is linked on HyperProp (the firm's support, relayed by Christopher, Dec 12, 2026) | Hard breach, by the general rule | Christopher, Dec 12, 2026; [`TopOneFutures/topone-rules.md`](./TopOneFutures/topone-rules.md) § Ignite (Instant Funding) |
| **Apex Trader Funding** | Performance Account (PA) | **2 trading days with ≥ $50 net profit** each | Rolling 30 calendar days | Closed for good, can't be reinstated. A day at breakeven or a small win doesn't count. | [`ApexTrader/apex-rules.md`](./ApexTrader/apex-rules.md) § Inactivity Rule |
| **Lucid** | Every stage | A trade that results in **≥ $1 net P&L** | 30 calendar days | Treated as abandoned and deleted. A breached account is also deleted 30 days after the breach unless it's reset. | [`Lucid/lucid-rules.md`](./Lucid/lucid-rules.md) § Inactivity Policy |
| **MyFundedPerps** | Evaluation | One executed trade (an order that doesn't fill doesn't count) | 30 calendar days | Failed | [`MyFundedPerps/myfundedperps-rules.md`](./MyFundedPerps/myfundedperps-rules.md) § Inactivity rules |
| **MyFundedPerps** | Funded | One executed trade | **7 calendar days** | Closed | same |
| **TakeProfitTrader** | Test (eval) | No inactivity rule found. The subscription renews every 30 days and progress carries over. | — | — | [`TakeProfitTrader/tpt-rules.md`](./TakeProfitTrader/tpt-rules.md) |
| **TakeProfitTrader** | **PRO bought under the earlier rules (legacy)**: Christopher's | A trade. The day that counts is **the day the trade is entered**, not the day it is closed | **Each calendar week** (Sunday to Friday). Not a rolling 7 days | The account can be lost | Christopher, Dec 12, 2026 (and Dec 9: the account keeps the rules in place when it was bought). [`TakeProfitTrader/tpt-rules.md`](./TakeProfitTrader/tpt-rules.md) § PRO Account: Staying Active |
| **TakeProfitTrader** | PRO bought now | One traded day (at least one round trip) | Each calendar month | Not stated on the page | TPT's [PRO Account Rules](https://takeprofittraderhelp.zendesk.com/hc/en-us/articles/15171769361053-PRO-Account-Rules), updated Dec 4, 2026, read Dec 11, 2026. The page names no legacy rule |
| **IQ Capital** | Core-DLL futures challenge **bought from Oct 22, 2026 (6 PM CET) on** | At least one trade. Opening or closing a position counts, and holding one does not pause the count (the firm's chat assistant, in Christopher's screenshots of Dec 12, 2026; an earlier note here, from a rule-change tracker, said an open position also counts) | **8 calendar days** | The account can be revoked for good | The firm's [Core-DLL Futures Challenge](https://support.iqcapital.io/en/articles/16087436-core-dll-futures-challenge) page, read Dec 12, 2026, and Christopher's screenshots of Dec 12, 2026. Before that: the firm's [General Rules](https://www.iqcapital.io/general-rules) and [Terms of Use](https://www.iqcapital.io/terms-of-use) §09, read Nov 30, 2026 (changed Oct 25, 2026). IQ's other plans were not read again |
| **IQ Capital** | Core-DLL futures challenge **bought before Oct 22, 2026 (6 PM CET)**: Christopher's, opened in early October 2026 | **No inactivity rule.** The account runs 30 days at a time and is extended by hand: see "Time limits" below | none | none for inactivity | The same page and screenshots. [`IQ Capital/iq-capital-rules.md`](./IQ%20Capital/iq-capital-rules.md) § Core-DLL Futures Challenge |
| **Legends Trading** | Master (funded) | Activity (the page does not define it) | **More than 20 trading days or 30 calendar days, whichever comes first** | Deactivated automatically | The firm's own help center: [Master Account Rules & Guidelines](https://knowledge.thelegendstrading.com/en/articles/12099648-master-account-rules-guidelines) (Jan 26, 2026) and [trading activity requirements](https://knowledge.thelegendstrading.com/en/articles/14062271-are-there-trading-activity-requirements-for-master-accounts) (Mar 13, 2026), read Dec 11, 2026. Christopher pasted the same sentence on Dec 9, 2026 |
| **Legends Trading** | Apprentice evaluation (the stage his account is in) | **No inactivity rule found** on the two help articles read: one trading day minimum, no maximum time, and the subscription renews | none found | none found | [`LegendsTrading/legends-rules.md`](./LegendsTrading/legends-rules.md). Not confirmed that none exists (2 of 14 articles read). Until Dec 11 this page counted 20 trading days for every Legends account |
| **MyFundedFutures** | Every plan bought since Aug 25, 2026 (the one-time payment model), simulated funded accounts included | One trade | **7 consecutive calendar days** | The account can be closed; a simulated funded account forfeits its profits | MFF's [Inactivity Rule](https://help.myfundedfutures.com/en/articles/16596524-inactivity-rule-one-time-payment-model) article (dated Nov 6, 2026), read Dec 12, 2026; MFF support to Christopher, Dec 4, 2026 |

Still open (Dec 12, 2026): whether Legends has any rule for the evaluation stage; whether Apex's rule for PA accounts also binds legacy evaluations. Answered by Christopher on Dec 12, 2026: TakeProfitTrader's legacy rule is the calendar week, and TopOne's 14 days apply to Ignite. Answered by TopOne's support the same day, as he relays it: before a first trade the 14 days run from the creation of the account.

**TopOne's support, December 2026.** Accounts cannot be paused for any reason. Support suggests a small trade on each
account every 10 days, which leaves four days before the 14-day limit. That is the firm's suggestion; the rule at the
top of this page still stands, and a trade is Christopher's to place.

## Rules that need money, not just a trade

Some rules count a trade only if it made money. A losing day or a breakeven day does nothing for them:

| Firm | What counts | Note |
|---|---|---|
| **Apex** (PA, funded) | **2 separate days, each closing ≥ $50 net profit,** in every rolling 30 days | A busy month of small losses still closes the account. Evaluations: no such rule in our notes. |
| **Lucid** | One trade with **≥ $1 net P&L** in 30 days | A scratch that pays fees doesn't count. |
| Every other firm above | Any executed trade | Size and result don't matter. |

**Apex evaluations, practised on the funded clock (Christopher, Dec 12, 2026).** The four Apex evaluation accounts are
practised against the funded account's 30-day clock: two days, each closing at least $50 net profit, in every rolling
30 days, counted 30 days from the last trade. Christopher's words: "Apex says 50days up to Jan31st but that doesnt
really make sense and we should plan/practice on Apex following the funded 30day clock." What Apex itself shows for
the evaluations ("50 days up to Jan 31st") is recorded as not understood and is not relied on. **Apex's own rule for an evaluation, in Christopher's plain words (his word of Dec 12, 2026):** "as simple as stay subscribed to pay to extend (your positive or drawdown balance) or cancel subscription that renews every 30days." So an evaluation lives while its subscription is paid. The subscription renews every 30 days. Paying extends the account with its balance as it stands, up or in drawdown. Cancelling ends it. This is his word, not a page of Apex's. The four evaluations are still practised on the funded 30-day clock above. The rule in the table above for PA accounts is
unchanged.

## Time limits to pass an evaluation

Some evaluations have a deadline to pass, on top of any inactivity rule. This isn't an inactivity clock, but it ends an
account's road to funding just as surely:

| Firm | Account | Window | If missed |
|---|---|---|---|
| **TopOne** | Elite ACCESS evaluation (one-time $39 entry, no monthly fee) | **30 days** to reach the 6% target | The account can never be funded. It stays visible on the dashboard, which looks like it's still alive. ([`topone-rules.md`](./TopOneFutures/topone-rules.md) § Elite ACCESS; confirmed by TopOne's support agent to Christopher, Nov 30, 2026) |
| TopOne | Elite, Elite DAILY | no set limit | — |
| **MyFundedFutures** | A Signature account received free through a giveaway | **30 days** from the day it is issued and activated | It expires (MFF support to Christopher, Dec 11, 2026). Accounts that are bought have no expiry date, by the same answer |
| **IQ Capital** | Core-DLL futures challenge bought before Oct 22, 2026 (6 PM CET) | **30 days at a time.** Each further 30 days is an extension bought by hand in the dashboard ($19) | Without an extension, access to the account is revoked for good (the firm's Core-DLL page, read Dec 12, 2026). Accounts bought later have no time limit. The day of the month is in [`RENEWALS.md`](./RENEWALS.md) |
| Legends | Apprentice evaluation | no maximum time ([1 Day Minimum Rule](https://knowledge.thelegendstrading.com/en/articles/12099542-what-is-the-1-day-minimum-rule), read Dec 11, 2026) | nothing to miss |

Payout rules aren't activity rules. TopOne's five profitable days of $250 or more before a payout, for example,
decide when you can get paid, not whether the account stays open. They live in each firm's rules file.

**Renewals and extensions are not inactivity clocks either.** A subscription that renews, or an extension that must
be bought, has its day of the month in [`RENEWALS.md`](./RENEWALS.md).

## How to count

- **Day 0 is the day of the last trade that counts.** For TopOne, trade by day 13 to be safe. For the 30-day rules,
  trade by day 29.
- **The count includes weekends; the day to act on never is one.** Every firm here counts calendar days, Saturdays and Sundays included, so a count can end on a Saturday. No futures session opens on a Saturday, and a Sunday's session opens at 18:00 New York time and carries Monday's date (MyFundedFutures showed a Sunday 23:57 entry as "Last trading activity: 2026-12-14", a Monday; Christopher's screenshot of Dec 18, 2026). So when a count ends on a Saturday, a Sunday or a day the exchange is closed (Dec 25, 2026 and Jan 1, 2027 are both Fridays), **trade on the last session day before it**. The tray says both: "trade by Fri Dec 18, 1 day left (the count ends Sat Dec 19, which has no session)". Christopher, Dec 19, 2026: "the calendar days need to include the weekends but I cant ever have it tell me to trade by Saturday".
- **A firm may pause its own count.** MyFundedFutures paused its inactivity rule across all plans from Dec 14, 2026 through Jan 3, 2027: no warnings or breaches in the pause, the days in it do not count, evaluation and simulated funded accounts are covered, and tracking resumes Monday Jan 4 (its announcement of Dec 15, 2026; Christopher's screenshot of Dec 19). Its dashboard on Dec 18 showed "Inactive for 0 days" and "7 days left" beside a last activity of Dec 14. In the ledger a paused account carries `paused_through` (here `2027-01-03`): day 0 becomes that day, or the last trade if later, so the Signature accounts are due by **Fri Jan 8, 2027** (the count ends Sat Jan 9). All other rules stay the same.
- **A holiday the exchange lists has no session of its own, and a short day is not a day to plan on** (Christopher, Dec 22, 2026: "plan for any holidays the CME acknowledges even if our firm is gracious with us", and of the short sessions, "it would be better to find a more solid setup a day ahead of it"). CME's own hours for ES show why: on Martin Luther King Day trading halts at midday and every trade of that day carries **Tuesday's** date, as a Sunday evening's carries Monday's. So the tray names the last **full** session before a deadline. A day that closes early (Dec 24, 2026 closes at 13:15 New York time) is named as the reason and kept as the last resort: "trade by Wed Dec 23, 1 day left (Thu Dec 24 closes early; the count ends Fri Dec 25, which has no session)". The list runs through 2027: Dec 25, 2026; Jan 1, Jan 18, Feb 15, Mar 26, May 31, Jun 18, Jul 5, Sep 6, Nov 25 and Dec 24, 2027; short days Dec 24, 2026, and Nov 26 and Dec 23, 2027 (those two on the usual pattern, hours not read yet). Source: CME Group's holiday calendar (cmegroup.com/trading-hours.html) and its hours for ES, read Dec 22, 2026. The list lives in the vault's `scripts/machine-daily-check.py` (`NO_SESSION_DAYS`, `SHORT_SESSION_DAYS`); within 60 days of its end a row in the tray asks for the next year. Perps trade every day, so only a futures firm's clock should ever be read this way; the tray applies it to every row, which is the cautious side.
- **Which day is the day of the trade differs by firm.** TakeProfitTrader counts the day a trade is **entered**: one entered on a Tuesday and closed on the Wednesday counts for the Tuesday (Christopher, Dec 9, 2026). Its legacy PRO rule is counted by the calendar week, Sunday to Friday (Christopher, Dec 12, 2026). TopOne counts 336 hours from the time of the last trade. Enter the date the firm would count.
- **Trading days are not calendar days.** Legends' Master rule counts both. Twenty trading days are never fewer than 28 calendar days, so a count of 28 calendar days is always inside that rule.
- **Apex's rule needs two dates.** One date cannot show two days of $50 or more in a rolling 30. So the ledger holds an Apex account under a kind of its own, which the tray lists and does not count, until the two most recent $50 days are entered; the count then runs 30 days from the older of the two (Dec 12, 2026).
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
- **The Runbook tray (since Dec 11, 2026)** has an entry "I traded today": it writes today's date into the ledger for the accounts Christopher ticks. The ledger is still Fortuna's file; where the two disagree, the newer date stands.
  The tray is the small menu-bar app this clock is read from each day, and it is public now: its home is
  [drasticstatic/runbook-tray-public](https://github.com/drasticstatic/runbook-tray-public), with a page of its own at
  [drasticstatic.github.io/runbook-tray-public](https://drasticstatic.github.io/runbook-tray-public/). Come and see how
  the checks and the clocks get to the menu bar.
  **How the clock works,** with a worked example and a small version to make yourself, is its own page there:
  [The inactivity clock](https://github.com/drasticstatic/runbook-tray-public/blob/main/walkthroughs/INACTIVITY-CLOCK.md).
- **The ledger's order and close times (since Dec 12, 2026):** its entries follow Christopher's TradeCopia layout, by close times, and each may carry the firm's own daily close, which the tray can show.
- **TradeCopia 3.2.2 (Nov 2026)** added AI Agents (beta), which can read accounts, reports and copy groups. If
  Christopher connects it, the ledger can come from TradeCopia directly instead of screenshots. Its write abilities
  (copying on or off, multipliers) would be denied to the headless passes, like every MFP write tool not on the card.
