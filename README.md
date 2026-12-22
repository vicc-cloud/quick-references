# Market Hub

Everything you need in one place.

A standalone, single-file web app (`index.html`, no build step, no dependencies)
with the market events that matter for trading, in whatever time zone the
visitor picks. On first visit a prompt asks for the time zone (default
Europe/Stockholm); the choice is saved on the visitor's device.

Live version (GitHub Pages): https://vicc-cloud.github.io/quick-references/

Desktop shows Month (left) and This week (right) side by side under Calendar,
with FedWatch and Sessions as sidebar views (the sidebar also holds the title
and time zone picker); mobile uses Month / This week / FedWatch / Sessions
tabs with a compact top bar.

## Views

- **Month** — "Option expiry and High Impact Events" grid (Mon–Sun) with month
  navigation. Day cells copy the OIC expiration calendar format (colors and
  symbols only, no in-cell text tags):
  - Monthly expiry: red border with a green diamond; triple witching
    (Mar/Jun/Sep/Dec monthly, when index futures also expire) adds an amber
    inner ring
  - A.M.-settled cease trading (business day before monthly expiry): pale cyan
  - Quarterly expiration (last trading day of Mar/Jun/Sep/Dec): pale yellow
  - Exchange holiday: gray filled circle; bank holiday (market open): gray
    outline circle
  - FOMC decision days and CPI release days: pale red fill, with the time
    converted to the selected time zone (FOMC 14:00 ET, CPI 08:30 ET)
  - Legend below the grid, ordered by importance (triple witching first);
    clicking a legend entry highlights those days. Selecting a day shows
    explanation cards for its markers, each with a short market-impact briefing.
- **This week** — seven day squares at the top with impact dots; tap a day to
  see its events below, each row marked with a left border in its impact color.
  Filters: High impact / Mid-low impact, USD only (default) / All currencies.
- **FedWatch** — CME target-rate probabilities for the next FOMC meeting:
  current target, countdown to the decision (14:00 ET), probability columns,
  a Now / 1 day / 1 week / 1 month history table, and the most likely range
  for the following three meetings, with the data's as-of date and a link to
  the CME FedWatch Tool.

- **Sessions** — horizontal timeline bars across 24 hours for the Sydney,
  Tokyo, Hong Kong, London and New York forex sessions (New York 8:00–17:00
  ET), shown in the selected time zone with a now-line, open/closed status
  and countdowns. A tick on the New York bar marks the NYSE open (9:30 ET).
  Regular Mon–Fri hours only; exchange holidays are not shown.

## Data sources

- **Forex Factory weekly feed** — fetched live in the visitor's browser from
  `https://nfs.faireconomy.media/ff_calendar_thisweek.json`. That feed sends
  no CORS header, so browsers usually block reading it from another origin;
  the app then falls back to a same-origin `ff_calendar_thisweek.json` next
  to `index.html`, refreshed weekly by push. If both fail, the view shows a
  message and a link to forexfactory.com/calendar.
- **FOMC dates** — embedded in `index.html` (`FOMC` set), from the Federal
  Reserve meeting calendar. Coverage: Jan 2026 – Nov 2027 (the Oct 26–27, 2027
  strategy meeting has no rate decision and is omitted).
- **CPI dates** — embedded in `index.html` (`CPI` set), from the BLS release
  schedule. Coverage: Jan 2026 – Dec 2027 releases.
- **Expiry / holidays** — computed in JavaScript (NYSE/OIC schedule, including
  Good Friday, observed holidays, and holiday-shifted expirations), no expiry date.
- **FedWatch** — embedded in `index.html` (`FEDWATCH` const), from the CME
  FedWatch Tool, refreshed on weekday evenings by editing that const and
  pushing; the view shows its as-of date, so stale data is visible as such.

## How to update

- **Code or dates:** edit `index.html`, commit, push to `main`. GitHub Pages
  redeploys automatically; the link never changes. Visitors just refresh.
- **New FOMC/CPI years:** add `"YYYY-MM-DD"` strings to the `FOMC` / `CPI`
  sets near the top of the script (decision/release day, Eastern Time).
- **Weekly events:** fetched live on every visit when CORS allows; otherwise
  refresh the same-origin `ff_calendar_thisweek.json` copy weekly.

## Notes

- Light/dark follows the visitor's system (`prefers-color-scheme`).
- The time zone choice is saved in `localStorage` on the visitor's device;
  dismissing the first-visit prompt keeps Stockholm for that visit and asks
  again next time. Picker options are labeled with their UTC offset
  (e.g. "UTC-3 · America/Sao Paulo").
