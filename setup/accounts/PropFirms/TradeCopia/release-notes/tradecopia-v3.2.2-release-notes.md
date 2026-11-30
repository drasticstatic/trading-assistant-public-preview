# What's new in Tradecopia v3.2.2
> https://github.com/tradecopia/tradecopia-desktop/releases

> @austin-tradecopia austin-tradecopia released this 2 days ago - 12dab3a

- **Stop limit orders** in copy trading and strategies. Lead with a stop limit from Tradovate or Rithmic, or send one from a TradingView strategy. Followers whose broker can't hold a stop limit are copied at the leader's fill instead of failing.
- New (*Beta*): **AI Agents**. Connect Claude, ChatGPT, Cursor or another AI agent to your Tradecopia web app and ask it about your accounts, reports and copy groups. (Web only)
- **Open Account from Add Connection**. No login yet for the broker you picked? Buy a prop firm account right from Add Connection with our discount code, then connect it when your login arrives.
- **Floating P&L Banner Mode**. A thin strip that sits over your chart, made for streaming. Turn it on in Theme Studio's Floating P&L step.
- **Past accounts**. An account your broker stops listing (passed or breached), or one from a deleted connection, keeps its history in Reports and the Journal.
- **Keep this computer awake**. A Settings switch stops your computer from sleeping while Tradecopia runs. (Desktop only)

## Stop limit orders
- Tradovate and Rithmic followers get both prices and follow moves and cancels. ProjectX, Hyperprop and Volumetrica followers get a market order at the leader's fill, with take profit and stop at the leader's distances.
- Strategies on Tradovate and Rithmic: price is the limit and stopPrice the trigger.
- Order lists read "Stop Limit".

## AI Agents (*Beta*)
- Find your connector link and setup steps in Settings › AI Agents. Pro+ Lite and Pro+.
- Agents can turn copying on or off, change a multiplier and add to your Journal. Every change is listed in Settings › AI Agents.
- Agents never place or cancel orders, flatten, change risk limits or lock accounts.

## Floating P&L
- Banner Mode shows the logo, Open P&L, and optional Daily P&L, Balance and Accounts. Drag it narrower and Accounts drops first, then Balance, then Daily. Works in every style.
- Add a caption under the logo, such as your X handle or a promo code, up to 25 characters.

## Trade page (*Beta*)
- ProjectX and Rithmic charts offer 1s, 5s, 15s and 30s timeframes.
- The forming candle moves with each live trade.
- The price axis names Bid, Ask and Mark, with optional price lines.

## Copy Trade
- A Mini follower of a micro gold, silver or copper leader (MGC, SIL, MHG) now trades the full-size contract (GC, SI, HG) at the leader's count instead of being skipped.

## Other improvements
- Assorted stability and UX polish across the app.
