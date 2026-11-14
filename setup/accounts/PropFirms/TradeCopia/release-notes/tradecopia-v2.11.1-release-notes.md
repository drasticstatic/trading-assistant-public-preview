# What's new in Tradecopia v2.11.1
> https://github.com/tradecopia/tradecopia-desktop/releases

> @kimkong88 released this Sep 18 - 12dab3a

**New: Strategies**. Trade automatically from your TradingView alerts.
  - A strategy receives the alert and places the order on your group's leader account, and your followers copy it exactly as they would any other leader trade.
  - Included with Pro+ and Pro+ Lite.

### **Strategies (*new*)**
- Point a TradingView alert at your strategy's private address and it places that order on the leader account of the group you link it to.
  - Followers copy it like any other leader trade, with your existing group settings applied.
- Included with Pro+ and Pro+ Lite.
  - There is nothing extra to buy.
- Strategies runs on the web app, which stays on so your alerts still arrive when your computer is closed.
  - The desktop app shows what the feature does and points you to it.
- Available to groups whose leader trades at a supported prop firm.
  - The picker shows which groups qualify, and hovering an unavailable one tells you why.
- If a group's leader moves to an unsupported firm, its strategy is unlinked and you are told, so an alert is never routed somewhere it should not go.
- When you build the alert, use the exact contract symbol your broker uses (for example MESM6). TradingView's {{ticker}} variable sends a continuous-chart symbol such as MES1!, which brokers do not accept.
- A short tutorial video sits in the help modal's How it works tab.
- Take profit and stop loss on strategies are marked Coming soon for now. Alerts that carry bracket fields are rejected up front with a clear reason instead of failing at the broker.
- Alerts with a missing or invalid field (no contract symbol, bad quantity, and so on) are rejected when they arrive, with a plain-language reason in the Signals table.
- Rejection reasons in the Signals table, the Copy Trade detail, and notifications are now plain sentences instead of raw broker text or error codes.
- The help modal's platform matrix now says Tradovate bracket levels must be absolute prices.

### Risk Management
- The web Event Scheduler has a Delete All Expired Events action in the table's menu (top right), so a long list of past one-time events clears in one step.
  - Recurring events are never swept, and the confirmation tells you how many will be removed.

### Other improvements
- Assorted stability and UX polish across the app.

### Webhook Walkthrough:
https://www.youtube.com/watch?v=YKLbgSroXbk