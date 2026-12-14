# Market Analysis

Real-time market analytics. A Node.js server uses Angel One SmartAPI as its primary market-data source and NSE as a backup for outages and fields Angel One does not provide, computes analytics, and pushes state to a React UI over WebSocket. **There is no mock, simulated or sample data.**

> The complete functional and technical reference (architecture, every file, scoring rules, APIs, data files, tools, troubleshooting) is in [PROJECT_DOCUMENTATION.md](PROJECT_DOCUMENTATION.md). This README holds the how-to notes.
## Telegram alerts (phone)

BUY/SELL alerts can be sent to your phone through a free Telegram bot (heads-up warnings are not sent). The message has the signal, price, index stop and target, the option to buy and its estimated premium stop and target.

1. In Telegram, search for **@BotFather**, send `/newbot`, follow the steps, and copy the token it gives you.
2. Set it as a Windows user environment variable (never paste it into code or chat): `TELEGRAM_BOT_TOKEN`. Restart the terminal and `npm run dev`.
3. Open your new bot in Telegram and send `/start`. The app finds your chat id by itself (or set `TELEGRAM_CHAT_ID`).
4. Run `npm run telegram:test` to get a test message.

The app must be running (computer awake, internet on) for alerts to be sent. Messages are sent only when an alert fires during market hours.

## Reviewing losing trades

Every paper trade is kept for good in `server/data/outcomes.jsonl` (append-only; nothing prunes it). New trades store a full entry snapshot: score, every factor with its detail text, stop and target, warnings, VIX, data source, minutes after the open, futures/VWAP/OI, volume ratio, candle pattern, option-chain readings, nearby supports and resistances, and heatmap, plus how far the trade went for and against you (`mfeR` / `maeR`) before it closed. `npm run review` lists the losing trades with all of that and compares the factors of winners and losers (`npm run review -- --all` lists every trade). It reads the raw file, so duplicates written by the extra servers on 23-Nov are included.

## Run

```
npm run install:all
npm run dev            # starts both: server on 5000, UI on 6173 (Ctrl+C stops both)
# or separately, in two terminals:
npm run dev:server     # http://localhost:5000
npm run dev:client     # http://localhost:6173
```

Production: `npm run build` then `npm start`, open http://localhost:5000.

## Data sources

Angel One SmartAPI supplies live index/futures/VIX ticks, REST quote snapshots, option Greeks and contract quotes, intraday/daily candles, and constituent-stock quotes. The server uses those values first and requests NSE data only to fill missing fields or when an Angel One request/feed is unavailable. Angel One REST index/futures/VIX quotes are used only when their exchange timestamp is present and within the freshness limit; otherwise their values are discarded and the signal is blocked if no fresh WebSocket tick replaces them. NSE requests establish and reuse a cookie session from `www.nseindia.in`; option-chain refreshes use NSE's current v3 API and are throttled to at most once per minute. REST quote health is checked every 30 seconds even while WebSocket ticks are fresh, and chart history is cached for 30 seconds. The yellow data-health banner remains visible whenever a source is failing or NSE is acting as a fallback. NSE remains the source for market status, advance/decline breadth, constituent membership/weights and sector membership because Angel One has no equivalent fields/endpoints in this app. If `HTTPS_PROXY` is set (corporate network), both providers use it. The old "Market" tab (a live quote table for all indices and NIFTY 50 stocks) was removed.

**No stale data:** Angel One WebSocket ticks are checked by exchange timestamp per index/futures token; delayed, out-of-order, missing, or expired ticks are excluded and the feed is marked stale until every configured underlying has fresh ticks. NSE indices must include fresh update timestamps and all required index, VIX, and breadth rows; partial or stale responses fail the source health check. If an NSE call keeps failing, the last value is kept for `STALE_MS` (default 120 s while the market is open) and then dropped, so the screen shows "–" / "No data yet" instead of an old price. A signal also requires an exchange timestamp on the option chain (no older than 180 seconds), an independently fresh Angel One Greeks timestamp when that provider supplies the chain, and a usable IV for its selected option; missing timestamps or IV/Greeks mean NO TRADE, never an assumed delta. The browser clears its numbers the moment it loses its connection to the server. The only things stored on disk are the app's own results (alerts, paper trades, heads-up outcomes in `server/data/`), never market prices.

## Live ticks (Angel One SmartAPI, free for Angel One customers)

