# Session Context — Hi/Lo Range Bands (Pine Script)

## Project Goal
A TradingView Pine Script v5 overlay indicator that draws Hi/Lo range bands for three lookback windows, with configurable background and line colors per band.

## Indicator: `HiLo Bands` (`hilow_ranges.pine`)

### Three Range Definitions
| Band | Start | End |
|------|-------|-----|
| **Last Week** | Monday 00:00, one week prior | Monday 00:00, current week (exclusive) |
| **Last Month** (ex current week) | 1st of prior calendar month | Monday 00:00, current week (exclusive) |
| **Prior 11 Months** (ex current month) | 1st of month, 11 months back | 1st of current month (exclusive) |

The month and 11-month windows are deliberately non-overlapping with the week window, and the 11-month window excludes the current month.

### Visual Output
- Colored background fill between Hi and Lo for each band (`plot()` + `fill()`)
- Optional Hi/Lo boundary lines (configurable color, toggleable)
- Right-edge labels: `Wk H/L`, `Mo H/L`, `11m H/L` pinned to `bar_index + 2`

### Settings (all configurable in indicator settings UI)
Each of the three bands has its own group with:
- Show/hide toggle for the band
- Background color (default: blue/orange/green at 80% transparency)
- Hi/Lo line color (default: same hue at 20% transparency)
- Show/hide toggle for Hi/Lo lines

---

## Key Design Decisions & Bugs Fixed

### Bug 1 — `time` vs `timenow` for boundary calculation
**Problem:** Original code derived window edges from `time` (the timestamp of the bar currently being evaluated). As Pine walks history bar-by-bar, `time` shifts, making `in_week` / `in_month` / `in_yr` almost never true for the intended bars.

**Fix:** All boundaries computed from `timenow` (wall-clock ms, constant for the entire execution pass). This is the critical fix that made bands appear.

### Bug 2 — Accumulator reset
**Problem:** `var float` hi/lo accumulators persisted across script reloads with no reset logic, risking stale value bleed-in.

**Fix:** Explicit reset to `na` at `barstate.isfirst`.

### Month-back arithmetic
Pine has no native "subtract N months" function. The workaround: to step back one calendar month, take the current month's start, subtract one day (landing on the last day of the prior month), then call `month_start()` on that probe timestamp. The 11-month walkback chains this 11 times.

### Timezone
All `dayofweek()` / `dayofmonth()` calls use `syminfo.timezone` to stay aligned with the exchange session.

---

## Files
| File | Description |
|------|-------------|
| `hilow_ranges.pine` | Current working indicator (v2, bugs fixed) |
| `session_context.md` | This file |

---

## Pending / Next Iteration Ideas
- User to experiment with color choices and report preferred defaults
- Potential option to restrict the colored fill to only the lookback window (requires `box.new()` approach rather than `plot()` + `fill()`)
- Consider adding price labels with actual Hi/Lo values alongside the `Wk H/L` etc. labels
- Consider a `show_labels` toggle per band
- Test behavior on weekly/monthly chart timeframes
