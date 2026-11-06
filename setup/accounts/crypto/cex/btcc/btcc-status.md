# BTCC — Status

> Full regulatory analysis: [us-crypto-derivatives-regulatory-landscape.md](../us-crypto-derivatives-regulatory-landscape.md)

**Account held:** Yes — active, main perp venue, TradingView-connected for execution.
**Regulatory status:** Offshore, no CFTC registration — legally gray for US derivatives. Already KYC-verified as a US resident, which removes the "unverified account frozen on withdrawal" failure mode most US traders hit.
**What's tradeable:** Perpetual futures only (no spot).
**Key facts:** Withdraw via blockchain (USDT/BTC/ETH) to a personal wallet or a US-regulated exchange, never fiat — match networks exactly (e.g. TRC-20 both ends), test-withdraw a small amount first. Treat continued access as provisional; an offshore platform can geoblock existing US accounts overnight under regulatory pressure. Sep 18, 2026 incident: shorted BTCC alongside a rough futures day; exited before a 5x-leverage margin call, balance roughly halved but built on vouchers so real capital exposure was limited. **Oct 29, 2026 incident:** the SOL/USDT long (6 @ 105.22, liquidation level published at 97.01 after funding walked it up from 96.92) was liquidated in the afternoon flush to ~94.8; support ticket open on whether BTCC's own books had the liquidity to hold the published level in that volatility. Edge case worth remembering: a perp venue's liquidity is its own, not CME's. Small size kept it a lesson; two position vouchers (expiring Oct 30 05:04 and Oct 31 13:59 ET) remain for the next long on a reclaim.

## Oct 31 to Nov 6, 2026 — the last voucher, and zero

The Oct 30 05:04 ET voucher expired unused. The Oct 31 13:59 voucher went **long 5,000 XLM/USDT at 0.16950 at 14:04 ET** (he watched a basket, landed on XRP, bought XLM). By Nov 6, 01:04 ET XLM printed 0.1535 and the account read **0.00 USDT**: liquidated, the second time in a week after the SOL long on Oct 29. Screenshots: `data/screenshots/BTCC-XLM_2026-10-31_14-04-31_voucher-long-entry.png`, `BTCC-XLM_2026-11-06_00-59-19_1h-after-liquidation.png`, `BTCC-XLM_2026-11-06_01-04-29_15m-account-zero.png`. His words: "the market clearly told me no on BTCC twice now"; the pattern he names is holding losers until the house burns down, and the fix is to honor the pattern tracker and reverse them into winners. No vouchers left; the account is empty. Fortuna's role on BTCC was read-only throughout.
