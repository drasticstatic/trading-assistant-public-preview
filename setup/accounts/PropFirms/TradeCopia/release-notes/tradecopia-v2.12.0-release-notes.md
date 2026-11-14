# What's new in Tradecopia v2.12.0
> https://github.com/tradecopia/tradecopia-desktop/releases

> @kimkong88 released this Sep 22 - 12dab3a

## Ready for the Tradovate server move
>Tradovate is moving accounts to new servers as part of its NinjaTrader changeover, starting October 3.

The app now uses the server addresses Tradovate assigns to your account and follows a moved account on its own, so your Tradovate connections keep working through the move with nothing to do on your side.

### Connections
- Tradovate: the app connects to the addresses Tradovate gives it and follows an account to its new server automatically. If a saved address stops answering, the app falls back to the standard one and learns the right address again.

### Reliability
- If a page hits an error it cannot recover from, you now see a clear error screen with a Reload button instead of a page that only half works. The error is written to the app log, so Send Logs includes it.

### Other improvements
- Assorted stability and UX polish.

<hr>
<br>

❗ We will keep monitoring Tradovate connections, if your Tradovate connections stop working after Oct 3, please use this version

❗ For users who still prefer using our version 1:
https://github.com/tradecopia/tradecopia-desktop/releases?page=2#release-v1.39.0
