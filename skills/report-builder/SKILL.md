---
name: report-builder
description: "Generates formatted business reports with data analysis, charts, tables, and executive summaries in PDF, HTML, or Excel formats. Use when creating executive reports, monthly performance summaries, project status updates, financial statements, or scheduling automated recurring reports."
metadata:
  slug: report-builder
  category: document-creation
  complexity: complex
  version: "1.0.0"
  author: "ID8Labs"
  triggers: "create report, generate report, build report, make business report, executive summary, monthly report, project status, financial report"
  tags: "reports, business, analytics, data-visualization, summaries"
---

# Report Builder

> Full JavaScript implementations (PDFKit, Chart.js, cron scheduling): see [references/code-examples.md](references/code-examples.md).

## Core Workflows

### Workflow 1: Generate Executive Report
1. Collect data from sources; validate all inputs (reject nulls, check date ranges).
2. Calculate KPIs and determine trend direction (up/down/neutral).
3. Write executive summary: 2-3 sentences highlighting the most important finding and its business impact.
4. Generate visualizations using `chartjs-node-canvas` (bar, line, pie as appropriate).
5. Structure report: cover page → executive summary → KPI cards (2x2 grid) → detailed sections with charts/tables → recommendations → branded footer.
6. Export to PDF via `pdfkit`. **Verify**: output file exists and is > 0 bytes.

### Workflow 2: Monthly Performance Report
1. Query current month, previous month, and same month last year from data source.
2. Calculate MoM and YoY changes: `((current - previous) / previous) * 100`.
3. Generate 6-month revenue trend line chart.
4. Build acquisition channel table: Channel | Customers | Cost | CAC.
5. Auto-generate narrative insights: if revenue MoM < -5%, flag and recommend promotional campaigns.
6. **Verify**: all percentage calculations are finite (guard against division by zero).

### Workflow 3: Project Status Report
1. Calculate completion rate: `completed_tasks / total_tasks * 100`.
2. Assess schedule: `variance_days = expected_completion - original_end`. Negative = ahead, positive = behind.
3. Build milestones table: Milestone | Due Date | Status | Completion %.
4. List risks with impact level and mitigation plan; surface high-impact risks as recommendations.
5. **Verify**: all dates parse correctly; completion percentages are 0-100.

### Workflow 4: Financial Report Generation
1. Extract financial data; calculate ratios (current ratio, debt-to-equity, profit margin).
2. Generate balance sheet, income statement, and cash flow statement sections.
3. Flag variances > 10% with explanations. Add YoY trend charts.
4. Format numbers to accounting standards (parentheses for negatives, thousands separators).

### Workflow 5: Automated Report Scheduling
1. Define schedule with cron expression (e.g., `0 9 1 * *` for 9 AM on 1st of month).
2. On trigger: generate report → email to recipients via `nodemailer` → archive with timestamp → log result.
3. On failure: log error, send failure notification, do not archive partial output.

## Quick Reference

| Action | Command/Trigger |
|--------|-----------------|
| Generate report | "create [report type] for [period]" |
| Executive report | "generate executive summary" |
| Monthly report | "create monthly performance report" |
| Project status | "generate project status report" |
| Add chart | "include [chart type] in report" |
| Schedule report | "automate [report] generation" |
| Custom report | "build custom report with [sections]" |

## Dependencies

- `pdfkit` + `chartjs-node-canvas` — PDF generation and chart rendering
- `node-cron` + `nodemailer` — scheduling and email distribution
- `exceljs` — Excel export
- `handlebars` — report templating

Install: `npm install pdfkit chartjs-node-canvas node-cron nodemailer exceljs handlebars`
