# Part 1: The Performance Dashboard (Google Looker Studio)

This guide explains how to build a simple, powerful dashboard to visualize your key marketing and sales metrics. This will help you understand what's working, what isn't, and where your best leads are coming from.

---

### Part 2: Step-by-Step Dashboard Setup

**1. Go to Google Looker Studio and Create a New Data Source.**
*   Go to `lookerstudio.google.com`.
*   Click `Create` > `Data Source`.
*   Select `Google Sheets`.
*   Authorize access to your Google Drive.
*   Find and select your "Dholera Leads CRM" spreadsheet.
*   Choose the correct worksheet (e.g., "Sheet1").
*   Make sure "Use first row as headers" is checked.
*   In the top right, click `Connect`.

**2. Configure Your Data Fields.**
*   Looker Studio will show you all the columns from your sheet.
*   Ensure each field has the correct `Type`. For example:
    *   `Timestamp` should be `Date & Time`.
    *   `Name`, `Email`, `Phone`, etc., should be `Text`.
    *   `Lead Score` should be `Number`.
*   Click `Create Report` in the top right. Looker Studio will now take you to the report canvas.

---

### Part 3: Building Your Dashboard - Widgets and Charts

Arrange these widgets on your canvas to create a clear, at-a-glance view of your funnel.

**Widget 1: Scorecards (The Big Numbers)**
*   **Goal:** Show your most important top-level metrics.
*   **How:**
    1.  Go to `Add a chart` > `Scorecard`.
    2.  Place it at the top of your report.
    3.  In the `Metric` section of the setup pane on the right, select `Record Count`. This will count every row in your sheet.
    4.  Rename the scorecard to "Total Leads".
*   **Create more scorecards for:**
    *   **Cost Per Lead (CPL):** This requires a calculated field.
        1.  Click `Add a field` in the data source panel.
        2.  Name it "Total Ad Spend" and enter your total monthly ad budget (e.g., `50000`).
        3.  Create another calculated field named "Cost Per Lead".
        4.  Use the formula: `Total Ad Spend / Record Count`.
        5.  Now, create a scorecard using this new "Cost Per Lead" metric.
    *   **Conversion Rate:** If you track ad clicks, you can create a metric for `(Record Count / Ad Clicks)`.

**Widget 2: Lead Segmentation (Pie Charts)**
*   **Goal:** Understand the composition of your leads.
*   **How:**
    1.  Go to `Add a chart` > `Pie chart`.
    2.  In the `Dimension` field, select `Budget`.
    3.  In the `Metric` field, select `Record Count`.
    4.  Title the chart "Leads by Budget".
*   **Create more pie charts for:**
    *   `Leads by Location` (Dimension: `Location`)
    *   `Leads by Timeline` (Dimension: `Timeline`)

**Widget 3: Leads Over Time (Time Series Chart)**
*   **Goal:** Track your lead generation momentum.
*   **How:**
    1.  Go to `Add a chart` > `Time series chart`.
    2.  **Dimension:** `Timestamp` (make sure it's set to show by date).
    3.  **Metric:** `Record Count`.
    4.  Title the chart "Daily Lead Volume".

**Widget 4: The Lead Table (Detailed View)**
*   **Goal:** See your latest leads and their status directly in the dashboard.
*   **How:**
    1.  Go to `Add a chart` > `Table`.
    2.  **Dimensions:** Add `Timestamp`, `Name`, `Lead Status`, and `Lead Score`.
    3.  **Metric:** You don't need a separate metric, but you can add one if desired.
    4.  **Sort:** Sort by `Timestamp` in `Descending` order to show the newest leads first.

---

### Part 4: Making Your Dashboard Interactive

**Add a Date Range Control.**
*   This is the most important control.
*   Go to `Add a control` > `Date range control`.
*   Place it at the top of your report.
*   Now, you and your team can filter the entire dashboard to see performance for specific periods (e.g., "Last 7 Days", "This Month").

Your final dashboard will be a dynamic, single source of truth for your marketing efforts. It will automatically update as new leads are added to your Google Sheet, giving you real-time insights into your CPL, conversion rates, and overall ROI.