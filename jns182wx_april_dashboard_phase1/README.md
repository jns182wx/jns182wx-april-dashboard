# JNS182WX April 2026 Interactive Dashboard - Phase 1

Open `index.html` in a browser from a local web server or host the folder under your WeeWX/nginx web directory.

Because browsers often block local CSV loading from `file://`, use a small local server:

```bash
cd jns182wx_april_dashboard_phase1
python3 -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

Included features:

- Loads the finalized 5-minute April CSV
- Date range filtering
- Variable selection
- 5-minute, hourly, 6-hour quarter, and daily grouping
- Statistic selection
- KPI summary cards
- Main time-series chart
- 6-hour quarter comparison
- Date/hour heatmap
- Wind rose
- Wind u/v vector scatter
- Filtered CSV export

Important wind rule:

Wind direction is vector-averaged, not ordinary degree-averaged.
