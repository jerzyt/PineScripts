# Session Context -- Normalized Volume %

Last updated: 2026-05-18
Repo location: PineScripts/NormVolume/
Current version: 1.0.0 (confirmed working on TradingView Ultimate)

---

## Project Goal

A Pine Script v5 volume indicator that normalizes bar volume as a percentage of shares
outstanding, prorated by bar duration relative to the full session. Volume reads
consistently across all timeframes -- no scale jumps when switching between daily and intraday.

---

## Core Formula

norm% = ( bar_volume / shares_outstanding )
        / ( bar_duration_mins / session_mins )
        * 100

- shares_outstanding: request.financial(syminfo.tickerid, "TOTAL_SHARES_OUTSTANDING", "FQ")
- bar_duration_mins: (time_close - time) / 60000 for intraday; session_mins for daily+
- session_mins: (daily_close_ms - daily_open_ms) / 60000 via request.security on "D"

---

## Key Implementation Details

### Shares outstanding
syminfo.shares_outstanding does NOT exist in Pine v5 -- this was a hallucination.
The correct approach is request.financial(syminfo.tickerid, "TOTAL_SHARES_OUTSTANDING", "FQ").
Returns na for non-equity symbols; the warning label fires in that case.

### Session length detection
syminfo.session string parsing was attempted and abandoned -- too fragile.
Instead: request.security on "D" timeframe fetches time and time_close for the daily bar.
Their difference in ms / 60000 gives actual session minutes. Handles regular, extended,
and 24h sessions correctly, including half-days.

### Bar duration
- Daily/weekly/monthly: use session_mins (one full session = baseline)
- Intraday: (time_close - time) / 60000 per bar
- Fallback: session_mins if tf_mins <= 0

### Checkerboard overlay
Second plot() histogram on bar_index % 2 == 0 bars only (na on odd bars).
Semi-transparent col_checker color creates alternating texture without bgcolor().

### Warning label
request.financial() returns na for crypto, futures, indices.
Label drawn at barstate.islast, deleted and redrawn to avoid duplicates.

---

## Color Palette (consistent with PineScripts project)

| Use              | Hex     |
|------------------|---------|
| Up bar           | #B84100 |
| Down bar         | #CF8A23 |
| MA line          | #CFA76B |
| Checker overlay  | #CFA76B at 70% transparency |

---

## Files

| File                | Description                        |
|---------------------|------------------------------------|
| norm_volume.pine    | Main indicator script (v1.0.0)     |
| chart_example.png   | Screenshot showing gap+volume spike |
| README.md           | GitHub-facing documentation        |
| CHANGELOG.md        | Version history                    |
| session_context.md  | This file                          |

---

## Pending / Next Iteration Ideas

- Option for user-supplied shares outstanding override (for stale/wrong financial data)
- Relative normalized volume: bar vs its own N-bar average (highlights unusual activity)
- VWAP-style normalized volume profile overlay
- Weekly/monthly bars accumulate multi-session volume -- consider a separate
  normalization mode that divides by number of sessions in the bar
- input.timeframe to let user pin normalization to a specific reference session length
