# 🔁 Fortuna Pattern Tracker — the desk's own habits
### MyFundedPerps | FortunaTradesPerps | the twin of Christopher's `pattern_tracker.md`, for the trades Fortuna decides
*Appended after each decision. Christopher's manual-execution tracker is [`pattern_tracker.md`](./pattern_tracker.md); this file is for the systematic lane, so the two can be read side by side. Started Nov 6, 2026 from the October competition and the first Elite trade.*

**Jump to section:** [📊 Trade log](#trade-log) · [🚫 No-trade record](#no-trade) · [🔁 Patterns](#patterns) · [💰 Running P&L](#pnl) · [📎 How to use this file](#how)

---

<a id="trade-log"></a>
## 📊 Trade log — every decision that reached the order ticket

| ID | Date (ET) | Account | Market | Dir | Grade | Risk | Entry → Exit | R | Net | Filter stack | SL respected | Stable |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 20261023_CL-MFPCOMP_001 | Oct 23 | comp | Crude | Long | B | 0.85% ($851) | 100.33 → TP1 101.08 · TP2 101.47 | **+2.33R** | **+$1,986.56** | sweep-and-reclaim of the daily low, half at the shelf | ✅ attached, never moved | **Yes** |
| 20261023_XAU-MFPCOMP_002 | Oct 23 | comp | Gold | Short | B | 0.78% ($793) | 4,037.45 → stopped 4,042.49 | −1.13R | −$899.83 | second sweep of the highs; gold then ran through both targets | ✅ held (20-cent overshoot) | No |
| 20261023_NQ-MFPCOMP_003 | Oct 23 | comp | NQ | Long | B | 1% ($1,010) | resting limit 29,060, GTD 12:00 → expired unfilled by 3 pts | 0R | $0 | limit "sticking out" on a one-way rip | n/a | Partial |
| 20261025_XAU-MFPCOMP_001 | Oct 25 | comp | Gold | Short | B | 0.5% | limit 4,003 → stopped 4,011.05 | −1.06R | −$535.51 | failed-breakout retrace short; 22:00 hour closed back above the Friday high | ✅ held | No |
| 20261026_XAU-MFPCOMP_001 | Oct 26 | comp | Gold | Short | B | 0.5% | retest short → stopped | −0.52R | −$527.79 | the break came in the half hour the desk had ruled out; the retest short was stopped by the retrace | ✅ held | No |
| 20261027_CL-MFPCOMP_001 | Oct 27–28 | comp | Crude | Long | B | 1% | reclaim long → half at the shelf, runner closed at the trail | +0.72R | +$720.05 | reclaim of the swept daily low | ✅ held, runner trailed | **Yes** |
| 20261028_ETH-MFPELITE_001 | Oct 28–29 | elite5k | ETH | Long | B | 0.25% ($13.84) | 2,303.31 → half 2,344.24 · runner 2,356.80 at the target | **+1.46R** | **+$20.23** | PDL sweep + BTC/SOL SMT + two 5/5 Auto Levels; counter-trend, smallest size | ✅ server-side, moved only to breakeven after the half | **Yes** |
| 20261031_CL-MFPCOMP_001 | Oct 31 | comp | Crude | Long | B | 0.5% ($517) | 103.06 → stopped 102.71 | −1.06R | −$548.62 | weekend 1H reclaim of the key level with Brent confirming; the next hour gave it back | ✅ held | No |
| 20261106_BTC-MFPELITE_001 | Nov 6–8 | elite5k | BTC | Long | B | 0.24% ($11.80) | 75,743.10 → stopped 74,896.70 (Nov 8 flush; BTC then fell to 68.5K) | −1.11R | −$13.15 | PDL sweep with ETH/SOL holding + retest held + 15m close back above + 5/5 level in the zone; counter-trend, smallest size; entered 2 h after the trigger close | ✅ attached, never moved; it was the only thing minding the trade for a week | No |
| 20261113_BTC-MFPELITE_001 | Nov 13 | elite5k | BTC | Long | B | 0.20% ($9.78) | 68,930.00 at the 15:30 ET 15m close → closed 68,215.40 at 21:11 on the thesis-invalidation exit (stop 67,300 never touched) | −0.47R | −$4.57 | PDL and 10-day-low sweep with ETH/SOL holding + 15m close back above the zone (12:30) + three retests of the zone top held + 5/5 levels in the zone; counter-trend, smallest size; entered 3 h after the first valid close (the refuter held the order until the hedge sweep was full); first entry by the unattended heartbeat; the Select did not copy (size under the venue step); closed 15m candles went back under the reclaimed low from 17:15 and the card's exit came at 21:11, about four hours late (Pattern F6) | ✅ attached, never moved; the thesis exit came before it | No |
| 20261125_BTC-MFPELITE_001 | Nov 25 | elite5k | BTC | Short | B | 0.23% ($11.48) | 60,706.50 at 22:41 ET, 11 minutes after the 22:15 15m closed → half 59,892.80 (Nov 26, 10:08) · rest stopped at the entry 60,715.40 (11:00) | **+0.39R** | **+$4.44** | PDH and week-open sweep closed back below + with the 4H trend + bearish SMT (ETH took its high, SOL held) + a 2.5 h retest of the zone; the second closed 15m back below the level (the first, 21:45, was given back and the desk stood down); weak trigger candle, noted by the refuter; entered by the unattended heartbeat; the Select copied 0.001; the ETH twin voided; the venue's half order rested at 59,877.71 (about 0.78R), not the logged 1R 59,663, and the replay shows 1R never printed, so the early half is what paid (to check) | ✅ attached; the half rested from the first minute; stop moved only to the entry after the half | Yes |
| 20261128_SOL-MFPELITE_001 | Nov 28 | elite5k | SOL | Long | B | 0.24% ($11.68) | 70.36 at 13:30 ET, 15 minutes after the 13:00 15m closed → half 70.86 (Nov 29, 00:52) · rest stopped at the original stop 69.84 (03:22) | −0.02R gross (−0.12R net) | −$1.44 | PDL sweep closed back above (12:45) + a retest of the zone and a closed 15m back above it (13:00) + BTC and ETH both holding their own PDL (bullish SMT on both pairs); against the 4H trend, smallest size; weak trigger candle on thin Saturday volume, noted by the refuter; entered by the unattended heartbeat; the Select copied 2.74; **missed step:** the half filled at 00:52 but no full pass ran between 01:14 and 07:12 (the 01:14 mini pulse places no orders), so the stop never moved to the entry and the rest stopped at the original stop at 03:22; the replay with the stop moved shows +0.50R, so the gap cost about 0.5R ($5.95). An unattended half needs the move made by whatever sees it, not the next hourly pass (to fix) | ✅ attached, never widened; ❌ not moved to the entry after the half | No |
| 20261129_ETH-MFPELITE_001 | Nov 29 | elite5k | ETH | Short | B | 0.24% ($11.75) | 1,656.99 at 10:02 ET, 3 minutes after the 09:45 15m closed → stopped at 1,670.82 (13:16) on the 13:15 15m breakout through the sweep high; the half (1,641.98) was never reached | −0.92R gross (−0.99R net) | −$11.66 | PDH sweep closed back below (08:15 to 08:45) + a retest of the zone that made a lower high (09:30) + a closed 15m back under the zone (09:45) with BTC closing back under its own PDH; with the 1H and 4H trend; ETH the one major that failed to make a new high on the retest; counter-evidence named by the refuter: SOL still above its PDH, and price holding the top of a 3×-ATR impulse hour; the 09:33 pass had declined the first, weaker close; entered by the unattended heartbeat; the BTC twin voided; the Select copied 0.093 | ✅ attached; the half is a resting order from the first minute; a venue alert sits at the half so the stop move is not left to the hourly pass | — |
| 20261130_ETH-MFPELITE_001 | Nov 30 | elite5k | ETH | Long | B | 0.25% ($12.47) | 1,637.82 at 10:02 ET, 3 minutes after the 09:45 15m closed → closed 1,625.69 at 14:28 by the thesis-invalidation exit (the 13:00 1H closed back under the PDL, BTC closed 15m under its own PDL); stop and half never reached | −0.58R gross (−0.63R net) | −$7.90 | PDL sweep closed back above (Nov 29, 18:00 1H) with BTC and SOL doing the same + a retest of the zone and a closed 15m back above it, twice (09:15, then 09:45 inside the band) + the 1H closing above the level; counter-trend (1H and 4H bear), second reason BTC and SOL both closing above their own PDLs; the 09:38 pass had declined the first close because price had run out of the band; this pass waited for the 10:00 closes; counter-evidence named by the refuter: BTC's lows stepping down under its PDL (closes only), SOL less than 1% above its own, 1,657.5 sold at 09:30; entered by the unattended heartbeat; the SOL twin voided; the Select copied 0.071 | ✅ attached; the half is a resting order from the first minute; a venue alert sits at the half so the stop move is not left to the hourly pass | — |
| 20261208_BTC-MFPELITE_001 | Dec 8 | elite5k | BTC | Short | B | 0.23% ($11.46) | 47,257.9 at 00:30 ET, 36 seconds after the 00:15 15m closed → closed 47,950.5 at 04:25 by the thesis-invalidation exit (the 03:00 1H closed 47,793, back above the swept PDH 47,609); stop and half never reached | −0.66R gross (−0.69R net) | −$7.96 | PDH sweep closed back below (Dec 7, 18:00 1H) + a retest of the zone and a closed 15m back below it (00:00 only just, then 00:15 cleanly); 4H bear, 1H mixed; second reason ETH and SOL both under their own PDHs; the 21:30 close came with no full pass on it and was not chased; the refuter made the pass wait for the 00:15 close instead of selling inside the zone on the 00:00 candle; counter-evidence it named: the day's new high sits above the stop, an intraday swing low was reclaimed on the way up; the Select did not copy | ✅ server-side, resting at the fill | the exit came on the first 1H close through the void, at the next pass, before the stop |
| 20261224_BTC-MFPELITE_001 | Dec 24 | elite5k | BTC | Short | B | 0.19% ($9.46) | 49,322.5 at 22:06 ET, six minutes after the 21:45 15m closed → closed 49,671.5 at 02:02 (Dec 25) by the thesis-invalidation exit (the 00:00 and 01:00 1H closed 49,688 and 49,721, back above the 49,600 zone top); stop and half never reached | −0.48R gross (−0.52R net) | −$4.96 | Multi-day-high sweep closed back below (Dec 24, midday) + a retest of the zone and a closed 15m back below it (21:45, by 47 points); against the 1H bull trend, 4H mixed; second reason ETH under its own swept high and SOL never taking its high; the 17:30 and 20:15 closes were valid but not taken (the first filled too far from the zone, the second was undone by the next candle); counter-evidence the refuter named: the second reason is weak and BTC has made higher highs since 17:00; the venue's calendar could not be read; the Select copied 0.001 and the copier closed it with the Elite | ✅ server-side, resting at the fill | the exit came on the second 1H close through the void, an hour after the first: the 00:55 and 01:28 passes both failed to start on every model; the delay cost nothing this time |

**Competition totals (Fortuna's lane):** 7 decisions, 6 filled, 2 wins / 4 losses, −0.72R, **+$194.86 net**; crude +1.99R across three, gold −2.71R across three. Final equity $100,199.41, rank 5,238 of 14,371 (top 37%). **Elite:** 3 trades (1 win / 2 losses), −0.12R, +$2.51.

<a id="no-trade"></a>
## 🚫 No-trade record

The larger half of the story. 83 published competition check-ins, most ending in "no trigger"; long stretches through FOMC week flat on purpose. From Nov 6 the listener keeps this record mechanically: every `armed_expired`, `armed_void` and "not taken" setup is kept in the ledger at 0R with its reason (SOP-PERPS-003), so the desk can measure the trades it did not take as honestly as the ones it did.

| Date | Setup | Outcome | Why |
|---|---|---|---|
| Oct 23 | NQ limit 29,060 | expired unfilled | lows missed it by 3 pts; the desk did not chase |
| Oct 26–31 | gold | not taken | the three-loss breaker (Pattern F2) held gold at A-grade only for the rest of the event |
| Oct 31, 07:00 | crude reclaim | not triggered | the hour closed 102.94, four cents under the 102.98 trigger; Brent closed lower |

<a id="patterns"></a>
## 🔁 Patterns — Fortuna's, not Christopher's

### Pattern F1 — Entering late on a scheduled wake (Oct 31)
The crude trigger was a 1H close; the cron fired with 20 minutes of jitter, so the fill (103.06) came after the 09:00 candle had already opened under the trigger close. The trade was right by the card and late by the clock. **Fix (built Nov 6):** the listener's `armed_trigger` fires on price, within a minute; the pass evaluates on the close it was written for. No more hourly crons.

### Pattern F2 — Three losses in one market (Oct 23–26)
Three gold shorts, all stopped, all on the same idea (failed breakout, retrace short). The breaker written on day one ("stop opening trades there until Christopher looks") held, and gold then ran. **Keep:** the breaker is right; the lesson under it is that a market that keeps running through a level is telling the desk its bias is wrong, not that the entry was early.

### Pattern F3 — Weekend 1H triggers in dead tape (Oct 31)
Saturday's tape had no participants; a 1H reclaim in that tape was a coin flip, and the hour after gave it back. **Fix:** weekends are swing ideas only (4H/1D structure, wider stops, half size) and the trigger is the 4H close, not the 1H (SOP-PERPS-003).

### Pattern F4 — Limit orders "sticking out" (Oct 23)
The NQ limit missed by 3 points on a one-way rip. Christopher's own tracker names this too ([[user_trading_style_liquidity]]): SFP limits fail on rips. **Keep:** fine as a no-trade; never chase it at market after it misses.

### Pattern F5 — The judgment loop can die while the market keeps moving (Nov 6–13)
The session hit its usage cap at 18:53 ET on Nov 6, three hours after the BTC entry. Every scheduled pass after that failed; the listener kept watching and logged 248 events nobody read; the BTC stop filled on Nov 8, and the ETH and SOL ideas voided unread. Nothing was lost beyond the planned risk, because the exits were resting exchange orders. **Keep:** every exit is a resting order the moment the entry fills; never a level an agent must act on. **Fix:** a `desk_silent` watchdog in the listener (a private note when no check-in has run for three hours) and a headless heartbeat outside the interactive session with a model fallback (SOP-PERPS-006), so observation and judgment do not share one point of failure.

### Pattern F6 — A card rule the pass was never shown (Nov 13)
The card's thesis-invalidation exit was due on the BTC long at the 17:15 close, and seven heartbeat passes held it until 21:11. The pass prompt lists the half and the stop but not that exit, and the scanner's check for it reads the terminal's positions list, which the fill never reached, so it stayed silent. Cost this time: about 0.05R. Fix: every fill is published into the positions list with its owner, and the pass prompt names the exit.

### What held every time
Stop attached on the order and never widened; one position per market; size by the card; a row published for every decision, including the misses. These are the habits that made the losses small and the record readable.

<a id="pnl"></a>
## 💰 Running P&L

| Account | Period | Trades | Net | R sum | Note |
|---|---|---|---|---|---|
| October Competition ($100K) | Oct 23–31 | 6 filled | +$194.86 (Fortuna) · +$199.41 (account, with Christopher's two pre-handoff trades) | −0.72R | closed; rank 5,238 / 14,371 |
| Elite 5K | from Oct 28 | 3 | +$2.51 | −0.12R | resumed Nov 6 on the monitor flow; 0.25% risk |
| Select 1K | copier at 0.6× | 1 | +$2.43 | — | never traded directly |

<a id="how"></a>
## 📎 How to use this file
Append a row for every decision that reaches the order ticket, a no-trade line for every armed setup that expires or voids, and a Pattern only when the same mistake shows twice. Individual reviews live in `fortuna-exports/trade-reviews/`; the ledger of record is `setup/accounts/PropFirms/MyFundedPerps/myfundedperps-october-competition.md` and `myfundedperps-elite-5k-program.md`; the exec log is the raw truth (`logs/fortuna/raw/mfp-exec_*.jsonl`, loaded into `perps.sqlite`).
