# Market Analysis: complete project documentation

A personal **NIFTY F&O decision-support application** (React UI + Node.js server). It combines NSE market data with Angel One option-chain data, scores it with a rule-based engine and shows **BUY / SELL / NO TRADE**, the call (CE) or put (PE) to buy, a stop and a target. It then follows every alert as a **paper trade** so the real accuracy can be measured.

> This is decision support, not investment advice and not a trading bot. It never places orders. Angel One SmartAPI is the primary market-data source; NSE is used only for backup and for fields Angel One does not expose in this app.

Contents: [1 Purpose](#1-purpose-and-scope) · [2 Architecture](#2-architecture) · [3 Folder map](#3-folder-and-file-map) · [4 Install and run](#4-install-run-and-configure) · [5 Data sources](#5-data-sources) · [6 Server pipeline](#6-server-pipeline-step-by-step) · [7 Signal engine](#7-the-signal-engine) · [8 Trade levels and options](#8-trade-levels-stops-targets-and-options) · [9 Paper trading](#9-paper-trading-and-track-record) · [10 Heads-up alerts](#10-heads-up-early-warnings) · [11 Heatmap](#11-heatmap) · [12 Angel One](#12-angel-one-live-feed) · [13 Telegram](#13-telegram-alerts) · [14 API and WebSocket](#14-http-api-and-websocket) · [15 UI](#15-the-user-interface) · [16 Data files](#16-files-the-app-writes) · [17 Tools](#17-command-line-tools) · [18 Tests](#18-tests) · [19 Always-on](#19-running-all-day) · [20 Security](#20-security-and-privacy) · [21 Limits](#21-limits-and-honest-expectations) · [22 Troubleshooting](#22-troubleshooting) · [23 Change rules](#23-rules-for-changing-the-code)

---

## 1. Purpose and scope

| Item | Value |
|---|---|
| Instrument | NIFTY 50 index, its near-month futures and its options (BANKNIFTY and the old Market tab were removed) |
| Output | BUY / SELL / NO TRADE with score, entry, stop, target, option to buy, early warnings, paper-trade statistics |
| Data policy | **Real data only.** No mock, simulated or sample data anywhere. If real data is missing the answer is NO TRADE |
| Speed | 15 s API refresh; about 1 s re-scoring with Angel One live ticks |
| Not done | No order placement, no multi-user login, no database, no cloud hosting (runs on your own PC) |
| Goal | Find out, with evidence (paper trades), whether the rules have an edge. Accuracy of 100% is impossible; the app measures the real number |

## 2. Architecture

```
                 NSE website API (backup / unique fields)            Angel One SmartAPI (primary)
        market status, breadth, constituent/sector metadata           quotes, candles, option chain + live ticks:
                                                                      NIFTY, futures, VIX, stocks, 7 option strikes
                         |                                                   |
                         v                                                   v
   +--------------------------------------------------- Node.js server (port 5000) ----------------------------------+
   |  nseClient.js   --> service.js (orchestrator, poll every 15 s; re-score every 1 s when live ticks are fresh)     |
   |                      |- analytics.js  option-chain metrics, futures, buildup, delta, option picker              |
   |                      |- candles.js    1m/5m candles + candlestick patterns                                       |
   |                      |- levels.js     support / resistance from the chart                                        |
   |                      |- volume.js     futures volume spike                                                       |
   |                      |- heatmap.js    constituents + sectors                                                     |
   |                      |- signal.js     score -> BUY/SELL/NO TRADE, trade levels, alert confirmation               |
   |                      |- tracker.js    paper trades, statistics                                                   |
   |                      |- headsup.js    early warnings + their accuracy                                            |
   |                      '- session.js    09:30-15:15 IST rules                                                      |
   |  telegram.js (phone alerts)   snapshots.js (1/min history)   dataLock.js (single writer)   liveApi.js (login)    |
   +-----------------------------------------+----------------------+---------------------------------------------+
                                             | WebSocket /ws (full state each update)         | files in server/data/
                                             v                                                v
                              React UI (Vite dev: 6173, or served by the server at 5000 in production)
```

**Why Node.js + React:** Node handles many small network calls and WebSocket pushes without blocking; React with a throttled store (one render per 200 ms) keeps the screen smooth when data changes many times a second. The server always sends the **complete state** in each message, so a browser that falls behind just takes the next one (no lost-update bugs).

**Technology:** Node.js >= 18 (ES modules), `ws` (WebSocket), `undici` (HTTP with proxy support), `https-proxy-agent`, React 18, Vite 5, `@fontsource/plus-jakarta-sans`. Tests use Node's built-in `node --test`. There is no database: results are append-only JSON-lines files.

## 3. Folder and file map

```
Market Analysis/
  package.json                 root scripts (install:all, dev, build, start, test, backtest, review, telegram:test)
  README.md                    feature notes and how-to (older, shorter)
  PROJECT_DOCUMENTATION.md     this file
  scripts/
    dev.mjs                    starts server + UI together, Ctrl+C stops both
    install-autostart.ps1      Windows scheduled task "MarketAnalysisServer" (logon + weekdays 08:55, runs the watchdog) + never sleep on AC power
  run-server.ps1             watchdog: starts the server and restarts it whenever it stops
    uninstall-autostart.ps1    removes that task
  server/
    package.json               scripts: start, dev (node --watch), test, telegram:test, backtest, review
    data/                      everything the app writes (see section 16)
    src/
      index.js                 HTTP + WebSocket server, wiring, heartbeat, data lock
      config.js                ports, polling intervals, stale limit (env vars)
      liveApi.js               /api/live/* and /api/skip-today (local-only, origin-checked)
      dataLock.js              one-server-per-data-folder lock
      telegram.js              Telegram bot alerts
      telegramTest.js          "npm run telegram:test"
      snapshots.js             1-per-minute market snapshots
      backtestCli.js           "npm run backtest" runner (Angel One history)
      reviewCli.js             "npm run review" (losing-trade analysis)
      fno/
        service.js             the orchestrator (fetch, evaluate, alerts, trades, state)
        nseClient.js           NSE HTTP client (browser headers, proxy) + generic httpRequest
        analytics.js           option-chain metrics, futures metrics, OI buildup, Black-Scholes delta, option picker
        candles.js             tick points -> 1m -> 5m candles, candlestick patterns
        levels.js              support / resistance zones
        volume.js              VolumeTracker (5-minute volume spike)
        signal.js              RULES, scoreIntraday, tradeLevels, AlertTracker
        tracker.js             TradeTracker (paper trades, stats, factor stats, option stats)
        headsup.js             HeadsUpDetector + HeadsUpTracker
        heatmap.js             constituents, sector classification, heat metrics
        session.js             trading-session phases (IST)
        angel.js               Angel One login, instrument tokens, WebSocket, packet parser, connection manager
        totp.js                RFC 6238 one-time-code generator
        backtest.js            replay engine used by the backtest tool
        *.test.js              unit tests
  client/
    index.html, vite.config.js
    src/
      main.jsx, App.jsx        entry, tabs, hero banner
      useMarketFeed.js         shared WebSocket, reconnect with back-off, stale watchdog
      store.js                 holds latest state, throttled notify (200 ms)
      notifier.js              sound for new BUY/SELL (never for heads-up)
      styles.css               light/blue theme
      components/
        FnoPanel.jsx           toolbar, signal card, levels, volume, track record, heads-up, alert log
        Heatmap.jsx            sector treemap
        FeedStatus.jsx         Angel One connected / data live-or-stale indicators (toolbar pills)
        StatusBar.jsx          header and connection pill
        Icons.jsx              inline SVG icons
```

## 4. Install, run and configure

**Requirements:** Windows, Node.js 18 or newer, internet access (a corporate proxy is supported through `HTTPS_PROXY`).

```
npm run install:all     # installs server and client packages
npm run dev             # server on 5000 + UI on 6173 together (Ctrl+C stops both)
npm run dev:server      # or separately, http://localhost:5000
npm run dev:client      # http://localhost:6173
npm run build           # builds client/dist
npm start               # production: server also serves the UI at http://localhost:5000
npm test                # 81 server tests
```

The dev server runs with `node --watch`: **any edit to a server file restarts it**, which clears the in-memory Angel One session; the server logs in again by itself from `.env` when it restarts.

### Environment variables

| Variable | Default | Meaning |
|---|---|---|
| `PORT` | 5000 | Backend port |
| `UI_PORT` | 6173 | Vite dev UI port (set the same value for server and `dev:client`; the proxy and the login-form origin check follow it) |
| `NSE_BASE_URL` | https://www.nseindia.in | NSE website base URL |
| `HTTPS_PROXY` | none | Corporate proxy for NSE, Angel One and Telegram calls |
| `STALE_MS` | 120000 | How long a failed NSE value is kept (market open) before it is dropped from the screen |
| `FNO_SYMBOLS` | NIFTY | Tracked underlyings (only NIFTY is defined) |
| `FNO_POLL_MS` | 15000 | NSE poll interval (indices, futures); also the "one check" length for alert confirmation |
| `FNO_CHAIN_MS` | 60000 minimum | Angel One option-chain refresh; shorter values are clamped to 60 seconds |
| `FNO_ALERT_COOLDOWN_MS` | 300000 | Minimum gap between alerts for one symbol |
| `FNO_BIG_MOVE_PCT` | 0.2 | "Big move" size (%) for heads-up alerts and their accuracy checks |
| `MAX_BUFFERED_BYTES` | 1000000 | A browser with this much queued is skipped for one update |
| `ANGEL_API_KEY`, `ANGEL_CLIENT_CODE`, `ANGEL_PIN`, `ANGEL_TOTP_SECRET` | none | Automatic Angel One login for the option chain and live feed at server start (also used by `npm run backtest`) |
| `SUPABASE_URL`, `SUPABASE_SERVICE_KEY` or `SUPABASE_SERVICE_ROLE_KEY` | none | Optional backend-only signal history storage; the server falls back to `alerts.jsonl` if Supabase is unavailable. `SUPABASE_SERVICE_KEY` takes precedence if both key names are set. |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` | none | Phone alerts (chat id is auto-discovered after `/start`) |

Set secrets in the project's `.env` file (see `.env`, listed in `.gitignore`; read by [loadEnv.js](server/src/loadEnv.js) at server start, and by the backtest and Telegram test tools) or as Windows **user** environment variables, which take priority over the file. Never paste them in chat. Restart the server after editing `.env`.

## 5. Data sources

### 5.1 NSE website API (backup and Angel One-unavailable fields)

Called with browser-like headers and a cached cookie session initialized from `https://www.nseindia.in/`. Option-chain requests first load the available expiries, then fetch `/api/option-chain-v3?type=Indices&symbol=NIFTY&expiry=...`; they are throttled to at most once per 60 seconds. Unofficial endpoints, personal use only.

| Endpoint | Used for | Refresh |
|---|---|---|
| `/api/marketStatus` | Market open/closed state; Angel One has no equivalent endpoint | every cycle (15 s) |
| `/api/allIndices` | Advance/decline breadth (not exposed by Angel One); also fills missing index/VIX fields | every cycle |
| `/api/liveEquity-derivatives?index=nse50_fut` | Fills missing near-month futures fields when Angel One quote data is incomplete/unavailable | only as needed |
| `/api/option-chain-contract-info?symbol=NIFTY` and `/api/option-chain-v3?type=Indices&symbol=NIFTY&expiry=...` | Fallback option chain or missing option fields | at most once per 60 s |
| `/api/NextApi/apiClient?functionName=getGraphChart...&flag=1D` | Fallback intraday NIFTY chart candles | only if Angel One history is unavailable |
| `/api/NextApi/apiClient/marketWatchApi?functionName=getIndicesData&symbol=NIFTY 50` | Constituent membership and free-float market cap; Angel One supplies stock quotes when available | 30 s |
| `.../getIndexList` and `getIndicesData` for sector indices | Sector membership; Angel One has no equivalent in this app | every 30 min (retry in 2 min on failure) |

**No stale data rule:** if a call keeps failing, the last value is kept for `STALE_MS` and then removed, so the screen shows "-" or "No data yet" rather than an old price. Angel One WebSocket index/futures ticks are independently checked by exchange timestamp and order per token; missing or stale required ticks make that symbol and the aggregate feed stale. NSE indices must include fresh update timestamps and all required index, VIX, and breadth rows; stale, missing-timestamp, or partial responses fail the indices source. While the market is open, a signal also requires a valid, recent exchange timestamp for the option chain and any Angel One REST index/futures/VIX data used, plus an independent fresh Greeks timestamp when Angel One supplies the chain; missing selected-option IV/Greeks vetoes the signal, with no assumed delta. Poll back-off after total failure: `min(5 min, poll x 2^failures)`. When the market is closed the poll slows to 5 minutes. The browser also clears its numbers the moment its WebSocket drops.

### 5.2 Angel One SmartAPI (primary source; free for Angel One customers)

Angel One is preferred for index, futures, VIX and NIFTY constituent-stock quotes, REST snapshots, option-chain Greeks/quotes, and index intraday/daily candles. Live ticks, REST quotes, chain and history use the same in-memory Angel login session; REST health is checked at least every 30 seconds even when WebSocket ticks are fresh. The service uses NSE for a field only if the Angel One request/feed is unavailable or that field is absent. The two sources are not blindly mixed for a single field: each Angel value wins, and only missing values are filled from the backup. Angel One does not expose advance/decline, market status, constituent membership/weights or sector membership through the endpoints used here, so those remain NSE-sourced. Option quote requests use at most the nearest 21 strikes (ATM +/-10, calls and puts), are paced to respect Angel One's request limit, and refresh no more often than once per minute. One-minute chart history is cached for 30 seconds; previous-day candles are retried every minute until available. If neither source supplies option OI change, the app derives it from the first quote observed that day after a two-minute warmup; that in-memory baseline resets after a server restart.

| Endpoint | Used for | Refresh |
|---|---|---|
| `POST /rest/secure/angelbroking/marketData/v1/optionGreek` | Nearest-expiry option strikes and implied volatility | `FNO_CHAIN_MS` |
| `POST /rest/secure/angelbroking/market/v1/quote/` (`mode: FULL`) | Option LTP, current OI, volume and bid/ask depth; index/futures snapshots; NIFTY constituent-stock quotes; up to 50 tokens/request | 30 s health probe / chain cadence / 30 s for constituents |
| `POST /rest/secure/angelbroking/historical/v1/getCandleData` | Index one-minute intraday chart and daily previous-day high/low | 30 s cache / once daily (retry every 60 s if missing) |

### 5.3 What is never stored

Market prices are not saved as a price database. Only the app's own results (alerts, paper trades, heads-up outcomes) and the optional 1-per-minute snapshots are written.

## 6. Server pipeline, step by step

`service.js` is the heart. One **cycle** runs every `FNO_POLL_MS` (slower when closed or failing):

1. **Fetch**: Angel One REST snapshots first; an index/futures/VIX snapshot is usable only with a present exchange timestamp within `STALE_MS`. WebSocket ticks are also checked by exchange timestamp and order per token; each configured underlying requires fresh index and futures ticks for the aggregate feed to be marked live. A missing or old Angel One timestamp is discarded and blocks signals unless a fresh WebSocket tick replaces that quote. NSE indices must have a fresh `lastUpdateTime` (or provider timestamp) on every required index/VIX row, plus usable NIFTY breadth; partial or stale responses fail the indices source. NSE is queried for missing fields/outages and its unique market status, breadth, constituent and sector inputs. For V6, option-chain requests start at 09:16 IST; if Angel One reports Greeks unavailable, it retries every five minutes until 10:30, then logs the day's failure and stops retrying Angel. NSE remains available as the chain fallback, but the chain must carry a valid exchange timestamp no older than 180 seconds while the market is open. An Angel One chain also needs an independent fresh Greeks timestamp; quote timestamps do not substitute for it. Each call is isolated and reports provider/time/errors in `sources`.
2. **Evaluate** (`evaluate()`), per symbol:
   1. Prefer **Angel One** live ticks, then Angel REST quotes; fill individual missing fields from recent NSE fallback data. Futures VWAP is accepted only if it lies inside the day's range.
   2. Compute futures **OI change since app start** (needs 2 minutes of samples) and classify **buildup** using price change over the same window.
   3. Update the **volume tracker** and read the 5-minute volume spike.
   4. Detect the **candlestick pattern** on completed 5-minute candles.
   5. Build **support/resistance** (`levels.js`) and the **heatmap** metrics.
   6. **Score** the factors (`signal.js`).
   7. Apply gates: **data-health** (while the market is open, NO TRADE unless the chain has a fresh exchange timestamp, Angel One REST index/futures/VIX quotes have fresh exchange timestamps, and the required inputs are recent), **selected-option IV/Greeks** (missing IV means NO TRADE; delta is never assumed), **Skip today**, and an **expiry warning** (expiry within 1.5 days).
   8. Build the output: option to buy, futures fair value (spot + 7% carry, display only), volume panel, chain panel.
   9. Run **heads-up** detection (09:15-15:30) and record its outcomes.
   10. Update **paper trades** every cycle (stops, targets, break-even, 15:15 square-off) after marking the open option's premium.
   11. If a signal is **confirmed** (held for 2 checks, about 30 s, plus 5-minute cooldown) and the session allows signals, create the **alert**: save it, send it to Telegram, open a paper trade with a full context snapshot.
3. **Broadcast** the full state to every browser (`onUpdate`), and the snapshot logger records it.
4. With live ticks, a separate 1-second loop re-runs step 2 from in-memory quotes (no network call).

**Session rules** (`session.js`, IST, Mon-Fri; holidays are handled by NSE's market-status flag):

| Time | Phase | Signals |
|---|---|---|
| before 09:00 / after 15:30 / weekend | closed | no |
| 09:00-09:15 | pre-open | no |
| 09:15-09:30 | opening range forming | no |
| **09:30-15:15** | **normal** | **yes** |
| 15:15-15:30 | closing | no new entries; open paper trades are squared off |

## 7. The signal engine

> **Paper-trade rule set v6 `v6-pullback-wide-stop` (from 7-Dec-2026, with the owner's consent).** The signal scores below are unchanged (still the frozen v5 scorer). Only how a paper trade enters and where its stop sits changed ([tracker.js](server/src/fno/tracker.js), `V6`):
> - a BUY/SELL signal is a **setup**, not a trade. The paper trade enters only if the index pulls back **30% of the signal's stop distance** against the signal within **30 minutes** (example: SELL at 25000, stop 25060 -> enter at 25018 or higher). Otherwise the setup is skipped: no pullback in 30 min, the wide stop hit first, the session end, or an opposite signal.
> - stop = **1.5x** the signal's stop distance, measured from the signal price (example: 25090); target = the signal's target. R is measured from the actual entry to that stop.
> - the option premium is the offer at the moment of the pullback entry (the signal-time premium is kept as `signalEntry`).
> - an opposite signal still closes an open trade ("reversed") at once.
> - records: trades in `outcomes.jsonl` with `rules: "v6-pullback-wide-stop"` and a `setup` field; waiting setups in `pending-setups.json` (survive a restart); skipped setups in `skipped-setups.jsonl`. When Supabase is configured, the live Track Record restores up to 2,000 each of paper and shadow outcomes plus today's skipped setups at startup, and fills missing local history from those records. New closed trades and skips continue to be saved locally and to Supabase. v5 trades stay in `outcomes.jsonl` under `v5-ce-pe-trend-gate` and are not counted in the v6 Track record (`npm run review -- --rules v5-ce-pe-trend-gate` shows them).
> - **no v6 entry after 14:45**: a setup still waiting at 14:45 is skipped ("no entry after 14:45"), so a trade always has at least 30 minutes before the 15:15 square-off.
> - **v5 shadow (records only)**: every v6 signal is also traded the v5 way (enter at the signal, signal stop) in `shadow-open.json` / `shadow-outcomes.jsonl`, never in `outcomes.jsonl`. The Track record and `npm run review` show "v5 vs v6 on the same signals" in v5 R (the signal's stop distance, so both are in the same money units), and what v5 made on the signals v6 skipped.
> - **lot size by rupee risk** (box): enter your maximum loss per trade (saved in the browser, default Rs 2,000). The box shows the loss per lot at the v6 stop (about |delta| x index points from the entry to the stop x lot size, rough) and the most lots that keep within it.
> - **limit-order line**: when a v6 setup is created, the Telegram message, recent BUY/SELL signals and the box say exactly what to place, e.g. "Place a buy limit for NIFTY 25000 PE (15-Dec-2026) at about Rs 91 when the index reaches 25018 or higher (until 10:33). Stop: index 25090. Target: index 24880." The premium is an estimate (signal-time premium + delta x the index points to the entry level); check the live option price. The Telegram message says "do NOT buy at this price" and leaves out the signal-price stop.
> - the "What to do now" box is `box-v2`: it shows the v6 stop, a 0.6% stop limit (0.4% x 1.5) and, while a setup waits, "WAIT for the v6 entry: BUY PE at <price> or higher" instead of BUY NOW.
> - why: 7 v5 trades (3-7 Dec) lost -4.17R; 2 of them came from the OI-in-lots bug (already fixed). The other 5 entered near the day's high/low with 42-64 pt stops and lost -2.17R; replayed on the minute snapshots with this rule they made +2.22R. Five trades are a small sample: run v6 on paper for about 2 weeks before using real money.

File: [score100.js](server/src/fno/score100.js): `calculateCEScore`, `calculatePEScore` and `calculateSignal(data)` are the pure functions, and `scoreIntradayV2` feeds them from the app's live state (rule set **`v5-ce-pe-trend-gate`**). **Buyer-only, intraday.** The scoring is **FROZEN until 28-Dec-2026**: do not change a weight, a threshold or a veto. After 30 days, look at which factor was wrong most often and change **one** weight by 5 points, no more.

**CE and PE have separate logic and two separate scores, each 0 to 100** (the market is not symmetric: it rises slowly and falls fast, CE buyers lose to theta and fake breakouts, PE buyers lose to sudden bounces). The CE score looks only for bullish reasons and the PE score only for bearish ones. In the app, signal **BUY = buy a call (CE)** and **SELL = buy a put (PE)**.

The old 11-factor scorer (`scoreIntraday` in [signal.js](server/src/fno/signal.js), +/-18) is kept untouched only for the backtest tool and its tests; the live app no longer uses it.

### 7.0 Live data only (no mock, no stale data)

While NSE is open, the frozen rules score **only when every input is live or fresh**; otherwise the card says NO TRADE and lists what is missing or stale:

| Input | Required source |
|---|---|
| Index price, day high/low/open/previous close | **Fresh Angel One tick**, then Angel One REST quote with a present, current exchange timestamp; NSE fills absent fields |
| Futures price, volume, VWAP, OI | **Fresh Angel One tick**, then Angel One REST quote with a present, current exchange timestamp; NSE fills absent fields |
| India VIX | **Angel One tick/REST quote**, with a present, current exchange timestamp for REST; NSE fills absent fields |
| Yesterday's high and low (trend filter) | Angel One daily candles; no signal if unavailable |
| Advance / decline | NSE `allIndices`; Angel One does not provide breadth through the API used here |
| Option chain (PCR, option OI change, OI walls) | **Angel One first**, then NSE when Angel data/API is unavailable or fields are missing; while open, require a present exchange timestamp no older than 180 seconds |
| Selected option IV/Greeks | Required for a BUY/SELL signal; missing IV vetoes the signal, and delta is not replaced with an assumed 0.5 |
| Market status, constituents, sector membership | NSE-only; Angel One has no equivalent endpoint used in this app |

Angel One is the default for every field it provides; NSE is not used to overwrite a valid Angel One value. When a provider has no usable value, its backup is attempted. A missing or stale Angel One REST timestamp still blocks a signal unless a fresh WebSocket tick replaces that quote, even if NSE can fill the display. If neither source can supply another required field, the card says NO TRADE. A factor with no value yet (for example futures OI change in the first 2 minutes, volume in the first 20 minutes) also gives NO TRADE: a score is never built from fewer than 8 factors. No mock or sample data exists anywhere in the app.

**Required inputs (no silent skips):** besides the 8 factors, the trend inputs, the previous close (gap check), India VIX, the futures price and the time of day must be present. A missing value, or a zero or negative price, level or open interest (a bad tick), gives NO TRADE with the reason. Nothing is guessed and no veto is skipped.

### 7.1 The 8 factors and their separate weights

| Factor (key) | CE weight | PE weight | CE rule (bullish only) | PE rule (bearish only) |
|---|---|---|---|---|
| Futures volume (`volume`) | **25** | **25** | Last 5 min volume / normal: **>= 1.5x = 25, 1.0x = 15, 0.8x = 5, below 0.8x = 0** (below 0.6x is a veto) | same |
| Price vs VWAP (`vwap`) | **25** | **15** | **The futures price is compared with the futures VWAP** (never the index: futures trade about 0.3-0.4% above the index, which would look like a permanent bearish bias). Above VWAP: **> +0.45% = 0 (too far, wait for a pullback), > +0.30% = 25, > +0.10% = 18, within +/-0.10% = 8, below -0.10% = 0 (no CE)** | Below VWAP: **< -0.45% = 0 (too far, wait for a bounce), < -0.30% = 15, < -0.10% = 12, within +/-0.10% = 5, above +0.10% = 0 (no PE)** |
| Support / resistance (`walls`) | **10** | **20** | **Within 15 points below resistance = 0 (at resistance, no CE); otherwise 10 (room, or breakout above it); price below support = 0** | **Within 15 points above support = 0 (at support, it will bounce, no PE); otherwise 20 (room, or breakdown below it); price above resistance = 0.** The most important factor for PE |
| Futures OI change (`buildup`) | **15** | **12** | Price up > 0.05% and OI up > 0.5% = 15 (fresh buying); price up and OI down > 0.5% = 7 (short covering) | Price down > 0.05% and OI up > 0.5% = 12 (fresh selling); price down and OI down = 6 (long unwinding) |
| Option OI change (`oiChg`) | **10** | **12** | Call OI down > 1% **and** put OI up > 1% = 10 | Call OI up > 1% **and** put OI down > 1% = 12 |
| Advance / decline (`breadth`) | **8** | **8** | Advancers / decliners **> 1.5 = 8, 1.0-1.5 = 4**, below 1.0 = 0 | Ratio **< 0.6 = 8, 0.6-1.0 = 4**, above 1.0 = 0 |
| PCR (`pcr`) | **2** | **3** | PCR > 1.2 = 2 | PCR < 0.8 = 3 |
| Day range position (`range`) | **5** | **5** | 5, but **0 in the top 15% of the day's range** (tired, do not buy at the top) | 5, but **0 in the bottom 15%** (do not buy at the bottom) |
| **Total** | **100** | **100** | | |

Support/resistance are index levels in points (the futures VWAP used as a level is converted to index terms by removing the basis) (chart swing points, day high/low, option-OI walls). A side with no level counts as having room.

Not scored: candle patterns, the heatmap weight, the option-volume PCR. Candles are an additional suppression-only filter after the frozen signal: they can confirm a frozen BUY, or suppress it for a conflicting pattern at existing support/resistance or a Doji/Spinning Top, but never create a BUY. A frozen NO TRADE always stays NO TRADE. The heatmap "narrow rally" and VIX-rising warnings are still shown as information.

### 7.2 Vetoes (checked first; the score does not matter)

1. **Thin volume:** volume ratio under 0.6x.
2. **Time filter:** signals only **09:30 to 15:00** IST (paper trades are still squared off at 15:15).
3. **Big gap:** the day opened more than **0.8%** away from yesterday's close (either direction).
4. **High VIX:** India VIX above 20.
5. **No volume reading yet** (about 20 minutes of data after the open) and the live-data rules of 7.0.

There is **no day-of-week or expiry-day rule of any kind** (no veto, no warning): you can trade any weekday and any time inside 09:30-15:00 when the parameters are satisfied.

All factors are still listed on the card so you can see which one is helping or killing the trade, and the veto reason is the first warning.

### 7.3 Volume baseline ([volume.js](server/src/fno/volume.js))

Futures volume is cumulative, so the last 5 minutes is the difference of two samples. It is compared with **the usual volume at the same time of day**: the average 5-minute volume at that minute over up to the last 20 trading days, built from the app's own minute snapshots ([volumeProfile.js](server/src/fno/volumeProfile.js); rebuilt once a day, today never included, only same-source sample pairs about 5 minutes apart). This is the baseline of your spec. A time of day needs **at least 5 days** of history; until then the reading falls back to **today's own average**, which includes the busy opening and makes quiet midday periods look thin (on 26-Nov it put 64% of the minutes under the 0.6x veto). The card says which baseline was used ("vs usual at this time (14-day avg)" or "vs today's average"), and every trade records it. With history there is no 20-minute warm-up; the fallback still needs it. The thresholds are exactly yours.

The **index-equivalent VWAP** (futures VWAP minus the basis) is shown on the card for comparison with index charts. It is display only: the VWAP factor and the trend filter use the futures price against the futures VWAP.

**"What to do now" box** ([nextAction.js](server/src/fno/nextAction.js), display only, never changes a signal or a paper trade): directly under the signal, one instruction that combines the signal (BUY = CE, SELL = PE: the direction) with the pullback/reversal verdict (the timing):
- NO TRADE -> **STAY OUT**; outside 09:30-15:00 (or market closed) -> **NO NEW TRADE: outside signal hours**.
- verdict "turned" or "no pullback and not stretched" -> **BUY CE/PE NOW**, with the stop at the dip low / bounce high (index).
- healthy pullback not yet turned -> **WAIT, then BUY when a 5-minute candle closes above/below <price>** (the last candle's high for CE, low for PE).
- extended or mixed -> **WAIT**; real reversal -> **DO NOT BUY** (and not the other side either, until its own signal).
- futures on the wrong side of VWAP turn a BUY NOW into WAIT.
- a BUY<->SELL switch within the last 10 minutes adds a "choppy market" caution. The last signal and switch are saved in `server/data/signal-flips.json`, so a restart keeps them.
- distance line: while waiting, "needs X more pts up/down to reach <trigger>"; on BUY NOW, "the stop is X pts away" (or "already past the stop level: do not enter").
- when the box changes to BUY NOW: a Telegram message (if the bot is set up) and a three-note browser chime (rising = CE, falling = PE; the two-note sound stays for signals). At most once per symbol and side every 5 minutes.
- one stop: the box shows the card's stop (the paper-trade stop); the dip low / bounce high is mentioned only when it is a tighter option.
- stop-size check: a BUY NOW whose stop is more than 0.4% from the price becomes "WAIT: stop too far" (a far stop = late entry).
- 14:45 cut-off: no new entry after 14:45 ("NO NEW ENTRY: after 14:45"), 30 minutes before the 15:15 square-off.
- open trades in the box: the open paper trade ("Paper trade: PE from 25140 at 13:05, stop ..., now +35 pts") and your own trade stay visible even when the signal changes.
- "I took it" / "I exited" buttons (POST /api/my-trade, this computer only): log your real entry and exit at the index price of the click. Saved in `server/data/my-trades-open.json` (open) and `my-trades.jsonl` (closed; a trade not exited by the next day is closed without a result). While your trade is open the box advises: past your stop -> exit; past 15:15 -> square off; opposite signal -> consider exiting; reversal signs -> exit or tighten; otherwise hold. `npm run review` compares your trades with the paper trades of the same signals.- **frozen as `box-v1`** for the 30-day test (`BOX_VERSION` in nextAction.js): any change to what the box says must change the version; every trade and "I took it" record stores it, and `npm run review` reports each version separately.
- records (never change the trade): each paper trade stores `box = { version, atSignal, buyNowAt, buyNowPrice, minutesAfter }`: what the box said at the signal and the first time it said BUY NOW for that side. `npm run review` compares entering at the signal with waiting for BUY NOW (same exit, approximate) and shows what the trades the box never confirmed made.
**Pullback or reversal? panel** ([moveCheck.js](server/src/fno/moveCheck.js), display only, never changes a signal): for the leading side (CE = move up, PE = move down) the card shows
- an **entry check**: EXTENDED when futures are more than 0.35% past VWAP in the move's direction or price ran more than 100 points in the last 30 minutes ("wait for a pullback instead of chasing");
- a **checklist** with ✓ (pullback sign) / ✗ (reversal sign) / ≈ (on VWAP) / · (a reading, but no sign either way: flat price, normal volume, a 50/50 breadth tie, a pattern off a level, no turn yet) / – (no data). Every reading uses the words of its side: rise/dip for CE, fall/bounce for PE. Price vs VWAP always states the true position (above/below, signed %): ✓ on the correct side, ≈ within 0.1% on the wrong side, ✗ further; if the leading side disagrees with price, a ⚠ line says so; volume on the dip (light = ✓, 1.4x or more against the move = ✗), futures OI over the last ~5 minutes (counter-move with OI rising = fresh positions against you ✗), advance/decline, a candle pattern **at** VWAP or support/resistance (within 0.15%; a pattern elsewhere does not count), and whether the last 5-minute candle closed back beyond the previous one (turn confirmed);
- a **verdict**: real reversal (3 or more ✗), extended and still running, healthy pullback that has turned (4+ ✓ and the turn confirmed: the better entry), healthy pullback not turned yet, or mixed.

### 7.4 Trend filter and when a signal is produced

The trend decides who gets it easy (`getTrend` in score100.js):

| Market trend | CE threshold | PE threshold | Why |
|---|---|---|---|
| **Strong uptrend** | **55** (easier) | **70** (harder) | do not fight an uptrend: PE must be very strong |
| **Strong downtrend** | **70** (harder) | **55** (easier) | do not fight a downtrend: CE must be very strong |
| **Sideways** | **60** | **60** | both equal, a clear winner is needed |

- **Strong uptrend:** price above VWAP **and** above yesterday's high **and** above today's open; **or** more than 0.40% above VWAP and above the open.
- **Strong downtrend:** price below VWAP **and** below yesterday's low **and** not above today's open; **or** more than 0.40% below VWAP and not above the open.
- Anything else is sideways. If yesterday's high/low or today's open is missing, the answer is NO TRADE (the trend is never guessed).

```
live-data check and vetoes (7.0, 7.2)                                      -> NO TRADE
CE >= its threshold AND CE > PE + 10 AND direction gate, reward:risk >= 1.5 -> BUY  (buy CE)
PE >= its threshold AND PE > CE + 10 AND direction gate, reward:risk >= 1.5 -> SELL (buy PE)
otherwise                                                                  -> NO TRADE   (e.g. CE 62 vs PE 58 is "market confused")
```

**Direction gate (added so a flat market cannot signal):** volume, support/resistance, PCR and day range can give a side points with no real direction behind them. In a test, price exactly at VWAP, no price move and no OI change, with volume 1.6x, gave PE 62 and a BUY PE (volume 25 + "room to fall" 20 + range 5 + PCR 3 + a little breadth). So a side may only win when the four factors that carry direction (VWAP, futures OI, option OI, advance/decline) give it **at least half of their combined weight: CE 29 of 58, PE 24 of 47**. In that flat case PE had 9 directional points, so the answer is NO TRADE, and the card says "PE 62 reached 60, but it has no real direction". The card shows each side's directional points next to its score ("direction 9/24"). The gate changes no weight and no threshold: it only blocks signals that are not backed by direction. A test sweeps volume, PCR, breadth and price near VWAP and confirms no directionless input can signal.

Example: in a strong uptrend PE 62 / CE 40 would be BUY PE in a sideways market, but is NO TRADE here because PE needs 70 (no buying puts into a strong uptrend). CE 58 / PE 35 is BUY CE in a strong uptrend (55 needed) but NO TRADE sideways (60 needed). A side that reaches its threshold but is not more than 10 ahead of the other side is NO TRADE. If the winner's reward:risk is below 1.5 the card says "held back". Reward:risk in the app comes from the index stop and target of section 8. There is no minimum number of agreeing factors, no confirmation rule and no VIX score bonus: the weights, the trend thresholds, the 10-point lead and the vetoes replace them.

The card shows the trend, **both scores** (CE and PE bars, each with a mark at its own threshold) and a table with each factor's CE and PE points. Alerts and paper trades store the winning side's factors (CE points positive, PE points negative), the trend, both scores, the thresholds and yesterday's high/low in their context, and are tagged `rules: "v5-ce-pe-trend-gate"`. The **Track record counts only these trades**, so the 30-day test is not mixed with older rules (older trades stay in `outcomes.jsonl`; `npm run review -- --all-rules` includes them). Snapshots record the trend, `ceScore`, `peScore` and both thresholds.

**Note on volume:** in the rule set as written, volume gives the same points to CE and PE whatever the price direction (the direction comes from the other factors: VWAP, futures OI, breadth). So heavy volume on a falling market still adds 25 to the CE score, which the other CE factors then have to overcome.

### 7.5 Alert confirmation ([AlertTracker](server/src/fno/signal.js))

A new signal must hold for **2 consecutive checks** (one check per poll, about 30 s) and respect a **5-minute cooldown** per symbol before an alert fires. The first reading only sets a baseline. Outside the signal window (09:30-15:00) nothing counts as held.

### 7.6 Support and resistance ([levels.js](server/src/fno/levels.js))

Evidence: swing highs/lows of today's completed 5-minute candles (a high/low beating 2 candles each side), day high, day low, day open, previous close, futures VWAP, plus the biggest call-OI and put-OI strikes. Prices within 0.1% merge into one zone; **strength** = pieces of evidence in the zone (1 weak, 2 medium, 3+ strong). A zone must be 0.03%-1.5% from price and contain at least one chart (non-OI) item. The nearest zone above is resistance, below is support; up to 3 per side are returned. If the chart has none on a side, a close OI wall is used and labelled "OI only". Only today's session is used (no previous-day swings), so early in the day there are few swing points.

## 8. Trade levels (stops, targets) and options

`tradeLevels` (exported from `signal.js`, `LEVEL_RULES`):

- Levels closer than **0.15%** of price are noise and are ignored for both stop and target.
- The **stop** prefers a level confirmed by 2 or more pieces of evidence and is never more than **1%** away; with none, the stop sits **0.5%** away.
- If no level lies toward the target, the target is **projected at 1.5x the risk** and labelled "projected".
- Reward:risk is reported; below 1 gives a warning.

**Option to buy** (`pickOption` in [analytics.js](server/src/fno/analytics.js)): BUY signal = **ATM call (CE)**, SELL signal = **ATM put (PE)**, nearest expiry.

- Entry premium = the **ask** (last price if no ask); exit = the **bid**.
- Premium stop/target are estimated from index stop/target with **Black-Scholes delta** (chain IV, 7% rate); theta and gamma are ignored, so they are rough.
- Angel One FULL quotes supply the chain's bid/ask depth; the seven strikes nearest spot (calls and puts, max 120 tokens) also stream in snap-quote mode for fresher prices. Without depth, the last traded price is used.
- Lot size is in `UNDERLYINGS` in `service.js` (65 for NIFTY; update when NSE revises it). The signal card has a lot sizer (risk in Rs to number of lots).

## 9. Paper trading and track record

[tracker.js](server/src/fno/tracker.js): **every BUY/SELL alert becomes a paper trade**, followed until stop, target, an opposite signal (reversal), or 15:15.

- **1R** = the distance from entry to the original stop. All results are in R.
- **Break-even stop:** once a trade is up 1R, the stop moves to the entry price (`BREAKEVEN_R`).
- Stored per trade: score, every factor's points, full entry `context` (VIX, data source, minutes after open, futures/VWAP/OI, volume ratio, pattern, chain readings, supports/resistances, heatmap, warnings), original stop and target, **mfeR / maeR** (best/worst excursion in R), and the option bought with its entry/exit premium.
- Statistics (`stats`): trades, hit rate, average win/loss R, expectancy R, total R, profit factor, exits by reason.
- **Which factors help?** (`factorStats`): per factor, trades it backed vs all other trades (hit rate, average R, edge). Verdict Helps / Hurts / No clear edge appears only with >= 10 trades on each side.
- **Option buying** (`optionStats`): hit rate, average win/loss %, expectancy %, P&L per lot, on the premium paid (-100% is the maximum loss).
- Stops and targets are checked on each update (15 s with REST/fallback data, 1 s with live ticks), so real fills can be slightly worse.
- **Persistence:** closed trades in `outcomes.jsonl` (append-only), open ones in `open-trades.json`. A trade from a previous day is closed as "stale". `dropRepeats` hides duplicates written by extra servers (same kind/side/reason and open and close within 2 minutes).
- **Do not trust the signals until >= about 30 closed trades with positive expectancy.** After 30 trades run `npm run review` to see why the losers lost.

## 10. Heads-up early warnings

[headsup.js](server/src/fno/headsup.js): separate from BUY/SELL, amber **HEADS-UP** tag, no sound, no Telegram. They run 09:15-15:30 and flag conditions that often precede a move; they do not predict one.

| Type | Trigger | Cooldown |
|---|---|---|
| Fast move | Price moved >= `FNO_BIG_MOVE_PCT` (0.2%) in 2 min | 3 min |
| Volume / OI surge | Futures volume >= 2x normal or futures OI +/-0.4% in ~5 min while price is quiet; adds a weak lean (long/short buildup, covering, unwinding) | 5 min |
| Range squeeze | Last 4 five-minute candles are <= 60% of the day's earlier range (needs 10 candles) | 15 min |
| Squeeze breakout | A completed 5-minute candle closes outside the squeeze box; notes volume support | 15 min |
| Key level test | Price within 0.1% of support, resistance, day high or day low | 15 min |

**Accuracy check** (`HeadsUpTracker`): each alert is checked against price over the next 5 minutes ("followed" = moved >= 0.2%; for fast-move and breakout in the same direction). A **random-window baseline** (one probe a minute) shows what chance alone gives. Results go to `headsup-outcomes.jsonl`. Keep only types that clearly beat the baseline after about 30 alerts each. The surge thresholds are starting guesses.

## 11. Heatmap

[heatmap.js](server/src/fno/heatmap.js): the 50 NIFTY constituents, tile size = free-float weight, colour = % change (saturates at +/-3%). Sectors are read live from NSE's 17 sector indices (Banks, Financial services, IT, Oil & gas, Power & energy, Auto, FMCG, Healthcare, Metals, Cement, Consumer durables, Defence, Realty, Media, Chemicals, Infrastructure, Consumption); the first index containing a stock decides its sector, otherwise "Other". No hand-written stock list. Tooltips show price, % change, weight and traded volume. Feeds the `heat` factor and the snapshot logger.

## 12. Angel One live feed

[angel.js](server/src/fno/angel.js) (login, tokens, stream), [totp.js](server/src/fno/totp.js) (RFC 6238 code generator).

- **Login:** REST `loginByPassword` with client code, PIN and a fresh TOTP (from the secret) each time. A rejected login is "fatal" (account protection); after **3 failed attempts the feed stops** so the account is not locked.
- **Instruments:** the ~40 MB scrip master is downloaded once a day; only needed tokens (index, current futures, VIX, nearest-expiry option tokens) are cached in `angel-instruments.json`.
- **Stream:** WebSocket `wss://smartapisocket.angelone.in/smart-stream`. Index and VIX in quote mode, futures and options in snap-quote mode. Binary little-endian packets, prices in paise: LTP, average traded price (VWAP), volume, OHLC, previous close, OI, and 10 depth entries (20 bytes from offset 147) for best bid/ask.
- **Resilience:** ping every 10 s; reconnect if silent for 20 s; exponential back-off (auth failures wait 31 s); options re-subscribed after reconnect. Status pill: live / connected / connecting / logging in / reconnecting / login failed / off.
- **Credentials:** read once at server start from `.env` ([loadEnv.js](server/src/loadEnv.js)) or Windows variables; there is no login page and no login endpoint. They stay in memory only, are never logged, never sent to the browser, and go only to Angel One. A 6-digit code is not supported (the TOTP secret is needed so the app can reconnect by itself).
- **Toolbar indicators** ([FeedStatus.jsx](client/src/components/FeedStatus.jsx)): *Angel One* pill = connected (ticks arriving) / connected, no ticks (>5 s, normal when the market is closed) / connecting / reconnecting / login failed / not connected; *Data* pill = ANGEL LIVE / Angel One REST / Angel + NSE backup / NSE backup / STALE (> 120 s, no signal) / market closed / none. The server sends `liveTickAt` (time of the last tick) for this.
- **Limits:** Angel One historical API answers 403 "exceeding access rate" if called too fast; index candles have no volume; per-option history is not available.

## 13. Telegram alerts

[telegram.js](server/src/telegram.js): only **BUY/SELL** are sent (never heads-up). Message: side and price, index stop/target, option to buy with estimated premium stop/target, top two reasons, and an exit reminder.

1. Create a bot with **@BotFather** (`/newbot`), copy the token into the Windows user variable `TELEGRAM_BOT_TOKEN`.
2. Restart the terminal and `npm run dev`; open your bot and send `/start` (the chat id is discovered and cached in `server/data/telegram-chat.json`, or set `TELEGRAM_CHAT_ID`).
3. `npm run telegram:test` sends a test message. Errors never contain the token. The app must be running for alerts to be sent. *(Not yet verified with a real token.)*

## 14. HTTP API and WebSocket

| Endpoint | Method | Purpose |
|---|---|---|
| `/ws` | WebSocket | Full F&O state on every update; `{type:'hb'}` heartbeat every 2 s; dead-connection ping every 15 s |
| `/api/health` | GET | `{ok:true}` |
| `/api/fno` | GET | Current full state (same payload as the WebSocket) |
| `/api/live/status` | GET | Angel One connection status (no credentials) |
| `/api/skip-today` | POST `{skip:true/false}` | Stop BUY/SELL until tomorrow (saved in `skip-day.json`) |
| anything else | GET | Static React build from `client/dist` (fallback to `index.html`) |

POST endpoints are accepted **only from the same computer** (loopback address) and **only from this app's own page** (origin check), with JSON content type and a 4 KB body limit.

**State payload** (`type:'fno'`): `ts`, `market`, `session`, `vix`, `symbols{NIFTY:{spot, change, changePct, signal, score, maxScore, confidence, factors[], warnings[], levels{entry,stop,target,rr,projected}, option{type,strike,expiry,entry,stop,target,delta,lot,live,realQuote}, breadth, futures, chain{pcr,maxPain,support,resistance,levelsAbove/Below,oiSupport,oiResistance,topCalls,topPuts,atmIv,volPcr,...}, volume{day,recent,normal,ratio}, buildup, pattern, dataSource, liveAgeMs, actionable}}`, `heatmap`, `alerts`, `signals` (latest 100 BUY/SELL, loaded from Supabase when configured), `phoneAlerts`, `skipToday`, `live`, `headsUp`, `track{stats, factors, options, open, recent}`, `sources`.

## 15. The user interface

Tabs: **F&O Signals** and **Heatmap**. Light/blue theme (Plus Jakarta Sans, hero banner, pill tabs).

**F&O Signals tab (top to bottom):** toolbar (session pill, market status, **Angel One connected/not connected pill, Data source/fallback/stale pill**, VIX, **Skip today**, Telegram status, last update, Sound toggle) -> banners (market closed, login failed, provider/fallback issues) -> **Recent BUY / SELL signals** (up to 100, loaded from Supabase) -> **signal card** (signal, score meter, entry/stop/target/R:R, option line with blue premium price and lot sizer, warnings, the 11 factors with points and details, support & resistance table, volume panel, key numbers) -> **Track record** (stats, option buying, Which factors help?, open and closed trades). (The Heads-up accuracy card and the Recent alerts table were removed from the page; heads-up results are still logged in headsup-outcomes.jsonl. Heads-up warnings are still logged in alerts.jsonl.)

**Behaviour:** the store notifies React at most once per 200 ms; the browser reconnects with exponential back-off (max 8 s); status shows "stale" if nothing arrives for 5 s; numbers are cleared when the connection is lost. Sound plays only for new BUY/SELL (the first message after page load never replays history).

## 16. Files the app writes

All in `server/data/` (created automatically). Treat as the project's record; back them up.

| File | Content |
|---|---|
| `alerts.jsonl` | Heads-up alerts; BUY/SELL signals are in Supabase when configured, with this file as the outage fallback |
| `outcomes.jsonl` | Closed paper trades with full entry context (append-only, never pruned) |
| `open-trades.json` | Currently open paper trades |
| `headsup-outcomes.jsonl`, `headsup-baseline.json` | Heads-up results and random baseline |
| `skip-day.json` | "Skip today" state |
| `oi-baseline.json` | Today's futures OI baseline. Preferably **since the open**: yesterday's closing OI of the same contract (from `oi-close.json`), with the price change measured from today's open. Otherwise the first reading of today. It survives a restart and today's is never overwritten |
| `oi-close.json` | The last futures OI recorded at 15:25 or later each day, with its contract expiry: tomorrow's "since the open" baseline (OI does not change overnight) |
| `volume-samples.json` | The last 30 minutes of futures volume samples, saved at most every 30 s and reloaded at start if from today, so the 5-minute volume reading resumes at once. The exchange's day volume itself needs no saving. Each sample is tagged with its source (Angel One `live` or `nse`); a reading only compares samples from the same source, because NSE's volume lags Angel One's by tens of thousands of contracts |
| `snapshots/YYYY-MM-DD.jsonl` | One compact market snapshot per minute while NSE is open (option-chain metrics, breadth, heatmap, futures, VIX, volume, signal and factors; also the day open/high/low/previous close, yesterday high/low, session time, data ages, per-side CE/PE points, direction-gate totals, veto, warnings, stop/target, option, the pullback checks and verdict, the "What to do now" box (with version) any failing data source, the Angel One feed message and Telegram error, the ATM CE and PE quotes (price, bid/ask, IV, OI, volume) and your own trades (open with running points, closed with entry/exit/points)), so a day can be replayed exactly and a wrong signal traced to its cause. Read-only logging, errors ignored |
| `angel-instruments.json` | Angel One token cache (reference data) |
| `telegram-chat.json` | Discovered Telegram chat id |
| `backtest-trades*.json` | Output of the backtest tool |
| `*.backup.jsonl` | Backups taken when old duplicate records were cleaned |
| `.lock` | PID of the running server (single writer) |

**Single-writer lock** ([dataLock.js](server/src/dataLock.js)): a second server pointed at the same data folder exits with a message (two copies would record every trade twice). A lock left by a crashed process is taken over; the server waits up to 5 s at start so `node --watch` restarts work.

## 17. Command-line tools

| Command | What it does |
|---|---|
| `npm run review` (`-- --all` for every trade, `-- --all-rules` to include older rule sets) | Lists losing paper trades with all stored factors, trend, CE/PE scores and thresholds, VIX, volume, pattern, warnings, best/worst excursion, then compares factor averages of winners and losers. **Late-entry check:** every trade also stores how far price had already run at entry ([extension.js](server/src/fno/extension.js): % past VWAP, points from the open, from the day low/high and in the last 30 minutes, range position, stop distance), and the review compares these for winners and losers. They are records only and never change a signal |
| `npm run backtest` (`-- --days 100`) | Downloads up to 100 days of Angel One 5-minute candles and replays the **chart-based** rules with the same stop/target/break-even/15:15 rules. A second run adds futures candles with real volume (VWAP rebuilt, volume spike through the live `VolumeTracker`). Needs the four `ANGEL_*` variables. Retries 403 rate-limit answers |
| `npm run telegram:test` | Sends a test Telegram message |

**Backtest limits:** option chain, futures OI, breadth and heatmap have no history, so those factors cannot be tested; costs, spread and slippage are excluded; results are index R, not option returns. A candle touching both stop and target counts as a stop; a break-even stop protects only from the next candle.

**Backtest results, 66 days (19-Aug to 25-Nov-2026):**

| Run | Trades | Hit rate | Expectancy | Profit factor |
|---|---|---|---|---|
| Chart-only rules | 142 | 45.1% | -0.02R | 0.96 |
| Volume + VWAP, live thresholds | 60 | 53.3% | +0.20R | 1.84 |
| Relaxed (score 3, 2 agree), confirmation on | 106 | 52.8% | +0.12R | 1.39 |
| Relaxed, confirmation off | 158 | 51.9% | +0.09R | 1.26 |
| Reverse of relaxed entries | 106 | 48.1% | -0.07R | 0.78 |

Encouraging, but 60 trades is a small sample (about +/-0.1R error) and the test is partial. **The live Track record is the only test of the complete signal.**

## 18. Tests

`npm test` runs the built-in Node test suite (no extra framework): Angel One quote/history normalization, NSE fallback selection, option-chain maths, futures VWAP, scoring and trade levels, candles, session phases, tracker/statistics, WebSocket/login/TOTP, snapshots, Telegram, the data lock, and backtest engine. Tests use local fakes and never call real APIs.

## 19. Running all day

`powershell -ExecutionPolicy Bypass -File scripts\install-autostart.ps1` builds the client if needed, registers a scheduled task **MarketAnalysisServer** (at logon and Monday-Friday 08:55, hidden window, never two copies) that runs the watchdog `scripts\run-server.ps1`. The watchdog starts `npm start` and restarts it whenever it stops (15 s after a normal run; 30 s, 60 s ... up to 5 min if it keeps dying within a minute), and never starts a second server while one answers on /api/health. Logs: `server\data\watchdog.log` and `server\data\server-output.log` (rotated at 5 MB) and sets "never sleep while plugged in". Open http://localhost:5000. A second copy exits because of the data lock. `scripts\uninstall-autostart.ps1` removes the task. The computer must stay awake with internet during market hours; Angel One login must be re-entered after each server restart (unless `ANGEL_*` variables are set).

## 20. Security and privacy

- Single-user, local app. Login and skip endpoints accept only loopback requests from the app's own origin.
- Angel One PIN and TOTP secret stay **in memory only**, are never logged or stored, and are sent only to Angel One. Telegram token is read from the environment and masked in errors.
- No secrets in source. Never paste tokens or PINs in chat; if one was exposed, rotate it.
- Do not expose port 5000 to the internet (no authentication). For phone access use the same Wi-Fi or a private network tool such as Tailscale.
- NSE endpoints are unofficial; use for personal analysis only and keep polling modest.

## 21. Limits and honest expectations

- **100% accuracy is impossible.** Markets are uncertain; the app aims for a measured, positive expectancy and shows it.
- NSE backup data is typically 15-30 s old (option prices up to about 1 minute); not suitable for scalping or automated orders. Angel One ticks remove most index/futures delay.
- Option premium stop/target are estimates (delta only). Spread, slippage, theta and charges are not in the R results.
- Futures OI buildup is measured since the server started, so start it before or early in the session. The volume factor needs about 20-25 minutes after the open.
- Support/resistance use today's session only.
- NSE could block or change its unofficial endpoints, and may block cloud IP addresses (so this is built to run on your own PC).
- Rules should be changed **only on evidence** (30+ clean paper trades). Tightening a rule blindly can remove the good trades too (a wall-blocking rule once would have blocked the winning 10:16 trade and was removed).

## 22. Troubleshooting

| Symptom | Cause and fix |
|---|---|
| "Another Market Analysis server is already using ..." | Another copy is running. Close extra `node.exe` in Task Manager. Old copies started with old code keep writing duplicates; close them all |
| Angel One pill says "not connected" or "login failed" | Check the four `ANGEL_*` lines in `.env` (no spaces or quotes), then restart the server. A server restart logs in again by itself |
| Angel One 403 / "exceeding access rate" | Too many logins or history calls; wait a minute. The backtest tool retries automatically |
| Angel One login failed | Check client code, PIN, TOTP secret (the text next to the QR code, not the 6-digit code); feed stops after 3 attempts to protect the account |
| "Data is missing or stale" / NO TRADE | Required data is stale/unavailable from Angel One and NSE fallback. Check source errors and both connections |
| Some fields are "-" | Neither Angel One nor NSE has supplied that field; market status, breadth, constituents and sector membership are NSE-only |
| All data "-" | Both providers are unavailable, proxy needed (`HTTPS_PROXY`), or the market is closed for a long time |
| No Telegram message | Missing `TELEGRAM_BOT_TOKEN`, no `/start` sent to the bot, or the app is not running; run `npm run telegram:test` |
| Port in use | Change `PORT` / `UI_PORT` (same values for server and `dev:client`) |
| Duplicate trades in `outcomes.jsonl` | Written by old extra servers on 23-Nov; the UI hides them, `npm run review` reads the raw file |

## 23. Rules for changing the code

- The live signal logic and its parameters (`RULES`, factor points, `LEVEL_RULES`, session times, alert confirmation) are **frozen** unless the evidence from the Track record (`npm run review`) supports a change. The current standing instruction is not to change them.
- Passive additions (snapshot logger, backtest tool, review tool, documentation) must only **read** state and never feed anything back into signals.
- Run `npm test` after any server change and `npm run build` after any client change.
- Remove temporary test or preview files before finishing.
