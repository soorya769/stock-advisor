# Stock Advisor – iPhone MVP

## What works in this first version
- Mobile-friendly web app layout for iPhone.
- Local watchlist.
- Local portfolio tracker with manual latest prices and P&L.
- CSV-based technical analysis: SMA 20/50, RSI 14, EMA-based MACD approximation, and an explainable rule score.
- Export and clear locally stored data.
- PWA manifest and service worker for install/offline shell when hosted over HTTPS.

## Important limitation
This MVP does NOT fetch live NSE/BSE prices. It does not connect to Groww or place trades. Enter a verified current price manually and upload daily historical data with a `Close` column. Do not treat the heuristic as investment advice.

## Run locally
Open `index.html` in a browser. For PWA install/offline support, host the folder on an HTTPS static host.

## Add to iPhone Home Screen
1. Host the files on an HTTPS static site (for example, a GitHub Pages repository).
2. Open the site in Safari on iPhone.
3. Tap Share -> Add to Home Screen -> Add.
4. Launch from the Home Screen.

## CSV format
Required header: `Date,Close`
Optional: `Open,High,Low,Volume`
Rows should be oldest to newest, one daily trading session per row. At least 30 valid close values are required; 50 or more are recommended.

## Next development stage
Integrate a legitimate free/low-cost market-data source with documented API terms, caching, rate-limit handling, and explicit timestamps. Keep broker credentials out of the frontend. Add fundamental and news data only after source reliability and licensing are checked.
