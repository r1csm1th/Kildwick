# Kildwick Crossing

A phone-first web page that predicts whether the **Kildwick level crossing** (A6068, Airedale line, North Yorkshire) is **UP** (open) or **DOWN** (barriers likely down), with a live countdown to the next change and a list of upcoming closures.

**Live site:** <https://r1csm1th.github.io/Kildwick/>

No public source reports the barrier state itself, so the page predicts closures from train times.

## How it works

There is no station at Kildwick (it closed in 1965). The page reads live departures from the two neighbouring stations and adds a travel time to estimate when each train passes the crossing:

| Direction | Board | Filter | Offset |
|---|---|---|---|
| Towards Skipton | Steeton & Silsden (`SON`) | to Skipton (`SKI`) | +2 min |
| Towards Leeds/Bradford | Cononley (`CEY`) | to Shipley (`SHY`) | +3 min |

For each train:

1. Take the expected time, or the scheduled time if no expected time is given. A train marked "Delayed" with no new time is assumed to run 10 minutes late. Cancelled trains are skipped.
2. Add the offset for its direction to get the crossing time `T`.
3. Treat the barriers as down from `T − 150 s` to `T + 90 s`.
4. Merge overlapping closures into one DOWN period.

The countdown ticks every second, and live data refreshes every 60 seconds.

**Timetable fallback:** if live data is unavailable or stale, the page uses the embedded Northern timetable (13 Dec 2026 to 15 May 2027). The timetable also adds the fast trains that don't stop at Steeton or Cononley, which the live boards can never show. Their crossing time is estimated from their Skipton and Keighley times.

The status line shows **Live**, **Partly live** (one board failed) or **Not live** (timetable only), with the error text.

## Usage

- Open the live site in Safari and tap Share → **Add to Home Screen**.
- `?mock=1` shows made-up trains around the current time, to check the display.
- `?debug=1` logs each raw API response to the browser console.

## Configuration

All settings are at the top of the `<script>` block in [index.html](index.html):

| Setting | Purpose | Default |
|---|---|---|
| `HUXLEY` | Huxley 2 proxy URL | `https://huxley2.azurewebsites.net` |
| `TOKEN` | National Rail access token (see below) | blank |
| `OFFSET_FROM_STEETON_MIN` / `OFFSET_FROM_CONONLEY_MIN` | Station departure to crossing time | 2 / 3 |
| `DOWN_BEFORE_SEC` / `UP_AFTER_SEC` | Barrier timing around each train | 150 / 90 |
| `REFRESH_SEC` | Live refresh interval | 60 |
| `DELAY_PAD_MIN` | Assumed delay for "Delayed" with no time | 10 |
| `TIME_OFFSET_MIN` / `TIME_WINDOW_MIN` | Board window, so just-departed trains are included | −5 / 90 |
| `STALE_AFTER_REFRESHES` | Failed refreshes before falling back to the timetable | 3 |
| `NON_STOP_FRACTION` | How far along the Skipton–Keighley run the crossing is, for non-stopping trains | 0.5 |
| `DAY_OVERRIDES` | Dates with no service, or a different day's pattern | 25–26 Dec: none |
| `TIMETABLE` | Embedded fallback timetable | Northern, 13 Dec 2026 to 15 May 2027 |

## Live data and the token

The live boards come from National Rail Darwin through [Huxley 2](https://github.com/jpsingleton/huxley2), a JSON proxy that browsers can call. The public demo server rejects board requests without a valid token. Until a token is available, the page runs from the timetable and shows **Not live**.

Anything in `index.html` is public. Don't commit a token to this repo: keep it server-side, for example with a self-hosted Huxley or a small proxy.

## Development

- Single file, no build step: edit `index.html` and open it in a browser served over `http(s)`. Opening it from a file preview blocks network requests.
- Unit tests for the prediction logic are kept locally in `tests/` (run with `node --test tests`, Node 18 or later).
- Publishing: GitHub Pages serves `index.html` from the `main` branch root of this repo.
