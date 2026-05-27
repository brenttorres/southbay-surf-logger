# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Two files, same codebase:

- `index.html` — **private**, gitignored. Full app with Log a Session, board picker, `addSession`, `saveSessionToSheets`, `deleteSession`, and the live `APPS_SCRIPT_URL`. Never committed to the public repo.
- `index-public.html` — **public**, committed to `github.com/brenttorres/south-bay-surf-logger`. View-only: Log a Session page removed, all write functions removed, `APPS_SCRIPT_URL` set to `''`. Dashboard, forecast, current conditions, and Local Expert are identical to `index.html`.

Both open directly in a browser or deploy to Netlify. No server, no dependencies, no build step beyond the Google Apps Script backend (private version only).

## Assets

- `20240709_Tahiti-6462.jpg` — Teahupo'o wave photo used as the landing page background and inner-page header banner strip.
- `SBSF-LOGO_WHT.png` — white SBSF logo used on the landing page and all inner-page headers.
- `favicon.ico` — browser tab icon (linked in `<head>` as `rel="icon" type="image/x-icon"`).
- `favicon.png` — PNG favicon, preferred by Chrome (linked as `rel="icon" type="image/png"`).
- `apple-touch-icon.png` — iOS home screen and Safari icon (linked as `rel="apple-touch-icon"`).

## Architecture

Everything lives in one HTML file with three sections:

**`<style>`** — CSS custom properties at `:root` define the full design system. All colors reference these variables (`--teal`, `--coral`, `--card`, etc.).

**`<body>`** — Top-level page divs toggled via `display`. Navigation is handled by `hideAllPages()` + individual `show*()` functions.

`index.html` has four pages; `index-public.html` has three (no `#log-page`):

- `#landing-page` — entry point shown on every load. Full-screen Tahiti photo background with SBSF logo (331px), title, and nav cards. `index.html` has three cards (Dashboard, Log a Session, Local Expert); `index-public.html` has two (Log a Session removed). `display: flex` when visible. Layout uses `flex: 2` (`.landing-top`) and `flex: 1` (`.landing-nav`) so the nav buttons occupy the bottom third of the viewport, centered within it. A `@media (max-height: 720px)` rule shrinks the logo to 220px on short screens.
- `#main-page` — Dashboard: `.page-header` banner, stats rows, current conditions (`.swell-card`), forecast card (`.forecast-card`). `display: block` when visible.
- `#log-page` — Log a Session (index.html only): `.page-header` banner, log form (`.form-card`), filter bar, full `#all-sessions-list`. `display: block` when visible.
- `#local-page` — Local Expert: `.page-header` banner, spot navigation tabs, and spot dashboards built from the `local surf guide` data file. `display: block` when visible.

A `#chart-tooltip` div and `#chart-cursor-line` sit outside all pages (fixed-position, always in DOM).

**`<script>`** — All logic is global functions, no modules.

## Page Headers

All inner pages share `.page-header`: a flex row with a Tahiti photo strip background (gradient overlay left-to-right), a back button (returns to landing), centered `.page-header-text`, and a right-aligned SBSF logo image (`.page-header-logo`, 88px tall).

## Key Flows

- **Session storage**: `getSessions()` / `saveSessions()` read/write to `localStorage` key `surf-sessions`. Each session object carries `{ id, date, time, timeIn, timeOut, duration, spot, board, rating, notes, swell, waterTemp }`. Sessions are stored newest-first. **Google Sheets is the source of truth.** localStorage is only the fallback if the Sheets GET fails.

- **Google Sheets sync** (`index.html` only): `APPS_SCRIPT_URL` points to a deployed Google Apps Script web app. On every page load, `loadSessionsFromSheets()` GETs all sessions, normalizes them from Google Sheets header format to the app's camelCase format, overwrites localStorage entirely, and calls `render()`. On any fetch/parse error it logs a warning and leaves localStorage untouched as fallback. After a successful local save, `saveSessionToSheets(session)` POSTs the session as JSON with `Content-Type: text/plain` (avoids CORS preflight). The Apps Script reads the body via `e.postData.contents`. Posted fields: `sessionId, createdAt, updatedAt, date, timeIn, timeOut, duration, spot, board, rating, notes, swell, waterTemp`. `showToast(msg)` displays a brief pill notification on save success or failure. In `index-public.html`, `APPS_SCRIPT_URL` is `''` and `saveSessionToSheets`/`addSession`/`deleteSession` are removed.