With an Angel One account the app streams live ticks (about 1 s old) for NIFTY, its near-month futures and India VIX, and requests Angel One REST snapshots/candles/constituent-stock quotes when needed. Live futures ticks provide traded volume, VWAP (average traded price) and OI. NSE is called only as backup for missing Angel One fields/outages and for breadth, constituent membership/weights, sector membership and market status, which SmartAPI does not provide here. If Angel One disconnects, available NSE inputs continue to populate the app; the UI identifies backup usage.

**Setup (the server environment; there is no login page)**
1. Create a SmartAPI app at https://smartapi.angelone.in (log in, "My Apps", create app) and copy its **API key**.
2. Enable TOTP on your Angel One account (https://smartapi.angelone.in/enable-totp) and copy the **secret text** shown next to the QR code (not the 6-digit code).
3. Configure `ANGEL_API_KEY`, `ANGEL_CLIENT_CODE`, `ANGEL_PIN` and `ANGEL_TOTP_SECRET`. Locally, put them in the project `.env`; on Render, add them as service environment variables. `ANGEL_TOTP_SECRET` is the secret text next to the authenticator QR code, not a changing 6-digit code. Restart/redeploy after changing these values.

**Supabase history (optional):** Run [server/supabase/schema.sql](server/supabase/schema.sql) in the Supabase SQL editor, then set `SUPABASE_URL` and either `SUPABASE_SERVICE_KEY` or `SUPABASE_SERVICE_ROLE_KEY` in the server's `.env`. If both keys are set, `SUPABASE_SERVICE_KEY` takes precedence. The selected variable name and structured Supabase errors are logged; key values are never logged or sent to the browser. Signals, paper/shadow outcomes, skipped setups, active paper trades/setups, and market snapshots are retained in Supabase; the server also keeps its local audit files. Local paper-trade updates use a recoverable write-ahead journal and atomic JSON-file replacement. `npm run review` reads the last 30 days from Supabase and merges local records without duplicate counting, falling back to local history when the cloud is unavailable. Review tables are pruned to the last 90 days during server writes and reviews; active paper-trade state is not pruned. Apply the schema manually; the Supabase REST client cannot create tables.

**Status indicators (F&O Signals toolbar; hover a pill for details):**
- **Angel One: connected** (green) = logged in and ticks arriving; *connected, no ticks* (amber) = logged in but no tick for 5 s (normal when the market is closed); *connecting / reconnecting* (amber); *login failed* (red, the message says why); *not connected* (grey) = details missing from the server environment.
- **Data: ANGEL LIVE** (green) = fresh Angel One ticks; **Data: Angel One** = Angel REST quotes; **Data: Angel + NSE backup** or **NSE backup** (amber) = NSE fills fields Angel One lacks or is used during an outage; **Data: STALE** (red) = neither source is fresh, so no BUY/SELL is given; **Data: market closed** (grey).

**What happens to your details:** the server reads them from `.env` or its environment at start and keeps them in memory; credentials are never sent to the browser, never logged, and sent only to Angel One. The app generates a fresh one-time code from the TOTP secret on every login/reconnect, including after an expired quote session; you do not need to enter a new 6-digit code each time. For Angel One's login headers, the server looks up its public IP through `api.ipify.org`; if that lookup fails, login is retried rather than silently sending loopback. If Angel One rejects the login, the toolbar shows the error; check the configured variables, especially the TOTP secret. Without the details, the app uses available NSE backup data and reports which fields/endpoints have no usable fallback.

The `.env` file is read by the server, `npm run backtest` and `npm run telegram:test`; a variable already set in Windows wins over the file; the file is listed in `.gitignore`.

The instrument list (token numbers, about 40 MB) is downloaded once a day and the few tokens needed are kept in `server/data/angel-instruments.json`; this is reference data, not prices. The first connection of the day takes about a minute longer for that download.

Checked: the login request reaches Angel One and its error replies are shown in the form (tested with made-up details), and the streaming protocol is unit-tested against a local fake server using Angel One's published packet layout. Not yet checked with a real account during market hours: the exact websocket token handshake and whether index packets include open/high/low. Treat the first live session as a test and watch the status pill.

## F&O signals (BUY / SELL / NO TRADE)

Always on. Open the **F&O Signals** tab.

```
npm run dev:server      # then npm run dev:client, http://localhost:6173
```

**Data used:** Angel One is primary for index/futures/VIX quotes, option-chain Greeks and contract quotes, and index candles. NSE is used only as fallback for missing/unavailable fields and for market status, advance/decline (`allIndices`), constituents and sector membership that Angel One does not provide. Option OI change is taken from NSE when Angel One omits it; if neither source provides it, the app derives it from the first quote seen that day after a two-minute warmup.

**Volume (always shown on the signal card, and scored):** futures volume today; contracts traded in the last 5 minutes against the usual volume at the same time of day (average of up to 20 earlier days from the app's minute snapshots; until 5 days exist, against today's own average) (graded: 2x or more with a price move scores ±2, 1.4x or more ±1, and a move on under 0.6x is flagged as thin volume); and option volume, calls vs puts traded, as a volume put-call ratio (scored ±1) with the three busiest strikes. With history there is no warm-up; the fallback needs about 20 minutes after the open. The heatmap tooltips show each stock's traded volume.

**Support & resistance** ([levels.js](server/src/fno/levels.js)) come from the price chart, with option OI as confirmation: swing highs/lows of today's completed 5-minute candles, the day high/low and open, the previous close and futures VWAP, plus the biggest call/put OI strikes. Evidence within 0.1% is merged into one zone; the nearest zone above price is resistance and the nearest below is support, with a strength (how many independent pieces agree: 1 weak, 2 medium, 3+ strong). Levels further than 1.5% from price are ignored. If the chart has no level on one side (for example price is at the day high), a close OI wall is used and marked "OI only"; otherwise that side is blank. Price at a level with strength 2 scores ±1, strength 3+ scores ±2. The target and stop of a signal use these levels too. They are based only on today's session (no previous-day highs/lows), so early in the day there are few swing points.

**Candlestick filter (non-breaking):** completed 5-minute candles come from Angel One first and NSE only if Angel candles are unavailable. Hammer, Inverted Hammer, Doji, Dragonfly Doji, Gravestone Doji, Bullish/Bearish Engulfing, Shooting Star, Hanging Man, Morning/Evening Star, Piercing Line, Dark Cloud Cover and Spinning Top are shown on the card. They never add score or create a trade: frozen BUY/SELL remains the gate; a contrary pattern at the existing support/resistance (wick within 0.15%) or Doji/Spinning Top can only suppress a BUY to NO TRADE. The frozen scoring rules remain unchanged.

**How a signal is made** ([score100.js](server/src/fno/score100.js), rule set v5-ce-pe-trend-gate, FROZEN until 28-Dec-2026): buyer-only, with **separate logic and two separate scores, CE and PE, each 0-100**. CE weights: volume 25, VWAP 25, support/resistance 10, futures OI 15, option OI 10, advance/decline 8, PCR 2, day range 5. PE weights: volume 25, VWAP 15, support/resistance 20, futures OI 12, option OI 12, advance/decline 8, PCR 3, day range 5. **Trend filter** decides the thresholds: strong uptrend CE 55 / PE 70, strong downtrend CE 70 / PE 55, sideways 60 / 60. Strong uptrend = price above VWAP AND above yesterday's high AND above today's open (or more than 0.40% above VWAP and above the open); strong downtrend = the mirror (below VWAP AND below yesterday's low AND not above the open, or more than 0.40% below VWAP and not above the open). **BUY CE** needs CE at its threshold AND more than 10 ahead of PE; **BUY PE** (signal SELL) needs PE at its threshold AND more than 10 ahead of CE; otherwise NO TRADE. **Direction gate:** a side may only win if VWAP, futures OI, option OI and advance/decline give it at least half of their combined weight (CE 29 of 58, PE 24 of 47), so a flat market with no direction cannot signal. Reward:risk must be 1.5 or more. **Vetoes** (checked first): volume under 0.6x normal, outside 09:30-15:00, opening gap over 0.8%, India VIX over 20 (no day-of-week or expiry-day veto). **Data-health gate:** while the market is open a signal needs recent index/futures/VIX and option-chain values; Angel One REST index/futures/VIX quotes need a present, fresh exchange timestamp, and the chain needs a present exchange timestamp no older than 180 seconds. Missing IV/Greeks for the selected option also means NO TRADE; no delta is fabricated. Fresh NSE backup values can still be used for other fields when Angel One is unavailable. Advance/decline and yesterday's high/low are obtained from NSE/Angel One respectively. If a required input is missing or stale, the card says NO TRADE and names what is missing. Full rules: PROJECT_DOCUMENTATION.md section 7. The older 11-factor scorer in signal.js is kept only for the backtest tool. Futures fair value (spot + 7% carry to expiry) is shown next to the basis but is not scored.

**Extra controls:** the **Skip today** toolbar button stops BUY/SELL signals for the rest of the day (event days: budget, RBI, Fed, results); it is saved in `server/data/skip-day.json` and ends by itself the next day. A small box turns "my risk per trade ₹" into a number of lots from the estimated premium stop. Paper trades use a **break-even stop**: once a trade is up 1R, the stop moves to the entry price.

## Live option prices, bid/ask

The Angel One option chain provides contract prices and market depth; the app also streams contracts near the index price in snap-quote mode. Entry uses the best offer and exit the best bid. Without depth, the last traded price is used.

## Backtest

`npm run backtest` (from the project folder) downloads up to 100 days of 5-minute NIFTY candles from Angel One and replays the chart-based rules (candle patterns, day-range position, support/resistance) with the same stop, target, break-even and 15:15 exit rules. A second run adds Angel One's **futures candles, which carry real volume**: VWAP is rebuilt from them and the volume spike comes from the live `VolumeTracker`, so the volume factor and the volume/candle confirmation rule are tested too (it is run with the live thresholds, with relaxed ones, and with confirmation off, plus the reverse side as a sanity check). It needs `ANGEL_API_KEY`, `ANGEL_CLIENT_CODE`, `ANGEL_PIN` and `ANGEL_TOTP_SECRET` as environment variables (never type them into a file), and retries when Angel One answers 403 "exceeding access rate". Angel One has no history for the option chain, futures OI, breadth or the heatmap, so those factors cannot be backtested, and costs, spread and slippage are not included; results are in index R, not option returns. Run on 66 days (19-Aug to 25-Nov-2026): chart-only rules, 142 trades, expectancy about 0R (no edge). With futures volume and VWAP at the live thresholds: 60 trades, 53% hit rate, +0.2R per trade, profit factor 1.8. That is encouraging but still a small, partial test, and the confirmation rule itself made no clear difference (+0.12R with it, +0.09R without).

## Market snapshots (for later full replays)

While NSE is open the server writes one compact snapshot a minute to `server/data/snapshots/YYYY-MM-DD.jsonl`: option-chain metrics (PCR, volume PCR, OI, change in OI, walls, max pain, IV, busiest strikes), breadth, the heatmap's stocks, futures price/VWAP/volume/OI, VIX, the volume reading and the signal and factor points shown at that moment. It only reads the state the app already produced and never changes a signal; write failures are ignored. After a few weeks these files allow a replay that includes the option-chain and breadth factors. Individual option premiums are not stored.

## Always on

`powershell -ExecutionPolicy Bypass -File scripts\install-autostart.ps1` starts the app at every Windows logon and on weekdays at 08:55 through a watchdog (`scripts\run-server.ps1`) that restarts it whenever it stops (hidden window, production build on http://localhost:5000; logs in `server\data\watchdog.log`) and sets "never sleep while plugged in". `scripts\uninstall-autostart.ps1` removes the task.

**Session rules** ([session.js](server/src/fno/session.js), IST, Mon-Fri): pre-open 09:00-09:15 and the opening range 09:15-09:30 give no signals; signals are live 09:30-15:15; after 15:15 no new entries and paper trades are squared off. Outside this window the cards show "· not live".

**Heatmap tab:** NIFTY 50 constituents by sector, sized by free-float weight and coloured by % change. Sectors are read live from NSE's own sectoral indices (Bank, IT, Auto, FMCG, Healthcare, Oil & gas, ... and India Consumption), refreshed every 30 minutes; the first index that contains a stock decides its sector (list and order in `SECTOR_INDICES` in [heatmap.js](server/src/fno/heatmap.js)). There is no hand-written stock list: a stock that no listed NSE index contains shows as "Other", and the tab says how many stocks were classified.

**Track record (the accuracy check, fully automatic):** every BUY/SELL alert becomes a paper trade, followed until its stop, target, an opposite signal, or 15:15. The F&O tab shows hit rate, average win/loss, expectancy and total in R (1R = distance to the stop). Closed trades are stored in `server/data/outcomes.jsonl` and open ones in `server/data/open-trades.json`, so they survive a restart. Signal history is stored in Supabase when configured, with the latest 100 shown in the UI; `server/data/alerts.jsonl` is used as a fallback if Supabase is unavailable. Stops and targets are checked on each update, so real fills can be a little worse. Do not trust the signals until this shows at least ~30 closed trades with positive expectancy. Each trade also stores the points of every factor at entry, and the **Which factors help?** table compares, per factor, the trades it backed against the rest (hit rate, average R, edge). A verdict (Helps / Hurts / No clear edge) appears only with at least 10 trades on each side; trades recorded before this feature have no factor data and are skipped. **Option buying:** each paper trade also records the option a buyer would take (BUY signal = ATM call, SELL signal = ATM put, nearest expiry), at the ask on entry and the bid on exit, and the "Option buying" block shows hit rate, average win/loss and P&L per lot on the premium paid. Premiums come from Angel One's option-chain quotes (refreshed every 15 s) and the lot size is set in `UNDERLYINGS` in `service.js` (65 for NIFTY; update it when NSE revises it). The signal card also shows the suggested contract. Trades recorded before this have no option data. Only one server may use `server/data/` at a time: a lock file (`server/data/.lock`) makes a second copy exit with a message, because two copies would record every trade twice. A lock left by a crashed server is taken over automatically.

**Stop and target:** from the chart levels, with three safeguards. A level closer than 0.15% of price is ignored (it is just noise). The stop prefers a level confirmed by 2 or more pieces of evidence and is never more than 1% away; with none, it sits 0.5% away. If there is no level toward the target, the target is projected at 1.5 times the stop distance and is labelled "projected".

**Alerts:** fire only while the market is open, when a signal changes and holds for 2 consecutive checks (~30 s), with a 5-minute cooldown per symbol. They show in the UI and play a sound (toggle in the toolbar). Heads-up alerts are appended to `server/data/alerts.jsonl`; BUY/SELL signals use Supabase when configured and this file only as a fallback.

**Limits to know:**
- Data is NSE's unofficial website data, roughly 15-30 s behind real time. Not for scalping or automated orders.
- Futures OI buildup is measured **since the open** when the app recorded yesterday's closing OI (it must run past 15:25 the day before; same contract), so a late start or a restart does not change it. Otherwise it is measured from the first reading of the day, saved in `server/data/oi-baseline.json`. Futures OI is kept in contracts for both sources (NSE reports lots, which are multiplied by the lot size).
- Candles for patterns come from NSE's intraday chart (point snapshots, no per-candle volume). The volume factor compares with the usual volume at the same time of day once 5 days of snapshots exist; keep the server running every market day so that history builds up.
- Tick-level data and exact traded volume per candle need a broker API (Phase 2, Zerodha Kite Connect).
- Rule-based decision support, not investment advice. Backtest / paper-trade before risking money.

**Heads-up (early warning) alerts:** separate from BUY/SELL, shown with an amber HEADS-UP tag and no sound (sound is only for BUY/SELL). They run from 09:15 to 15:30 ([headsup.js](server/src/fno/headsup.js)):
- **Fast move:** price moved at least `FNO_BIG_MOVE_PCT` (default 0.2%) inside 2 minutes.
- **Volume / OI surge:** futures volume 2x normal or futures OI +0.4% in ~5 min while price has not moved yet.
- **Range squeeze:** recent 5-minute candles are under 60% of the day's earlier range. No direction until price leaves the box.
- **Squeeze breakout:** a completed 5-minute candle closes above the high or below the low of the tight 4-candle box. It has a direction and counts as followed only if price continues that way. Notes when futures volume supports the break.
- **Volume / OI surge lean:** the alert says whether OI is rising (new positions) or falling (positions closing) and, when price and OI move together clearly, adds a weak bullish/bearish lean (long buildup, short covering, short buildup, long unwinding). The accuracy table's "Lean right" column measures how often that hint was right.
- **Key level test:** price within 0.1% of the call/put OI wall or the day high/low.

These do not predict a move. They flag conditions that often come before one, and NSE's data is 15-30 s old. Every heads-up is checked against what price did in the next 5 minutes, and compared with a random-window baseline (the "Heads-up accuracy" card; results in `server/data/headsup-outcomes.jsonl`). Keep only the types that clearly beat the baseline after ~30 alerts each. The surge thresholds are starting guesses.

Settings: `FNO_SYMBOLS` (NIFTY), `FNO_POLL_MS` 15000, `FNO_CHAIN_MS` 60000 minimum, `FNO_ALERT_COOLDOWN_MS` 300000, `FNO_BIG_MOVE_PCT` 0.2.

## Settings (env vars)

`PORT` 5000 and `UI_PORT` 6173 (the dev UI; set the same values for the server and for `npm run dev:client`, the proxy and the login-form origin check both follow them), `STALE_MS` 120000.

## Design notes

- Each F&O update carries the full state, so a browser that falls behind simply gets the next one.
- The server sends a heartbeat every 2 s; the browser shows "stale" if nothing arrives for 5 s and reconnects with backoff.
- `/api/health` and `/api/fno` endpoints.


....