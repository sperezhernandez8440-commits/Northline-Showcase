# Northline · Workforce intelligence

**Sergio Hernandez** · HR operations and manufacturing → software engineering

[![Launch Live Dashboard](launch.svg)](https://sperezhernandez8440-commits.github.io/Northline-Showcase/)

[Open Northline in your browser](https://sperezhernandez8440-commits.github.io/Northline-Showcase/) · Fictional workforce data · No sign-in required

When 131 more employees leave in a year, where should a manager start looking? I built Northline to follow that question from a company-wide trend to a department, then test what a retention program would have to achieve to pay for itself.

## Try the dashboard in one minute

1. Open **Demo guide → View Fremont by department**. Production exits rose from 81 to 149. Compare that change with average headcount.
2. Choose **Demo guide → Explore the cost planner**. At $8,000 per exit, a $50,000 retention program breaks even after seven avoided exits. Change the cost and see how the target moves.

[![Northline dashboard showing the turnover trend, estimated cost and a comparison of California sites](dashboard.png)](https://sperezhernandez8440-commits.github.io/Northline-Showcase/)

[Read my project notes and demo walkthrough](NOTES.md)

## A finding worth investigating

In this **fictional California dataset**, exits increased from 463 to 594. Fremont production accounted for 68 of those 131 additional departures. Staffing in that department increased by only about four people on average. I'd start there and review shift patterns, tenure and exit feedback before suggesting a cause.

| Decision | What Northline does |
| --- | --- |
| Where should we investigate? | Compare consecutive periods by site or department using weighted turnover and absence rates. |
| What would a program have to save? | Change replacement cost, investment and avoided exits to estimate net savings and break-even. |
| How many departures should we plan for? | Compare a linear trend with a rolling average and report error on six later months. |
| How do we explain the recommendation? | Export an executive brief, retrieve handbook excerpts and rehearse follow-up questions. |

## How I built it

React and TypeScript handle the interactive dashboard, local CSV validation, calculations and a five-topic text classifier. The standalone build works offline. A Python service adds shared storage, role checks and audit logging. The public demo runs entirely in the browser with sample data.

```mermaid
flowchart TD
    A[Monthly group totals] --> B[React and TypeScript]
    B --> C[Metrics and forecast]
    C --> D[Executive brief]
    B <-->|Optional shared workspace| E[FastAPI]
    E <--> F[(PostgreSQL or SQLite)]
```

## Testing and limits

Thirteen analytics and import tests and six API tests passed. Browser checks exercised both PostgreSQL and SQLite, including saving and reloading totals. A separate API test confirms a stale save is rejected.

All examples use synthetic records. The app has a single shared workspace and local role keys. A customer deployment needs individual accounts, tenant isolation and a privacy and security review. The project source is private.

© 2026 Sergio Hernandez. All rights reserved.
