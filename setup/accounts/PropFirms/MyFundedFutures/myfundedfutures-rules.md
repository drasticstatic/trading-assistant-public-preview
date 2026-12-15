# MyFundedFutures (MFFU) — Rules Reference
> Compiled Oct 28, 2026 by Fortuna from the MFFU Help Center ([News Trading Policy](https://help.myfundedfutures.com/en/articles/8230009-news-trading-policy), updated Aug 31, 2026; [Permitted Times to Trade](https://help.myfundedfutures.com/en/articles/9558251-permitted-times-to-trade), Aug 24, 2026). MFFU is the futures parent of MyFundedPerps ($225M+ paid out since 2023). Plan-level numbers (Starter / Expert / Milestone / Builder, drawdown type, consistency, payout cadence) are **not** in this file yet: read them from the live plan pages when Christopher picks a plan (⚠️).
>
> **Status (Oct 28, 2026):** no MFFU account yet. Christopher intends to trade MFFU alongside the MFP perps accounts "when the time comes" (Oct 28, 2026).
>
> **Status (Dec 11, 2026):** one account since early December 2026: a Signature 2.5K evaluation. He trades it by hand on HyperProp, in a TradeCopia copy group (Christopher, Dec 10, 2026). What MFF support told him about it is in the next section. Dec 12, 2026: he plans a Signature 5K and a Rapid account before the year ends.
>
> **Status (Dec 14, 2026):** the 5K is open and follows the Signature 2.5K "at 1x multiplier" in TradeCopia (Christopher, Dec 14, 2026). Both took the trade entered on Dec 13, 2026.

## What MFF support told Christopher (Dec 4, Dec 11 and Dec 12, 2026)

Answers from MFF's support chat to him. Only the inactivity rule was also read on MFF's own page (Dec 12, 2026). A written answer outranks a page; keep the chat.

| Point | The answer | When |
|---|---|---|
| Inactivity on the Signature account | 7 calendar days with no trade can close it. Positions close by 16:10 ET. MFF's own [Inactivity Rule](https://help.myfundedfutures.com/en/articles/16596524-inactivity-rule-one-time-payment-model) article (dated Nov 6, 2026, read Dec 12, 2026) says the same for every account bought since Aug 25, 2026, simulated funded accounts included: 7 consecutive calendar days | Dec 4, 2026 |
| Consistency on the Signature 2.5K | None, at any stage | Christopher, Dec 10, 2026 ("confirmed with MFF") |
| Expiry | A giveaway account expires 30 days after it is issued and activated. Accounts that are bought have no expiry date | Dec 11, 2026 |
| "One Signature account" | The limit is on Sim Funded accounts, not on evaluations | Dec 11, 2026 |
| A second passed evaluation | It waits, dormant, until a funded place is free. The same on every plan | Dec 11, 2026 |
| First-time offers | Once any account has been received, the holder is no longer a first-time purchaser | Dec 11, 2026 |
| A trade at the next open, after a last trade on Dec 7 | "if you last trade was on December 7, taking a trade when market opens will keep your account from breaching due to inactivity." Their answer for that case on that day, not a general rule: keep counting by the article | Dec 12, 2026 (MFF support, by chat or email, as pasted by Christopher) |

**Christopher's observation (Dec 14, 2026):** the Signature 2.5K's own page says of that account: "Doesn't count toward your one-Signature limit". Source: Christopher, Dec 14, 2026. The screenshot it was read from is not filed yet: it was not among his Dec 14 screenshots on this Mac (his screenshot of the account's page, `Screenshot 2026-12-14 at 01.31.49.png`, shows the plan as "MFFU Signature 2.5k - Eval" but not this line). Read beside the Dec 11 answer above, which puts the one-Signature limit on Sim Funded accounts.

**Failed to Funded** ([myfundedfutures.com/failedtofunded](https://myfundedfutures.com/failedtofunded), read Dec 11, 2026): 70% off a first Builder account, for new MFFU users only, on proof from another futures prop firm (a failed evaluation, a blown funded account or a receipt) from the last 90 days. The page gives no end date. By the answer above it no longer applies to him.

## News trading (verified Oct 28, 2026)
**Applies to every account, all releases:** no straddles/strangles or other strategies that exploit the news burst; no masking news trades as a normal strategy; stick to the regular system and standard entry rules; **no open positions or working orders (including limits) from 2 minutes before to 2 minutes after any data release.** Example from the article: news at 8:30 means flat by 8:28:00, re-enter after 8:32:00.

**Tier 1 releases** (FOMC decisions, FOMC minutes, the Employment Report, CPI; EIA for energy traders; agricultural reports for ag traders):

| Account | Tier 1 trading |
|---|---|
| All evaluations · Builder plans | Permitted (the 2-minute flat rule still applies) |
| Rapid Sim Funded · Pro Sim Funded | **Prohibited** |

MFFU publishes the full-year Tier 1 calendar as two images in the article (the general list and the EIA/ag list). EIA is every Wednesday 10:30 ET except holiday weeks. The trader is responsible for schedule changes.

**Fortuna's read:** this is stricter than MFP (which only restricts funded accounts and allows holding through a release). On MFFU a position held into a Tier 1 release on a Rapid/Pro funded account is a breach, and on any account the order book must be empty 2 minutes either side. The terminal's `calendar.json` buffer (30 min) already covers it; the hard part is **cancelling resting limits** before the window, which the perps pre-flight does not yet say. Add it when the first MFFU account opens.

## Permitted times (verified Oct 28, 2026)
- Trade from the Globex open **18:00 ET** until **16:10 ET** the next day; open positions are **auto-closed at 16:10 ET** on normal days (holiday hours are announced and are *not* auto-liquidated: the trader must close or the account breaches).
- Do not keep re-sending orders after 16:10; a late fill can disqualify the account.
- Illiquid hours are allowed at the trader's discretion.

## Still to read from the live site (⚠️)
Plan matrix (sizes, prices, targets, drawdown type per plan, DLL, consistency, minimum days), the Fair Play article, the live-account FAQ, copy-trading policy between MFFU accounts and with MFP, and the payout schedule. Link them here when done.

## Repo links
- Perps sibling: [`../MyFundedPerps/myfundedperps-rules.md`](../MyFundedPerps/myfundedperps-rules.md)
- Progression roster: [`../prop-firm-progression.md`](../prop-firm-progression.md) · Human pre-flight: [`../../../prop-firm-rules.html`](../../../prop-firm-rules.html)
