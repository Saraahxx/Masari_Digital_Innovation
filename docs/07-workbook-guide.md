# Opportunity Tracker — Workbook Guide

**File:** [Masari_Opportunity_Tracker.xlsx](../artifacts/Masari_Opportunity_Tracker.xlsx)  
**Purpose:** Spreadsheet-based concept demonstration, no live service or provider integration.

## 1. Workbook structure

- **Overview:** editable review date, summary of the sourced sample and tracker activity, and instructions.
- **Programs:** six illustrative public-source program records in standardized fields. Compare rows, consult official URLs and recheck current intake.
- **Tracker:** editable personal planning template with preconfigured status dropdowns and formulas for days remaining and next action. The supplied examples are explicitly fictional, not actual applications.

## 2. How to use

1. Download a private local copy of the workbook. Do not upload personal application activity to the public project repository.
2. On Overview, set the review date to the date on which you are planning. This date controls deadline calculations; it does not update automatically.
3. Review Programs and confirm details on the provider's official site. Source information reflects a desk review as of 31 December 2026, not live availability. A blank deadline means no confirmed date was captured.
4. Replace the clearly marked demo entries on Tracker, selecting Personal as record type for your own private records. Enter a program, status, provider-confirmed deadline (when known) and optional next-step note. Use the prepared input rows. Do not overwrite the calculated fields.
5. Review the calculated deadline indicators. They are planning indicators, not notifications; verify actual closing times with the provider.

## 3. Logic and limitations

| Scenario | Indicator |
| --- | --- |
| Blank deadline on actionable row | Verify deadline |
| Deadline before review date | Deadline passed |
| Deadline on review date | Due today |
| Deadline one to seven days ahead | Due within 7 days |
| Deadline more than seven days ahead | Upcoming |
| Applied, Interview or Closed | No new application action |

The formulas cover the prepared tracker rows only. Dates must be valid Excel date values. The workbook has no automated reminders, personalized recommendation algorithm, official eligibility determination or live updates. Its source fields are manually maintained. Program-page evidence may be incomplete or edition-specific; two sources were available via official search excerpts rather than full page retrieval. Never infer future application dates from historical ones.

The [market analysis](02-market-and-competitive-analysis.md) includes the source register; the [requirements](04-product-requirements.md) describe the proposed future service beyond this demonstration.
