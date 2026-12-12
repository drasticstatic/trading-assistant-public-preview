# TMAde Chrome Extension - MyFundedPerps

## How to use the TMADE x My Funded Perps Hub

1. First-time setup
• Nothing to register: your active accounts come straight from MyFundedPerps. Copying is done by MyFundedPerps' own copy trader, on its servers, so it keeps going even with this tab closed. The hub's groups are the groups on MyFundedPerps' Copy Trading page: change one in either place and the other follows.

2. Copy groups
• Each group has one leader and up to 20 followers. Trades you place on a leader are copied to that group's followers only.
• + New group creates a group; Rename names it. Click a group's name to expand or collapse it.
• The group line shows the leader - number of followers, account count, total balance and total live P&L.
• ON / OFF switches one group without affecting the others.
• Select all / Deselect all tick or untick every free account in that group.
• An account can only be in one group. Move accounts between groups only when they have no open trade:
MyFundedPerps cancels open orders on an account when it starts following.

3. Arming and trading
• Click OFF • click to arm to start copying (Alt+Shift+A). It turns green: ARMED V. Each follower should say ready.
• Trade normally in MyFundedPerps on a leader account.
Opens, adds, closes and TP/SL changes are copied by MyFundedPerps in about half a second.
• A follower only trades through its lead: MyFundedPerps may refuse orders placed on a follower directly.
• Fit to available margin (recommended): MyFundedPerps copies the lead's size x the multiplier. With this on, a follower with less balance than its lead copies at a smaller multiplier (its share of the lead's balance), so any order the lead can afford fits it too. A follower with the same or more balance copies at your multiplier. The hub only changes it while both accounts are flat, and the row shows it ("fits x0.95"). The 80% slider on MyFundedPerps' Copy Trading page is only a preview: it doesn't change what gets copied.
• * multiplier on each row sizes that account (x1 = same size as the leader). MyFundedPerps allows x0.1 to x2.
• Break-even (tick Show break-even): where each account can close and lose nothing after the fee on the way in and on the way out, plus a slippage buffer (Setup). By default it shows as profit: the open P&L MyFundedPerps will show at that point, so closing at that P&L is a true break-even. Pick Profit, Price or Both under Break-even shows in o Settings.
It shows on every account and as a yellow line on the chart.
Leverage doesn't change it: fees are charged on the full position value.

4. Closing
• Close on a row closes only that account.
• Flatten group closes one group. FLATTEN ALL (Alt+Shift+F) closes every account in the hub and cancels every unfilled order: leaders first (MyFundedPerps closes their followers with them), then every account is swept, with a second check a moment later. You're warned if anything couldn't be closed.
• Locks (in the panel) lock you out of buying accounts (Get Funded) or out of opening trades, on all accounts or one at a time, for 1, 3, 6 or 8 hours, until the end of the day, or until a date and time you pick. A lock can't be undone or shortened.
The buttons show a countdown and can't be clicked, new orders from a locked account are blocked wherever they come from, and a locked follower is taken off its copy group until the lock ends. Closing positions, stops/targets and payouts still work.
• Closing a leader closes its group's followers too.

5. Balances and P&L
Each account shows its balance and its P&L against its starting size, plus its live open P&L in green or red while it's in a trade.

6. Payouts
• Payouts are coming soon. Request payouts on MyFundedPerps for now.

7. Evaluations
• When an account passes or breaches, MyFundedPerps closes its followers' positions and stops that group; the hub shows it and only that group is affected.

8. Panel
• Drag the header to move it; drag any edge or corner to resize it.
• X hides it (copying keeps going on MyFundedPerps). Bring it back with the extension's toolbar icon or Alt+Shift+V.
• o Settings (next to ?) changes the panel's language, colors and how break-even is shown.
• If something doesn't look right, open Setup → Copy debug report and send it for help. Logins and tokens are removed from it.

9. Creator code DROOBY
• When you buy an account (MyFundedPerps' checkout), the hub asks whether to use the developer's creator code DROOBY. You get a discount and the developer earns a referral commission, which helps keep this extension free. It's only used if you say yes, never replaces a code you typed, and you can choose Ask each time, Always use or Off in o Settings.

10. Shortcuts on MyFundedPerps' screen
• A small $ button next to Take Profit / Stop Loss holds your
TP/SL presets: dollar amounts for Take Profit and Stop Loss (Gain / Loss). Use fills them in, and * fills one in automatically for every new Market or Limit order. TP/SL is switched on in $ every time (untick it for one order and it stays off for that order). When Gain and Loss are empty, the $ glows: click it.
When an account can pay out, a Payout button appears at the top. Both can be switched off in Settings.

11.  Order panel & chart lines
• Your order shows on the chart as you set it up: the limit
entry, TP +$ and SL -$ (dashed = not placed yet). Drag any
line and the form follows; the $ updates as you drag.
• Moving the limit keeps TP and SL where they are. x on a not-yet-placed limit clears it and goes back to Market. Click the entry label to switch Buy / Sell.
• The chart's + button sets a limit at that price (Buy below the market, Sell above).
• A buy limit above the price (or sell limit below) turns orange with a warning: it would fill straight away.
• Leverage (the 40x button at the top of the form) is set to the market's maximum the first time you open each market, so the size slider is the only thing to think about. Change it yourself and it stays as you set it (* Settings to turn off).
• New order forms start at 15% size so TP / SL always show (change or turn off in @ Settings). At 0% a small note above the size slider reminds you to size up.
• TP/SL missing? J Insert TP/SL brackets (under the order button) turns TP/SL on and puts your * $ preset back, then drag the lines to adjust.
• % presets are a % of your drawdown left, put in as exact
dollars (10 = 10% of the room the MAX LOSS LIMIT line
shows).
• Drag TP / SL to a level and they stay there: change the size and the $ amounts go up and down instead, so you can plan a trade around levels. Moving a limit's entry keeps them there too.
• MyFundedPerps' Gain and Loss are net of fees, so the lines sit where the $ you set is what you actually make or lose.

12. Tradermade indicators
• The chart's Indicators window → TRADERMADE
INDICATORS: Boxes, Core, MTF FVG, VP, VD, Lunch Box ITMADE] and Bubbles [MADE]. Eye, gear and trash work like any indicator.
• A thin dark-red dotted MAX LOSS LIMIT line shows where the account you're looking at would hit its loss floor (MyFundedPerps' daily loss or max drawdown floor, whichever is closer), counting open P&L.
• Your TMADE indicators follow you when you switch markets (@ Settings to turn off).

#### Not an official MyFundedPerps product. This is a community tool built by community members, in partnership with Tradermade. It is not made, supported or endorsed by MyFundedPerps as an official product.

#### Disclaimer. Use this tool at your own risk. Trading involves risk of loss. You alone are responsible for every trade, gain and loss made with it; no one else, including its creators, Tradermade or MyFundedPerps, is responsible for any outcome. It's provided free, as-is, for anyone to experiment with, with no guarantee that it will work as expected. Always check your positions in MyFundedPerps.
