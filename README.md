# Student Grade Management System — n8n Workflows

A complete, production-ready **n8n automation suite** for managing student grades, calculating rankings, generating statistics, and delivering automated HTML reports via email. Built entirely on **Google Sheets** as the data layer and designed for zero-code operation after initial setup.

---

## Table of Contents
1. [Project Overview](#project-overview)
2. [System Architecture](#system-architecture)
3. [Workflows Breakdown](#workflows-breakdown)
4. [Google Sheets Schema](#google-sheets-schema)
5. [Technologies & Nodes Used](#technologies--nodes-used)
6. [Prerequisites](#prerequisites)
7. [Setup & Configuration](#setup--configuration)
8. [Sensitive Placeholders — What to Replace](#sensitive-placeholders--what-to-replace)
9. [How to Import](#how-to-import)
10. [Execution Order](#execution-order)
11. [Grade Mapping Logic](#grade-mapping-logic)
12. [Troubleshooting](#troubleshooting)

---

## Project Overview

This project automates the entire student grade lifecycle:

| Stage | Workflow | Purpose |
|-------|----------|---------|
| **1. Grade Processing** | `1_Student_Grade_Management` | Reads raw student & grade data, computes averages, assigns Pass/Fail status, and maps letter grades. |
| **2. Rankings** | `2_Calculate_Student_Rankings` | Sorts students by average (descending) and writes rank positions back to the Results sheet. |
| **3. Statistics** | `2_Student_Statistics` | Aggregates class-wide metrics (totals, pass/fail counts, highest/lowest/overall averages, honor list). |
| **4. Reporting** | `3_Student_Reports` | Generates a styled HTML report from statistics and emails it automatically. |

**Core Idea:** A teacher or administrator updates two simple sheets (`Student` & `Grades`), clicks three manual triggers in n8n, and receives a full analytics report in their inbox — no manual Excel formulas required.

---

## System Architecture

```
┌─────────────────┐     ┌──────────────────┐
│  Google Sheets  │────▶│  n8n Workflows   │
│  (Data Source)  │     │  (Logic Engine)  │
└─────────────────┘     └──────────────────┘
         │                        │
    ┌────┴────┐                   ▼
 Student   Grades        ┌───────────────┐
 Sheets    Sheet        │  Results      │
                         │  Sheet        │
                         └───────┬───────┘
                                 │
                    ┌────────────┼────────────┐
                    ▼            ▼            ▼
              Rankings    Statistics    HTML Email
              (Update)    (Append)     (Gmail)
```

---

## Workflows Breakdown

### 1. Student Grade Management
**File:** `1_Student_Grade_Management.json`

| Node | Purpose |
|------|---------|
| `Manual Trigger` | Starts execution on demand |
| `Get row(s) in sheet` (×2) | Fetches `Student` and `Grades` sheets |
| `Merge` | Joins both datasets on `Student_ID` |
| `Code (JavaScript)` | Calculates average: `(Math + Python + AI + Database) / 4` |
| `If` | Checks `Average >= 50` → `pass`, else `fail` |
| `Edit Fields` / `Edit Fields1` | Sets `Status` = `pass` / `fail` |
| `Merge1` | Recombines both branches |
| `Switch` | Routes students into 7 grade buckets based on average |
| `Edit Fields2–8` | Assigns letter grades: `+A`, `A`, `+B`, `B`, `C`, `D`, `F` |
| `Merge2` | Recombines all grade branches |
| `Edit Fields9` | Appends `Process_Date` = current timestamp |
| `Append row in sheet` | Writes final record to `Results` sheet |

**Output columns written:** `Student_ID`, `Full_Name`, `Average`, `Status`, `Grade`, `Process_Date`

---

### 2. Calculate Student Rankings
**File:** `2_Calculate_Student_Rankings.json`

| Node | Purpose |
|------|---------|
| `Manual Trigger` | Starts execution |
| `Get row(s) in sheet` | Reads from `Results` |
| `Sort` | Sorts by `Average` descending |
| `Code (JavaScript2)` | Assigns `Rank = index + 1` |
| `Update row in sheet` | Updates each row in `Results`, matched by `Student_ID` |

**Output column updated:** `Rank`

---

### 3. Student Statistics
**File:** `2_Student_Statistics.json`

| Node | Purpose |
|------|---------|
| `Manual Trigger` | Starts execution |
| `Get row(s) in sheet` | Reads from `Results` |
| `Code (JavaScript)` | Computes: Total Students, Passed, Failed, Highest Average, Lowest Average, Overall Average, Honor List (≥90) |
| `Code (JavaScript1)` | Splits statistics object into 6 individual rows for sheet insertion |
| `Append row in sheet` | Writes rows to `Statistics` sheet |

**Output columns written:** `Metric`, `Value`

---

### 4. Student Reports
**File:** `3_Student_Reports.json`

| Node | Purpose |
|------|---------|
| `Manual Trigger` | Starts execution |
| `Get row(s) in sheet` | Reads `Statistics` sheet |
| `Code (JavaScript)` | Builds a plain-text report string |
| `Code (JavaScript1)` | Converts text report into a styled HTML table with CSS |
| `Send a message` (Gmail) | Emails the HTML report |

---

## Google Sheets Schema

Your spreadsheet must contain **4 sheets** with these exact names and headers:

### Sheet 1: `Student`
| Student_ID | Full_Name |
|------------|-----------|
| 101        | Alice Smith |
| 102        | Bob Jones |

### Sheet 2: `Grades`
| Student_ID | Math | Python | AI | Database |
|------------|------|--------|----|----------|
| 101        | 92   | 88     | 95 | 90       |
| 102        | 45   | 60     | 55 | 50       |

### Sheet 3: `Results` (auto-populated by Workflow 1)
| Student_ID | Full_Name | Average | Status | Grade | Rank | Process_Date |
|------------|-----------|---------|--------|-------|------|--------------|

> **Note:** The `Rank` column is populated later by Workflow 2.

### Sheet 4: `Statistics` (auto-populated by Workflow 3)
| Metric | Value |
|--------|-------|
| Total Students | 25 |
| Passed Students | 22 |
| ... | ... |

---

## Technologies & Nodes Used

| Technology / Node | Role |
|-------------------|------|
| **n8n** | Workflow automation engine |
| **Google Sheets API (OAuth2)** | Data persistence & CRUD operations |
| **Gmail API (OAuth2)** | Email delivery |
| **JavaScript (Code Node)** | Custom business logic (averages, rankings, HTML generation) |
| **Merge Node** | Joining datasets |
| **If / Switch Nodes** | Conditional branching (pass/fail, grade mapping) |
| **Sort Node** | Descending sort by average |
| **Set (Edit Fields) Node** | Field assignment & metadata injection |

---

## Prerequisites

1. **n8n instance** (self-hosted or n8n Cloud).
2. **Google Cloud Project** with Google Sheets API & Gmail API enabled.
3. **OAuth2 Credentials** configured in n8n for:
   - Google Sheets
   - Gmail
4. A **Google Spreadsheet** with the 4 sheets described above.

---

## Setup & Configuration

### Step 1: Prepare Google Sheets
Create a new Google Spreadsheet and add the 4 sheets (`Student`, `Grades`, `Results`, `Statistics`) with the exact headers listed in the schema section.

### Step 2: Configure n8n Credentials
1. Go to **Settings → Credentials** in n8n.
2. Create **Google Sheets OAuth2 API** credentials.
3. Create **Gmail OAuth2 API** credentials.
4. Complete OAuth consent and obtain refresh tokens.

### Step 3: Import Workflows
See [How to Import](#how-to-import) below.

### Step 4: Replace Placeholders
After importing, update all placeholder values as described in the next section.

---

## Sensitive Placeholders — What to Replace

The workflow files contain placeholder strings that **must** be replaced with your actual values before running.

| Placeholder | What It Is | Where to Find It | Used In |
|-------------|-----------|------------------|---------|
| `YOUR_GOOGLE_SHEET_ID` | The unique ID of your Google Spreadsheet | URL: `https://docs.google.com/spreadsheets/d/`**`YOUR_GOOGLE_SHEET_ID`**`/edit` | All Google Sheets nodes across all 4 workflows |
| `YOUR_GOOGLE_SHEETS_CREDENTIAL_ID` | n8n internal credential ID for Google Sheets | n8n Credentials page → Google Sheets OAuth2 API | All Google Sheets nodes |
| `YOUR_GMAIL_CREDENTIAL_ID` | n8n internal credential ID for Gmail | n8n Credentials page → Gmail OAuth2 API | Workflow 4 (`3_Student_Reports`) |
| `YOUR_EMAIL@example.com` | Destination email address for reports | Your own email | Workflow 4 → `Send a message` node |

### How to Replace in n8n
1. Open each imported workflow.
2. Click every **Google Sheets** node → select your real spreadsheet from the dropdown (this auto-fills `documentId` and `sheetName`).
3. Click every **Gmail** node → select your credential and enter the target email.
4. Alternatively, switch nodes to **JSON view** and perform a find-and-replace on the raw JSON if editing externally.

---

## How to Import

### Method A: n8n UI (Recommended)
1. Open your n8n editor.
2. Click **Workflows** → **Import from File** (or **Import from URL**).
3. Select each `.json` file:
   - `1_Student_Grade_Management.json`
   - `2_Calculate_Student_Rankings.json`
   - `2_Student_Statistics.json`
   - `3_Student_Reports.json`
4. n8n will create 4 separate workflows. Rename them if desired.
5. Configure credentials and placeholders as described above.

### Method B: CLI / API
If running n8n via Docker or server:
```bash
# Example using n8n CLI (if available)
n8n import:workflow --input=1_Student_Grade_Management.json
n8n import:workflow --input=2_Calculate_Student_Rankings.json
n8n import:workflow --input=2_Student_Statistics.json
n8n import:workflow --input=3_Student_Reports.json
```

---

## Execution Order

To process a new batch of students correctly, run workflows in this sequence:

```
1. Student Grade Management  →  Populates Results
2. Calculate Student Rankings →  Updates Rank in Results
3. Student Statistics        →  Populates Statistics
4. Student Reports           →  Emails the HTML report
```

> **Tip:** You can chain these into a single master workflow using the **Execute Workflow** node if you want full automation.

---

## Grade Mapping Logic

| Average Range | Grade | Description |
|---------------|-------|-------------|
| ≥ 95 | `+A` | Exceptional |
| ≥ 90 | `A` | Excellent |
| ≥ 85 | `+B` | Very Good |
| ≥ 80 | `B` | Good |
| ≥ 70 | `C` | Satisfactory |
| ≥ 60 | `D` | Passing |
| ≤ 50 | `F` | Failing |

**Pass/Fail Threshold:** `Average >= 50` = `pass`, otherwise `fail`.

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `Cannot find sheet` | Verify the sheet names (`Student`, `Grades`, `Results`, `Statistics`) match exactly, including case. |
| `OAuth2 error` | Reconnect your Google/Gmail credentials in n8n settings. Ensure the APIs are enabled in Google Cloud Console. |
| `Merge node empty` | Confirm `Student_ID` values exist and match exactly in both `Student` and `Grades` sheets. |
| `Rank not updating` | Run Workflow 1 first to populate `Results`, then Workflow 2. |
| `Email not sending` | Check Gmail credential scopes include `https://www.googleapis.com/auth/gmail.send`. Verify the recipient email is valid. |
| `Grade mapping seems off` | The Switch node evaluates rules top-to-bottom. Ensure no averages fall into gaps (the current logic uses `gte` thresholds correctly). |

---

## License & Attribution

This workflow suite is provided as-is for educational and administrative automation purposes. Modify and extend freely to match your institution's grading policy.

**Built with:** n8n · Google Sheets · Gmail · JavaScript
