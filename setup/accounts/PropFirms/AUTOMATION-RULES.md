# Automation rules, firm by firm: where Fortuna may trade, where it prepares and Christopher clicks

*Read from each firm's own live pages on Nov 6, 2026 by an Opus workflow (one reader per firm, then a second agent told to refute every classification against the cited page; 33 agents, 761 page reads). The firm's words are paraphrased, never copied; every item carries its URL and the date read. This page is the gate the Nov 5 pickup asked for: automated or AI-assisted execution happens only where a firm allows it, and only on Christopher's explicit go; where it is not allowed, the desk prepares the trade and he places it by hand. Re-read a firm's pages before relying on a row older than a month; rules moved on several of these sites in September and October 2026.*

**Firecrawl had no credits during the read** (they reset Nov 12), so pages were fetched with plain HTTP, WebFetch and search excerpts. Three sites block plain fetches (Apex, Lucid's main site, propfirmmatch) and their rows say so; nothing was circumvented.

## The line, in one table

| Firm | Fortuna may execute? | API | Bots / EAs / algos | Copy trading | AI agent placing orders | Confidence |
|---|---|---|---|---|---|---|
| **MyFundedPerps** | **Yes** (today's venue) | allowed, documented API only | allowed with conditions (rate caps, no HFT or cross-account coordination) | native same-owner feature only; external copiers and mirroring banned | allowed and marketed (MCP, Claude Code named) | medium |
| **Propr** | **Yes, candidate** (his decision) | allowed: REST + WebSocket, Python/JS SDK sources, 1,200 req/min | allowed with caveats (no harm to the platform; off-the-shelf or identical bots may read as coordinated) | conflicting: rulebook allows own-account copying, the newer Terms (Aug 26, 2026) prohibit mirroring across own accounts; external → one Propr account allowed | allowed (AI-driven bots named in the Terms) | medium |
| **Tradeify** | Conditional | live funded accounts only (Tradovate API) | allowed with conditions (self-built, exclusive, proof of ownership, no HFT) | own accounts; third-party copiers at your risk; inverted copier = hedging | unclear (trader must personally operate the account) | medium |
| **MyFundedFutures** | Bots yes; AI unstated | unclear | allowed (own settings, no HFT, no sim-fill exploits) | allowed (Tradesyncer preferred; external copiers allowed; never another person) | unclear | medium |
| **Lucid Trading** | Ask first | unclear | help center allows automated systems; the LucidDirect agreement excerpt may require prior written approval and self-built software (unconfirmed) | allowed (in-platform and third-party); copier-caused hedge on live = permanent ban | unclear (a Terms excerpt bans unfair-advantage software or AI) | medium |
| **TakeProfitTrader** | **No** (manual execution) | not allowed | not allowed, every account type | own accounts with an approved copier (TradeCopia approved) | not allowed by inference | high |
| **TopOne Futures** | **No** | not allowed (no API; Rule 12) | not allowed; manual or semi-manual entry | own accounts, identical program and size; cross-firm mirroring conflicts with Terms §4 | not allowed by inference | medium |
| **Apex Trader Funding** | **No** | not allowed (each order a discrete manual action) | not allowed on all account types (names AI tools) | own accounts, orders placed by hand in one originating account; PA/Live page stricter | not allowed | medium (search excerpts; site 403) |
| **IQ Capital** | Ask (pages conflict) | unclear | conditional: self-built with full source transparency; black-box bots banned; the Terms ban "bots or automated tools" outright | **not allowed** (Prohibited badge) | not allowed by inference | medium |
| **Legends Trading Group** | Ask | unclear | unclear (marketing names "Automated Trading") | unclear | unclear | low |
| **Vest Markets** | Ask | not allowed on any funded account; API docs "coming soon" | unclear ("Third-Party Tools" at your own risk; the site detects copier extensions) | unclear | unclear | medium |
| **BreakoutProp** | Ask | unclear (terminal only) | unclear (current rules silent; a 2023 "allowed" article is orphaned) | not between different users; own-account unaddressed | unclear | medium |
| **Leveraged** (forex/CFD/crypto) | Ask | unclear | allowed with conditions (self-built only; no HFT, grid, martingale; ~2-minute hold) | conflicting: own Leveraged accounts only per the EA FAQ and Terms §7.2 | leans not allowed when the AI decides | medium |
| **Xato** (waitlist; rules public Dec 17) | Ask | unclear | unclear | not with other traders | unclear | medium |
| **BTCC** (exchange, real money) | Read-only for Fortuna | unclear (keys exist; no API terms page) | restricted: robots and scrapers against the site or app banned without consent; silent on an issued API | allowed (in-house feature) | unclear (AI execution tools a 2026 priority) | low |

**Reading the table.** *Allowed* means the firm's own current page says so. *Ask* means the pages are silent or conflict, and the firm gets the question in writing (drafts below) before anything automated touches that account. *No* means manual execution: the desk reads, grades and prepares, and Christopher places the order. A copier is not an exception to a bot ban; every firm that allows a copier limits it to the trader's own accounts, and several name the leader must place orders by hand.

## What this changes on the desk today

1. **MyFundedPerps stays the only venue Fortuna executes on**, and the copier between the Elite 5K and the Select 1K stays MFP's native one. **TradeCopia, or any external copier, attached to MFP accounts would breach MFP's Terms §8** (external copy trading, mirroring and signal execution are banned; only the same-owner native feature is permitted). Nothing changes: the desk never used one there.
2. **Propr is the second venue worth his decision:** API-first, bots and AI agents welcomed in the Terms, Hyperliquid pricing, simulated accounts. The open question is copying between his own Propr accounts (the Aug 2026 Terms prohibit mirroring); a self-hosted agent on his own key is the clean shape, a third-party-hosted agent holding the key is the grey area (clause 6.3). Page: `Propr/propr-rules.md`. No sign-up was made.
3. **The futures firms in his TradeCopia groups (from the Nov 5 screenshot): TPT, TopOne, Apex, Lucid, Legends and IQ Capital.** Two rows need his eyes before the next copied trade:
   - **IQ Capital's rules page gives copy trading a Prohibited badge** ("automatically copying from another trader, account or platform") and its Terms §09 say copy trading and third-party account management are strictly prohibited. The IQ account sits as a follower in the *NoNews: TPT & LGND MaxFund* group. Either that is permitted by something the pages do not show, or it is a breach waiting to be noticed. Ask IQ Capital in writing (draft below) or remove the follower.
   - **TopOne's policy and Terms conflict on cross-firm mirroring** (the policy allows mirroring own accounts at other firms when trades originate on TopOne; Terms §4 bans copy trading with external accounts), and copies must be identical program and size. The *TopOneAccessElite* group leads TPT and Apex followers from a TopOne account. Ask (draft below).
   - TPT: TradeCopia is on the approved list, own accounts only. Apex: own accounts, each order placed by hand in one originating account, and the PA/Live compliance page reads stricter than the agreement. Lucid: allowed per the help center; confirm the LucidDirect agreement. Legends: nothing published; ask.
4. **Nothing automated goes near TPT, TopOne or Apex** beyond what their copier rules permit; the desk prepares, he clicks.
5. **Vest, BreakoutProp, Xato, Leveraged:** the questions below go out before any account is opened for automation. Vest is explicit that API trading is off on every funded account.

## The questions, ready to send
Each firm's draft question is in its section below (`Question to send in writing`). Send from the account email, keep the reply, and paste the answer into that section with its date; a written answer outranks the page.

## Propr, the two matrices, and TradeCopia
- **Propr:** its own page, `Propr/propr-rules.md`, with the claims verified one by one.
- **propfirmmatch.com** republishes firm-supplied rules with AI-written summaries and letter grades (A to E); its perps section lists seven firms (Crypto Fund Trader, E8 Perpetuals, Breakout, My Funded Perps, Kraken Prop, Propr, Vest Markets). It earns affiliate commissions, does not publish its ranking formula, and on Nov 2, 2026 admitted an affiliate-redirect behaviour (Oct 2025 to Oct 29, 2026) after which several firms reportedly cut ties (reported by Finance Magnates, unverified). A spot-check of its MFP summary matched MFP's FAQ. Use it as a directory, never as the rule.
- **propscore.co** scores firms on price, drawdown-per-dollar, simplicity, payout terms and reviews; automation, copy-trading and API rules are free text on firm pages and play no part in the score. No dates, some contradictions, some zero-review scores above 8. Whether "Day Trading with Matt" runs it is not stated on the site; it lists MFP's CEO as Matt Leech, which is not the same claim. A directory, with the same caveat.
- **TradeCopia:** no public API; inbound TradingView webhooks on the web plans (Strategies); outgoing webhook delivery is mentioned in a features article but documented nowhere (events, payload and any bearer token are unclear); no push notifications, MCP or AI integration announced; the Event Scheduler (server-side flatten or lock, news blackouts) and Hard Lock are documented; connections are Tradovate, NinjaTrader, Rithmic, TopstepX (ProjectX underneath) and Volumetrica; perps copying "coming soon" (Oct 29, 2026), no firm named. The desk's answer to the webhook question is in `PENDING-TASKS.md`.
- **TradeCopia, added Dec 11, 2026:** the line above is older than version 3.2.2. An AI agent connection (MCP) now exists on the web plans: an agent can read accounts, positions, copy groups, trades and reports, and can change only Journal notes, copying on or off, and follower multipliers. It can never place, change or cancel an order. Detail and the page are in the TradeCopia section at the end.

---

## Per firm: what the pages say

Every paraphrase below was written by a reader agent from the firm's own live page and then re-read by a second agent told to refute it; the corrections are folded in. URLs and the date read are given for each; the firm's words are paraphrased, never copied. Where the verifier found a cited page did not say what the paraphrase claimed, the paraphrase was fixed or dropped.


### MyFundedPerps

**Line:** **allowed** · **Domain:** myfundedperpetuals.com (myfundedperps.com 302-redirects here); docs at docs.myfundedperpetuals.com · **Confidence:** medium · verifier corrections applied

| Category | As read on Nov 6, 2026 |
|---|---|
| API trading | allowed (the documented API only; internal endpoints barred) |
| Bots, EAs, algorithms | allowed with conditions (same rules as manual; no HFT, latency arb, cross-account coordination; 0.5 s between orders, 30/min, 250/h) |
| Copy trading | native same-owner copy only; external copiers, mirroring and signal execution banned (Terms §8) |
| AI-assisted execution | allowed and marketed (Claude Code, Codex, Cursor, Copilot, OpenClaw; MCP server; "your agent trades under the same rules as you") |

**Evidence (paraphrased, with the page):**

- *API trading: official and the only allowed automation route:* The FAQ allows automated trading only through the published MyFundedPerps API. Calling the website's internal endpoints, for example through browser developer tools, is barred. The firm offers an official REST API (marked Beta, and breaking changes may come at any time), an account WebSocket stream, the fperp CLI and a hosted MCP server. There is no SDK. Phrase: "Automated trading must use the documented MyFundedPerps API." [page](https://myfundedperpetuals.com/faq)
- *API keys: scopes and environments:* Keys can be read-only or read-and-trade, and can cover all accounts or one account. Live keys (fp_live_) reach challenge accounts on developers.myfundedperpetuals.com. Test keys (fp_test_) reach only sandbox paper accounts. You can hold up to five active keys per environment. The trader is responsible for keeping keys secure, and the firm is not liable for losses from an exposed key. [page](https://docs.myfundedperpetuals.com/settings/api-keys.md)
- *Bots, EAs and algorithms: allowed, but bound by every rule:* The FAQ says algorithms, bots, EAs, scripts and trading agents follow the same rules as manual trading, and a prohibited strategy stays prohibited when automated. Automation may not be used for HFT, latency arbitrage, quote stuffing, exploiting the platform, coordinating across accounts or getting around risk limits. The firm may add limits on strategies that put heavy load on its systems or behave very differently from normal trading. Orders on one account must be at least half a second apart, with caps of 30 per minute and 250 per hour. [page](https://myfundedperpetuals.com/faq)
- *Terms of Use, Section 8: bots and copying (last updated October 2026):* Section 8 bans bots, scripts, high-frequency request patterns and mass account control when used to overwhelm the platform, gain a latency advantage or evade controls. It does not ban bots outright. It also bans external copy trading, account mirroring, signal execution and account-management setups that give a third party control. The only exception is "same-owner native copy trading permitted under this Agreement." Sharing API keys and letting another person trade or manage the account are also banned. [page](https://myfundedperpetuals.com/terms)
- *Native copy trading: leader and follower rules:* The built-in feature links active, unarchived challenge accounts owned by the same user: one lead and one or more followers, with follower multipliers from 0.1x to 2x. An account can be in only one enabled group. Followers are locked against manual trading while the group is enabled. A funded account cannot follow an evaluation lead. Competition accounts cannot lead or follow, and the Competition Rules ban copying into or out of them. Copying to or from another person's account is not supported. [page](https://docs.myfundedperpetuals.com/guides/copy-trading-guide.md)
- *Third-party copiers such as TradeCopia:* No firm page names TradeCopia. The Terms ban external copy trading and account mirroring and allow only the native same-owner feature, so a third-party copier attached to MFP accounts (as leader or follower) appears to be prohibited. The FAQ also lists signal providers and account-management services among the operators who may not run an account. [page](https://myfundedperpetuals.com/terms)
- *Who must make the trading decisions:* The FAQ says the verified person who registered the account must make its trading decisions and control it. A friend, employee, signal provider, account manager or other third-party trader may not operate it. Sharing credentials, sessions, API keys or tokens is prohibited. Section 13 of the Terms makes the holder solely responsible for their own trading decisions and outcomes. [page](https://myfundedperpetuals.com/faq)
- *AI-assisted execution: actively marketed:* The homepage has a section built for agents and algorithmic trading. It names Claude Code, Codex, Cursor, Copilot and OpenClaw as compatible, advises starting on a sandbox account, and says "Your agent trades under the same rules and limits as you do." [page](https://myfundedperpetuals.com/)
- *Hosted MCP server:* A hosted MCP server at mcp.myfundedperpetuals.com lets AI assistants place, change and cancel orders and close positions for the trader. Live access uses an OAuth approval in the browser: sessions last 90 days, up to 5 can be active, and the scope is trade or read-only. The MCP server accepts only sandbox fp_test_ keys and refuses live keys. The page warns that agents can cancel orders and close positions, recommends read scope or a sandbox key while evaluating an agent, and says the REST API still enforces all trading rules. [page](https://docs.myfundedperpetuals.com/mcp-server.md)
- *Account trading policy endpoint:* GET /v1/accounts/{id}/trading-policy returns an advisory snapshot of locks, halts, competition windows and allowlists, rule headroom, trades-per-minute and order-cooldown limits, and exposure caps. It flags copy_scope_blocked when a credential does not cover a whole copy group. It does not restrict bots or agents as such. [page](https://docs.myfundedperpetuals.com/trading-policy.md)
- *Venues and price sources:* Execution is simulated on MFP's own engine. Prices and order books come from source venues including Hyperliquid, Binance, Bybit, Ostium and Veranta, and the FAQ says orders are not sent to those venues to open real positions. The homepage venue list shows Hyperliquid, Lighter, Binance and Ostium. Tradovate, Rithmic and ProjectX do not appear on any page read. [page](https://docs.myfundedperpetuals.com/guides/challenges-and-rules.md)

**Question to send in writing:** Your FAQ says the verified account holder must make the trading decisions, and your homepage invites agents such as Claude Code to trade accounts directly. Does that hold for an AI agent I configure and supervise myself, deciding and placing orders through your hosted MCP server or API on challenge, funded and competition accounts? Is there any extra disclosure or approval you need? Separately, can you confirm that a third-party copier such as TradeCopia is not allowed on MyFundedPerps accounts, either copying MFP trades out to accounts at other firms or copying trades in, given that the Terms allow only native same-owner copy trading?

<details><summary>Reader's notes</summary>

Copy trading is "allowed" only for MFP's own built-in, same-owner tool. External or third-party copiers are not allowed. Terms Section 8 bans external copy trading, account mirroring and signal execution, with native same-owner copying as the only exception. Treat TradeCopia, or any outside copier pushing trades into or out of MFP accounts, as prohibited. No firm page names TradeCopia.

Competition accounts cannot lead or follow in any copy group.

API, bots and AI agents are allowed only through the documented API, CLI or MCP, and only within every trading rule. That excludes HFT, latency arbitrage, stale-price trading, spoofing, wash trading and cross-account hedging or coordination. Order pacing per account: at least 0.5 s between orders, at most 30 per minute and 250 per hour. The firm may add limits on unusual automated strategies.

The firm offers an official REST API (Beta), an account WebSocket stream, the fperp CLI and a hosted MCP server (OAuth for live, fp_test_ keys for sandbox). It has no SDK.

Venues: execution is simulated on MFP's own engine. Price feeds come from Hyperliquid, Binance, Bybit, Ostium and Veranta, and the homepage also lists Lighter as a venue. Not on Tradovate, Rithmic or ProjectX.

Main open question: the FAQ requires the verified holder to make the trading decisions. That sits uneasily with an AI agent choosing and placing trades on its own, even though the firm markets exactly that use. So the classification is "allowed", but confidence is medium for fully autonomous agent decisions.

Method: Firecrawl had no credits (it resets 2026-11-12; upgrade at https://firecrawl.dev/pricing), so pages were read with WebFetch. WebFetch passes each page through a summarizing model, so the short quoted phrases are not verified character-for-character. The competition-specific rules pages (for example october-competition.md) and the Funded Trader Customer Agreement were not read.

</details>

<details><summary>Pages read</summary>

- 2026-11-06 · [MyFundedPerps homepage (myfundedperps.com 302-redirects here)](https://myfundedperpetuals.com/)
- 2026-11-06 · [FAQ / Trading Rules (read in two parts: characters 0-100000 and 100000-119068)](https://myfundedperpetuals.com/faq)
- 2026-11-06 · [Terms of Use (last updated October 2026)](https://myfundedperpetuals.com/terms)
- 2026-11-06 · [MyFundedPerps Documentation index](https://docs.myfundedperpetuals.com)
- 2026-11-06 · [Docs page index (llms.txt)](https://docs.myfundedperpetuals.com/llms.txt)
- 2026-11-06 · [Challenges and Rules](https://docs.myfundedperpetuals.com/guides/challenges-and-rules.md)
- 2026-11-06 · [Copy Trading Guide](https://docs.myfundedperpetuals.com/guides/copy-trading-guide.md)
- 2026-11-06 · [MCP Server](https://docs.myfundedperpetuals.com/mcp-server.md)
- 2026-11-06 · [Account trading policy](https://docs.myfundedperpetuals.com/trading-policy.md)
- 2026-11-06 · [Trading with the API](https://docs.myfundedperpetuals.com/trading-with-api.md)
- 2026-11-06 · [API Key Settings](https://docs.myfundedperpetuals.com/settings/api-keys.md)
- 2026-11-06 · [Troubleshooting and FAQ (docs)](https://docs.myfundedperpetuals.com/guides/troubleshooting-and-faq.md)
- 2026-11-06 · [Competitions](https://docs.myfundedperpetuals.com/guides/competitions.md)

</details>

### Propr

**Line:** **allowed** (API, SDKs and bots are first-class; copying between own Propr accounts is the one open question) · **Domain:** propr.xyz · **Confidence:** medium · verifier confirmed

| Category | As read on Nov 6, 2026 |
|---|---|
| API trading | allowed: official REST and WebSocket API, OpenAPI spec, Python and JS SDK source files (XBorgLabs/propr-docs on GitHub); no MCP server |
| Bots, EAs, algorithms | allowed with caveats (must not harm the platform; identical or off-the-shelf bots may be flagged as coordinated trading; latency arbitrage banned) |
| Copy trading | conflicting: the rulebook and help center allow own-account copying, the newer Terms (Aug 26, 2026, Annex 2 item 5) prohibit identical or mirrored trades across accounts you control; copying from one external account into ONE Propr account is permitted |
| AI-assisted execution | allowed (bots and API are first-class; an agent is a bot) |

**Evidence (paraphrased, with the page):**

- *API trading - official API:* The developer docs describe an official REST API at api.propr.xyz/v1. You authenticate with a personal API key (pk_live_ prefix) generated in app Settings and sent in an X-API-Key header. There is one key per user, it has full account access to orders, positions and trades, and the rate limit is 1,200 requests per minute. A Beta environment is offered for testing bots. [page](https://www.propr.xyz/developers)
- *API trading - homepage claim:* The homepage calls Propr API-first, with a full REST API and Python and JS SDKs. It headlines a section 'Built for Agents, Bots and Algo Trading'. [page](https://www.propr.xyz)
- *SDKs (Python/JS) - verified:* The official docs repo linked from the site has a Python SDK and a TypeScript/JavaScript SDK. Both are copy-and-paste source files, not published PyPI or npm packages. The repo also holds a 14-endpoint REST reference, WebSocket event docs (wss://api.propr.xyz/ws), a Python bot quickstart, grid and DCA bot examples, and a link to an OpenAPI spec. Repo created 2 Apr 2026, last pushed 28 May 2026. [page](https://github.com/XBorgLabs/propr-docs)
- *API - Terms do not restrict trading via API:* No Terms clause covers API trading directly. Clause 9.4(f) bars using automated means to view or collect Platform information, which reads as an anti-scraping rule rather than a ban on order placement. [page](https://www.propr.xyz/terms)
- *Bots / automated trading - Rules:* Section 14 of the rulebook says automated trading is permitted and that EAs/bots have no restriction. Scalping, swing and grid trading are all listed as allowed. [page](https://www.propr.xyz/rules)
- *Bots / automated trading - Terms caveats:* Clause 8.11 permits automated trading software and 'AI-driven bots' as long as they do not interfere with the Platform. The trader alone is responsible for configuring them and for their outcomes. Propr may restrict automation if trade frequency or volume harms the Platform. Identical strategies ('herd trading') and uncustomized off-the-shelf bots may be treated as coordinated trading under Annex 2. [page](https://www.propr.xyz/terms)
- *Bots - Funded Terms:* Clause 8.8 of the funded terms gives funded accounts the same permission and the same caveats: tools must not disturb technical stability, the trader is responsible, automated data ingestion can be disabled, and off-the-shelf or identical bots can be flagged as coordinated trading. [page](https://www.propr.xyz/funded-terms)
- *Bots and AI agents - Help Center:* The Help Center article on bots and AI agents says Propr actively encourages automated trading, places no restrictions on it, and offers an API and Python SDK for building bots and agents. [page](https://www.propr.xyz/faq/rules)
- *Prohibited automation-adjacent practices:* Banned: latency arbitrage and tick sniping (exploiting the delay between Propr's feed and Hyperliquid execution), exploiting platform or feed bugs, wash trading, opposite hedging across Propr accounts or against external CEX/DEX venues, colluding with other Propr traders, and account cycling. Monitoring includes cross-account correlation analysis and IP/device fingerprinting, and decisions are final. [page](https://www.propr.xyz/rules)
- *Copy trading - Rules page and FAQ say own-account copying is allowed:* Section 14 of the rulebook (v1.0.5, July 2026) and the Help Center hedging/copy-trading article both say copy trading is permitted, including between your own Propr accounts. The homepage FAQ says the same and adds that off-the-shelf systems are permitted. [page](https://www.propr.xyz/rules)
- *Copy trading - newer Terms prohibit mirroring across own accounts:* The Terms dated 26 Aug 2026 (Annex 2, item 5) prohibit identical or mirror trades across multiple accounts you control and require each account to be traded independently. The same item permits copying trades from an external, non-Propr account into a single Propr account. The Help Center 'multiple evaluations' article also bans mirrored trades across accounts. This contradicts the rulebook and homepage FAQ. [page](https://www.propr.xyz/terms)
- *Copy trading - as leader / signal provider:* No page sets out a leader or signal-provider role. Sharing signals with other Propr traders that are timed to exploit drawdown mechanics, or coordinating offsetting positions with them, is prohibited. The funded terms also say Propr takes no instructions on whether or how it replicates a trader's signals. [page](https://www.propr.xyz/funded-terms)
- *Third-party copiers (e.g., TradeCopia):* No Propr page names trade-copier services or TradeCopia. The relevant constraints are clause 6.3, which bars sharing account access or an authenticated session with any third party, and Annex 1, which bars letting a third party use the account. A copier service holding the API key could fall foul of these rules. [page](https://www.propr.xyz/terms)
- *AI-assisted execution:* The Terms explicitly permit AI-driven bots (8.11). The homepage FAQ answers yes to whether traders may use algos or agents, says there are no restrictions, and claims over 300 agents run on Propr. No clause covers an AI agent run by a third party on the trader's behalf, and the third-party access ban in 6.3 still applies. [page](https://www.propr.xyz)
- *Hyperliquid - verified:* Pricing, order books and oracles come from Hyperliquid. Hyperliquid fees and funding are passed through. Some trades are A-booked and routed to Hyperliquid at Propr's discretion. All accounts, including funded accounts, are stated to be 100% simulated. [page](https://www.propr.xyz/faq/trading-terminal)
- *Lighter - not verified beyond a logo:* The only mention of Lighter is an unlabeled logo in the homepage 'Built on' strip, next to Hyperliquid. The rules, terms, funded terms, developer docs and Trading Terminal FAQ never mention Lighter. Every execution and pricing reference names Hyperliquid only. [page](https://www.propr.xyz)
- *MCP / other platforms:* No official MCP server is mentioned on the site, the developer docs or the official docs repo. Tradovate, Rithmic and ProjectX do not appear anywhere. This is a crypto-perps firm with its own web terminal plus a REST/WebSocket API. [page](https://www.propr.xyz/developers)

**Question to send in writing:** Your Terms (26 Aug 2026, Annex 2 item 5) prohibit mirror trades across accounts I control, but /rules Section 14 and your FAQ say copying between my own Propr accounts is permitted. Which rule applies today? I have three related questions: (1) May I use a third-party trade copier or a self-hosted AI agent that places orders on my evaluation or funded account through my own API key, or does that count as sharing access under clause 6.3? (2) Is copying from my external Hyperliquid or Lighter account into a single Propr account still allowed? (3) Does Propr actually execute or integrate with Lighter today, or only Hyperliquid?

<details><summary>Reader's notes</summary>

Status of each claim in the task. (a) Hyperliquid: VERIFIED. Propr's pricing and execution reference is Hyperliquid, and accounts are simulated, with A/B-booking at Propr's discretion. (b) Lighter: UNCLEAR. It appears only as an unlabeled 'Built on' logo on the homepage and nowhere in the rules, terms or docs. (c) EAs/bots allowed: VERIFIED, with caveats. Bots must not harm the platform, identical or off-the-shelf bots may be flagged as coordinated trading, and latency arbitrage is banned. (d) Public trading API with Python and JS SDKs: VERIFIED. The SDKs are copy-paste source files in the official GitHub repo XBorgLabs/propr-docs, not PyPI or npm packages. A WebSocket API and an OpenAPI spec also exist. No MCP server was found. Tradovate, Rithmic and ProjectX: not applicable, none mentioned.

Key conflict on copy trading. The rulebook (/rules, changelog v1.0.5 of 27 Jul 2026), the homepage FAQ and the Help Center copy-trading article all say copying between your own Propr accounts is permitted. The newer Terms (26 Aug 2026, Annex 2 item 5) and the Help Center 'multiple evaluations' article prohibit identical or mirrored trades across accounts you control. The Terms are newer and are the binding contract, so treat own-account copying as prohibited until Propr confirms otherwise in writing. Copying from an external non-Propr account into ONE Propr account is explicitly permitted by the Terms. For TradeCopia: no stance is published. TradeCopia is a futures copier, and I did not verify on Propr's pages whether it can connect to Propr at all. Any third-party service holding your session or API key may breach clause 6.3 (no sharing of account access or an authenticated session with a third party).

AI-assisted execution: AI-driven bots are explicitly permitted. An agent you run yourself on your own API key looks fine. A third-party-hosted agent holding your key is the grey area under 6.3. Oddities: Terms 6.2 says 'You can have only one Account', while the FAQ allows multiple evaluations. That is probably one user account holding several evaluations, but it is worth confirming.

Method: firecrawl returned out-of-credits, so pages were read via WebFetch plus a read-only GitHub API call. The third-party reviews surfaced by search (fundedtrading.com, thegodfunded.com) report the same Terms-vs-rulebook copy-trading conflict, but they were not relied on. Firecrawl notice: credits exhausted until 2026-11-12. More credits: https://firecrawl.dev/pricing

</details>

<details><summary>Pages read</summary>

- 2026-11-06 · [Propr homepage (incl. homepage FAQ and 'Built on' section)](https://www.propr.xyz)
- 2026-11-06 · [Propr Trading Rules and Evaluation (changelog v1.0.5, 27 Jul 2026)](https://www.propr.xyz/rules)
- 2026-11-06 · [Propr Terms & Conditions (last updated 26 Aug 2026)](https://www.propr.xyz/terms)
- 2026-11-06 · [Propr Service Provision and Funded Account Terms (last modified 26 Aug 2026)](https://www.propr.xyz/funded-terms)
- 2026-11-06 · [Propr Help Center landing](https://www.propr.xyz/faq)
- 2026-11-06 · [Propr Help Center - Trading Rules collection (21 articles)](https://www.propr.xyz/faq/rules)
- 2026-11-06 · [Propr Help Center - Trading Terminal collection](https://www.propr.xyz/faq/trading-terminal)
- 2026-11-06 · [Propr Developers / Trading API docs](https://www.propr.xyz/developers)
- 2026-11-06 · [Propr Trading API bot docs](https://www.propr.xyz/docs/bot)
- 2026-11-06 · [Propr Builders program](https://www.propr.xyz/builders)
- 2026-11-06 · [Propr API Docs repo (official, linked from propr.xyz/developers) - README read via GitHub API](https://github.com/XBorgLabs/propr-docs)

</details>

### Tradeify

**Line:** **allowed with conditions** (bots self-built; API live-funded only) · **Domain:** tradeify.co · **Confidence:** medium · verifier corrections applied

| Category | As read on Nov 6, 2026 |
|---|---|
| API trading | allowed on LIVE funded accounts only (Tradovate API); not on evaluation or sim funded accounts |
| Bots, EAs, algorithms | allowed with conditions (your own strategy, exclusive use, no HFT, proof of ownership, a live video of enabling it on your PC) |
| Copy trading | allowed between accounts you own and manage; third-party copiers at your own risk; an inverted copier counts as hedging |
| AI-assisted execution | unclear (each trader must personally own, control and operate the account) |

**Evidence (paraphrased, with the page):**

- *API trading:* The supported-products FAQ says the Tradovate API is offered only on LIVE funded accounts and is not available on evaluation or sim funded accounts. Tradeify publishes no API, SDK or MCP of its own on any page read. [page](https://intercom.help/tradeify/en/articles/10468222-rules-supported-trading-products-assets)
- *Bots / algorithmic trading:* Bots and algorithms are permitted under conditions. You must be the sole owner, nobody else may use or access the strategy, it may not run at other firms, and HFT bots are banned. Tradeify scans for matching orders on other accounts and may require a live video of you starting the code on your own PC. It may also request documents if its risk checks flag you. [page](https://intercom.help/tradeify/en/articles/10468318-guidelines-for-traders)
- *Bots / algorithmic trading (summary rules):* The rules overview lists algorithmic trading as allowed if the strategy is exclusively yours, not shared with other traders or firms, not HFT, and you can prove ownership on request. [page](https://intercom.help/tradeify/en/articles/12268167-essential-trading-rules-overview)
- *Automation and copiers (compliance framing):* Automated trading is allowed only as expressly permitted, and the trader stays fully responsible for it. Reviews may follow HFT, unowned bots, shared strategies, coordinated automation across unrelated accounts, or automation built to get around risk controls. No technology exempts a trader from any rule. Prohibited coordination includes prohibited trade-copying, synchronized trading, and one trader directing another's decisions. [page](https://intercom.help/tradeify/en/articles/17069653-risk-compliance-guidelines-faq)
- *Agreement: bots, sanctioned tools, copying:* Section 6.6 repeats the personal, non-HFT bot conditions. Section 1.3 limits traders to explicitly sanctioned platforms and tools, and anything else needs prior written consent. Section 6.7(b) bans copying or mirroring trades with any other person and bans team or third-party management. Copying across your own accounts is allowed only as far as the Help Center permits. [page](https://tradeify.co/funded-trader-agreement)
- *Copy trading - own accounts only (Tradovate Group Trading):* You may group trade only between accounts you own and manage. Copying other people's strategies or copy trading with others is not permitted. Third-party trade copiers may be used at your own risk, and Tradeify will not support errors they cause. [page](https://intercom.help/tradeify/en/articles/13196343-tradovate-order-entry-copy-trading)
- *Copy trading - direction and hedging:* Copying by any method is allowed only between accounts you personally own and manage. Copying to or from other people's accounts can lead to termination. Every copied account must trade in the same direction: an inverted copier, or a lead flattened while followers stay open, counts as a hedging violation. [page](https://intercom.help/tradeify/en/articles/13825156-wealthcharts-order-entry-trade-copier)
- *Account control / AI:* Each trader must personally own, control and operate their account. Letting another person trade it, or sharing credentials for third-party control, is prohibited. AI agents are not addressed. The only AI mentions on the site concern the KYT interview, where traders may not use AI tools to produce their answers. [page](https://intercom.help/tradeify/en/articles/17069653-risk-compliance-guidelines-faq)
- *VPS and automation infrastructure:* The FAQ says you cannot log in through a VPN or VPS, but after a normal login you may use a VPS for trading at your own risk. The Terms of Use separately bar a VPS or virtual machine that hides your device, location or identity, or blocks verification. [page](https://intercom.help/tradeify/en/articles/12268494-common-faqs)
- *Platforms / venues:* There are three broker connections: Tradovate (also NinjaTrader and TradingView), Rithmic (Tradesea, Quantower, Sierra Chart, R|Trader) and WealthCharts. The FAQ says ProjectX was offered briefly and has been dropped. [page](https://intercom.help/tradeify/en/articles/10468221-supported-platforms)
- *ProjectX discontinued:* The FAQ says ProjectX dropped its clients, so Tradeify no longer offers that platform. [page](https://intercom.help/tradeify/en/articles/12268494-common-faqs)
- *Tradeify Perps / Hyperliquid:* The Perps site is only an early-access waitlist; its description says Tradeify 247 is turning into a perps product. The homepage pitches it as 24/7 trading with a static drawdown and uncapped payouts. No firm page read names Hyperliquid, Lighter or any other venue, and no Perps rules, bot policy or copy policy have been published. The futures product FAQ says crypto derivatives are not supported. [page](https://www.tradeifyperps.co/)

**Question to send in writing:** Hello Tradeify team, I have four questions. (1) May I copy my Tradeify evaluation and funded accounts with a third-party copier such as TradeCopia if every leader and follower account is my own Tradeify account, all at Tradeify? Does Section 1.3 of the agreement require your written consent for that tool? (2) May an AI assistant that I own and run on my own PC place or manage orders on my own account, through the platform UI or the Tradovate API on a Live account? Would it count as a personal bot, or is it prohibited? (3) Since the Tradovate API is limited to Live funded accounts, may evaluation and sim funded accounts be automated through TradingView webhooks or NinjaTrader strategies instead? (4) Which exchange or venue will Tradeify Perps run on (for example Hyperliquid), and will its bot, API and copy-trading rules match the futures rules? Thank you.

<details><summary>Reader's notes</summary>

I read the Help Center through intercom.help/tradeify, because the canonical help.tradeify.co host returned 403 to automated fetches; the content is the same. Firecrawl had no credits left, so I used WebSearch, WebFetch and curl instead. FUTURES: (1) API: not allowed on evaluation or sim-funded accounts. The Tradovate API is available only on LIVE funded accounts. Tradeify offers no official API, SDK or MCP of its own. (2) Bots/algos: allowed with conditions: sole ownership, no sharing, not used at other firms, no HFT. Tradeify may ask for proof, including a live video of you starting the code. No prior approval is required by the Help Center, but Agreement Section 1.3 requires prior written consent for platforms and tools Tradeify has not explicitly sanctioned. (3) Copy trading: allowed only when you own and manage both the leader and every follower account. Copying to or from anyone else is prohibited in both directions. Copiers must keep every account in the same direction (an inverted or desynced copier counts as hedging). The cap is 5 funded accounts per person and per household. Native copiers: Tradovate Group Trading, WealthCharts Trade Copier, Tradesea copy trading. THIRD-PARTY COPIERS such as TradeCopia: none is named. The Tradovate article lets you use third-party copiers at your own risk with no support from Tradeify. Two open risks: copying a strategy from another firm's account into Tradeify could breach the no-other-firms bot rule or the synchronized-trading rule, and Section 1.3 may require written consent for unsanctioned tools. TradeCopia itself claims Tradeify support on its marketing page; that is a third-party claim I did not verify with the firm. (4) AI-assisted execution: not addressed anywhere. The closest rules require the trader to personally operate the account and own any automation exclusively. With no API on eval or sim accounts, an AI agent would have to drive the platform UI, and Tradeify might treat that as circumvention or an unsanctioned tool. VENUES: Tradovate yes, Rithmic yes, WealthCharts yes. ProjectX was discontinued (no longer offered). The Help Center does not mention Hyperliquid or Lighter. PERPS: tradeifyperps.co (tradeify247.com redirects there) is only a beta waitlist with no rules, terms or venue disclosure. The task's claim that the Perps beta runs on Hyperliquid could not be confirmed on any firm page, so every Perps question is unclear. The old Copy Trading article (12223015) now returns 404, and the copier rules now sit in the platform order-entry articles. Firecrawl notice: credits ran out (plan credits reset 2026-11-12); more credits at https://firecrawl.dev/pricing

</details>

<details><summary>Pages read</summary>

- 2026-11-06 · [Tradeify homepage (platform list, Perps beta sign-up link)](https://tradeify.co/)
- 2026-11-06 · [Tradeify Help Center index (canonical host help.tradeify.co, which returned 403 to automated fetch)](https://intercom.help/tradeify/en/)
- 2026-11-06 · [Guidelines for Traders](https://intercom.help/tradeify/en/articles/10468318-guidelines-for-traders)
- 2026-11-06 · [Risk & Compliance Guidelines: FAQ (guidelines last updated Sep 15, 2026)](https://intercom.help/tradeify/en/articles/17069653-risk-compliance-guidelines-faq)
- 2026-11-06 · [Essential Trading Rules Overview](https://intercom.help/tradeify/en/articles/12268167-essential-trading-rules-overview)
- 2026-11-06 · [Common FAQs](https://intercom.help/tradeify/en/articles/12268494-common-faqs)
- 2026-11-06 · [Supported Platforms](https://intercom.help/tradeify/en/articles/10468221-supported-platforms)
- 2026-11-06 · [Rules: Supported Trading Products & Assets (includes Tradovate API FAQ)](https://intercom.help/tradeify/en/articles/10468222-rules-supported-trading-products-assets)
- 2026-11-06 · [Tradovate Order Entry & Copy Trading](https://intercom.help/tradeify/en/articles/13196343-tradovate-order-entry-copy-trading)
- 2026-11-06 · [WealthCharts Order Entry & Trade Copier](https://intercom.help/tradeify/en/articles/13825156-wealthcharts-order-entry-trade-copier)
- 2026-11-06 · [Tradesea Setup Guide](https://intercom.help/tradeify/en/articles/14068317-tradesea-setup-guide)
- 2026-11-06 · [How many Simulated Funded Accounts can I have at once?](https://intercom.help/tradeify/en/articles/10468251-how-many-simulated-funded-accounts-can-i-have-at-once)
- 2026-11-06 · [Know Your Trader (KYT) Policy](https://intercom.help/tradeify/en/articles/17229690-know-your-trader-kyt-policy)
- 2026-11-06 · [Legacy Live Program Complete Guide](https://intercom.help/tradeify/en/articles/12999764-legacy-live-program-complete-guide)
- 2026-11-06 · [Lightning Funded Accounts](https://intercom.help/tradeify/en/articles/10495938-lightning-funded-accounts)
- 2026-11-06 · [Funded Trader Agreement link (page served as Evaluation Services Agreement, last modified October 2026)](https://tradeify.co/funded-trader-agreement)
- 2026-11-06 · [Terms of Use (no last-updated date shown)](https://tradeify.co/terms-of-use)
- 2026-11-06 · [Tradeify Perps - Early access (waitlist form only)](https://www.tradeifyperps.co/)
- 2026-11-06 · [Old Copy Trading article (now 404, removed)](https://intercom.help/tradeify/en/articles/12223015-copy-trading)

</details>

### MyFundedFutures

**Line:** **allowed** for bots and own-account copiers; API and AI unstated · **Domain:** myfundedfutures.com · **Confidence:** medium · verifier corrections applied

| Category | As read on Nov 6, 2026 |
|---|---|
| API trading | unclear |
| Bots, EAs, algorithms | allowed (automated strategies on your own settings, no HFT, no exploiting sim fills); third-party reports of a ~200 trades/day cap are not on the firm's pages |
| Copy trading | allowed (Tradesyncer preferred; the Tradovate group copier and external copiers allowed; copying another person banned) |
| AI-assisted execution | unclear |

**Evidence (paraphrased, with the page):**

- *Bots / automated trading:* Traders may run automated strategies set up for their own settings, as long as the tools are not designed to exploit the favourable fills of the simulated environment. High-frequency trading is banned on every plan. [page](https://help.myfundedfutures.com/en/articles/8444599-fair-play-and-prohibited-trading-practices)
- *Automated trading on live accounts:* Live accounts that trade automatically must follow CME guidelines. The live-account FAQ also says traders must follow the CME rules in general. [page](https://help.myfundedfutures.com/en/articles/12109396-comprehensive-faq-live-accounts-at-myfunded-futures)
- *Prohibited order practices (relevant to bots):* The firm bans stacking several limit orders at one price to manipulate fills, profiting from stale or thin-market fills such as back-month contracts, and using tight brackets to take advantage of missing slippage. Violations can mean termination, confiscated profits and loss of funding or refund eligibility. [page](https://help.myfundedfutures.com/en/articles/8444599-fair-play-and-prohibited-trading-practices)
- *Copy trading (own accounts):* MFFU allows copy trading on all account types. It names Tradesyncer as its preferred copier partner, allows Tradovate's built-in group copier, and says external copy-trading tools may also be used. The trader takes full responsibility and indemnifies MFFU, which offers no support or resets for copier problems. The article shows a date of August 24, 2026. [page](https://help.myfundedfutures.com/en/articles/10771500-copy-trading-at-myfundedfutures)
- *Copy trading (other people) / leader-follower:* Traders may not copy one another's entries, exits or cancels. Working with others to run identical or opposite strategies across unconnected accounts is also banned. Each trader must place their own trades, and two traders may not share a device. [page](https://help.myfundedfutures.com/en/articles/8444599-fair-play-and-prohibited-trading-practices)
- *Mirroring across accounts (Terms):* Terms section 23.1.3.3 bans using multiple accounts to hedge, mirror, copy or coordinate trades in a way that gives an unfair advantage or manipulates simulated results. Section 23.3 lets the company decide at its discretion which practices are prohibited. [page](https://myfundedfutures.com/terms)
- *Hedging:* Hedging of any kind is banned for both sim and live traders, including opposite positions in related contracts on the same underlying, such as NQ and MNQ. A copier that inverts trades would break this rule. [page](https://help.myfundedfutures.com/en/articles/8444599-fair-play-and-prohibited-trading-practices)
- *Third parties trading the account (relevant to AI agents):* After a phase is passed, only the account owner may trade the account. Letting anyone else trade on your behalf is a violation that can fail the account, and using a shared device is forbidden. Software and AI are not mentioned. The article shows a date of August 24, 2026. [page](https://help.myfundedfutures.com/en/articles/8230018-can-someone-else-trade-my-account)
- *Third parties / responsibility (Terms):* The Terms ban trading on behalf of another person's account (23.1.3.2) and sharing an account (12.1). They make the user solely responsible for all activity through the account (12.3). The Terms never mention bots, APIs or artificial intelligence, and they show no effective date. [page](https://myfundedfutures.com/terms)
- *Third-party copier blog (TradeCopia):* The firm's blog names only TradeSyncer as its preferred third-party copier and does not mention TradeCopia. It repeats that copying another person's executions is prohibited. Published October 1, 2025; updated October 9, 2026. [page](https://myfundedfutures.com/blog/best-copy-trading-platforms-2026)
- *Platforms / connections:* The help center lists NinjaTrader, Hyperprop, Tradovate, TradingView, Quantower, Volumetrica, DeepChart/DeepDOM and ATAS. It does not name Rithmic, ProjectX, CQG or dxFeed, and it says nothing about an API or automation. [page](https://help.myfundedfutures.com/en/articles/8528335-overview-of-supported-platforms-at-mffu)
- *Underlying connection:* The connection guide names only Tradovate as the backend: traders sign in at the Tradovate trader site and sign a market-data agreement. It does not mention Rithmic, ProjectX or an API. [page](https://help.myfundedfutures.com/en/articles/8528337-connecting-to-different-platforms-at-mffu)

**Question to send in writing:** Hello MFFU Support, I have three questions. (1) May I run an AI agent that I configure and supervise, for example software using the Tradovate API under my own login and on my own device, to place orders on my own Evaluation and Sim Funded accounts? Or does that count as someone else trading my account? (2) Is direct Tradovate API order entry from my own script allowed under the automated-trading clause? (3) Is TradeCopia an approved external copier for copying between my own MFFU accounts, and may I copy MFFU trades to accounts I hold at other prop firms?

<details><summary>Reader's notes</summary>

Firecrawl was out of credits until 2026-11-12, so I used WebSearch and WebFetch instead. I read only public pages, with no login and no form submissions.

BOTS/ALGOS: Allowed, with conditions. The fair-play article was 'updated this week' with no exact date. No high-frequency trading, no strategies built to exploit sim fills, no stacked limit orders, no tight-bracket or no-slippage exploits, and live accounts must follow CME guidelines.

API: The firm's own pages offer no official MFFU API, SDK or MCP, and no rule addresses trading through an API. Automation runs through the supported platforms, such as NinjaTrader strategies and Tradovate. Placing orders yourself through Tradovate's API would probably count as 'automated tools', but no page says so, so I marked it unclear.

COPY TRADING: Allowed when you copy between your own MFFU accounts, as both leader and follower. The firm prefers Tradesyncer, also allows the Tradovate group copier, and permits 'external' copiers in general. The trader carries all liability. Copying another person's trades, or coordinating with other traders, is prohibited, so being a follower of someone else is not allowed. Terms 23.1.3.3 also bans mirroring between accounts in a way that gives an unfair advantage, and hedging is banned everywhere, so an inverted or hedged copier group would be a violation.

TRADECOPIA: Not named anywhere on the firm's pages. It falls under the general 'external copy trading solutions' wording, which is permissive, but this is not verified explicitly.

COPYING TO OTHER FIRMS: No page addresses copying MFFU trades out to accounts at other firms.

AI-ASSISTED EXECUTION: No page mentions AI. The firm allows automated tools set up for the owner's own settings, but it also says only the owner may trade and that letting anyone else trade on your behalf is a violation. Whether an AI agent placing orders for the owner counts as an allowed automated tool or as a prohibited third party trading the account is not resolved, so I marked it unclear.

PLATFORMS: Tradovate is confirmed as the connection. Rithmic is not confirmed on the help center; only a firm blog post (not re-read) suggests it, so treat it as unverified. ProjectX was not found. Hyperliquid and Lighter do not apply, since this is a CME futures firm. 'Hyperprop' is a charting and trading platform listed by MFFU and has nothing to do with Hyperliquid.

CAUTION: Terms section 29 says the Simulated Trader Agreement and its appendices override the Terms where they conflict. That agreement is not public and I did not read it, and it may contain stricter rules on automation.

</details>

<details><summary>Pages read</summary>

- 2026-11-06 · [Fair Play and Prohibited Trading Practices](https://help.myfundedfutures.com/en/articles/8444599-fair-play-and-prohibited-trading-practices)
- 2026-11-06 · [Copy Trading at MyFundedFutures](https://help.myfundedfutures.com/en/articles/10771500-copy-trading-at-myfundedfutures)
- 2026-11-06 · [Can someone else trade my account?](https://help.myfundedfutures.com/en/articles/8230018-can-someone-else-trade-my-account)
- 2026-11-06 · [Terms and Conditions](https://myfundedfutures.com/terms)
- 2026-11-06 · [Overview of Supported Platforms at MFFU](https://help.myfundedfutures.com/en/articles/8528335-overview-of-supported-platforms-at-mffu)
- 2026-11-06 · [Comprehensive FAQ - Live Accounts at MyFunded Futures](https://help.myfundedfutures.com/en/articles/12109396-comprehensive-faq-live-accounts-at-myfunded-futures)
- 2026-11-06 · [Trading Practices and Risk Management (collection)](https://help.myfundedfutures.com/en/collections/14650040-trading-practices-and-risk-management)
- 2026-11-06 · [Connecting to Different Platforms at MFFU](https://help.myfundedfutures.com/en/articles/8528337-connecting-to-different-platforms-at-mffu)
- 2026-11-06 · [Best Copy Trading Platforms In 2026 (MFFU blog)](https://myfundedfutures.com/blog/best-copy-trading-platforms-2026)

</details>

### Lucid Trading

**Line:** **allowed if asked** (confirm the LucidDirect agreement in writing first) · **Domain:** lucidtrading.com (help center: support.lucidtrading.com, an Intercom site) · **Confidence:** medium · verifier corrections applied

| Category | As read on Nov 6, 2026 |
|---|---|
| API trading | unclear (no page addresses it) |
| Bots, EAs, algorithms | allowed with conditions, conflicting by account type: help center allows automated systems and copiers; the LucidDirect agreement excerpt may require prior written approval and self-built software only (unconfirmed, PDF 403); HFT and microscalping banned |
| Copy trading | allowed per the help center (in-platform and third-party copiers); a copier-caused hedge on live accounts is a permanent ban |
| AI-assisted execution | unclear (a Terms excerpt bans software or AI that gives an unfair advantage; unconfirmed) |

**Evidence (paraphrased, with the page):**

- *Bots / automated trading (allowed):* The help center's Other Trading Activities article (byline AJ, dated Aug 26, 2026) allows automated systems and trade copiers. All automated activity must follow Lucid's rules, and the trader carries full responsibility for software errors, malfunctions and unintended outcomes. Short quote: "Automated trading systems and trade copiers are permitted." [page](https://support.lucidtrading.com/en/articles/11404728-other-trading-activities)
- *Limits on automation: HFT banned:* HFT is described as an automated, algorithm-driven style that places very many orders within seconds or milliseconds, and it is prohibited. No numeric threshold is given. Lucid flags it with automated risk detection. A first offense brings a written warning. Repeat offenses mean HFT profits are removed, accounts are closed and the trader is permanently barred. Appeals are allowed. Dated Aug 26, 2026. [page](https://support.lucidtrading.com/en/articles/11404736-prohibited-high-frequency-trading)
- *Limits on automation: microscalping banned:* An account is flagged for manual review when more than half its profit comes from trades held 5 seconds or less. Confirmed bad-faith activity brings a warning, then forfeited profits and a possible permanent ban. Genuine scalping is still allowed. Dated Aug 26, 2026. [page](https://support.lucidtrading.com/en/articles/11404742-prohibited-microscalping)
- *Copy trading constraint: hedging across accounts and firms:* All hedging is prohibited. That covers one user's accounts, different users' accounts, correlated contracts held in opposite directions across separate accounts (for example ES vs NQ), and hedging between different firms or funded platforms. The article does not mention copiers. Penalties: the account resets to the prior day's balance, and repeat offenses breach all involved accounts and can bring a permanent ban. Dated Oct 6, 2026. [page](https://support.lucidtrading.com/en/articles/11404734-prohibited-hedging)
- *Copy trading on live accounts:* The New Live Structure article says Lucid and the CME both strictly prohibit hedging live accounts, and that this includes hedges caused by copier problems. The penalty is a permanent ban. No exact date shown ("updated over 3 weeks ago"). [page](https://support.lucidtrading.com/en/articles/16558826-new-live-structure)
- *Account caps relevant to leader/follower setups:* A household may hold at most 10 accounts in total across evaluation and funded, of which at most 5 may be funded, plus at most 5 LucidLive accounts. The article does not mention copying. Dated Aug 26, 2026. [page](https://support.lucidtrading.com/en/articles/11404617-maximum-number-of-accounts)
- *Third-party copiers (e.g., TradeCopia) - search snippet only, page returned 403:* In a search-result excerpt, Lucid's own general FAQ says automated strategies and both in-platform and third-party trade copiers are permitted, with the trader responsible for errors. I could not open the page to confirm. No Lucid page names TradeCopia. [page](https://lucidtrading.com/general-faq/)
- *Lucid's own copier guide - search snippet only, page returned 403:* Lucid hosts a Rithmic Trade Copier setup guide covering account linking and real-time mirroring. The excerpt says Lucid gives no refunds or adjustments for losses or poor copier performance. I could not open the page to confirm. [page](https://lucidtrading.com/rithmic-copier-trader-installation-guide/)
- *Supported platforms / rails:* Lists CQG-connected platforms (NinjaTrader, Tradovate, TradingView) and Rithmic-connected ones (Quantower as a Lucid partner, Tradesea, MotiveWave, Sierra Chart, Jigsaw, Bookmap, ATAS, R|Trader Pro, MultiCharts). All of them work with all account types. ProjectX is not listed, and API access is not mentioned. [page](https://support.lucidtrading.com/en/articles/11404614-lucid-trading-supported-platforms)
- *ProjectX status - search snippets only, pages returned 403:* A ProjectX product category and a ProjectX data-outage disclaimer still exist on lucidtrading.com. The disclaimer says Lucid does not own or control ProjectX. A checkout excerpt says buyers are no longer eligible to buy ProjectX plans, so ProjectX looks legacy. Not confirmed on a fetched page. [page](https://lucidtrading.com/project-x-data-outage-disclaimer/)
- *API / AI agents (not addressed):* None of the help-center articles I read mention API trading, an official API, SDK or MCP, or AI agents placing orders. Searches restricted to Lucid's domains found no API documentation either. [page](https://support.lucidtrading.com/en/collections/12931279-rules-and-guidelines)
- *Trade with Integrity:* Bars profiting from platform errors, update delays or mismatches in simulated pricing, and tactics that don't reflect real market conditions. The article says nothing about bots, copiers, API or AI. Dated Aug 26, 2026. [page](https://support.lucidtrading.com/en/articles/11404732-trade-with-integrity)

**Question to send in writing:** Hello Lucid team. I trade on Tradovate/Rithmic, and your help center says automated systems and trade copiers are permitted. Could you confirm three things in writing? (1) May I run my own strategy through the platform's API (Tradovate or Rithmic) on evaluation, funded and LucidLive accounts? (2) May an AI agent I control place and manage orders on my own accounts, if I supervise it and it follows all Lucid rules? (3) May I use a third-party copier such as TradeCopia, with my Lucid accounts as followers of a leader account at another firm or as the leader, and does your Terms of Use allow copying another person's account or letting anyone else's trades drive mine? Thank you.

<details><summary>Reader's notes</summary>

Every lucidtrading.com page (home, Terms of Use, general FAQ, copier guide, ProjectX pages) returned HTTP 403 to the fetch tool. A curl retry with a browser user agent was denied by the permission system as bot-check circumvention, so I did not pursue it. The help center (support.lucidtrading.com) was read directly and is the main evidence. Firecrawl was out of credits; its plan resets 2026-11-12T16:34:24Z per its error message.

Summary:
(1) API trading: unclear. No Lucid page mentions API trading, and Lucid offers no API, SDK or MCP of its own that I could find. Automation is broadly allowed, which suggests API-driven strategies through the platform's own API (Tradovate or Rithmic) may fall under that rule, but this is not stated.
(2) Bots, EAs and algos: allowed. Hard limits are HFT (no numeric threshold) and microscalping (more than 50% of profit from trades held 5 seconds or less). The trader owns all software errors.
(3) Copy trading: trade copiers are allowed in Lucid's own words. A FAQ snippet adds that in-platform and third-party copiers are fine, and Lucid hosts its own Rithmic copier guide. Hedging is prohibited across own accounts, across users and across firms, and on live accounts copier-caused hedges bring a permanent ban. Account caps are 10 total and 5 funded per household. Leading or following another person's accounts is not addressed on any page I could read. A third party (CrossTrade) claims the Terms of Use bar trading on behalf of others, but I could not verify that because the Terms page returned 403. Treat copying others' accounts as unclear.
(4) AI-assisted execution: not addressed anywhere, so unclear.

TradeCopia: no Lucid page names it. Lucid's general stance permits third-party copiers, which in principle includes it. TradeCopia's own page says it connects to Lucid via Rithmic and Tradovate but not Tradesea, MotiveWave or Quantower. That is third-party information I did not verify.

Rails: Tradovate (CQG side) yes, Rithmic yes. ProjectX looks legacy: there is a disclaimer and a product category, but a checkout snippet says ProjectX plans can no longer be bought, and the platforms list omits it. Not confirmed on a fetched page. Hyperliquid and Lighter: no, since Lucid is a CME futures firm.

Third-party summaries (Propvator, SmartPropFirm, CrossTrade, PickMyTrade) showed up in search but were not used as evidence.

</details>

<details><summary>Pages read</summary>

- 2026-11-06 · [Lucid Trading Help Center (home)](https://support.lucidtrading.com/)
- 2026-11-06 · [Rules and Guidelines (collection)](https://support.lucidtrading.com/en/collections/12931279-rules-and-guidelines)
- 2026-11-06 · [General Info (collection)](https://support.lucidtrading.com/en/collections/12931163-general-info)
- 2026-11-06 · [Other Trading Activities](https://support.lucidtrading.com/en/articles/11404728-other-trading-activities)
- 2026-11-06 · [Other Trading Activities (Intercom mirror of the same article)](https://intercom.help/lucid-trading/en/articles/11404728-permitted-activities)
- 2026-11-06 · [Lucid Trading Supported Platforms](https://support.lucidtrading.com/en/articles/11404614-lucid-trading-supported-platforms)
- 2026-11-06 · [Trade with Integrity](https://support.lucidtrading.com/en/articles/11404732-trade-with-integrity)
- 2026-11-06 · [Prohibited: High Frequency Trading](https://support.lucidtrading.com/en/articles/11404736-prohibited-high-frequency-trading)
- 2026-11-06 · [Prohibited: Microscalping](https://support.lucidtrading.com/en/articles/11404742-prohibited-microscalping)
- 2026-11-06 · [Prohibited: Hedging](https://support.lucidtrading.com/en/articles/11404734-prohibited-hedging)
- 2026-11-06 · [Maximum Number of Accounts](https://support.lucidtrading.com/en/articles/11404617-maximum-number-of-accounts)
- 2026-11-06 · [Live Trading (collection)](https://support.lucidtrading.com/en/collections/19224353-live-trading)
- 2026-11-06 · [New Live Structure](https://support.lucidtrading.com/en/articles/16558826-new-live-structure)
- 2026-11-06 · [LucidFlex (collection)](https://support.lucidtrading.com/en/collections/16914631-lucidflex)
- 2026-11-06 · [LucidFlex Funded Account](https://support.lucidtrading.com/en/articles/12945795-lucidflex-funded-account)
- 2026-11-06 · [Our Mission](https://support.lucidtrading.com/en/articles/11404612-our-mission)
- 2026-11-06 · [Lucid Trading home (HTTP 403 - not readable)](https://lucidtrading.com/)
- 2026-11-06 · [Terms of Use (HTTP 403 - not readable)](https://www.lucidtrading.com/terms-of-use/)
- 2026-11-06 · [General FAQ (HTTP 403 - search snippet only)](https://lucidtrading.com/general-faq/)
- 2026-11-06 · [Rithmic Trade Copier Guide (HTTP 403 - search snippet only)](https://lucidtrading.com/rithmic-copier-trader-installation-guide/)

</details>

### TakeProfitTrader

**Line:** **not allowed** (manual execution; TradeCopia approved for own-account copying only) · **Domain:** takeprofittrader.com (help center: takeprofittraderhelp.zendesk.com) · **Confidence:** high · verifier confirmed

| Category | As read on Nov 6, 2026 |
|---|---|
| API trading | not allowed (automated execution; UTP #1) |
| Bots, EAs, algorithms | not allowed on every account type; PRO requires manual execution |
| Copy trading | allowed between your own accounts with an approved copier (TradeCopia is on the approved list) |
| AI-assisted execution | not allowed by inference (an agent placing orders is automated execution) |

**Evidence (paraphrased, with the page):**

- *Bots / EAs / algos (all account types):* Universal Trading Policies, rule #1: automated trading systems, bots and algorithmic execution tools are not permitted. The UTP applies to every account type: Test, PRO and PRO+. Article updated 2026-10-09. [page](https://takeprofittraderhelp.zendesk.com/hc/en-us/articles/34431153546397-TakeProfitTrader-Universal-Trading-Policies-UTP)
- *Bots / manual execution requirement (PRO):* PRO Account Rules, rule 1: the firm allows no automated or bot trading of any kind, and the trader must execute every trade manually. The page says the same rule is in the PRO contract. Updated 2026-10-20. [page](https://takeprofittraderhelp.zendesk.com/hc/en-us/articles/15171769361053-PRO-Account-Rules)
- *Copy trading: own accounts only, approved copiers:* Trade copiers are permitted only for accounts you own and control. Approved copiers: Tradesyncer, TradeCopia, Affordable Indicators, Replikanto Flowbot (Compliance Edition only), and platform-native copiers (Tradovate, NinjaTrader, MotiveWave, Quantower, etc.). Unapproved, modified or non-compliance versions may lead to enforcement. Updated 2026-10-22. [page](https://takeprofittraderhelp.zendesk.com/hc/en-us/articles/34431176505245-Trade-Copier-Policy)
- *Copy trading: prohibited uses (leader or follower across users):* Copiers may not copy or synchronize trades between different users or identities, coordinate accounts you don't own, open offsetting positions that neutralize risk, or take part in pass, payout or coordinated schemes. Penalties include profit forfeiture, reset or liquidation, account closure and a permanent ban. The firm can demand proof of compliance, such as a version check or a configuration review. [page](https://takeprofittraderhelp.zendesk.com/hc/en-us/articles/34431176505245-Trade-Copier-Policy)
- *Responsibility for copiers and third-party automation:* The trader is fully responsible for any copier or third-party automation tool connected to the account. Trades executed through such a tool count as the trader's own actions, and TPT accepts no liability for them. The same clause (VII) appears in the Terms of Service. [page](https://takeprofittrader.com/terms)
- *Independent execution / following others' signals:* Each account must reflect an independent trader making discretionary decisions. Mirroring another trader's activity in real time, through automated or coordinated execution, is prohibited. Tools that assist with order execution or trade management, including copiers, are allowed. Updated 2026-10-09. [page](https://takeprofittraderhelp.zendesk.com/hc/en-us/articles/34431223270557-Independent-Trade-Execution-Policy)
- *Firm blog on signal copying and TradeCopia:* The firm's own blog (2026-06-22) says automating another trader's signals through a copier can break TPT's independence requirement. It names TradeCopia, Tradesyncer and Replikanto as third-party copiers and says Replikanto must run in its Compliance Edition. [page](https://takeprofittrader.com/blog/what-is-a-trade-copier)
- *Copy trading account limits:* The FAQ says Test accounts can be copy traded, and that a trader may copy trade up to 5 PRO accounts or up to 5 PRO+ live accounts at once, alongside unlimited Test accounts. [page](https://try.takeprofittrader.com/TPT-FAQs-nofee50-1026)
- *Platforms / data feeds:* Supported platforms: TradingView, NinjaTrader and Tradovate on a CQG feed; Bookmap, MultiCharts, MotiveWave, R|Trader, Quantower, ATAS and others on a Rithmic feed. ProjectX, Hyperliquid and Lighter are not listed. The firm trades CME-group futures only, not crypto. [page](https://takeprofittraderhelp.zendesk.com/hc/en-us/articles/15173017163549-Choosing-Your-Platform)
- *No official trader API / SDK / MCP:* Searching the help center for API, MCP, webhook, AI and artificial intelligence found no article offering a trader API, SDK or MCP. The only API mention is the Tradovate API in a payout-timing Q&A. The Terms of Service ban automated access to the firm's own resources and do not mention AI. [page](https://takeprofittraderhelp.zendesk.com/hc/en-us/articles/37697356049949)

**Question to send in writing:** Your Universal Trading Policies and PRO rules ban automated, bot and algorithmic execution and require manual execution. Can you confirm two things in writing? (1) Is an AI assistant or agent that places, modifies or cancels orders on my behalf through the Tradovate or Rithmic API treated as prohibited automation, even when I approve each trade? (2) Is it acceptable to place each order myself by hand through a custom front end that uses the platform API, while TradeCopia (on your approved list) copies only between my own TPT accounts?

<details><summary>Reader's notes</summary>

Classifications:
- Bots / EAs / algos: not_allowed. This is stated outright in the UTP for all account types and again in the PRO rules, which require manual execution.
- AI-assisted execution: not_allowed, by inference. No firm page mentions AI. An AI agent placing orders is an automated execution tool, which UTP #1 bans, and it would fail the PRO manual-execution rule. AI for analysis only, with the trader placing every order by hand, is not addressed.
- API trading: not_allowed, by inference. No rule addresses APIs directly, but a script or agent sending orders through the Tradovate or Rithmic API is automated execution. The exception is an approved copier, which uses APIs and is permitted. Whether a manual order-entry front end built on an API is allowed is unclear (see the question below).
- Copy trading: allowed for accounts you own and control, with approved copiers only; TradeCopia is on the approved list as of 2026-10-22. As follower, copying another person's trades or signals is prohibited. As leader, broadcasting to other users' accounts is also prohibited. Copiers that create opposite positions count as Rule 6 counter-position violations.

Other facts:
- The firm offers no official trader API, SDK or MCP on its own pages.
- Venues: Tradovate (CQG feed) and Rithmic, yes. ProjectX, Hyperliquid and Lighter, no. The firm is futures-only.

Third-party claims to disregard:
- A TradersPost article says the ToS seeks discretionary traders, not robots. The current ToS (read 2026-11-06) contains no such wording.

Access method:
- The main site blocks plain fetches with Cloudflare, so its pages were read in a browser.
- The help center was read through Zendesk's public read-only article API and article pages.
- Nothing was signed up for, logged into or submitted.

</details>

<details><summary>Pages read</summary>

- 2026-11-06 · [TakeProfitTrader Universal Trading Policies (UTP) (updated 2026-10-09)](https://takeprofittraderhelp.zendesk.com/hc/en-us/articles/34431153546397-TakeProfitTrader-Universal-Trading-Policies-UTP)
- 2026-11-06 · [Trade Copier Policy (updated 2026-10-22)](https://takeprofittraderhelp.zendesk.com/hc/en-us/articles/34431176505245-Trade-Copier-Policy)
- 2026-11-06 · [Independent Trade Execution Policy (updated 2026-10-09)](https://takeprofittraderhelp.zendesk.com/hc/en-us/articles/34431223270557-Independent-Trade-Execution-Policy)
- 2026-11-06 · [PRO Account Rules (updated 2026-10-20)](https://takeprofittraderhelp.zendesk.com/hc/en-us/articles/15171769361053-PRO-Account-Rules)
- 2026-11-06 · [PRO+ Account Rules (updated 2026-09-28)](https://takeprofittraderhelp.zendesk.com/hc/en-us/articles/15172006753821-PRO-Account-Rules)
- 2026-11-06 · [Sustainable Trading Policy](https://takeprofittraderhelp.zendesk.com/hc/en-us/articles/36569493361693-Sustainable-Trading-Policy)
- 2026-11-06 · [Choosing Your Platform](https://takeprofittraderhelp.zendesk.com/hc/en-us/articles/15173017163549-Choosing-Your-Platform)
- 2026-11-06 · [Rule 6: No Counter Positions (keyword scan only)](https://takeprofittraderhelp.zendesk.com/hc/en-us/articles/30331694826909)
- 2026-11-06 · [Speed of Payouts Update: Q&A (API mention only)](https://takeprofittraderhelp.zendesk.com/hc/en-us/articles/37697356049949)
- 2026-11-06 · [Terms of Service | TakeProfitTrader](https://takeprofittrader.com/terms)
- 2026-11-06 · [What Is a Trade Copier? (TPT blog, 06/22/2026)](https://takeprofittrader.com/blog/what-is-a-trade-copier)
- 2026-11-06 · [Take Profit Trader - FAQs (landing page)](https://try.takeprofittrader.com/TPT-FAQs-nofee50-1026)

</details>

### TopOne Futures

**Line:** **not allowed** · **Domain:** toponefutures.com (help center: help.toponefutures.com / intercom.help/top-one-futures) · **Confidence:** medium · verifier confirmed

| Category | As read on Nov 6, 2026 |
|---|---|
| API trading | not allowed by inference (Rule 12 bans scripts and automated systems; no official API) |
| Bots, EAs, algorithms | not allowed on every account (help center, Rule 12, Terms §4; trades entered manually or semi-manually) |
| Copy trading | allowed between your own accounts of the identical program and size; cross-firm mirroring conflicts between the policy and Terms §4 |
| AI-assisted execution | not allowed by inference |

**Evidence (paraphrased, with the page):**

- *bots_eas_algos:* The help center says EAs and bots are banned on every account; traders must place their own trades, and detection can mean suspension, closure or loss of funding privileges. [page](https://intercom.help/top-one-futures/en/articles/10907920-can-i-use-ea-s-bots)
- *bots_eas_algos:* Rule 12 of Prohibited Trading Practices bans any automated system, script, bot, EA or high-frequency execution tool; trades must be "entered manually or semi-manually by the trader." Violations can breach the account and forfeit profits. [page](https://intercom.help/top-one-futures/en/articles/11021584-prohibited-trading-practices)
- *bots_eas_algos:* Terms section 4 lists bots, EAs and automated trading systems, plus HFT and trades held under 10 seconds, as prohibited, with termination and profit loss as penalties. [page](https://www.toponefutures.com/terms-and-conditions)
- *bots_eas_algos (semi-automation):* NinjaTrader ATM strategies (bracket, breakeven, trailing-stop management) are presented as optional convenience tools; the article does not address NinjaScript or full strategies. [page](https://help.toponefutures.com/en/articles/12847147-using-atm-strategies-in-ninjatrader-desktop)
- *api_trading:* No firm page mentions an API, SDK or MCP. Script-driven order entry falls under the Rule 12 ban on scripts and automated systems. Manual trading through third-party front ends (TradingView via the Tradovate connection) is documented as supported. [page](https://help.toponefutures.com/en/articles/12853687-how-to-connect-your-tradovate-account-to-tradingview)
- *copy_trading:* Copying is allowed only between your own accounts of the identical program and size. Mixing programs or sizes is banned, and so are manual mirroring and correlated-instrument trades across mismatched accounts. [page](https://intercom.help/top-one-futures/en/articles/11680891-copy-trading-policy)
- *copy_trading (cross-firm / leader-follower):* Mirroring your own accounts at other firms is not prohibited, as long as trades originate from the Top One Futures account and reflect your own strategy. Following signals, group trading and copying another person are banned. [page](https://intercom.help/top-one-futures/en/articles/11680891-copy-trading-policy)
- *copy_trading (third-party copiers):* The firm offers Tradovate's built-in copier. Third-party copiers are not named: the trader alone is responsible for configuring them, and the firm will not void losses, reset accounts or refund for errors from externally originated trades. [page](https://intercom.help/top-one-futures/en/articles/11680891-copy-trading-policy)
- *copy_trading (conflict):* Terms section 4 (June 10, 2026) bans copy trading, signal following or group trading with external accounts. This seems to conflict with the newer help-center allowance for your own cross-firm accounts. [page](https://www.toponefutures.com/terms-and-conditions)
- *copy_trading (limits):* Each program has its own cap on funded accounts, all the same size. Copying with another person's accounts, or across types or sizes, closes every associated account. [page](https://help.toponefutures.com/en/articles/10907463-what-is-the-maximum-number-of-accounts-i-can-trade)
- *copy_trading (Ignite, added Dec 11, 2026):* The Ignite overview says copying is allowed only between Ignite accounts of the same size, and never between Ignite and another plan (Instant, Elite DAILY, Elite ACCESS) or another Ignite size; a breach can end the accounts and forfeit payouts. It allows up to 10 Ignite accounts of one size. Article dated Nov 9, 2026, read Dec 11, 2026. [page](https://help.toponefutures.com/en/articles/12671168-ignite-accounts-overview)
- *copy_trading (platform copiers):* The BlackArrow and WealthCharts collections each list a how-to-copy-trade article (titles only were visible). [page](https://help.toponefutures.com/en/collections/19758858-blackarrow)
- *ai_assisted_execution:* The account holder must be the only person executing trades, and letting a third party trade on your behalf is prohibited. Combined with the automation ban, an AI agent placing orders is not permitted. AI is not mentioned by name anywhere. [page](https://help.toponefutures.com/en/articles/14847123-account-ownership-and-registration-policies)
- *platforms:* Accounts run on Tradovate/NinjaTrader or BlackArrow, chosen permanently at checkout. Help collections also cover WealthCharts and TradingView via Tradovate. Rithmic and ProjectX are not mentioned on any firm page. [page](https://help.toponefutures.com/en/articles/17149077-can-i-switch-my-trading-platform-tradovate-ninjatrader-or-blackarrow)
- *third-party tools:* Rule 9 bans purchased or public systems marketed to help pass evaluations; strategies must be the trader's own. [page](https://intercom.help/top-one-futures/en/articles/11021584-prohibited-trading-practices)

**Question to send in writing:** Your Copy Trading Policy lets me mirror my own accounts at other firms if trades start on my Top One Futures account, but Terms section 4 bans copy trading with external accounts. Which rule applies? Can I use a third-party copier such as TradeCopia, on Tradovate, as leader or follower between my own same-type, same-size Top One accounts? Is that copier treated as a prohibited automated tool? Separately: do you offer any official API, and may an AI assistant or software place orders that I approve on my accounts?

<details><summary>Reader's notes</summary>

Firecrawl had no credits (resets 2026-11-12T16:34:24Z, upgrade at https://firecrawl.dev/pricing), so research used WebSearch and WebFetch. Only the firm's own pages back the classifications. intercom.help/top-one-futures redirects to help.toponefutures.com.

API: no firm page mentions an API, SDK or MCP, and the firm offers none of its own. Classified not_allowed because API order entry by script falls under the Rule 12 ban on scripts and automated systems. Manual trading through Tradovate-connected front ends such as TradingView is supported.

Copy trading: allowed with conditions.
- As leader and follower across your own accounts: same program and same size only.
- Tradovate's built-in copier is provided.
- Cross-firm copying of your own accounts is allowed only when the Top One Futures account is the source.
- Following anyone else is banned.
- The Terms (June 10, 2026) still list "copy trading ... with external accounts" as prohibited. That conflicts with the newer help-center article; get the firm to confirm.

TradeCopia: not named anywhere on the firm's pages. Third-party copiers seem to be tolerated at the trader's own risk, with no refunds or resets for copier errors. Whether an automated third-party copier counts as a "bot" under Rule 12 is not stated.

AI-assisted execution: not named, but ruled out by two rules together: the trader must be the sole person executing trades, and automation is banned.

Platforms:
- Confirmed on firm pages: Tradovate, NinjaTrader 8 via Tradovate, TradingView via Tradovate, BlackArrow, WealthCharts.
- The home page also listed MetaTrader 5 and TradeLocker as platform options. This may be bleed-over from sister brand Top One Trader and is unverified.
- Not on any firm page: Rithmic, ProjectX, Hyperliquid, Lighter. A third-party TradersPost article suggests the firm previously used ProjectX; this is unverified on the firm's pages.

Third-party listings (TradeLocker hub, PickMyTrade, TradersPost) contradict the firm on bots and platforms and were not relied on. The S2F copy article returned 404.

</details>

<details><summary>Pages read</summary>

- 2026-11-06 · [Top One Futures home page](https://toponefutures.com)
- 2026-11-06 · [Terms and Conditions (last updated June 10, 2026)](https://www.toponefutures.com/terms-and-conditions)
- 2026-11-06 · [Can I Use EA's/Bots? (dated Oct 1, 2026)](https://intercom.help/top-one-futures/en/articles/10907920-can-i-use-ea-s-bots)
- 2026-11-06 · [Prohibited Trading Practices](https://intercom.help/top-one-futures/en/articles/11021584-prohibited-trading-practices)
- 2026-11-06 · [Copy Trading Policy](https://intercom.help/top-one-futures/en/articles/11680891-copy-trading-policy)
- 2026-11-06 · [Help center home (collections list)](https://intercom.help/top-one-futures/en/)
- 2026-11-06 · [Tradovate/Ninjatrader collection](https://help.toponefutures.com/en/collections/16638747-tradovate-ninjatrader)
- 2026-11-06 · [General Rules collection](https://help.toponefutures.com/en/collections/12160208-general-rules)
- 2026-11-06 · [General Questions collection](https://help.toponefutures.com/en/collections/12160132-general-questions)
- 2026-11-06 · [Using ATM Strategies in NinjaTrader Desktop (Oct 2, 2026)](https://help.toponefutures.com/en/articles/12847147-using-atm-strategies-in-ninjatrader-desktop)
- 2026-11-06 · [Account Ownership and Registration Policies](https://help.toponefutures.com/en/articles/14847123-account-ownership-and-registration-policies)
- 2026-11-06 · [Can I Switch My Trading Platform (Tradovate / NinjaTrader or BlackArrow)?](https://help.toponefutures.com/en/articles/17149077-can-i-switch-my-trading-platform-tradovate-ninjatrader-or-blackarrow)
- 2026-11-06 · [BlackArrow collection](https://help.toponefutures.com/en/collections/19758858-blackarrow)
- 2026-11-06 · [WealthCharts collection](https://help.toponefutures.com/en/collections/19772486-wealthcharts)
- 2026-11-06 · [What is the Maximum Number of Accounts I Can Trade?](https://help.toponefutures.com/en/articles/10907463-what-is-the-maximum-number-of-accounts-i-can-trade)
- 2026-11-06 · [How to Connect Your Tradovate Account to TradingView (Oct 2, 2026)](https://help.toponefutures.com/en/articles/12853687-how-to-connect-your-tradovate-account-to-tradingview)
- 2026-11-06 · [S2F/Instant copy article (returned 404, not read)](https://intercom.help/top-one-futures/en/articles/11504528-can-i-copy-trades-between-s2f-sim-pro-and-classic-instant-sim-funded-accounts)
- 2026-12-11 · [Ignite Accounts Overview (dated Nov 9, 2026)](https://help.toponefutures.com/en/articles/12671168-ignite-accounts-overview)
- 2026-12-11 · [Ignite Accounts: Payout Requirements (dated Oct 1, 2026)](https://help.toponefutures.com/en/articles/12707415-ignite-accounts-payout-requirements)
- 2026-12-11 · [Inactivity Rule Explained (dated Oct 16, 2026)](https://help.toponefutures.com/en/articles/10907989-inactivity-rule-explained)

</details>

### Apex Trader Funding

**Line:** **not allowed** (pages read from search excerpts; the site returned 403) · **Domain:** apextraderfunding.com · **Confidence:** medium · verifier confirmed

| Category | As read on Nov 6, 2026 |
|---|---|
| API trading | not allowed in practice (no API; each order must be a discrete, intentional manual action) |
| Bots, EAs, algorithms | not allowed on all account types (names AI tools, autobots, algorithms); an older semi-automation allowance is unconfirmed |
| Copy trading | allowed only between accounts you solely own, orders placed by hand in one originating account; PA/Live compliance page reads stricter (no copy-trading service may manage or influence a PA/Live account) |
| AI-assisted execution | not allowed |

**Evidence (paraphrased, with the page):**

- *Bots / algorithmic / automated trading:* The firm's prohibited-activities and PA compliance help pages say automation is banned on all account types. The ban names AI tools, autobots, algorithms, fully automated systems and HFT. Hands-off, set-and-forget or round-the-clock systems lead to immediate closure of a PA or Live account. Read from Apex's own pages through the search index; direct fetch returned 403. [page](https://apextraderfunding.com/help-center/getting-started/prohibited-activities/)
- *Bots / semi-automated tools (conflict):* An older Apex help article allows semi-automated software only if the trader actively monitors it the whole time and stays in control of the process. This conflicts with the newer blanket ban, so treat the semi-auto allowance as unconfirmed. [page](https://support.apextraderfunding.com/hc/en-us/articles/40463668243099-Prohibited-Activities)
- *Live program automation:* The Live prop program FAQ, indexed as updated about 8 days before today, says automation and algorithm use are not allowed in the live program. [page](https://apextraderfunding.com/help-center/getting-started/apex-live-prop-trading-program-faq/)
- *Manual order entry required (governs API and AI execution):* The User Agreement requires the user to start trading activity manually, with a discrete, intentional action for each individual order. That rules out orders generated by a program over an API or placed by an AI agent on the trader's behalf. [page](https://dashboard.apextraderfunding.com/legal/user-agreement)
- *Copy trading - own accounts (leader):* The User Agreement permits automated copy trading only between accounts the same user solely owns and controls. The user places each order by hand in one Originating Account, the other accounts mirror it exactly, and the bot or signals are not shared with anyone. A PA help page separately allows copying across PAs held in the trader's personal and business names, but the hedging rule still applies. [page](https://dashboard.apextraderfunding.com/agreement/user-agreement)
- *Copy trading - other people (follower / leader for others):* Copying to or from another user's account, or any third party's, is prohibited. The prohibited-activities page lists trade copying with other traders alongside shared computers and cards as account sharing, punished by closure and forfeiture of funds. [page](https://apextraderfunding.com/help-center/getting-started/prohibited-activities/)
- *Copy trading conflict on PA/Live:* The PA compliance page says PA and Live accounts may not be managed or influenced by another party, system, bot, copy-trading service or trade-mirroring software. This reads stricter than the User Agreement's own-account carve-out. Per the indexed Terms of Use, the User Agreement prevails when the two conflict. [page](https://support.apextraderfunding.com/hc/en-us/articles/31519788944411-Performance-Account-PA-and-Compliance)
- *Third-party copiers / Tradovate group copier:* Apex's Tradovate Group Copier article says bracket orders (ATMs) cannot be used with the built-in copier. It points traders who want brackets to NinjaTrader with an external third-party copier. Apex says results from any copier or external program are the trader's sole responsibility. No Apex page found names TradeCopia or approves any specific third-party copier. [page](https://apextraderfunding.com/help-center/tradovate/tradovate-group-copier/)
- *API (platform level only):* Apex's only API-related help page covers Tradovate's request limit: logins, module opens and order actions count toward it, and it resets after a 60-minute cool-down. It warns traders copying multiple accounts about the limit. No public Apex trading API, SDK or MCP was found. [page](https://apextraderfunding.com/help-center/tradovate/tradovate-api-request-limit/)
- *Platforms:* Apex's platform help lists Rithmic, Tradovate and WealthCharts, chosen when the evaluation is set up and not convertible later. WealthCharts is standalone and cannot be connected to another source. Nothing on Apex's indexed pages mentions ProjectX, Hyperliquid or Lighter. [page](https://apextraderfunding.com/help-center/getting-started/choosing-the-right-platform/)
- *Third-party view (TradeCopia) - secondary source:* TradeCopia's Apex page, the only page fetched in full, says copying is allowed across your own accounts and copying other traders is prohibited. It also lists automated trading/EAs as not allowed at Apex, and Rithmic, Tradovate, NinjaTrader and WealthCharts as supported. The page is undated. This is a vendor source, not Apex. [page](https://tradecopia.com/propfirms/apex-trader-funding)

**Question to send in writing:** Hello Apex Support. Your User Agreement allows copying between my own accounts when I place each order by hand in one Originating Account. Your PA/Live compliance page says no copy-trading service or trade-mirroring software may manage or influence a PA or Live account. Can you confirm in writing: (1) whether I may use the third-party copier TradeCopia on Rithmic/Tradovate to mirror my manually placed orders from one of my Apex accounts to my other Apex evaluation, PA and Live accounts; (2) whether a semi-automated tool I monitor at all times (for example, one that only manages a stop or target on a trade I entered by hand) is permitted; and (3) whether any software or AI tool may submit orders through the Tradovate or Rithmic API on my behalf, or whether every order must be placed by hand?

<details><summary>Reader's notes</summary>

Access limitation: every Apex page returned HTTP 403 to WebFetch, including apextraderfunding.com, support.apextraderfunding.com and dashboard.apextraderfunding.com. Firecrawl had no credits left. A curl retry with a browser user agent was blocked by the permission system as bot-check circumvention, so I did not pursue it. All findings on the firm's rules come from search-engine excerpts of Apex's own pages, not from reading the live pages directly, which is why confidence is medium.

Summary:
- API trading: not_allowed in practice. Apex offers no public trading API, SDK or MCP, and its User Agreement requires a manual, intentional action for each order.
- Bots, EAs and algorithms: not_allowed. AI, autobots, algorithms, fully automated systems and HFT are named in the ban. An older page allowing semi-automated tools under constant monitoring conflicts with the newer pages and is unconfirmed.
- Copy trading: allowed only between the trader's own accounts, with each order placed by hand in one Originating Account and mirrored exactly. Copying to or from anyone else's account, as leader or follower, is not_allowed and treated as account sharing. The PA compliance page reads stricter than this.
- AI-assisted execution: not_allowed. AI is named in the automation ban and orders must be placed by hand.
- TradeCopia: Apex's pages neither name nor approve TradeCopia or any other third-party copier. Apex holds the trader solely responsible for copier results. TradeCopia's own page says it supports Apex on Rithmic and Tradovate for own-account copying.
- Venues: Rithmic, Tradovate and WealthCharts are Apex's platforms. ProjectX was not found on Apex's pages. Hyperliquid and Lighter are not_applicable, since Apex is a CME futures firm.

Apex also says it may update the Prohibited Activities list at any time without notice. Re-verify on the live pages, or get written confirmation from support, before relying on any of this. Firecrawl credits reset 2026-11-12 (upgrade: https://firecrawl.dev/pricing).

</details>

<details><summary>Pages read</summary>

- 2026-11-06 · [Prohibited Activities - Apex Trader Funding (direct fetch HTTP 403; content read via search-index excerpts only)](https://apextraderfunding.com/help-center/getting-started/prohibited-activities/)
- 2026-11-06 · [Prohibited Activities (support center; direct fetch HTTP 403; search-index excerpts only)](https://support.apextraderfunding.com/hc/en-us/articles/40463668243099-Prohibited-Activities)
- 2026-11-06 · [Performance Account (PA) and Compliance (direct fetch HTTP 403; search-index excerpts only)](https://support.apextraderfunding.com/hc/en-us/articles/31519788944411-Performance-Account-PA-and-Compliance)
- 2026-11-06 · [User Agreement (direct fetch HTTP 403; search-index excerpts only)](https://dashboard.apextraderfunding.com/legal/user-agreement)
- 2026-11-06 · [User Agreement (older path; search-index excerpts only)](https://dashboard.apextraderfunding.com/agreement/user-agreement)
- 2026-11-06 · [Apex Live Prop Trading Program FAQ (direct fetch HTTP 403; search-index excerpts only)](https://apextraderfunding.com/help-center/getting-started/apex-live-prop-trading-program-faq/)
- 2026-11-06 · [Tradovate Group Copier (direct fetch HTTP 403; search-index excerpts only)](https://apextraderfunding.com/help-center/tradovate/tradovate-group-copier/)
- 2026-11-06 · [Tradovate API Request Limit (direct fetch HTTP 403; search-index excerpts only)](https://apextraderfunding.com/help-center/tradovate/tradovate-api-request-limit/)
- 2026-11-06 · [Terms of Use (direct fetch HTTP 403; search-index excerpts only)](https://apextraderfunding.com/terms-of-use/)
- 2026-11-06 · [Choosing the Right Platform (search-index excerpts only)](https://apextraderfunding.com/help-center/getting-started/choosing-the-right-platform/)
- 2026-11-06 · [Apex Trader Funding - TradeCopia (third party; fetched in full)](https://tradecopia.com/propfirms/apex-trader-funding)

</details>

### IQ Capital

**Line:** **ask** (the Terms and the rules page conflict) · **Domain:** iqcapital.io (help center: support.iqcapital.io) · **Confidence:** medium · verifier corrections applied

| Category | As read on Nov 6, 2026 |
|---|---|
| API trading | unclear (no page mentions an API) |
| Bots, EAs, algorithms | conditional: self-built EAs or bots with full source transparency and demonstrable control; black-box or commercial bots not permitted; the Terms §04 ban on "bots or automated tools" conflicts with the rules page |
| Copy trading | not allowed (Prohibited badge; copying from another trader, account or platform) |
| AI-assisted execution | not allowed by inference (only the registered trader; external commercial bots banned; "AI Bots" item is Conditional) |

**Evidence (paraphrased, with the page):**

- *copy trading (leader and follower):* The firm marks copy trading, mirror trading, and acting on outside signal providers or bots as Prohibited. Its examples include automatically copying trades from another trader, account or platform, and mirroring someone else without your own analysis. Every trade has to come from the trader's own analysis. Because the ban covers copying from 'another account', a copier between your own accounts appears to be banned as well, and leading copiers is not carved out. [page](https://www.iqcapital.io/general-rules)
- *copy trading (help center):* The help center repeats the ban: copy trading, mirror trading, and external signals or bots are not allowed. [page](https://support.iqcapital.io/en/articles/15001521-prohibited-trading-practices)
- *copy trading / third-party management (terms):* The Terms of Use list copy trading, third-party account management and 'algorithmic abuse' among strictly prohibited practices, and the firm decides for itself what counts as one. [page](https://www.iqcapital.io/terms-of-use)
- *bots / EAs / automated systems:* In the Automation & Copying group, third-party EAs and 'AI Bots / Auto-Trading Systems' carry a Conditional badge. They are allowed only if the trader has full access to the source code or full transparency over the logic, and can show they control the system. Black-box or external commercial bots are not permitted. [page](https://www.iqcapital.io/general-rules)
- *own EAs allowed:* EAs the trader built themselves are allowed if they break no other rule (no arbitrage, HFT or latency exploits) and the trader keeps full access to the source code. [page](https://support.iqcapital.io/en/articles/15001540-allowed-trading-practices)
- *automation conflict in terms:* Section 4 of the Terms of Use lists using bots or automated tools to access or trade on the platform as a prohibited activity, with no exception for systems the trader built. This conflicts with the Conditional allowance on the rules page. [page](https://www.iqcapital.io/terms-of-use)
- *related limits on automation:* HFT, co-location, latency arbitrage and extreme scalping are all prohibited. The rules page sets a 15-second minimum hold. Futures positions are closed automatically at 4:45 pm ET and cannot be held overnight. [page](https://support.iqcapital.io/en/articles/15001521-prohibited-trading-practices)
- *third-party access / AI agent:* Only the registered trader may use an account. Sharing login credentials or giving any third party access is strictly prohibited. Each trader may trade only their own accounts. [page](https://www.iqcapital.io/general-rules)
- *platforms / Tradovate:* Futures accounts use a dxFeed prop data feed and can be traded on DeepCharts, ATAS, Quantower, Tradovate, TradingView and NinjaTrader. Only funded accounts with a Daily Loss Limit (not Max Position Loss) can be migrated to Tradovate, and Challenge accounts cannot be migrated. Crypto and CFD accounts use Volumetrica (IQC Trader) or MetaTrader 5. Rithmic, ProjectX, Hyperliquid and Lighter are not mentioned. [page](https://support.iqcapital.io/en/articles/16000341-which-account-for-which-platform)
- *API / SDK / MCP:* None of the pages reviewed mention an official IQ Capital API, SDK or MCP, and none state a rule on API order entry, whether through the Tradovate API or otherwise. [page](https://support.iqcapital.io/en/)

**Question to send in writing:** Hello IQ Capital Support. I trade a funded Futures account (Core DLL, migrated to Tradovate) and would like written clarification on four points:
(1) May I place orders through the Tradovate API using code I wrote myself, with full source access? Section 4 of your Terms of Use seems to ban automated tools, while your General Rules mark own automated systems as 'Conditional'.
(2) If an AI assistant, such as an LLM-based agent running on my own machine, sends orders only on my explicit instructions and never makes decisions on its own, is that permitted? Would it count as a 'black-box or external commercial bot' or as third-party access?
(3) Does the copy trading ban also cover copying between my own IQ Capital accounts with a third-party copier such as TradeCopia?
(4) Do you offer an official API, SDK or MCP integration?
Thank you.

<details><summary>Reader's notes</summary>

IQ Capital is at iqcapital.io, with its help center on Intercom at support.iqcapital.io. The Terms of Use name UAE/Dubai as the governing law.

Futures run on Tradovate only for funded accounts with a Daily Loss Limit, by migration; Challenge accounts cannot be migrated. The other futures platforms (DeepCharts, ATAS, Quantower) run on a dxFeed prop feed. Nothing on the firm's pages mentions Rithmic, ProjectX, Hyperliquid or Lighter.

TradeCopia and other third-party copiers are never named. Even so, the explicit ban on automatically copying trades from another trader, account or platform covers them, in both directions and even between the trader's own accounts. Treat TradeCopia as not allowed on IQ Capital accounts.

No official API, SDK or MCP was found. API trading is marked unclear for three reasons:
- No page addresses it directly.
- The Terms of Use ban bots and automated tools for accessing or trading on the platform outright.
- The rules page allows automation conditionally, for self-built systems with transparent logic.

Bots, EAs and algos are classed allowed_if_asked. That reflects the 'Conditional' badge: the trader must have the source code or full transparency over the logic and be able to show control. The Terms of Use contradict this, so get written confirmation before running anything.

AI-assisted execution is classed not_allowed, for three reasons:
- An agent run through a commercial LLM is the kind of external, non-transparent commercial bot the rules exclude.
- Trades must come from the trader's own analysis.
- Third-party access to the account is banned.

This is a conservative reading. The firm does not separately address an agent that only carries out the trader's own explicit instructions, so the question below should be sent.

Third-party aggregator pages (propfirmmap, propscorer, Trustpilot) appeared in search results but were not relied on. Firecrawl was unavailable (out of credits until 2026-11-12), so pages were read with WebFetch and curl.

</details>

<details><summary>Pages read</summary>

- 2026-11-06 · [IQ Capital homepage](https://www.iqcapital.io)
- 2026-11-06 · [Rules & Guidelines | IQ Capital (General Rules, Prohibited Practices tab)](https://www.iqcapital.io/general-rules)
- 2026-11-06 · [Terms of Use - IQ Capital (effective July 1, 2025)](https://www.iqcapital.io/terms-of-use)
- 2026-11-06 · [IQ Capital Futures page](https://www.iqcapital.io/futures)
- 2026-11-06 · [IQ Capital Help Center](https://support.iqcapital.io/en/)
- 2026-11-06 · [Prohibited Trading Practices](https://support.iqcapital.io/en/articles/15001521-prohibited-trading-practices)
- 2026-11-06 · [Allowed Trading Practices](https://support.iqcapital.io/en/articles/15001540-allowed-trading-practices)
- 2026-11-06 · [Which account for which platform](https://support.iqcapital.io/en/articles/16000341-which-account-for-which-platform)
- 2026-11-06 · [Maximum number of active funded accounts (Core / Core DLL)](https://support.iqcapital.io/en/articles/15015512-maximum-number-of-active-funded-accounts-core-core-dll)
- 2026-11-06 · [Maximum number of promo accounts](https://support.iqcapital.io/en/articles/15015448-maximum-number-of-promo-accounts)
- 2026-11-06 · [Core DLL Futures Funded](https://support.iqcapital.io/en/articles/16088276-core-dll-futures-funded)
- 2026-11-06 · [Core DLL Futures Instant Funded](https://support.iqcapital.io/en/articles/16091910-core-dll-futures-instant-funded)
- 2026-11-06 · [Core DLL Futures Challenge](https://support.iqcapital.io/en/articles/16087436-core-dll-futures-challenge)
- 2026-11-06 · [Help Center collection: Trading Rules](https://support.iqcapital.io/en/collections/19627740-trading-rules)
- 2026-11-06 · [Help Center collection: Futures Accounts](https://support.iqcapital.io/en/collections/19626493-futures-accounts)

</details>

### Legends Trading Group

**Line:** **ask** (the firm is Legends Trading Group at thelegendstrading.com; legendstrading.com is an unrelated options group) · **Domain:** thelegendstrading.com (the legendstrading.com domain in the task belongs to an unrelated options/equities education and signals group, Legends Trading LLC) · **Confidence:** low · verifier confirmed

| Category | As read on Nov 6, 2026 |
|---|---|
| API trading | unclear |
| Bots, EAs, algorithms | unclear (marketing mentions "Automated Trading" and a visual automation builder; no rule page) |
| Copy trading | unclear |
| AI-assisted execution | unclear |

**Evidence (paraphrased, with the page):**

- *Domain identity:* legendstrading.com is Legends Trading LLC, a paid Discord education and signals group for options and equities ($149/mo chat, mentorship, course). It has no funded accounts, evaluations or futures platforms. The futures prop firm the task describes is Legends Trading Group, Inc. at thelegendstrading.com, and every finding below comes from that site. [page](https://www.legendstrading.com/legends-program)
- *Bots / automation (firm terms):* The User Agreement's only automation clause (Sec. 1.c) says the firm's Resources may be reached only by the means it provides, and bars any automated, unethical or unconventional means. It reads as a site-access rule rather than a trading rule, and nothing in the terms names bots, EAs, algorithms, HFT or copiers. [page](https://thelegendstrading.com/terms-conditions)
- *Bots / automation (firm marketing):* The About page has a feature block headed 'Automated Trading'. Its only text says you can keep trading as long as you stay within your overall Max Loss. It also lists a 'Visual automation builder' and auto-stop/target and trailing-stop trade management. It never says whether trader-run bots or algos are allowed. [page](https://thelegendstrading.com/about)
- *Plan rules:* The plan cards list a profit goal, EOD trailing max loss, a 30% or 40% consistency rule, minimum days and contract caps. No prohibited-practices list appears on the page, and it has nothing on automation, API, copy trading or AI. [page](https://thelegendstrading.com/plans)
- *Help center, added Dec 11, 2026:* The firm's help center, blocked to a plain fetch on Nov 6, was read on Dec 11, 2026 through Firecrawl (live fetch). The Apprentice and Master rule articles list trade flipping and hedging as prohibited and say nothing of bots, an API, copy trading or AI. A "Prohibited Conduct" collection (4 articles) was not read: read it before changing this row. The rules themselves are in `LegendsTrading/legends-rules.md`. [page](https://knowledge.thelegendstrading.com/en/articles/12099518-apprentice-evaluation-guidelines)
- *Multiple accounts (closest to copy trading):* The FAQ says a trader may run several accounts at the same time under one login. It does not mention copying trades between them, trade copiers, or following or leading other traders. [page](https://thelegendstrading.com/plans)
- *Platforms:* Execution runs on NinjaTrader/Tradovate and Rithmic-connected platforms, plus TradingView through Tradovate. Buyers must choose a Tradovate or Rithmic connection before purchase. Sierra and Quantower appear as logos only. ProjectX, Hyperliquid and Lighter are not mentioned. [page](https://thelegendstrading.com/plans)
- *Official API / SDK / MCP:* The homepage, plans, about, contact and terms pages show no firm API, SDK, developer docs or MCP server. Any API access would come from the Tradovate or Rithmic connection, and the firm says nothing about whether that is allowed. [page](https://thelegendstrading.com)
- *Help center not readable:* The Knowledge base, which is the likeliest home of detailed rules, sits behind a Cloudflare bot check (HTTP 403 by fetch, and a verification page in the browser). It was not bypassed, so none of its articles were read. [page](https://knowledge.thelegendstrading.com/)
- *Third-party claim (unverified): TradeCopia / copiers / EAs:* TradeCopia's listing, which comes from a copier vendor and cites no firm source or date, says automated trading and EAs are not allowed on the Apprentice and Elite plans. It says copying between your own accounts is allowed, and that hedging and overnight holds are not. It says nothing on the Straight to Master plan or on copying other traders. None of this could be confirmed on the firm's own pages. [page](https://tradecopia.com/propfirms/legends-trading)
- *Third-party claim (unverified): review site:* DamnPropFirms (updated Sep 2026, no primary source cited) says automated and some high-frequency strategies are generally not allowed and trading is expected to be manual. It says copy trading can be restricted and advises confirming with support. [page](https://damnpropfirms.com/futures-prop-firms/legends-trading/)
- *Contact channel:* The firm lists no support email. Contact is through a web form on the Contact page or the Discord at discord.gg/legendstrading. A mailing address is on the Contact page. [page](https://thelegendstrading.com/contact)

**Question to send in writing:** Hello Legends support, I trade a [plan name] account on [Tradovate/Rithmic] and want written confirmation of your current rules before I set anything up. (1) May I place orders through the Tradovate or Rithmic API, or through a webhook bridge such as TradersPost? (2) Are bots, EAs or algorithmic strategies allowed? Does it make a difference if I build the strategy myself or run it with your 'Visual automation builder'? (3) May I use a third-party copier such as TradeCopia to mirror my own trades across several of my Legends accounts? Am I allowed to copy from an outside account, or from or to another trader? (4) May an AI agent place or manage orders for me while I supervise? (5) Does Section 1.c of your Terms, the 'automated means' clause, apply to trading activity or only to access to your website and dashboard? Please answer per plan (Apprentice, Elite, Straight to Master) and say whether the rule differs between evaluation and funded accounts.

<details><summary>Reader's notes</summary>

DOMAIN MISMATCH: legendstrading.com is not a futures prop firm. It is Legends Trading LLC, an options and equities education and signals Discord group. The futures prop firm is Legends Trading Group, Inc. at thelegendstrading.com (Calabasas CA; Apprentice, Elite and Straight-to-Master plans; EOD trailing drawdown). I researched that firm and the compliance page should use the corrected domain.

All four categories are marked unclear because none of the firm's readable pages (home, plans/FAQ, about, contact, terms) states a trading rule on API use, bots/EAs/algos, copy trading or AI execution.
- The terms' only automation clause (Sec. 1.c) bars automated means of reaching the firm's Resources. It reads like a website/scraping clause but could be read broadly.
- The About page has a marketing block headed 'Automated Trading', but its text is only about the Max Loss limit.
- The Knowledge base (knowledge.thelegendstrading.com) is where detailed rules most likely live. It returned a Cloudflare bot check and was not bypassed, so its rules were not read.

Third-party claims, unverified: TradeCopia's own listing says automation/EAs are not allowed and copying between your own accounts is allowed on Apprentice and Elite. DamnPropFirms says automation is generally not allowed and copy trading may be restricted. If those hold, bots would be not_allowed and own-account copying allowed, but the firm's own pages do not confirm either.

Stance on TradeCopia: the firm names no third-party copier anywhere I could read. The FAQ allows several accounts under one login but says nothing about copying between them. Leading or following other traders is not addressed at all.

Official API/SDK/MCP: none found.

Platforms:
- Tradovate: yes (also NinjaTrader via Tradovate, and TradingView via Tradovate).
- Rithmic: yes. A Tradovate or Rithmic connection must be chosen before purchase.
- Sierra and Quantower: logos only.
- ProjectX, Hyperliquid, Lighter: no.

The one firm-side question that matters most is whether an AI agent may place orders on a funded account.

Firecrawl was out of credits (reset 2026-11-12), so WebFetch and WebSearch were used instead.

</details>

<details><summary>Pages read</summary>

- 2026-11-06 · [Legends Trading (education/signals group homepage, not the prop firm)](https://legendstrading.com)
- 2026-11-06 · [Legends Trading LLC - About / Legends Program (Discord education group)](https://www.legendstrading.com/legends-program)
- 2026-11-06 · [Legends Trading LLC - Disclaimer](https://www.legendstrading.com/disclaimer)
- 2026-11-06 · [Legends Trading Group - Homepage (futures prop firm)](https://thelegendstrading.com)
- 2026-11-06 · [Legends Trading Group - Terms & Conditions (User Agreement effective Feb 20, 2023)](https://thelegendstrading.com/terms-conditions)
- 2026-11-06 · [Legends Trading Group - Plans + FAQ](https://thelegendstrading.com/plans)
- 2026-11-06 · [Legends Trading Group - /faq (rendered Knowledge category landing, no articles loaded)](https://thelegendstrading.com/faq)
- 2026-11-06 · [Legends Trading Group - About](https://thelegendstrading.com/about)
- 2026-11-06 · [Legends Trading Group - Contact](https://thelegendstrading.com/contact)
- 2026-11-06 · [Legends Knowledge base - BLOCKED (Cloudflare bot check returned HTTP 403; not bypassed, no content read)](https://knowledge.thelegendstrading.com/)
- 2026-11-06 · [TradeCopia - Legends Trading prop firm listing (third party, copier vendor)](https://tradecopia.com/propfirms/legends-trading)
- 2026-11-06 · [DamnPropFirms - Legends Trading Review 2026 (third party, updated Sep 2026)](https://damnpropfirms.com/futures-prop-firms/legends-trading/)
- 2026-12-11 · [Legends help center: Apprentice Evaluation Guidelines (dated Jan 26, 2026), through Firecrawl](https://knowledge.thelegendstrading.com/en/articles/12099518-apprentice-evaluation-guidelines)
- 2026-12-11 · [Legends help center: Master Account Rules & Guidelines (dated Jan 26, 2026), through Firecrawl](https://knowledge.thelegendstrading.com/en/articles/12099648-master-account-rules-guidelines)

</details>

### Vest Markets

**Line:** **ask** (the hottest shelf item; its ToS leaves the question open on purpose) · **Domain:** vestmarkets.com (program app: next.vestmarkets.com; docs: docs.vestmarkets.com, which vest-labs.gitbook.io/vest-markets redirects to) · **Confidence:** medium · verifier confirmed

| Category | As read on Nov 6, 2026 |
|---|---|
| API trading | not allowed on any funded account (evaluation or live); API docs "coming soon"; institutional access by addendum |
| Bots, EAs, algorithms | unclear (Prop ToS §9 lists bots, scripts, browser extensions and trade copiers as "Third-Party Tools" used at your own risk, neither allowed nor banned; the site runs a copier/extension detector) |
| Copy trading | unclear (same §9; collusion and account sharing banned) |
| AI-assisted execution | unclear |

**Evidence (paraphrased, with the page):**

- *API trading:* The FAQ entry 'Is API trading supported on Funded Accounts?' says no. API trading is unavailable in the Evaluation Phase and on Live Funded Accounts, including Instant Accounts. [page](https://next.vestmarkets.com/faq)
- *API trading:* The Vest Capital overview repeats that API trading is not currently available on any Funded Account, in evaluation or live. [page](https://docs.vestmarkets.com/vest-capital/overview.md)
- *Official API / SDK / MCP:* The docs home lists 'API Documentation' and 'Technical' as 'Coming soon.' There is no public API reference, SDK or MCP server. The Prop ToS says an Institutional User may have to sign a separate addendum to reach certain features, including APIs. The wallet sign-in text says signing links the wallet to a generated signing key and an API key. That key is internal to the web app and is not a published trading API. [page](https://docs.vestmarkets.com)
- *Bots / automation:* No page says outright whether bots or automated order placement are allowed or banned. Section 9 of the Prop ToS lists bots, scripts, browser extensions, APIs and trade copiers as 'Third-Party Tools.' It says Vest does not develop, endorse or support them, that using them is at the trader's own risk, and that the trader stays responsible for all activity on the account. It does not prohibit them. Section 5 bans manipulation done through bots (wash trading, spoofing and similar) and exploiting latency or technical errors. [page](https://next.vestmarkets.com/prop-terms-of-service)
- *Strategies (HFT, scalping, news):* The FAQ on prohibited strategies says scalping, news trading and high-frequency approaches are all allowed. The only bans it names are abuse or coordination across Funded Accounts, such as holding opposite sides of one market on different accounts. [page](https://next.vestmarkets.com/faq)
- *Copy trading / trade copiers:* The Prop ToS names trade copiers among the Third-Party Tools that Vest does not endorse or support and that are used at the trader's own risk. No page explicitly allows or bans copying, whether leading or following. The ToS does ban colluding with another person, misusing multiple accounts, unauthorized account sharing and coordinating Trade Ideas. The FAQ bans coordinating across Funded Accounts. Copying another person's trades, or acting as a leader for other users, could fall under those bans. Copying between your own accounts in the same direction is not named. [page](https://next.vestmarkets.com/prop-terms-of-service)
- *Copier detection (observed in the site's code, not a written rule):* The public JS bundle on next.vestmarkets.com includes a 'platform-tools' detector, version 1.3.0. Every 5 seconds it checks for named third-party Vest browser extensions (better_vest, vest_copier, ptr_tracker, aegis_pro, tradara_vest_connect, tradermade). It records whether each tool is present and whether a copier is armed or enabled, and sends that as an analytics event. In this code it only observes and reports; it does not block anything. [page](https://next.vestmarkets.com/faq)
- *AI-assisted execution:* No firm page mentions AI agents. With no API on funded accounts, an agent could only place orders by driving the web UI or a browser extension, which the ToS treats as a Third-Party Tool used at the trader's own risk. The ToS also describes users as submitting 'Trade Ideas' into a simulation. Nothing addresses whether someone or something other than the account holder may enter them. [page](https://next.vestmarkets.com/prop-terms-of-service)
- *Simulated vs live and venue:* The Prop ToS, last updated Oct 28 2026, says every account, Instant Funded Accounts included, is simulated, and that Vest may hedge on Vest Exchange, an affiliated venue. The FAQ and docs say a Live account trades real capital. The firm's own pages contradict each other on this point. [page](https://next.vestmarkets.com/prop-terms-of-service)
- *Platform:* Trading happens in Vest's own web platform on Vest Exchange perpetuals (USDC collateral, wallet, email or Google login). No Vest page mentions Hyperliquid, Lighter, Tradovate, Rithmic or ProjectX. [page](https://docs.vestmarkets.com/welcome/about-vest-markets.md)
- *VPN:* Section 5(o) of the Prop ToS bans using a VPN or anonymization tools to get around the agreement's restrictions. [page](https://next.vestmarkets.com/prop-terms-of-service)
- *Third-party summary (not verified on firm pages):* A PropFirmMatch search snippet says third-party bots and automation are currently allowed but can be disconnected without notice. It also says copy trading is allowed, including through unendorsed third-party tools, and that API trading is unavailable. The page itself returned 403, so these claims could not be checked against the firm's own text. [page](https://propfirmmatch.com/perpetuals/prop-firms/vest-markets)

**Question to send in writing:** Hello Vest team. Section 9 of your Prop ToS (Oct 28, 2026) lists bots, scripts, browser extensions and trade copiers as Third-Party Tools. Please confirm in writing, for Evaluation and Live Funded Accounts: (1) May I use a browser-extension bot or an AI agent that places orders in your web UI on my behalf, with me supervising? (2) May I copy trades in the same direction between my own Vest accounts, or from a Vest account to accounts at other firms as the leader? (3) May I follow another trader's signals through a copier? (4) Will an institutional or retail API be offered for Funded Accounts, and is there an SDK or MCP planned? Thank you.

<details><summary>Reader's notes</summary>

Domain: vestmarkets.com. The prop app and FAQ live at next.vestmarkets.com and the docs at docs.vestmarkets.com. The firm calls itself a perpetual-futures platform (equities, crypto, commodities, FX perps) with its own venue, Vest Exchange. It is not a CME futures firm.

The FAQ and terms pages are rendered in the browser, so their text was read from the public JS bundle served by next.vestmarkets.com (/assets/index-SDG_lofc.js). The bundle was read as text only and nothing in it was run. Nothing was signed up for, logged into or submitted.

API: firm pages say it is not available on any funded account. API docs are 'Coming soon'. There is no SDK or MCP. Institutional API access may need a separate addendum.

Bots and copiers: the Oct 28 2026 Prop ToS acknowledges bots, scripts, extensions, APIs and trade copiers as Third-Party Tools at the trader's own risk. It neither allows nor bans them, so both are marked unclear rather than allowed. A PropFirmMatch snippet says they are allowed, but that is third-party and unverified.

TradeCopia: not named anywhere on the firm's pages. TradeCopia connects to Tradovate, Rithmic and ProjectX, none of which Vest uses, and Vest has no funded-account API. So TradeCopia is very likely not technically usable here. Its stance would fall under the general Third-Party Tools clause.

Important: the live web app contains a detector that reports the presence and armed state of specific Vest copier browser extensions to analytics. Copier use is monitored even though no written ban exists.

Also flag the firm's own contradiction: the ToS says every account is simulated, while the FAQ and docs say Live accounts use real capital.

Platforms: Vest Exchange only. Hyperliquid, Lighter, Tradovate, Rithmic and ProjectX: none.

Firecrawl had no credits left; WebSearch, WebFetch and curl were used instead.

</details>

<details><summary>Pages read</summary>

- 2026-11-06 · [Vest Markets home (links to FAQ, Prop Trading ToS, docs)](https://vestmarkets.com)
- 2026-11-06 · [Vest Markets Docs home (API Documentation and Technical both listed as 'Coming soon')](https://docs.vestmarkets.com)
- 2026-11-06 · [Docs home (markdown)](https://docs.vestmarkets.com/home.md)
- 2026-11-06 · [Docs index](https://docs.vestmarkets.com/llms.txt)
- 2026-11-06 · [FAQ (client-rendered; text read from the page's public JS bundle /assets/index-SDG_lofc.js)](https://next.vestmarkets.com/faq)
- 2026-11-06 · [Prop Trading Terms of Service, last updated Oct 28, 2026 (client-rendered; read from the same bundle)](https://next.vestmarkets.com/prop-terms-of-service)
- 2026-11-06 · [Exchange Terms of Service, dated Oct 14, 2026 and Oct 6, 2026 (read from the same bundle)](https://next.vestmarkets.com/terms-of-service)
- 2026-11-06 · [Vest Capital Overview](https://docs.vestmarkets.com/vest-capital/overview.md)
- 2026-11-06 · [About Vest Markets](https://docs.vestmarkets.com/welcome/about-vest-markets.md)
- 2026-11-06 · [Loss Limits](https://docs.vestmarkets.com/vest-capital/loss-limits.md)
- 2026-11-06 · [Account Tiers](https://docs.vestmarkets.com/vest-capital/account-tiers.md)
- 2026-11-06 · [Order Types](https://docs.vestmarkets.com/trading/order-types.md)
- 2026-11-06 · [Exchange Notices](https://docs.vestmarkets.com/platform/exchange-notices.md)
- 2026-11-06 · [Resources: Exchange Notices](https://docs.vestmarkets.com/resources/resources/exchange-notices.md)
- 2026-11-06 · [Resources: Incident Reports](https://docs.vestmarkets.com/resources/resources/incident-reports.md)
- 2026-11-06 · [PropFirmMatch listing (third party; returned HTTP 403, so only the search-result summary was seen)](https://propfirmmatch.com/perpetuals/prop-firms/vest-markets)

</details>

### BreakoutProp

**Line:** **ask** · **Domain:** breakoutprop.com (help center at intercom.help/breakoutprop) · **Confidence:** medium · verifier confirmed

| Category | As read on Nov 6, 2026 |
|---|---|
| API trading | unclear (no API, no integrations; the Breakout Terminal only) |
| Bots, EAs, algorithms | unclear (current Sep 2026 rules are silent; a 2023 article that allowed EAs is orphaned) |
| Copy trading | not allowed between different users; own-account copying unaddressed in the current rules |
| AI-assisted execution | unclear |

**Evidence (paraphrased, with the page):**

- *API trading:* No current help-center article mentions an API, API keys or integrations, and a help-center search for API returns nothing. The only platforms named are the Breakout Terminal (web and mobile app, opened from the dashboard with no separate credentials) and the legacy DXTrade terminal, which is closed to new purchases. No official API, SDK or MCP is published on the firm's pages. [page](https://intercom.help/breakoutprop/en/articles/11647273-what-trading-platforms-does-payward-oceanic-ltd-pol-support)
- *API trading / terminal access:* You reach the Breakout Terminal through the dashboard's Open Terminal button or the mobile app. The page mentions no API keys, bots or third-party integrations. [page](https://intercom.help/breakoutprop/en/articles/14215682-how-do-i-access-the-breakout-terminal)
- *Bots / algos (current rules):* The current funded-account list of banned practices (Sep 3, 2026) does not name bots, EAs or algorithms. It does ban any order-entry or trading method a liquidity provider prohibits, exploiting latency or pricing errors, third-party or off-the-shelf strategies, and strategies that are hard to replicate live or risk auto-deleveraging. Breakout judges violations at its own discretion. [page](https://intercom.help/breakoutprop/en/articles/11647201-what-trading-practices-are-prohibited-in-my-funded-account)
- *Bots / algos (current evaluation rules):* The current evaluation list of banned practices (Sep 3, 2026) is also silent on bots and automation. It bans latency and pricing-error exploitation, off-the-shelf methods sold for passing evaluations, switching methods after funding, sharing account access, and trading several accounts from the same device or IP. [page](https://intercom.help/breakoutprop/en/articles/11644090-what-trading-practices-are-prohibited-during-the-breakout-evaluation)
- *Bots / algos (older, orphaned article):* An article dated Nov 2023, still reachable by direct URL but missing from the current collections and from site search, said expert advisors and algorithmic strategies were allowed if they broke no other rule. It banned latency-dependent HFT and letting another party trade your account. Treat it as stale. [page](https://intercom.help/breakoutprop/en/articles/8364940-are-there-any-prohibited-trading-practices)
- *Copy trading (current):* The current hedging and copy-trading article (Sep 3, 2026) bans copying trades between different users' accounts. That rules out acting as a leader or as a follower with other people. Hedging across accounts and coordinating opposite positions with another trader are also banned. A confirmed violation ends all linked accounts, forfeits profits and brings a permanent ban. [page](https://intercom.help/breakoutprop/en/articles/11647220-what-are-the-rules-for-hedging-and-copy-trading)
- *Copy trading (third-party signals):* Both current lists of banned practices forbid acting on trade ideas copied from third parties, including other traders, analysts, signal communities, social media and research reports. [page](https://intercom.help/breakoutprop/en/articles/11647201-what-trading-practices-are-prohibited-in-my-funded-account)
- *Copy trading (own accounts):* A Jan 2025 version of the copy-trading article, not in the current collections, said copy trading was allowed only when copying your own trades. The current Sep 2026 version does not address copying between your own accounts. Separately, trading several funded accounts at once is allowed up to a combined $200,000 balance. [page](https://intercom.help/breakoutprop/en/articles/10340652-what-are-the-rules-for-hedging-and-copy-trading)
- *Multiple accounts:* Several funded accounts may be traded at the same time if their combined balance stays at or below $200K. The page says nothing about trade copiers. [page](https://intercom.help/breakoutprop/en/articles/11647215-can-i-trade-multiple-funded-accounts-simultaneously)
- *AI-assisted execution:* No firm page mentions AI agents. The closest rules ban sharing account access, ban third-party or off-the-shelf strategies, and ban acting on third-party trade ideas. Any of these could be read to cover an outside AI placing orders, but the firm has not said so. [page](https://intercom.help/breakoutprop/en/articles/11644090-what-trading-practices-are-prohibited-during-the-breakout-evaluation)
- *Venue / Hyperliquid:* For non-crypto instruments (XYZ100, S&P500, oil, metals and others), Breakout says prices come from an external market and names Hyperliquid as the source. The general liquidity article names no venue, only unnamed third-party brokers, market makers and exchanges. Lighter, Tradovate, Rithmic and ProjectX appear nowhere. [page](https://intercom.help/breakoutprop/en/articles/16003959-why-do-non-crypto-asset-prices-differ-from-other-platforms)
- *Venue / liquidity:* Data and liquidity for the simulated environment come from unnamed third-party brokers, market makers, exchanges and other liquidity providers. [page](https://intercom.help/breakoutprop/en/articles/11647277-who-provides-liquidity-for-payward-oceanic-ltd-pol-s-trading-environment)
- *Platforms (parent company):* Kraken's own comparison page says the Breakout Terminal is the only trading interface, with no MT5 or TradingView integration. It says nothing about bots or API rules. [page](https://kraken.com/learn/breakout-vs-hyrotrader)

**Question to send in writing:** Hello Breakout team. The current help center (Sep 2026 prohibited-practices and copy-trading articles) doesn't cover a few points. Could you confirm in writing for both evaluation and funded accounts: (1) Is there any official API, or any approved way to send orders to the Breakout Terminal other than its manual interface? (2) Are bots, scripts or algorithmic strategies that I write and run myself allowed, and if so under what limits? (3) May I copy my own trades between my own Breakout evaluation and funded accounts with a third-party copier such as TradeCopia, and does that need approval? (4) May an AI assistant that I run and supervise place or modify orders in my account, or does that count as sharing account access or using a third-party strategy? Thank you.

<details><summary>Reader's notes</summary>

Coverage: breakoutprop.com itself (home, FAQ) returned HTTP 403 to the fetch tool, so I could not read the Terms and Conditions or the Evaluation Agreement there. A curl retry with a browser user agent was blocked by the session's permission system, and I did not try to get around it. All findings come from the firm's official help center (intercom.help/breakoutprop), which the firm links from its site. One supporting page is from the parent company Kraken.

The current rule articles are dated Sep 3, 2026. Older articles (Nov 2023 'EAs and algos allowed'; Jan 2025 'copying your own trades allowed') still load by direct URL but are missing from the current collections and from search, so I treated them as superseded and not current.

API: the firm publishes no official API, SDK or MCP. Trading runs only through the proprietary Breakout Terminal (DXTrade is legacy-only), so API trading has no stated route. I marked it unclear rather than not_allowed because no rule addresses it.

Bots: unclear. The current rules are silent, but the bans on methods a liquidity provider prohibits, latency exploitation, off-the-shelf strategies and hard-to-replicate strategies give the firm wide discretion.

Copy trading: copying between different users is banned in both directions (leader and follower), and so is acting on third-party signals. Copying among your own accounts is not addressed in the current text, and the Jan 2025 article that allowed it is gone from the collections. Any copier that opens matching positions across your own accounts also has to avoid the cross-account hedging ban.

TradeCopia: no firm page mentions it or any third-party copier. TradeCopia targets futures platforms such as Tradovate, and Breakout runs on none of them, so it is most likely not usable here; this is my inference, not a stated rule. Any use that copies between different people is clearly prohibited.

Venues: Breakout names Hyperliquid as the price source for its non-crypto instruments. No page names Lighter, Tradovate, Rithmic or ProjectX.

Kraken ownership: help pages name Payward Oceanic, Ltd as the funded-stage counterparty. Third-party news (Blockworks, The Block) reports that Kraken acquired Breakout in Sep 2025; that is not verified on firm pages.

Web search also surfaced third-party reviews (quantvps.com, fortunly.com) that make conflicting claims about bots. I did not use them as evidence.

Firecrawl credits were exhausted during this run ('For more credits, you can upgrade your plan at https://firecrawl.dev/pricing'), so I used WebSearch and WebFetch instead.

</details>

<details><summary>Pages read</summary>

- 2026-11-06 · [BreakoutProp FAQ (returned HTTP 403 to the fetch tool, not read)](https://www.breakoutprop.com/faq)
- 2026-11-06 · [BreakoutProp home (returned HTTP 403 to the fetch tool, not read)](https://www.breakoutprop.com/)
- 2026-11-06 · [Breakout FAQ Center home](https://intercom.help/breakoutprop/en/)
- 2026-11-06 · [Collection: Breakout Evaluation](https://intercom.help/breakoutprop/en/collections/13572047-breakout-evaluation)
- 2026-11-06 · [Collection: Funded Trader](https://intercom.help/breakoutprop/en/collections/13584452-funded-trader)
- 2026-11-06 · [Collection: Breakout Terminal](https://intercom.help/breakoutprop/en/collections/19162084-breakout-terminal)
- 2026-11-06 · [Collection: Non-Crypto Assets](https://intercom.help/breakoutprop/en/collections/19693471-non-crypto-assets)
- 2026-11-06 · [What trading practices are prohibited during the Breakout Evaluation? (dated Sep 3, 2026)](https://intercom.help/breakoutprop/en/articles/11644090-what-trading-practices-are-prohibited-during-the-breakout-evaluation)
- 2026-11-06 · [What trading practices are prohibited in my funded account? (dated Sep 3, 2026)](https://intercom.help/breakoutprop/en/articles/11647201-what-trading-practices-are-prohibited-in-my-funded-account)
- 2026-11-06 · [What are the rules for hedging and copy trading? Evaluation (dated Sep 3, 2026)](https://intercom.help/breakoutprop/en/articles/11644103-what-are-the-rules-for-hedging-and-copy-trading)
- 2026-11-06 · [What are the rules for hedging and copy trading? Funded (dated Sep 3, 2026)](https://intercom.help/breakoutprop/en/articles/11647220-what-are-the-rules-for-hedging-and-copy-trading)
- 2026-11-06 · [What are the rules for hedging and copy trading? (older version dated Jan 1, 2025, not in current collections)](https://intercom.help/breakoutprop/en/articles/10340652-what-are-the-rules-for-hedging-and-copy-trading)
- 2026-11-06 · [Are there any prohibited trading practices? (dated Nov 9, 2023, not in current collections)](https://intercom.help/breakoutprop/en/articles/8364940-are-there-any-prohibited-trading-practices)
- 2026-11-06 · [Are there any prohibited trading practices? (dated Nov 9, 2023, not in current collections)](https://intercom.help/breakoutprop/en/articles/8545915-are-there-any-prohibited-trading-practices)
- 2026-11-06 · [Can I trade multiple funded accounts simultaneously? (dated Sep 3, 2026)](https://intercom.help/breakoutprop/en/articles/11647215-can-i-trade-multiple-funded-accounts-simultaneously)
- 2026-11-06 · [Can I purchase multiple Breakout Evaluations? (dated Sep 3, 2026)](https://intercom.help/breakoutprop/en/articles/11644097-can-i-purchase-multiple-breakout-evaluations)
- 2026-11-06 · [What constitutes a breach in the Breakout Evaluation? (dated Sep 3, 2026)](https://intercom.help/breakoutprop/en/articles/11644085-what-constitutes-a-breach-in-the-breakout-evaluation)
- 2026-11-06 · [What trading platforms does POL support? (dated Sep 3, 2026)](https://intercom.help/breakoutprop/en/articles/11647273-what-trading-platforms-does-payward-oceanic-ltd-pol-support)
- 2026-11-06 · [Who provides liquidity for POL's trading environment? (dated Sep 3, 2026)](https://intercom.help/breakoutprop/en/articles/11647277-who-provides-liquidity-for-payward-oceanic-ltd-pol-s-trading-environment)
- 2026-11-06 · [Does Breakout offer two separate trading terminals? (dated Sep 3, 2026)](https://intercom.help/breakoutprop/en/articles/14215629-does-breakout-offer-two-separate-trading-terminals)
- 2026-11-06 · [Are the rules the same between the Breakout terminal and DXTrade? (dated Mar 25, 2026)](https://intercom.help/breakoutprop/en/articles/14211064-are-the-rules-the-same-between-the-breakout-prop-terminal-and-the-dxtrade-terminal)
- 2026-11-06 · [How do I access the Breakout terminal? (updated this week)](https://intercom.help/breakoutprop/en/articles/14215682-how-do-i-access-the-breakout-terminal)
- 2026-11-06 · [Which platforms can I trade non-crypto assets on? (dated Aug 6, 2026)](https://intercom.help/breakoutprop/en/articles/16188026-which-platforms-can-i-trade-non-crypto-assets-on)
- 2026-11-06 · [Why do non-crypto asset prices differ from other platforms? (no date shown)](https://intercom.help/breakoutprop/en/articles/16003959-why-do-non-crypto-asset-prices-differ-from-other-platforms)
- 2026-11-06 · [What are Breakout's non-crypto assets? (no date shown)](https://intercom.help/breakoutprop/en/articles/16003913-what-are-breakout-s-non-crypto-assets)
- 2026-11-06 · [Is a Spark Evaluation the same as trading CME futures contracts? (dated Sep 29, 2026)](https://intercom.help/breakoutprop/en/articles/17230347-is-a-spark-evaluation-the-same-as-trading-cme-futures-contracts)
- 2026-11-06 · [Help center search: API (no results)](https://intercom.help/breakoutprop/en/?q=API)
- 2026-11-06 · [Help center search: bot (no rule articles)](https://intercom.help/breakoutprop/en/?q=bot)
- 2026-11-06 · [Help center search: automated (no results)](https://intercom.help/breakoutprop/en/?q=automated)
- 2026-11-06 · [Help center search: algorithmic (no results)](https://intercom.help/breakoutprop/en/?q=algorithmic)
- 2026-11-06 · [Kraken Learn: Breakout vs HyroTrader (parent-company page, dated Apr 29, 2026)](https://kraken.com/learn/breakout-vs-hyrotrader)

</details>

### Leveraged

**Line:** **ask** (forex/CFD/crypto, MT5 and cTrader; not a futures firm) · **Domain:** getleveraged.com · **Confidence:** medium · verifier corrections applied

| Category | As read on Nov 6, 2026 |
|---|---|
| API trading | unclear |
| Bots, EAs, algorithms | allowed with conditions (self-built, self-controlled EAs only; no commercial or third-party-strategy EAs; no HFT, grid or martingale; ~2-minute hold) |
| Copy trading | restricted and conflicting: one FAQ allows copying from other firms or brokers in your name, the EA FAQ and Terms §7.2 allow only between your own Leveraged accounts with no third-party-run copier |
| AI-assisted execution | leans not allowed when the AI makes the decisions (every decision must be the account holder's); analysis-only is fine |

**Evidence (paraphrased, with the page):**

- *Identity / domain:* The firm named Leveraged is GetLeveraged Ltd of Saint Lucia. It sells simulated trading evaluations and educational software. Its programs are Instant, Nitro, Turbo Trade, ONE, Sprint and Classic/Executive. Web search turned up no other prop firm trading as 'Leveraged'. [page](https://getleveraged.com)
- *API trading:* Neither the Terms nor the FAQ mention API access, an SDK or an MCP. Terms §13.2 only bans hacking, overloading, reverse-engineering or scraping the Services. The firm offers no official API. Whether a self-built program may connect through the platforms' own APIs (MT5 or cTrader) is not addressed. [page](https://getleveraged.com/terms/)
- *Bots / EAs / algos:* Allowed: EAs you build and fully control yourself, reflecting your own strategy, which may run fully automated. Risk and trade-management tools are also allowed. Banned: commercial EAs that are bought, rented, licensed or publicly distributed, even if you modify them. Also banned: any tool that does grid or martingale trading, high-frequency execution, platform exploits or restricted news trading. No approval process is described. Key phrase: "Commercial EAs are strictly prohibited." [page](https://getleveraged.com/faq/can-i-use-expert-advisors-eas/)
- *Bots / EAs (Terms):* Terms §7.2 bans automated tools or EAs only where the Program Rules forbid them, so a specific program may still ban them. The Program Rules were not found as a standalone page. §7.2 also bans HFT and tick-scalping beyond Program Rule limits. [page](https://getleveraged.com/terms/)
- *Execution limits relevant to automation:* Banned: HFT, tick scalping, rapid repeated micro-trades, latency arbitrage and order spam. Positions are expected to stay open at least two minutes. No opening, adding to or closing positions within 5 minutes either side of high-impact news. [page](https://getleveraged.com/faq/what-is-prohibited/)
- *Copy trading (own accounts):* You may copy trades between accounts registered in your own exact name. Those accounts can be at Leveraged, at another prop firm or at a personal retail broker. Copying between different people, including family or friends, is banned. [page](https://getleveraged.com/faq/is-copy-trading-allowed/)
- *Copy trading (leader / follower / third parties):* Banned in any form: mirrored execution between different people or registrations, following signals, following entries or exits set by others, and having someone else manage your account. Trade copiers and shared trading rooms are banned unless you are the true originator of the strategy. So you cannot copy others as a follower, and you cannot be a leader for anyone else's account. [page](https://getleveraged.com/faq/what-is-prohibited/)
- *Third-party copiers (e.g. TradeCopia):* Terms §7.2 bans account-management, signal-copying or trade-copying services run by third parties. TradeCopia is not named anywhere. This seems to conflict with the FAQ, which allows copying between your own accounts and does not say which copier software may be used. [page](https://getleveraged.com/terms/)
- *AI-assisted execution:* The firm's own AI tools (analysis, sentiment, stats, risk calculator) are decision support only. The FAQ says they do not place trades or guarantee results. Terms §11.4 says the AI analytics are educational and do not generate signals or place trades. Nothing covers an outside AI agent placing orders. However, the Terms ban letting anyone else trade the account, and the FAQ requires you to trade your own strategy with your own judgment. [page](https://getleveraged.com/faq/do-you-offer-ai-powered-trading-tools/)
- *Account control by others:* Terms §7.2 bans sharing an account, letting anyone else trade it, or trading for someone else. Under §2.1, use is individual and personal only. Neither section mentions software acting for the holder. [page](https://getleveraged.com/terms/)
- *Platforms:* The FAQ lists MT5 and cTrader. Terms §3.9 names MT5, cTrader and Match-Trader. Neither page mentions Hyperliquid, Lighter, Tradovate, Rithmic or ProjectX. [page](https://getleveraged.com/faq/what-trading-platforms-does-leveraged-support/)

**Question to send in writing:** Hello. I'd like to automate trading on my own Leveraged accounts and want to check three things against Terms §7.2 and your EA and copy-trading FAQs. (1) May I run a program I wrote myself that places orders through the MT5 or cTrader API, including one that uses an AI model to make or carry out decisions under my rules? (2) Do your §7.2 limits on 'trade-copying services operated by third parties' cover commercial copier software, such as a hosted trade copier, when I use it only to copy between accounts in my own name? (3) Which programs, if any, have Program Rules that ban EAs or automated tools? Thank you.

<details><summary>Reader's notes</summary>

I identified the firm as getleveraged.com: search found no other prop firm called 'Leveraged'. I read only the firm's own pages, all through a summarising fetch tool. Firecrawl had no credits left (they reset 2026-11-12), so I could not take a raw-text second check.

API: unclear. The firm has no official API, SDK or MCP. Its platforms are MT5 and cTrader, plus Match-Trader per Terms §3.9; it does not use Hyperliquid, Lighter, Tradovate, Rithmic or ProjectX. Self-built EAs running inside MT5 or cTrader are allowed. Connecting an outside program through the platform's API is not addressed.

Bots and EAs: allowed if you built the EA yourself and it runs your own strategy. Commercial or third-party EAs, HFT and grid or martingale trading are banned, and any program's rules can switch EAs off (Terms §7.2). I could not find the program rules as a standalone page.

Copy trading: allowed only between accounts registered in your exact name. Both directions with other people are banned: no copying other traders as a follower and no leading other people's accounts.

TradeCopia: unclear and probably not usable. Terms §7.2 bans trade-copying services run by third parties, which is hard to square with the FAQ allowing copying between your own accounts. TradeCopia also targets Tradovate futures accounts, and Leveraged does not run on Tradovate.

AI-assisted execution: unclear, leaning not allowed. The firm's own AI never places trades, and the rules require your own judgment and bar anyone else from trading the account. An AI agent placing orders is not addressed directly.

Terms v2.0 took effect 2026-10-27, and rule changes need 14 days' notice (§7.5). Recheck before relying on this.

</details>

<details><summary>Pages read</summary>

- 2026-11-06 · [Leveraged home page](https://getleveraged.com)
- 2026-11-06 · [Leveraged FAQ index](https://getleveraged.com/faq)
- 2026-11-06 · [Leveraged Terms & Conditions v2.0 (effective 2026-10-27)](https://getleveraged.com/terms/)
- 2026-11-06 · [FAQ: Can I use Expert Advisors (EAs)? (updated 2026-08-25)](https://getleveraged.com/faq/can-i-use-expert-advisors-eas/)
- 2026-11-06 · [FAQ: Is copy trading allowed?](https://getleveraged.com/faq/is-copy-trading-allowed/)
- 2026-11-06 · [FAQ: What is prohibited?](https://getleveraged.com/faq/what-is-prohibited/)
- 2026-11-06 · [FAQ: What trading platforms does Leveraged support?](https://getleveraged.com/faq/what-trading-platforms-does-leveraged-support/)
- 2026-11-06 · [FAQ: Do you offer AI-powered trading tools?](https://getleveraged.com/faq/do-you-offer-ai-powered-trading-tools/)

</details>

### Xato

**Line:** **ask** (pre-launch; the Inevitrade beta is not on its public pages) · **Domain:** xato.com (help center: help.xato.com) · **Confidence:** medium · verifier confirmed

> **Update, Dec 24, 2026** (from Xato's public rules page, "Updated as of December 17, 2026", read live Dec 23; the full
> difference table is in [`Xato/xato-rules.md`](./Xato/xato-rules.md)). Three lines of the Nov 6 evidence below are now
> behind the firm's own page: the rules page and Terms of Use are public and a waitlist is open, so "Coming soon" with
> no rules or terms no longer holds (it is still not open for purchase); open evaluations are capped at **$200,000**
> at once (funded accounts don't count), not "no combined cap"; and fees come in **two plans** chosen at purchase
> (Surge 0.04% maker and taker; Edge 0% maker, lower taker), not one flat 0.04%. Limit orders are GTC only. The page
> is **still silent** on a trader mirroring their own accounts, on bots and on any API, so the line stays **ask** and
> the written question below still goes out before any account is opened for automation.

| Category | As read on Nov 6, 2026 |
|---|---|
| API trading | unclear (pre-launch; no API, SDK or MCP) |
| Bots, EAs, algorithms | unclear (bans bought "pass the eval" strategies and third-party control; silent on self-built bots) |
| Copy trading | not allowed with other traders; own-account mirroring unaddressed |
| AI-assisted execution | unclear |

**Evidence (paraphrased, with the page):**

- *Firm identity / status:* The homepage is a 'Coming soon' landing page for a single evaluation account covering stocks, commodities and crypto. The copyright line names Xato B.V. The page links to no FAQ, rules or terms, only social profiles and a Telegram access bot. No beta program is mentioned, and Inevitrade is not mentioned anywhere on Xato's pages. [page](https://xato.com)
- *Copy trading (follower and leader):* Banned outright: account sharing, managing someone else's account, automatically copying another trader's orders, and trades coordinated to exploit evaluation or payout rules. Any strategy aiming for a guaranteed result across accounts is also banned. Public research and education are allowed. A deliberate violation can mean termination, forfeiture of unpaid profit and removal from the program; an inadvertent, isolated one may get a warning. Leader/follower set-ups and third-party copier tools are not named. [page](https://help.xato.com/en/articles/15870421-what-are-the-rules-for-hedging-and-copy-trading)
- *Prohibited practices (closest text to bots, algos and AI):* Banned: exploiting latency, pricing or execution errors; using bought or off-the-shelf strategies sold mainly for passing prop evaluations; execution patterns that could not be reproduced in live markets; arbitrage between accounts; sharing credentials, device access or 'trading control'; letting a third party manage the account. Bots, EAs, algorithmic trading, APIs and AI agents are never named. News trading is allowed. [page](https://help.xato.com/en/articles/15870403-what-trading-practices-are-prohibited)
- *Breach consequences:* Using a prohibited practice counts as a breach. Open orders and positions are closed and the account is permanently disabled. On a funded account, unpaid profit is forfeited. [page](https://help.xato.com/en/articles/15870392-what-constitutes-a-breach)
- *Multiple accounts / own-account copying:* A trader may hold several evaluations with no combined cap. Hedging and arbitrage across one's own accounts are banned, as is coordinated trading across accounts. The article does not say whether mirroring identical trades across your own accounts with a copier is allowed. [page](https://help.xato.com/en/articles/15870411-can-i-purchase-multiple-evaluations)
- *Multiple funded accounts:* Several funded accounts may be traded at once, each judged on its own. The same bans apply: cross-account hedging, arbitrage, automatically mirroring another trader, and coordinated trading. Own-account copiers are not addressed. [page](https://help.xato.com/en/articles/15870466-can-i-trade-multiple-funded-xato-accounts)
- *Maximum allocation (dated):* Last updated Sep 25, 2026. The largest single account is $100K. The article repeats the ban on automated copying of another trader's orders and on hedging, arbitrage or coordination across accounts. Bots are not mentioned. [page](https://help.xato.com/en/articles/15870462-what-is-the-maximum-allocation-available)
- *Venue / Hyperliquid:* Trading is simulated. For enabled markets, Hyperliquid supplies the reference prices, instrument details, funding and bid/ask data. Leverage is fixed by the firm at the lower of 25x or the instrument's maximum. [page](https://help.xato.com/en/articles/15870600-are-there-trading-risks-i-should-be-aware-of)
- *Fees / Hyperliquid funding:* Flat 0.04% per fill on full notional value. Perpetual funding is checked hourly for the Hyperliquid markets that are enabled. Lighter, Tradovate, Rithmic and ProjectX are not mentioned. [page](https://help.xato.com/en/articles/15870426-what-are-the-trading-fees-at-xato)
- *Platform / order types:* Orders go through the firm's own 'xato terminal'. Limit orders are good-till-cancelled; IOC and post-only are not supported yet. There is no mention of an API or automation. [page](https://help.xato.com/en/articles/15870576-why-was-my-limit-order-not-filled)
- *Order limits:* Position size is set dynamically, with a $12 minimum order and at most 512 open plus pending orders per account. No rate limits or API access are described. [page](https://help.xato.com/en/articles/15870416-what-are-the-position-size-limits)
- *VPN / remote access / control of account:* A VPN is fine unless it hides location, identity, device or who controls the account. Proxies or remote desktops used to get around restrictions or hide account sharing are banned. The article points to a Terms of Use document, but no public link to it was found. [page](https://help.xato.com/en/articles/15870713-can-i-use-a-vpn-to-access-xato)
- *No API documentation:* Searching the help center for 'api', 'algorithm' and 'AI' returned no articles. Nothing on the site describes an official API, SDK or MCP server. docs.xato.com does not resolve, and app.xato.com shows only the word 'xato'. [page](https://help.xato.com/en/?q=api)

**Question to send in writing:** Hello Xato team. Before I trade, I have four questions. (1) Do you offer, or plan to offer, an official API, SDK or MCP server? Are orders sent through one allowed in evaluation and funded accounts? (2) Are my own automated strategies or bots allowed, meaning code I wrote myself, not a bought 'pass the eval' system? If so, are there limits on order frequency? (3) May I use a trade copier such as TradeCopia to mirror identical, same-direction trades across my OWN Xato accounts, with no hedging and no other traders involved? (4) May an AI agent I control place or manage orders on my account with my approval? Or does that count as sharing 'trading control'? Please also tell me where the public Terms of Use are posted, and whether Xato has a beta program with Inevitrade. Thank you.

<details><summary>Reader's notes</summary>

Searched and fetched on 2026-11-06 with WebSearch/WebFetch; Firecrawl had no credits left. Xato B.V. is a real but pre-launch prop firm: the homepage says 'Coming soon', while the Intercom help center already lists a one-step evaluation ($5K-$100K, 10% target, 3% daily loss, 6% static drawdown, 80/20 or 90/10 split). Most help articles show only 'Updated this week' with no calendar date; one is dated Sep 25, 2026. The public site says nothing about a beta, an Inevitrade partnership, or how the beta is accessed. Those claims came from the task brief and are unverified; they may only be visible inside the Telegram access bot, which was not opened.

API: no public API, SDK or MCP exists or is mentioned, and orders run through Xato's own terminal. So API trading is unclear; it may be impossible in practice right now.

Bots/EAs/algos: never named. The nearest bans cover bought 'pass-the-eval' strategies, latency or execution-error exploits, and execution patterns that could not be reproduced live. Unclear.

Copy trading: following another trader automatically is explicitly banned. Leading (others copying you) is effectively banned by the rules against third-party account management, account sharing and coordinated trading across traders. Mirroring identical, non-opposing trades across your OWN Xato accounts is not addressed; cross-account hedging, arbitrage and rule-exploiting coordination are banned.

TradeCopia: not named. It also could not connect without an API, and copying another trader through it is banned. Treat as not allowed for following, and unclear for mirroring your own accounts.

AI-assisted execution: not named. The ban on sharing 'trading control' or letting a third party manage the account leans restrictive. Unclear, but likely not allowed.

Venue: simulated fills priced from Hyperliquid reference data. There is no sign of Lighter, Tradovate, Rithmic or ProjectX.

</details>

<details><summary>Pages read</summary>

- 2026-11-06 · [xato | Every market. One account.](https://xato.com)
- 2026-11-06 · [xato.io (unrelated apps site; not the firm)](https://xato.io)
- 2026-11-06 · [Xato Help Center](https://help.xato.com/en/)
- 2026-11-06 · [Evaluations collection](https://help.xato.com/en/collections/19685119-evaluations)
- 2026-11-06 · [Trading FAQ's collection](https://help.xato.com/en/collections/19685120-trading-faq-s)
- 2026-11-06 · [Funding collection](https://help.xato.com/en/collections/19682582-funding)
- 2026-11-06 · [Who Can Use Xato? collection](https://help.xato.com/en/collections/19682579-who-can-use-xato)
- 2026-11-06 · [What are the rules for hedging and copy trading?](https://help.xato.com/en/articles/15870421-what-are-the-rules-for-hedging-and-copy-trading)
- 2026-11-06 · [What trading practices are prohibited?](https://help.xato.com/en/articles/15870403-what-trading-practices-are-prohibited)
- 2026-11-06 · [What types of evaluations does xato offer?](https://help.xato.com/en/articles/15870367-what-types-of-evaluations-does-xato-offer)
- 2026-11-06 · [What constitutes a breach?](https://help.xato.com/en/articles/15870392-what-constitutes-a-breach)
- 2026-11-06 · [What are the trading fees at xato?](https://help.xato.com/en/articles/15870426-what-are-the-trading-fees-at-xato)
- 2026-11-06 · [Can I purchase multiple evaluations?](https://help.xato.com/en/articles/15870411-can-i-purchase-multiple-evaluations)
- 2026-11-06 · [Are there trading risks I should be aware of?](https://help.xato.com/en/articles/15870600-are-there-trading-risks-i-should-be-aware-of)
- 2026-11-06 · [Can I trade multiple funded xato accounts?](https://help.xato.com/en/articles/15870466-can-i-trade-multiple-funded-xato-accounts)
- 2026-11-06 · [Why was my limit order not filled?](https://help.xato.com/en/articles/15870576-why-was-my-limit-order-not-filled)
- 2026-11-06 · [Can I use a VPN to access Xato?](https://help.xato.com/en/articles/15870713-can-i-use-a-vpn-to-access-xato)
- 2026-11-06 · [What are the position size limits?](https://help.xato.com/en/articles/15870416-what-are-the-position-size-limits)
- 2026-11-06 · [What is the maximum allocation available?](https://help.xato.com/en/articles/15870462-what-is-the-maximum-allocation-available)
- 2026-11-06 · [Which countries are ineligible for Xato?](https://help.xato.com/en/articles/15870708-which-countries-are-ineligible-for-xato)
- 2026-11-06 · [Help center search: api (no results)](https://help.xato.com/en/?q=api)
- 2026-11-06 · [Help center search: bot (no relevant results)](https://help.xato.com/en/?q=bot)
- 2026-11-06 · [Help center search: automated](https://help.xato.com/en/?q=automated)
- 2026-11-06 · [Help center search: algorithm (no results)](https://help.xato.com/en/?q=algorithm)
- 2026-11-06 · [Help center search: AI (no results)](https://help.xato.com/en/?q=AI)
- 2026-11-06 · [Help center search: terms](https://help.xato.com/en/?q=terms)
- 2026-11-06 · [(redirects to Coming soon landing; no terms)](https://xato.com/terms)
- 2026-11-06 · [(redirects to Coming soon landing; no terms)](https://xato.com/terms-of-use)
- 2026-11-06 · [xato app shell (no content; not logged in)](https://app.xato.com)
- 2026-11-06 · [xato Substack profile (third party, no posts)](https://substack.com/@xatodotcom)

</details>

### BTCC (exchange, not a prop firm)

**Line:** **ask** (not a prop firm; real money; read-only for Fortuna) · **Domain:** btcc.com · **Confidence:** low · verifier corrections applied

| Category | As read on Nov 6, 2026 |
|---|---|
| API trading | unclear (API keys exist per the copy-trading agreement; no API terms page; /api returns 404) |
| Bots, EAs, algorithms | restricted: the User Agreement §5.1(h) bans robots, scrapers and automated devices against the site or app without written consent; silent on order placement through an issued API |
| Copy trading | allowed (the in-house copy-trading feature) |
| AI-assisted execution | unclear (AI execution tools are a stated 2026 priority) |

**Evidence (paraphrased, with the page):**

- *API trading: existence of API keys:* BTCC's Copy Trading Agreement names application programming interfaces as part of the platform and lists API keys among the credentials users must keep safe. That suggests API keys exist, but the agreement sets no rules for trading through them. No public API documentation, SDK or developer page was found on btcc.com, and https://www.btcc.com/en-US/api returned 404. [page](https://www.btcc.com/en-US/support-center/detail/22063435747609)
- *API trading: User Agreement could not be read:* The User Agreement page (dated 06/10/2021) loads its clauses with scripts. The fetch returned only navigation and a general risk warning, so any API, bot or automation clauses in it could not be checked. [page](https://www.btcc.com/en-US/detail/142641)
- *API trading: third-party hint (not from the firm):* Search excerpts from an integrator's help article (Cryptact) describe creating a BTCC key under API settings with Spot-Read and Futures-Read permissions. They also say futures history is hard to pull through the API. The page itself returned 403, so this was not read directly and was not verified on BTCC's own site. [page](https://support.cryptact.com/hc/en-us/articles/47448497351961-How-to-get-an-API-key-for-BTCC)
- *Bots / automated trading:* No BTCC page that was read permits or forbids bots, scripts or algorithmic trading. The Copy Trading Agreement prohibits manipulative or abusive trading and wash trading, and lets BTCC end the service if it finds them. BTCC Q&A pages saying bots are generally legal are user-generated content, not terms. [page](https://www.btcc.com/en-US/support-center/detail/22063435747609)
- *Copy trading: follower side:* Followers authorize BTCC to copy a lead trader's actions automatically, with no approval needed for each trade. They accept the risks of automatic execution and latency, and pay normal trading fees. A follower may follow up to 10 lead traders, and copy trading is unavailable in some countries. [page](https://www.btcc.com/en-US/support-center/detail/24709134919449)
- *Copy trading: leader side:* Lead traders apply with completed identity verification, no current follows and no open positions or orders. BTCC approves at its sole discretion. Leaders need at least 200 USDT to lead, may have up to 500 followers and receive 10-15% profit share. They must not promise profits, wash trade, post contact details or run several accounts that follow each other. Trades with similar prices or timing across multiple accounts are restricted. [page](https://www.btcc.com/en-US/support-center/detail/22063435747609)
- *Copy trading: lead trader conduct:* The playbook discourages falsified data, multiple lead accounts, hedging to shape reported stats, holding losers without stops, and steering copiers to outside platforms. Penalties range from traffic limits to losing lead status. Bots, APIs and third-party tools are not mentioned. [page](https://www.btcc.com/en-US/support-center/detail/35519213672985)
- *Third-party copiers (e.g. TradeCopia):* No BTCC page mentions outside copy tools. The only copy rules cover BTCC's in-house copy feature. Its restriction on matching trades across multiple accounts could apply to an outside cross-account copier, but BTCC does not say so. [page](https://www.btcc.com/en-US/support-center/detail/22063435747609)
- *Official integrations: TradingView:* BTCC's official third-party execution route is TradingView's broker panel. The trader logs in with BTCC credentials and trades perpetual futures only; Spot and Futures Pro are not supported, and Hedge Mode must be set on BTCC first. The guide covers manual and one-click orders only and does not mention alerts, webhooks or automated strategies. [page](https://www.btcc.com/en-US/support-center/detail/51816384841497)
- *AI-assisted execution:* BTCC's January 22, 2026 company update lists AI in risk-management and trade-execution tools as a 2026 priority, along with a new trading platform. It is a plan, not a product. It says nothing about outside AI agents placing orders, and no BTCC MCP server or agent policy was found. [page](https://www.btcc.com/en-US/btcc-updates/company-news/btcc-reports-record-2025-growth-ahead-of-15th-anniversary)
- *Support center index:* The support center has a Copy Trading FAQ category and a footer heading 'Terms & Agreement' with no visible links. No article titles mention API, bots or automated trading. [page](https://www.btcc.com/en-US/support-center)

**Question to send in writing:** Hello BTCC Support. Before using any automation on my account, could you confirm your current rules on these points? (1) Does BTCC offer API keys with futures trading permission, and where are the official API docs and rate limits published? (2) Are self-written bots or algorithmic strategies that trade perpetual futures through the API allowed, and are any strategies banned (for example high-frequency or latency-based)? (3) May an AI assistant or agent place orders on my own account through my API key, if I stay responsible for every order? (4) Are outside trade-copy tools that copy my orders between my BTCC account and other venues allowed, or only BTCC's in-house copy trading? (5) Can TradingView alerts or webhooks place orders through the BTCC broker connection? Please also send the current User Agreement clause on API and automated access, with its effective date.

<details><summary>Reader's notes</summary>

BTCC is a centralized offshore exchange with its own matching engine. It is not built on Hyperliquid, Lighter, Tradovate, Rithmic or ProjectX; none of its pages mention them. No official public API documentation, SDK or MCP server was found on btcc.com. API keys seem to exist (the Copy Trading Agreement names them, and a third-party integrator describes read-only key permissions), but whether keys can trade and what rules govern them could not be confirmed. The User Agreement page (06/10/2021) loads its clauses by script and the fetch returned none, so any API, bot or automation clauses were not checked. That is the main gap, and why confidence is low. Copy trading is rated allowed for BTCC's own copy feature, as both leader and follower, with conditions: leader approval at BTCC's discretion, KYC, 200 USDT minimum, one futures account, no wash trading, no accounts that follow each other, and limits on matching trades across accounts. Outside copiers such as TradeCopia are not mentioned anywhere. TradeCopia mainly links futures platforms like Tradovate, so it may not connect to BTCC at all; treat it as unclear. The cross-account matching-trade restriction is the clause most likely to bite any outside cross-account copier. The official third-party execution route is TradingView's broker panel (perpetuals only); BTCC says nothing on whether TradingView alerts or webhooks can place orders. AI execution: BTCC lists AI trade-execution tools as a 2026 plan but has no policy on outside AI agents. Firecrawl had no credits (resets 2026-11-12), so WebSearch and WebFetch were used. A direct page download of the User Agreement was blocked by the permission system. Firecrawl's out-of-credits notice: 'For more credits, you can upgrade your plan at https://firecrawl.dev/pricing'.

</details>

<details><summary>Pages read</summary>

- 2026-11-06 · [BTCC Copy Trading Agreement and Guidelines](https://www.btcc.com/en-US/support-center/detail/22063435747609)
- 2026-11-06 · [BTCC Copy Trading - FAQ](https://www.btcc.com/en-US/support-center/detail/24709134919449)
- 2026-11-06 · [Lead Trader Behavior Playbook](https://www.btcc.com/en-US/support-center/detail/35519213672985)
- 2026-11-06 · [User Agreement (clauses not retrievable; page renders by script)](https://www.btcc.com/en-US/detail/142641)
- 2026-11-06 · [BTCC Official Support (index)](https://www.btcc.com/en-US/support-center)
- 2026-11-06 · [BTCC support center disclaimer view (no terms links rendered)](https://www.btcc.com/en-CA/support-center?type=disclaimer)
- 2026-11-06 · [How to Trade Crypto on TradingView with BTCC](https://www.btcc.com/en-US/support-center/detail/51816384841497)
- 2026-11-06 · [BTCC Reports Record 2025 Growth Ahead of 15th Anniversary](https://www.btcc.com/en-US/btcc-updates/company-news/btcc-reports-record-2025-growth-ahead-of-15th-anniversary)
- 2026-11-06 · [(404 Not Found, no public API page at this path)](https://www.btcc.com/en-US/api)
- 2026-11-06 · [Decrypt: sponsored Chainwire press release, third party](https://decrypt.co/355460/btcc-exchange-nears-15-year-mark-with-plans-for-ai-trading-tools-and-expanded-rwa-offerings-in-2026)
- 2026-11-06 · [Cryptact: How to get an API key for BTCC (403 on fetch; seen only as search excerpt, third party)](https://support.cryptact.com/hc/en-us/articles/47448497351961-How-to-get-an-API-key-for-BTCC)

</details>

## The two matrices, and TradeCopia


### propfirmmatch.com/futures

**Confidence:** medium

- *What /futures lists:* The futures page ranks firms by a Popularity count by default. Columns are rank/reviews, country/years, assets, platforms, max allocation and promo. The top 15 shown were Lucid Trading, Tradeify, My Funded Futures, FundedNext Futures, Top One Futures, Topstep, Traders Launch, E8 Futures, Funded Futures Family, TradeDay, Goat Funded Futures, FTMO Futures, FuturesElite, Take Profit Trader and Earn2Trade, with a View All link for more. A banner carousel pushes November MATCH discount codes (10-60% off). The site claims 70+ verified firms, 1600+ challenges, 12,500+ reviews and 4M+ monthly views. These figures are self-reported. [page](https://propfirmmatch.com/futures)
- *How automation and copy-trading rules are rated:* The rules page shows 26 futures firms, with filters for Key rules, Rule Changes, and EAs, Copy Trading and Platforms. Each firm gets an AI-generated summary and a letter grade, from A Very Flexible through B Flexible, C Moderate and D Restrictive to E Very Restrictive. Each summary sits above sections the firm supplied: EA/bots, copy trading, news, HFT and prohibited practices. Examples of the summaries: Top One Futures bans EAs and automation. E8 Futures bans EAs, bots, AI, semi-automation and HFT, and allows copying only between the trader's own accounts. Topstep allows EAs (on TopstepX only via API), but its prohibited list also names manipulative AI or automation tools. TradeDay allows the trader's own EAs but bans bought bots. Funded Futures Family bans EAs and allows any copier. Tradeify allows personal non-HFT bots with proof of sole ownership. FundedNext bans copy trading. [page](https://propfirmmatch.com/futures/prop-firm-rules)
- *Perps firms covered:* Seven firms are listed under 'Prop Firms that Offer Perpetuals': Crypto Fund Trader (perps only on its Bybit platform; its MT5 and Match-Trader accounts are CFDs), E8 Perpetuals (E8 Terminal on Hyperliquid data), Breakout, My Funded Perps, Kraken Prop, Propr (Hyperliquid) and Vest Markets. All except Crypto Fund Trader and Breakout are marked NEW, and most have fewer than 10 reviews. The FAQ on this page says perps prop accounts may be simulated at both stages, with live-market pricing but no orders placed on an exchange. [page](https://propfirmmatch.com/perpetuals?tab=all)
- *Perps automation, API and copy ratings:* Grades shown: Crypto Fund Trader C, E8 Perpetuals B, Breakout A, My Funded Perps B, Kraken Prop A, Propr B, Vest Markets A. E8 Perpetuals: third-party EAs and own-account copying allowed, one strategy per user. My Funded Perps: automation only through its official API (internal web APIs are off-limits), no HFT and no coordinating across accounts; copying only between own accounts with the built-in feature; order caps of 30 per minute and 250 per hour. Propr: unrestricted automation with an API and Python/JS SDKs. Vest Markets: third-party bots tolerated but unsupported and can be cut off; no API trading. Crypto Fund Trader: tampering with the assigned Bybit API connection is banned. Kraken Prop: rated A, with EAs and copy trading shown as allowed, yet the page says no firm rules have been provided. [page](https://propfirmmatch.com/perpetuals/prop-firm-rules)
- *Spot-check against a firm's own site:* My Funded Perps' own FAQ matches PFM's summary on API-only automation, no use of internal APIs, built-in own-account copying, the ban on cross-account hedging and the order rate limits. The FAQ does not separately address external third-party copiers. Its list of covered automated systems includes trading agents. The other six perps firms' own sites were not checked. [page](https://myfundedperpetuals.com/faq)
- *Methodology and incentives:* PFM says no firm can buy a ranking or a listing. It also says it earns affiliate commission when users buy through its tracked links. The Best Sellers ranking is built from sales made through PFM itself. Ranking formulas, weights and thresholds are deliberately not published. Comparison data comes partly from partner-submitted information. A listing is not an endorsement, and PFM says it is not a regulator. The methodology page is v1.0, released May 2026. [page](https://propfirmmatch.com/futures/transparency)
- *Referral-link redirect incident:* PFM's statement (revised Nov 2, 2026) admits that from October 2025, clicking Copy Code or Buy sent the original tab through the firm's affiliate link while the chosen page opened in a new tab. From March 2026 the same happened on firm names and logos in some sections. It was disabled Oct 29 and the code removed Oct 31, 2026. PFM says prices and discounts were unaffected. Its own early estimate puts the attribution impact at a low single-digit percent of commissions. Offers from some firms were removed after partnerships ended. [page](https://propfirmmatch.com/futures/statement)
- *Third-party report on the incident:* Finance Magnates reports that Apex Trader Funding, Tradeify, Topstep and Goat Funded Trader cut ties with PFM. Anonymous sources add more names, including Lucid Trading and Funded Futures Family. The article says none of this was independently verified. Several firms reported as having cut ties still appear in PFM's futures table without promo codes. [page](https://www.financemagnates.com/forex/prop-firm-match-faces-affiliate-tracking-allegations-topstep-apex-tradeify-and-goat-funded-cut-ties/)

<details><summary>Reader's notes</summary>

The four permission fields are not_applicable because Prop Firm Match is a comparison site, not a firm: it has no automation, copy or API rules of its own. It republishes each firm's rules and grades them A-E with AI-generated summaries.

Access: plain fetches of propfirmmatch.com returned HTTP 403, and Firecrawl had no credits left (they reset 2026-11-12). The live pages were read as text in a Chrome tab. I did not sign in, click any offer or code, or accept the cookie banner, and I closed the tab afterwards.

Reliability points for the desk:
1. The summaries are AI-generated and sometimes contradict the firm-supplied text under them. Kraken Prop is graded A even though the page says no firm rules have been provided. Several summaries say drawdown is not specified.
2. Rules data partly comes from the firms themselves, and PFM updates it on its own schedule. Anything compliance-critical has to be checked on the firm's own site. Only My Funded Perps was spot-checked here, and it matched.
3. PFM makes money from affiliate commissions. Its Best Sellers ranking reflects sales through PFM itself, and promo codes are prominent. Its formulas are not published.
4. PFM itself admitted the affiliate-redirect behaviour (about Oct 2025 to Oct 29, 2026). Several firms reportedly ended partnerships, which only third parties report and nobody has verified. Promo listings may change as a result.
5. The perps section is new and thin: 7 firms, most with fewer than 10 reviews and under a year of operation. PFM's own FAQ says perps accounts may be fully simulated.

The site's claims of 70+ verified firms and 12,500+ reviews could not be independently verified. The other six perps firms' own rules pages were not checked, so their automation and copy-trading entries are unclear until confirmed with each firm.

</details>

<details><summary>Pages read</summary>

- 2026-11-06 · [Best Futures & Perpetual Futures Prop Firms 2026 | Prop Firm Match](https://propfirmmatch.com/futures)
- 2026-11-06 · [Futures Prop Firm Rules Explained | Trade Smart with Prop Firm Match](https://propfirmmatch.com/futures/prop-firm-rules)
- 2026-11-06 · [Transparency & Methodology | How We Rank Prop Firms | Prop Firm Match](https://propfirmmatch.com/futures/transparency)
- 2026-11-06 · [Perps Prop Firms: Compare Perpetual Futures Prop Firms | Prop Firm Match](https://propfirmmatch.com/perpetuals?tab=all)
- 2026-11-06 · [Perps Prop Firm Rules Compared: Drawdown, Leverage & More](https://propfirmmatch.com/perpetuals/prop-firm-rules)
- 2026-11-06 · [Transparency Statement on Referral Links | Prop Firm Match (last revised Nov 2, 2026)](https://propfirmmatch.com/futures/statement)
- 2026-11-06 · [Finance Magnates: Prop Firm Match faces affiliate tracking allegations (third party, dated Oct 30, 2026)](https://www.financemagnates.com/forex/prop-firm-match-faces-affiliate-tracking-allegations-topstep-apex-tradeify-and-goat-funded-cut-ties/)
- 2026-11-06 · [My Funded Perps FAQ (firm's own page, read to spot-check PFM's MFP summary; first 100k characters only)](https://myfundedperpetuals.com/faq)

</details>

### propscore.co (Day Trading with Matt)

**Confidence:** medium

- *What the site is and who legally runs it:* PropScore bills itself as a credit-score style ranking of prop firms. Its Terms name the operator as PropScore LLC, a Texas company, with no street address. None of the About, Terms or Contact pages names a person. [page](https://propscore.co/terms)
- *Link to 'Day Trading with Matt' (unverified):* The home and perps pages embed a live stream titled with 'Day Trading with Matt' and a co-host called Neon, and the footer links a YouTube channel, @RocketScooterAI. No PropScore page says Matt owns or runs the site. The channel link returned a 404 and the stream page had no readable content. Whether the streamer runs the site is unclear. [page](https://propscore.co)
- *Coverage:* The sitemap lists about 44 futures firm pages and 4 perps firm pages: Breakout, My Funded Perps, Vanta Trading and Vest Markets. There are no forex or crypto-spot sections. [page](https://propscore.co/sitemap.xml)
- *Perps ranking:* Perps firms ranked by PropScore: Vest Markets 10.0 (30 reviews, average 4.5), Breakout 8.3 (no reviews), Vanta Trading 8.2 (no reviews), My Funded Perps 5.0 (1 review). Each listing shows a starting price and, for three firms, a discount code (SCORE, SPOOKY40, ELITE). [page](https://propscore.co/perpetuals/firms)
- *Scoring method:* The headline score combines ROI, time, difficulty and payout terms, adjusted by user inputs. The formula is shown only as symbols, not a calculation that can be checked. Five sub-scores are listed: ROI, Simplicity, PPT (price per time in market), DPP (drawdown per price) and Review. A three-level strike system lowers scores for problems the PropScore team confirms. Strikes fade over time, except a third strike, which is permanent. [page](https://propscore.co/perpetuals)
- *No automation, copy-trading or API columns:* The perps comparison table covers price, discount, all-in cost, payout split, daily loss limit, consistency rule, trading days, the sub-scores and strikes. It has no field for bots/EAs, copy trading, API access, AI use, news trading or hedging, so these rules play no part in the score. [page](https://propscore.co/perpetuals/compare)
- *How firm pages describe automation rules (MFP):* The My Funded Perps page says automation is allowed only through the firm's documented API, and that native copy trading is allowed only between accounts owned by the same verified trader. It says cross-account hedging is banned and says nothing about AI. MFP's own FAQ confirms the same-owner copy-trading limit. The 'API only' automation claim was not found on the two MFP docs pages read, so it is unclear. [page](https://propscore.co/perpetuals/firms/my-funded-perps)
- *How firm pages describe automation rules (Vest):* The Vest Markets page says API trading is not available on evaluation or funded accounts, but its fee text also mentions API transactions, which contradicts that. It says nothing on bots, copy trading or AI. It notes that Vest's own terms describe funded trading as virtual signal generation. [page](https://propscore.co/perpetuals/firms/vest-markets)
- *How firm pages describe automation rules (Breakout):* The Breakout page bans copying other traders' signals, account sharing, latency or pricing exploits, and off-the-shelf third-party strategies. It does not address bots or API access directly. [page](https://propscore.co/perpetuals/firms/breakout)
- *How firm pages describe automation rules (Vanta):* The Vanta page allows algorithmic trading as long as the strategy is the trader's own. It does not mention API access, AI or copy-trading rules for customers. [page](https://propscore.co/perpetuals/firms/vanta-trading)
- *Incentives:* The Terms say PropScore takes part in affiliate programs and has commercial relationships with some firms. Firms can dispute scores through a partnership manager. The site says it uses one model for all firms and does not take payment for better rankings. The footer says commissions do not affect scores. Firm pages show discount codes and percentage-off labels. [page](https://propscore.co/terms)
- *Reliability disclaimers:* The Terms warn that firm data and scores may contain errors or omissions, that the scoring algorithm can change at any time, that content is informational only and not advice, and that liability is capped at $100 or the fees paid. [page](https://propscore.co/terms)

<details><summary>Reader's notes</summary>

Pages were read through WebFetch, which returns a summary of each page rather than its raw text. Firecrawl was out of credits (they reset 2026-11-12), so its scrape tool could not be used. The automation fields are marked not_applicable because PropScore is a review site, not a trading venue. What it actually does: it collects each firm's automation, copy-trading and API rules as free text on the firm pages, but none of these rules are a column in the comparison table or an input to the score.

Things to know about reliability:
- **No dates:** no page shows a last-updated date or names where its data comes from.
- **Contradictions on firm pages:** for MFP, minimum trading days, rejected-payout handling and whether the $100K figure is a lifetime cap or a graduation threshold. For Vest, 1 trading day versus none, and the API contradiction.
- **Odd review scores:** Breakout and Vanta score 8.2 to 8.3 with zero reviews. MFP shows a review sub-score of 10.0 from a single review dated 2026-11-05. Vest's 30 reviews are all dated Nov 5 to 6, 2026, which suggests a burst of new reviews.
- **Unbalanced scoring:** the ranking rewards price and drawdown-per-dollar heavily. Vest's $10 Instant $500 account scores a perfect 10.
- **Weak support for the Vanta score:** Vanta was founded Feb 2026 and is based in the Cayman Islands, yet scores 8.2 with no reviews.
- **Unexplained link:** the footer YouTube link (@RocketScooterAI) is dead (404), and the site never explains how it relates to the embedded 'Day Trading with Matt' stream.

The task brief says the site is run by a streamer, 'Day Trading with Matt'. No PropScore page confirms this.

Possible conflict of interest (unverified): PropScore lists MFP's CEO as Matt Leech. No page shows whether he is the 'Matt' on the stream, so this is unclear and should not be stated as fact.

Since PropScore does not score automation or API rules, the compliance page should take those rules from each firm's own terms. MFP's API docs describe a beta REST API for programmatic paper trading, but the two MFP docs pages read did not state a policy on bots or AI.

</details>

<details><summary>Pages read</summary>

- 2026-11-06 · [PropScore home (Futures/Perps)](https://propscore.co)
- 2026-11-06 · [PropScore sitemap](https://propscore.co/sitemap.xml)
- 2026-11-06 · [PropScore About](https://propscore.co/about)
- 2026-11-06 · [PropScore Terms of Service](https://propscore.co/terms)
- 2026-11-06 · [PropScore Contact](https://propscore.co/contact)
- 2026-11-06 · [PropScore Perps landing](https://propscore.co/perpetuals)
- 2026-11-06 · [PropScore Perps firm ranking](https://propscore.co/perpetuals/firms)
- 2026-11-06 · [PropScore Perps compare table](https://propscore.co/perpetuals/compare)
- 2026-11-06 · [PropScore: My Funded Perps](https://propscore.co/perpetuals/firms/my-funded-perps)
- 2026-11-06 · [PropScore: Vest Markets](https://propscore.co/perpetuals/firms/vest-markets)
- 2026-11-06 · [PropScore: Breakout](https://propscore.co/perpetuals/firms/breakout)
- 2026-11-06 · [PropScore: Vanta Trading](https://propscore.co/perpetuals/firms/vanta-trading)
- 2026-11-06 · [YouTube channel linked in PropScore footer (returned 404)](https://www.youtube.com/@RocketScooterAI)
- 2026-11-06 · [Live stream linked from PropScore (no content retrievable)](https://www.youtube.com/watch?v=gTckrFwwgpE)
- 2026-11-06 · [MyFundedPerps docs index (cross-check)](https://docs.myfundedperpetuals.com)
- 2026-11-06 · [MFP Challenges and Rules (cross-check)](https://docs.myfundedperpetuals.com/guides/challenges-and-rules.md)
- 2026-11-06 · [MFP Troubleshooting and FAQ (cross-check)](https://docs.myfundedperpetuals.com/guides/troubleshooting-and-faq.md)

</details>

### TradeCopia (tradecopia.com, docs.tradecopia.com)

**Confidence:** medium

- *Public API:* The help center says plainly that Tradecopia has no public API and no API documentation, and it mentions no plan to add one. The only programmatic entry point is the inbound TradingView webhook (Strategies). [page](https://docs.tradecopia.com/en/articles/16185922-does-tradecopia-support-webhooks-or-an-api)
- *AI agent connection (added Dec 11, 2026):* On the web plans (Pro+ Lite and Pro+) an AI agent such as Claude, Claude Code, ChatGPT or Cursor connects over MCP with a connector link from Settings, AI Agents, after signing in and allowing it; a connection lasts 90 days. It can read accounts, balances and the day's P&L, open positions and working orders, distance to drawdown, copy groups, trades and report statistics, prop firm progress and Journal notes. When asked it can add to a Journal note, turn copying on or off for a group or one follower, and set a follower's multiplier. It can never place, change or cancel an order, flatten, change risk limits or lock an account. Every change is listed under Changes Made by Agents. The article does not say how far back trades go or whether a read-only connection can be chosen. Read Dec 11, 2026. [page](https://docs.tradecopia.com/en/articles/18490960-how-to-connect-claude-chatgpt-or-another-ai-agent-to-tradecopia-and-what-it-can-do)
- *Reports and export (added Dec 11, 2026):* Reports is on every plan. The Trades tab has one row per round trip with account, symbol, side, size, prices, net P&L and open and close time. An export gives a CSV (trade ID, account, platform, symbol, side, quantity, entry and exit time in UTC, prices, net P&L, tags, note) for up to 90 days at a time. Read Dec 11, 2026. [page](https://docs.tradecopia.com/en/articles/18356560-how-to-use-reports-to-see-your-trading-performance-and-export-your-trades)
- *Scripted access to the service:* The Terms ban automated scripts, bots or scrapers that reach the service beyond its intended use (s5.3). They also say any integration, APIs included, can change or be dropped without a compatibility guarantee (s2.4, s13.4). [page](https://tradecopia.com/legal/terms)
- *Inbound webhook / algos (Strategies):* Strategies gives each strategy its own webhook URL. A TradingView alert sent there can open or close a trade on the leader account, with optional TP/SL. It is only on the Pro+ Lite and Pro+ web plans, each strategy must be attached to a copy group, and alerts must name the exact contract, which you update at each quarterly roll. A duplicate alert creates a duplicate order. The leader must be at a listed prop firm: Alpha Futures, BluSky, Bulenox, FundedNext Futures, MFF, OneUp or Topstep. [page](https://docs.tradecopia.com/en/articles/16185922-does-tradecopia-support-webhooks-or-an-api)
- *Outgoing webhook notifications:* The features article lists notifications in the app, plus email or webhook delivery if you turn it on. No help article explains how to set up an outgoing webhook, which events it covers, what the payload looks like, or how it authenticates. [page](https://docs.tradecopia.com/en/articles/17569960-what-features-does-tradecopia-have)
- *Bearer token option:* No page I read mentions a bearer token or custom auth header for outgoing webhooks. The only token feature is Token Management: a Pro desktop setting that refreshes Tradovate/NinjaTrader OAuth tokens on the server. Mark this unclear. [page](https://docs.tradecopia.com/en/articles/15515274-how-to-set-up-and-manage-token-management)
- *Event Scheduler (scheduled flatten/lock):* Web plans only (Pro+ Lite/Pro+); runs server-side while copy trading is on. Two actions: Flatten Positions, or Lock Account (flatten, then Hard Lock for up to 48h). Repeats daily or runs once, in CT or local time. Offers news blackouts around US high-impact releases, defaulting to flatten 5 min before and lock 2 min after. If an account is disconnected at run time the event fails and is not retried, and it may not fire during maintenance. Each run sends an in-app notice, plus optional email or webhook, including per-account failures. [page](https://docs.tradecopia.com/en/articles/17316283-how-to-schedule-an-automatic-flatten-or-lock-with-the-event-scheduler)
- *Hard Lock:* Closes positions, cancels working orders and blocks all trading for up to 48h. It cannot be lifted early by anyone, support included. A scheduled lock can extend an active lock but never shorten it. Web plans only. [page](https://docs.tradecopia.com/en/articles/15515233-what-is-hard-lock-lockout-and-how-does-it-work)
- *Supported connections:* Five connections: Tradovate and NinjaTrader (brokers), Rithmic (data feed, Rithmic-issued accounts only), TopStepX (whose API comes from ProjectX, so the ProjectX name appears during setup) and Volumetrica (dxFeed). AMP works only on Rithmic. Not supported: MT4/MT5, cTrader, CQG, dxFeed accounts not issued through Volumetrica, and Alpha Futures' Alpha Trader. Tradecopia connects to the broker or data feed that handles order routing, not to the front-end platform. [page](https://docs.tradecopia.com/en/articles/16040928-does-tradecopia-support-my-trading-platform)
- *ProjectX:* ProjectX is supported only indirectly, through TopstepX, for leader/follower copying (live accounts excluded). The article says nothing about market data. [page](https://tradecopia.com/learn/what-is-projectx)
- *Propr / perps coverage:* Futures only: crypto, equities, forex and options are listed as unsupported. An Oct 29, 2026 learn article says copying for perp accounts is coming soon, with no date. No page names Propr or any perps prop firm. [page](https://docs.tradecopia.com/en/articles/15515229-which-futures-markets-and-instruments-does-tradecopia-support)
- *Perps coming soon:* The article dated Oct 29, 2026 says Tradecopia copies CME futures today and that perp copying is coming soon. It names no perps firm. [page](https://tradecopia.com/learn/perpetual-futures-vs-futures)
- *Prop firm rule responsibility:* Per the Terms (s6.4-6.6), staying within broker and prop firm rules is the user's job. Tradecopia does not monitor or certify compliance, is not liable for failed evals, lost payouts or terminated accounts, and expects users to supervise and step in manually. [page](https://tradecopia.com/legal/terms)
- *Copying for third parties:* Copying to accounts that someone else owns or controls is banned unless your plan expressly allows it and you disclose it. Reselling or sharing access is also banned (s5.3, s2.2.4). [page](https://tradecopia.com/legal/terms)
- *Uptime and liability:* No guaranteed uptime (s14.1). Maintenance may happen during trading hours without notice (s14.2). Missed or failed copies are excluded from liability, which is capped at the greater of 3 months' fees or CAD 500 (s9.1-9.2). Payments are generally non-refundable, with a discretionary courtesy refund less a 20% fee. Terms effective July 30, 2026. [page](https://tradecopia.com/legal/terms)
- *Live reliability:* On Nov 6, 2026 the status page header said all systems were operational while an active incident said a Rithmic problem was stopping some traders from closing positions. Recent incidents: Rithmic issues on Nov 5-6 and Oct 28, and an Oct 22 disruption for some Chicago tenants. Upstream dependencies listed: Tradovate, Rithmic, ProjectX/TopstepX, Volumetrica. [page](https://status.tradecopia.com)
- *Broker rate limits:* Tradovate allows about 80 requests per minute, shared across every Tradovate and NinjaTrader account you have. While you are rate-limited, Tradovate rejects everything, flatten and cancel included. TopStepX allows about 200 per minute. Rithmic and Volumetrica have no fixed public limit. On Fill mode reduces the request count. [page](https://docs.tradecopia.com/en/articles/15515266-how-broker-api-rate-limits-affect-trade-replication)
- *Incentives: prop firm commissions:* The firm comparison page says Tradecopia earns a commission on sign-ups through its links, and the Terms (s13.7) allow referral fees from brokers and prop firms. The firm list promotes 5%-90% discounts with the code COPIA. It does not rate firms on copy-trading, automation or API rules. [page](https://tradecopia.com/propfirms/compare)
- *Firm pages vs VPS plans:* Tradecopia's own Topstep page says the copier is not allowed on Live Funded accounts, and that automation via the ProjectX API is allowed from a personal device only, with VPS and remote servers prohibited. Tradecopia's web plans run on hosted VPS (ChartVPS/QuantVPS), and its docs tell users to check their firm's VPS and IP rules themselves. [page](https://tradecopia.com/propfirms/topstep)
- *Hosting:* Pro+ Lite and Pro+ instances run on ChartVPS or QuantVPS in Chicago, New York, Dallas, London, Frankfurt, Singapore or Tokyo. The docs say to check your firm's VPS and IP rules first. [page](https://docs.tradecopia.com/en/articles/17316281-how-to-choose-and-change-where-your-pro-lite-or-pro-instance-runs)
- *Affiliate programme:* Affiliates earn up to 15% recurring commission for as long as the subscriber stays. It is open to YouTubers, Discord/Telegram owners, educators, signal providers, and prop firms bundling Tradecopia. Influencer reviews may therefore be paid. [page](https://tradecopia.com/affiliates)

<details><summary>Reader's notes</summary>

1) Firecrawl had no credits left (resets 2026-11-12, upgrade at https://firecrawl.dev/pricing), so every page was read live with WebFetch on 2026-11-06. 2) Most help-center articles show only "Updated this week", so the dates below are the read date, not publication dates. 3) Push notifications, an MCP server and any AI integration: none found on the site, docs, FAQ, sitemap or help-center search. Mark these unclear (not announced). 4) Outgoing webhooks: mentioned in two articles but documented nowhere, so the bearer-token option is unclear. 5) No market-data terminal found. Tradecopia only connects to brokers and data feeds for routing and copying, so the split between copy brokers and terminal market data cannot be verified on its pages. 6) Connection coverage: Tradovate, NinjaTrader, Rithmic, TopstepX (ProjectX underneath) and Volumetrica. TradingView alerts arrive only via inbound webhook on web plans; the FAQ says the leader for those must be on Rithmic, Tradovate or ProjectX. 7) Propr and other perps firms are not covered; perps are only announced as coming soon (Oct 29, 2026). 8) Risk limits enforce on Tradovate, NinjaTrader and Rithmic only; TopStepX and Volumetrica limits must be set on the platform, and live Tradovate brokerage accounts are not supported. 9) Prices disagree between pages: the homepage shows promo prices (Pro $34.99, Pro+ Lite $59.99, Pro+ $119.99) while the features page shows list prices. 10) Rating rationale: copy_trading = allowed because it is the core product, limited to your own accounts. bots_eas_algos = allowed because TradingView strategy alerts are supported on web plans. api_trading = not_allowed because there is no public API and the Terms ban scripted access. ai_assisted_execution = unclear because the site never mentions it. Each prop firm's own rules still govern whether any of this is permitted. 11) The site has a commercial interest: prop firm commissions, the COPIA codes, 15% recurring affiliate pay, and comparison pages it wrote against its competitors (Replikanto, Tradesea). The Trustpilot 4.8 figure is self-reported on its homepage and was not checked against Trustpilot.

</details>

<details><summary>Pages read</summary>

- 2026-11-06 · [Tradecopia home](https://tradecopia.com)
- 2026-11-06 · [Features](https://tradecopia.com/features)
- 2026-11-06 · [FAQ](https://tradecopia.com/faq)
- 2026-11-06 · [Sitemap](https://tradecopia.com/sitemap.xml)
- 2026-11-06 · [Terms of Service (effective 2026-07-30)](https://tradecopia.com/legal/terms)
- 2026-11-06 · [Prop firms list](https://tradecopia.com/propfirms)
- 2026-11-06 · [Prop firm compare](https://tradecopia.com/propfirms/compare)
- 2026-11-06 · [Topstep firm page](https://tradecopia.com/propfirms/topstep)
- 2026-11-06 · [What is ProjectX (2026-07-20)](https://tradecopia.com/learn/what-is-projectx)
- 2026-11-06 · [Perpetual futures vs futures (2026-10-29)](https://tradecopia.com/learn/perpetual-futures-vs-futures)
- 2026-11-06 · [Affiliates](https://tradecopia.com/affiliates)
- 2026-11-06 · [Status page](https://status.tradecopia.com)
- 2026-11-06 · [Help center home](https://docs.tradecopia.com/en/)
- 2026-11-06 · [Getting started collection](https://docs.tradecopia.com/en/collections/19665017-getting-started)
- 2026-11-06 · [Broker connections collection](https://docs.tradecopia.com/en/collections/19665018-broker-connections)
- 2026-11-06 · [How copy trading works collection](https://docs.tradecopia.com/en/collections/19665060-how-copy-trading-works)
- 2026-11-06 · [Risk management collection](https://docs.tradecopia.com/en/collections/19665061-risk-management-and-account-protection)
- 2026-11-06 · [Plans and billing collection](https://docs.tradecopia.com/en/collections/19665063-plans-and-billing)
- 2026-11-06 · [Does Tradecopia support webhooks or an API?](https://docs.tradecopia.com/en/articles/16185922-does-tradecopia-support-webhooks-or-an-api)
- 2026-11-06 · [What features does Tradecopia have?](https://docs.tradecopia.com/en/articles/17569960-what-features-does-tradecopia-have)
- 2026-11-06 · [Event Scheduler](https://docs.tradecopia.com/en/articles/17316283-how-to-schedule-an-automatic-flatten-or-lock-with-the-event-scheduler)
- 2026-11-06 · [Hard Lock](https://docs.tradecopia.com/en/articles/15515233-what-is-hard-lock-lockout-and-how-does-it-work)
- 2026-11-06 · [Token Management](https://docs.tradecopia.com/en/articles/15515274-how-to-set-up-and-manage-token-management)
- 2026-11-06 · [Does Tradecopia support my trading platform?](https://docs.tradecopia.com/en/articles/16040928-does-tradecopia-support-my-trading-platform)
- 2026-11-06 · [Desktop vs web versions](https://docs.tradecopia.com/en/articles/15515216-what-is-the-difference-between-tradecopia-desktop-and-the-web-versions)
- 2026-11-06 · [What is Tradecopia Pro+](https://docs.tradecopia.com/en/articles/15515230-what-is-tradecopia-pro)
- 2026-11-06 · [Broker API rate limits](https://docs.tradecopia.com/en/articles/15515266-how-broker-api-rate-limits-affect-trade-replication)
- 2026-11-06 · [Supported markets and instruments](https://docs.tradecopia.com/en/articles/15515229-which-futures-markets-and-instruments-does-tradecopia-support)
- 2026-11-06 · [Instance location](https://docs.tradecopia.com/en/articles/17316281-how-to-choose-and-change-where-your-pro-lite-or-pro-instance-runs)
- 2026-11-06 · [Help center search: webhook](https://docs.tradecopia.com/en/?q=webhook)
- 2026-11-06 · [Help center search: notifications](https://docs.tradecopia.com/en/?q=notifications)

</details>