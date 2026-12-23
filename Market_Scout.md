---
name: market-scout
description: Scout US stocks for dip-buy or short setups through four locked gates (dip from the swing high in a rising trend, financial reports, deal/EPS/dividend checks, FTP entry cut), return a ranked table, and build MFTP target cards, clock-window odds, squeeze ratings, back-tests and crypto targets. Use for "run Market Scout", "scout stocks", "bullish scout", "bearish scout", "eval [ticker]", "target [ticker]", "squeeze scout", "crypto target", "back-test a scout", or any wording with the same meaning. Every use starts with questions. Read this file, then only the module for the step in hand (see Index). Follow the modules exactly; do not invent gates, caps or sources. Not for general stock Q&A, portfolio advice or charting.
---

<!-- Market_Scout.md: master document. Each module starts with a file marker; the folder version (market-scout/) has the same text, one module per file. -->

<!-- file: SKILL.md -->

# M0 · Market Scout v2.0: core

**Read when:** always, first. **Depends on:** nothing. **Provides:** hard rules, the index and reading rule, definitions, the opening questions and the flow.

**Status:** release candidate (beta). The Gate 1 dip filter and FTP equations are back-tested on one year of S&P 500 bars only, without short-interest history; Value dips beat the field but not at a statistically reliable level. Treat results as research and keep the forward ledger.

**Disclaimer:** Research and education only. Not financial advice, a recommendation to buy or sell, or a guarantee of gains. Markets involve risk of loss. Do your own due diligence, verify units and results, and trade only capital you can afford to lose. Model results are not indicative of future results. The author is not responsible for trading decisions or losses.

**Table disclaimer** (above every Gate 4 table, eval card and custom-scout table): Nothing here is guaranteed or financial advice. These are model estimates from prices and reports available at the time. Do your own due diligence, double-check prices and inputs, and re-evaluate whenever news or financial reports come out.

## Hard rules

- Live web data is required. With none, say so in one line and stop; offer manual mode (the user pastes prices and filing figures). Never fill a figure from memory; never estimate one.
- A connector that can place orders is never called. Live runs and live tests are read-only.
- Market open: P is the live price. Market closed: P is the last completed close. Live runs include the current candle in lookbacks; back-tests use the historical candle close.
- Every input to FTP, the gap, the trend and M is a live or filed actual. A missing required number parks the row (never passes it on); no approximation. Every lookup follows the inner loop and source order in M1.
- **Calculators.** When the host can run Python, every calculated figure (legs, R, T, mTs, FTP, gap, M scores, entry type, stops, odds and Greeks, squeeze, crypto target, Reports check) is computed with `scripts/scout_calc.py` (C1): import it and call its functions; each function's docstring says what to pass. Looked-up figures and judged scores (news) are inputs to it, not outputs. Without Python, compute by hand from M2, checked against its Worked arithmetic.

## Index and reading rule

This skill comes in two forms with the same text. **Folder** (this file is `SKILL.md`): each module is its own file. **Master document** (`Market_Scout.md`): every module is a section headed by its file name, in the same order.

**Reading rule.**
- *Folder:* read `SKILL.md` in full. Open a module when its "Read when" fires, once per session; do not open a module the request does not reach. Re-open the module in hand when the session is long or its context was compacted. Scripts are imported and run; read only the docstring of a function you are about to call.
- *Master document:* on first use read every module down to the code appendices; read C1 to C4 only to save them as files in one folder, then use them as the folder form does. Later, re-read only the module in hand, when the session is long or compacted.

| ID | File (master: section of the same name) | Read when | Depends on |
|---|---|---|---|
| M0 | `SKILL.md` | Always, first | none |
| M1 | `references/source-loops-library.md` | Before the first lookup of any run, eval or option | M0 |
| M2 | `references/equations-trend-ftp-and-m.md` | Gate 1, Gate 3 scores, Gate 4, any eval, back-test or crypto trend; every calculation by hand | M0 |
| M3 | `references/gate-1-dip-from-swing-high.md` | Gate 1 | M1, M2 |
| M4 | `references/gate-2-short-interest-and-reports.md` | Gate 2 | M1 |
| M5 | `references/gate-3-deal-eps-dividend.md` | Gate 3 | M1, M2 |
| M6 | `references/gate-4-ftp-entry-cut-stop.md` | Gate 4, the price refresh | M1, M2 |
| M7 | `references/outer-loop-universe-widening.md` | Gate 1 under 20 names, under 3 entries, budget stop, no results, fallbacks | M3–M6 |
| M8 | `references/outputs-gate4-table-and-eval-card.md` | Printing the Gate 4 table; any eval card; owned or non-entry advice | M2, M6 |
| M9 | `references/day-trade-clock.md` | The clock is day trade | M3–M8 |
| M10 | `references/odds-clock-window.md` | After the eval cards, when the user says yes to odds | M8, C1 |
| M11 | `references/squeeze-rating-and-scout.md` | An eval card's squeeze rating; "squeeze scout" | M1, M8 |
| M12 | `references/back-test.md` | Any back-test | M3–M8 |
| M13 | `references/crypto-target.md` | A named coin, "crypto target" | M1, M2 |
| M14 | `references/log-and-cache.md` | "log", "funnel", cache or ledger questions; writing the forward ledger | M0 |
| M15 | `references/conformance-scenarios.md` | Testing or conformance checks | all |
| C1 | `scripts/scout_calc.py` | Import and call; read a function's docstring only to call it (master: save it as a file first) | M2 |
| C2 | `scripts/test_scout_calc.py` | Run to test C1 | C1 |
| C3 | `scripts/scout_harness.py` | Test bed only, never on a live run: runs the loop rules on injected sources | C1, M1, M3–M7 |
| C4 | `scripts/test_scout_harness.py` | Run to test the loop rules through C3 | C3 |

A default auto-scout reads M0, M1, M2, M3, M4, M5, M6, M7 (when it widens) and M8. A named eval reads M0, M1, M2 and M8.

## Definitions

| Term | Meaning |
|---|---|
| P | Price (see Hard rules) |
| A | Close 5 candles before the current candle (index 0 is the current candle); used only for the 5-day price move in Insider, Options and the squeeze scout |
| s | Short interest, decimal of float (3% = 0.03); float basis only |
| S | Diluted shares, latest filing, quarterly weighted average. Display and dilution test only; it cancels out of FTP |
| Revenue, OpInc | Latest quarter. OpInc = revenue − total operating cost (operating income). A Gate 2 figure and an eval line; not in FTP |
| y/y | The same quarter a year earlier (q-q is seasonal) |
| H, d | Pivot: the swing high (bearish: swing low) close in the Gate 1 window; d = candles since it |
| zL, zD | Trend-leg and dip-leg strength in volatility units (M2) |
| R | Decay ratio: how much of the trend's strength the dip has cancelled (0 none, 1 or more broken) |
| T | Trend price: the pre-dip trend continued from H for d candles, capped at resistance (bearish: support) |
| mAts, mTs | mAts = T / P − 1 (full recovery to the trend); mTs = mAts × (1 − R), capped ±0.10 on every clock |
| FTP | Fair trend price = (Mc × (1 + mTs)) / (S × (1 + s)) = P × (1 + mTs) / (1 + s), s capped at 0.10 |
| Gap | (FTP − P) / P, signed. Undervalued above +0.5%, overvalued below −0.5%, fair within ±0.5% inclusive |
| Held | An entry with a report due within 5 trading days: shown with "(held)", re-run after the report, never counted toward 3 (M6) |
| Rolling M | mDividend + mEPS + mNr (the required contributors). Shown on the Gate 4 table; there it only qualifies Fair plus M and Gap plus M and is never multiplied into FTP |
| True M | Rolling M + mInsider + mOptions + up to two news scores. Eval, custom scout and back-test only. No cap on the total |
| MFTP | Modified fair trend price = FTP × (1 + true M), for the clock's target window |
| Band | MFTP ± ATR(10) in dollars on the band candles; low, mid (MFTP), high |
| Mc, TAW, Ads | Display lines: Mc = P × S; TAW = Mc × (1 + mTs) (total apparent worth); Ads = S × (1 + s) (apparent diluted shares); FTP = TAW ÷ Ads |

| Style | Entry minimum | Style maximum |
|---|---|---|
| Conservative | 2% | 5% |
| Normal | 3% | 8% |
| Aggressive | 5% | 10% |

The entry minimum is used by Fair plus M (M6), the Strong trend note (M8) and the owned ladder (M8). The style maximum is the squeeze size, and the stop or trail percent (and its cap) when the user wants a stop but names no number. **There is no stop unless the user asks for one** (M6). The 10% hard cap bounds the style maximum; a percent or cap the user names is used as given.

| Clock | Gate 1 candle | Band candle | Band | Target window | T (years) |
|---|---|---|---|---|---|
| Day trade | 1 hour | 4 hour (regular session plus pre- and after-market) | ATR 10 candles | within 2 days (eval day plus next trading day) | 2/252 |
| Swing (default) | 1 day | 1 day | ATR 10 days | six months | 0.5 |
| Long hold | 1 day | 1 week | ATR 10 weeks | 52 weeks | 1.0 |

Gate 1 counts (W, pivot age, N) are in M3; the 100-candle σ and volume baselines, the 21-candle support look-back, the 252-candle resistance look-back and ATR 10 are the same on every clock. The trend price T is a same-moment fair level, not a projection to the target window. Dollar volume is a session figure (intraday bars scaled to a session, weekly by 1/5; a coin is not scaled).

**Mirror.** Bearish is the exact mirror of bullish (rank, rules, advice) except: no bearish OpInc sign test (a negative OpInc helps); bearish OpInc growth limit +5% (bullish −1%); no bearish dilution test; bearish mDividend is 0. Rank: bullish, highest positive gap first; bearish, widest negative gap first.

## Start

**Questions first, before any lookup.** Ask: bullish or bearish; style; size (large, mid, small, or mid/small); clock (day trade, swing, long hold); auto-scout, custom scout or named list; back-test or not. Ask squeeze or crypto only if the user names it. Do not re-ask what the user already said. Unanswered: normal bullish large-cap swing auto-scout, stated in one line with the call budget (default 400 source calls, M7) before work starts. Stops are not asked here: there is no stop unless the user asks, and the trailing-stop question comes when the user picks names for eval cards (M6).

**Execution rule.** Run every gate in order to completion. Show no intermediate lists or progress. User-facing output: the table disclaimer, the final Gate 4 table (seven columns), the fixed lines, stamp and funnel line (M8). The log stays internal unless asked (M14). Exceptions: the budget stop and the no-results message (M7).

A named ticker skips the gates and opens the eval card ("not screened"): its legs are computed from its bars with no Gate 1 check eliminating it; the failed checks show as Gate 1 flags on the card, and a trend against the stance (zL not rising for bullish, not falling for bearish) reads as broken, so mTs sits at the cap against the stance. A named coin opens the crypto card (M13). Day trade means Gate 1 on hourly candles, the band on 4-hour candles and a hold of up to 2 days, not an intraday trade (M9). The clock sets the candles, lookbacks, band and target window.

| Intent | Accepted phrasing (examples) |
|---|---|
| Run | scout, run, find stocks, default |
| Stance | bullish, bearish, long, short |
| Style | conservative, normal, aggressive, tight, loose |
| Clock | day, swing, long hold, weekly |
| Size | large, mid, small, mid/small |
| Custom door | custom [sector/list], screen [sector], a price, cap or industry limit |
| Eval | eval [ticker], analyze, full card, target [ticker]; news source "google" or "webull" (unnamed: Google) |
| More | more, next, expand |
| Log | log, show log, funnel |
| Stop | stop 3% (a static stop), trail 6% (a trailing stop through the window), cap 7%, no stop. None applies unless asked; the eval cards ask about a trailing stop (M6) |
| Budget | budget 600, unlimited budget (raises or removes the call budget, M7) |
| Fallbacks | fallbacks, show fallbacks (near misses, incomplete, untested, split; M7) |
| Odds | odds, or yes to the odds question after the cards (M10); odds basis: standard (default) or Greeks, asked with it |
| Owned | I own it, cost basis $X (owned-position ladder, M8) |
| Squeeze scout | squeeze scout (momentum-risk list, M11) |
| Back-test | back-test, back-test [ticker] on [date] (M12) |
| Crypto | crypto target [coin] (M13) |
| Gate 2 (day trade) | Gate 2 full, Gate 2 off (M9) |
| Reset | reset, start over |

## Flow

| Step | Auto-scout | Custom scout | Named eval |
|---|---|---|---|
| Ask | Stance, style, size, clock, back-test | Same, plus the door | Names, stance, style and clock |
| Gate 1 (M3) | Universe ladder with completeness check, hygiene and size door; dip from the swing high (pivot, depth, trend leg, support, decay ratio R); rank by mTs. Outer loop trigger A: walk the ladder until 20 pass; fewer advance only when the ladder is exhausted or the budget stops; the top 20 advance | The user's limits filter the ladder (a user list is the only universe); same steps | Skipped: the legs are computed for the card and failed checks show as flags |
| Gate 2 (M4) | Short interest first, then y/y statement tests; EDGAR confirms borderline figures and survivors. Day trade runs the lite version (M9) | Only if asked | Skipped |
| Gate 3 (M5) | Cash-deal check, EPS surprise, dividend; scores mEPS and mDividend. Same on every clock | Same | Skipped |
| Gate 4 (M6) | Legs and mTs at the current price, FTP, rolling M (dividend + EPS + Nr), entry cut, report hold; a stop only if the user set one. Rank by signed gap | Same | Skipped |
| Outer loop (M7) | Trigger A: Gate 1 passes under 20, widen the universe. Trigger B: under 3 finished entries, refill from cache, then widen | Same | Skipped |
| Target (M8) | The trailing-stop question (M6), then one eval card per stock picked: eval table, inputs table, true M breakdown, advice paragraph | Same | Same |

A custom door can be a price range, sector, industry, market-cap range or user list ("tech under $50", "energy, $2B–$10B", "my watchlist"). One or two named tickers are a named eval, not a custom scout. An auto-scout runs Gates 1–4; a custom scout runs Gates 1, 3 and 4 and Gate 2 only on request. Blanks the user did not name take the defaults (normal style, swing).

<!-- file: references/source-loops-library.md -->

# M1 · Source loops library (inner loops, data rules)

**Read when:** before the first lookup of any run, eval or option. **Depends on:** M0. **Provides:** the inner-loop rule every gate uses, the data and reliability rules, and the source order for every step.

## Inner loop

Every step of every gate, eval and option runs this loop for each figure it needs:

1. **Cache first.** A figure already on the ticker's row is used; it is never looked up twice. A figure cached as "data not found" is not retried in the run (only the completion pass, M7, looks again).
2. **Try the step's first source** in the table below (best first). A source's partial answer fills what it can; only the missing fields step to the next source; a row whose figure was found takes no part in a later step.
3. **Open the page.** If a structured tool returns nothing, open the chart, filing or Google result page and extract the figure. Retry a failed page load once.
4. **Data not found.** Only after every listed source, the opened page and Google is a field "data not found"; cache it as such.
5. **Dead source.** After two failed calls in a row a source is skipped for the rest of the run. A source the host has no tool or page access for counts as tried and is skipped.
6. **Park, never pass on.** A missing required figure parks the row with what was gathered (M7 fallbacks); no approximation.

**Cache.** Every pulled number is stored on the ticker's row with its source and as-of time; extra figures a source returns are cached too (M14).

**Current data only; no routine double-checking.** Use the current or live figure from the first source that shows it. Open a second source only when the figure is within 2% of a threshold, missing, or unreadable. Two sources with different consensus figures for one item: take the median of the figures found (the log keeps each with its source and date; `consensus_median`, C1). A company guide is the company's own latest figure for that quarter. EDGAR is the authority for reported revenue, cost, shares and EPS: it settles borderline figures (within 2% of a threshold), confirms survivors, settles disagreements, and its figure replaces any other.

**Reliability.**
- *Completeness (lists):* complete only when rows read equal the stated total; with no stated total accept and log "total unknown". A partial list is never the universe, and "no candidates" is never concluded from one; merge a partial list with the next source.
- *Excerpt rule (figures):* an excerpt gives a figure only if it shows the figure, its label and its date or period, uncut. Otherwise it is a locator and the page is opened.
- *Speed:* issue independent lookups together; fetch the page that carries many fields; try first the source that answered earlier rows.

**Quarters by date.** Match every quarter (latest, year-ago, the EPS quarter) by its period-end date, never by a fiscal label: calendars can mislabel fiscal years (`match_quarter`, C1).

**Corporate actions.** Closes and shares must be split-adjusted. A split inside the lookback, or between compared quarters with unadjusted figures, cannot be trend-tested reliably: flag it, rank it last, carry it through the gates; if it meets the cut it appears only as a "Split in the window" fallback (M7).

## Source order by step

"Google" means the host's web search; named sites (Yahoo, Finviz, stockanalysis.com, Nasdaq, ChartExchange, OpenInsider, secform4, MarketScreener, TradingView, EDGAR) are pages opened with the host's fetch tool; Webull and Bigdata.com are connectors, used when the host has them.

