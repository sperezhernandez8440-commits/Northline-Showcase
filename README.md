# Northline · Workforce intelligence

**Sergio Hernandez** · HR operations and manufacturing → software engineering

When 131 more employees leave in a year, where should a manager start looking? I built Northline to follow that question from a company-wide trend to a department, then test what a retention program would have to achieve to pay for itself.

![Northline dashboard showing the turnover trend, estimated cost and a comparison of California sites](dashboard.png)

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

React and TypeScript handle the interactive dashboard, local CSV validation, calculations and a five-topic text classifier. The standalone build works offline. A Python service adds shared storage, role checks, audit logging and optional AI interview questions.

```mermaid
flowchart TD
    A[Monthly group totals] --> B[React and TypeScript]
    B --> C[Metrics and forecast]
    C --> D[Executive brief]
    B <-->|Optional shared workspace| E[FastAPI]
    E <--> F[(PostgreSQL or SQLite)]
    E -->|Optional synthetic interview case| G[OpenAI API]
```

## Testing and limits

Thirteen analytics and import tests and six API tests passed. Browser checks exercised both PostgreSQL and SQLite, including saving and reloading totals. A separate API test confirms a stale save is rejected. The external AI call was mocked.

I used AI assistance to develop and document this prototype. All examples use synthetic records. The app has a single shared workspace and local role keys. A customer deployment needs individual accounts, tenant isolation and a privacy and security review. The project source is private.

© 2026 Sergio Hernandez. All rights reserved.
