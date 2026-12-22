# Cookie Trade Analyzer

Privacy-first, offline closed-trade analytics. Version 0.2.1 (English).

A small, dependency-free HTML application for reviewing completed trades from a UTF-8 CSV. No account, backend or uploads are required. The app processes input in the browser.

## Quick start

1. Download or clone this repository and open `CookieTrade.html` in a desktop browser.
2. Choose **Load demo** to try synthetic data, or use `CookieTrade_Template.csv` to format your own data.
3. The CSV template is header-only. Add only your own completed trades. Choose a CSV or paste it, then select **Analyze pasted data**. The sample rows below and **Load demo** are fictional and should not be mixed with your trades.
4. Export the symbol summary or print/save your report as PDF.

See [START_HERE.txt](START_HERE.txt) for definitions and [TEST_REPORT.txt](TEST_REPORT.txt) for the test scope.

## CSV schema

```csv
symbol,open_date,close_date,gross_pnl,fees
AAA,2026-01-01,2026-01-03,500,20
BBB,2026-01-02,2026-01-05,-200,10
```

Use one completed trade per row, one currency throughout, ISO calendar dates, and nonnegative fees. The example is synthetic.

## Features and limitations

- Net realized P/L, win rate, profit factor, average holding days, recorded fees and breakeven count.
- Cumulative realized P/L by closing date and per-symbol statistics.
- No brokerage integration, order placement, open-position analysis, true account equity or account drawdown. Does not match executions, remove duplicates, convert currencies, or import Excel directly.
- No proprietary trading strategies, private transaction records, or credentials are included.
- Verify inputs and outputs independently; this is a research and review tool, not investment advice.

## Changes in 0.2.1

Both CSV templates now contain only the header. Synthetic example rows are available separately via **Load demo**. This avoids accidentally counting example trades when adding real rows.

## License

[MIT](LICENSE.txt).