- **Sheet normalization helpers**: The Apps Script GET returns rows with Google Sheets column header names (`"Session ID"`, `"Spot / Location"`, `"Time In"`, etc.) and Google Sheets date/time serialization. Three helpers convert these before use:
  - `normalizeSheetSession(raw)` maps each raw row to the app's session shape.
  - `extractSheetDate(isoStr)` takes the first 10 chars (`YYYY-MM-DD`) from a date ISO string. Sheets stores midnight local time as a UTC-shifted ISO, so the date portion is already correct.
  - `extractSheetTime(isoStr)` reads UTC HH:MM from Sheets time values, which serialize with a `1899-12-30` or `1899-12-31` base date. The UTC time component is the literal time of day the user entered.
  - `parseSwellString(str)` parses the `{wvht=0.9, period=8.8, dir=WSW, wtmp=17.8, location=...}` format emitted by the Apps Script. Splits on `,\s*(?=\w+=)` so location values containing commas are preserved.

- **`addSession()`** (async, `index.html` only): geocodes the spot name via Open-Meteo Geocoding API → fetches historical hourly marine data for that date/location → saves to localStorage → POSTs to Google Sheets → shows toast → re-enables the submit button.

- **Time In/Out** (`index.html` only): The log form has Date, Duration (computed), Time In, and Time Out fields. `computeDuration()` runs on every `input` event and displays "Xh Ym" live. Session stores `timeIn`, `timeOut`, `duration`, and `time: timeIn`.

- **Board picker** (`index.html` only): A CSS 3D drum wheel (no `<select>`). `BOARDS` array in JS is sorted small-to-large. `renderBoardPicker()` builds tiles with `rotateY(angle) translateZ(radius)`. Cosine-curve opacity fades off-center tiles. Velocity-based momentum: `dragVelocity` is sampled per-move as `(deltaX * 0.45) / dt` (deg/ms); fast release (>0.4) triggers a `requestAnimationFrame` friction loop (0.87 decay); slow release snaps immediately. Touch axis locking: `touchAxisLocked` is set to `'h'` or `'v'` on the first move past a 4px threshold. Only horizontal drags call `e.preventDefault()` and spin the wheel; vertical drags pass through to the page scroll. `touchmove` is registered `{ passive: false }` so `preventDefault` is effective.

- **Stats rows**: Two rows below the page header on the Dashboard.
  - Row 1 (`.stats-top`, 3 columns): dual Sessions card (week / total), dual Avg Rating card (week avg / total avg), Today's Pick rec card.
  - Row 2 (`.stats-bottom`, 2 columns): Fav Spot (links to Google Maps), Fav Board.
  - Dual cards show two values stacked with no visible divider; both floated and centered.
  - `.stat-card` has `min-width: 0` so grid items cannot expand past their `1fr` column; long board/spot names truncate with ellipsis.

- **`render()`**: Populates all four stat cards. Week values reset each Sunday. Fav Spot/Board are the most-logged values across all sessions. Calls `applyFilters()` if `#all-sessions-list` exists. Does NOT reference `sessions-list` or `view-all-btn` (those elements are gone).

- **`applyFilters()`**: Null-guards `#all-sessions-list`. Four filters: date range (All Time / This Week / This Month / This Year), location, board, minimum rating. Dropdowns populated dynamically from logged sessions. `sessionCardHtml(s)` is the shared card helper.

- **Today's Pick** (`updateRecommendation`): Called by `displayForecast` when `forecastOffset === 0`. Uses `findBestWindow` peak conditions → `pickSpot(ft, dir, windKph, windDir)` returns `{name, why}` → `pickBoard(ft, period, windDir)` returns `{name, why}` from the quiver. Renders `rec-time` (colored by tier), `rec-spot`, `rec-detail`. Reset daily via `scheduleMidnightRefresh()`.

- **`scheduleMidnightRefresh()`**: Calculates ms to local midnight, fires `refreshAllData()`, then recurses for the next midnight.

- **Current conditions** (`fetchSwell` / `displaySwell`): Fetches Open-Meteo Marine API (`current` + `hourly` for past 24 hrs) and Open-Meteo Weather API (`current` wind) in parallel. Displays a 3x2 grid: wave height, period, swell direction, water temp, wind speed, wind direction.

- **Forecast** (`fetchForecast` / `displayForecast`): Fetches three APIs in parallel: Open-Meteo Marine (wave), Open-Meteo Weather (wind + sunrise/sunset), NOAA CO-OPS tides (station 9410660, LA Harbor). Results cached in `forecastCache`; day navigation (`changeForecastDay`, `jumpToToday`) re-renders from cache without re-fetching. Range is -2 to +4 days. Default `forecastOffset = 0` (today).

- **Surf scoring** (`scoreSurfConditions`): Scores each daylight hour 0-10 across wave height (30%), period (25%), wind (28%), swell direction (10%), tide (7%). Calibrated for South Bay LA's SW-facing beaches (~225 deg). Offshore wind = NE/E (0-90 deg). Best swell = S-SSW 200-245 deg. Optimal tide = 0.5-2.0 ft MLLW.

