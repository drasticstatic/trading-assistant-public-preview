# Legends Trading — Rules Reference

> **Placeholder — pending ingestion.** This account (`LTATAWILS505979773437`, won via a KnightTrader giveaway, joined TradeCopia's Group A as a follower Sep 25, 2026) doesn't have its full rules doc written up yet. That work is being handed to the `trading-resurrect` session — see the `20260927_trading-resurrect-handoff.md` handoff in `[private agent notes]` for context.
>
> **Dec 11, 2026: no longer only a placeholder.** The two rules Christopher pasted on Dec 9, 2026 are below, each checked against the firm's own help center (knowledge.thelegendstrading.com, read Dec 11, 2026 through Firecrawl as a live fetch, because the site refuses a plain fetch). His Legends accounts are Apprentice evaluations (Christopher, Dec 10, 2026). The firm is Legends Trading Group at thelegendstrading.com; legendstrading.com is an unrelated group.

## What's confirmed so far

- **No MBT (Micro Bitcoin futures) trading permitted** on Legends accounts, same restriction as Lucid — this is already reflected in TradeCopia's own Group A name (`NoNews:TPT&LGNDMaxFund | LFlex=NewsAllowed; Lucid/LGND=NoMBT`) and in `prop-firm-rules.html`'s Copy-Trading section.
- Legends is "highly correlated with Lucid" in structure per available info — treat any Lucid-derived assumption as a starting hypothesis only, not confirmed, until the real rules doc lands here.

## Apprentice evaluation (the stage his accounts are in)

**Christopher's paste, Dec 9, 2026** (the firm's words):

> "To be considered for a Master Trading Account, candidates must achieve the targeted profit goals designated in their selected plan and trade for a minimum of 1 day."

**The firm's page says the same.** [Apprentice Evaluation Guidelines](https://knowledge.thelegendstrading.com/en/articles/12099518-apprentice-evaluation-guidelines) (dated Jan 26, 2026) carries that sentence word for word, and [What is the 1 Day Minimum Rule?](https://knowledge.thelegendstrading.com/en/articles/12099542-what-is-the-1-day-minimum-rule) (dated Jan 21, 2026) adds that there is no maximum time to pass. Both read Dec 11, 2026.

| As the help center gives it (Jan 26, 2026) | 50K | 100K | 150K |
|---|---|---|---|
| Minimum trading days | 1 | 1 | 1 |
| Profit target | $3,000 | $6,000 | $9,000 |
| Consistency target | None | None | None |
| Max loss limit (EOD trailing) | $2,000 | $3,000 | $4,500 |
| Daily loss limit | None | None | None |
| Max positions | 2 minis / 20 micros | 4 minis / 40 micros | 6 minis / 60 micros |
| Activation fee | $99 | $129 | $149 |

- A subscription that reaches its renewal date short of the target rolls its positive balance over.
- Trading runs from the market open to one minute before the close. No blackout days.
- Prohibited: trade flipping (in and out within seconds) and hedging (opposing or offsetting positions across the same or similar product groups).
- **No inactivity rule for the evaluation stage** was found on these two articles. Not confirmed that none exists: the collection has 14 articles and two were read.
- ⚠️ **The firm's two pages do not agree.** The marketing page [thelegendstrading.com/plans](https://thelegendstrading.com/plans) (read Dec 11, 2026) shows plan cards with a 30% consistency rule, 4 minimum days, larger contract caps and a 25K size, while its own FAQ on the same page speaks of 1 day. The help center also lists an "Apprentice Plan Update" article and a "Legacy Account Information" collection, neither read. **Which set binds his accounts: not confirmed.** Read the plan shown in his dashboard, or ask Legends.

## Master account (funded)

**Christopher's paste, Dec 9, 2026** (the firm's words):

> "Please be aware that Master accounts that remain inactive for more than 20 trading days or 30 calendar days, whichever occurs first, will be automatically deactivated. Your minimum daily profit needs to be as follows: $200+Per day; Any day below, will not be counted towards your trading day; however, you can keep the profit and will be added towards your balance."

**The firm's page says the same.** [Master Account Rules & Guidelines](https://knowledge.thelegendstrading.com/en/articles/12099648-master-account-rules-guidelines) (dated Jan 26, 2026) carries both sentences, and [Are there trading activity requirements for Master Accounts?](https://knowledge.thelegendstrading.com/en/articles/14062271-are-there-trading-activity-requirements-for-master-accounts) (dated Mar 13, 2026) repeats the first. Both read Dec 11, 2026.

| As the help center gives it (Jan 26, 2026) | 50K | 100K | 150K |
|---|---|---|---|
| Profit target, first payout | $3,000 | $5,000 | $7,500 |
| Profit target, later payouts | $2,000 | $3,000 | $4,500 |
| Consistency target | 35% | 35% | 35% |
| Max loss limit (EOD trailing; stops at the starting balance plus $100) | $2,000 | $3,000 | $4,500 |
| Daily loss limit | None | None | None |
| Max positions | 2 minis / 20 micros | 4 minis / 40 micros | 6 minis / 60 micros |
| Max payout | $1,200 | $2,000 | $2,500 |
| Minimum trading days | 7 | 7 | 7 |
| Scaling | None | None | None |

- **Inactivity:** more than 20 trading days or 30 calendar days without activity, whichever comes first, and the account is deactivated.
- **A trading day counts only at $200 or more of profit that day.** A smaller day's profit stays in the balance but is not a trading day.
- **Tier 1 news:** no trading from 2 minutes before to 2 minutes after a release.

## Still needed

Which plan his accounts are on (the help center's table or the plan cards), the news policy for the evaluation stage, the copy-trading rule (nothing published; see [`../AUTOMATION-RULES.md`](../AUTOMATION-RULES.md) § Legends Trading Group), the reset rules, and the "Prohibited Conduct" collection (4 articles, not read). Same shape as the other `setup/accounts/PropFirms/*/`-rules.md` docs in this repo.
