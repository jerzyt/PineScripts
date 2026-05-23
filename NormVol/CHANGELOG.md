# Changelog -- Normalized Volume %

All notable changes to this indicator are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [1.0.0] -- 2026-05-18

### Added
- Initial release. Confirmed working on TradingView Ultimate.
- Normalized volume expressed as percentage of shares outstanding, prorated by bar duration.
- Shares outstanding sourced via request.financial(TOTAL_SHARES_OUTSTANDING, FQ).
- Automatic session length detection via daily bar timestamp arithmetic (time_close - time).
- Checkerboard overlay on alternating bars to visually distinguish from standard volume.
- Configurable SMA overlay on normalized volume.
- Up/down bar coloring based on close vs open.
- Warning label for symbols lacking financial data (crypto, futures, indices).
- Earth-tone color palette (#B84100, #CF8A23, #CFA76B) consistent with PineScripts project.

### Notes
- syminfo.shares_outstanding does not exist in Pine v5. Use request.financial() instead.
- syminfo.session string parsing is unreliable; timestamp arithmetic is more robust.
