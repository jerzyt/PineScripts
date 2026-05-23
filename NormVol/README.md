![](pinescripts_logo.svg)
# Normalized Volume %

A TradingView Pine Script v5 volume indicator that expresses bar volume as a **percentage of shares outstanding**, normalized to a full trading session. This makes volume visually consistent and directly comparable across all timeframes — switching from daily to hourly no longer produces jarring scale changes.

---

## The Problems It Solves

Standard volume shows raw share count.
1.  The raw share count is missing the context of the typical trading volume for an equity.  For small cap stocks, 50% of shares trading daily is not unusual.  For NVDA, 1% is a high volume day.  This indicator gives a better idea which stocks are "hot."
2.  A 1-hour bar will always look tiny compared to a daily bar, even if that hour was unusually active. This indicator answers a different question: *"Is this bar's volume high or low relative to what you'd expect for its duration?"*

---

## Example

![Chart example showing gap down with 3.5% normalized volume spike vs 0.6% baseline](chart_example.png)

The gap down circled above coincides with a volume spike of **3.5% of all outstanding shares** — roughly 6x the ~0.6% baseline. On a standard volume chart this would appear as "just another big bar." Here it is immediately obvious.

---

## Formula

```
normalized% = ( bar_volume / shares_outstanding )
              / ( bar_duration_mins / session_mins )
              x 100
```

A daily bar and a 1-hour bar from the same "average activity" session will read approximately the same normalized percentage. Spikes stand out regardless of timeframe.

---

## Features

- **Timeframe-consistent scale** — intraday bars are prorated by their fraction of the session
- **Automatic session length detection** — reads actual daily bar timestamps to handle regular, extended, and 24-hour sessions
- **Checkerboard overlay** — alternating bar texture visually distinguishes this from the standard volume indicator
- **Configurable moving average** — SMA of the normalized value, adjustable length
- **Graceful degradation** — displays a warning label for symbols without shares outstanding data (crypto, futures, indices)

---

## Installation

1. Open TradingView and navigate to the Pine Script editor (bottom panel).
2. Create a new script and paste the contents of `norm_volume.pine`.
3. Click **Save**, then **Add to chart**.
4. The indicator opens in a new pane below the price chart.

---

## Settings

### General
| Setting | Default | Description |
|---------|---------|-------------|
| MA length | 20 | Period for the normalized volume SMA |
| Show MA | On | Toggle the MA line |

### Colors
| Setting | Default | Description |
|---------|---------|-------------|
| Up bar | `#B84100` | Bar color when close >= open |
| Down bar | `#CF8A23` | Bar color when close < open |
| MA line | `#CFA76B` | Moving average line color |
| Checker overlay | `#CFA76B` 70% | Alternating checkerboard overlay color |

---

## Timeframe Behavior

| Timeframe | Bar duration used | Notes |
|-----------|-------------------|-------|
| Daily | Full session minutes | Baseline -- reads as direct % of outstanding |
| Weekly / Monthly | Full session minutes | Accumulates multiple sessions; values will be higher |
| Intraday (e.g. 1h) | Actual bar minutes | Prorated: 65min / 390min session = 1/6 weight |
| 24h session (crypto) | 1440 minutes | Will show warning if no financial data available |

---

## Limitations

- Requires `TOTAL_SHARES_OUTSTANDING` via `request.financial()` — not available for indices, most futures, or crypto. A warning label is shown in these cases.
- Weekly and monthly bars accumulate volume across multiple sessions, so their normalized values will read higher than daily bars even for "normal" activity. This is mathematically correct behavior.
- Session length detection uses actual daily bar timestamps. Pre/post market activity on extended-hours charts may fall outside the primary session window.
- Shares outstanding is a quarterly-reported figure; the most recent FQ value is used.

---

## Requirements

- TradingView account (free or paid)
- Pine Script v5
- Best used on equity symbols with financial data (stocks, ETFs)
