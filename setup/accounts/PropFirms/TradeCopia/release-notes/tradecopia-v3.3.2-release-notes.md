# What's new in Tradecopia v3.3.2
> https://github.com/tradecopia/tradecopia-desktop/releases

> @austin-tradecopia released this last week - 12dab3a

- New (*Beta*): **Alpha Trader.** Connect your Alpha Trader accounts and copy them with your futures accounts.
- **Stop limit orders on the Trade page**. Place a stop limit from the Stop tab on Tradovate, Rithmic, Alpha Trader, ProjectX, Hyperprop and Volumetrica accounts.
  - Your followers copy it like any other stop limit from a leader. (Web only)

## Alpha Trader (*Beta*)
- Connect with the API key Alpha Futures gives you for Alpha Trader. One key connects every Alpha Trader account you hold.
  - DeepCharts accounts still connect through Volumetrica.
- An Alpha Trader account can lead a copy group or follow a futures leader.
- Trade Alpha Trader accounts on the Trade page.
  - The chart comes from your ProjectX or Rithmic market data.
- Lead a TradingView strategy from an Alpha Trader account.
- Account rules fill in from Alpha Futures.

## Trade page (*Beta*)
- Stop limit orders: Tradovate, Rithmic and Alpha Trader hold the stop limit at the broker. ProjectX, Hyperprop and Volumetrica can't hold a stop limit, so Tradecopia holds it for you.
  - When the market trades at your stop, Tradecopia sends your limit order. Until then the order shows as Suspended. (Web only)
- A stop limit Tradecopia holds is cancelled if your market data or connection drops, even briefly, or when you disconnect.
  - You're told why each time. Picking Market Data None or a perps data source also cancels it, but you're asked first.
  - Switching to another futures source keeps it at the same price.
  - Logging out of the web app or closing the browser keeps it.
- The info icon next to Stop Limit Price explains how it works on your broker.
- Dragging the chart up or down now moves the price range instead of rescaling it.
- Changing the interval resets the price scale to automatic.

## Other improvements
- Assorted stability and UX polish across the app.
