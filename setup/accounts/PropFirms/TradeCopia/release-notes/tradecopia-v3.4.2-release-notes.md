# What's new in Tradecopia v3.4.2
> https://github.com/tradecopia/tradecopia-desktop/releases

@austin-tradecopia released this 19 hours ago - 12dab3a

- **Trade from the desktop app**. On a paid plan, placing and changing orders on the Trade page (the order panel, the chart, dragging orders, take profit and stop loss) now works in the desktop app, not only on the web. A phone linked to your desktop app can place orders from its Trade tab too. On the Free plan, the Trade page can close, cancel and flatten, but not place new orders.
- New (*Beta*): **Vest Markets**. Connect your Vest Markets accounts with the Tradecopia for Vest Chrome extension, then lead or follow copy groups and trade them on the Trade page.
- **Payload Builder**. Build a webhook's TradingView alert message line by line and copy it. Open it from a webhook's menu (Build Alert Message), from Edit Webhook, or from the Create Webhook wizard (Customize).
- **Strategies are now Webhooks**. Same feature and settings, now named after what TradingView calls them.
- **Quick trade bar**. One-click Buy and Sell float on the chart. Drag the bar where you want it, or hide it with its X and turn it back on in Trading Setup.
- **Accounts that start at $0**. Distance to Drawdown now works for Funded and Live accounts that start at $0, with a Floor stops at setting and a drawdown on Live accounts.

## Vest Markets (*Beta*)
- Vest has no public API. The extension pairs with Tradecopia and passes along your Vest session, so keep Vest open in Chrome while you copy. Tradecopia never sees your Vest login.
- A Vest account can lead a copy group or follow one. A Vest follower is copied at the leader's fill, and a leader's reversal leaves it flat.
- Vest followers copy S&P 500, Nasdaq-100, silver, Brent and 8 stocks from leaders on other platforms.
- Trade Vest accounts on the Trade page with Vest's own charts, and see closed trades in Reports.
- Your Vest drawdown limit shows as Distance to Drawdown.
- When Vest refuses an order, you see Vest's reason.

## Trade page (*Beta*)
- Hide the drawing tools rail for a wider chart, and star a drawing tool to pin it to the rail.
- Hold Shift while drawing a trend line to snap it to 45° steps.
- Right-click the price axis or time axis to open its scale menu.
- The time axis shows future times past the live candle.
- The live candle and price lines glide to each new price.
- Order chips on the chart have a solid, easier to read look.
- No ProjectX or Rithmic login yet? The chart shows how to get prices. With both futures and perps accounts, you pick Futures or Perps first.
- When another app takes your ProjectX prices, the chart pauses and says so. Reconnect to take them back.

## Accounts and Copy Trade
- Rithmic Daily P&L now shows after commission on firms that report it before commission, such as Take Profit Trader.
- Turn off Shorten Account Names in Preferences to see full broker account names. Nicknames can be up to 20 characters.
- Drag rows into your own order on every accounts table. Each page keeps its own order.
- Every prop firm shows its logo, and group dialogs filter followers by firm.
- Follower Settings has one filter menu, and the bulk edit row shows only for the followers you tick.
- Lists you reorder can be dragged by finger on phones and tablets.

## AI Agents (*Beta*)
- Agents can now set up risk limits, account locks, scheduled events, webhooks and prop firm records. (Web only)

## Other improvements
- Assorted stability and UX polish across the app.
