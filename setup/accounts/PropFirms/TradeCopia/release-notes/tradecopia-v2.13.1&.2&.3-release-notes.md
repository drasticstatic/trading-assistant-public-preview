# What's new in Tradecopia v2.13.1
> https://github.com/tradecopia/tradecopia-desktop/releases

> @kimkong88 released this Oct 1 - 12dab3a

- New (*Beta*): **Volumetrica**.
  - Connect Volumetrica accounts (the platform used by dxFeed prop firms) as a leader or a follower. Orders, brackets, flatten, risk limits, reports and Strategies all work with it.
- New (*Beta*): C**ontract caps**.
  - Set the most contracts a follower may hold, matching its prop firm's limit. Copied entries are cut down to fit under the cap, and exits never close more than the position holds.
- New (*Beta*): **Drift protection**.
  - A per-group switch that watches for a follower whose position points a different way from its leader's. If it still differs after 5 seconds, and the leader's position is confirmed with the broker, the follower is closed.
- **Strategies**: take profit and stop loss are here.
  - Strategies can now place brackets, using each broker's own brackets on Tradovate and Volumetrica.
- Preview: **Version 3**.
  - A new design for Dashboard, Reports, Journal, Settings and Connections, with report and journal export. Turn it on with the Version 3 preview switch in Settings.

## Version 3 preview
- **Dashboard**:
  - a widget layout with an overview, your accounts and copy groups, a daily goal, a journal streak, market hours, market news, and an economic calendar.
- **Reports**:
  - statistics, a calendar, results by tag, and a trade list.
    - Export a report as a PDF.
- **Journal**:
  - daily notes and trade notes, with tags, templates, favorites and screenshots.
    - Export your journal to CSV, or as a zip that includes screenshots.
    - You can import your existing journal from the classic Reports page, and your classic journal is left unchanged.
- **Connections**:
  - give your accounts nicknames, with a new Add Connection flow and built-in guides.
- **Settings**:
  - profile, preferences, notifications and subscription in one place.

*- The preview is off unless you turn it on, and you can switch back to the classic design at any time*

## Strategies
- Take profit and stop loss are set in ticks. Percent and dollar distances, and stop-limit stop losses, are not available yet.
- Alerts with invalid bracket levels or an invalid entry price are rejected when they arrive, with the reason shown in the Signals table.

## Copy Trade
- Contract caps (*Beta*): set Max Minis and Max Micros for each follower when you create or edit a group.
  - Leave a field empty for no cap.
- A copied entry is cut down to the room left under the follower's cap.
  - An exit never closes more than the follower holds, and resting exit orders shrink as the position gets smaller.
- When a follower is already at its cap, the entry is skipped and you get a Contract Cap Reached notification.
- Group templates save each follower's caps and apply them with the template.

## Other improvements
- Assorted stability and UX polish across the app.

❗FYI, Volumetrica is mainly tested on Deepchart web from prop firms, if you see anomaly, please inform us and we will get it fixed.

<br>

# What's new in Tradecopia v2.13.2

> @kimkong88 kimkong88 released this Oct 9 - 12dab3a

- TopstepX accounts stay connected. When TopstepX sends a "Multiple sessions detected" notice, your account now stays connected and keeps trading. Before, the app marked it disconnected and you had to reconnect by hand.
<br>

# What's new in Tradecopia v2.13.3

> @kimkong88 kimkong88 released this Oct 12 - 12dab3a

- No more antivirus warnings on Windows. Some antivirus programs (Avast, AVG, Avira) flagged the 2.13.2 Windows installer by mistake, because they didn't recognise the newer packaging it used. Nothing in the app changed. The 2.13.3 installer scans clean.
