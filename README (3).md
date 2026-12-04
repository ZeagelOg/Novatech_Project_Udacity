# 📊 NovaTech Revenue Intelligence

**One view of marketing, sales and customer support, built in Amazon QuickSight.**

---

## Overview

NovaTech's VP of Revenue, **Sarah Chen**, wants a single view across marketing, sales and customer support. This project covers:

- **Data preparation:** importing three sources into SPICE and building one clean, account-level dataset
- **Dashboard design:** a three-sheet interactive QuickSight dashboard
- **AI-assisted analysis:** testing Quick Chat and Q (natural-language querying), before and after setting up a Topic
- **Reporting:** a written report to the VP with findings and recommendations

## Repository structure

```
novatech-revenue-intelligence/
├── README.md
├── report/
│   └── report_to_sarah_chen.md
├── export/
│   ├── NovaTech_Marketing_Funnel.pdf
│   ├── NovaTech_Sales_Pipeline.pdf
│   └── NovaTech_Customer_Health.pdf
├── logs/
│   ├── verification_log.md
│   ├── q_exploration_log.md
│   └── answer_key.md
├── docs/
│   ├── 01_build_guide.md
│   └── screenshot_checklist.md
└── screenshots/
    ├── data-prep/
    ├── dashboard/
    └── quick-chat/
```

| Path | Contents |
|---|---|
| `report/report_to_sarah_chen.md` | Findings, design rationale, Topic effect, AI vs dashboard |
| `export/` | The three dashboard sheets as PDFs |
| `logs/verification_log.md` | Quick Chat data checks (6 of 7 rows complete) |
| `logs/q_exploration_log.md` | Q before/after-Topic exploration (awaiting captures) |
| `logs/answer_key.md` | Values computed from the raw CSVs, used to judge Q's answers |
| `docs/01_build_guide.md` | Step-by-step build plan |
| `docs/screenshot_checklist.md` | Capture checklist with expected file names |
| `screenshots/data-prep/` | SPICE datasets, type changes, `campaign_roi` field, unified join |
| `screenshots/dashboard/` | Authoring views of the three sheets |
| `screenshots/quick-chat/` | Verification answers against expected values |

## Data model

| Source | Rows | Grain |
|---|---:|---|
| CRM deals | 499 | one deal |
| Marketing campaigns | 2,240 | one lead |
| Support tickets | 3,000 | one ticket |

> **Warning:** joining all three tables directly on `account_id` turns 499 deals into **63,420 rows**, because every table repeats account IDs.

**Fix**

1. Aggregate each source to **one row per account**.
2. Left-join the aggregates onto the CRM account table (the anchor), so all **85 accounts** are kept even with no leads or tickets.
3. Reconcile: won value should total **$707,201**.

**Shared segment:** CRM company size tier. Marketing segment varies within an account, so it filters marketing visuals only.

```
CRM deals (499) ──► CRM account aggregate ──┐
                                            ├─ left join on account_id ─► NovaTech Unified Dataset (85 rows)
Marketing leads (2,240) ─► 1 row/account ───┤
Support tickets (3,000) ─► 1 row/account ───┘
```

## Dashboard

| Sheet | Question it answers | Main visuals |
|---|---|---|
| **Marketing Funnel** | Which channels and campaigns convert, and what do they cost? | Funnel by stage, spend vs attributed revenue, ROI ranking, response rate by channel |
| **Sales Pipeline** | How are deals won and lost? | Deal value by stage, region and product, loss reasons, rep ranking, days to close |
| **Customer Health** | How fast are tickets handled, and who needs attention? | Volume by product area, sentiment, channel, error rate by priority, impact by tier |

**Interactivity:** filter controls (region, industry, deal stage, company size tier, campaign channel, priority) and actions between sheets.

## Headline findings

- ✅ **315 of 499** deals won (**63.1%**), worth **$707,201**.
- ⚠️ Every campaign shows attributed revenue below spend, and that revenue does not reconcile with CRM, so budget decisions should wait for confirmed definitions.
- ⏱️ Critical tickets take about as long to resolve as low-priority ones (median **50.5 h vs 52.9 h**).
- 🚩 **Eight** high-value, high-ticket accounts with above-median negative sentiment hold **18.5%** of won value and merit an account review.

Full detail and recommended actions: [report/report_to_sarah_chen.md](report/report_to_sarah_chen.md)

## Quick Chat verification

Six of seven checks are complete and all pass.

| # | Knowledge base | Question | Expected | Q answered | Result |
|--:|---|---|---|---|:-:|
| 1 | CRM Deals | Total deals | 499 | 499 | ✅ |
| 2 | CRM Deals | Won vs lost | 315 / 184 | 315 / 184 | ✅ |
| 3 | Marketing | Total leads | 2,240 | 2,240 | ✅ |
| 4 | Marketing | Response rate | 27.2% | 27.19% | ✅ |
| 5 | Support | Total tickets | 3,000 | 3,000 | ✅ |
| 6 | Support | Critical tickets | 50 | 50 | ✅ |
| 7 | Reference docs | Accounts and reps | 85 / 30 | pending | ⏳ |

Details: [logs/verification_log.md](logs/verification_log.md)

## Known issues

- [ ] **Figures disagree.** The exported PDFs show spend of **$353.51M**, attributed revenue of **$25.05M** and Direct Mail at a **62.05** response rate. The report and answer key say **$12.36M**, **$1.13M** and **49.0%**. Re-export the dashboard from the current datasets and confirm which is right.
- [ ] **Named visuals missing.** The exports have no *Revenue by Company Size*, *Resolution Time by Priority* or *At-Risk Accounts* visual, which the Q log cross-checks against.
- [ ] **Pending captures.** Q before/after-Topic screenshots, the Reference Documents verification row and the QuickSight dataset cross-check.
- [ ] Dashboard export is three separate PDFs rather than one combined file.

## Limitations

- The three sources cover different date ranges.
- No key links a marketing lead to a CRM deal, so channel-level win rate is unavailable.
- Marketing `Closed Won` is not matched to CRM wins.
- Some deal and ticket IDs repeat across accounts; each row is treated as its own record.
- 150 marketing rows and 204 support rows have no CRM account.
- Results are descriptive: no forecasts or causal claims.

## Tools

Amazon QuickSight · SPICE · Calculated fields · Q Topics · Quick Chat

## Author

**Lisha Bhowmik**, Data Analytics and Reporting Analyst, Kolkata
