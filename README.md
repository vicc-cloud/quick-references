# Events Calendar

A standalone, single-file web app (`index.html`, no build step, no dependencies)
with the market events that matter for trading, in whatever time zone the
visitor picks. Default time zone: Europe/Stockholm.

Live version (GitHub Pages): https://vicc-cloud.github.io/quick-references/

## Tabs

- **Month** — events calendar grid (Mon–Sun) with month navigation:
  - Monthly options expiry (3rd Friday; amber ring on triple witching in
    Mar/Jun/Sep/Dec), weekly expiry only when a Friday holiday shifts it to
    Thursday (WEXP)
  - FOMC decision days and CPI release days (red), with the time converted to
    the selected time zone (FOMC 14:00 ET, CPI 08:30 ET)
  - US market holidays (slate) and early closes (ring, 13:00 ET), computed in
    JavaScript (NYSE schedule, including Good Friday and observed holidays)
  - Tap a day for details
- **This week** — Macro-style week row: seven day squares with
  red/orange/yellow event counts; tap a day to see its events below.
  Filters: Red only / Orange & yellow, USD only (default) / All currencies.
  Includes a "Next up" line.
- **Sessions** — 24-hour analog clock modeled on market24hclock.com: one arc
  per exchange (18 markets, Wellington to Chicago), orange while open, grey
  while closed, yellow lunch break, city labels on the arcs. Below: open-now
  line and a tappable market list (open first) with session times in the
  selected time zone, local time, and opens/closes-in countdowns. Regular
  session hours use real IANA zones, so daylight saving adjusts automatically.
  New York follows the NYSE holiday/early-close schedule; B3's close extends
  while New York is on daylight time. Other local holidays are not applied.

## Data sources

- **Forex Factory weekly feed** — fetched live in the visitor's browser from
  `https://nfs.faireconomy.media/ff_calendar_thisweek.json`. That feed sends
  no CORS header, so browsers usually block reading it from another origin;
  the app then falls back to a same-origin `ff_calendar_thisweek.json` next
  to `index.html` (keep it fresh with a scheduled GitHub Action that
  downloads the feed and commits it). If both fail, the tab shows a message
  and a link to forexfactory.com/calendar.
- **FOMC dates** — embedded in `index.html` (`FOMC` set), from the Federal
  Reserve meeting calendar. Coverage: Jan 2026 – Nov 2027 (the Oct 26–27, 2027
  strategy meeting has no rate decision and is omitted).
- **CPI dates** — embedded in `index.html` (`CPI` set), from the BLS release
  schedule. Coverage: Jan 2026 – Dec 2027 releases.
- **Expiry / holidays / early closes** — computed in JavaScript, no expiry date.

## How to update

- **Code or dates:** edit `index.html`, commit, push to `main`. GitHub Pages
  redeploys automatically; the link never changes. Visitors just refresh.
- **New FOMC/CPI years:** add `"YYYY-MM-DD"` strings to the `FOMC` / `CPI`
  sets near the top of the script (decision/release day, Eastern Time).
- **Weekly events:** fetched live on every visit when CORS allows; otherwise
  refresh the same-origin `ff_calendar_thisweek.json` copy (a daily GitHub
  Action cron works well).
- **Session hours:** edit the `MARKETS` list in `index.html`.

## Notes

- Light/dark follows the visitor's system (`prefers-color-scheme`).
- Nothing is saved; the time zone choice resets to Stockholm on reload.
