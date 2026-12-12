# TMAde Chrome Extension - VestMarkets

## How to use the Tradermade Vest Account Hub

1. First-time setup (important)
In Vest, switch to each of your accounts once using Vest's account dropdown, with this panel open. That's how the hub learns each account's ID and real name, and it remembers them from then on.
• You only need to do this once per account.
• New accounts: when you get a new account it may appear as "New 5k • xxxx". Switch to it in Vest once. When its name changes to its proper name (e.g. "Account 72"), it's registered.
• Renamed an account in Vest? The hub picks up the new name straight away.

2. Copy groups
• Each group has one leader and any number of followers. Trades you place on a leader are copied to that group's followers only.
• + New group creates a group; Rename names it. Click a group's name to expand or collapse it.
• The group line shows the leader → number of followers, account count, total balance and total live P&L.
• ON / OFF switches one group without affecting the others.
• Select all / Deselect all tick or untick every free account in that group.
• An account can only be in one group. Move accounts between groups only when they have no open trade.

3. Arming and trading
• Click OFF • click to arm to start copying (Alt+Shift+A). It turns green: ARMED v. Each follower should say ready.
• Trade normally in Vest on a leader account. Opens, adds, partial closes, closes and TP/SL changes are copied in about a quarter of a second.
• Limit orders copy as limits at the same price. Cancelling one on the leader cancels the followers' copies. If the leader closes while a follower's copy never filled, that copy is cancelled so it can't fill later on its own.
• Followers ticked during a trade join on the leader's next trade, not the current one.
• * multiplier on each row sizes that account (x1 = same size as the leader).
• Fit to available margin (recommended): if a follower can't afford the full size, it opens the largest size it can.
• The hub keeps every follower's TP/SL matched to its leader automatically, and re-arms itself if the page reloads mid-session.
• Break-even (tick Show break-even): where each account can close and lose nothing after Vest's fee on the way in and on the way out, plus a slippage buffer (Setup). By default it shows as profit: the open P&L Vest will show at that point (e.g. +$12.23), so closing at that P&L is a true break-even. Pick Profit, Price or Both under Break-even shows at the top of this screen. It shows on every account and as a yellow line on Vest's chart. Leverage doesn't change it: fees are charged on the full position value.

4. Closing
• Close on a row closes only that account.
• Flatten group closes one group and cancels every unfilled order on every account in it. FLATTEN ALL (Alt+Shift+F) closes every group and cancels every unfilled order (limits included) on every account in the hub: leaders, followers and unticked accounts. A second check a moment later catches any order that landed mid-flatten, and you're warned if one couldn't be cancelled.
• Locks (in the panel) lock you out of buying accounts (Vest's Get Funds) or out of opening trades, on all accounts or one at a time, for 1, 3, 6 or 8 hours, until the end of the day, or until a date and time you pick. A lock can't be undone or shortened. Get Funds and Buy/Sell show a countdown and can't be clicked, and new orders from a locked account are blocked wherever they come from, the copier included. Closing positions, stops/targets and payouts still work.
• Closing a leader in Vest closes its group's followers too.

5. Balances and P&L
Each account shows its balance, plus its live open P&L in green or red while it's in a trade.

6. Payouts
• Payouts shows what each funded account can pay out, after Vest's split (what you actually receive).
• Payout on a row, or Payout all, requests 100% of the profit to your main Vest account. You always confirm first.
• Payout history shows what you received per day; click a day for details. Export CSV downloads every payout.

7. Evaluations
If an eval passes, it's unticked (tick it again for the next stage). If an account breaches, it's removed automatically. Either way, only its own group is affected.

8. Panel
• Drag the header to move it; drag any edge or corner to resize it.
• X hides it (it keeps working if armed). Bring it back with the extension's toolbar icon or Alt+Shift+V. o @ Settings (next to ?) changes the panel's language, colors and how break-even is shown, and the creator code prompt.
• If something doesn't look right, open Setup → Copy debug report and send it for help. Logins and tokens are removed from it.

9. Creator code DROOBY
When you shop for an account, the hub asks whether to use the developer's creator code DROOBY. You get a discount and the developer earns a referral commission, which helps keep this extension free. It's only used if you say yes, never replaces a code you typed, and you can choose Ask each time, Always use or Off in o Settings.

10. Shortcuts on Vest's screen
A small o button next to Vest's TP/SL switch holds your TP/SL presets: dollar amounts for Take Profit and Stop Loss. Use fills them in, and * fills one in automatically for every new Market or Limit order. You can also have TP/SL switched on in In $ mode every time. When an account can pay out, a Payout button appears at the top with each account's amount and one click to request them all. Both can be switched off in o Settings.

11. Tradermade indicators
• Vest's Indicators window → TRADERMADE INDICATORS: Boxes, Core, MT FVG, VP, VD, Lunch Box [TMADE] and Bubbles [TMADE]. Eye, gear and trash work like any indicator.
• Core [TMADE]: day / week / month levels come from Vest's own D / W / M candles, so they're right on any timeframe. A short "Loading Core [TMADE]..." badge shows while it loads; leave the chart alone until it says Ready. Asia / London / NY highs, lows and boxes appear once that session has closed, not while it's trading.
• Boxes [TMADE]: pick the session from the shortcut list. Candle-body high/low is off by default (switch it on in Inputs).
• MTF FVG [TMADE]: higher-timeframe gaps use that timeframe's real candles, so a 5m gap looks the same on the 1m chart. Pick box, border and label colours in its Style tab (colour swatches, no hex codes).
• Lunch Box [MADE] (optional): the 12:00-13:00 ET lunch range with its 50% and 25/75% levels, the first sweep marked with an invalidation line.
• Your TMADE indicators follow you when you switch markets (@ Settings to turn off).

12. Order panel & chart lines
• Buy / Sell sits above Market / Limit; Place order replaces Vest's two buttons.
• Your order shows on the chart: entry, TP +$ and SL -$ (dashed = not placed yet). Drag any line and the panel follows; the $ updates as you drag.
• Moving the limit keeps TP and SL where they are. x on a not-yet-placed limit clears it and goes back to Market.
• The chart's + button sets a limit at that price.
• Safety: a buy limit above the price (or sell limit below) is blocked, prices are rounded to the market's step, and the order only counts once Vest has sent it.
• New order forms start at 15% size so TP / SL always show (change or turn off in & Settings). At 0% a small note reminds you to size up.
• TP/SL missing? J Insert TP/SL brackets (under Place order) turns TP/SL on and puts your * $ preset back, then drag the lines to adjust.
• In % presets are a % of your drawdown left, put in as exact dollars (10 = 10% of the MAX LOSS LIMIT amount). Empty TP/SL makes the In $ / In % button glow green: click it. J Insert
TP/SL brackets only shows while a box is empty.
• Trading locks cover Place order too, with the time left on it.
• A thin dark-red dotted MAX LOSS LIMIT line shows where the account would hit its drawdown floor (starting size - max drawdown), counting your profit: $20 up with a $300
drawdown = $320 of room.
• Placed orders: drag them on the chart to move them. Line thickness and all of this can be changed in a Settings.

#### Not an official Vest product. This is a community tool built by community members, in partnership with Tradermade. It is not made, supported or endorsed by Vest as an official product.

#### Disclaimer. Use this tool at your own risk. Trading involves risk of loss. You alone are responsible for every trade, gain and loss made with it; no one else, including its creators, Tradermade or Vest, is responsible for any outcome. It's provided free, as-is, for anyone to experiment with, with no guarantee that it will work as expected. Always check your positions in Vest.