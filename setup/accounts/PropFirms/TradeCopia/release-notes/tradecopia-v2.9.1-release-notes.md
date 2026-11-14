# What's new in Tradecopia v2.10.0
> https://github.com/tradecopia/tradecopia-desktop/releases

> @kimkong88 released this Aug 26 - 12dab3a

- **Graph view for Copy Trade**.
  - See a group as a diagram instead of a table: group, leader, and followers on a pan and zoom canvas, with broker, connection state, positions, and live P&L on every card.
    - Built for the moment a table stops being able to answer "which followers actually took that order?"
- **Positions and Orders in the bottom dock**.
  - Every open position and working order across all your accounts, in one place, with Flatten All and Cancel All.
    - No more expanding a group to find the account row.
- **Test Copy Trading**.
  - One click places a real test order on your leader, watches it replicate to each follower, cancels it, and reports what happened.
    - Prove a group is wired up correctly before it matters.
- **Rejections are no longer silent**.
  - When a broker refuses a follower order, you now get an alert on desktop and web carrying the broker's own message, instead of the order quietly never arriving.

## Copy Trade
- New graph view, opened from the Copy Trade page: drag cards to arrange them and the layout is remembered, hover a group to isolate it, double-click to zoom to it, and use the minimap on large set-ups.
  - Click a card's positions to open a panel where you can close an individual leg.
- New Test Copy Trading action in the group menu.
  - It shows exactly what each follower should receive (symbol translated, your scale applied) and asks you to confirm before anything is placed.
  - The order is priced far from the market so it rests rather than fills, and it refuses to run unless every account in the group is flat, so the result is never ambiguous.
- Broker order rejections are now surfaced on every platform, including failures that happen at the moment of placing, with the broker's message rather than an internal category code.
- Fixed a bracket modify on Rithmic (a cancel and replace) being read as a cancellation and flattening your followers mid-trade.
- Fixed a stop-entry strategy where all followers were rejected reporting nothing at all, so the position gap went unnoticed until the trade had closed.

## Positions and Orders (bottom dock)
- The bottom dock gains Positions and Orders tabs alongside Log, filterable by group and order status.
  - Flatten All and Cancel All respect your filters and confirm before acting, and partial results are reported honestly.

## Prop Firm
- Distance to Drawdown on Rithmic and ProjectX now tracks both an intraday and an end-of-day peak, and is capped at your max loss, fixing a stale peak after a cold start that overstated how much room you had.
  - The override modal now shows the live trailed floor rather than a stale value.
- Account Attributes no longer shows "No presets" for a catalogued firm for the rest of the session because one catalogue fetch failed.
- Manual prop-firm accounts can be marked passed or blown, and can take transactions, again.

## Risk Management
- Accounts that cannot be flattened (disconnected, or no longer supported) are now reported as their own category instead of counting as a failed flatten, so a group edit or disconnect is no longer blocked by them.
- The flatten-first prompt no longer reports live working orders that do not exist for busted Rithmic accounts.

## Dashboard
- Fixed the Market Session countdown sitting frozen when the page first loaded.

## Support
- The "?" icon in the top bar now opens the documentation site directly, and the support launcher is draggable and stays where you put it.

## Other improvements
- Logging out of the desktop app now stops order replication.
- Fixed dropdowns, menus, and the guided tour misplacing when table density is not 100%.
- Assorted stability, layout, and UX polish across the app.
