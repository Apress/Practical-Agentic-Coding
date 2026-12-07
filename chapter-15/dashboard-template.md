# Measurement Dashboard Template

Use this sheet to record your own numbers. Definitions and reasoning: Chapter 15, Section 15.9.

This is a fill-in version of the Section 15.9 dashboard exercise. The fully worked example is Table 15.18 in the book. It shows the same seven KPIs with example target ranges, action triggers, and owners.

Fill in every column, including the action trigger and the owner.

## Starter rows: the book's seven KPIs

The KPI and data source columns are pre-filled. Set these columns yourself:

- cadence
- target range
- action trigger
- owner

You can also start from the book's examples in Table 15.18 and adapt them to your team.

| KPI | Data source | Cadence | Your target range | Action trigger | Owner (named person) |
|-----|-------------|---------|-------------------|----------------|----------------------|
| Deployment frequency | CI/CD logs | | | | |
| Change failure rate | Incident tracking | | | | |
| MTTR | Incident logs | | | | |
| Memory hit rate | DevMemory logs ([Chapter 9 lab](../chapter-09/)) | | | | |
| Security gate FP rate | Gate logs | | | | |
| Developer satisfaction | Survey | | | | |
| Effective rate per feature | Finance + eng data | | | | |

## Additional rows: your own KPIs

1. Copy this table into your notes, spreadsheet, or wiki.
2. Fill in all six columns on every row. A row without an action trigger or an owner is not done.
3. If the seven KPIs above do not fit your systems, pick candidates from [kpi-quick-reference.md](./kpi-quick-reference.md).

| KPI | Data source | Cadence | Your target range | Action trigger | Owner (named person) |
|-----|-------------|---------|-------------------|----------------|----------------------|
| | | | | | |
| | | | | | |
| | | | | | |
| | | | | | |
| | | | | | |
| | | | | | |
| | | | | | |

Two suggested rows. As of December 7, 2026:

| KPI | Data source | Cadence | Your target range | Action trigger | Owner (named person) |
|-----|-------------|---------|-------------------|----------------|----------------------|
| Deployment rework rate | CI/CD logs + incident tracking | | | | |
| AI spend per active engineer (team total) | Vendor spend report or admin API | Monthly | | Rises with no delivery gain | |

DORA reports five delivery metrics. It renamed MTTR to failed deployment recovery time in 2023 and added a fifth metric, deployment rework rate, in 2024. Rework rate is the share of deployments that are unplanned and follow a production incident. The book prints the four keys. Add the rework row to track instability more closely ([DORA metrics guide](https://dora.dev/guides/dora-metrics/), [how the metrics changed](https://dora.dev/insights/dora-metrics-history/), [Quick Check update](https://dora.dev/insights/quickcheck-updates/)). Why instability matters here: Chapter 15, Section 15.2.

Report AI spend as a team total divided by active engineers. Keep per-person spend private (Chapter 15, Section 15.4).

Set your baseline during Phase 1, the test-first foundation (Chapter 14, Weeks 1-4). Do it before the migration changes anything. Without a baseline, you have no improvement to show.
