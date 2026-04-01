# Engineering Project Tracker
### A complete project management workbook for engineering teams — built for Google Sheets and Excel

---

## Overview

The **Engineering Project Tracker** is a structured, formula-driven spreadsheet workbook designed to give engineering teams, project managers, CTOs, and technical leads full visibility into every active project — from pre-kickoff requirements all the way through deployment and handover.

It was built with three audiences in mind:

- **CTO / Technical Lead** — wants a fast, honest snapshot of what's in flight, what's blocked, and whether each project is ready to start
- **Project Manager** — needs a single place to track requirements, team assignments, risks, and weekly updates per project
- **Engineers** — need a clear checklist of what "done" means at every stage, with a simple dropdown to mark progress

---

## Quick Start

### Loading into Google Sheets

1. Go to [sheets.google.com](https://sheets.google.com)
2. Click **File → Import → Upload**
3. Select `Engineering_Tracker_FINAL.xlsx`
4. Choose **"Replace spreadsheet"** and click **Import data**
5. All formatting, formulas, dropdowns, and conditional formatting carry over automatically

### Loading into Excel

Open the `.xlsx` file directly — no additional setup needed.

> **Tip:** When opening in Excel for the first time, click **"Enable Editing"** and **"Enable Content"** if prompted, so formulas calculate correctly.

---

## Workbook Structure — 13 Sheets

| # | Sheet | Purpose |
|---|-------|---------|
| 1 | 🏠 Cover | Welcome page, cluster overview, full team directory |
| 2 | 📊 Dashboard | Executive snapshot — all projects with live KPIs and progress bars |
| 3 | ✅ Stage Matrix | Side-by-side lifecycle checklist across all projects |
| 4 | 📋 Kickoff Template | **Reusable blank template** — copy this for every new project |
| 5 | 🚀 P1 Kickoff | Pre-kickoff checklist for MLS Integration |
| 6 | 🚀 P2 Kickoff | Pre-kickoff checklist for AI Chatbot |
| 7 | 🚀 P3 Kickoff | Pre-kickoff checklist for Recommendation System |
| 8 | 📊 Kickoff Summary | CTO-view: completion % across all kickoff sections |
| 9 | 📈 Charts | Bar chart, pie chart, and stage-by-stage stacked chart |
| 10 | 🏗️ P1 — Homex MLS | Full detail sheet: background, team, risks, next steps |
| 11 | 💬 P2 — AI Chatbot | Full detail sheet: background, team, risks, next steps |
| 12 | 🎯 P3 — Recsys | Full detail sheet: background, team, risks, next steps |
| 13 | ➕ New Project Template | Step-by-step guide + blank fields for adding new projects |

---

## Sheet-by-Sheet Usage Guide

---

### 🏠 Cover

The Cover sheet is your starting point. It shows:

- All project clusters and the projects within each one
- A live status pill per project (Active / Planning / etc.)
- The full core team directory with roles and responsibilities

**What to fill in:** Replace all `[Name]` and `[email@company.com]` placeholders with real team members. This is the single source of truth for who is on the team.

---

### 📊 Dashboard

The Dashboard is designed for weekly status meetings and CTO reviews. It shows every project on one screen.

**Live elements:**
- The **Progress** column uses `REPT("█"...)` formulas that read directly from the Stage Matrix — update a stage status and the bar updates automatically
- The **KPI strip** at the top (Total, Active, Planning, Complete, Open Risks) recalculates using `COUNTIF` across all project rows

**Dropdown columns:**

| Column | Options |
|--------|---------|
| Priority | `P1 – HIGH` · `P2 – MED` · `P3 – LOW` · `P4 – INFO` |
| Status | `🟢 Active` · `🟡 Planning` · `🔴 On Hold` · `✅ Completed` · `❌ Cancelled` · `🔵 In Review` |
| Risk Level | `High` · `Medium` · `Low` · `None` |

**Conditional formatting:** Status and priority cells auto-colour the moment you pick from the dropdown — no manual formatting needed.

**How to add a project row:**
1. Copy an existing project row (e.g. row 14)
2. Paste it below the last project in its cluster
3. Update the values — formulas will carry over

---

### ✅ Stage Matrix

The Stage Matrix is the backbone of the tracker. It shows every project side-by-side against 9 standard lifecycle stages, with individual checklist items as rows.

**9 stages tracked:**

1. Requirements Analysis
2. Technical Discovery
3. Architecture & Design
4. Environment Setup
5. Development — API / Core Layer
6. Development — Data Pipeline
7. Testing & QA
8. Deployment
9. Handover & Documentation

**How to use it:**
- Click any coloured cell in columns D, E, or F (the project columns)
- A dropdown arrow appears — pick a status
- The stage header row summary (e.g. `3/5 (60%)`) updates automatically
- The overall completion row at the bottom recalculates

**Dropdown options for all stage cells:**

| Value | Meaning |
|-------|---------|
| `✅ Complete` | This item is fully done |
| `🔄 In Progress` | Work has started but is not done |
| `⬜ Not Started` | Not yet begun |
| `🔴 Blocked` | Cannot proceed — blocker exists |
| `⏭ Skipped` | Not applicable to this project |

**Adding a new project column:**
1. Insert a column to the right of the last project column (column F)
2. Copy the header row cells from an existing project column
3. Fill in checklist statuses using the dropdown
4. Update the column header with the new project name

---

### 📋 Kickoff Template ← Start here for every new project

This is the **universal reusable template**. Every new project must complete this checklist before engineering begins.

**How to use it for a new project:**

1. Right-click the **📋 Kickoff Template** tab
2. Select **Move or Copy**
3. Tick **"Create a copy"**
4. Click **OK**
5. Rename the new tab (e.g. `🚀 P4 Kickoff`)
6. Fill in every **yellow cell** from top to bottom
7. Use the status dropdowns to track progress as requirements are met

**5 sections that must be completed before kickoff:**

| Section | What it covers |
|---------|---------------|
| **A — Business Requirements** | Why the project exists, who the customers are, KPIs, scope, budget, compliance |
| **B — Technical Requirements** | APIs, auth flows, data schema, security, scalability, error handling |
| **C — Team & Resource Readiness** | Sub-team assigned, RACI documented, environments set up, tool access granted |
| **D — Architecture & Design** | System diagram reviewed, tech stack ADR written, CI/CD planned, monitoring designed |
| **E — Risk & Governance** | Risk register created, mitigation plans written, CTO sign-off on timeline, DoD written |

**Section F — Sign-offs:** All five approvers must mark their row as `✅ Approved` before the kickoff meeting is scheduled.

**The GO / NO-GO verdict** at the bottom is a live formula:

| Score | Verdict |
|-------|---------|
| ≥ 90% + all sign-offs | 🟢 GO — Ready to kick off |
| 70 – 89% | 🟡 CONDITIONAL GO — Present gaps to CTO first |
| < 70% | 🔴 NO-GO — Significant gaps, do not start engineering |

**Overdue highlighting:** If a due date cell contains a real date that has passed and the status is not complete, the row will highlight in red automatically.

---

### 🚀 P1 / P2 / P3 Kickoff Sheets

These are pre-filled versions of the Kickoff Template for the three existing projects. They follow the same structure and all section scores are live formulas.

Each sheet is **specific to its project** — it has the project's own sub-team table, project-specific requirement descriptions, and tailored acceptance criteria.

**To update a kickoff sheet:**
1. Scroll to the relevant section (A through E)
2. Click the Status cell in column F for any requirement
3. Pick from the dropdown — the section score and overall verdict update instantly
4. Fill in the Notes column (column G/H) with any context or links
5. When a sign-off is obtained, update the approver's row in **Section F** to `✅ Approved`

---

### 📊 Kickoff Summary

A single-page CTO view showing completion % for each section across all projects. Designed for a weekly leadership update — one sheet, no scrolling.

The verdict column shows 🟢 / 🟡 / 🔴 per section so the CTO can instantly see which projects have gaps and which sections are holding things up.

---

### 📈 Charts

Three auto-built charts:

1. **Project Completion %** — clustered bar chart showing each project's overall progress
2. **Status Distribution** — pie chart showing Active / Planning / Completed split
3. **Stage Completion by Project** — stacked bar chart showing how far along each stage is per project

The charts read from a small data table in rows 6–15 of this sheet. To update the charts, update the completion percentages in that data table, or wire them to live formulas pulling from the Stage Matrix.

---

### 🏗️ 💬 🎯 Project Detail Sheets

Each project has its own dedicated detail sheet covering:

- **Project overview** — vendor, owner, team, tech stack, timeline, budget
- **Background** — written explanation of why the project exists (readable by anyone new to the project)
- **Team responsibilities** — role, name, responsibility, contact, department
- **Lifecycle stage checklist** — compact view of all 9 stages with status dropdowns
- **Risks & blockers** — severity, impact, mitigation, owner, and status dropdowns
- **Next steps** — action, owner, due date, priority
- **Weekly update log** — running log with date and update author

**Dropdowns on project detail sheets:**

| Column | Options |
|--------|---------|
| Stage status | `✅ Complete` · `🔄 In Progress` · `⬜ Not Started` · `🔴 Blocked` · `⏭ Skipped` |
| Risk severity | `High` · `Medium` · `Low` · `None` |
| Risk mitigation status | `🔴 Blocking` · `🔄 In Progress` · `⬜ Pending` · `Under Review` · `✅ Resolved` |
| Next steps priority | `High` · `Medium` · `Low` |

---

### ➕ New Project Template

A fill-in-the-blank guide for adding a new project to the workbook. Contains:

- Step-by-step instructions for adding the project to all relevant sheets
- All required fields with yellow placeholder cells
- Instructions for adding the project to the Stage Matrix, Dashboard, and cluster groupings

---

## Adding a New Project — Step by Step

1. **Copy the Kickoff Template** — right-click `📋 Kickoff Template` → Move or Copy → Create a copy → rename it (e.g. `🚀 P4 Kickoff`)
2. **Fill in the Kickoff sheet** — complete all yellow cells, update the sub-team table, set requirement statuses
3. **Add a row to the Dashboard** — copy an existing project row, paste below the last project in the correct cluster, update all fields
4. **Add a column to the Stage Matrix** — insert a column after column F, copy header cells from an existing project column, fill in statuses
5. **Create a project detail sheet** — copy one of the existing project detail sheets, rename it, update all fields
6. **Add to the Cover** — add the project to the cluster section on the Cover sheet
7. **Update the Kickoff Summary** — add a new section block for the new project

---

## Colour Coding Reference

### Status colours (auto-applied by conditional formatting)

| Colour | Status values |
|--------|--------------|
| 🟢 Green | `✅ Complete` · `✅ Yes — Done` · `✅ Approved` · `✅ Completed` · `🟢 Active` |
| 🟡 Amber | `🔄 In Progress` · `🟡 Planning` · `⏳ Pending` |
| 🔴 Red | `🔴 Blocked` · `🔴 Blocking` · `🔴 On Hold` · `❌ Rejected` · `❌ Cancelled` |
| ⬜ Slate | `⬜ Not Yet` · `⬜ Not Started` · `⬜ Open` |
| 🟣 Purple | `⏭ Skipped` · `N/A — Not Required` |
| 🔵 Blue | `🔄 In Review` · `Under Review` |

### Priority colours

| Colour | Priority |
|--------|---------|
| Red background | `P1 – HIGH` |
| Amber background | `P2 – MED` |
| Green background | `P3 – LOW` |
| Blue background | `P4 – INFO` |

### Sheet tab colours

| Colour | Meaning |
|--------|---------|
| Dark navy | Cover |
| Teal | Dashboard, P1 sheets |
| Green | Stage Matrix, P2 sheets |
| Gold/Amber | Kickoff Template, P3 sheets |
| Purple | Kickoff Summary |
| Blue | Charts |
| Slate | New Project Template |

---

## Formula Reference

The workbook uses standard Excel / Google Sheets formulas — no macros or scripts required.

| Formula | Used in | Purpose |
|---------|---------|---------|
| `COUNTIF(range, "✅ Yes — Done")` | Kickoff sheets | Counts completed requirements per section |
| `IFERROR(COUNTIF(...)/total*100, 0)` | Kickoff sheets, Stage Matrix | Calculates % completion, safely handles empty ranges |
| `REPT("█", ROUND(pct/5, 0))` | Dashboard | Builds visual progress bar from live percentage |
| `IF(score>=90, "🟢 GO", IF(...))` | Kickoff verdict rows | Shows GO / CONDITIONAL / NO-GO verdict |
| `COUNTA(B14, B18, B19)` | Dashboard KPI strip | Counts total active project rows |
| `AND(ISNUMBER(date), date<TODAY(), status<>"✅")` | Overdue CF rule | Flags past-due items not yet complete |

---

## Maintenance Guide

### Weekly update routine (15 minutes)

1. Open the **🚀 Kickoff sheet** for each active project
2. Update any requirement statuses that have changed — section scores update automatically
3. Add a row to the **Weekly Update Log** with this week's progress notes
4. Open the **✅ Stage Matrix** — update any stage checklist items that have moved forward
5. Check the **📊 Dashboard** — progress bars and KPIs will have updated automatically
6. Review the **📊 Kickoff Summary** for the CTO — verify the verdict rows are accurate

### Before a CTO presentation

1. Verify all status dropdowns are current (nothing stuck on old values)
2. Check the Dashboard KPI strip — Total / Active / Planning counts should match reality
3. Review the Kickoff Summary — ensure GO/NO-GO verdicts are accurate
4. Check for any red overdue rows on kickoff sheets and resolve or explain them
5. Update the "CTO NOTE" row at the bottom of the Dashboard with this week's key message

### When a project is completed

1. On the Dashboard, change the project's Status dropdown to `✅ Completed`
2. Update the final stage rows in the Stage Matrix to `✅ Complete`
3. Fill in the Handover & Documentation section on the project detail sheet
4. Archive the project's kickoff sheet by adding `[ARCHIVED]` to the tab name

---

## Cluster System

Projects are grouped into **clusters** (categories) so the workbook can scale to hundreds of projects without becoming unnavigable.

**Current clusters:**

| Cluster | Description |
|---------|-------------|
| 🏠 Real Estate & Data | MLS integrations, property data pipelines, real estate platform features |
| 🤖 AI & Machine Learning | Chatbots, recommendation systems, ML models, AI-powered features |

**To add a new cluster:**
1. On the Dashboard, insert a new cluster header row (copy an existing one, update the text and colour)
2. Add a column header row and project rows below it
3. On the Cover sheet, add a new cluster card block
4. Use a new colour from the palette so the cluster is visually distinct

---

## Keyboard Shortcuts (Google Sheets)

| Action | Shortcut |
|--------|---------|
| Open dropdown in selected cell | `Alt + ↓` (Windows) · `Option + ↓` (Mac) |
| Move to next sheet | `Ctrl + Page Down` |
| Move to previous sheet | `Ctrl + Page Up` |
| Find text across sheets | `Ctrl + H` |
| Jump to a specific cell | `Ctrl + G` |
| Insert today's date | `Ctrl + ;` |
| Freeze / unfreeze panes | View → Freeze |

---

## Troubleshooting

**Formulas show `#REF!` or `#NAME?`**
This can happen if rows are deleted that formulas reference. Do not delete stage checklist rows — hide them instead if you want to collapse a section.

**Dropdown arrow is not visible**
In Google Sheets, click the cell and the arrow appears on the right edge. In Excel, the arrow is always visible when the cell is selected.

**Conditional formatting colours are not showing**
In Google Sheets, conditional formatting from `.xlsx` files works correctly but may need a manual trigger. Click **Format → Conditional formatting** on any affected sheet and click **Done** to force a refresh.

**Progress bar on Dashboard is not updating**
The bar formula reads from the Stage Matrix. Make sure you are updating status cells in the Stage Matrix (columns D, E, F) and not just on the project detail sheets — they are separate records.

**Section score shows 0% even after marking items complete**
Check that the status value exactly matches the formula string `✅ Yes — Done` including the em dash. Using a regular hyphen `-` instead of an em dash `—` will cause a mismatch.

**Overdue highlighting is not triggering**
Due date cells must contain a real date value (not text like "April 7, 2026"). Enter dates in a format Google Sheets / Excel recognises as a date, or use `Ctrl + ;` to insert today's date and edit from there.

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| v1 | Mar 2026 | Initial dashboard + 3 project sheets |
| v2 | Mar 2026 | Added Charts, stage matrix, cluster system |
| v3 | Apr 2026 | Added per-project kickoff sheets, missing info tracker |
| v4 | Apr 2026 | Added dropdowns on all status/priority columns |
| v5 | Apr 2026 | Replaced missing info sheet with Kickoff Template + per-project sheets |
| v6 | Apr 2026 | Added universal reusable Kickoff Template (Section 0 through F) |
| FINAL | Apr 2026 | Google Sheets compatibility fixes + 4 quick wins: live formulas, conditional formatting, overdue highlighting, live stage matrix summaries |

---

## File Details

| Property | Value |
|----------|-------|
| Filename | `Engineering_Tracker_FINAL.xlsx` |
| Format | `.xlsx` (Excel Open XML) — compatible with Google Sheets and Excel |
| Sheets | 13 |
| Total formulas | 90 |
| Dropdown menus | 45+ across all sheets |
| Conditional formatting rules | 29 rule-sets |
| Font | Arial throughout (renders consistently in Google Sheets) |
| Last updated | April 2026 |

---

*Built for the Engineering Team · Maintained by the Project Manager · Questions → raise in the team Slack channel*