- **Tier system** (`tierColor`, `tierLabel`): Maps a score to a color and label: Excellent >=8 (#22c55e), Good >=6.5 (#3b82f6), Fair >=5 (#f59e0b), Poor <5 (#ef4444). Used by the forecast chart background and the best-window badge.

- **Best window** (`findBestWindow`): Finds the highest-scoring contiguous 2-3 hour block. Rendered as a colored highlight band on the tide chart. Only rendered if score >= 4.

- **Forecast chart**: The SVG plots tide height (MLLW ft, from NOAA) across daylight hours. Falls back to wave height if NOAA data covers fewer than 50% of hours. A narrow `.chart-yaxis` column (34px) sits to the left with three absolutely-positioned labels. A wind row (`.chart-wind`) with color-coded direction+speed labels sits below the time labels. Mouse hover triggers `chartHover(event)`; touch triggers `chartTouchMove(event)` (adapts `touches[0]` coordinates, passes `_touch: true` flag to offset tooltip 64px above finger instead of 36px). Both show `#chart-tooltip` and draw `#chart-cursor-line`. `ontouchstart`/`ontouchmove` call `e.preventDefault()` to block page scroll while reading the chart.

- **Chart rendering**: `smoothPath()` converts data points to a cubic Bezier SVG path (Catmull-Rom approximation). SVG uses `preserveAspectRatio="none"`. Time and wind labels are HTML `<span>` elements using `left: X%`.

- **Hourly data refresh** (`initData`, `refreshAllData`, `scheduleNextRefresh`): On load, checks `localStorage` key `surf-data-v1` for a cache from the current clock hour. If valid, restores swell and forecast without network calls. Otherwise fetches fresh. A `setTimeout` fires at the top of the next hour and chains hourly refreshes. `lastScoredHours` stores the current day's scored hours for hover tooltip lookups.

- **Local Expert page** (`#local-page`): Eight spot dashboards driven by `SURF_SPOTS` array. Order: Manhattan Beach Pier, El Porto, Topanga Beach, Malibu First Point, PV Cove, Haggerty's, Sapphire Street, Redondo Breakwater. Each dashboard shows ideal conditions, overview, spot details (ability, vibe, crowd, rating, shoulder burn, water quality). A 3x3 compass grid SVG indicates ideal swell and wind directions.

## Navigation Functions

```
hideAllPages()       — sets display:none on all page divs
showLandingPage()    — shows #landing-page (display:flex)
showDashboard()      — shows #main-page (display:block)
showLogPage()        — shows #log-page; populates filter dropdowns, applyFilters(), renderBoardPicker() [index.html only]
showLocalPage()      — shows #local-page
showMainPage()       — alias for showLandingPage() (kept for internal backward-compat)
```

## External APIs

| API | Auth | Purpose |
|-----|------|---------|
| `marine-api.open-meteo.com/v1/marine` | none | Wave height, period, direction, SST |
| `api.open-meteo.com/v1/forecast` | none | Wind speed/direction (current + hourly), sunrise/sunset |
| `geocoding-api.open-meteo.com/v1/search` | none | Spot name to lat/lon |
| `api.tidesandcurrents.noaa.gov/api/prod/datagetter` | none | Hourly tide predictions (station 9410660) |
| `script.google.com/macros/s/…/exec` | none (deployed as "anyone") | Google Sheets session persistence (GET = load, POST = save) |

The NOAA tide fetch uses `.catch(() => null)` — tide data is optional and scoring degrades gracefully to a neutral tide score if unavailable.

The Apps Script POST uses `Content-Type: text/plain` to avoid a CORS preflight OPTIONS request, which Apps Script does not handle. The script reads the body with `e.postData.contents` and parses it as JSON.

## Key Conventions

- All wave heights are stored in **metres** (Open-Meteo native) and converted to feet (`x 3.28084`) only at display time.
- Wind speed from Open-Meteo is **km/h**; scoring thresholds are in km/h; display converts to mph (`x 0.621`).
- Tide heights from NOAA are in **feet MLLW** (requested with `units: 'english'`).
- Forecast time strings from Open-Meteo (`"2026-05-07T09:00"`) and NOAA (`"2026-05-07 09:00"`) are matched by normalising the NOAA format with `.replace(' ', 'T')`.
- `escHtml()` is used on all user-supplied strings before injecting into `innerHTML`.
- The board list lives in the `BOARDS` JS array (not a `<select>`); update it there to add/remove boards.
- The data cache (`surf-data-v1`) stores `{ ts, swell: { marine, wind }, marine, weather, tides }`. `displaySwell` accepts either the `{ marine, wind }` shape or a raw marine JSON object (backward-compat with old cache entries).
- No em dashes anywhere in the file. Use commas, periods, or colons instead.
