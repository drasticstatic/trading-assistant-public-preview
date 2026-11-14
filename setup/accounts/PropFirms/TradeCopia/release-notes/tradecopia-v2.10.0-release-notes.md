# What's new in Tradecopia v2.10.0
> https://github.com/tradecopia/tradecopia-desktop/releases

> @kimkong88 released this Sep 4 - 12dab3a

- **Trailing stops** now copy to followers.
  - A leader's trailing stop replicates across Rithmic, Tradovate, and ProjectX as Replicate-at-Fill: followers enter when the leader's entry fills and exit when the trailing stop or take-profit fires.
- **Refresh accounts** without reconnecting.
  - A new Refresh action pulls in accounts your broker issued after you connected (a new eval, a reset), no disconnect and reconnect cycle required.
- **Live ProjectX** accounts.
  - Live ProjectX accounts can now be added to Copy Trade, behind an updated consent that states plainly that live ProjectX is unverified.

## Copy Trade
- Trailing stops replicate on all three brokers. Attaching a trailing stop to a bracket that is already live mirrors to followers too, and the behavior survives an app restart mid-trade.
- Fixed orders with a GTD (Good-Till-Date) expiry, as some platforms like TradingView send, silently failing to replicate to Tradovate followers.
  - They now copy as Day orders, and broker rejections are shown instead of swallowed.

## Connections
- The new Refresh action and the regular sync now reconcile accounts the same way, so both leave the same result.
  - A broker renaming an account no longer silently deletes that account's copy-trade configuration.
- A connection attempt that fails partway no longer leaves a half-connected client behind, which on Rithmic could hold your session slot and block logging back in.

## Risk Management
- Lock durations are entered as hours and minutes instead of decimal hours, everywhere a lock is set.

## Web
- Adding a Tradovate connection on web no longer gets stuck at "Waiting to authorize" when the authorization actually succeeded.

## Other improvements
- The ProjectX help matrix now correctly describes Auto-OCO brackets as arming at fill, not at submit.
- Assorted stability and UX polish across the app.
