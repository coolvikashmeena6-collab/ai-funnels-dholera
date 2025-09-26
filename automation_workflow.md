# Part 1: The Automation Engine (Zapier Workflow)

This guide details the setup for the Zapier workflow that will automate your entire lead funnel.

**The Goal:** When a user submits the form on your Carrd landing page, this "Zap" will automatically:
1.  Add the lead to your Google Sheet CRM.
2.  Send them the brochure instantly via AiSensy WhatsApp.
3.  Add them to your email nurturing sequence in MailerLite.

---

### Part 2: Step-by-Step Zapier Setup

1.  **Log in to Zapier and click "Create Zap".**

2.  **Step 1: The Trigger (Carrd)**
    *   **App:** Search for and select `Carrd`.
    *   **Trigger Event:** Choose `Form Submission`.
    *   **Connect Account:** Connect your Carrd account to Zapier.
    *   **Test Trigger:** Pull in a sample form submission to ensure the connection is working. You should see the data from your form fields (Name, Email, Phone, etc.).

3.  **Step 2: The First Action (Google Sheets)**
    *   **App:** Search for and select `Google Sheets`.
    *   **Action Event:** Choose `Create Spreadsheet Row`.
    *   **Connect Account:** Connect your Google account.
    *   **Setup Action:**
        *   **Drive:** Select the Google Drive where your CRM sheet is saved.
        *   **Spreadsheet:** Select your "Dholera Leads CRM" sheet.
        *   **Worksheet:** Select the primary worksheet (usually "Sheet1").
        *   **Map Fields:** Now, map the data from the Carrd trigger to the correct columns in your sheet.
            *   `Timestamp`: Choose `[zap_meta_human_now]` (Zapier's timestamp).
            *   `Name`: Choose `Name` from the Carrd form data.
            *   `Email`: Choose `Email` from the Carrd form data.
            *   `Phone`: Choose `Phone` from the Carrd form data.
            *   ...and so on for `Budget`, `Location`, and `Timeline`.
    *   **Test Action:** Send a test row to your Google Sheet to confirm it's working perfectly.

4.  **Step 3: The Second Action (AiSensy)**
    *   **App:** Search for and select `AiSensy`.
    *   **Action Event:** Choose `Send Template Message`.
    *   **Connect Account:** Connect your AiSensy account using your API key.
    *   **Setup Action:**
        *   **Campaign Name:** Give it a clear name, like "Dholera Brochure Delivery".
        *   **Mobile Number:** Choose `Phone` from the Carrd form data.
        *   **Username:** Choose `Name` from the Carrd form data.
        *   **Template Name:** Select the pre-approved template you've created in AiSensy for this purpose.
        *   **Template Parameters:** Fill in any variables. For example, if your message says "Hi [1]", you would map the `Name` field from Carrd to this parameter.
    *   **Test Action:** Send a test message to your own WhatsApp number to verify.

5.  **Step 4: The Third Action (MailerLite)**
    *   **App:** Search for and select `MailerLite`.
    *   **Action Event:** Choose `Create/Update Subscriber`.
    *   **Connect Account:** Connect your MailerLite account.
    *   **Setup Action:**
        *   **Group:** Select the MailerLite group you want to add these leads to (e.g., "Dholera Leads").
        *   **Email:** Choose `Email` from the Carrd form data.
        *   **Name:** Choose `Name` from the Carrd form data.
    *   **Test Action:** Send a test subscriber to your MailerLite account.

6.  **Turn on your Zap!** Your funnel is now live and automated.

---

### Part 3: Message & Nurturing Templates

**Template 1: Instant WhatsApp Follow-up (via AiSensy)**

*   **Goal:** Deliver the promised lead magnet instantly.
*   **Message:**
    > Hello [Name],
    >
    > Thank you for your interest in Dholera SIR!
    >
    > As promised, here is your exclusive link to the project brochure and investment guide:
    > `[Your Brochure Link Here]`
    >
    > We will get in touch with you shortly to discuss the best opportunities for you.
    >
    > Best regards,
    > The Dholera Team

---

**Template 2: Automated Nurturing Sequence (for unresponsive leads)**

This sequence should be set up in both AiSensy and MailerLite. It triggers if a lead doesn't respond to your initial outreach.

**Day 2: Follow-up (WhatsApp/Email)**
*   **Subject (Email):** A quick question about your Dholera brochure
*   **Message:**
    > Hi [Name],
    >
    > Just wanted to check if you had a chance to look through the Dholera brochure I sent yesterday?
    >
    > Many of our clients are particularly interested in the government's development plan and the potential for 5-10x returns. Was there any specific section that caught your eye?
    >
    > Let me know if you have any questions!

**Day 4: Value Add (WhatsApp/Email)**
*   **Subject (Email):** The 3 biggest myths about investing in Dholera
*   **Message:**
    > Hi [Name],
    >
    > There's a lot of information out there about Dholera, and it can be confusing.
    >
    > I thought you might find this short article/video helpful where we break down the 3 biggest myths investors have about Dholera SIR.
    >
    > `[Link to a blog post or short video]`
    >
    > The most surprising one for many is Myth #2!
    >
    > Are you free for a quick 10-minute call tomorrow to discuss how you can benefit from this project?

**Day 7: Final Call-to-Action (WhatsApp/Email)**
*   **Subject (Email):** Is a Dholera investment still a priority?
*   **Message:**
    > Hi [Name],
    >
    > I haven't heard back from you, so I'm guessing that either you're busy or investing in Dholera isn't a top priority for you right now.
    >
    > If you're still interested, just reply "YES" and I'll find a time for us to connect. Otherwise, I won't contact you again regarding this.
    >
    > Either way, I wish you the best in your investment journey.
    >
    > Regards,
    > The Dholera Team