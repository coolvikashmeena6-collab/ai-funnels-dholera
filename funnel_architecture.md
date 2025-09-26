# Part 1: The Dholera Real-Estate Funnel Architecture

This document outlines the complete architecture for your automated lead generation and sales funnel.

### Funnel Stages: A Step-by-Step Customer Journey

Here is the logical flow, from a prospect seeing an ad to becoming a qualified lead in your CRM.

1.  **Awareness (Traffic Source):**
    *   **Platform:** Facebook & Instagram Ads.
    *   **Action:** A potential customer in your target audience (e.g., an NRI in Dubai interested in real estate investment) sees a compelling video ad about the Dholera Smart City project. They click the "Learn More" button.

2.  **Interest (Landing Page):**
    *   **Platform:** A dedicated, single-purpose landing page.
    *   **Action:** The prospect lands on a page with a cinematic video, clear benefits of investing in Dholera, and a prominent call-to-action: "Download the Exclusive Project Brochure & Investment Guide."

3.  **Consideration (Lead Capture):**
    *   **Platform:** An embedded form on the landing page.
    *   **Action:** To get the brochure, the prospect fills out the form with their Name, Email, and Phone Number (WhatsApp). They also select their Budget, Location, and Purchase Timeline from dropdown menus.

4.  **Conversion (Automation & Delivery):**
    *   **Platform:** An automation tool (like Zapier).
    *   **Action (Instant & Automated):**
        *   The lead's information is instantly saved to your Google Sheet CRM.
        *   An automated WhatsApp message is sent via AiSensy with a link to the brochure.
        *   The lead is added to an email nurturing sequence.
        *   The prospect is redirected to a "Thank You" page.

5.  **Nurturing & Sales:**
    *   **Platform:** Google Sheets CRM, AiSensy, Email Marketing Tool.
    *   **Action:**
        *   Your sales team uses the segmented data in Google Sheets to prioritize follow-ups.
        *   Automated reminders are sent to unresponsive leads over several days via WhatsApp and email.
        *   The sales team updates the lead status in the Google Sheet as they make contact and move the lead through the sales process.

6.  **Reporting:**
    *   **Platform:** Google Looker Studio.
    *   **Action:** A dashboard automatically pulls data from your Google Sheet and ad platforms to show you real-time metrics like Cost Per Lead (CPL), Conversion Rate, and lead distribution by segment.

---

### Part 2: Recommended Tool Stack (Low-Cost & Effective)

This toolset is designed to be highly effective while keeping costs to an absolute minimum.

| Component | Recommended Tool | Cost | Why this tool? |
| :--- | :--- | :--- | :--- |
| **Landing Page** | **Carrd.co** | ~$19/year | Incredibly simple, mobile-responsive, and perfect for creating a high-converting single-page site. The most cost-effective option on the market. |
| **CRM** | **Google Sheets** | Free | Powerful, universally accessible, and integrates with virtually every other tool. Perfect for your needs. |
| **Automation** | **Zapier** | Free Tier / ~$20/mo | The industry standard for connecting apps without code. The free tier is enough to get started. It will be the "glue" that holds your system together. |
| **WhatsApp** | **AiSensy** | (As per your plan) | You already have this, and it will integrate smoothly via Zapier to send automated messages. |
| **Email Marketing** | **MailerLite** | Free Tier / ~$10/mo | Excellent free plan (up to 1,000 contacts). Simple to use for creating automated email nurturing sequences. |
| **Reporting** | **Google Looker Studio** | Free | Connects directly to Google Sheets to create powerful, automated, and easy-to-understand visual dashboards for your key metrics. |

---

### Part 3: Workflow Diagram (The Automation Glue)

This diagram shows how the automation tool (Zapier) will connect your other systems.

**Trigger: New Form Submission in Carrd**

*   When someone fills out the form on your landing page...

**Action 1: Create Row in Google Sheets**

*   **What it does:** Takes the form data (Name, Email, Phone, Budget, Location, Timeline) and creates a new, perfectly formatted row in your CRM sheet.
*   **Result:** A new lead is logged and segmented automatically.

**Action 2: Send Message via AiSensy**

*   **What it does:** Takes the lead's phone number and name and sends a pre-written template message.
*   **Result:** The lead instantly receives the promised brochure via WhatsApp.

**Action 3: Add Subscriber in MailerLite**

*   **What it does:** Adds the lead's name and email to a specific audience group in MailerLite.
*   **Result:** The automated email nurturing sequence begins for that lead.