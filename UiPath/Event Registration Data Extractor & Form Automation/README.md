# Event Registration Data Extractor & Form Automation

> **Suggested GitHub Repository Names:**
> * `uipath-event-registration-automation` *(Recommended)*
> * `uipath-streamlit-to-msforms-bot`
> * `conference-contacts-rpa-automation`

---

## 📋 Overview

This project is a Robotic Process Automation (RPA) workflow built using **UiPath Studio Web**. It automates the end-to-end process of extracting attendee registration data from a web-based Streamlit application and migrating those records into a Microsoft Forms survey ("Conference Contacts"). 

By securely retrieving credentials from UiPath Orchestrator and utilizing modern UI Automation activities (including AI-powered form filling and pagination handling), this bot eliminates manual data entry and ensures fast, accurate data transfer.

---

## ✨ Key Features

* **Secure Credential Management:** Fetches login credentials securely from UiPath Orchestrator Assets (`Event Registration App Credentials`) using `Get Robot Credential` and `SecureString`.
* **Automated Authentication & State Verification:** Logs into the Streamlit Event Registration portal and uses `Check App State` to verify login success and handle conditional UI prompts.
* **Multi-Page Data Scraping:** Extracts structured attendee information (`Name`, `Company`, `Role`, `Email`, and `Ticket type`) across multiple pages using table extraction with automatic `Next ➡` pagination.
* **AI-Powered Form Filling:** Iterates through the extracted `DataTable` and automatically maps each row's data into the corresponding fields on a Microsoft Form using UiPath's `Fill Form` activity.
* **Continuous Submission Loop:** Submits each entry and clicks `Submit another response` until all extracted conference contacts are processed.

---

## 🛠️ Technologies & Activities Used

* **Platform:** UiPath Studio Web / UiPath Orchestrator
* **Browser:** Google Chrome
* **Key Activities:**
  * `Manual Trigger`
  * `Use Browser` (Modern UI Automation)
  * `Get Robot Credential`
  * `Type Into` (Standard & Secure Text)
  * `Check App State`
  * `Extract Table Data` (with pagination)
  * `For Each Row in Data Table`
  * `Fill Form`
  * `Click`

---

## ⚙️ Prerequisites & Setup

Before running this automation, ensure the following are configured in your UiPath environment:

1. **UiPath Orchestrator Asset:**
   * Create a **Credential** asset named `Event Registration App Credentials ` *(Note: verify trailing space if using the exact XAML configuration, or update the asset name in the workflow)*.
   * Populate it with a valid username and password for the Streamlit registration portal.
2. **Browser & Extensions:**
   * Google Chrome installed with the **UiPath Browser Extension** enabled.
3. **Target Applications:**
   * Access to the source Streamlit app: `https://uipath-registration-app.streamlit.app/`
   * Access to the target Microsoft Form: *Conference Contacts*

---

## 🚀 How It Works

1. **Trigger:** The workflow starts via a `Manual Trigger`.
2. **Login:** Chrome opens the Streamlit Event Registration App. The bot retrieves credentials from Orchestrator, enters the username and password, clicks **Submit**, and verifies the page state.
3. **Data Extraction:** The bot scrapes the attendee table (capturing Name, Company, Role, Email, and Ticket Type) and navigates through all available pages until complete, storing the output in `ExtractedDataTable`.
4. **Form Submission:** Chrome switches to the *Conference Contacts* Microsoft Form. For every row in `ExtractedDataTable`, the bot fills out the form fields, clicks **Submit**, and selects **Submit another response** to process the next attendee.

---

## 👤 Author

**Khaled Salah**