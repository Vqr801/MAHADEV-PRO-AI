# MAHADEV PRO AI

A separate installable PWA based on the MAHADEV AI TRADER V58 analysis interface.

## Data source
- Twelve Data is selected automatically when a Twelve Data API key is entered.
- BiQuote Free is used automatically when the API key field is left empty.
- BiQuote REST OHLC candles are requested as 1-minute bars; only closed bars are passed to the existing analysis engine.

## Auto scan
Selectable scan cadence: 15, 30 or 45 seconds. The scan interval controls how often the app checks for updated market data; it does not make the underlying market feed publish new candles faster.

## Deploy
GitHub Pages: Settings → Pages → Deploy from a branch → main → / (root).

Educational analysis only. Scores are not calibrated win probabilities and do not guarantee trading results.