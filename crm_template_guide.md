# Part 1: Your Dholera Lead CRM - Google Sheet Template

This document provides the structure for the Google Sheet that will act as your Customer Relationship Management (CRM) system. This sheet will be the central database for all your leads.

**Instructions:**
1.  Create a new Google Sheet.
2.  Name it "Dholera Leads CRM".
3.  Copy the column headers from the template below and paste them into the first row of your new sheet.

---

### Part 2: CRM Column Structure

These are the exact column headers you should use. The automation we set up later with Zapier will populate the first seven columns (`Timestamp` to `Timeline`) automatically whenever a new lead is submitted. The remaining columns are for your sales team to manage the lead.

| Column Header | Purpose | Data Source |
| :--- | :--- | :--- |
| **Timestamp** | The exact date and time the lead was captured. | Automated (from Zapier) |
| **Name** | Lead's full name. | Automated (from Form) |
| **Email** | Lead's email address. | Automated (from Form) |
| **Phone** | Lead's WhatsApp phone number. | Automated (from Form) |
| **Budget** | The investment budget selected by the lead. | Automated (from Form) |
| **Location** | The geographic location selected by the lead. | Automated (from Form) |
| **Timeline** | The purchase timeline selected by the lead. | Automated (from Form) |
| **Lead Status** | The current stage of the lead in your sales process. | **Manual** (For your team) |
| **Notes** | A space for your team to add comments or notes. | **Manual** (For your team) |
| **Lead Score** | A priority score to identify the hottest leads. | **Formula** (See below) |
| **Source** | The platform the lead came from (e.g., Facebook, Instagram). | Automated (from Ad Platform) |

---

### Part 3: Setting Up Your Sheet for Success

**1. Lead Status Dropdown:**

To keep your data clean, create a dropdown menu for the `Lead Status` column.
*   Select the entire 'H' column (`Lead Status`).
*   Go to `Data` > `Data validation`.
*   For `Criteria`, select `List of items`.
*   Enter the following values, separated by commas: `New, Contacted, Follow-up, Site Visit Scheduled, Negotiation, Closed - Won, Closed - Lost`.
*   Click `Save`.

**2. Lead Score Formula (Automatic Prioritization):**

This formula helps you instantly spot your most valuable leads. A higher score means a higher priority.
*   Click on cell `J2` (the first cell under the `Lead Score` header).
*   Paste the following formula into the formula bar:
    ```excel
    =IF(E2="₹60L - ₹1Cr+", 30, IF(E2="₹30L - ₹60L", 20, 10)) + IF(G2="1-3 Months", 30, IF(G2="3-6 Months", 15, 5)) + IF(F2="NRI", 20, 10)
    ```
*   Press Enter. Now, drag the small blue square at the bottom-right corner of cell `J2` down the column to apply this formula to all new rows.

**How the Lead Score works:**
*   **Budget:** Up to 30 points for the highest budget.
*   **Timeline:** Up to 30 points for the shortest timeline.
*   **Location:** 20 points for NRIs (often higher-intent), 10 for others.

**Example:** An NRI with a ₹1Cr+ budget and a 1-3 month timeline will have a Lead Score of **80** (30+30+20), making them a top priority.

---

### Part 4: CSV Template for Easy Setup

You can also create your sheet by saving the text below as a `.csv` file and importing it into Google Sheets.

```csv
Timestamp,Name,Email,Phone,Budget,Location,Timeline,Lead Status,Notes,Lead Score,Source
```

Your Google Sheet is now ready to be connected to the landing page. It will serve as a powerful, organized, and automated foundation for your sales process.