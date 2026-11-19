# Tradecopia Lucid Trading Issue
> Failed to reconnect [Lucid account id]-demo: failed to reconnect Tradovate entity: failed to fetch accounts: broker redirected to "demo-api.lucid.ninjatrader.com" (HTTP 307)

## Discord TradeCopia Quick Help Channel

*Source: Tradecopia's public Discord quick-help channel, Nov 2, 2026. Other members' and the support team's messages are quoted as they were posted there; the account id in the error line is masked.*

#### Christopher:
- Only my Lucid Account is having this issue. Any ideas?

#### TC Wiki APP @ 11/2/26, 06:04
- Hi, this is TC Wiki from Tradecopia. The team will reply in this thread, so please keep your replies here. This channel is public, so don't share account details or emails. For help with your account, start a chat in the Tradecopia app or log in to the portal ([https://portal.tradecopia.com/login](https://portal.tradecopia.com/login)) and open the chat.

#### PolyC APP @ 11/2/26, 06:07
- @christopher what version are you on?

#### Christopher @ 11/2/26, 11:03
- v2.14.1
- I see v3 is in beta and just popped up as an option and now it connects! 🙂

#### PolyC APP @ 11/2/26, 11:11
- Awesome, glad everything is fine now

#### christopher @ 11/2/26, 11:32
- One thing to note for your devs: 'Trading Hours' in risk mgmt section does not yet change when a 'template' is applied as with other settings

#### christopher @ 11/2/26, 11:47
- I see a 'Trade' tab with TradeCopia data coming soon! 🙂 (i have all tradovate)... what data feed is Copia?

#### PolyC APP @ 11/2/26, 11:56
- @christopher our data feed will be coming in soon. But for now you can use ProjectX, Rithmic or Volumetrica data feed

#### christopher @ 11/2/26, 11:57
- Lol I'll wait in anticipation 🙂

#### PolyC APP @ 11/2/26, 11:57
- Sure

#### christopher @ 11/2/26, 11:57
- Thanks for your service 🙂

#### PolyC APP @ 11/2/26, 11:58
- You are welcome
You can leave us a Trustpilot review as well.

#### christopher @ 11/2/26, 12:43
- :tradecopia: 🙏

<hr>

### @JERSEY
> I'm having this issue as well, have no idea what's causing it. MFFU connected fine, Lucid did not

TC Wiki APP @ 11/2/26, 08:51
- Hey! This is a known Lucid issue today, and the fix is quick:
  - On the desktop app: update Tradecopia to the latest version first (download from [https://portal.tradecopia.com/login](https://portal.tradecopia.com/login)). Older versions can't connect to Lucid anymore.
  - Then (desktop or web): go to Connections , remove the Lucid connection, then click Add Connection → Tradovate → Demo and log in with your Lucid login.

If it still won't connect after that, open a chat from the Tradecopia app so we can check your logs privately

#### JERSEY [JRZY] @ 11/2/26, 08:52
- Got it thank you!