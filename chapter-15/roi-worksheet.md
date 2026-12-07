# ROI Worksheet: The Honest Calculation

Use this sheet to record your own numbers. Definitions and reasoning: Chapter 15, Section 15.7.

Complete it BEFORE the pilot. Budget the J-curve valley up front.

The book's quarterly pattern is illustrative. It is not a benchmark. What sets the depth and duration of the valley for your team: Chapter 15, Section 15.7. Readiness scores and migration-phase sequencing: Chapters 13-14.

As of December 7, 2026, DORA publishes an [ROI of AI-assisted Software Development report](https://dora.dev/ai/roi/report/) and an [ROI calculator](https://dora.dev/ai/roi/calculator/). Use them to check your numbers against a second model. Fill in this sheet first, then compare.

## Step 1: Total cost, per quarter

Include every category. Definitions and the rows budgets most often miss: Table 15.10 in the book.

| Cost category | Hint | Often missed? | Q1 | Q2 | Q3 | Q4 |
|---------------|------|---------------|----|----|----|----|
| Tool seats | Per-seat fees | No | | | | |
| Pooled or metered usage | Credit pools, overages, usage credits | Yes | | | | |
| API tokens | Inference spend, all agents | Sometimes | | | | |
| Infrastructure | Memory and coordination stores | Sometimes | | | | |
| Local inference (if used) | Hardware, power, ops time. See Chapter 16, Section 16.2 | Yes | | | | |
| Training time | Multi-quarter ramp, both tracks | Yes | | | | |
| Productivity dip | J-curve valley (Chapter 13) | Yes | | | | |
| Maintenance | Rules, agents, governance tests | Yes | | | | |
| Review overhead | Human review of agent output | Yes | | | | |
| **Total investment** | | | | | | |

Interactive and unattended agent usage are often metered as separate billing streams. If your vendor splits them, give each its own row.

On AWS, the AI Cost Dashboard in Billing and Cost Management splits Bedrock spend by model and IAM principal, which fills the model-inference rows ([AI cost governance](https://aws.amazon.com/aws-cost-management/ai-cost-governance/)).

The Local inference row holds the hardware share, power, and the hours spent running the server. Keep it separate from Infrastructure, which holds the memory and coordination stores. Step 6 below checks whether each moved workload saved anything.

Price vendor cost reports at the rates you actually pay. Some tools estimate at list price by default. As of December 7, 2026, Claude Code reports list price unless an admin sets the `modelPricing` managed setting (v2.1.242 or later, markup from v2.1.271, managed settings only) ([Claude Code costs](https://code.claude.com/docs/en/costs.md#report-spend-at-your-contracted-rates)).

Where the vendor exposes token counts by model, pull them with the same export. As of December 7, 2026, GitHub's AI credit usage endpoints return per-model input, output, image, and cache token counts for usage from December 1, 2026 ([GitHub changelog](https://blog.github.com/changelog/2026-12-02-per-model-token-breakdown-in-the-ai-usage-rest-api/)). Report them as team totals (Chapter 15, Section 15.4).

Check which account each stream bills to. As of December 7, 2026: from December 30, 2026, Copilot code review bills to the organization by default unless you choose Member ([GitHub changelog](https://blog.github.com/changelog/2026-11-25-copilot-code-review-billing-will-default-to-the-organization/)).

## Step 2: Total value, per quarter

Expected timeline for each row: Table 15.11 in the book. Check it before you call a value missing.

| Value category | Hint | Q1 | Q2 | Q3 | Q4 |
|----------------|------|----|----|----|----|
| Velocity improvement | DORA lead time, deploy frequency | | | | |
| Quality improvement | Failure and defect rates | | | | |
| MTTR reduction | Fix and resolution times | | | | |
| Developer satisfaction | Survey scores, flow time | | | | |
| Innovation capacity | Hours moved to design work | | | | |
| **Total return** | | | | | |

## Step 3: The quarterly J-curve view

Expected shape: Table 15.12 and Figure 15.5 in the book.

1. Log your actuals here as each quarter closes.
2. Compare them with the book's shape.

| Quarter | Your investment | Your return | Your cumulative ROI |
|---------|----------------|-------------|---------------------|
| Q1 | | | |
| Q2 | | | |
| Q3 | | | |
| Q4+ | | | |

## Step 4: What the CFO will ask

Answer these six questions before the meeting. Write the answers here. What engineering should bring for each: Table 15.14 in the book.

| CFO question | Hint | Your answer |
|--------------|------|-------------|
| What problem does this solve? | Name the workflows and owners | |
| How will we measure gains? | Baselines, targets, dollar value | |
| How much will we spend? | One budget line, all costs | |
| When does this pay back? | Stage gates on the J-curve | |
| What are the new risks? | Chapter 12 governance summary | |
| When do we scale or shut down? | Exit criteria for the pilot | |

## Step 5: The effective gain check

**Effective gain per feature** = (human hours saved x blended hourly cost) minus (AI token cost + tool amortization + infrastructure allocation + governance overhead)

Apply the three adjustments from Section 15.7 before you present the number.

| Adjustment | Hint | Your value |
|------------|------|------------|
| Raw effective gain per feature | From the formula above | |
| Quality adjustment | Subtract rework from new defects | |
| Learning curve adjustment | Months 1-6 run negative | |
| Capacity reallocation note | Throughput gain or cost saving? | |
| **Adjusted gain** | | |

## Step 6: The local-offload check

Fill in one row per workload you move to a local model. All columns use the quarter, the same period as Step 1. When the moves fit and when they do not: Chapter 16, Section 16.2. Setup steps and what to measure: [local-inference-cost-guide.md](./local-inference-cost-guide.md).

| Workload | Calls per quarter | Hosted token cost avoided | Local inference cost | Quality check (hosted vs local) | Added review or rework hours | Net saving |
|----------|-------------------|---------------------------|----------------------|---------------------------------|------------------------------|-----------|
| Embeddings (Chapter 9) | | | | | | |
| Memory extraction (Chapter 9) | | | | | | |
| Failure classification (Chapter 11) | | | | | | |
| Fast-tier routing (Chapter 4) | | | | | | |
| | | | | | | |

**Net saving per workload** = hosted token cost avoided minus (local inference cost + added review or rework hours x blended hourly cost)

- Hosted token cost avoided: from your provider's usage export for the same calls in the baseline period.
- Local inference cost: the workload's share of the Local inference row in Step 1.
- Quality check: the pass rate on the same task set, for example correct classifications or accepted test drafts. Keep a workload local only when the rate holds.
- In Step 5, AI token cost = hosted token spend after the move + the Local inference row. Count added review or rework hours there once, as fewer human hours saved. Use the net saving column to decide whether to keep a workload local. Do not subtract it from Step 5 again.
