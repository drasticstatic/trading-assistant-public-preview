# IQ Capital — Rules Reference (Futures)
> Compiled Oct 28, 2026 by Fortuna from the live product page ([iqcapital.io/futures](https://www.iqcapital.io/futures)) and the firm's footer/imprint. Help center: [support.iqcapital.io](https://support.iqcapital.io/en/). The news policy, payout cadence details and the funded-stage rules were **not** yet read from a primary source: verify live before acting on them (items marked ⚠️).
>
> **Dec 12, 2026:** the Core-DLL challenge's rules by purchase date were added below, from Christopher's screenshots of that day and the firm's own page.
>
> **Status:** Christopher opened an IQ Capital futures evaluation in early October 2026 (it appears in the read-only Tradovate MCP as the IQCAPITAL profile, created Oct 2, 2026; flat as of Oct 28). Which plan and size it is, and its fills so far, still need to come from him or the CSV staging folder (`/import-trades`).

## Who they are
- Brand of **BEYOND IQ CAPITAL LTD** (Saint Lucia, company no. 2026-00296); paying agent Payora Group Limited (Cyprus). Crypto, CFD and futures prop house; the futures line is new in 2026 and connects to **Tradovate**, Quantower, ATAS and Deepchart (Tradovate Prop announced the partnership). Marketing: backed by Phemex ($10M+ institutional capital), 20,000+ funded traders, $5.5M+ paid out, Trustpilot 4.7.
- Futures products: **Core** (one-day pass), **Rapid** (faster payouts), **Instant Funding** (skip the challenge). The table below is the Core line as shown on Oct 28.

## Futures evaluation (Core line, live page Oct 28, 2026)

| | 50K | 100K |
|---|---|---|
| Price | $245 (promo $49, one-time fee; "from $9" with coupon) | $475 (promo $95) |
| Profit target | **$3,000 (6%)** | **$6,000 (6%)** |
| Max drawdown | **$2,000, EOD trailing** | **$3,000, EOD trailing** |
| Daily loss limit | $1,000 * | $1,500 * |
| Consistency | None | None |
| Duration | 90 days | 90 days |
| Max accounts | 10 | 10 |

\* the asterisk on the live page is not explained on the product card: ⚠️ check whether the DLL is soft (locks the day) or hard (breach), and whether it applies only on the "Daily Loss Limit" variant of the plan (the checkout preselect is `fut-dll-challenge-*`, which suggests a DLL and a no-DLL variant exist). **Answered Dec 12, 2026 for the Core-DLL plan:** see "Core-DLL Futures Challenge: the rules by purchase date" below.

Other claims on the page: up to 90% profit split (third-party reviews say Core 90/10, Rapid 80/20 ⚠️), up to **2 forgiven breaches**, up to 10 accounts at once, up to $1,000,000 in funding, payouts "within 48 hours or we pay 100% split on it", crypto (USDC) or bank payouts with no minimum.

## Core-DLL Futures Challenge: the rules by purchase date (Dec 12, 2026)

> Sources: Christopher's screenshots of Dec 12, 2026 (the firm's help page, and the firm's chat assistant answering him). The firm's own page says the same: [Core-DLL Futures Challenge](https://support.iqcapital.io/en/articles/16087436-core-dll-futures-challenge), read Dec 12, 2026. His account is a Core-DLL challenge (Christopher, Dec 10, 2026) opened in early October 2026, so the "bought before Oct 22" column is his.

| Rule | 50K | 100K |
|---|---|---|
| Profit target | $3,000 | $6,000 |
| Max drawdown | $2,000 | $3,000 |
| Daily loss limit | $1,000 | $1,500 |
| Max position loss | None | None |
| Consistency | None | None |
| Max position size | 5 minis / 50 micros | 10 minis / 100 micros |
| Max accounts | 10 | 10 |

**Three rows depend on when the account was bought:**

| | Bought before Oct 22, 2026 (6 PM CET) | Bought from then on |
|---|---|---|
| Duration | **30 days** | Unlimited |
| Extension fee | **$19** for each further 30 days, bought by hand in the dashboard | $0 |
| Inactivity rule | **None** | **8 calendar days** |

- **An older account lives by its extension, not by a trade.** The page: "If no extension is purchased, access to the account will be permanently revoked."
- **The 8 calendar days, as the firm's chat assistant explained them** (in the screenshots): at least one trade every 8 days; weekends and holidays count; opening or closing a position counts; holding a position for days does not pause the count; on day 9 with no trade the account can be revoked for good. The page itself says only that at least one trade must be made within 8 days.
- A newer account is paid for once, with no monthly fee and no time limit to pass (the chat assistant).
- **The daily loss limit also depends on the purchase date.** Bought on or after Nov 9, 2026: reaching it closes all positions and locks trading for the rest of that trading day; the account stays open, even if it is reached again. Bought up to Nov 8, 2026: the first time is a soft breach, the second a hard breach, and the account is closed.
- **Close:** 16:45 ET (Christopher, Dec 10, 2026).
- **Weigh the two sources:** the chat assistant is automated. It first said the 8 days applied to his account, then corrected itself when shown the page's footnote. The page's table is the source that counts.

## What to verify before the first funded trade (⚠️ all open)
1. **News trading**: no policy text found on the public pages; ask support or read the help center. Until then apply Fortuna's default: no new entries 30 min either side of a red-folder release.
2. **Daily close / overnight**: EOD trailing drawdown implies the floor moves at the daily close; confirm the close time and whether positions auto-flatten.
3. **Consistency** at the funded stage, payout minimums, and the "forgiven breaches" mechanics.
4. **Copy trading / multiple accounts**: 10 accounts allowed; check whether same-owner copying between IQ accounts, or between IQ and other firms via TradeCopia, is permitted.
5. **Permitted products**: the page lists US/EU indices, rates, metals, energies, grains, livestock, FX futures, BTC and MBT.

## Repo links
- Progression roster: [`../prop-firm-progression.md`](../prop-firm-progression.md)
- Human pre-flight: [`../../../prop-firm-rules.html`](../../../prop-firm-rules.html)
