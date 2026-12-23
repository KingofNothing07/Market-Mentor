# Market Scout

**A structured stock-scouting skill for traders.**

Market Scout runs a four-gate process on US stocks (and a crypto path) and returns ranked candidates, target cards, clock-window odds, squeeze ratings, and back-tests. Every run starts with questions so the scout matches your stance, style, and size. It is research and education only — not financial advice.

Drop the skill into any AI that accepts custom instructions or skill files. Live web data is required for real runs.

---

## What it does

1. **Gate 1 — Dip filter**  
   Finds stocks that have dipped from a swing high inside a rising trend. Checks pivot, depth, trend leg, support, and decay ratio.

2. **Gate 2 — Financial reports**  
   Pulls short interest and year-over-year statement tests. EDGAR is used to confirm borderline figures. (Optional on custom scouts; lighter on day-trade clocks.)

3. **Gate 3 — Deal / EPS / dividend checks**  
   Looks for cash deals, EPS surprises, and dividend strength. Scores mEPS and mDividend.

4. **Gate 4 — FTP entry cut**  
   Calculates the final target price, rolling M (dividend + EPS + Nr), entry cut, and report hold. Ranks by signed gap. A stop is only added if you set one.

After the gates it can build:

- Ranked Gate 4 tables
- MFTP (modified fair trading value) target cards (eval table, inputs, true M breakdown, advice paragraph)
- Clock-window odds
- Squeeze ratings
- Back-tests
- Crypto targets

---

## How to use it

Start with any of these (or similar wording):

- “Run Market Scout”
- “Scout stocks”
- “Bullish scout”
- “Bearish scout”
- “Eval AAPL”
- “Target NVDA”
- “Squeeze scout”
- “Crypto target BTC”
- “Back-test a scout”

The skill asks stance, style, size, and clock before it runs. You can also give a custom door (sector, price range, market-cap band, or your own list).

**Named eval** — one or two tickers. Gates are computed for the card and failed checks appear as flags.  
**Auto-scout** — full four-gate run on a universe.  
**Custom scout** — your limits filter the universe; Gate 2 only if you ask for it.

---

## Hard rules (built in)

- Live web data is required. With none, it stops and offers manual mode (you paste prices and filing figures). It never fills a number from memory.
- It never places orders. All live runs are read-only.
- Every Gate 4 table, eval card, and custom-scout table carries a short disclaimer.
- Results are model estimates from prices and reports available at the time. Re-check when news or filings change.

---

## Status

Release candidate (beta). The Gate 1 dip filter and FTP equations have been back-tested on one year of S&P 500 bars only, without short-interest history. Value dips beat the field but not at a statistically reliable level. Treat results as research and keep your own forward ledger.

---

## Files

| File | What it is |
|------|------------|
| [`Market_Scout.md`](Market_Scout.md) | Full skill (v2.0). Copy into your AI’s skill folder, system prompt, or project knowledge. |
| [`LICENSE`](LICENSE) | MIT License. |

---

## Disclaimer

Research and education only. Not financial advice, a recommendation to buy or sell, or a guarantee of gains. Markets involve risk of loss. Do your own due diligence, verify units and results, and trade only capital you can afford to lose. Model results are not indicative of future results. The author is not responsible for trading decisions or losses.

---

*Four gates. Ranked cards. Your decisions.*
