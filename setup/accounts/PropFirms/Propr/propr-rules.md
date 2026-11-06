# Propr (propr.xyz): a bot-friendly perps prop firm, read for a decision

*Read Nov 6, 2026 from Propr's own pages (homepage, /rules v1.0.5 of Jul 27, 2026, /terms of Aug 26, 2026, /funded-terms, /developers, the Help Center, and the official docs repository on GitHub) by the automation-rules workflow, then re-read by a verifier. Paraphrased, with the page named; nothing copied. **No account was opened.** Christopher raised Propr on Nov 6 as a firm to trade alongside MyFundedPerps because it runs on Hyperliquid/Lighter, allows EAs and bots, offers a public API with Python and JS SDKs, and can feed TradeCopia's chart module. Each claim, checked:*

| Claim | Verdict | Where |
|---|---|---|
| Runs on Hyperliquid | **Verified.** Pricing, order books and oracles come from Hyperliquid; its fees and funding pass through; some trades are A-booked to Hyperliquid at Propr's discretion; every account, funded ones included, is stated to be 100% simulated | Trading Terminal FAQ |
| Runs on Lighter | **Unverified.** Lighter appears only as an unlabeled logo in the homepage "Built on" strip; the rules, terms, docs and FAQ name Hyperliquid alone | homepage |
| Allows EAs and bots | **Verified, with caveats.** Rulebook §14: automated trading permitted, no restriction on EAs/bots. Terms 8.11 and funded terms 8.8: automated software and "AI-driven bots" allowed as long as they do not interfere with the platform; the trader alone configures them and owns the outcomes; Propr may restrict automation that harms the platform; identical strategies ("herd trading") and uncustomised off-the-shelf bots may be treated as coordinated trading | /rules, /terms, /funded-terms |
| Public trading API with Python and JS SDKs | **Verified.** REST at api.propr.xyz/v1 with a personal key (pk_live_ prefix, one per user, full account access, 1,200 requests/min), a WebSocket at wss://api.propr.xyz/ws, an OpenAPI spec, a Beta environment for testing bots. The SDKs are copy-and-paste source files in `XBorgLabs/propr-docs` (created Apr 2, 2026; last push May 28, 2026), not PyPI or npm packages. No MCP server | /developers, GitHub |
| Feeds TradeCopia's chart module | **Not on Propr's pages.** TradeCopia's own site names no perps firm and says perps copying is "coming soon" (Oct 29, 2026). Treat as a TradeCopia claim to confirm there, not a Propr fact | TradeCopia docs |

## Rules that matter for an automated desk
- **Prohibited:** latency arbitrage and tick sniping (exploiting the delay between Propr's feed and Hyperliquid), exploiting feed or platform bugs, wash trading, opposite hedging across Propr accounts or against external venues, colluding with other Propr traders, account cycling. Monitoring includes cross-account correlation and device/IP fingerprinting; decisions are final.
- **Copy trading, the open question:** the rulebook (§14), the homepage FAQ and the Help Center say copying between your own Propr accounts is permitted; the newer Terms (Aug 26, 2026, Annex 2 item 5) and the Help Center "multiple evaluations" article prohibit identical or mirrored trades across accounts you control and require each to be traded independently. The Terms are newer and the binding contract: **treat own-account copying as prohibited until Propr confirms otherwise in writing.** Copying from an external, non-Propr account into a single Propr account is explicitly permitted.
- **Third-party access (clause 6.3, Annex 1):** no sharing of account access or an authenticated session with a third party. A self-hosted agent on Christopher's own key (how Fortuna runs on MFP: on his machine, under his credentials) is the clean shape; a third-party-hosted service holding the key is the grey area. Terms 6.2 says "only one Account" while the FAQ allows several evaluations: probably one user account holding several evaluations; confirm.
- **AI agents:** explicitly permitted (Terms 8.11; the homepage FAQ says over 300 agents run on Propr). The 6.3 limit above still applies.

## The question to send (from the reader; verbatim draft)
> Your Terms (26 Aug 2026, Annex 2 item 5) prohibit mirror trades across accounts I control, but /rules Section 14 and your FAQ say copying between my own Propr accounts is permitted. Which rule applies today? (1) May I use a self-hosted AI agent that places orders on my evaluation or funded account through my own API key, or does that count as sharing access under clause 6.3? (2) Is copying from my external Hyperliquid or Lighter account into a single Propr account still allowed? (3) Does Propr execute or integrate with Lighter today, or only Hyperliquid?

## What a Propr desk would look like (not built; his decision)
- Fortuna trades through the REST API from this machine with his key, the way it trades MFP through the MCP: attached exits, the Preflight, the exec log, the same 0.25% rules until a track record exists. The SDK source files are small enough to read before use (the `Before cloning or installing` rule in `CLAUDE.md` applies: read the repo's files as text first; no npm or pip install is needed).
- The listener already watches Hyperliquid, which is Propr's price source, so the armed-setup and target events carry over without a new feed.
- One account first, no copier between Propr accounts, no copier from Propr to anywhere else, until the written answer comes back.
- Cost, rules, payout and drawdown figures were not the subject of this read; they belong on this page before any purchase (read live, with the date).

*Pages read are listed under Propr in `../AUTOMATION-RULES.md`.*
