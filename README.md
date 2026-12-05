# Trading AI Scanner (Android Studio)

Starter project for an Android demo app with a dark/green trading interface.
It reads public Binance 24-hour ticker data for BTCUSDT and ETHUSDT every 10 seconds.
The BUY/SELL buttons only change a local demo balance; they never send orders.

## Build an APK
1. Install Android Studio on a computer.
2. Open this folder as an existing project.
3. Allow Gradle to sync and install the required Android SDK (API 35).
4. Use Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Android Studio will show the generated APK location.

## Important limitations
- This is a starter version, not a finished or validated trading system.
- The current signal is WAIT. RSI is intentionally not calculated yet because the app currently fetches ticker data, not candle history.
- No real deposits, withdrawals, API keys, or live orders are supported.
- Public API availability can vary by region/network. Do not enter exchange passwords or API keys.