| Step (module) | Source order (best first) | Notes |
|---|---|---|
| Universe, large (M3) | Finviz screener → Bigdata.com screen → Google → Yahoo | Index screens, paged. Each name's sector is cached from the list (the sector note, M8) |
| Universe, mid, small, custom (M3) | Bigdata.com screen → Finviz screener → Google → Yahoo | The size band and the user's limits are in the query |
| Gate 1 bars: close, high, low, volume (M3) | Webull bars (up to 20 symbols per call; request 300 bars, long hold 560) → Yahoo price-history page | Ordered oldest to newest before any calculation (Webull returns newest first). Closes as the source gives them, split-adjusted; an ex-dividend date inside the dip is noted on the card. Swing and long hold on daily candles, day trade on hourly candles. At least 143 candles before the current one (long hold 284, day trade 117), or the row is G1-DATA; fewer than the full 252-candle resistance look-back shortens it, and the card notes the candles used. Cached for Gate 4 and the price refresh. About 5 bar calls per 100 names |
| Live price, price refresh (M6) | Webull snapshot or current daily bar → Google → Yahoo | The refresh replaces the whole current candle (high, low, close, volume); market open, the partial volume is left out (M6) |
| Short interest: latest and prior print (M4) | ChartExchange official (FINRA) short-interest table → Nasdaq short-interest page → stockanalysis.com statistics → Finviz Short Float → Google → Yahoo | % of float with dates, latest and prior print from the same source (sources differ by float); another basis is not converted and the row parks. The prior print is the one dated nearest a quarter before the latest; if a source shows only the previous print, use it and label the test "vs prior print" |
| Quarterly statements: revenue, operating cost, diluted EPS, diluted shares (M4) | Bigdata.com → Webull income statement (8 quarters per call, `publish_date`) → stockanalysis.com → EDGAR | One call returns the latest and year-ago quarters; EDGAR is the authority |
| Adjusted figures (M4) | Company release → EDGAR 8-K exhibit | Only items the company labels non-recurring; includes adjusted operating income, the backup when the year-ago reported OpInc is under 1% of revenue (M4) |
| Cash deal (M5) | Google → Bigdata.com news and events → EDGAR (8-K, merger agreement, tender offer) | A confirmed "none" is cached |
| EPS surprise, guide, consensus (M5) | Company release (adjusted actual, the quarter's guide) → EDGAR 8-K exhibit → Bigdata.com earnings → Google → MarketScreener → Webull calendar and EPS forecast → Yahoo | Adjusted basis (M2). The actual comes from the company's own release first. A calendar "actual" (Webull and similar) is an unverified basis: a locator only, never scored or used to eliminate unless it matches the release. Consensus: the median of the figures found (M2) |
| Dividend: latest and previous regular payment (M5) | Bigdata.com dividends → Webull → Google → company release → Yahoo | Specials are excluded from the cut test |
| Next earnings date (M5, M8) | Webull calendar → Bigdata.com → Google → Yahoo | Notes and advice only. A date the company has not confirmed is labeled "estimated"; conflicting estimates show the earliest, labeled |
| Insider activity (M8) | EDGAR Form 4 (authority) → OpenInsider or secform4 (Form 4 codes, backup when EDGAR is unreachable) → Webull `get_insider_transactions` (locator only: no transaction code, lists grants) | Current and prior 90 days. An empty result from a filtered page is confirmed once on the plain ticker page or the next source before it scores "no trades". The 10b5-1 footnote is checked on EDGAR only when it would change the score (M2) |
| Options flow (M8) | Webull option snapshot (put and call volume, nearest expiries) → a put/call ratio page opened with the fetch tool (Barchart or MarketChameleon) → Google | Put/call volume today and its 5-session baseline. Webull unusual-activity alerts are stock-level (volume surge, accelerated decline), not options flow, and are never read as a put/call figure. Not found after these scores 0.0, with no further calls |
| News (M8) | Google or Webull, as the user names for that stock (unnamed: Google) | Searched at eval time, only for that stock |
| Days to cover, relative volume, ATR, σ (M8, M10, M11) | Short-interest page and the clock bars, cache first | Borrow fee and utilization blank when unavailable |
| Reports check (M8) | Webull balance sheet and cash flow → statement ladder above | A miss is "data not found" |
| Chart check | TradingView | When the tape needs a check |
| Crypto tape (M13) | Webull → TradingView → the opened chart page → Google → Yahoo | One named spot-price source |

<!-- file: references/equations-trend-ftp-and-m.md -->

# M2 · Equations: trend, FTP and M

**Read when:** Gate 1, Gate 3 scores, Gate 4, any eval, back-test or crypto trend; every calculation done by hand. **Depends on:** M0. **Provides:** the pivot and leg equations, decay ratio, trend price, mTs, FTP, every M score, the EPS basis and the worked arithmetic. With Python, `scripts/scout_calc.py` computes all of it.

## Equations

```
PIVOT AND DIP (Gate 1; bullish shown, bearish mirrors)
H   = highest close in the last W candles, set 2 to 12 candles back (long hold 2 to 25)
d   = candles since H                     dip = P / H − 1
σ   = standard deviation of log returns ln(close_i / close_i−1) over the 100 candles ending at H

LEG STRENGTH (volatility units)
zL  = ln(H / close N before H) / (σ × √N)          trend leg, N = 126 (day 60, long hold 252)
zD  = ln(P / H) / (σ × √d)                           dip leg
RVOL_L = mean volume over the N candles ending at H / mean volume over the last 100 candles
RVOL_D = mean volume over the d candles after H     / mean volume over the last 100 candles

DECAY RATIO
R   = −(zD × RVOL_D) / (zL × RVOL_L)                 0 = trend intact, 1 or more = trend broken

TREND PRICE AND SENTIMENT STRENGTH
L   = least-squares slope of ln(close) over the N candles ending at H   (per candle)
resistance = max(H, highest close in the 252 candles before H)        (bearish support = min(H, lowest close))
T   = min(H × e^(L × d), resistance)                                    (bearish: max(H × e^(L × d), support))
mAts = T / P − 1
mTs  = clamp(mAts × (1 − R), ±0.10)

FAIR TREND PRICE
Mc  = P × S        TAW = Mc × (1 + mTs)        Ads = S × (1 + s),  s = min(short interest of float, 0.10)
FTP = TAW / Ads = (Mc × (1 + mTs)) / (S × (1 + s)) = P × (1 + mTs) / (1 + s)
gap = FTP / P − 1

MODIFIERS AND TARGET
rolling M = mDividend + mEPS + mNr       true M = rolling M + mInsider + mOptions + mNews1 + mNews2   (no cap)
MFTP  = FTP × (1 + true M)               band = MFTP ± ATR(10)

DIP ODDS BEFORE MFTP (eval, no stop set; standard basis, zero drift in log price; bearish gives levels above P; the Greeks basis is in M10)
P(touch L before MFTP) = ln(MFTP / P) / ln(MFTP / L)
even odds: L = P² / MFTP                 one in four: L = P⁴ / MFTP³
```

**How mTs reads.** zL is how many normal-noise moves the trend covered for its length: steeper and cleaner means stronger public belief. zD is the same for the counter-move. Volume weights each leg: a rise on heavy volume is real belief, a dip on light volume is a weak pullback, a dip on heavy volume is rejection or a catalyst. R is the share of the trend's strength the dip has cancelled. (T / P − 1) is the full recovery to the pre-dip trend; (1 − R) keeps only the part the trend still controls. Short interest is the counter-bet: it raises the apparent share count, so a heavily shorted stock needs a stronger trend to sit above price. A broken or flat trend gives a negative mTs and an FTP below price (overvalued).

Gate 1 computes the legs from the cached bars (M1: closes as the source gives them, split-adjusted; highs, lows, volume); Gate 4 and a price refresh recompute them at the current price from the same bars. The trend lives only in FTP: mAts and mTs are never M contributors. The financial records are gates and reach the target through M, not FTP. S cancels, so Mc, TAW and Ads are display lines labeled by share basis; Gate 4 does not fetch S.

## Modifiers

Every clock, day trade included, scores every contributor; only the window T differs. A missing required dividend or EPS score leaves the row unfinished. mNr is required but an untested growth (year-ago quarter not found, or a base under 1% of revenue) scores 0, labeled "untested", and never leaves M incomplete. A missing insider, options or news score is 0.0 with "data not found" in its Why cell and never makes a card incomplete: 0.0 neither helps nor hurts. mNr comes from the Gate 2 statement figures; where Gate 2 did not run them (custom scout without Gate 2, day trade lite, named eval), one statement call (latest and year-ago quarter) fills them. The Gate 4 table shows rolling M; insider, options and news are added on an eval, custom scout or back-test card.

| Type | m | Required | How scored | Cap |
|---|---|---|---|---|
| Sentiment | Dividend | Yes | Latest regular payment annualised (quarterly × 4, semi-annual × 2, monthly × 12) ÷ P × T. No dividend 0, labeled. Yield above 10% scores 0 (the card says why). Bearish 0 (a yield works against a short) | 0 to +0.05 |
| Catalyst | EPS | Yes | (adjusted actual − guide) ÷ \|guide\|, guide first, consensus as labeled backup; × 0.3; within 1% scores 0. No guide and no consensus: incomplete. The guide is the company's guidance for that quarter only (an annual guide is not used) | ±0.03 |
| Financial | Nr (net revenue) | Yes | OpInc growth y/y × 0.1, on adjusted OpInc where the company labels non-recurring items, and as the backup when the year-ago reported OpInc is under 1% of revenue (M4) (reported otherwise; the card states which); within ±2% scores 0; untested scores 0, labeled. Not scaled by the window | ±0.03 |
| Sentiment | Insider activity | No (eval) | Change-based; see Insider. Not found: 0.0, noted | ±0.02 |
| Sentiment | Options flow | No (eval) | Change-based; see Options. Not found: 0.0, noted | ±0.02 |
| Catalyst | News 1 | No (eval) | Most impactful company event inside 30 days | ±0.03 |
| Catalyst | News 2 | No (eval) | Second most impactful; routine headlines 0 | ±0.03 |

**EPS basis** (Gate 3 test and mEPS). GAAP EPS is never scored. The actual is on the adjusted basis, and the guide or consensus is on the same basis:
- The company's adjusted (non-GAAP) EPS, from its release, where it reports one.
- Where it reports none and its release labels no non-recurring or investment items, reported EPS is the adjusted basis.
- Where its release labels a non-recurring item or a gain or loss on investments and states the per-share amount, remove that amount from reported EPS and label it.
- Where it labels such an item but states no per-share amount, no adjusted basis can be built from filed figures: mEPS scores 0, labeled "no adjusted basis found", the Gate 3 EPS test is skipped, and a basis note is shown. Nothing is estimated.

Guide first, consensus as labeled backup. When consensus figures differ by source, use the median of the figures found (`consensus_median`, C1); the log keeps each with its source and date. A guide is the company's own latest figure for that quarter. The adjusted actual comes from the company's release first (M1); a source that pairs a GAAP actual with its estimate is not used for consensus, and its actual is never scored.

**Change-based scores (insider, options).** A reading that is stable against the latest earlier one scores 0; only a change or a divergence in direction scores, so the ±0.02 maximum is hard to reach.

**Insider (mInsider).** Open-market Form 4 code P (purchase) and S (sale) only; awards, grants, option exercises, price-zero rows, tax withholding and sales under a disclosed Rule 10b5-1 plan (Form 4 footnote) and same-day sales after an option exercise (code S with M) are not counted; trades under $100,000 are ignored (materiality floor). The plan footnote is checked on the EDGAR Form 4 only when excluding that sale would change the score; otherwise the backup source's code stands and the Why cell says "plan status not checked". Compare the last 90 days with the prior 90 days. Each window's net direction blends a headcount (each distinct insider once, on the side of larger dollar value: buyer +1, seller −0.5, a CEO or CFO double) with the dollar delta (buys − sells) per 0.1% of Mc.

| Score | What it takes |
|---|---|
| 0 | No qualifying trades, or the same net direction as the prior window |
| ±0.005 | New activity: one insider, the prior window empty |
| ±0.01 | The net direction flips, or 2+ distinct insiders newly on one side |
| ±0.015 | A flip with 3+ insiders on the new side, or with the CEO or CFO |
| ±0.02 | That flip, and against the 5-day price move (buying into the dip, selling into the rise) |

**Options (mOptions).** Put/call volume ratio now against its baseline: the 5-session average, else the prior session. Within ±20%: 0. A 20–40% shift scores 0.005, over 40% scores 0.01 (toward calls positive, toward puts negative). Add 0.005 for unusual sweeps or blocks on the same side, and 0.005 when that side is against the 5-day price move; cap ±0.02.

**News (two slots).** Score the two most impactful company events inside 30 days by judged bullish or bearish impact: a subjective score within the slot's ±0.03 range on a found, dated event, never an estimated figure; the Why cell names the event and the reason for the size. Event types: lawsuit, merger, split, new or special dividend not already in the dividend line, recall, new chief executive, contract, guidance change, regulatory block, analyst target-price change. A third event stays in the advice. Cache the events with dates.
- *Target-price change* is one news type, never a separate contributor: it takes a slot only when nothing more important beats it. Take dated revisions by distinct firms inside 30 days and use the median percent change; under 2% in size scores 0; at 2% score 0.01, add 0.00125 per further 1%, cap 0.02 at 10% or more; a single firm's revision caps at 0.01; raises positive, cuts negative; a target given with no stated prior target is skipped (no change can be measured); none found scores 0 (absence of results is not proof of no change).
- Revisions follow earnings, so a target change that merely repeats the EPS surprise is not scored twice; the more important keeps the slot. Guidance changed in the same release as the EPS surprise is its own event and may take a slot; the EPS beat itself never does.

## Worked arithmetic (invented numbers, not a template)

Swing, normal, bullish. P = 52.00; pivot H = 55.00, 6 candles back (the dip is −5.45%, deeper than ATR 1.40 = 2.7%); support (lowest close of the 21 candles before H) 50.00, so it holds; close 126 candles before H = 40.00; σ = 2.00% a day; RVOL_L = 1.00, RVOL_D = 0.80; trend slope L = 0.0030 per candle; resistance 57.00; s = 0.02; annual dividend 0.80; EPS in line; OpInc growth y/y +12%; open-market purchases by two vice presidents, none in the prior 90 days (+0.01); options flow not found (0.0); ATR(10) = 1.40; news +0.02 and 0.

```
zL = ln(55 / 40) / (0.02 × √126) = 0.31845 / 0.22450 = 1.4185
zD = ln(52 / 55) / (0.02 × √6)   = −0.05609 / 0.04899 = −1.1449
R  = (1.1449 × 0.80) / (1.4185 × 1.00) = 0.6457            (under 1: the trend still holds)
T  = min(55 × e^(0.003 × 6), 57) = min(55.999, 57) = 55.999
mAts = 55.999 / 52 − 1 = +7.69%      mTs = 7.69% × (1 − 0.6457) = +2.72%   (under the 10% cap)
FTP = 52 × 1.0272 / 1.02 = 52.37     gap = +0.71%   (Mc and S cancel: TAW / Ads gives the same 52.37)
mDividend = 0.80 / 52 × 0.5 = +0.0077   mEPS = 0   mNr = 0.12 × 0.1 = +0.012   rolling M = +0.0197
gap +0.71% is above the ±0.5% fair band: a Value entry at Gate 4; rolling M is not needed for it
mInsider = +0.010 (2 insiders newly buying)   mOptions = 0.0 (not found, noted)   news +0.02 and 0
           true M = 0.0197 + 0.010 + 0 + 0.02 = +0.0497
MFTP = 52.37 × 1.0497 = 54.97   band 53.57 – 54.97 – 56.37
no stop is set by default: dip odds before MFTP   even 52² / 54.97 = 49.19 (−5.4%)   one in four 52⁴ / 54.97³ = 44.01 (−15.4%)
if the user sets an 8% static stop and an 8% trail: static stop = 47.84; the trail passes it once a close tops 52.00
           reward-to-risk = (54.97 − 52) / 4.16 = 0.71   target-before-stop = ln(52/47.84) / ln(54.97/47.84) = 60%
           stop check: 60% is at least 50%, so it passes
```

<!-- file: references/gate-1-dip-from-swing-high.md -->

# M3 · Gate 1: universe, dip from the swing high

**Read when:** Gate 1. **Depends on:** M1 (sources, inner loop), M2 (leg equations). **Provides:** the universe, the size doors, the dip filter with its reason codes, and the ranked top 20 for Gate 2.

## Size doors and universes

| Size | Door | Universe ladder (the outer loop walks it, M7) |
|---|---|---|
| Large | Market cap > $10B, dollar volume > $20M | S&P 100 → S&P 500 → Russell 1000 → Russell 2000 (the last step rarely adds a large cap) |
| Mid | Price > $2, dollar volume > $300k, cap $2B–$10B | S&P MidCap 400 → Russell Midcap → mid-cap screen |
| Small | Price > $2, dollar volume > $300k, cap $300M–$2B | S&P SmallCap 600 → Russell 2000 → small-cap screen |
| Mid/small | As above | Mid ladder, then small ladder |
| Custom | The user's limits (price, sector, industry, cap range) | The ladder of the size the limits fit (large if none), filtered by the limits; a user list is the only universe |

Any style pairs with any size. Each expansion keeps every name already in the log and runs only new candidates through all four gates.

**Universe hygiene** (before any gate): US common stock only; drop hyphen or dot suffixes (preferreds, foreign lines), non-USD listings and duplicate symbols. Banks, brokers, P&C, life and reinsurance insurers and mortgage REITs are out of every run (OpInc is not meaningful for them); health plans stay in; a user who names them overrides, and the card says OpInc is not meaningful.

| Question | Provides |
|---|---|
| Stance | Bullish or bearish. Default bullish |
| Style | Conservative, normal, aggressive. Default normal |
| Clock | Day trade, swing, long hold. Default swing |
| Size | Large, mid, small or mid/small. Default large |
| Mode / back-test / squeeze | Auto, custom or named list; back-test yes or no; squeeze only if named |

## Loop

Each step runs on the survivors of the step before; every lookup uses the inner loop and source order in M1.

1. **List the universe** for the current rung of the ladder; run the completeness check; merge a partial list with the next source.
2. **Hygiene and size door.** Drop names that fail hygiene, the financial exclusion or the size door. A name already in the log from an earlier rung is not pulled again.
3. **Pull the bars** for the survivors (up to 20 symbols per call; 300 bars, long hold 560), ordered oldest to newest; close, high, low, volume. Fewer than 143 candles before the current one (long hold 284, day trade 117), or zero volatility or volume: G1-DATA, the row leaves.
4. **Dip checks**, in the order of the table below; the first failing check eliminates with its code, before any Gate 2 lookup.
5. **Rank** by mTs in the trade direction (strongest expected recovery first); split-flagged rows last.
6. **Advance** the top 20; the rest are "cached from Gate 1" for refill (M7). Fewer than 20 pass: outer loop trigger A (M7) widens to the next rung, and all passers rank together.

About 5 bar calls per 100 names.

## Dip checks (bullish; bearish mirrors)

The pivot H is the highest close in the last W bars, set 2 to 12 bars ago (not the window edge); the dip runs from H to P over d bars. Bearish mirrors it: the lowest close, and a rally from it.

| Check (code) | Rule (swing) | Fails if |
|---|---|---|
| Pivot found (G1-NODIP, G1-PIVOT-OLD) | Highest close in the last W = 15 bars, 2 to 12 bars ago | Price is at a new high, or the pivot is the window edge |
| Dip deep enough (G1-SHALLOW) | P / H − 1 ≤ −1 × ATR(10)% | The move is noise |
| Trend leg rising (G1-TREND) | zL > 0 over the N = 126 bars ending at H | No trend to recover to |
| Support holds (G1-SUPPORT) | P above the lowest close of the 21 bars before H | Support broke: rejection, not a dip |
| Not broken (G1-BROKEN) | Decay ratio R < 1 | The dip has overpowered the trend |

zL, zD, RVOL and R are computed as in M2: zL = ln(H ÷ close N bars before H) ÷ (σ × √N); zD = ln(P ÷ H) ÷ (σ × √d); σ = standard deviation of log returns on the Gate 1 candles over the 100 bars ending at H; RVOL_L and RVOL_D = each leg's average volume ÷ the 100-bar average volume; R = −(zD × RVOL_D) ÷ (zL × RVOL_L).

| Clock | Gate 1 candle | W | Pivot age | N |
|---|---|---|---|---|
| Day trade | 1 hour | 15 | 2 to 12 bars | 60 |
| Swing | 1 day | 15 | 2 to 12 bars | 126 |
| Long hold | 1 day | 30 | 2 to 25 bars | 252 |

**Edge cases.** An earnings or news gap inside the dip is not rejected; it is flagged as a catalyst for the eval news slots. With two pivots in the window, the highest close wins. A split in the lookback with unadjusted closes is flagged, ranked last and carried through as a fallback only (M1).

## Gate row

| Gate | Bullish | Bearish (true mirror) |
|---|---|---|
| 1 | Size door. Pivot = swing-high close 2–12 bars back; dip at least 1 ATR; trend leg rising (zL > 0); P above the 21-bar support before H; R < 1. Rank by mTs. Top 20 (outer loop until 20, or the ladder is exhausted) | Pivot = swing-low close; rally at least 1 ATR; trend leg falling (zL < 0); P below the 21-bar resistance before the pivot; R < 1. Rank by mTs, most negative first |

<!-- file: references/gate-2-short-interest-and-reports.md -->

# M4 · Gate 2: short interest, then y/y reports

**Read when:** Gate 2. **Depends on:** M1 (sources, inner loop, EDGAR authority). **Provides:** the short-interest test, the year-over-year statement tests, the adjusted-figures verdict, untested and stale rules. Day trade runs the lite version (M9). A custom scout runs Gate 2 only on request.

**Quarter-only inputs.** Never use YTD, full-year or trailing figures as the quarter. Annual-only data is "data not found" for quarter tests; the loop moves to the next source. A Q4 quarter is the earnings release, or full year minus nine-month YTD. A missing year-ago quarter leaves that y/y test untested: the row continues and can finish only as an untested fallback (M7). A missing latest-quarter figure parks the row; a latest quarter ended over 135 days ago parks the row. Quarters are matched by period-end date, never by a fiscal label (M1).

OpInc growth = (OpInc − year-ago OpInc) / |year-ago OpInc|. When |year-ago OpInc| is under 1% of year-ago revenue (zero included; a write-down can do this), the company's adjusted operating income for both quarters (items it labels, from its release, M1) is used instead, basis labeled; only when no adjusted figure is found is the test untested, not failed.

## Loop

1. **Short interest first** (the cheap test): latest and prior print, % of float, from one source (M1). Bullish passes lower or stable (up no more than 1% relative); bearish passes stable or higher (down no more than 1%). A name failing it leaves (G2-SI) before any statement lookup. Another basis than float is not converted: the row parks. A missing prior print leaves the test untested.
2. **One statement call** returning the latest and year-ago quarters (revenue, total operating cost, diluted EPS, diluted shares), source order in M1. Run the tests in the table below.
3. **EDGAR confirms** borderline figures (within 2% of a threshold) before any elimination, and confirms survivors; its filed figure replaces any other source's.
4. **Adjusted figures:** where the company discloses non-recurring items (items it labels as such, from its release or an EDGAR 8-K exhibit), run the same tests on its adjusted figures. Eliminate only when reported and adjusted reads both fail; a split verdict passes with a basis note.

**Newer quarter out.** If the next earnings date is today or earlier but the latest filing is older, add the note "newer quarter out": Google supplies the unfiled EPS and revenue; they are never used in Gate 2, but the adjusted EPS surprise counts at Gate 3 (M5).

## Gate row

| Test | Bullish | Bearish (mirror, with the exceptions in M0) |
|---|---|---|
| Short interest (G2-SI) | Lower or stable vs the previous print (up no more than 1% relative) | Stable or higher (down no more than 1%) |
| EPS (G2-EPS) | Stable or better: not down more than the larger of 1% of \|year-ago EPS\| or $0.02 | Stable or worse: not up more than that band |
| OpInc sign (G2-OPINC) | OpInc ≥ 0 | None (a negative OpInc helps) |
| OpInc growth (G2-OPINC) | ≥ −1% | ≤ +5% |
| Diluted shares (G2-DILUTION) | ≤ +5% y/y | None (dilution is a bearish trait) |

<!-- file: references/gate-3-deal-eps-dividend.md -->

# M5 · Gate 3: deal, EPS, dividend

**Read when:** Gate 3. **Depends on:** M1 (sources), M2 (EPS basis, mEPS, mDividend). **Provides:** the cash-deal, EPS-surprise and dividend tests and the required mEPS and mDividend scores. Same on every clock.

## Loop

1. **Cash deal** (G3-DEAL), both stances: a pending cash offer at or above the tape eliminates (it pins the price: no dip to buy, a bad short). Stock or mixed deals and deals where the company is the acquirer are notes. A confirmed "none" is cached. A check that cannot be completed parks the row.
2. **EPS surprise** (G3-EPS), on the adjusted basis (M2), basis labeled: bullish, a miss over 1% eliminates; bearish, a beat over 1% eliminates. GAAP never decides it. The adjusted actual comes from the company's release first; a calendar "actual" is never scored (M1). Guide first, consensus as labeled backup; consensus figures that differ take their median (M2). With no adjusted basis found the test is skipped (M2). This step also scores mEPS; no guide and no consensus parks the row.
3. **Dividend** (G3-DIV): compare the latest regular declared payment with the previous regular declared payment, on any schedule. Bullish: a cut or suspension eliminates. Bearish: a raise eliminates. Specials never count as a cut or raise (they may take a news slot). A non-payer passes (mDividend 0, labeled); a first-ever dividend is a note. A payer whose previous regular payment is not found parks. This step also scores mDividend (scaled by the clock window, M2).

**Report timing.** A report due soon is never an elimination on any clock: within 5 trading days the entry is held (M6): shown with "(held)", not counted toward 3, re-run after the report. A "newer quarter out" row (M4) uses the unfiled adjusted EPS here.

## Gate row

| Gate | Bullish | Bearish (true mirror) |
|---|---|---|
| 3 | A pending cash offer at or above the tape eliminates; stock or mixed deals and acquirer deals are notes. Adjusted EPS miss over 1% eliminates (G3-EPS). Regular dividend cut or suspension eliminates; a first-ever dividend is a note | Cash offer at or above the tape eliminates. Adjusted EPS beat over 1% eliminates. A regular dividend raise eliminates |

<!-- file: references/gate-4-ftp-entry-cut-stop.md -->

# M6 · Gate 4: FTP, entry cut, stop

**Read when:** Gate 4; the price refresh; the stop question at the eval cards. **Depends on:** M1 (sources), M2 (equations, rolling M). **Provides:** the finished entries, ranked by signed gap, the report hold, and the stop rules (no stop unless asked).

## Loop

1. **Cache first.** Uses the Gate 1 bars and every cached figure; fetches only a missing short print (M1). A row without its short print or its cached bars parks.
2. **Legs at the current price.** Recompute the dip leg, R, T, mAts and mTs at P from the cached bars (M2).
3. **FTP and gap:** FTP = P × (1 + mTs) / (1 + s), s capped at 0.10; gap = FTP / P − 1. S is not needed (it cancels).
4. **Rolling M** = mDividend + mEPS + mNr (M2).
5. **Entry cut** (table below). A row that misses it is dropped, not shown (the log keeps the reason; it may be a near-miss fallback, M7).
6. **Report hold.** An entry whose next earnings date is within 5 trading days is held: it stays on the table with "(held)" after its entry type and the note "Held: report due [date]; re-run after it", and it does not count toward 3 (the outer loop keeps looking). After the report, re-run it.
7. **Stop** only when the user set one ("stop 3%"); otherwise none (below).
8. **Rank** by signed gap: bullish highest positive first, bearish widest negative first.

The squeeze rating is computed on an eval only (M11).

## Entry cut

| Entry | Bullish | Bearish |
|---|---|---|
| Value | Gap > +0.5% (FTP above price, beyond the fair band); rolling M not required | Gap < −0.5% |
| Fair plus M | Gap within ±0.5% and rolling M ≥ +minimum | Gap within ±0.5% and rolling M ≤ −minimum |
| Gap plus M | Gap < −0.5%, rolling M ≥ +0.05 and FTP × (1 + rolling M) above P | Gap > +0.5%, rolling M ≤ −0.05 and FTP × (1 + rolling M) below P |

Minimum = the style's entry minimum (M0). FTP alone decides Value; rolling M enters only where FTP sits at fair or just short of price, and Gap plus M needs M of 0.05 or more in the trade direction to close that gap. A bullish entry is a buy at the current price; a bearish entry is a short at the current price. M then carries FTP to MFTP at the target window in the eval (M8).

**A finished entry has:** an entry type; the legs (H, d, zL, zD, R, T, mAts, mTs); the dividend, EPS and Nr scores; a current short print (an FTP input, not a table column); FTP and the signed gap; the next earnings date or "not found". A stop is not required (there is none unless asked); S is not required. Rows without these are not shown and do not count toward 3; a held entry is shown but does not count.

**Price refresh.** Price and everything built on it (dip leg, R, T, mTs, FTP, gap, mDividend, entry type) is refreshed once before the table prints and stamped; cached closes, reports and short interest are not re-fetched. The refresh replaces the whole current candle (high, low, close and volume), not the price alone: the current candle's volume feeds RVOL_D. While the market is open the in-progress candle's volume is a partial session, so it is left out of RVOL_D and the 100-candle volume base (`partial_candle`, C1) and its price is still P; after the close, the completed candle is used whole. An entry that no longer meets the cut is dropped with a note. A refresh that finds no price keeps the earlier price and says so.

## Stops (none unless asked) and reward-to-risk

**There is no stop unless the user asks for one.** The scout, the Gate 4 table and the cards run without one, and the exit is managed by the take-profit levels (FTP, band low, mid, band high; M8).
- *A stop the user asks for is always applied:* "stop 3%" sets a static stop; "trail 6%" sets a trailing stop through the window; both can be set. It applies to the table's fixed line (static stop only), the cards, the advice, the odds and back-tests until the user changes it.
- *The trailing-stop question.* When the user picks names for eval cards, ask once, before the cards: "Apply a trailing stop through the window for these cards? If yes, at what percentage?" The answer covers every card in that batch. A day trade asks about a static stop instead and never trails (M9). No answer means no stop. With Python, `stop_question` and `resolve_stop` in C1 give the question and the percent.
- *Percent and cap.* A percent the user names is used as given; a cap the user names holds any percent to it. A yes with no number uses the cap the user names, else the style maximum (conservative 5%, normal 8%, aggressive 10%), as the percent and the cap.
- *Static stop:* that percent from the entry price (bearish above).
- *Trailing stop:* its percent under the highest close since entry (bearish: over the lowest close), starting from the entry price.
- *Stop in force (both set, `stop_in_force` in C1):* the higher of the two for a long, the lower for a short, so a stop only moves in the trade's favour. *First lift:* the close at which the trail passes the static stop, P × (1 − static) / (1 − trail) for a long (equal percents: the entry price); bearish P × (1 + static) / (1 + trail).

**With a stop**, the card shows reward-to-risk = (MFTP − P) / (P − stop) on a bullish card (mirrored for bearish), target-before-stop (M10, standard basis) and the **stop check**: target-before-stop must be at least 50%; under it, the card says "not an entry at this stop" (a wider stop, or no stop, changes it). The stop used is the static stop, or the trail's starting level when only a trail is set (the higher of the two for a long when both are set). **Without a stop**, the card shows the dip odds before MFTP instead (M2): the levels with even and one-in-four odds of being touched before MFTP.

## Gate row

| Gate | Bullish | Bearish (true mirror) |
|---|---|---|
| 4 | Legs and mTs at P, FTP, rolling M, entry cut (Value, Fair plus M, Gap plus M), report hold, stop only if set. Ranked by signed gap | Mirror |

<!-- file: references/outer-loop-universe-widening.md -->

# M7 · Outer loop: universe widening, budget, fallbacks

**Read when:** Gate 1 passes fewer than 20; fewer than 3 finished entries; the budget stops; no results; the user asks for fallbacks. **Depends on:** M3–M6. **Provides:** the loop back to Gate 1 in a new universe, the refill, the budget, the no-results message and the fallback lists.

The outer loop has two triggers. It always loops back to Gate 1 on the next rung of the size ladder (M3), pulls only new candidates, keeps every earlier survivor cached and unrepeated, and runs the new names through every gate in order.

## Trigger A: Gate 1 shortfall

The goal is 20 names through Gate 1 to Gate 2. If fewer than 20 pass, widen to the next universe in the ladder and keep widening until 20 pass. All passers rank together (by mTs); the top 20 advance; the rest are "cached from Gate 1". Fewer than 20 go to Gate 2 only when every universe in the ladder is exhausted, or when the budget stops the run; the funnel line says which.

## Trigger B: too few entries

Target: at least 3 finished entries at Gate 4; held entries (report due within 5 trading days, M6) are shown but do not count. Order:
1. Finish the pass (Gates 2–4 on the advanced names).
2. Refill from "cached from Gate 1": the next top 20 through Gates 2–4, at most 3 refill rounds.
3. Widen to the next universe (back to Gate 1, trigger A rules), keeping prior survivors.
4. With 1 or 2 entries and over half the budget spent, stop widening.
5. When every universe is used with fewer than 3, run the completion pass once.

**Completion pass.** Retries only the missing figures of parked rows and resumes each at its stalled gate; earlier gates are not repeated. A row that completes and meets the cut is an entry, noted "completed in the fallback pass".

## Budget

Default 400 source calls (about two universe passes; a retry counts once), stated in the opening line; the user can raise or remove it. Suggested split: Gate 1 40%, Gate 2 30%, Gate 3 10%, Gate 4 and cards 20%. Keep a running count (with Python, `CallBudget` in C1 keeps it and says when over half is spent). At the stop, show finished entries, say how many candidates stalled and where, and ask whether to continue. Never estimate a figure to reach 3. If the user asks for more after 3 or more, the loop runs on and appends names.

## No results or a short list

State stance, style, size, clock; say no more names cleared all gates in any universe; state each entry type's rule (M6); ask for a style step-up (conservative → normal → aggressive) or fresh parameters with concrete suggestions; show any 1 or 2 entries; say how many fallbacks are held back and that they are available on request; show them only if asked.

## Fallbacks (by request only)

Never entries, never counted toward 3, offered only with fewer than 3 entries. If the completion pass has not run (for example the budget ended first), run it first.
- **Near misses:** finished all gates but missed the cut, less than 5% on the wrong side of FTP, nearest first, labeled "fallback, not an entry: do not buy or short".
- **Incomplete:** a required figure still missing, with the gate where it stalled, what is missing and what was gathered.
- **Untested:** met the cut but a y/y test could not run (year-ago quarter not found), with the tests not run.
- **Split in the window:** met the cut with an unadjusted split in the lookback.

A missing figure never passes a name onward; the row is parked. With Python, `fallback_tables` in C1 prints the four lists.

<!-- file: references/outputs-gate4-table-and-eval-card.md -->

# M8 · Outputs: Gate 4 table, eval card, advice

**Read when:** printing the Gate 4 table; building any eval card; owned or non-entry advice. **Depends on:** M2 (equations, M scores), M6 (entries, stops). **Provides:** every user-facing table and the advice paragraph.

## Gate 4 table

Table disclaimer (M0) above; table; fixed lines; stamp; funnel line. Seven columns in order, ranked by signed gap; no blank cell on a finished entry (an empty Notes cell reads "none"); no row that missed the cut. Short interest, the squeeze rating and the next-earnings date are not columns; they live on the eval card. The template is blank on purpose.

| Ticker | Price | FTP | FTP vs price | Rolling M | Entry type | Notes |
|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |

**Notes column: important notes only**, the ones that change what the user does:
- **Strong trend:** mTs in the trade direction at or beyond the entry minimum.
- **Held: report due [date]; re-run after it:** an entry with next earnings within 5 trading days; the entry type reads "[type] (held)" and the row does not count toward 3 (M6). A row that is not an entry reads "Report due [date]". **Report out [date]: re-evaluate:** the date is today or earlier and the latest filing is older (newer quarter out, M4).
- **Dropped or changed at the price refresh**, when it applies.

Acquirer and stock-deal notes, basis notes, year-ago-quarter-not-found notes and the bearish squeeze-risk note go on the eval card (Context), not in this column; the log keeps them. A split-in-the-window row is a fallback (M7), never a table row.

**Fixed lines below the table:** "Rolling M is mDividend + mEPS + mNr; it qualifies Fair plus M and Gap plus M and is never multiplied into FTP. Insider activity, options flow and news are added only on an eval." A stop line, "Stop X% (your setting).", only when the user set a static stop (there is none unless asked; the trailing stop is asked at the eval cards). A sector line, "Sector note: k of n entries are [sector].", only when 3 or more entries, or more than half of them, share a sector (sector from the universe list, M1). **Stamp:** "Prices as of [time]. Stance, style, size, clock. Universe(s). Reports and short interest are the latest filed or published." **Funnel:** "N searched → n passed Gate 1 (m advanced) → n Gate 2 → n Gate 3 → n entries"; "(m advanced)" appears when fewer names went on to Gate 2 than passed Gate 1 (the rest are cached from Gate 1); "(+k held for a report)" when entries are held; "(outer loop widened to [universe])" when it widened.

## Eval card

Built for a Gate 4 name the user picks, for all survivors, for a named ticker, or for a custom-scout name. Before the first card, ask the trailing-stop question once for the batch (M6); no answer means no stop. Each stock gets its own card, never a shared table. Table disclaimer above the first card. Four blocks in order, then a footer:

1. **Eval table** (horizontal, one row, no entry column): Ticker, Price, FTP, FTP vs price, True M, MFTP, Band low, Band high, MFTP vs price, Low vs price, High vs price, Target window. True M replaces rolling M.
2. **Inputs table** (vertical: Input, Value, Source and as-of): every number the card uses (template below), including short interest, the squeeze rating, next earnings, the stop setting and the Reports check. With a stop: the stop levels, reward-to-risk, target-before-stop and the stop check. Without one: "Stop: none (not asked for)" and the dip odds before MFTP.
3. **True M breakdown,** per contributor: Type, m, Score, Why, Source, and a sum row. A zero gets a row and a reason; every clock, day trade included, scores every contributor; the reason cell is never blank. The two news rows give the event, its date and the source.
4. **Advice paragraph:** Plan, then Context (below).

**Footer:** units (price, FTP, MFTP, band, Mc, OpInc, TAW in USD; gaps, mAts, mTs and short interest in percent; shares in millions) and stamp (as-of time, clock, news source).

The target window follows the clock. A named ticker is "not screened" (no gates, no entry cut; Gate 1 flags shown), built from the same loops and cache. A missing short print gives a share factor of 1.00, the gap is "unadjusted", and the card is not a finished entry. A missing required M line is "data not found" and M is incomplete, not totaled.

**News (the two news rows).** Searched at eval time, only for the stock being evaluated, with the source the user names for that stock: Google or Webull (unnamed: Google). Scored as in M2; a third event stays in the advice. Cache the events with their dates.

**Squeeze rating.** Computed here, on the eval, from M11 (cache first); shown in the inputs table with its confidence. Not a Gate 4 table column.

**Reports check** (a sanity line, never a gate and never a target):

```
value = (CFO_TTM − g × Assets) / (r − g) + cash − debt        r = 8%, g = 3%
```

CFO_TTM is operating cash flow over the last four quarters. Show value, value ÷ Mc, and the flag "market cap is far outside what the reports support" when value is not positive or the ratio is outside 0.5–2×. A missing input is "data not found" and does not stop the card. Cash flow, balance sheet and market cap come from the same loops, cache first (M1).

### Templates (blank on purpose)

| Ticker | Price | FTP | FTP vs price | True M | MFTP | Band low | Band high | MFTP vs price | Low vs price | High vs price | Target window |
|---|---|---|---|---|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |  |  |  |  | within 2 days, six months or 52 weeks |

| Input | Value | Source, as-of |
|---|---|---|
| Price |  | Live tape |
| Pivot H, candles since d, close N before H |  | Gate 1 |
| zL, zD, decay ratio R |  | Equations |
| Trend price T, mAts, mTs |  | (T / P − 1) × (1 − R), capped |
| Gate 1 flags (named eval), resistance look-back |  | Gate 1 |
| Diluted shares S (millions) and share basis |  | Display only |
| Revenue, total operating cost, OpInc |  | Latest quarter |
| Year-ago OpInc and OpInc growth |  | Gate 2 figure |
| Mc, TAW, Ads |  | Display |
| Short interest (s), prior print |  | Print, basis, date |
| Days to cover, relative volume, squeeze rating and confidence |  | Squeeze rating (M11) |
| Next earnings |  | Calendar |
| FTP |  | (Mc × (1 + mTs)) / (S × (1 + s)) = P × (1 + mTs) / (1 + s) |
| Stop (none unless asked), or static stop, trailing stop (percent, starting level), first lift |  | Your setting |
| With a stop: reward-to-risk, target-before-stop, stop check. Without: dip odds before MFTP (even, one in four) |  | Equations; odds (M10) |
| Reports check |  | Value, ratio, flag |

| Type | m | Score | Why | Source |
|---|---|---|---|---|
| Sentiment | Dividend |  |  |  |
| Catalyst | EPS (adjusted basis) |  |  |  |
| Financial | Net revenue (OpInc growth y/y) |  |  |  |
| Sentiment | Insider activity (not required) |  |  |  |
| Sentiment | Options flow (not required) |  |  |  |
| Catalyst | News 1 (target-price change is one news type) |  |  |  |
| Catalyst | News 2 |  |  |  |
|  | True M |  | Sum |  |

The Worked arithmetic in M2 fills these with invented numbers.

## Advice paragraph

Two parts: Plan, then Context. The Plan follows one case: an entry, a day trade, a non-entry, or an owned position. Bearish is the exact mirror in every case.

**Lockable.** If one ATR (half the band) is wider than the gap from price to MFTP, or the near band edge is on the wrong side of the price (inside the trade), the gap is not lockable: say so, and use the mid as the first target.

### Plan: an entry, swing and long hold (bullish; bearish mirrors)

Entry is the current price, for an entry row only. The path has three watch points:
1. **First watch: price crossing FTP.** Once price crosses up through FTP, the ride to the band low begins. A Fair plus M or Gap plus M entry already sits at or past FTP, so the ride starts at once.
2. **Turns back before the band low:** take profit before price crosses back to the entry price.
3. **Continues past the band low:** hold. If price turns back from the mid (MFTP), take profit while it is still above the entry price. Past the mid, take profit on a close back through the mid (with a trailing stop set, the trail manages the exit); the band high is the outer edge of the target.

Bearish mirrors it: price crossing down through FTP starts the ride to the band high (the edge nearest the price); a turn back before it means cover before price returns to the entry price; past it, hold, and cover on a reversal from the mid; past the mid, cover on a close back through the mid (or the trail manages it when set) and the band low is the outer edge.

State the stop setting (M6). No stop: say none was asked for, that the take-profit levels manage the exit, and give the dip odds before MFTP. With a stop: the static and/or trailing stop, which is in force, and the stop check; a failed check reads "not an entry at this stop". A held entry is prefixed "Held until the report on [date]: re-run after it". A not-screened name on the trade side gets the same path, prefixed "not screened; if taken at the current price". A fallback is not an entry.

### Plan: day trade

No stop unless asked; a stop asked for is static only, with no trail (M9). The play is the 10-candle band (about 40 hours); a Value, Fair plus M or Gap plus M row is the entry; exit within the 2-day window, or earlier on a cross back through FTP. A named take-profit is the exit and the trade does not roll. With none named and price still moving the trade's way at the window's end, the advice may say it can continue as a swing (advice only, no recalculation). Add: hourly trends are noisier than daily ones; treat the target with extra caution.

### Plan: non-entry and owned positions

A custom scout or a named ticker can return a name that is not an entry, for example an overvalued name (gap below −0.5%) in a bullish search that is not a Gap plus M. The card still runs in full and the advice changes:

- **Not owned:** not an entry; do not buy at this price; rolling M did not close the gap (Gap plus M needs 0.05 and FTP × (1 + M) past the price). Watch for price to come back to FTP, then re-run. Bearish mirrors (an undervalued name is not a short).
- **Owned** (ask for the user's cost basis; without it, advise from the price only; with it, state the gain or loss at each level). Compare the price with FTP and MFTP inside the window. Bullish ladder, using the price now:
  1. **At or above the band high:** the target is reached or exceeded. Take profit (with a stop set: or move it to the tightest your setting allows).
  2. **At or above the mid (MFTP), below the band high:** hold (with the trailing stop when set); exit on a close back through the mid.
  3. **Below the mid, with MFTP at least the style minimum above the price:** room remains inside the window. Hold (with the stop in force when set); do not add while price is above FTP.
  4. **Below the mid with less than the style minimum of room, or MFTP at or below FTP:** the model offers little or no upside in the window. Exit (with a stop set: or tighten it), before greater losses.

  Bearish (short) mirrors the ladder off the band low.

### Context

The stock-specific part: the filing (basis notes, the adjusted EPS basis, acquirer or stock-deal notes), the two news events with dates, any tape tip that did not qualify as an m score, and the squeeze rating if elevated or high (on a bearish card: "squeeze risk [rating]: odds X% of a +Y% move inside [window] (informational, not an elimination)"). A report due within 5 trading days: "Report due [date]: volatility around the release can exceed the model's; the entry is held until the report." (a card that is not a held entry: "...; trade with caution if taken before it."). The Plan carries "re-run after it" (held lead). Always say to re-evaluate after any news or financial release. End: Not advice.

After the cards, ask whether the user wants the clock-window odds (M10), more detail on a subset, or a new list; with the odds offer, ask the odds-basis question (M10: standard, the default, or Greeks). Compute odds only on yes. Write a Word file only if asked and the host can create files.

<!-- file: references/day-trade-clock.md -->

# M9 · Day trade clock

**Read when:** the clock is day trade. **Depends on:** M3–M8. **Provides:** every way a day trade differs from swing. Everything not listed here is as for any clock.

| Item | Day trade |
|---|---|
| Candles and lookbacks | Gate 1 on hourly candles (W 15, pivot 2 to 12 back, N 60; at least 117 hourly candles before the current one); the band, ATR and target on 4-hour candles (regular session plus pre- and after-market). Hourly history is about 60 days, so older day-trade back-tests are incomplete |
| Gate 2 | Lite: the short-interest test, plus the OpInc ≥ 0 sign test for bullish (bearish has none). The user may set Gate 2 full or off |
| Gate 3 | Unchanged. A report within 5 trading days holds the entry (M6); never an elimination |
| Trend cap | ±0.10, as every clock |
| M | Every contributor scored; dividend scaled by T = 2/252; mNr from the lite Gate 2 statement call |
| Stops | No stop unless asked. A stop asked for is static only (no trailing stop); the eval question asks about a static stop (M6) |
| Target window | Within 2 days (eval day plus next trading day) |
| Plan | Day-trade plan (M8) |
| Risks (recorded) | Hourly trends are noisier than daily ones; the day-trade equations are not yet back-tested |

<!-- file: references/odds-clock-window.md -->

# M10 · Odds: clock-window probability

**Read when:** after the eval cards, only when the user says yes to odds. **Depends on:** M8, C1 (`odds_report`, `realised_vol`). **Provides:** the odds-basis question, finish and touch odds for MFTP inside the target window, target-before-stop (only with a stop set), the dip odds before MFTP (without one) and the Greeks, all computed (option prices and Greeks are rarely posted for these strikes, so nothing here waits on a print).

Run only after the evals, only for names the user picks. **Odds basis (ask once, with the odds question):** "Odds basis: standard (zero drift in log price, the default) or Greeks (Black-Scholes, zero rate: the finish odds are N(d2), the same model as the Greeks)?" (`odds_basis_question` in C1). No answer, or any other answer: standard. The chosen basis applies to every odds figure this step prints (finish, touch, target-before-stop, dip odds), and the step names it once. The eval cards are already printed and stay on the standard basis, the stop check (M6) included. A bullish target is a call struck at MFTP, a bearish target a put at the same price; the expiry is the target window (every clock, day trade included). The odds say how likely the tape is to reach the strike if the volatility used is right; they do not say the system is right. Use implied volatility if a print exists, otherwise realised volatility over the last 100 clock candles; label which. Annualisation: stocks daily 252, weekly 52, 4-hour 252 × the 4-hour candles the source prints per trading day (4 for a 16-hour session with pre- and after-market); coins daily 365, weekly 52, 4-hour 365 × 6. T from the clock table (M0). **Drift is zero in log price** (median price flat) on the standard basis; say so on the card. On the Greeks basis say "Black-Scholes, zero rate" instead.

```
STANDARD BASIS (default; zero drift in log price)
d      = ln(MFTP / P) / (σ × √T)            (bearish: ln(P / MFTP))
finish = 1 − Φ(d)       touch = min(1, 2 × (1 − Φ(d)))
target-before-stop = ln(P / stop) / ln(MFTP / stop)       (bearish: ln(stop / P) / ln(stop / MFTP))
dip odds: even L = P² / MFTP     one in four L = P⁴ / MFTP³      (M2)

GREEKS BASIS (only when the user picks it; Black-Scholes, zero rate, log drift −σ²/2; d1, d2 as below, K = MFTP)
finish = Φ(d2)                     touch = min(1, Φ(d2) + (P / K) × Φ(d1))
bearish: finish = Φ(−d2)           touch = min(1, Φ(−d2) + (P / K) × Φ(−d1))
target-before-stop = (P − stop) / (MFTP − stop)           (bearish: (stop − P) / (stop − MFTP))
dip odds: P(touch L before MFTP) = (MFTP − P) / (MFTP − L);  even L = 2P − MFTP;  one in four L = 4P − 3 × MFTP
          (no level when it is not above zero; bearish: the same formulas give levels above P)

GREEKS (Black-Scholes, zero rate, no dividend; strike K = MFTP, expiry = the target window)
d1 = (ln(P / K) + σ² × T / 2) / (σ × √T)        d2 = d1 − σ × √T        n(x) = e^(−x²/2) / √(2π)
delta = Φ(d1) (bullish call)  or  Φ(d1) − 1 (bearish put)
gamma = n(d1) / (P × σ × √T)                     vega = P × n(d1) × √T / 100   (per 1 volatility point)
theta = −P × n(d1) × σ / (2 × √T) per year;  per day ÷ 252 (stocks) or ÷ 365 (coins)
```

Target-before-stop is shown only when the user set a stop (M6) and is then the number to act on; with no stop, the dip odds before MFTP are shown instead (standard basis: M2; Greeks basis: above). A six-month touch probability is high for almost any target. Earnings inside the window raise real volatility above the figure used; add a note. The Greeks sit beside the odds (same strike, expiry and volatility). On the standard basis they come from the zero-rate model and so differ slightly from the zero-drift odds; say so once. On the Greeks basis the odds and the Greeks share one model (the finish odds equal Φ(d2) on the Greeks line). With Python, `odds_report(price, MFTP, stop or None, σ, clock, stance, volatility source, basis="standard" or "greeks")` returns every number on this page, with `basis` and `drift` naming the basis; σ comes from `realised_vol` over the last 101 closes (100 returns) of the clock candles with that clock's annualisation, or from an implied-volatility print. The forward ledger (M14) compares the model's touch rate with the realised rate.

<!-- file: references/squeeze-rating-and-scout.md -->

# M11 · Squeeze rating and squeeze scout

**Read when:** an eval card's squeeze rating; the user asks for a "squeeze scout". **Depends on:** M1 (sources), M8 (eval card). **Provides:** the squeeze rating shown on eval cards, and the momentum-risk scout.

## Squeeze rating

A rating by style, shown on the eval card (not the Gate 4 table): how likely a squeeze is inside the clock window.

```
crowding = weighted mean of  min(1, s / 0.30) [0.5],  min(1, days to cover / 10) [0.3],  min(1, max(rel. volume − 1, 0) / 2) [0.2]
touch    = 2 × (1 − Φ(ln(1 + style max) / (σ × √T)))        T from the clock table
squeeze odds = touch × crowding
```

The style maximum (5%, 8%, 10%) is the squeeze size, so the style sets the size and the clock sets the window. σ = realised volatility over the last 100 clock candles. Relative volume = latest session ÷ the average of the 20 sessions before it. A missing component drops out and the weights renormalise; the card shows the confidence (the weight present). The rating needs s and σ; if either is not found the rating is "not found". Short interest comes from the Gate 2 loop; days to cover and relative volume come from the short-interest page and the bars, cache first. Borrow fee and utilization stay blank when unavailable.

| Rating | Squeeze odds |
|---|---|
| Low | under 10% |
| Elevated | 10% to under 20% |
| High | 20% or more |

Cut-offs are defaults; the user may change them. On a bearish eval card an elevated or high rating adds the Context note "squeeze risk [rating]: odds X% of a +Y% move inside [window] (informational, not an elimination)". The rating never eliminates a name.

## Squeeze scout

A preset custom search the user must ask for. It ranks momentum risk, not value; it does not use FTP, and its disclaimer says so: "This is a momentum-risk list, not a valuation list." Daily candles. Same inner loop (M1) for every field.

| Step | Keep | Output |
|---|---|---|
| 1 | s ≥ 15% of float; price > $5; dollar volume > $20M; up over the last five daily candles; no pending cash deal at or above the tape | Long list |
| 2 | Days to cover ≥ 5, or short interest above the prior print; latest quarter a beat or in line within 1% (Gate 3 EPS loop). A missing days-to-cover or EPS print leaves the cell blank and the name still ranks | Shorter list |
| 3 | Rank by squeeze odds (normal style unless set), then s | Table below |

| Ticker | Price | Short interest % | Days to cover | Five-candle change | Squeeze rating | Confidence |
|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |

<!-- file: references/back-test.md -->

# M12 · Back-test

**Read when:** any back-test (single name or batch). **Depends on:** M3–M8. **Provides:** the integrity rules, the hit table and hindsight paragraph, and the batch summary.

An option. Runs the same gates, each with its inner loop, on a past day using only the filings and tape that existed that day. The entry is that day's price; FTP is what would have prompted the trade; MFTP from that day is the prediction; the band and advice are the live ones. There is no stop unless the user set one (M6). The trend uses that day's bars (pivot, legs, R and T as of that day).

**Integrity rules.**
- Every figure existed on that day. A source showing only today's value is "data not found" and the row is unfinished.
- Filings count only if their `publish_date` (Webull statements carry it) is on or before the start date. Short-interest history and consensus at the date are "data not found" unless a dated source exists.
- The universe is the list as of that day or a user list; using today's membership is labeled (survivorship and look-ahead bias).
- A day-trade as-of older than the intraday history window is incomplete.

**True M for that clock, every clock:** dividend, EPS and Nr as of that day; the two news events inside the 30 days before the start date, scored as live and sourced (a missing second scores 0, labeled; nothing after the start date); insider trades in the 90 days before against the 90 before that, and options flow when a dated print exists (missing: 0.0, labeled).

The known path adds a hit table and a hindsight paragraph:

| Rail | Hit date | Price | After the hit |
|---|---|---|---|
| Low |  |  | Continued, or turned back |
| Mid |  |  | Continued, or turned back |
| High |  |  | Continued, or turned back |

A blank rail was not hit from the eval date to now. The paragraph says whether the band was hit, how long to the first rail, the worst dip before it (and, with a stop set, whether the stop was hit first), and what the written advice would have done; it does not change the advice given on the eval date. One name is a case, not a rate.

**Batch back-test.** Fixed rules over several past dates and a user list. Output by style and clock: n, hit rate (target touched inside the window), average share of the gap captured at the window end, average dip before the hit, the stop-first rate only when a stop was set, and a baseline hit rate beside it (the index, and a plain "buy any dip from the 15-candle high" rule). A hit rate without a baseline and an n is not reported.

<!-- file: references/crypto-target.md -->

# M13 · Crypto target

**Read when:** a named coin; "crypto target". **Depends on:** M1 (crypto tape sources), M2 (trend equations). **Provides:** the coin target card.

Named coins only (no coin scout). Swing, long hold or day trade (unanswered: swing). The market is 24/7: the 4-hour candle is on UTC boundaries, on one named spot-price source (not an average), with no pre- or after-market. A coin with 24-hour volume under $20M gets a thin-market note instead of a card. Tape: the crypto row in M1. Flow (funding rate), yield, regulation and supply come from Google and the pages it finds (an exchange's funding-rate page, the project's staking or token-unlock page), opened with the host's fetch tool. No OpInc and no FTP: the trend enters through M.

```
target = price × (1 + M)        band = target ± ATR(10)
swing / long hold:  M = mTrend + mFlow + mYield + mRegulation + mSupply
day trade:          M = mTrend (cap ±0.10 on every style); the others are "not charged"
```

The card is directional by the sign of M: a negative M puts the target below the price (a bearish card). It is an entry when the gap in the trade direction is at or beyond the style minimum; otherwise it is a target only. Candles, band and window follow the clock table (M0). Event lines look back 30 days on every clock. A missing flow or regulation print scores 0, labeled.

| Type | m | Scored | Cap |
|---|---|---|---|
| Sentiment | Trend | mAts × (1 − R) from M2 on the coin's clock candles (the Gate 1 checks are context only, never eliminations) | ±0.10 (aggressive uncapped on swing and long hold) |
| Sentiment | Flow | Per-8-hour funding rate × 3 × 365 = annualised; score = −clamp(annualised × 0.25); 20% annualised = −0.05; negative funding scores positive; no print 0 | ±0.05 |
| Sentiment | Yield | Staking yield × window years; above 10% scores 0; none 0 | 0 to +0.05 |
| Regulatory | Regulation | Approval, ban or enforcement inside 30 days, by impact: spot-product approval +0.03 to +0.05; enforcement −0.03 to −0.05; routine statements 0 | ±0.05 |
| Regulatory | Supply | Unlock or burn inside 30 days: an unlock of 1–3% of supply −0.01 to −0.03; a burn the mirror | ±0.03 |

<!-- file: references/log-and-cache.md -->

# M14 · Log and cache

**Read when:** the user asks for the "log", "show log" or "funnel"; cache or ledger questions; writing the forward ledger. **Depends on:** M0. **Provides:** what the log keeps, the reason codes and the ledger formats. The log is kept for every run, in the session; this module only says how.

Internal unless asked.
- **Cache first.** Every figure is stored on the ticker's row with source and as-of time; never looked up twice. Extra figures a source returns are cached too (M1).
- **Run header:** stance, style, size, clock, universes, budget, start time.
- **Lists:** ranked survivors per gate (Gate 1 by mTs, Gates 2–3 keep that order, Gate 4 by signed gap). Eliminated and parked rows keep their figures and reason.
- **Reason codes** (so counts can be summed): G1-DATA (too few bars, or zero volatility or volume), G1-NODIP, G1-PIVOT-OLD, G1-SHALLOW, G1-TREND, G1-SUPPORT, G1-BROKEN, G2-SI, G2-EPS, G2-OPINC, G2-DILUTION, G3-DEAL, G3-EPS, G3-DIV.
- **Row status:** active, cached from Gate 1, eliminated, parked, missed the cut, entry, held (report due), untested fallback, split fallback.
- **Field order:** equation fields first (ticker, price, H, d, close N before H, σ, zL, zD, RVOL_L, RVOL_D, R, L, resistance, T, mAts, mTs, shares, short interest with basis and date, dividend, EPS and Nr scores), then the rest.
- **Views:** the funnel ("100 searched → 14 passed Gate 1 → 6 Gate 2 → 4 Gate 3 → 3 entries", "(m advanced)" when fewer went on than passed, "(+k held for a report)", plus counts by reason code; `funnel(..., codes=..., advanced=..., held=...)` in C1) and the per-ticker ledger line (`ledger_line` in C1).
- **Optional file:** a JSON-lines file the user keeps (one line per run and per ticker) lets a later session reuse reports and short interest, never prices.
- **Forward ledger:** each Gate 4 entry is recorded with date, price, FTP, gap, M, the stop setting (none unless asked), the held flag (and the squeeze rating when an eval computed it); `forward_record` in C1 builds it. It lasts beyond the session only in a file or note the user keeps (the optional file above). When the user asks for the check (monthly is suggested), compare the tape with FTP, MFTP, band and any stop, the dip before each hit, and the odds model's touch rate with the realised rate; it calibrates the odds, the windows and the stops.

**Hosts without files or code** keep one ledger line per ticker in their notes and never re-look-up a figure on it: ticker | status | last gate | price | mTs | gap | OpInc | open items | reason code | reason. Printed only on request. The rest applies unchanged.

<!-- file: references/conformance-scenarios.md -->

# M15 · Conformance scenarios and code

**Read when:** testing or conformance checks. **Depends on:** all modules. **Provides:** the scenarios every host must pass and what the code covers.

Run on any host. Pass = same gate order, no estimated figure, no intermediate lists, the table shapes in M8. Numbers differ with the tape; structure must not.

1. **Default:** "scout" starts with questions; the reply states the defaults and budget in one line, then the table disclaimer, the seven-column table (Ticker, Price, FTP, FTP vs price, Rolling M, Entry type, Notes), fixed lines, stamp and funnel, or the no-results message with a step-up and fallback offer.
2. **Bearish aggressive:** names in a rally from a swing low inside a falling trend (zL < 0, R < 1, resistance holds), widest negative gap first; the eval card (not the table) carries the squeeze-risk note when the rating is elevated or high.
3. **Day trade:** Gate 1 on hourly candles and the band on 4-hour candles, lite Gate 2, every M contributor scored (dividend scaled to the 2-day window), mTs capped ±0.10, window within 2 days; a report inside the window is caution advice, not an elimination.
4. **Named ticker:** "eval [ticker]" skips the gates; one card per stock in the order eval table, inputs table, true M breakdown, advice paragraph; no entry column; "not screened" with Gate 1 flags; the stop setting (none unless asked; with a stop, its levels, reward-to-risk and the stop check; without, the dip odds) , squeeze rating and Reports check in the inputs table; news with Google or Webull as named; OpInc as an input; gap "unadjusted" if the short print is missing; advice says to re-evaluate.
5. **Gate 1 shortfall:** fewer than 20 pass the first universe; the outer loop goes back to Gate 1 on the next rung and widens until 20 pass or the ladder is used; the funnel line says so.
6. **Short list:** a conservative style on a thin tape ends under 3; refill runs before widening; the message names stance, style, size, clock and entry rules, offers a step-up, and shows no fallbacks unasked.
7. **Custom scout:** "tech under $50" filters the size ladder; Gates 1, 3, 4 run; Gate 2 only on request; the funnel line is shown; a user list is the only universe.
8. **Back-test:** figures dated on or before the start; a source showing only today's value is "data not found"; a hit table and hindsight paragraph; n is stated.
9. **Crypto:** "crypto target [coin]" asks the clock; the funding rate maps to mFlow by the formula; a negative M gives a bearish card; a day-trade trend caps at ±0.10.
10. **Squeeze scout:** prints the momentum-risk line, ranks by odds, shows rating and confidence.
11. **Odds:** after evals, on yes only; asks the odds basis with the odds question (standard unless the user picks Greeks); states the basis and its drift, annualisation and which volatility; shows target-before-stop only with a stop set (the dip odds otherwise) and the computed Greeks; on the Greeks basis every odds figure follows the Black-Scholes formulas in M10 (finish = Φ(d2)), while the eval cards and the stop check stay standard.
12. **Log view:** "funnel" shows counts by gate and reason code; "log" shows ledger lines.
13. **Budget stop:** at the call budget, finished entries are shown, stalled candidates counted by gate, and the user asked to continue; nothing is estimated.
14. **Non-entry and owned:** an overvalued name from a bullish custom scout gets non-entry advice and, if owned, the ladder against FTP and MFTP.
15. **EPS basis:** mEPS on the adjusted basis, never GAAP; the actual comes from the company release, never a calendar "actual"; consensus figures that differ resolve to their median; quarters match by period-end date.
16. **Index:** a request for one step (for example a Gate 2 run) opens only the modules the index lists for it (folder), or re-reads only those (master document).
17. **FTP:** (Mc × (1 + mTs)) / (S × (1 + s)) = P × (1 + mTs) / (1 + s), with mTs = clamp((T / P − 1) × (1 − R), ±0.10) and s capped at 0.10; Gate 1 rejects a pivot older than the window limit, a broken support or R of 1 or more.
18. **Rolling M:** dividend plus EPS plus Nr; an untested Nr scores 0, labeled; no trend row anywhere on the table or the M breakdown.
19. **Insider and options:** the M breakdown has Insider activity and Options flow rows that read "data not found" with 0.0 when nothing is found and never make the card incomplete; a reading stable against the prior one scores 0.
20. **Target-price change:** competes for one of the two news slots; never a separate row.
21. **Legs:** a row without its cached bars parks at Gate 4; a price refresh recomputes the dip leg, R, T and mTs at the new price.
22. **Dividend test:** a bullish name whose latest regular payment is below the previous regular one is eliminated (G3-DIV); a special payout does not count; a payer whose previous regular payment is not found parks.
23. **Inner loop:** a figure missing from the first source steps to the next source in M1's order; a figure already cached is never looked up again; a source that fails twice in a row is skipped for the run; an empty filtered insider page is confirmed once before it scores "no trades".
24. **Stops:** no stop anywhere unless the user asks; the table prints a stop line only for a static stop the user set; before the eval cards the trailing-stop question is asked once (a day trade asks about a static stop); a named percent or cap is used as given, a yes with no number uses the style maximum; with a stop the card shows the stop check, and under 50% target-before-stop it reads "not an entry at this stop".
25. **Report hold:** an entry with a report due within 5 trading days shows "(held)" and "Held: report due [date]; re-run after it", does not count toward 3, and the funnel adds "(+k held for a report)"; its Plan opens "Held until the report on [date]: re-run after it", and a row that is not an entry reads only "Report due [date]".
26. **Price refresh:** the whole current candle is replaced (high, low, close, volume); with the market open the partial volume is left out of RVOL_D and the volume base.
27. **Funnel and sector:** the funnel reads "passed Gate 1 (m advanced)" when fewer went on than passed; a sector line prints when 3 or more entries, or more than half, share a sector.

## Code (C1–C4)

`scripts/scout_calc.py` (C1) holds the calculators and gate checks: the pivot and dip legs, decay ratio, trend price and mTs, FTP and gap, every M score (dividend, adjusted EPS, Nr, change-based insider and options, target-price change), entry cut, the stop settings (stop question, resolved percent and cap, trailing stop, stop in force, first lift, stop check), reward-to-risk, target-before-stop, dip odds before MFTP, odds, Greeks, the odds basis (standard or Greeks) and the odds report, consensus median, quarter match by date, sector note, realised volatility, squeeze rating and scout, crypto M and target, Reports check, the gate checks (size door, hygiene, completeness, excerpt rule, Gate 1 batch, Gate 2 tests with borderline and adjusted verdicts, cash deal, EPS, dividend, trading days, staleness, splits), the Gate 4 row scorer, the eval card, the advice Plan and Context, the run helpers (opening questions with the one-line default statement, the call budget counter), and the formatters (Gate 4 table, notes cell, stamp, funnel with counts by reason code, eval card, no-results message, fallback tables, ledger line, forward record, batch back-test summary). `scripts/test_scout_calc.py` (C2) tests them with known inputs, including the Worked arithmetic.

`scripts/scout_harness.py` (C3) is a test bed, never used on a live run. It runs the written loop rules against injected sources: the M1 inner loop (cache first, source order, partial answers, dead-source skip, EDGAR replacing other figures), Gates 1–4 (held entries shown, not counted), trigger A, trigger B (refill capped at 3 rounds, then widen; stop widening with 1 or 2 entries past half the budget), the budget stop, the completion pass and the fallbacks. `scripts/test_scout_harness.py` (C4) proves those rules hold together: nothing is looked up twice, short interest is tested before any statement lookup, the outer loop widens until 20 pass Gate 1, the refill runs before widening, a held entry does not fill the count, the funnel shows the advanced count, the bearish mirror and the day-trade lite Gate 2.

On a live run the inner loops, the outer loop and the budget are run by the AI from M1 and M7 with the host's live tools, because the data tools belong to the AI, not to the Python sandbox; C3 checks the same rules on test data. Run the tests from the skill folder with `python3 -I scripts/test_scout_calc.py` and `python3 -I scripts/test_scout_harness.py` (master document: save C1 to C4 in one folder first). Where the rules and the code differ, the rules govern and the code is fixed.

<!-- file: scripts/scout_calc.py -->

# C1 · `scripts/scout_calc.py` (calculators and gate checks)

Save this block as `scripts/scout_calc.py`, with the other code blocks in one folder. Do not read it on a normal run.

```python
"""Market Scout v2.0 calculators. Python 3 standard library only.

Every number Market Scout prints is computed here when the host can run Python. The rules text governs: where this
file and the rules differ, the rules win and this file is fixed. Inputs are plain dicts of figures the live tools
found; nothing here fetches data. Sections: constants, trend and FTP, M scores, entry and risk, odds and squeeze,
crypto, gate checks, Gate 1 batch, Gate 4 row, eval card, output formatters.
"""
import datetime
import math
from dataclasses import dataclass
from math import erf, log as _ln, sqrt

# ----------------------------------------------------------------------------- constants
STYLE_WINDOWS = {"conservative": (0.02, 0.05), "normal": (0.03, 0.08), "aggressive": (0.05, 0.10)}   # (entry minimum, style maximum)
HARD_CAP = 0.10            # style maximum ceiling; a stop percent or cap the user names is used as given
MTS_CAP = 0.10             # mTs cap, every stock clock (day trade included)
FAIR_BAND = 0.005          # fair to FTP: gap within +/-0.5% inclusive
GAP_M_MIN = 0.05           # Gap plus M: rolling M needed to close a wrong-side gap
SHORT_CAP = 0.10           # short interest used in FTP, capped
EPS_STABLE, EPS_ABS_FLOOR = 0.01, 0.02         # Gate 2 EPS stable band: larger of 1% of |year-ago| or $0.02
OPINC_GROWTH_MIN = -0.01                       # bullish OpInc growth y/y
BEAR_OPINC_GROWTH_MAX = 0.05                   # bearish OpInc growth y/y (above it eliminates)
OPINC_BASE_MIN = 0.01                          # |year-ago OpInc| under 1% of year-ago revenue: growth untested
SHARES_RISE_MAX = 0.05                         # bullish dilution limit y/y
SHORT_STABLE = 0.01                            # short interest change vs prior print, relative
BORDERLINE = 0.02                              # within 2% of a threshold: EDGAR confirms before eliminating
EPS_MISS = 0.01                                # Gate 3 surprise beyond this eliminates; mEPS 0 inside it
EPS_M_SCALE, EPS_M_CAP = 0.3, 0.03
NR_M_SCALE, NR_M_CAP, NR_DEAD_ZONE = 0.1, 0.03, 0.02    # mNr = OpInc growth y/y x 0.1, +/-0.03, 0 within +/-2%
DIV_M_CAP, DIV_YIELD_MAX = 0.05, 0.10
NEWS_CAP = 0.03
INSIDER_CAP = OPTIONS_CAP = 0.02
INSIDER_FLOOR = 100_000
STALE_DAYS = 135
REPORT_SOON_TRADING_DAYS = 5                   # one earnings window: a trading week (holds an entry; never an elimination)
FALLBACK_GAP_CAP = 0.05
SQUEEZE_RATING_CUTS = (0.10, 0.20)
REPORTS_RATE, REPORTS_GROWTH, REPORTS_BAND = 0.08, 0.03, (0.5, 2.0)
FINANCIAL_SECTORS = ("bank", "broker", "insurance", "mortgage_reit")   # insurance = P&C, life, reinsurance
CLOCKS = {"day": {"clock": "day trade", "candle": "4h", "window": "within 2 days", "T": 2 / 252, "per_year": 252 * 4},
          "swing": {"clock": "swing", "candle": "1d", "window": "six months", "T": 0.5, "per_year": 252},
          "hold": {"clock": "long hold", "candle": "1wk", "window": "52 weeks", "T": 1.0, "per_year": 52}}
COIN_PER_YEAR = {"day": 365 * 6, "swing": 365, "hold": 52}
# Stock 4-hour candles: 252 x the candles the source prints per trading day (4 for a 16-hour session with pre- and
# after-market); pass per_year to odds_report when the source prints a different count.
DISCLAIMER = ("Nothing here is guaranteed or financial advice. These are model estimates from prices and reports "
              "available at the time. Do your own due diligence, double-check prices and inputs, and re-evaluate "
              "whenever news or financial reports come out.")
REASON_CODES = ("G1-DATA", "G1-NODIP", "G1-PIVOT-OLD", "G1-SHALLOW", "G1-TREND", "G1-SUPPORT", "G1-BROKEN", "G2-SI", "G2-EPS", "G2-OPINC", "G2-DILUTION",
                "G3-DEAL", "G3-EPS", "G3-DIV")


@dataclass
class Params:
    stance: str = "bullish"        # bullish | bearish
    style: str = "normal"          # conservative | normal | aggressive
    size: str = "large"            # large | mid | small | custom
    clock: str = "swing"           # day | swing | hold
    stop_pct: float = None         # static stop percent, only when the user asks ("stop 3%"); None = no stop
    trail_pct: float = None        # trailing stop percent through the window (asked at the eval cards); None = no trail
                                   # set both from resolve_stop, which applies any cap the user names
    today: datetime.date = None

    def __post_init__(self):
        self.clock = {"day trade": "day", "long hold": "hold"}.get(self.clock, self.clock)
        self.today = self.today or datetime.date.today()

    @property
    def side(self):
        return 1 if self.stance == "bullish" else -1

    @property
    def style_min(self):
        return STYLE_WINDOWS[self.style][0]

    @property
    def style_max(self):
        return min(STYLE_WINDOWS[self.style][1], HARD_CAP)

    @property
    def stop_used(self):
        """Static stop percent, or None: there is no stop unless the user asks for one."""
        return self.stop_pct or None

    @property
    def trail_used(self):
        """Trailing stop percent, or None. A day trade never trails (static stop only)."""
        return None if self.clock == "day" else (self.trail_pct or None)

    @property
    def has_stop(self):
        return bool(self.stop_used or self.trail_used)

    @property
    def clk(self):
        return CLOCKS[self.clock]


def _clamp(x, cap):
    return max(-cap, min(cap, x))


def _rel(new, old):
    return None if new is None or old in (None, 0) else (new - old) / abs(old)


def resolve_stop(wanted, pct=None, cap=None, style="normal"):
    """The stop or trail percent from the user's answer. wanted False or None: no stop (None). A percent the user names
    is used as given, held to a cap only when the user names one. Yes with no percent: the cap the user names, else the
    style maximum (conservative 5%, normal 8%, aggressive 10%)."""
    if not wanted:
        return None
    if pct:
        return min(pct, cap) if cap else pct
    return cap or min(STYLE_WINDOWS[style][1], HARD_CAP)


def stop_question(params):
    """The one question asked when the user picks names for eval cards (never before the scout)."""
    if params.clock == "day":
        return ("Day trade: set a static stop for these cards? If yes, at what percentage (no number: the style maximum, "
                f"{params.style_max:.0%})? No answer: no stop.")
    return ("Apply a trailing stop through the window for these cards? If yes, at what percentage (no number: the style "
            f"maximum, {params.style_max:.0%}, which is also the cap unless you name one)? No answer: no stop.")


def consensus_median(figures):
    """Consensus EPS when sources disagree: the median of the figures found (the log keeps each with its source and
    date). A company guide is not a consensus figure and is never mixed in."""
    v = sorted(x for x in figures or [] if x is not None)
    if not v:
        return None
    n = len(v)
    return v[n // 2] if n % 2 else (v[n // 2 - 1] + v[n // 2]) / 2


def match_quarter(rows, period_end, tolerance_days=10):
    """The row whose period end matches the quarter in hand (within a few days for 52/53-week calendars). Quarters are
    matched by period-end date, never by a fiscal label, which calendars can mislabel."""
    try:
        target = datetime.date.fromisoformat(str(period_end)[:10])
    except ValueError:
        return None
    best = None
    for r in rows or []:
        try:
            gap = abs((datetime.date.fromisoformat(str(r.get("period_end"))[:10]) - target).days)
        except (TypeError, ValueError):
            continue
        if gap <= tolerance_days and (best is None or gap < best[0]):
            best = (gap, r)
    return best[1] if best else None


def sector_note(rows, entries_only=True):
    """One line under the Gate 4 table when 3 or more entries, or more than half of them, share a sector."""
    rs = [r for r in rows if r.get("sector") and (r.get("entry") or not entries_only) and not r.get("held")]
    if not rs:
        return ""
    count = {}
    for r in rs:
        count[r["sector"]] = count.get(r["sector"], 0) + 1
    sec, k = max(count.items(), key=lambda x: x[1])
    return f"Sector note: {k} of {len(rs)} entries are {sec}." if k >= 3 or (len(rs) > 1 and k > len(rs) / 2) else ""


# ----------------------------------------------------------------------------- run helpers
DEFAULT_CALL_BUDGET = 400
BUDGET_SPLIT = {"Gate 1": 0.40, "Gate 2": 0.30, "Gate 3": 0.10, "Gate 4 and cards": 0.20}


class BudgetStop(Exception):
    """Raised when the call budget is spent."""


class CallBudget:
    """Running count of source calls (a retry counts once). max_calls None = unlimited."""

    def __init__(self, max_calls=DEFAULT_CALL_BUDGET):
        self.max, self.used = max_calls, 0

    def spend(self, n=1):
        self.used += n
        if self.max is not None and self.used > self.max:
            raise BudgetStop(f"call budget {self.max} spent")

    @property
    def remaining(self):
        return None if self.max is None else max(0, self.max - self.used)

    @property
    def over_half(self):
        return self.max is not None and self.used > self.max / 2

    def gate_share(self, gate):
        """Suggested calls for one part of the run (BUDGET_SPLIT); None when unlimited."""
        return None if self.max is None else round(self.max * BUDGET_SPLIT[gate])


OPENING_QUESTIONS = [("stance", "Bullish or bearish?", "bullish"),
                     ("style", "Style: conservative, normal or aggressive?", "normal"),
                     ("size", "Size: large, mid, small or mid/small?", "large"),
                     ("clock", "Clock: day trade, swing or long hold?", "swing"),
                     ("mode", "Auto-scout, custom scout or a named list?", "auto"),
                     ("backtest", "Back-test, or a live run?", "live")]


def opening_questions(known=None, budget=DEFAULT_CALL_BUDGET):
    """Questions not yet answered, and the one-line default statement used when the user leaves them open."""
    known = known or {}
    ask = [q for k, q, _ in OPENING_QUESTIONS if k not in known]
    d = {k: known.get(k, v) for k, _, v in OPENING_QUESTIONS}
    line = (f"Running a {d['style']} {d['stance']} {d['size']}-cap {d['clock']} {d['mode']}-scout ({d['backtest']}), "
            f"call budget {budget if budget is not None else 'unlimited'}.")
    return ask, line


# ----------------------------------------------------------------------------- trend, dip and FTP
GATE1 = {"day": {"W": 15, "age_max": 12, "N": 60},          # hourly candles
         "swing": {"W": 15, "age_max": 12, "N": 126},       # daily
         "hold": {"W": 30, "age_max": 25, "N": 252}}        # daily
AGE_MIN, SIGMA_N, VOL_BASE, SUPPORT_LOOK, RES_LOOK, ATR_N = 2, 100, 100, 21, 252, 10


def atr(highs, lows, closes, n=ATR_N):
    """Average true range over the last n bars (arrays oldest to newest)."""
    t = len(closes) - 1
    trs = [max(highs[i] - lows[i], abs(highs[i] - closes[i - 1]), abs(lows[i] - closes[i - 1]))
           for i in range(t - n + 1, t + 1)]
    return sum(trs) / n


def _ols_slope(y):
    n = len(y)
    mx, my = (n - 1) / 2, sum(y) / n
    return sum((i - mx) * (v - my) for i, v in enumerate(y)) / sum((i - mx) ** 2 for i in range(n))


def legs_from_inputs(price, pivot, pivot_n, sigma, d, N, rvol_l, rvol_d, slope, cap_level, stance="bullish",
                     cap=MTS_CAP):
    """mTs from the two legs. pivot = H (bullish swing high; bearish swing low), pivot_n = close N bars before it,
    sigma = daily log-return volatility over the 100 bars to the pivot, d = bars since the pivot, rvol_* = leg volume
    / 100-bar volume, slope = OLS slope of ln(close) over the trend leg, cap_level = resistance (bullish) or support
    (bearish). Returns zL, zD, R, T, mAts, mTs."""
    zl = math.log(pivot / pivot_n) / (sigma * math.sqrt(N))
    zd = math.log(price / pivot) / (sigma * math.sqrt(d))
    r = -(zd * rvol_d) / (zl * rvol_l) if zl and rvol_l else float("inf")
    t_raw = pivot * math.exp(slope * d)
    target = min(t_raw, cap_level) if stance == "bullish" else max(t_raw, cap_level)
    mats = target / price - 1
    return {"zL": zl, "zD": zd, "R": r, "T": target, "mAts": mats, "mTs": _clamp(mats * (1 - r), cap)}


def dip_legs(closes, highs, lows, volumes, params, price=None, named=False, partial=False):
    """Gate 1 dip filter and mTs from bars (oldest to newest; the last bar is P, or price replaces it on a refresh).
    Bullish: swing high, dip below it; bearish mirrors (swing low, rally above it). Returns (code, fields);
    code is 'PASS' or the first G1 reason code. named=True (a named eval): no check eliminates; the legs are always
    computed, failed checks are listed in fields['g1_flags'], and a trend that is not rising (falling for bearish)
    scores as broken (R = inf, so mTs sits at the cap against the stance). partial=True: the current candle is still
    in progress (market open), so its volume is left out of RVOL_D and the 100-candle base; its price is still P."""
    g, side = GATE1[params.clock], params.side
    c = list(closes)
    if price is not None:
        c[-1] = price
    t, W, N = len(c) - 1, g["W"], g["N"]
    if t < max(N + W, SIGMA_N + W, VOL_BASE) + 2:
        return "G1-DATA", {}
    win = c[t - W + 1:t + 1]
    piv = t - W + 1 + (win.index(max(win)) if side == 1 else win.index(min(win)))
    d, P, H = t - piv, c[t], c[piv]
    f = {"P": P, "H": H, "d": d, "res_bars": min(RES_LOOK, piv)}
    flags = []

    def fail(code):
        flags.append(code)
        return not named

    if d < AGE_MIN and fail("G1-NODIP"):
        return "G1-NODIP", f
    if d > g["age_max"] and fail("G1-PIVOT-OLD"):
        return "G1-PIVOT-OLD", f
    atrp = atr(highs, lows, c) / P
    move = P / H - 1
    f.update(atr_pct=atrp, dip=move)
    if side * move > -atrp and fail("G1-SHALLOW"):
        return "G1-SHALLOW", f
    lr = [math.log(c[i] / c[i - 1]) for i in range(piv - SIGMA_N + 1, piv + 1)]
    mu = sum(lr) / len(lr)
    sigma = math.sqrt(sum((x - mu) ** 2 for x in lr) / (len(lr) - 1))
    vt = t - 1 if partial else t                            # last candle whose volume is complete
    base = sum(volumes[vt - VOL_BASE + 1:vt + 1]) / VOL_BASE
    if sigma <= 0 or base <= 0:
        return "G1-DATA", f
    rvl = sum(volumes[piv - N + 1:piv + 1]) / N / base
    nd = vt - piv
    rvd = sum(volumes[piv + 1:vt + 1]) / nd / base if nd > 0 else 0.0
    slope = _ols_slope([math.log(x) for x in c[piv - N + 1:piv + 1]])
    zl = math.log(H / c[piv - N]) / (sigma * math.sqrt(N))
    f.update(sigma=sigma, zL=zl, rvol_l=rvl, rvol_d=rvd, slope=slope, pivot_n=c[piv - N])
    trend_ok = side * zl > 0
    if not trend_ok and fail("G1-TREND"):
        return "G1-TREND", f
    prior = c[piv - SUPPORT_LOOK:piv]
    level = min(prior) if side == 1 else max(prior)
    f["support"] = level
    if side * (P - level) <= 0 and fail("G1-SUPPORT"):
        return "G1-SUPPORT", f
    hist = c[max(0, piv - RES_LOOK):piv]
    cap_level = max(H, max(hist)) if side == 1 else min(H, min(hist))
    if d:
        legs = legs_from_inputs(P, H, c[piv - N], sigma, d, N, rvl, rvd, slope, cap_level, params.stance)
    else:                                                   # at the pivot (named eval): no dip leg
        legs = {"zL": zl, "zD": 0.0, "R": 0.0, "T": H, "mAts": H / P - 1, "mTs": _clamp(H / P - 1, MTS_CAP)}
    if not trend_ok:                                        # named eval: a trend against the stance is broken
        legs.update(R=float("inf"), mTs=-side * MTS_CAP)
    f.update(cap_level=cap_level, g1_flags=flags, **legs)
    if legs["R"] >= 1 and fail("G1-BROKEN"):
        return "G1-BROKEN", f
    return ("PASS" if not flags else flags[0]), f


def gap_label(gap):
    return "fair" if abs(gap) <= FAIR_BAND else "undervalued" if gap > 0 else "overvalued"


def ftp_calc(price, mts, s, shares=None):
    """FTP = (Mc x (1 + mTs)) / (S x (1 + s)) = P x (1 + mTs) / (1 + s). s = short interest as a decimal of float,
    capped at 10% (0 when the print is missing on a named eval: the gap is then 'unadjusted'). Shares only feed the
    Mc, TAW (Mc x (1 + mTs)) and Ads (S x (1 + s)) display lines."""
    s = min(max(s or 0.0, 0.0), SHORT_CAP)
    if price <= 0 or 1 + mts <= 0:
        return None
    ftp = price * (1 + mts) / (1 + s)
    gap = round(ftp / price - 1, 6)
    mc = price * shares if shares else None
    return {"ftp": ftp, "gap": gap, "label": gap_label(gap), "mts": mts, "s_used": s,
            "mc": mc, "taw": mc * (1 + mts) if mc else None, "ads": shares * (1 + s) if shares else None}


def band(ftp, true_m, atr10):
    mftp = ftp * (1 + true_m)
    return {"mftp": mftp, "low": mftp - atr10, "mid": mftp, "high": mftp + atr10}


# ----------------------------------------------------------------------------- M scores
def annual_dividend(regular_payment, per_year):
    """Latest regular payment annualised by its schedule (quarterly 4, semi-annual 2, monthly 12). Specials excluded."""
    return regular_payment * per_year if regular_payment else 0.0


def dividend_m(annual, price, T, stance):
    """Yield x window years, 0 to +0.05; yield above 10% scores 0; bearish 0; no dividend 0."""
    if not annual or stance == "bearish":
        return 0.0
    y = annual / price
    return 0.0 if y > DIV_YIELD_MAX else min(DIV_M_CAP, max(0.0, y * T))


def eps_surprise(actual, base):
    return None if actual is None or base in (None, 0) else (actual - base) / abs(base)


def eps_m(actual, guide=None, consensus=None):
    """Adjusted actual vs guide (consensus as backup): surprise x 0.3 within +/-0.03, 0 within 1%. None = incomplete."""
    x = eps_surprise(actual, guide if guide not in (None, 0) else consensus)
    if x is None:
        return None
    return 0.0 if abs(x) <= EPS_MISS else _clamp(x * EPS_M_SCALE, EPS_M_CAP)


def adjusted_eps(reported, item_per_share=None, item_labeled=False, company_adjusted=None):
    """Adjusted basis, never GAAP: the company's own adjusted EPS; else reported minus a labeled item's stated per-share
    amount; else reported when nothing is labeled. A labeled item with no per-share amount: None (no basis)."""
    if company_adjusted is not None:
        return company_adjusted
    if item_labeled:
        return None if item_per_share is None else reported - item_per_share
    return reported


def _insider_window(trades, mc):
    """Net direction of one 90-day window: Form 4 open-market P and S, $100k floor. The caller marks plan=True on sales
    under a disclosed 10b5-1 plan and on same-day sales after an option exercise (code S with M); those are excluded. Blend of headcount (buyer +1, seller -0.5, CEO or CFO double) and dollar delta per 0.1% of Mc."""
    per = {}
    for t in trades or []:
        if t.get("kind") in ("P", "S") and (t.get("value") or 0) >= INSIDER_FLOOR and not t.get("plan"):
            w = per.setdefault(t["insider"], {"P": 0.0, "S": 0.0, "role": t.get("role", "")})
            w[t["kind"]] += t["value"]
    side = {w_: (1 if v["P"] >= v["S"] else -1) for w_, v in per.items()}
    head = sum((2.0 if per[w_]["role"] in ("CEO", "CFO") else 1.0) * (1.0 if sd > 0 else -0.5) for w_, sd in side.items())
    dollars = sum(v["P"] - v["S"] for v in per.values())
    net = 0.5 * head + 0.5 * (dollars / (0.001 * mc) if mc else 0.0)
    direction = 0 if not per or net == 0 else (1 if net > 0 else -1)
    on_side = [w_ for w_, sd in side.items() if sd == direction]
    return {"direction": direction, "count": len(on_side),
            "chief": any(per[w_]["role"] in ("CEO", "CFO") for w_ in on_side)}


def insider_m(current, prior, mc=None, price_move=None):
    """Change-based, +/-0.02. Current 90 days vs the prior 90 days. 0: no trades, or the same direction as before.
    0.005: new activity, one insider. 0.01: a flip, or 2+ insiders newly on one side. 0.015: a flip with 3+ insiders or
    the CEO/CFO. 0.02: that, and against the price move. None (not found) scores 0 with a note."""
    if current is None:
        return 0.0
    c, p = _insider_window(current, mc), _insider_window(prior, mc)
    d = c["direction"]
    if d == 0 or d == p["direction"]:
        return 0.0
    strong = c["count"] >= 3 or c["chief"]
    if p["direction"] == 0:
        score = 0.01 if c["count"] >= 2 else 0.005
    else:
        score = 0.01
        if strong:
            score = 0.02 if price_move is not None and d * price_move < 0 else 0.015
    return d * score


def options_m(pc_now, pc_baseline, unusual_side=0, price_move=None):
    """Change-based, +/-0.02. Put/call volume ratio vs its baseline (5-session average, else the prior session).
    Within +/-20%: 0. A 20-40% shift: 0.005; over 40%: 0.01 (toward calls +, toward puts -). +0.005 for unusual sweeps
    or blocks on the same side (unusual_side +1 calls, -1 puts); +0.005 when that side is against the price move."""
    if pc_now is None or not pc_baseline:
        return 0.0
    shift = pc_now / pc_baseline - 1
    if abs(shift) <= 0.20:
        return 0.0
    d = -1 if shift > 0 else 1                                  # more puts is bearish, more calls bullish
    score = 0.005 if abs(shift) <= 0.40 else 0.01
    if unusual_side == d:
        score += 0.005
    if price_move is not None and d * price_move < 0:
        score += 0.005
    return d * min(score, OPTIONS_CAP)


def target_change_m(revisions):
    """News type 'analyst target-price change': revisions = [(firm, pct_change)] inside 30 days, distinct firms.
    Median under 2% in size 0; at 2% 0.01, +0.00125 per further 1%, cap 0.02 at 10%+. One firm caps at 0.01."""
    latest = {}
    for firm, pct in revisions or []:
        latest[firm] = pct
    vals = sorted(latest.values())
    if not vals:
        return 0.0
    n = len(vals)
    med = vals[n // 2] if n % 2 else (vals[n // 2 - 1] + vals[n // 2]) / 2
    size = abs(med)
    if size < 0.02:
        return 0.0
    score = min(0.02, 0.01 + 0.00125 * (size * 100 - 2))
    if n == 1:
        score = min(score, 0.01)
    return score if med > 0 else -score


def nr_m(opinc_growth):
    """Net revenue (OpInc) growth y/y x 0.1 within +/-0.03; 0 within +/-2%. None (year-ago not found or base too small)
    scores 0, labeled 'untested', and never makes M incomplete."""
    if opinc_growth is None or abs(opinc_growth) <= NR_DEAD_ZONE:
        return 0.0
    return _clamp(opinc_growth * NR_M_SCALE, NR_M_CAP)


def rolling_m(m_div, m_eps, m_nr=0.0):
    """Required contributors: dividend + EPS + Nr. Shown on the Gate 4 table, never applied there."""
    return m_div + m_eps + m_nr


def true_m(m_div, m_eps, m_nr=0.0, m_insider=0.0, m_options=0.0, news1=0.0, news2=0.0):
    """Rolling M plus the eval-only contributors (insider, options, two news). No cap on the total."""
    return (rolling_m(m_div, m_eps, m_nr) + _clamp(m_insider, INSIDER_CAP) + _clamp(m_options, OPTIONS_CAP)
            + _clamp(news1, NEWS_CAP) + _clamp(news2, NEWS_CAP))


# ----------------------------------------------------------------------------- entry and risk
def classify_entry(gap, m, stance, minimum):
    """Value: gap on the trade side beyond the fair band (+/-0.5%); rolling M not required.
    Fair plus M: gap within the fair band and rolling M at or beyond the style minimum.
    Gap plus M: gap on the wrong side beyond the fair band, rolling M at or beyond +0.05 on the trade side,
    and FTP x (1 + M) on the trade side of price. Else None."""
    if gap is None or m is None:
        return None
    s = 1 if stance == "bullish" else -1
    applied = (1 + gap) * (1 + m) - 1
    if s * gap > FAIR_BAND:
        return "Value"
    if abs(gap) <= FAIR_BAND:
        return "Fair plus M" if s * m >= minimum else None
    if s * m >= GAP_M_MIN and s * applied > 0:
        return "Gap plus M"
    return None


def stop_price(price, stance, pct):
    return price * (1 - pct) if stance == "bullish" else price * (1 + pct)


def trailing_stop(extreme_close, stance, pct):
    """Trail under the highest close since entry (bearish: over the lowest close); at entry the extreme close is P."""
    return extreme_close * (1 - pct) if stance == "bullish" else extreme_close * (1 + pct)


def stop_in_force(static, trail, stance):
    """Both set: the higher of the two for a long, the lower for a short, so the stop only moves the trade's way."""
    return max(static, trail) if stance == "bullish" else min(static, trail)


def reward_to_risk(price, target, stop, stance):
    risk = price - stop if stance == "bullish" else stop - price
    gain = target - price if stance == "bullish" else price - target
    return None if risk <= 0 else gain / risk


def target_before_stop(price, target, stop, stance, basis="standard"):
    """standard (zero log drift): ln(P/stop) / ln(target/stop) for a long; ln(stop/P) / ln(stop/target) for a short.
    greeks (zero-rate Black-Scholes, price a martingale): (P - stop) / (target - stop); short (stop - P) / (stop - target).
    None if the target or stop is off side. The card's stop check always uses standard (M6)."""
    if basis not in ODDS_BASES:
        raise ValueError(f"basis must be one of {ODDS_BASES}")
    on_side = stop < price < target if stance == "bullish" else target < price < stop
    if not on_side:
        return None
    if basis == "greeks":
        return (price - stop) / (target - stop)
    if stance == "bullish":
        return _ln(price / stop) / _ln(target / stop)
    return _ln(stop / price) / _ln(stop / target)


def reports_check(cfo_ttm, assets, cash, debt, mc):
    """Sanity line only: (CFO_TTM - g x Assets) / (r - g) + cash - debt vs Mc; flag if value <= 0 or ratio outside 0.5-2x."""
    if None in (cfo_ttm, assets, cash, debt) or not mc or mc <= 0:
        return None
    value = (cfo_ttm - REPORTS_GROWTH * assets) / (REPORTS_RATE - REPORTS_GROWTH) + cash - debt
    ratio = value / mc
    return {"value": value, "ratio": ratio, "flag": not (value > 0 and REPORTS_BAND[0] <= ratio <= REPORTS_BAND[1])}


def lockable(price, mftp, low, high, stance):
    """The near band edge is on the trade side of the price and the band (ATR) is not wider than price-to-MFTP."""
    near_ok = low > price if stance == "bullish" else high < price
    return near_ok and (high - low) / 2 <= abs(mftp - price)


# ----------------------------------------------------------------------------- odds and squeeze
def phi(x):
    return 0.5 * (1 + erf(x / sqrt(2)))


def realised_vol(closes, per_year):
    """Annualised standard deviation of log returns of consecutive closes (oldest first)."""
    r = [_ln(b / a) for a, b in zip(closes, closes[1:]) if a > 0 and b > 0]
    if len(r) < 2:
        return None
    mu = sum(r) / len(r)
    return sqrt(sum((x - mu) ** 2 for x in r) / (len(r) - 1) * per_year)


ODDS_BASES = ("standard", "greeks")   # standard (default): zero drift in log price; greeks: Black-Scholes, zero rate


def odds_basis_question():
    """Asked once with the odds question after the cards (M10). No answer, or anything else: standard."""
    return ("Odds basis: standard (zero drift in log price, the default) or Greeks (Black-Scholes, zero rate: the "
            "finish odds are N(d2), the same model as the Greeks)?")


def _d1d2(target, price, sigma, T):
    sq = sigma * sqrt(T)
    d1 = (_ln(price / target) + 0.5 * sigma * sigma * T) / sq
    return d1, d1 - sq


def odds(target, price, sigma, T, stance="bullish", basis="standard"):
    """standard: zero drift in log price. d = ln(target/P) / (sigma sqrt T) (bearish ln(P/target));
    finish = 1 - Phi(d); touch = min(1, 2 (1 - Phi(d))).
    greeks: Black-Scholes, zero rate (log drift -sigma^2/2), strike = target, expiry = the window.
    bullish finish = Phi(d2), touch = min(1, Phi(d2) + (P/K) Phi(d1)); bearish finish = Phi(-d2),
    touch = min(1, Phi(-d2) + (P/K) Phi(-d1))."""
    if basis not in ODDS_BASES:
        raise ValueError(f"basis must be one of {ODDS_BASES}")
    if basis == "standard":
        d = (_ln(target / price) if stance == "bullish" else _ln(price / target)) / (sigma * sqrt(T))
        return {"basis": basis, "d": d, "finish": 1 - phi(d), "touch": min(1.0, 2 * (1 - phi(d)))}
    d1, d2 = _d1d2(target, price, sigma, T)
    s = 1 if stance == "bullish" else -1
    finish = phi(s * d2)
    return {"basis": basis, "d1": d1, "d2": d2, "finish": finish, "touch": min(1.0, finish + price / target * phi(s * d1))}


def greeks(target, price, sigma, T, stance="bullish", days_per_year=252):
    """Black-Scholes Greeks, zero rate, no dividend, for the target as an option: a call struck at MFTP (bullish) or a
    put (bearish), expiring at the target window. sigma annualised, T in years. Delta per $1 of price; gamma per $1;
    vega per 1 volatility point (0.01); theta per year and per day (252 stock trading days, 365 for a coin)."""
    if not sigma or sigma <= 0 or T <= 0 or price <= 0 or target <= 0:
        return None
    sq = sigma * sqrt(T)
    d1, d2 = _d1d2(target, price, sigma, T)
    pdf = math.exp(-0.5 * d1 * d1) / sqrt(2 * math.pi)
    theta_year = -price * pdf * sigma / (2 * sqrt(T))
    return {"d1": d1, "d2": d2, "delta": phi(d1) if stance == "bullish" else phi(d1) - 1,
            "gamma": pdf / (price * sq), "vega": price * pdf * sqrt(T) / 100,
            "theta_year": theta_year, "theta_day": theta_year / days_per_year}


def odds_report(price, mftp, stop=None, sigma=None, clock="swing", stance="bullish", vol_source="realised", coin=False,
                per_year=None, basis="standard"):
    """Everything the odds step prints, from computed inputs only: finish and touch odds for MFTP inside the clock window,
    target-before-stop (stop set) or the dip odds (no stop), and the Greeks. sigma = annualised volatility (implied if a
    print exists, otherwise realised_vol over the last 100 clock candles with per_year from CLOCKS or COIN_PER_YEAR);
    vol_source labels it. basis = the user's answer to odds_basis_question: "standard" (default) or "greeks"; finish,
    touch, target-before-stop and dip odds all follow it, and "drift" says which."""
    clock = {"day trade": "day", "long hold": "hold"}.get(clock, clock)
    if not sigma or sigma <= 0:
        return None
    T = CLOCKS[clock]["T"]
    o = odds(mftp, price, sigma, T, stance, basis)
    drift = ("zero in log price (median price flat)" if basis == "standard"
             else "Black-Scholes, zero rate (log drift -sigma^2/2; price flat on average)")
    return {**o, "T": T, "sigma": sigma, "vol_source": vol_source, "drift": drift,
            "per_year": per_year or (COIN_PER_YEAR if coin else {k: v["per_year"] for k, v in CLOCKS.items()})[clock],
            "target_before_stop": target_before_stop(price, mftp, stop, stance, basis) if stop else None,
            "dip_odds": dip_odds(price, mftp, stance, basis),
            "greeks": greeks(mftp, price, sigma, T, stance, 365 if coin else 252)}


def crowding(s, days_to_cover=None, rel_volume=None):
    parts = [(0.5, None if s is None else min(1.0, s / 0.30)),
             (0.3, None if days_to_cover is None else min(1.0, days_to_cover / 10)),
             (0.2, None if rel_volume is None else min(1.0, max(rel_volume - 1, 0) / 2))]
    have = [(w, v) for w, v in parts if v is not None]
    if not have:
        return None, 0.0
    tw = sum(w for w, _ in have)
    return sum(w * v for w, v in have) / tw, tw


def squeeze_rating(price, s, sigma, style, clock, days_to_cover=None, rel_volume=None):
    """Odds of touching +style maximum inside the clock window x crowding. None if s or sigma is missing."""
    if s is None or not sigma:
        return None
    crowd, conf = crowding(s, days_to_cover, rel_volume)
    top = min(STYLE_WINDOWS[style][1], HARD_CAP)
    touch = odds(price * (1 + top), price, sigma, CLOCKS[clock]["T"])["touch"]
    p = touch * crowd
    lo, hi = SQUEEZE_RATING_CUTS
    return {"odds": p, "touch": touch, "crowding": crowd, "confidence": conf, "move": top,
            "rating": "low" if p < lo else "elevated" if p < hi else "high"}


def squeeze_scout(rows, style="normal"):
    """Squeeze scout Steps 1-3 (daily candles). Step 1: s >= 15%, price > $5, dollar volume > $20M, up over 5 candles,
    no cash deal at or above the tape. Step 2: days to cover >= 5 or short rose; latest EPS a beat or in line within 1%
    (a missing days-to-cover print does not drop the name). Step 3: rank by squeeze odds, then s."""
    kept = []
    for r in rows:
        s = r.get("short")
        if s is None or s < 0.15 or r.get("price", 0) <= 5 or r.get("dollar_volume", 0) <= 20e6:
            continue
        if (r.get("five_candle") or 0) <= 0 or r.get("cash_deal_blocks"):
            continue
        dtc = r.get("days_to_cover")
        if dtc is not None and dtc < 5 and not r.get("short_rose"):
            continue
        if r.get("eps_surprise") is not None and r["eps_surprise"] < -EPS_MISS:
            continue
        q = squeeze_rating(r["price"], s, r.get("sigma"), style, "swing", dtc, r.get("rel_volume"))
        kept.append({**r, "squeeze": q})
    return sorted(kept, key=lambda r: ((r["squeeze"] or {}).get("odds", -1), r["short"]), reverse=True)


# ----------------------------------------------------------------------------- crypto
def crypto_m(trend_raw, clock="swing", style="normal", funding_8h=None, staking_yield=None, regulation=None, supply=None):
    """trend_raw = mAts x (1 - R) from the Equations on the coin's clock candles (uncapped). Swing and long hold: trend
    (cap 0.10; aggressive uncapped) + flow + yield + regulation + supply. Day trade: trend only, cap 0.10 on every
    style; the others are not charged."""
    clock = {"day trade": "day", "long hold": "hold"}.get(clock, clock)
    if clock == "day":
        t = _clamp(trend_raw, MTS_CAP)
        return {"mTrend": t, "M": t, "not_charged": ["mFlow", "mYield", "mRegulation", "mSupply"]}
    trend = trend_raw if style == "aggressive" else _clamp(trend_raw, MTS_CAP)
    flow = 0.0 if funding_8h is None else _clamp(-(funding_8h * 3 * 365 * 0.25), 0.05)
    T = CLOCKS[clock]["T"]
    yld = 0.0 if not staking_yield or staking_yield > 0.10 else min(0.05, staking_yield * T)
    parts = {"mTrend": trend, "mFlow": flow, "mYield": yld,
             "mRegulation": 0.0 if regulation is None else _clamp(regulation, 0.05),
             "mSupply": 0.0 if supply is None else _clamp(supply, 0.03)}
    return {**parts, "M": sum(parts.values())}


def crypto_target(price, m, atr10, stance=None, minimum=None):
    target = price * (1 + m)
    out = {"target": target, "low": target - atr10, "mid": target, "high": target + atr10, "gap": m}
    if stance and minimum is not None:
        out["entry"] = (1 if stance == "bullish" else -1) * m >= minimum
    return out


# ----------------------------------------------------------------------------- gate checks
def size_ok(d, size, allow_financials=False):
    """Size door; financials out unless the user names them (health plans stay in)."""
    if not allow_financials and d.get("sector") in FINANCIAL_SECTORS:
        return False
    if size == "custom":
        return True
    if size == "large":
        return d.get("mcap", 0) > 10e9 and d.get("dollar_volume", 0) > 20e6
    lo, hi = (2e9, 10e9) if size == "mid" else (300e6, 2e9)
    mc = d.get("mcap")
    return d.get("price", 0) > 2 and d.get("dollar_volume", 0) > 300e3 and (mc is None or lo <= mc <= hi)


def clean_universe(rows):
    """US common stock only: drop hyphen or dot suffixes, non-USD listings, duplicates."""
    seen, out = set(), []
    for d in rows or []:
        t = str(d.get("ticker", ""))
        if t and "-" not in t and "." not in t and t not in seen and d.get("currency") in (None, "USD"):
            seen.add(t)
            out.append(d)
    return out


def list_complete(rows_read, stated_total):
    """Complete only when rows read equal the stated total; None total = 'total unknown' (accepted, logged)."""
    return True if stated_total is None else rows_read >= stated_total > 0


def accept_excerpt(figure, label, period, cut=False):
    return figure is not None and bool(label) and bool(period) and not cut


def trading_days_until(date_iso, today):
    """Weekdays after today up to the date (0 = today, -1 = past). None if unparseable."""
    try:
        end = datetime.date.fromisoformat(str(date_iso)[:10])
    except ValueError:
        return None
    if end < today:
        return -1
    n, day = 0, today
    while day < end:
        day += datetime.timedelta(days=1)
        n += day.weekday() < 5
    return n


def report_soon(next_earnings, today):
    n = trading_days_until(next_earnings, today) if next_earnings and next_earnings != "none" else None
    return n is not None and 0 <= n <= REPORT_SOON_TRADING_DAYS


def stale(period_end, today):
    try:
        return (today - datetime.date.fromisoformat(str(period_end)[:10])).days > STALE_DAYS
    except ValueError:
        return False


def split_unadjusted(d):
    return bool(d.get("split_recent")) and d.get("split_adjusted") is not True


def derive_financials(d):
    """OpInc = revenue - total operating cost; y/y figures only when the year-ago quarter was found. When the year-ago
    reported OpInc is under 1% of year-ago revenue (a write-down can do this), the company's adjusted OpInc for both
    quarters (adj_opinc, ya_adj_opinc, items the company labels) is the backup before the growth test is untested."""
    d["opinc"] = d["rev"] - d["cost"]
    has = d.get("ya_rev") is not None and d.get("ya_cost") is not None
    d["ya_opinc"] = d["ya_rev"] - d["ya_cost"] if has else None
    d["opinc_base_tiny"] = bool(has and d["ya_rev"] and abs(d["ya_opinc"]) < OPINC_BASE_MIN * abs(d["ya_rev"]))
    d["opinc_growth"] = _rel(d["opinc"], d["ya_opinc"]) if has and not d["opinc_base_tiny"] else None
    d["opinc_basis"] = "reported" if d["opinc_growth"] is not None else None
    adj, ya_adj = d.get("adj_opinc"), d.get("ya_adj_opinc")
    if d["opinc_base_tiny"] and adj is not None and ya_adj is not None and abs(ya_adj) >= OPINC_BASE_MIN * abs(d["ya_rev"]):
        d["opinc_growth"] = _rel(adj, ya_adj)               # backup: the company's adjusted OpInc for both quarters
        d["opinc_base_tiny"], d["opinc_basis"] = False, "adjusted (year-ago reported OpInc under 1% of revenue)"
    d["shares_chg"] = _rel(d.get("shares"), d.get("ya_shares"))
    d["short_chg"] = _rel(d.get("short"), d.get("prior_short"))
    return d


def untested_checks(d):
    out = []
    if d.get("ya_rev") is None or d.get("ya_cost") is None or d.get("opinc_base_tiny"):
        out.append("OpInc growth")
    if d.get("ya_eps") is None:
        out.append("EPS change")
    if d.get("ya_shares") is None:
        out.append("diluted shares change")
    if d.get("prior_short") is None:
        out.append("short interest change")
    return out


def gate2_short_test(d, stance):
    """Bullish: not up more than 1% vs the prior print. Bearish: not down more than 1%. No prior: untested (passes)."""
    c = d.get("short_chg")
    if c is not None and stance == "bullish" and c > SHORT_STABLE:
        return False, "G2-SI"
    if c is not None and stance == "bearish" and c < -SHORT_STABLE:
        return False, "G2-SI"
    return True, ""


def gate2_test(d, stance, lite=False):
    """Statement tests y/y. Returns (passed, reason code). Lite (day trade): bullish OpInc >= 0 only; bearish none."""
    if lite:
        return (False, "G2-OPINC") if stance == "bullish" and d["opinc"] < 0 else (True, "")
    prior = d.get("ya_eps")
    if prior is not None:
        b = max(EPS_STABLE * abs(prior), EPS_ABS_FLOOR)
        if (stance == "bullish" and d["eps"] - prior < -b) or (stance == "bearish" and d["eps"] - prior > b):
            return False, "G2-EPS"
    g = d.get("opinc_growth")
    tested = d.get("ya_opinc") is not None and not d.get("opinc_base_tiny")
    if stance == "bullish":
        if d["opinc"] < 0 or (tested and g < OPINC_GROWTH_MIN):
            return False, "G2-OPINC"
        if d.get("shares_chg") is not None and d["shares_chg"] > SHARES_RISE_MAX:
            return False, "G2-DILUTION"
    elif tested and g > BEAR_OPINC_GROWTH_MAX:
        return False, "G2-OPINC"
    return True, ""


def gate2_borderline(d, stance):
    """A tested figure within 2% of its threshold: EDGAR confirms before an elimination."""
    prior = d.get("ya_eps")
    if prior is not None:
        b = max(EPS_STABLE * abs(prior), EPS_ABS_FLOOR)
        if abs(abs(d["eps"] - prior) - b) <= BORDERLINE * abs(prior):
            return True
    g = d.get("opinc_growth")
    lim = OPINC_GROWTH_MIN if stance == "bullish" else BEAR_OPINC_GROWTH_MAX
    if g is not None and abs(g - lim) <= BORDERLINE:
        return True
    sc = d.get("shares_chg")
    return stance == "bullish" and sc is not None and abs(sc - SHARES_RISE_MAX) <= BORDERLINE


def gate2_verdict(d, stance, adjusted=None, lite=False):
    """Reported and, where the company discloses non-recurring items, adjusted figures (adj_eps, ya_adj_eps,
    adj_opinc, ya_adj_opinc). Eliminate only when both fail; a split verdict passes with a basis note."""
    ok, code = gate2_test(d, stance, lite)
    if lite or not adjusted:
        return ok, code, ""
    a = dict(d, eps=adjusted["adj_eps"], ya_eps=adjusted["ya_adj_eps"], opinc=adjusted["adj_opinc"],
             ya_opinc=adjusted["ya_adj_opinc"], opinc_base_tiny=False)
    a["opinc_growth"] = _rel(a["opinc"], a["ya_opinc"])
    aok, _ = gate2_test(a, stance)
    if ok and not aok:
        return True, "", "basis note: passes on reported figures, fails on the company's adjusted figures"
    if not ok and aok:
        return True, "", "basis note: fails on reported figures, passes on the company's adjusted figures"
    return ok, code, ""


def deal_blocks(price, cash_offer, kind="cash"):
    """A pending cash offer at or above the tape eliminates on both stances; stock, mixed or acquirer deals are notes."""
    return kind == "cash" and isinstance(cash_offer, (int, float)) and cash_offer >= price


def eps_blocks(actual_adj, base, stance):
    """Adjusted-basis surprise beyond 1%: a bullish miss or a bearish beat eliminates. No basis or base: not tested."""
    x = eps_surprise(actual_adj, base)
    return False if x is None else (x < -EPS_MISS if stance == "bullish" else x > EPS_MISS)


def dividend_test(latest_regular, prior_regular, stance):
    """Latest regular declared payment vs the previous regular one; specials never count (the caller excludes them).
    Returns (eliminate, note). eliminate None = the prior payment is missing: the row parks.
    Non-payer (both 0 or None): passes. First-ever dividend (prior 0): a note, never an elimination."""
    if not latest_regular and not prior_regular:
        return False, "no dividend"
    if prior_regular is None:
        return None, "previous regular dividend not found"
    if prior_regular == 0:
        return False, "first-ever dividend"
    if stance == "bullish":
        return (True, "dividend cut or suspended") if (latest_regular or 0) < prior_regular else (False, "")
    return (True, "dividend raised") if (latest_regular or 0) > prior_regular else (False, "")


def near_miss_ok(gap, stance):
    return gap > -FALLBACK_GAP_CAP if stance == "bullish" else gap < FALLBACK_GAP_CAP


# ----------------------------------------------------------------------------- Gate 1 batch
def gate1_batch(rows, params, top_n=20):
    """Each row: ticker and bars (closes, highs, lows, volumes; oldest to newest; split-adjusted closes as the source gives them), optional
    split flag. Runs the dip filter. Returns (ranked passers, top_n advance, eliminated). Rank: strongest mTs in the trade
    direction first; split rows last."""
    passed, out = [], []
    for d in rows:
        code, f = dip_legs(d["closes"], d["highs"], d["lows"], d["volumes"], params, partial=d.get("partial_candle", False))
        if code != "PASS":
            out.append((d["ticker"], code))
            continue
        passed.append({**d, **f, "price": f["P"], "split_flag": split_unadjusted(d)})
    passed.sort(key=lambda r: (r["split_flag"], -params.side * r["mTs"]))
    return passed, passed[:top_n], out


# ----------------------------------------------------------------------------- Gate 4 row
def score_row(d, params, named=False):
    """mTs (from bars, or from leg inputs on a hand-worked or named row), FTP, rolling M, entry cut, stop (only when the
    user set one), held flag (an entry with a report due within 5 trading days is held: shown, not counted). Re-run after
    a price refresh: the legs are recomputed at the new price. Needs price, short, m_eps, dividend_annual or m_div,
    opinc_growth (None = untested, mNr 0), and either bars (closes, highs, lows, volumes) or leg_inputs (pivot,
    pivot_n, sigma, d, N, rvol_l, rvol_d, slope, cap_level). named=True: a named eval (no gate eliminates, no entry
    cut: entry stays None and the card reads "not screened")."""
    if "dividend_annual" in d:
        d["m_div"] = dividend_m(d["dividend_annual"], d["price"], params.clk["T"], params.stance)
    if "closes" in d:
        code, legs = dip_legs(d["closes"], d["highs"], d["lows"], d["volumes"], params, price=d["price"], named=named,
                              partial=d.get("partial_candle", False))
        d["g1_code"] = code
        if "mTs" not in legs:
            d.update(legs, entry=None)
            return d
    else:
        li = d["leg_inputs"]
        legs = legs_from_inputs(d["price"], stance=params.stance, **li)
        d.update(H=li["pivot"], d=li["d"], pivot_n=li["pivot_n"])
    f = ftp_calc(d["price"], legs["mTs"], d["short"], d.get("shares"))
    if f is None:
        return None
    d.update(legs, **f)
    d["m_nr"] = nr_m(d.get("opinc_growth"))
    d["M"] = rolling_m(d["m_div"], d["m_eps"], d["m_nr"])
    d["entry"] = None if named else classify_entry(d["gap"], d["M"], params.stance, params.style_min)
    d["named"] = named
    d["stop"] = stop_price(d["price"], params.stance, params.stop_used) if params.stop_used else None
    d["held"] = bool(d["entry"]) and report_soon(d.get("next_earnings"), params.today)
    return d


def rank_gate4(rows, stance):
    return sorted(rows, key=lambda r: r["gap"], reverse=(stance == "bullish"))


# ----------------------------------------------------------------------------- eval card
def dip_odds(price, mftp, stance="bullish", basis="standard"):
    """Barrier odds of an adverse move before MFTP is touched. standard (zero log drift): P(touch L before U) =
    ln(U/P) / ln(U/L), so the even-odds level is P^2 / MFTP and the one-in-four level P^4 / MFTP^3. greeks (zero-rate
    Black-Scholes): P(touch L before U) = (U - P) / (U - L), so even is 2P - MFTP and one in four 4P - 3 MFTP (None when
    that level is not above zero). Bearish: the same formulas give levels above the price. None when MFTP is off side."""
    if basis not in ODDS_BASES:
        raise ValueError(f"basis must be one of {ODDS_BASES}")
    if not mftp or (stance == "bullish" and mftp <= price) or (stance == "bearish" and mftp >= price):
        return None
    if basis == "standard":
        l50, l25 = price ** 2 / mftp, price ** 4 / mftp ** 3
    else:
        l50, l25 = 2 * price - mftp, 4 * price - 3 * mftp
        l25 = l25 if l25 > 0 else None
    return {"basis": basis, "even": l50, "even_pct": l50 / price - 1, "one_in_four": l25,
            "one_in_four_pct": None if l25 is None else l25 / price - 1}


def first_lift(price, static_pct, trail_pct, stance="bullish"):
    """The close at which the trail passes the static stop: P (1 - s) / (1 - t) for a long, P (1 + s) / (1 + t) short."""
    if not static_pct or not trail_pct:
        return None
    return price * (1 - static_pct) / (1 - trail_pct) if stance == "bullish" else price * (1 + static_pct) / (1 + trail_pct)


def build_card(d, params, atr10, insider=None, options=None, news1=0.0, news2=0.0, sigma=None):
    """Eval numbers from a scored row (score_row on the same dict). insider or options None = 'data not found':
    0.0 with a note, never incomplete. Stops follow params: none unless the user set a static stop (stop_pct) or
    answered yes to the trailing-stop question (trail_pct). With a stop the card adds reward-to-risk, target-before-stop
    and the stop check (target-before-stop at least 50%); without one it shows the dip odds before MFTP instead."""
    mi = 0.0 if insider is None else insider
    mo = 0.0 if options is None else options
    m = true_m(d["m_div"], d["m_eps"], d["m_nr"], mi, mo, news1, news2)
    b = band(d["ftp"], m, atr10)
    P, st = d["price"], params.stance
    stop = stop_price(P, st, params.stop_used) if params.stop_used else None
    trail = params.trail_used
    trail_start = trailing_stop(P, st, trail) if trail else None          # the trail starts from the entry price
    risk = stop_in_force(stop, trail_start, st) if stop is not None and trail else (stop if stop is not None else trail_start)
    tbs = target_before_stop(P, b["mftp"], risk, st) if risk is not None else None
    rc = reports_check(d.get("cfo_ttm"), d.get("assets"), d.get("cash"), d.get("debt"), d.get("mc"))
    q = squeeze_rating(P, d.get("short"), sigma, params.style, params.clock, d.get("days_to_cover"), d.get("rel_volume"))
    return {**d, **b, "true_m": m, "insider_found": insider is not None, "options_found": options is not None,
            "m_parts": {"mDividend": d["m_div"], "mEPS": d["m_eps"], "mNr": d["m_nr"], "mInsider": mi, "mOptions": mo,
                         "mNews1": news1, "mNews2": news2},
            "mftp_gap": b["mftp"] / P - 1, "low_gap": b["low"] / P - 1, "high_gap": b["high"] / P - 1,
            "window": params.clk["window"], "has_stop": risk is not None, "static_stop": stop,
            "static_pct": params.stop_used, "trail_pct": trail, "stop_level": risk,
            "first_lift": first_lift(P, params.stop_used, trail, st),
            "reward_to_risk": reward_to_risk(P, b["mftp"], risk, st) if risk is not None else None,
            "target_before_stop": tbs, "stop_check": None if tbs is None else tbs >= 0.5,
            "dip_odds": dip_odds(P, b["mftp"], st),
            "lockable": lockable(P, b["mftp"], b["low"], b["high"], st),
            "reports_check": rc or "data not found", "squeeze": q}


def _stops_text(c, params):
    """The stop sentence of the Plan: none, static only, trail only, or both."""
    bull, P = params.stance == "bullish", c["price"]
    side_w = "below" if bull else "above"
    sp, tp, stop = c.get("static_pct"), c.get("trail_pct"), c.get("static_stop")
    if not c.get("has_stop"):
        dz = c.get("dip_odds")
        dip = (f" Dip odds before MFTP (zero drift): even odds of touching {dz['even']:.2f} ({dz['even_pct']:+.1%}), one in "
               f"four of touching {dz['one_in_four']:.2f} ({dz['one_in_four_pct']:+.1%}).") if dz else ""
        return "No stop is set (none was asked for): the take-profit levels manage the exit." + dip
    if params.clock == "day":
        return f"Day trade: static stop {stop:.2f} ({sp:.0%} {side_w} the entry) only, no trail."
    if sp and not tp:
        return f"Static stop {stop:.2f} ({sp:.0%} {side_w} the entry); no trailing stop."
    trail_w = "under the highest" if bull else "over the lowest"
    if tp and not sp:
        return (f"Trailing stop {tp:.0%} {trail_w} close since entry through the window, starting at "
                f"{stop_price(P, params.stance, tp):.2f}.")
    return (f"Static stop {stop:.2f} ({sp:.0%} {side_w} the entry); trailing stop {tp:.0%} {trail_w} close through the "
            f"window, which passes the static stop once a close {'tops' if bull else 'falls under'} {c['first_lift']:.2f}; "
            f"the stop in force is the {'higher' if bull else 'lower'} of the two.")


def advice_plan(c, params, owned=False, cost=None):
    """Plan: day trade; owned ladder; non-entry (wrong side of FTP); entry or not-screened path. Bearish mirrors.
    Stop wording follows the card: none unless set (static, trailing, or both)."""
    bull, P, ftp, mftp, lo, hi = params.stance == "bullish", c["price"], c["ftp"], c["mftp"], c["low"], c["high"]
    side, has = params.side, c.get("has_stop")
    near, far = (lo, hi) if bull else (hi, lo)
    stops = _stops_text(c, params)
    check = ""
    if c.get("stop_check") is False:
        check = (f" Stop check: with this stop, target-before-stop is {c['target_before_stop']:.0%} (under 50%), so this is not "
                 "an entry at this stop; a wider stop, or no stop, changes it.")
    if params.clock == "day":
        return (f"Day trade. The play is the 10-candle band {lo:.2f} to {hi:.2f}; exit within the 2-day window or earlier "
                f"on a cross back through FTP {ftp:.2f}. A named take-profit is the exit and the trade does not roll; with "
                "none named and price still moving the trade's way at the window's end, it may continue as a swing (advice "
                "only, no recalculation). Hourly trends are noisier than daily ones: treat the target with extra caution. "
                + stops + check)
    if owned:
        room = side * (mftp / P - 1)
        tight = ", or move the stop to the tightest your setting allows" if has else ""
        if (bull and P >= hi) or (not bull and P <= lo):
            step, text = 1, f"Price {P:.2f} is at or past the outer band edge {far:.2f}: target reached. Take profit{tight}."
        elif (bull and P >= mftp) or (not bull and P <= mftp):
            step, text = 2, (f"Price {P:.2f} is past the mid {mftp:.2f}, inside the band: hold"
                             f"{' with the trailing stop' if c.get('trail_pct') else ''}; exit on a close back through {mftp:.2f}.")
        elif room >= params.style_min and side * (mftp - ftp) > 0:
            step, text = 3, (f"The mid {mftp:.2f} is {room:.1%} {'above' if bull else 'below'} the price: room remains in the window. "
                             f"Hold{' with the stop in force' if has else ''}; do not add while price is "
                             f"{'above' if bull else 'below'} FTP {ftp:.2f}.")
        else:
            step, text = 4, (f"The mid {mftp:.2f} leaves under {params.style_min:.0%} of room or sits on the wrong side of FTP {ftp:.2f}: "
                             f"little or no edge in the window. Exit{', or tighten the stop' if has else ''}, before greater losses.")
        gl = "" if not cost else f" Against your cost {cost:.2f}: {side * (P - cost) / cost:+.1%}."
        return f"Owned position, ladder step {step}. {text}{gl or ' (No cost basis given: advice from the price only.)'} {stops}"
    if side * c["gap"] < -FAIR_BAND and c.get("entry") != "Gap plus M":
        return (f"Not an entry: FTP {ftp:.2f} is {abs(c['gap']):.1%} {'below' if bull else 'above'} the price {P:.2f}, and "
                f"rolling M does not close the gap (Gap plus M needs rolling M of {GAP_M_MIN:+.2f} or more and FTP × (1 + M) "
                f"{'above' if bull else 'below'} the price). Do not {'buy' if bull else 'short'} at this price. Watch for price "
                f"to come back to FTP, then re-run. Model target MFTP {mftp:.2f} (band {lo:.2f} to {hi:.2f}).")
    lead = "" if c.get("entry") and not c.get("named") else "Not screened (no entry cut applied); if taken at the current price: "
    if c.get("held"):
        lead = f"Held until the report on {c.get('next_earnings')}: re-run after it. If taken before it, at the current price: "
    start = (f"Price already sits at or past FTP {ftp:.2f}, so the ride to {near:.2f} starts at once."
             if side * c["gap"] <= FAIR_BAND else
             f"First watch: price crossing {'up' if bull else 'down'} through FTP {ftp:.2f}; from there the ride is to {near:.2f}.")
    tp = "take profit" if bull else "cover"
    past = (f"Past the mid the trailing stop manages the exit; {far:.2f} is the outer edge of the target." if c.get("trail_pct")
            else f"Past the mid, {tp} on a close back through {mftp:.2f}; {far:.2f} is the outer edge of the target.")
    text = (f"{lead}Entry is the current price {P:.2f}. {start} If it turns back before {near:.2f}, "
            f"{tp} before it returns to {P:.2f}. If it continues past {near:.2f}, hold; if it "
            f"turns back from the mid {mftp:.2f}, {tp} while still {'above' if bull else 'below'} {P:.2f}. {past}")
    if not c.get("lockable", True):
        text += f" The band is inside the trade or wider than the gap: not lockable, so use the mid {mftp:.2f} as the first target."
    return text + " " + stops + check


def advice_context(c, params, notes=None):
    out = list(notes or [])
    q = c.get("squeeze")
    if q and q["rating"] != "low":
        out.append(f"Squeeze risk {q['rating']}: odds {q['odds']:.0%} of a +{q['move']:.0%} move inside the window "
                   "(informational, not an elimination)." if params.stance == "bearish"
                   else f"Squeeze rating {q['rating']} (odds {q['odds']:.0%}).")
    if report_soon(c.get("next_earnings"), params.today):
        out.append(f"Report due {c['next_earnings']}: volatility around the release can exceed the model's"
                   + ("; the entry is held until the report." if c.get("held") else "; trade with caution if taken before it."))
    out.append("Re-evaluate after any news or financial release. Not advice.")
    return " ".join(out)


# ----------------------------------------------------------------------------- output formatters
def _f(v, fmt):
    return "-" if v is None else format(v, fmt)


def notes_cell(d, params):
    """Gate 4 Notes column: important notes only."""
    out = []
    if d.get("mts") is not None and params.side * d["mts"] >= params.style_min:
        out.append("Strong trend")
    if d.get("newer_quarter_out"):
        out.append(f"Report out {d.get('next_earnings')}: re-evaluate")
    elif report_soon(d.get("next_earnings"), params.today):
        out.append(f"Held: report due {d['next_earnings']}; re-run after it" if d.get("entry") or d.get("held")
                   else f"Report due {d['next_earnings']}")
    if d.get("refresh_note"):
        out.append(d["refresh_note"])
    return "; ".join(out) or "none"


def gate4_table(rows, params, stamp, funnel_line):
    """Seven columns, ranked by signed gap. A held entry (report due within 5 trading days) shows "(held)" after its
    type and does not count toward 3. The stop line prints only when the user set a stop; the sector note only when 3
    or more entries, or more than half, share a sector."""
    head = "| Ticker | Price | FTP | FTP vs price | Rolling M | Entry type | Notes |\n|---|---|---|---|---|---|---|\n"
    body = "\n".join(f"| {d['ticker']} | {d['price']:.2f} | {d['ftp']:.2f} | {d['gap']:+.2%} | {d['M']:+.4f} | "
                     f"{d['entry']}{' (held)' if d.get('held') else ''} | {notes_cell(d, params)} |"
                     for d in rank_gate4(rows, params.stance))
    lines = ["Rolling M is mDividend + mEPS + mNr; it qualifies Fair plus M and Gap plus M and is never multiplied into FTP. "
             "Insider activity, options flow and news are added only on an eval."]
    if params.stop_used:
        lines.append(f"Stop {params.stop_used:.0%} (your setting).")
    sn = sector_note(rows)
    if sn:
        lines.append(sn)
    return (f"*{DISCLAIMER}*\n\n{head}{body}\n\n" + "\n".join(f"- {x}" for x in lines) + f"\n\n{stamp}\n{funnel_line}")


def stamp(asof, params, universes):
    return (f"Prices as of {asof}. {params.stance}, {params.style}, {params.size}, {params.clk['clock']}. "
            f"Universe(s): {', '.join(universes)}. Reports and short interest are the latest filed or published.")


def funnel(searched, g1, g2, g3, entries, widened_to=None, codes=None, advanced=None, held=0):
    """Funnel line; codes = {reason code: names removed} adds the counts by reason code, in REASON_CODES order (gate order); an unknown code raises. advanced = names sent on to
    Gate 2 when fewer than passed Gate 1 ("43 passed Gate 1 (20 advanced)"); held = entries held for a report."""
    adv = f" ({advanced} advanced)" if advanced is not None and advanced != g1 else ""
    line = (f"{searched} searched → {g1} passed Gate 1{adv} → {g2} Gate 2 → {g3} Gate 3 → {entries} entries"
            + (f" (+{held} held for a report)" if held else ""))
    line += f" (outer loop widened to {widened_to})" if widened_to else ""
    if codes:
        bad = set(codes) - set(REASON_CODES)
        if bad:
            raise ValueError(f"unknown reason codes {sorted(bad)}; the codes are {REASON_CODES}")
        line += "\nRemoved by reason code: " + ", ".join(f"{k} {codes[k]}" for k in REASON_CODES if codes.get(k))
    return line


def fallback_tables(near=None, incomplete=None, untested=None, split=None, stance="bullish"):
    """Fallback lists, shown only on request. Each row is a dict: near and split rows have ticker, price, ftp, gap,
    entry or M; incomplete rows have ticker, stalled (gate), missing (list), gathered (text); untested rows also have
    untested (list of y/y tests not run). Never entries; never counted toward 3."""
    out, rev = [], stance == "bullish"
    head = "| Ticker | Price | FTP | FTP vs price | Rolling M | Note |\n|---|---|---|---|---|---|\n"
    if near:
        rows = sorted(near, key=lambda r: r["gap"], reverse=rev)
        out.append("**Near misses** (fallback, not an entry: do not buy or short)\n\n" + head + "\n".join(
            f"| {r['ticker']} | {r['price']:.2f} | {r['ftp']:.2f} | {r['gap']:+.2%} | {_f(r.get('M'), '+.4f')} | "
            f"missed the cut |" for r in rows))
    if incomplete:
        out.append("**Incomplete** (a required figure still missing)\n\n| Ticker | Stalled at | Still missing | Gathered |\n"
                   "|---|---|---|---|\n" + "\n".join(f"| {r['ticker']} | Gate {r['stalled']} | {', '.join(r['missing'])} | "
                                                      f"{r.get('gathered', '-')} |" for r in incomplete))
    if untested:
        out.append("**Untested** (met the cut; a y/y test could not run)\n\n" + head + "\n".join(
            f"| {r['ticker']} | {r['price']:.2f} | {r['ftp']:.2f} | {r['gap']:+.2%} | {_f(r.get('M'), '+.4f')} | "
            f"not run: {', '.join(r['untested'])} |" for r in sorted(untested, key=lambda r: r["gap"], reverse=rev)))
    if split:
        out.append("**Split in the window** (met the cut with an unadjusted split)\n\n" + head + "\n".join(
            f"| {r['ticker']} | {r['price']:.2f} | {r['ftp']:.2f} | {r['gap']:+.2%} | {_f(r.get('M'), '+.4f')} | "
            f"split in the lookback |" for r in sorted(split, key=lambda r: r["gap"], reverse=rev)))
    return "\n\n".join(out) if out else "No fallbacks held back."


def _stop_rows(c, params):
    """Inputs-table rows for the stop: none (with dip odds), or the stop levels, reward-to-risk, target-before-stop and
    the stop check."""
    if not c.get("has_stop"):
        dz = c.get("dip_odds")
        return [("Stop", "none (not asked for)", "Your setting"),
                ("Dip odds before MFTP: even, one in four",
                 f"{dz['even']:.2f} ({dz['even_pct']:+.1%}), {dz['one_in_four']:.2f} ({dz['one_in_four_pct']:+.1%})" if dz
                 else "MFTP not on the trade side", "Equations; zero-drift barrier odds")]
    sp, tp = c.get("static_pct"), c.get("trail_pct")
    val = (f"static {_f(c.get('static_stop'), '.2f')} ({sp:.0%})" if sp else "static none") + ", " + (
        f"trail {tp:.0%}, starts at {stop_price(c['price'], params.stance, tp):.2f}" if tp else
        "trail none" + (" (day trade: static only)" if params.clock == "day" else "")) + (
        f", first lift close {'above' if params.side == 1 else 'below'} {c['first_lift']:.2f}" if c.get("first_lift") else "")
    chk = "passes" if c.get("stop_check") else "fails: not an entry at this stop"
    return [("Static stop, trailing stop, first lift", val, "Your setting"),
            ("Reward-to-risk, target-before-stop, stop check",
             f"{_f(c['reward_to_risk'], '.2f')}, {_f(c['target_before_stop'], '.0%')}, {chk}", "Equations; odds")]


def eval_card_text(c, params, reasons=None, context_notes=None, owned=False, cost=None, asof="", news_source="Google",
                   sources=None, first=True):
    """One stock: eval table, inputs table, true M breakdown, advice paragraph, footer. reasons: {mKey: (why, source)};
    sources: {input label: "source, as-of"} (a label left out reads "source not given"). first=False leaves the table
    disclaimer off (it sits above the first card only)."""
    reasons, pc, sources = reasons or {}, (lambda x: _f(x, "+.2%")), sources or {}
    t1 = ("| Ticker | Price | FTP | FTP vs price | True M | MFTP | Band low | Band high | MFTP vs price | Low vs price | "
          "High vs price | Target window |\n|---|---|---|---|---|---|---|---|---|---|---|---|\n"
          f"| {c['ticker']} | {c['price']:.2f} | {c['ftp']:.2f} | {c['gap']:+.2%} | {c['true_m']:+.4f} | {c['mftp']:.2f} | "
          f"{c['low']:.2f} | {c['high']:.2f} | {c['mftp_gap']:+.2%} | {c['low_gap']:+.2%} | {c['high_gap']:+.2%} | {c['window']} |")
    q, rc = c.get("squeeze"), c.get("reports_check")
    shares_m = c["shares"] / 1e6 if c.get("shares") else None
    flags = ", ".join(c.get("g1_flags") or []) or "none"
    if c.get("res_bars") is not None and c["res_bars"] < RES_LOOK:
        flags += f"; resistance look-back {c['res_bars']} of {RES_LOOK} candles"
    rows = [("Price", f"{c['price']:.2f}", "price source"),
            ("Pivot H, candles since d, close N before H", f"{c['H']:.2f}, {c['d']}, {_f(c.get('pivot_n'), '.2f')}", "bars source"),
            ("zL, zD, decay ratio R", f"{c['zL']:.2f}, {c['zD']:.2f}, {c['R']:.2f}", "Equations"),
            ("Trend price T, mAts, mTs", f"{c['T']:.2f}, {pc(c['mAts'])}, {pc(c['mTs'])}", "mTs = (T / P − 1) × (1 − R), capped"),
            ("Gate 1 flags (named eval), resistance look-back", flags, "Equations; Gate 1"),
            ("Diluted shares S (millions) and share basis", _f(shares_m, ",.1f"), "statement source"),
            ("Revenue, total operating cost, OpInc", f"{_f(c.get('rev'), ',.0f')}, {_f(c.get('cost'), ',.0f')}, {_f(c.get('opinc'), ',.0f')}", "Latest quarter"),
            ("Year-ago OpInc, OpInc growth", f"{_f(c.get('ya_opinc'), ',.0f')}, {_f(c.get('opinc_growth'), '+.1%')}", "Gate 2 figure"),
            ("Mc, TAW, Ads", f"{_f(c.get('mc'), ',.0f')}, {_f(c.get('taw'), ',.0f')}, {_f(c.get('ads'), ',.1f')}", "Display"),
            ("Short interest (s), prior print", f"{_f(c.get('short'), '.2%')}, {_f(c.get('prior_short'), '.2%')}", "Print, basis, date"),
            ("Days to cover, relative volume, squeeze rating, confidence",
             f"{_f(c.get('days_to_cover'), '.1f')}, {_f(c.get('rel_volume'), '.2f')}, "
             + (f"{q['rating']} ({q['odds']:.1%}), {q['confidence']:.0%}" if q else "not found"), "Squeeze rating"),
            ("Next earnings", c.get("next_earnings") or "not found", "Calendar"),
            ("FTP", f"{c['ftp']:.2f}", "(Mc × (1 + mTs)) / (S × (1 + s)) = P × (1 + mTs) / (1 + s)"),
            *_stop_rows(c, params),
            ("Reports check", (f"value {rc['value']:,.0f}, ratio {rc['ratio']:.2f}×"
                               + ("; market cap is far outside what the reports support" if rc["flag"] else "; within range"))
             if isinstance(rc, dict) else str(rc), "balance sheet and cash flow source")]
    t2 = "| Input | Value | Source, as-of |\n|---|---|---|\n" + "\n".join(
        f"| {a} | {b} | {sources.get(a, s if s.startswith(('Equations', 'mTs', '(Mc')) else 'source not given: ' + s)} |"
        for a, b, s in rows)
    labels = [("mDividend", "Sentiment", "Dividend"), ("mEPS", "Catalyst", "EPS (adjusted basis)"),
              ("mNr", "Financial", "Net revenue (OpInc growth y/y)"), ("mInsider", "Sentiment", "Insider activity (not required)"),
              ("mOptions", "Sentiment", "Options flow (not required)"), ("mNews1", "Catalyst", "News 1"), ("mNews2", "Catalyst", "News 2")]
    lines = []
    for k, typ, name in labels:
        if (k == "mInsider" and not c.get("insider_found")) or (k == "mOptions" and not c.get("options_found")):
            lines.append(f"| {typ} | {name} | +0.0000 | data not found (scores 0.0; no penalty) | - |")
        else:
            why, src = reasons.get(k, ("reason not given", "-"))
            lines.append(f"| {typ} | {name} | {c['m_parts'][k]:+.4f} | {why} | {src} |")
    t3 = ("| Type | m | Score | Why | Source |\n|---|---|---|---|---|\n" + "\n".join(lines)
          + f"\n|  | True M | {c['true_m']:+.4f} | Sum |  |")
    adv = f"**Plan.** {advice_plan(c, params, owned, cost)}\n\n**Context.** {advice_context(c, params, context_notes)}"
    foot = ("Units: price, FTP, MFTP, band, Mc, OpInc, TAW in USD; gaps, mAts, mTs and short interest in percent; shares in "
            f"millions. As of {asof or 'n/a'}; clock {params.clk['clock']}; news source {news_source}.")
    head = f"*{DISCLAIMER}*\n\n" if first else ""
    return f"{head}{t1}\n\n{t2}\n\n{t3}\n\n{adv}\n\n{foot}"


def no_results_message(params, entries, n_near, n_incomplete, n_untested):
    step = {"conservative": "normal", "normal": "aggressive"}.get(params.style)
    lo = f"{params.style_min:.0%}"
    return (f"{entries} finished entries. {params.stance}, {params.style}, {params.size}, {params.clk['clock']}: no more names "
            f"cleared all gates. Held back, not entries: {n_near} near misses, {n_incomplete} incomplete, {n_untested} untested. "
            f"Value needs FTP more than 0.5% beyond the price on the trade side; Fair plus M needs FTP within 0.5% of the price "
            f"and rolling M of at least {lo}; Gap plus M needs FTP more than 0.5% on the wrong side, rolling M of at least "
            f"{GAP_M_MIN:.0%} and FTP × (1 + M) past the price. Options: " + (f"step up to {step}, " if step else "") + "fresh parameters, or ask for the fallbacks.")


def ledger_line(d):
    """One log line per ticker (M14): ticker | status | last gate | price | mTs | gap | OpInc | open items | code | reason."""
    return " | ".join([d["ticker"], d.get("status", ""), f"g{d.get('gate', 0)}", _f(d.get("price"), ".2f"),
                       _f(d.get("mTs"), "+.2%"), _f(d.get("gap"), "+.2%"), _f(d.get("opinc"), ".3g"),
                       d.get("open_items", ""), d.get("code", ""), d.get("reason", "")])


def forward_record(d, params, asof):
    """Forward-ledger record for one Gate 4 entry (M14): date, price, FTP, gap, M, the stop setting, held flag, squeeze."""
    return {"ticker": d["ticker"], "asof": asof, "stance": params.stance, "style": params.style, "clock": params.clock,
            "entry": d.get("entry"), "price": d["price"], "ftp": d["ftp"], "gap": d["gap"], "M": d["M"],
            "stop": d.get("stop"), "trail_pct": params.trail_used, "held": d.get("held", False),
            "squeeze": (d.get("squeeze") or {}).get("rating")}


def backtest_summary(trades, baseline=None):
    """Batch back-test: n, hit rate, average share of the gap captured and the average dip before the hit (dip: the
    worst move against the entry before the target, a negative decimal for a long), by style and clock. stop_first is
    reported only when the run used a stop (no stop is the default)."""
    g = {}
    for t in trades:
        g.setdefault((t["style"], t["clock"]), []).append(t)
    out = {}
    for k, v in g.items():
        row = {"n": len(v), "hit_rate": sum(t["hit"] for t in v) / len(v),
               "avg_captured": sum(t["captured"] for t in v) / len(v)}
        dips = [t["dip"] for t in v if t.get("dip") is not None]
        row["avg_dip_before_hit"] = sum(dips) / len(dips) if dips else None
        if any("stop_first" in t for t in v):
            row["stop_first"] = sum(t.get("stop_first", False) for t in v) / len(v)
        out[k] = row
    return {"groups": out, "baseline_hit_rate": baseline}
```

<!-- file: scripts/test_scout_calc.py -->

# C2 · `scripts/test_scout_calc.py` (calculator tests)

Save this block as `scripts/test_scout_calc.py`, with the other code blocks in one folder. Do not read it on a normal run.

```python
"""Market Scout v2.0 calculator tests: known inputs, expected outputs. Run: python3 -I test_scout_calc.py"""
import datetime
import os
import sys

sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import scout_calc as sc  # noqa: E402

D = datetime.date(2026, 10, 29)          # a Thursday
P = sc.Params(today=D)


def close(a, b, tol=1e-3):
    return abs(a - b) <= tol


def worked():
    """The worked arithmetic in the rules (swing, normal, bullish), from leg inputs."""
    li = {"pivot": 55.0, "pivot_n": 40.0, "sigma": 0.02, "d": 6, "N": 126, "rvol_l": 1.0, "rvol_d": 0.8,
          "slope": 0.003, "cap_level": 57.0}
    d = {"ticker": "XYZ", "price": 52.0, "short": 0.02, "dividend_annual": 0.80, "m_eps": 0.0, "opinc_growth": 0.12,
         "leg_inputs": li}
    return sc.score_row(d, P)

def test_worked_arithmetic_legs_and_ftp():
    d = worked()
    assert close(d["zL"], 1.4185, 1e-4) and close(d["zD"], -1.1449, 1e-4) and close(d["R"], 0.6457, 1e-4)
    assert close(d["T"], 55.999) and close(d["mAts"], 0.07690, 1e-5) and close(d["mTs"], 0.02725, 1e-5)
    assert close(d["ftp"], 52.369) and close(d["gap"], 0.0071, 1e-4) and d["label"] == "undervalued"

def test_worked_arithmetic_m_entry_card():
    d = worked()
    assert close(d["m_div"], 0.00769, 1e-5) and close(d["m_nr"], 0.012) and close(d["M"], 0.01969, 1e-5)
    assert d["entry"] == "Value"                    # gap +0.71% is above the fair band; rolling M not needed
    c = sc.build_card(d, P, atr10=1.40, insider=0.01, options=None, news1=0.02)
    assert close(c["true_m"], 0.04969, 1e-5) and c["m_parts"]["mOptions"] == 0.0 and close(c["mftp"], 54.972, 1e-2)
    assert close(c["low"], 53.57, 1e-2) and close(c["high"], 56.37, 1e-2)
    assert not c["has_stop"] and c["static_stop"] is None and c["target_before_stop"] is None   # no stop unless asked
    assert close(c["dip_odds"]["even"], 52.0 ** 2 / c["mftp"]) and c["dip_odds"]["one_in_four_pct"] < c["dip_odds"]["even_pct"]
    s8 = sc.Params(today=D, stop_pct=0.08, trail_pct=0.08)          # the worked example with an 8% stop set
    c8 = sc.build_card(d, s8, atr10=1.40, insider=0.01, options=None, news1=0.02)
    assert close(c8["static_stop"], 47.84) and close(c8["reward_to_risk"], 0.71, 1e-2)
    assert close(c8["target_before_stop"], 0.60, 1e-2) and c8["stop_check"] and close(c8["first_lift"], 52.0)

def test_ftp_extended_form_and_short_cap():
    f = sc.ftp_calc(100, 0.04, 0.06, shares=10)
    assert close(f["ftp"], 100 * 1.04 / 1.06, 1e-9) and close(f["ftp"], f["taw"] / f["ads"], 1e-9)   # (Mc(1+mTs))/(S(1+s))
    assert close(sc.ftp_calc(100, 0.0, 0.25)["ftp"], 100 / 1.10, 1e-9)                            # s capped at 10%

def test_cap_is_ten_percent_on_every_clock_including_day_trade():
    legs = sc.legs_from_inputs(80.0, 100.0, 60.0, 0.02, 5, 126, 1.0, 0.2, 0.004, 120.0)
    assert legs["mTs"] == 0.10 and legs["mAts"] > 0.10
    down = sc.legs_from_inputs(80.0, 100.0, 99.0, 0.02, 5, 126, 1.0, 1.0, -0.001, 120.0)
    assert down["R"] > 1 and down["mTs"] == -0.10                 # broken trend: capped below
    assert sc.crypto_m(0.5, clock="day")["M"] == 0.10             # crypto day trade: +/-0.10 on every style
    assert sc.crypto_m(0.5, clock="day", style="aggressive")["M"] == 0.10
    assert sc.crypto_m(0.5, clock="swing", style="aggressive")["M"] == 0.5    # aggressive uncapped off day trade

def test_entry_cut_both_sides():
    assert sc.classify_entry(0.006, 0.0, "bullish", 0.03) == "Value"          # above the fair band, no M needed
    assert sc.classify_entry(-0.006, 0.0, "bearish", 0.03) == "Value"
    assert sc.classify_entry(0.005, 0.0, "bullish", 0.03) is None             # in the band, M short
    assert sc.classify_entry(0.004, 0.03, "bullish", 0.03) == "Fair plus M"
    assert sc.classify_entry(-0.004, -0.03, "bearish", 0.03) == "Fair plus M"
    assert sc.classify_entry(-0.02, 0.05, "bullish", 0.03) == "Gap plus M"    # M closes a 2% gap
    assert sc.classify_entry(-0.02, 0.049, "bullish", 0.03) is None           # M under +0.05
    assert sc.classify_entry(-0.06, 0.05, "bullish", 0.03) is None            # FTP x (1+M) still under price
    assert sc.classify_entry(0.02, -0.05, "bearish", 0.03) == "Gap plus M"


def test_dividend_m():
    assert close(sc.dividend_m(4.0, 100, 0.5, "bullish"), 0.02)
    assert sc.dividend_m(12.0, 100, 1.0, "bullish") == 0.0        # yield above 10%
    assert sc.dividend_m(4.0, 100, 0.5, "bearish") == 0.0
    assert close(sc.dividend_m(4.0, 100, 2 / 252, "bullish"), 0.04 * 2 / 252)
    assert sc.annual_dividend(0.25, 4) == 1.0 and close(sc.annual_dividend(0.1, 12), 1.2)


def test_dividend_cut_test_regular_payments():
    assert sc.dividend_test(0.20, 0.25, "bullish")[0] is True
    assert sc.dividend_test(0.0, 0.25, "bullish")[0] is True            # suspension
    assert sc.dividend_test(0.25, 0.25, "bullish")[0] is False
    assert sc.dividend_test(0.30, 0.25, "bearish")[0] is True           # bearish: a raise eliminates
    assert sc.dividend_test(0.25, None, "bullish")[0] is None           # prior missing: park
    assert sc.dividend_test(None, None, "bullish") == (False, "no dividend")
    assert sc.dividend_test(0.10, 0, "bullish") == (False, "first-ever dividend")


def test_eps_adjusted_basis_score_and_block():
    assert sc.adjusted_eps(1.00, company_adjusted=1.10) == 1.10
    assert close(sc.adjusted_eps(1.00, item_per_share=0.20, item_labeled=True), 0.80)
    assert sc.adjusted_eps(1.00, item_labeled=True) is None
    assert sc.adjusted_eps(1.00) == 1.00
    assert sc.eps_m(1.005, 1.0) == 0.0 and close(sc.eps_m(1.05, 1.0), 0.015) and sc.eps_m(1.5, 1.0) == 0.03
    assert sc.eps_m(1.0, None, 0.9) is not None and sc.eps_m(1.0) is None
    assert sc.eps_blocks(0.97, 1.0, "bullish") and not sc.eps_blocks(0.995, 1.0, "bullish")
    assert sc.eps_blocks(1.03, 1.0, "bearish") and not sc.eps_blocks(None, 1.0, "bullish")


def test_insider_m_change_based():
    buy = lambda who, role="VP", v=150_000, plan=False: {"insider": who, "kind": "P", "role": role, "value": v, "plan": plan}
    sell = lambda who, role="VP", v=150_000, plan=False: {"insider": who, "kind": "S", "role": role, "value": v, "plan": plan}
    assert sc.insider_m(None, None) == 0.0                                   # not found: 0.0, no penalty
    assert sc.insider_m([buy("a")], [buy("b")]) == 0.0                       # same direction as before: stable
    assert sc.insider_m([buy("a")], []) == 0.005                             # new activity, one insider
    assert sc.insider_m([buy("a"), buy("b")], []) == 0.01
    assert sc.insider_m([buy("a")], [sell("x")]) == 0.01                     # flip
    assert sc.insider_m([buy("a", "CEO")], [sell("x")]) == 0.015             # flip with the CEO
    assert sc.insider_m([buy("a", "CEO")], [sell("x")], price_move=-0.04) == 0.02   # and buying into the dip
    assert sc.insider_m([sell("a", plan=True)], []) == 0.0                   # planned 10b5-1 sale excluded
    assert sc.insider_m([buy("a", v=50_000)], []) == 0.0                     # under the floor
    assert sc.insider_m([sell("a"), sell("b"), sell("c")], [buy("x")], price_move=0.05) == -0.02


def test_options_m_change_based():
    assert sc.options_m(1.0, 0.9) == 0.0                                     # within 20%: stable
    assert sc.options_m(0.7, 1.0) == 0.005 and sc.options_m(0.5, 1.0) == 0.01
    assert sc.options_m(0.5, 1.0, unusual_side=1, price_move=-0.04) == 0.02  # max: shift, sweeps and divergence
    assert sc.options_m(1.6, 1.0, unusual_side=-1) == -0.015
    assert sc.options_m(None, 1.0) == 0.0


def test_target_change_news_type():
    assert sc.target_change_m([("A", 0.01), ("B", 0.015)]) == 0.0
    assert close(sc.target_change_m([("A", 0.04), ("B", 0.04)]), 0.0125)
    assert sc.target_change_m([("A", 0.20), ("B", 0.15)]) == 0.02
    assert sc.target_change_m([("A", 0.20)]) == 0.01
    assert sc.target_change_m([("A", -0.05), ("B", -0.05)]) < 0


def test_nr_m_and_rolling_and_true_m():
    assert sc.nr_m(0.015) == 0.0 and sc.nr_m(None) == 0.0                 # dead zone; untested scores 0
    assert close(sc.nr_m(0.12), 0.012) and sc.nr_m(0.5) == 0.03 and sc.nr_m(-0.4) == -0.03
    assert close(sc.rolling_m(0.01, 0.02, 0.01), 0.04)
    assert close(sc.true_m(0.01, 0.02, 0.03, 0.05, 0.05, 0.03, 0.03), 0.16)  # insider and options cap 0.02; no total cap


def _bars(trend, dip, days_since, n=200, vol_dip=0.8, rise=None):
    """Synthetic bars: a log-linear trend (per bar), an optional rise (bars, per bar) into the pivot, then a straight
    dip of days_since bars to P. Highs and lows sit 1% off the close."""
    import math as m
    k = rise[0] if rise else 0
    c = [100 * m.exp(trend * i) for i in range(n - days_since - k)]
    for _ in range(k):
        c.append(c[-1] * m.exp(rise[1]))
    top = c[-1]
    c += [top * m.exp(m.log(1 + dip) * j / days_since) for j in range(1, days_since + 1)]
    vol = [1e6] * (n - days_since) + [vol_dip * 1e6] * days_since
    return {"closes": c, "highs": [x * 1.01 for x in c], "lows": [x * 0.99 for x in c], "volumes": vol}

def test_gate1_batch_order_and_mirror():
    rows = [dict(ticker="A", **_bars(0.003, -0.05, 5)),                     # dip in an uptrend
            dict(ticker="B", **_bars(0.003, -0.035, 4)),
            dict(ticker="NEWHIGH", **_bars(0.003, 0.02, 1)),
            dict(ticker="OLD", **_bars(0.003, -0.05, 14)),
            dict(ticker="SHALLOW", **_bars(0.003, -0.005, 4)),
            dict(ticker="DOWN", **_bars(-0.002, -0.04, 5, rise=(5, 0.006))),
            dict(ticker="SUPPORT", **_bars(0.003, -0.12, 5)),
            dict(ticker="HEAVY", **_bars(0.003, -0.05, 5, vol_dip=3.0))]
    passed, top, out = sc.gate1_batch(rows, P)
    assert [r["ticker"] for r in passed] == ["A", "B"]                     # largest dip first
    assert dict(out) == {"NEWHIGH": "G1-NODIP", "OLD": "G1-PIVOT-OLD", "SHALLOW": "G1-SHALLOW",
                         "DOWN": "G1-TREND", "SUPPORT": "G1-SUPPORT", "HEAVY": "G1-BROKEN"}
    a = passed[0]
    assert 0 < a["R"] < 1 and a["mTs"] > 0 and a["T"] >= a["H"]
    bear = sc.Params(stance="bearish", today=D)
    rb = dict(ticker="R", **_bars(-0.003, 0.05, 5))
    assert [r["ticker"] for r in sc.gate1_batch([rb], bear)[0]] == ["R"]

def test_named_eval_builds_legs_without_a_dip():
    for bars in (_bars(0.003, 0.02, 1), _bars(0.003, -0.05, 14), _bars(-0.002, -0.04, 5, rise=(5, 0.006))):
        d = dict(ticker="N", short=0.02, m_div=0.0, m_eps=0.0, opinc_growth=None, price=bars["closes"][-1], **bars)
        sc.score_row(d, P, named=True)
        assert "mTs" in d and d["entry"] is None and d["g1_flags"]
    assert d["mTs"] == -0.10 and d["gap"] < 0                              # falling trend reads as broken
    c = sc.build_card(d, P, atr10=1.0)
    txt = sc.eval_card_text(c, P, first=False)
    assert "Not an entry" in txt and not txt.startswith("*Nothing") and "G1-TREND" in txt
    w = worked()
    sc.score_row(w, P, named=True)
    assert w["entry"] is None and "Not screened" in sc.advice_plan(sc.build_card(w, P, atr10=1.4), P)

def test_gate1_split_rows_ride_last():
    rows = [dict(ticker="S", split_recent=True, **_bars(0.003, -0.05, 5)), dict(ticker="A", **_bars(0.003, -0.035, 5))]
    passed, _, _ = sc.gate1_batch(rows, P)
    assert [r["ticker"] for r in passed] == ["A", "S"] and passed[1]["split_flag"]

def test_gate2_rules_both_stances():
    base = {"rev": 100, "cost": 90, "ya_rev": 100, "ya_cost": 90, "eps": 1.0, "ya_eps": 1.0, "shares": 100,
            "ya_shares": 100, "short": 0.02, "prior_short": 0.02}
    d = sc.derive_financials(dict(base))
    assert sc.gate2_test(d, "bullish") == (True, "")
    assert sc.gate2_test(sc.derive_financials(dict(base, cost=101)), "bullish")[1] == "G2-OPINC"
    assert sc.gate2_test(sc.derive_financials(dict(base, shares=106)), "bullish")[1] == "G2-DILUTION"
    assert sc.gate2_test(sc.derive_financials(dict(base, shares=106)), "bearish")[0]       # no dilution test bearish
    assert sc.gate2_test(sc.derive_financials(dict(base, eps=0.97)), "bullish")[1] == "G2-EPS"
    assert sc.gate2_test(sc.derive_financials(dict(base, rev=110, cost=99.6)), "bearish")[0]   # +4% growth passes
    assert sc.gate2_test(sc.derive_financials(dict(base, rev=110, cost=99.0)), "bearish")[1] == "G2-OPINC"  # +10%
    assert sc.gate2_test(sc.derive_financials(dict(base, cost=105)), "bearish")[0]           # negative OpInc ok bearish
    assert sc.gate2_test(sc.derive_financials(dict(base, cost=101)), "bullish", lite=True)[1] == "G2-OPINC"
    assert sc.gate2_test(sc.derive_financials(dict(base, cost=101)), "bearish", lite=True)[0]


def test_gate2_short_test_and_untested():
    d = sc.derive_financials({"rev": 1, "cost": 0, "eps": 1, "shares": 1, "short": 0.0203, "prior_short": 0.02})
    assert sc.gate2_short_test(d, "bullish") == (False, "G2-SI")
    assert sc.gate2_short_test(d, "bearish")[0]
    assert set(sc.untested_checks(d)) == {"OpInc growth", "EPS change", "diluted shares change"}
    tiny = sc.derive_financials({"rev": 100, "cost": 90, "ya_rev": 100, "ya_cost": 99.5, "eps": 1, "shares": 1})
    assert tiny["opinc_growth"] is None and "OpInc growth" in sc.untested_checks(tiny)


def test_gate2_borderline_and_adjusted_split_verdict():
    d = sc.derive_financials({"rev": 100, "cost": 90.2, "ya_rev": 100, "ya_cost": 90, "eps": 1, "ya_eps": 1,
                              "shares": 1, "ya_shares": 1})
    assert sc.gate2_borderline(d, "bullish")
    bad = sc.derive_financials({"rev": 100, "cost": 95, "ya_rev": 100, "ya_cost": 90, "eps": 1, "ya_eps": 1,
                                "shares": 1, "ya_shares": 1})
    ok, code, note = sc.gate2_verdict(bad, "bullish", {"adj_eps": 1, "ya_adj_eps": 1, "adj_opinc": 10, "ya_adj_opinc": 10})
    assert ok and "basis note" in note
    ok, code, _ = sc.gate2_verdict(bad, "bullish", {"adj_eps": 1, "ya_adj_eps": 1, "adj_opinc": 5, "ya_adj_opinc": 10})
    assert not ok and code == "G2-OPINC"


def test_gate3_deal_and_report_soon_is_never_an_elimination():
    assert sc.deal_blocks(50, 52) and sc.deal_blocks(50, 50) and not sc.deal_blocks(50, 48)
    assert not sc.deal_blocks(50, 60, kind="stock")
    assert sc.report_soon("2026-11-05", D) and not sc.report_soon("2026-11-06", D)    # 5 trading days
    assert "G3-EARN" not in sc.REASON_CODES
    f = sc.funnel(100, 20, 8, 5, 3, codes={"G2-SI": 2, "G1-NODIP": 5, "G3-DIV": 0})
    assert f.endswith("Removed by reason code: G1-NODIP 5, G2-SI 2")               # gate order, zero counts left out
    try:
        sc.funnel(100, 20, 8, 5, 3, codes={"G3-EARN": 1}); raise AssertionError("unknown code accepted")
    except ValueError:
        pass


def test_size_doors_and_hygiene():
    assert sc.size_ok({"mcap": 20e9, "dollar_volume": 30e6}, "large")
    assert not sc.size_ok({"mcap": 20e9, "dollar_volume": 30e6, "sector": "bank"}, "large")
    assert sc.size_ok({"mcap": 20e9, "dollar_volume": 30e6, "sector": "bank"}, "large", allow_financials=True)
    assert sc.size_ok({"price": 10, "dollar_volume": 1e6, "mcap": 5e9}, "mid")
    assert not sc.size_ok({"price": 10, "dollar_volume": 1e6, "mcap": 5e9}, "small")
    u = sc.clean_universe([{"ticker": "AAA"}, {"ticker": "BRK.B"}, {"ticker": "X-P"}, {"ticker": "AAA"},
                           {"ticker": "FOO", "currency": "CAD"}])
    assert [d["ticker"] for d in u] == ["AAA"]
    assert sc.list_complete(500, 500) and not sc.list_complete(480, 500) and sc.list_complete(10, None)
    assert sc.accept_excerpt(1.2, "EPS", "Q3") and not sc.accept_excerpt(1.2, "EPS", "Q3", cut=True)


def test_stale_and_trading_days():
    assert sc.stale("2026-06-01", D) and not sc.stale("2026-09-30", D)
    assert sc.trading_days_until("2026-10-29", D) == 0 and sc.trading_days_until("2026-11-02", D) == 2
    assert sc.trading_days_until("2026-10-01", D) == -1


def test_stops_and_odds():
    assert close(sc.stop_price(100, "bearish", 0.08), 108)
    assert sc.stop_in_force(92, 95, "bullish") == 95 and sc.stop_in_force(108, 104, "bearish") == 104
    assert close(sc.trailing_stop(110, "bullish", 0.08), 101.2)
    o = sc.odds(110, 100, 0.3, 0.5)
    assert 0 < o["finish"] < o["touch"] <= 1 and close(o["touch"], 2 * o["finish"])
    assert sc.target_before_stop(100, 90, 92, "bullish") is None
    v = sc.realised_vol([100, 101, 100, 102, 101], 252)
    assert v and v > 0


def test_squeeze_rating_and_scout():
    q = sc.squeeze_rating(100, 0.30, 0.8, "normal", "swing", 10, 3)
    assert q["crowding"] == 1.0 and q["confidence"] == 1.0 and q["rating"] == "high"
    q2 = sc.squeeze_rating(100, 0.15, 0.8, "normal", "swing")
    assert close(q2["confidence"], 0.5) and sc.squeeze_rating(100, None, 0.8, "normal", "swing") is None
    rows = [{"ticker": "A", "short": 0.20, "price": 10, "dollar_volume": 30e6, "five_candle": 0.05, "sigma": 0.9, "days_to_cover": 6},
            {"ticker": "B", "short": 0.40, "price": 10, "dollar_volume": 30e6, "five_candle": 0.05, "sigma": 0.2, "days_to_cover": 6},
            {"ticker": "C", "short": 0.20, "price": 4, "dollar_volume": 30e6, "five_candle": 0.05, "sigma": 0.9}]
    ranked = sc.squeeze_scout(rows)
    assert [r["ticker"] for r in ranked] == ["A", "B"]                 # ranked by squeeze odds, not by s


def test_crypto_flow_and_target():
    m = sc.crypto_m(0.04, funding_8h=0.20 / (3 * 365))
    assert close(m["mFlow"], -0.05) and close(m["mTrend"], 0.04)          # trend from the Equations, not halved
    t = sc.crypto_target(100, -0.04, 2, "bearish", 0.03)
    assert t["target"] == 96 and t["entry"]


def test_reports_check_and_lockable():
    r = sc.reports_check(10, 100, 5, 5, 140)
    assert close(r["value"], 140) and not r["flag"]
    assert sc.reports_check(10, 100, 5, 5, 400)["flag"] and sc.reports_check(None, 1, 1, 1, 1) is None
    assert not sc.lockable(100, 101, 99.5, 102.5, "bullish")


def test_gate4_table_shape_and_refresh():
    d = worked()
    d.update(ticker="XYZ", m_eps=0.03)
    sc.score_row(d, P)
    assert d["entry"] == "Value"
    t = sc.gate4_table([d], P, sc.stamp("10:00", P, ["S&P 100"]), sc.funnel(100, 20, 8, 5, 1))
    assert t.startswith("*Nothing here is guaranteed")
    assert "| Ticker | Price | FTP | FTP vs price | Rolling M | Entry type | Notes |" in t
    assert "Stop" not in t.split("never multiplied")[1].split("Prices")[0] and "1 entries" in t   # no stop line by default
    t3 = sc.gate4_table([d], sc.Params(today=D, stop_pct=0.03), "stamp", "funnel")
    assert "Stop 3% (your setting)." in t3
    d["price"] = 56.0
    sc.score_row(d, P)                                                     # price refresh recomputes the legs
    assert d["entry"] is None and d["gap"] < 0


def test_notes_cell():
    d = {"mts": 0.04, "next_earnings": "2026-11-03", "entry": "Value"}
    assert sc.notes_cell(d, P) == "Strong trend; Held: report due 2026-11-03; re-run after it"
    assert sc.notes_cell({"mts": 0.0, "next_earnings": "2026-11-03"}, P) == "Report due 2026-11-03"   # not an entry
    assert sc.notes_cell({"mts": 0.0, "newer_quarter_out": True, "next_earnings": "2026-10-28"}, P).startswith("Report out")
    assert sc.notes_cell({"mts": 0.0}, P) == "none"


def test_eval_card_four_blocks_and_advice():
    d = worked()
    d.update(ticker="XYZ", next_earnings="2026-11-02")
    c = sc.build_card(d, P, atr10=1.40, insider=None, news1=0.02)
    txt = sc.eval_card_text(c, P, asof="2026-10-29 10:00")
    i = [txt.index(x) for x in ("| Ticker | Price | FTP", "| Input | Value", "| Type | m | Score", "**Plan.**", "Units:")]
    assert i == sorted(i)
    assert "| Insider activity (not required) | +0.0000 | data not found (scores 0.0; no penalty) |" in txt
    assert "| Options flow (not required) | +0.0000 | data not found (scores 0.0; no penalty) |" in txt
    assert "| Financial | Net revenue (OpInc growth y/y) | +0.0120 |" in txt
    assert "trade with caution" in txt and "Not advice." in txt
    own = sc.advice_plan(c, P, owned=True, cost=45)
    assert own.startswith("Owned position, ladder step") and "+15.6%" in own
    bad = dict(c, gap=-0.02)
    assert sc.advice_plan(bad, P).startswith("Not an entry")
    day = sc.Params(clock="day", today=D)
    assert "treat the target with extra caution" in sc.advice_plan(c, day)


def test_no_results_and_backtest_summary():
    m = sc.no_results_message(sc.Params(style="conservative", today=D), 1, 2, 0, 1)
    assert "step up to normal" in m and "Fair plus M" in m
    s = sc.backtest_summary([{"style": "normal", "clock": "swing", "hit": True, "captured": 0.5},
                             {"style": "normal", "clock": "swing", "hit": False, "captured": 0.1, "stop_first": True}], 0.4)
    g = s["groups"][("normal", "swing")]
    assert g["n"] == 2 and g["hit_rate"] == 0.5 and close(g["avg_captured"], 0.3) and g["stop_first"] == 0.5


def test_greeks_and_odds_report():
    g = sc.greeks(55.0, 52.0, 0.30, 0.5, "bullish")
    gp = sc.greeks(55.0, 52.0, 0.30, 0.5, "bearish")
    assert close(g["delta"] - gp["delta"], 1.0) and g["gamma"] > 0 and g["vega"] > 0 and g["theta_year"] < 0
    def call(P):   # Black-Scholes call at zero rate, to check delta and gamma by finite difference
        x = sc.greeks(55.0, P, 0.30, 0.5)
        return P * sc.phi(x["d1"]) - 55.0 * sc.phi(x["d2"])
    h = 0.01
    assert abs((call(52 + h) - call(52 - h)) / (2 * h) - g["delta"]) < 1e-5
    assert abs((call(52 + h) - 2 * call(52) + call(52 - h)) / h ** 2 - g["gamma"]) < 1e-4
    assert close(g["theta_day"], g["theta_year"] / 252)
    assert sc.greeks(55.0, 52.0, 0.0, 0.5) is None
    r = sc.odds_report(52.0, 54.97, 47.84, 0.30, "swing", "bullish")
    o = sc.odds(54.97, 52.0, 0.30, 0.5)
    assert close(r["finish"], o["finish"]) and close(r["touch"], o["touch"]) and r["per_year"] == 252
    assert sc.odds_report(52.0, 54.97, 47.84, 0.30, "day")["per_year"] == 252 * 4
    assert close(r["target_before_stop"], 0.6, 0.01) and r["greeks"]["delta"] > 0 and "zero" in r["drift"]
    c = sc.odds_report(100.0, 95.0, 108.0, 0.6, "day trade", "bearish", "implied", coin=True)
    assert c["per_year"] == 365 * 6 and c["greeks"]["delta"] < 0 and close(c["greeks"]["theta_day"], c["greeks"]["theta_year"] / 365)


def test_stop_settings_question_and_resolution():
    assert sc.Params(today=D).stop_used is None and not sc.Params(today=D).has_stop       # no stop unless asked
    assert sc.resolve_stop(False, style="normal") is None and sc.resolve_stop(None) is None
    assert sc.resolve_stop(True, style="normal") == 0.08 and sc.resolve_stop(True, style="aggressive") == 0.10
    assert sc.resolve_stop(True, pct=0.12) == 0.12                           # a named percent is used as given
    assert sc.resolve_stop(True, pct=0.12, cap=0.09) == 0.09 and sc.resolve_stop(True, cap=0.06) == 0.06
    assert "trailing stop" in sc.stop_question(P) and "static stop" in sc.stop_question(sc.Params(clock="day", today=D))
    assert sc.Params(clock="day", trail_pct=0.05, today=D).trail_used is None   # a day trade never trails
    d = worked()
    assert d["stop"] is None and sc.score_row(worked(), sc.Params(today=D, stop_pct=0.05))["stop"] == 52.0 * 0.95


def test_advice_follows_the_stop_setting():
    d = worked()
    none = sc.advice_plan(sc.build_card(d, P, atr10=1.40), P)
    assert "No stop is set" in none and "Dip odds before MFTP" in none and "trailing stop" not in none
    t = sc.Params(today=D, trail_pct=0.06)
    tr = sc.advice_plan(sc.build_card(d, t, atr10=1.40), t)
    assert "Trailing stop 6%" in tr and "the trailing stop manages the exit" in tr
    tight = sc.Params(today=D, stop_pct=0.02)
    c = sc.build_card(d, tight, atr10=1.40)
    assert c["stop_check"] is False and "not an entry at this stop" in sc.advice_plan(c, tight)
    txt = sc.eval_card_text(sc.build_card(d, P, atr10=1.40), P, first=False)
    assert "| Stop | none (not asked for) |" in txt and "Dip odds before MFTP" in txt


def test_stop_in_force_with_both_stops_both_stances():
    d = worked()
    both = sc.Params(today=D, stop_pct=0.05, trail_pct=0.08)
    c = sc.build_card(d, both, atr10=1.40)
    assert close(c["stop_level"], 52.0 * 0.95)                      # static 49.40 is above the trail start 47.84
    assert close(sc.stop_in_force(49.40, 47.84, "bullish"), 49.40) and close(sc.trailing_stop(60.0, "bullish", 0.08), 55.2)
    assert close(c["first_lift"], 52.0 * 0.95 / 0.92) and "the stop in force is the higher" in sc.advice_plan(c, both)
    bear = sc.Params(stance="bearish", today=D, stop_pct=0.05, trail_pct=0.08)
    assert close(sc.stop_in_force(54.6, 56.16, "bearish"), 54.6) and close(sc.trailing_stop(52.0, "bearish", 0.08), 56.16)
    only_trail = sc.build_card(d, sc.Params(today=D, trail_pct=0.08), atr10=1.40)
    assert close(only_trail["stop_level"], 47.84) and only_trail["static_stop"] is None and only_trail["first_lift"] is None
    assert bear.has_stop and bear.side == -1


def test_report_context_follows_the_hold():
    d = worked()
    d.update(next_earnings="2026-11-03")
    sc.score_row(d, P)
    held = sc.advice_context(sc.build_card(d, P, atr10=1.4), P)
    assert "the entry is held until the report" in held and "re-run" not in held
    free = sc.advice_context(dict(sc.build_card(d, P, atr10=1.4), held=False), P)
    assert "trade with caution if taken before it" in free


def test_ledger_line_and_forward_record():
    d = worked()
    d.update(ticker="XYZ", status="entry", gate=4, opinc=1.2e9, code="", reason="")
    line = sc.ledger_line(d)
    assert line.startswith("XYZ | entry | g4 | 52.00 |") and line.count(" | ") == 9
    rec = sc.forward_record(d, sc.Params(today=D, trail_pct=0.06), "2026-10-29")
    assert rec["ticker"] == "XYZ" and rec["stop"] is None and rec["trail_pct"] == 0.06 and rec["held"] is False
    assert set(rec) >= {"asof", "price", "ftp", "gap", "M", "entry", "squeeze"}


def test_report_due_entry_is_held_not_counted():
    d = worked()
    d.update(ticker="H", next_earnings="2026-11-03")
    sc.score_row(d, P)
    assert d["entry"] == "Value" and d["held"]
    t = sc.gate4_table([d], P, "stamp", "funnel")
    assert "| Value (held) |" in t and "Held: report due 2026-11-03; re-run after it" in t
    assert sc.advice_plan(sc.build_card(d, P, atr10=1.4), P).startswith("Held until the report on 2026-11-03")
    assert "+1 held for a report" in sc.funnel(100, 43, 12, 12, 4, advanced=20, held=1)


def test_funnel_advanced_and_sector_note():
    f = sc.funnel(452, 43, 12, 12, 5, "S&P 500", advanced=20)
    assert f.startswith("452 searched → 43 passed Gate 1 (20 advanced) → 12 Gate 2") and "widened to S&P 500" in f
    assert "advanced" not in sc.funnel(100, 20, 8, 5, 3, advanced=20)
    rows = [{"entry": "Value", "sector": "Health Care"}] * 3 + [{"entry": "Value", "sector": "Tech"}] * 2
    assert sc.sector_note(rows) == "Sector note: 3 of 5 entries are Health Care."
    assert sc.sector_note([{"entry": "Value", "sector": "A"}, {"entry": "Value", "sector": "B"}]) == ""


def test_consensus_median_and_quarter_match():
    assert sc.consensus_median([1.24, 1.39, 1.38]) == 1.38 and close(sc.consensus_median([2.38, 2.45]), 2.415)
    assert sc.consensus_median([None]) is None
    rows = [{"period_end": "2026-08-01", "label": "FQ3 2026"}, {"period_end": "2026-05-02", "label": "FQ2 2026"}]
    assert sc.match_quarter(rows, "2026-08-02")["period_end"] == "2026-08-01"      # matched by date, not label
    assert sc.match_quarter(rows, "2026-10-31") is None


def test_adjusted_opinc_backup_when_base_is_tiny():
    d = sc.derive_financials({"rev": 88.4e9, "cost": 87.5e9, "ya_rev": 83.7e9, "ya_cost": 83.68e9})
    assert d["opinc_growth"] is None and "OpInc growth" in sc.untested_checks(d)
    a = sc.derive_financials({"rev": 88.4e9, "cost": 87.5e9, "ya_rev": 83.7e9, "ya_cost": 83.68e9,
                              "adj_opinc": 1.2e9, "ya_adj_opinc": 0.98e9})
    assert close(a["opinc_growth"], 1.2 / 0.98 - 1) and a["opinc_basis"].startswith("adjusted")
    assert "OpInc growth" not in sc.untested_checks(a)


def test_partial_candle_volume_left_out():
    b = _bars(0.003, -0.05, 5)
    v = list(b["volumes"]); v[-1] = v[-1] * 0.2                              # a mid-session snapshot
    _, full = sc.dip_legs(b["closes"], b["highs"], b["lows"], b["volumes"], P)
    _, mid = sc.dip_legs(b["closes"], b["highs"], b["lows"], v, P)
    _, part = sc.dip_legs(b["closes"], b["highs"], b["lows"], v, P, partial=True)
    assert mid["rvol_d"] < full["rvol_d"] and abs(part["rvol_d"] - full["rvol_d"]) < abs(mid["rvol_d"] - full["rvol_d"])


def test_odds_basis_greeks_on_request():
    q = sc.odds_basis_question()
    assert "standard" in q and "Greeks" in q and sc.ODDS_BASES == ("standard", "greeks")
    std = sc.odds_report(52.0, 54.97, None, 0.30, "swing", "bullish")
    assert std["basis"] == "standard" and "zero in log price" in std["drift"]           # default unchanged
    g = sc.odds_report(52.0, 54.97, 47.84, 0.30, "swing", "bullish", basis="greeks")
    gk = g["greeks"]
    assert g["basis"] == "greeks" and close(g["d2"], gk["d2"]) and close(g["d1"], gk["d1"])   # same model as the Greeks
    assert close(g["finish"], sc.phi(gk["d2"]))
    assert close(g["touch"], sc.phi(gk["d2"]) + 52.0 / 54.97 * sc.phi(gk["d1"]))
    assert g["finish"] < std["finish"] and g["touch"] < std["touch"]                  # the -sigma^2/2 drift lowers both
    assert close(g["target_before_stop"], (52.0 - 47.84) / (54.97 - 47.84))
    assert close(g["dip_odds"]["even"], 2 * 52.0 - 54.97) and close(g["dip_odds"]["one_in_four"], 4 * 52.0 - 3 * 54.97)
    far = sc.dip_odds(10.0, 20.0, "bullish", "greeks")                                # 4P - 3U below zero: no level
    assert far["one_in_four"] is None and far["one_in_four_pct"] is None and close(far["even"], 0.0)
    b = sc.odds_report(100.0, 95.0, 108.0, 0.4, "swing", "bearish", basis="greeks")
    d1, d2 = b["d1"], b["d2"]
    assert close(b["finish"], sc.phi(-d2)) and close(b["touch"], min(1.0, sc.phi(-d2) + 100 / 95 * sc.phi(-d1)))
    assert close(b["target_before_stop"], (108 - 100) / (108 - 95))
    try:
        sc.odds(54.97, 52.0, 0.3, 0.5, "bullish", "implied"); raise AssertionError("unknown basis accepted")
    except ValueError:
        pass


def test_odds_report_without_a_stop_and_backtest_dips():
    r = sc.odds_report(52.0, 54.97, None, 0.30, "swing", "bullish")
    assert r["target_before_stop"] is None and close(r["dip_odds"]["even"], 52.0 ** 2 / 54.97)
    s = sc.backtest_summary([{"style": "normal", "clock": "swing", "hit": True, "captured": 1.0, "dip": -0.04},
                             {"style": "normal", "clock": "swing", "hit": False, "captured": 0.2, "dip": -0.10}])
    g = s["groups"][("normal", "swing")]
    assert "stop_first" not in g and close(g["avg_dip_before_hit"], -0.07)


if __name__ == "__main__":
    tests = [(n, f) for n, f in sorted(globals().items()) if n.startswith("test_") and callable(f)]
    fails = 0
    for n, f in tests:
        try:
            f()
        except Exception as e:
            fails += 1
            print("FAIL", n, type(e).__name__, e)
    print(f"{len(tests) - fails}/{len(tests)} passed")
    sys.exit(1 if fails else 0)
```

<!-- file: scripts/scout_harness.py -->

# C3 · `scripts/scout_harness.py` (loop harness, test bed only)

Save this block as `scripts/scout_harness.py`, with the other code blocks in one folder. Do not read it on a normal run.

```python
"""Market Scout v2.0 loop harness (C3): a test bed, never used on a live run.

It runs the written loop rules (M1 inner loop, M3-M6 gates, M7 outer loop, budget, refill, completion pass, fallbacks)
against injected sources, so the rules can be tested for consistency: nothing is looked up twice, a dead source is
skipped, EDGAR's filed figure replaces any other, the refill is capped, the budget stops the run, the completion pass
retries only missing figures. All maths comes from scout_calc (C1). On a live run the AI follows the same rules with
its own tools; the rules text governs, and this file is fixed where it differs.

Sources are injected as `fetch`: {step: [(source name, fn), ...]} in the written order. fn(ticker) returns a dict of
figures (None or {} = no answer; an exception = a failed call). The "universe" step's fn takes the universe name and
returns a list of candidate dicts (ticker, price, mcap, dollar_volume, sector, currency).
"""
import re
from dataclasses import dataclass, field

import scout_calc as sc

SOURCE_FAIL_LIMIT = 2                    # a source failing twice in a row is skipped for the run
REFILL_ROUNDS = 3
AUTHORITY = {"EDGAR": ("rev", "cost", "eps", "shares", "ya_rev", "ya_cost", "ya_eps", "ya_shares")}
LADDERS = {"large": ["S&P 100", "S&P 500", "Russell 1000", "Russell 2000"],
           "mid": ["S&P MidCap 400", "Russell Midcap", "mid-cap screen"],
           "small": ["S&P SmallCap 600", "Russell 2000", "small-cap screen"]}
LADDERS["mid/small"] = LADDERS["mid"] + LADDERS["small"]

BARS = ("closes", "highs", "lows", "volumes")
SHORT = ("short", "prior_short")
STATEMENTS = ("rev", "cost", "eps", "shares", "period_end")
YEAR_AGO = ("ya_rev", "ya_cost", "ya_eps", "ya_shares")
DEAL = ("cash_offer",)
EPS = ("eps_adj",)
EPS_BASE = ("eps_guide", "eps_consensus")
DIVIDEND = ("div_latest", "div_prior", "div_per_year")
NEXT = ("next_earnings",)                # calendar: notes and the report hold only; a miss never parks


@dataclass
class Row:
    ticker: str
    universe: str = ""
    data: dict = field(default_factory=dict)       # the cache: every figure ever found
    src: dict = field(default_factory=dict)
    notfound: set = field(default_factory=set)
    status: str = "active"   # active | cached_g1 | eliminated | parked | missed_cut | entry | held | untested | split
    gate: int = 0
    stalled: int = 0
    missing: list = field(default_factory=list)
    code: str = ""
    reason: str = ""
    notes: list = field(default_factory=list)
    untested: list = field(default_factory=list)
    auth_done: set = field(default_factory=set)


class Log:
    def __init__(self):
        self.rows, self.fails, self.codes = {}, {}, {}
        self.calls = []                      # (step, source, ticker): every call made, for the tests
        self.universes_used, self.completion_done = [], False

    def row(self, ticker, universe=""):
        return self.rows.setdefault(ticker, Row(ticker, universe))

    def eliminate(self, r, gate, code, reason=""):
        r.status, r.code, r.reason = "eliminated", code, f"gate {gate}: {reason or code}"
        self.codes[code] = self.codes.get(code, 0) + 1

    def park(self, r, gate, missing):
        r.status, r.stalled, r.missing = "parked", gate, list(missing)
        r.reason = f"gate {gate}: data not found {list(missing)}"

    def by_status(self, *status):
        return [r for r in self.rows.values() if r.status in status]


def _call(log, step, name, fn, arg, budget):
    """One source call; a failed call is retried once (the retry counts once against the budget)."""
    budget.spend()
    log.calls.append((step, name, arg))
    for attempt in (1, 2):
        try:
            out = fn(arg)
            log.fails[name] = 0
            return out
        except sc.BudgetStop:
            raise
        except Exception:
            if attempt == 2:
                log.fails[name] = log.fails.get(name, 0) + 1
    return None


def fill(log, r, step, keys, fetch, budget, force=False):
    """M1 inner loop for one step: cache first, sources in order, only missing fields step on, dead sources skipped,
    EDGAR read once per row for its filed keys and its figure replaces any other. Returns the keys still missing."""
    if force:
        for k in keys:
            r.notfound.discard(k)

    def todo():
        return [k for k in keys if r.data.get(k) is None and k not in r.notfound]

    for name, fn in fetch.get(step, []):
        auth = AUTHORITY.get(name, ())
        auth_pending = bool(auth) and name not in r.auth_done and any(k in auth for k in keys)
        if not todo() and not auth_pending:
            continue
        if log.fails.get(name, 0) >= SOURCE_FAIL_LIMIT:
            continue
        got = _call(log, step, name, fn, r.ticker, budget) or {}
        if auth:
            r.auth_done.add(name)
        for k, v in got.items():               # every figure returned is cached, asked for or not
            if v is None:
                continue
            if r.data.get(k) is None:
                r.data[k], r.src[k] = v, name
            elif k in auth and r.src.get(k) != name:
                if r.data[k] != v:
                    r.notes.append(f"{k}: {r.src[k]} figure replaced by the filed {name} figure")
                r.data[k], r.src[k] = v, name
    left = [k for k in keys if r.data.get(k) is None]
    r.notfound.update(left)
    return left


# ----------------------------------------------------------------------------- Gate 1
def load_universe(log, name, fetch, budget):
    for src, fn in fetch.get("universe", []):
        if log.fails.get(src, 0) >= SOURCE_FAIL_LIMIT:
            continue
        got = _call(log, "universe", src, fn, name, budget)
        if got:
            return got
    return []


def gate1(log, universe, params, fetch, budget):
    """List, hygiene and size door, bars, dip checks. Returns the passers from this universe (not yet ranked)."""
    log.universes_used.append(universe)
    size = params.size
    if size == "mid/small":
        size = "mid" if universe in LADDERS["mid"] else "small"
    passers = []
    for d in sc.clean_universe(load_universe(log, universe, fetch, budget)):
        if d["ticker"] in log.rows or not sc.size_ok(d, size, d.get("allow_financials", False)):
            continue
        r = log.row(d["ticker"], universe)
        r.data.update({k: v for k, v in d.items() if v is not None and k != "ticker"})
        left = fill(log, r, "bars", BARS, fetch, budget)
        if left:
            log.park(r, 1, left)
            continue
        code, legs = sc.dip_legs(r.data["closes"], r.data["highs"], r.data["lows"], r.data["volumes"], params)
        if code != "PASS":
            log.eliminate(r, 1, code)
            continue
        r.data.update(legs)
        r.data["split_flag"] = sc.split_unadjusted(r.data)
        r.gate = 1
        passers.append(r)
    return passers


def rank_g1(rows, params):
    return sorted(rows, key=lambda r: (r.data["split_flag"], -params.side * r.data["mTs"]))


# ----------------------------------------------------------------------------- Gates 2-4
def gate2(log, r, params, fetch, budget, mode):
    if mode == "off":
        return True
    left = fill(log, r, "short", SHORT, fetch, budget)
    if "short" in left:
        log.park(r, 2, ["short"])
        return False
    r.data["short_chg"] = sc._rel(r.data["short"], r.data.get("prior_short"))
    ok, code = sc.gate2_short_test(r.data, params.stance)
    if not ok:
        log.eliminate(r, 2, code)
        return False
    left = fill(log, r, "statements", STATEMENTS + YEAR_AGO, fetch, budget)
    if [k for k in left if k in STATEMENTS]:
        log.park(r, 2, [k for k in left if k in STATEMENTS])
        return False
    if sc.stale(r.data["period_end"], params.today):
        log.park(r, 2, ["a quarter ended within 135 days"])
        return False
    d = sc.derive_financials(dict(r.data))
    r.data.update({k: d[k] for k in ("opinc", "ya_opinc", "opinc_growth", "opinc_base_tiny", "shares_chg", "short_chg")})
    r.untested = sc.untested_checks(d)
    ok, code, note = sc.gate2_verdict(d, params.stance, r.data.get("adjusted"), lite=(mode == "lite"))
    if note:
        r.notes.append(note)
    if not ok:
        log.eliminate(r, 2, code)
        return False
    r.gate = 2
    return True


def gate3(log, r, params, fetch, budget):
    left = fill(log, r, "deal", DEAL, fetch, budget)
    if left:
        log.park(r, 3, left)
        return False
    if sc.deal_blocks(r.data["price"], r.data["cash_offer"], r.data.get("deal_kind", "cash")):
        log.eliminate(r, 3, "G3-DEAL")
        return False
    fill(log, r, "eps", EPS + EPS_BASE, fetch, budget)
    base = r.data.get("eps_guide") or r.data.get("eps_consensus")
    if r.data.get("eps_adj") is None or base is None:
        log.park(r, 3, [k for k in ("eps_adj", "eps guide or consensus") if
                        (k == "eps_adj" and r.data.get(k) is None) or (k != "eps_adj" and base is None)])
        return False
    if sc.eps_blocks(r.data["eps_adj"], base, params.stance):
        log.eliminate(r, 3, "G3-EPS")
        return False
    r.data["m_eps"] = sc.eps_m(r.data["eps_adj"], r.data.get("eps_guide"), r.data.get("eps_consensus"))
    fill(log, r, "dividend", DIVIDEND, fetch, budget)
    latest, prior = r.data.get("div_latest"), r.data.get("div_prior")
    elim, note = sc.dividend_test(latest, prior, params.stance)
    if elim is None:
        log.park(r, 3, ["previous regular dividend"])
        return False
    if elim:
        log.eliminate(r, 3, "G3-DIV", note)
        return False
    r.data["dividend_annual"] = sc.annual_dividend(latest, r.data.get("div_per_year") or 4) if latest else 0.0
    r.gate = 3
    return True


def gate4(log, r, params, fetch, budget):
    if fill(log, r, "short", SHORT, fetch, budget) and r.data.get("short") is None:
        log.park(r, 4, ["short"])
        return False
    fill(log, r, "price", ("live_price",), fetch, budget)
    fill(log, r, "calendar", NEXT, fetch, budget)
    d = dict(r.data, ticker=r.ticker, price=r.data.get("live_price") or r.data["price"])
    d.setdefault("opinc_growth", None)
    s = sc.score_row(d, params)
    if s is None:
        log.park(r, 4, ["legs at the current price"])
        return False
    if "ftp" not in s:                      # a Gate 1 check fails at the current price: dropped
        log.eliminate(r, 4, s.get("g1_code", "G1-DATA"), "Gate 1 check failed at the current price")
        return False
    r.data.update({k: s[k] for k in ("price", "ftp", "gap", "M", "m_div", "m_nr", "mTs", "entry", "stop", "held")})
    if s["entry"] is None:
        r.status = "missed_cut"
        return False
    r.status = ("split" if r.data.get("split_flag") else "untested" if r.untested
                else "held" if s.get("held") else "entry")             # held: shown, never counted toward 3
    r.gate = 4
    return r.status == "entry"


def gates_2_to_4(log, rows, params, fetch, budget, mode, start=2):
    for r in rows:
        r.status = "active"
        if start <= 2 and not gate2(log, r, params, fetch, budget, mode):
            continue
        if start <= 3 and not gate3(log, r, params, fetch, budget):
            continue
        gate4(log, r, params, fetch, budget)


# ----------------------------------------------------------------------------- outer loop
@dataclass
class Result:
    log: Log
    entries: list
    stopped: bool = False
    widened_to: str = ""
    refills: int = 0
    note: str = ""


def run_scout(params, fetch, budget=None, top_n=20, min_entries=3, gate2_mode=None, ladder=None):
    """Gate 1 with trigger A, Gates 2-4, trigger B (refill up to 3 rounds, then widen), the half-budget stop and the
    completion pass. A budget stop returns what is finished with stopped=True."""
    log, budget = Log(), budget or sc.CallBudget()
    ladder = list(ladder or LADDERS.get(params.size, LADDERS["large"]))
    mode = gate2_mode or ("lite" if params.clock == "day" else "full")
    res = Result(log, [])

    def entries():
        return sorted(log.by_status("entry"), key=lambda r: r.data["gap"], reverse=(params.stance == "bullish"))

    def walk_gate1():
        """Trigger A: widen until top_n pass Gate 1 or the ladder is used. Returns the advanced rows."""
        pool = []
        while ladder and len(pool) < top_n:
            u = ladder.pop(0)
            pool += gate1(log, u, params, fetch, budget)
            if len(log.universes_used) > 1:
                res.widened_to = u
        pool = rank_g1(pool, params)
        for r in pool[top_n:]:
            r.status = "cached_g1"
        return pool[:top_n]

    try:
        gates_2_to_4(log, walk_gate1(), params, fetch, budget, mode)
        while len(entries()) < min_entries:
            cached = rank_g1(log.by_status("cached_g1"), params)
            if cached and res.refills < REFILL_ROUNDS:
                res.refills += 1
                gates_2_to_4(log, cached[:top_n], params, fetch, budget, mode)
                continue
            if ladder and not (entries() and budget.over_half):
                gates_2_to_4(log, walk_gate1(), params, fetch, budget, mode)
                continue
            if not ladder and not log.completion_done:
                completion_pass(log, params, fetch, budget, mode)
            break
    except sc.BudgetStop:
        res.stopped, res.note = True, f"budget stop at {budget.used} calls"
    res.entries = entries()
    return res


def completion_pass(log, params, fetch, budget, mode):
    """Retries only the missing figures of parked rows and resumes each at its stalled gate."""
    log.completion_done = True
    for r in log.by_status("parked"):
        steps = {"short": SHORT, "statements": STATEMENTS, "deal": DEAL, "eps": EPS + EPS_BASE,
                 "dividend": DIVIDEND, "bars": BARS}
        for step, keys in steps.items():
            miss = [k for k in keys if r.data.get(k) is None and k in r.notfound]
            if miss:
                fill(log, r, step, tuple(miss), fetch, budget, force=True)
        if r.stalled == 1:
            continue                       # Gate 1 rows re-enter only through a new universe pass
        gates_2_to_4(log, [r], params, fetch, budget, mode, start=r.stalled)
        if r.status == "entry":
            r.notes.append("completed in the fallback pass")


def fallbacks(log, params):
    """Rows for scout_calc.fallback_tables: near misses (missed the cut, under 5% on the wrong side), incomplete,
    untested and split. Never entries."""
    def row(r):
        return {"ticker": r.ticker, **{k: r.data.get(k) for k in ("price", "ftp", "gap", "M")}, "untested": r.untested}
    near = [row(r) for r in log.by_status("missed_cut") if sc.near_miss_ok(r.data["gap"], params.stance)]
    inc = [{"ticker": r.ticker, "stalled": r.stalled, "missing": r.missing,
            "gathered": ", ".join(sorted(k for k in r.data if r.data[k] is not None and k not in BARS)) or "-"}
           for r in log.by_status("parked")]
    return {"near": near, "incomplete": inc, "untested": [row(r) for r in log.by_status("untested")],
            "split": [row(r) for r in log.by_status("split")]}


def funnel_line(log, res):
    searched = len(log.rows)
    g = lambda n: sum(1 for r in log.rows.values() if r.gate >= n)
    advanced = g(1) - len(log.by_status("cached_g1"))
    return sc.funnel(searched, g(1), g(2), g(3), len(res.entries), res.widened_to or None, log.codes,
                     advanced=advanced, held=len(log.by_status("held")))


def lookups_per_key(log):
    """(step, ticker) -> number of calls; the tests use it to prove nothing is looked up twice."""
    out = {}
    for step, name, t in log.calls:
        out[(step, name, t)] = out.get((step, name, t), 0) + 1
    return out


__all__ = [n for n in dir() if not n.startswith("_") and not re.match(r"^(re|dataclass|field)$", n)]
```

<!-- file: scripts/test_scout_harness.py -->

# C4 · `scripts/test_scout_harness.py` (loop harness tests)

Save this block as `scripts/test_scout_harness.py`, with the other code blocks in one folder. Do not read it on a normal run.

```python
"""Tests for the loop harness (C4): the written loop rules hold together. Run: python3 -I test_scout_harness.py"""
import datetime
import math
import os
import sys

sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import scout_calc as sc          # noqa: E402
import scout_harness as h        # noqa: E402

D = datetime.date(2026, 11, 23)


def bars(trend=0.003, dip=-0.05, days=5, n=200, vol_dip=0.8):
    c = [100 * math.exp(trend * i) for i in range(n - days)]
    top = c[-1]
    c += [top * math.exp(math.log(1 + dip) * j / days) for j in range(1, days + 1)]
    return {"closes": c, "highs": [x * 1.01 for x in c], "lows": [x * 0.99 for x in c],
            "volumes": [1e6] * (n - days) + [vol_dip * 1e6] * days}


GOOD = dict(short=0.01, prior_short=0.01, rev=1000, cost=800, eps=1.00, shares=1e8, period_end="2026-09-30",
            ya_rev=900, ya_cost=750, ya_eps=0.90, ya_shares=1e8, cash_offer=0, eps_adj=1.00, eps_guide=1.00,
            div_latest=0.20, div_prior=0.20, div_per_year=4)


class World:
    """Universes of synthetic names. spec per ticker: bars kwargs plus figure overrides."""

    def __init__(self, universes):
        self.universes, self.book = {}, {}
        for u, names in universes.items():
            self.universes[u] = []
            for t, spec in names.items():
                spec = dict(spec)
                b = bars(**spec.pop("bars", {}))
                self.book[t] = {**GOOD, **b, **spec}
                self.universes[u].append({"ticker": t, "price": b["closes"][-1], "mcap": 5e10, "dollar_volume": 1e8,
                                          "sector": "Technology", "currency": "USD"})

    def pick(self, keys):
        return lambda t: {k: self.book[t].get(k) for k in keys}

    def fetch(self, **override):
        f = {"universe": [("Finviz", lambda u: self.universes.get(u, []))],
             "bars": [("Webull", self.pick(h.BARS))],
             "short": [("ChartExchange", self.pick(h.SHORT))],
             "statements": [("Bigdata.com", self.pick(h.STATEMENTS + h.YEAR_AGO))],
             "deal": [("Google", self.pick(h.DEAL))],
             "eps": [("Bigdata.com", self.pick(h.EPS + h.EPS_BASE))],
             "dividend": [("Bigdata.com", self.pick(h.DIVIDEND))],
             "price": [("Webull", lambda t: {"live_price": self.book[t]["closes"][-1]})],
             "calendar": [("Webull", self.pick(h.NEXT))]}
        f.update(override)
        return f


def P(**kw):
    return sc.Params(today=D, **kw)


def names(n, prefix="N", **spec):
    return {f"{prefix}{i}": dict(spec) for i in range(n)}


def test_full_run_entries_funnel_and_no_double_lookup():
    w = World({"S&P 100": {**names(4), "OUT": {"bars": {"dip": 0.02, "days": 1}}, "SI": {"short": 0.03}}})
    res = h.run_scout(P(), w.fetch(), top_n=20, min_entries=3)
    assert len(res.entries) == 4 and all(r.data["entry"] for r in res.entries)
    assert res.log.rows["OUT"].code == "G1-NODIP" and res.log.rows["SI"].code == "G2-SI"
    assert max(h.lookups_per_key(res.log).values()) == 1          # nothing looked up twice
    line = h.funnel_line(res.log, res)
    assert "Removed by reason code" in line and "G1-NODIP 1" in line and "G2-SI 1" in line


def test_short_interest_is_tested_before_any_statement_lookup():
    w = World({"S&P 100": {"SI": {"short": 0.03}, **names(3)}})
    res = h.run_scout(P(), w.fetch())
    assert not [c for c in res.log.calls if c[0] == "statements" and c[2] == "SI"]


def test_trigger_a_widens_until_top_n_pass_gate_1():
    w = World({"S&P 100": names(3, "A"), "S&P 500": names(3, "B"), "Russell 1000": names(3, "C")})
    res = h.run_scout(P(), w.fetch(), top_n=5, min_entries=3)
    assert res.log.universes_used[:2] == ["S&P 100", "S&P 500"] and res.widened_to == "S&P 500"
    assert sum(1 for r in res.log.rows.values() if r.status == "cached_g1") == 1


def test_inner_loop_partial_answers_and_dead_source():
    w = World({"S&P 100": names(4)})
    calls = {"dead": 0}

    def dead(t):
        calls["dead"] += 1
        raise RuntimeError("down")
    partial = lambda t: {"short": w.book[t]["short"]}                      # prior print missing
    second = lambda t: {"short": 999, "prior_short": w.book[t]["prior_short"]}
    f = w.fetch(short=[("Dead", dead), ("Partial", partial), ("Second", second)])
    res = h.run_scout(P(), f)
    assert calls["dead"] == 4                      # two calls, each retried once, then skipped for the run
    r = res.log.rows["N3"]
    assert r.src["short"] == "Partial" and r.data["short"] == 0.01 and r.src["prior_short"] == "Second"


def test_edgar_figure_replaces_any_other_source():
    w = World({"S&P 100": names(3)})
    edgar = lambda t: {"eps": 1.05}
    f = w.fetch(statements=[("Bigdata.com", w.pick(h.STATEMENTS + h.YEAR_AGO)), ("EDGAR", edgar)])
    res = h.run_scout(P(), f)
    r = res.log.rows["N0"]
    assert r.data["eps"] == 1.05 and r.src["eps"] == "EDGAR" and any("replaced by the filed EDGAR" in n for n in r.notes)


def test_budget_stop_returns_finished_entries_without_estimating():
    w = World({"S&P 100": names(6)})
    res = h.run_scout(P(), w.fetch(), budget=sc.CallBudget(20))
    assert res.stopped and "budget stop" in res.note and len(res.entries) < 6


def test_refill_runs_before_widening_and_is_capped_at_three_rounds():
    bad = {"cash_offer": 10**6}                                            # every name fails Gate 3 (cash deal)
    w = World({"S&P 100": names(10, "A", **bad), "S&P 500": names(2, "B")})
    res = h.run_scout(P(), w.fetch(), top_n=2, min_entries=3)
    assert res.refills == 3
    assert res.log.universes_used[:2] == ["S&P 100", "S&P 500"]            # widened only after the refill rounds
    assert sum(1 for r in res.log.rows.values() if r.status == "cached_g1" and r.ticker.startswith("A")) == 2


def test_half_budget_spent_with_one_entry_stops_widening():
    w = World({"S&P 100": {"GOOD": {}, **names(5, "X", cash_offer=10**6)}, "S&P 500": names(3, "B")})
    res = h.run_scout(P(), w.fetch(), budget=sc.CallBudget(45), top_n=6, min_entries=3)
    assert len(res.entries) == 1 and "S&P 500" not in res.log.universes_used and not res.stopped


def test_completion_pass_retries_only_missing_figures_and_resumes_at_the_stalled_gate():
    w = World({"S&P 100": names(2)})
    seen = {}

    def flaky(t):                                  # dividend not found on the first pass, found on the retry
        seen[t] = seen.get(t, 0) + 1
        return w.pick(h.DIVIDEND)(t) if seen[t] > 1 or t != "N1" else {"div_latest": 0.2, "div_prior": None}
    res = h.run_scout(P(), w.fetch(dividend=[("Bigdata.com", flaky)]), min_entries=3)
    r = res.log.rows["N1"]
    assert res.log.completion_done and r.status == "entry" and "completed in the fallback pass" in r.notes
    assert not [c for c in res.log.calls if c[0] == "deal" and c[2] == "N1"][1:]   # Gate 3 deal not re-fetched


def test_fallbacks_on_request():
    w = World({"S&P 100": {"OK": {}, "MISS": {"bars": {"dip": -0.02, "days": 3}, "short": 0.10},
                           "NODATA": {"eps_guide": None}}})
    res = h.run_scout(P(), w.fetch(), min_entries=3)
    fb = h.fallbacks(res.log, P())
    assert [r["ticker"] for r in fb["incomplete"]] == ["NODATA"]
    text = sc.fallback_tables(**fb)
    assert "Incomplete" in text and "NODATA" in text
    assert sc.fallback_tables() == "No fallbacks held back."


def test_bearish_run_mirrors():
    up = {"bars": {"trend": -0.003, "dip": 0.05, "days": 5}, "div_latest": 0, "div_prior": 0,
          "eps": 0.90, "ya_eps": 1.00, "ya_rev": 900, "ya_cost": 700}             # weaker EPS, flat OpInc
    w = World({"S&P 100": names(3, "R", **up)})
    res = h.run_scout(P(stance="bearish"), w.fetch())
    assert len(res.entries) == 3 and all(r.data["gap"] < 0 for r in res.entries)


def test_day_trade_runs_lite_gate_2():
    w = World({"S&P 100": names(3, "D", rev=1000, cost=800, ya_rev=1000, ya_cost=500)})   # OpInc growth −40%
    res = h.run_scout(P(clock="day"), w.fetch())
    rows = res.log.rows.values()                   # lite Gate 2: only short interest and the OpInc sign test
    assert all(r.gate >= 3 or r.status in ("entry", "missed_cut") for r in rows)
    assert not [c for c in res.log.codes if c.startswith("G2")]


def test_call_budget_and_opening_questions():
    b = sc.CallBudget(10)
    b.spend(6)
    assert b.remaining == 4 and b.over_half and b.gate_share("Gate 1") == 4
    try:
        b.spend(5)
        assert False
    except sc.BudgetStop:
        pass
    assert sc.CallBudget(None).remaining is None
    ask, line = sc.opening_questions({"stance": "bearish", "clock": "swing"})
    assert len(ask) == 4 and "bearish" in line and "call budget 400" in line


def test_report_due_entry_is_held_and_not_counted_toward_three():
    w = World({"S&P 100": {**names(3), "REP": {"next_earnings": "2026-11-24"}},
               "S&P 500": names(2, prefix="M")})
    res = h.run_scout(P(), w.fetch(), top_n=20, min_entries=4)
    assert res.log.rows["REP"].status == "held" and "REP" not in [r.ticker for r in res.entries]
    assert len(res.entries) >= 4 and "S&P 500" in res.log.universes_used       # the held row did not fill the count
    line = h.funnel_line(res.log, res)
    assert "+1 held for a report" in line and "passed Gate 1" in line


def test_funnel_shows_advanced_when_gate1_passes_exceed_top_n():
    w = World({"S&P 100": names(25)})
    res = h.run_scout(P(), w.fetch(), top_n=20, min_entries=3)
    assert "25 passed Gate 1 (20 advanced)" in h.funnel_line(res.log, res)


if __name__ == "__main__":
    tests = [(n, f) for n, f in sorted(globals().items()) if n.startswith("test_") and callable(f)]
    fails = 0
    for n, f in tests:
        try:
            f()
        except Exception as e:
            fails += 1
            print("FAIL", n, type(e).__name__, e)
    print(f"{len(tests) - fails}/{len(tests)} passed")
    sys.exit(1 if fails else 0)
```
