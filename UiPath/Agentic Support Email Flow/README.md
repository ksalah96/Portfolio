# Agentic Support Email Flow (UiPath Maestro + AI Agent + RPA)

An end-to-end agentic automation solution built with **UiPath Maestro**, **UiPath AI Agents**, and **UiPath Studio (RPA)**. This project monitors a customer support email inbox for a bank (*CommonCents Bank*), uses an AI Agent to evaluate and answer routine inquiries, and seamlessly escalates complex or out-of-scope requests to a human agent via **UiPath Action Center** (Human-in-the-Loop).

## 🏗️ Architecture & Workflow

The process is orchestrated by **UiPath Maestro**, which loops through unread emails until the inbox is cleared:

```
[Start Event]
      │
      ▼
[Get Emails (RPA)] ◄───────────────────────────────────┐
      │                                                │
      ├── (out_MoreEmails == false) ──► [End Event]    │
      │                                                │
      ▼ (out_MoreEmails == true)                       │
[Email Answering Agent (AI)]                           │
      │                                                │
      ▼                                                │
{Human or not?}                                        │
      │                                                │
      ├── (Default / Answered by AI) ──────────────────┤
      │                                                │
      ▼ (Response == "HUMAN")                          │
[Human in the loop (RPA + Action Center)] ─────────────┘

```

1. **Fetch Emails:** The RPA workflow checks the `Inbox\Bank Support` folder in Outlook Desktop for the newest unread email, marks it as read, and returns the body.

2. **AI Triage & Response:** The email body is passed to the **Email Answering Agent**. If the inquiry is about contact details or the physical address, the agent generates a polite, personalized reply. Otherwise, it outputs `HUMAN`.

3. **Decision Gateway:** Maestro checks the agent's response.

   * If answered by the AI, the loop immediately checks for the next unread email.

   * If the response is `HUMAN`, it triggers the Human-in-the-Loop RPA workflow.

4. **Human Escalation:** A Form Task is created and assigned in **UiPath Action Center**, displaying the email body so a human operator can submit the appropriate response. Once completed, the workflow resumes and loops back to check for more emails.

## 🧩 Component Details

### 1. Maestro Process Orchestration (UiPath Maestro)

* **Role:** Central orchestrator managing variables, Orchestrator bindings, and conditional routing.

* **Key Variables:**

  * `out_MoreEmails` (`Boolean`): Determines whether to continue the loop or end the process.

  * `out_EmailBody` (`String`): Passes the email content from the RPA bot to the AI Agent and Action Center.

  * `Response` (`String`): Output from the AI Agent used in the exclusive gateway (`=vars.response == "HUMAN"`).

  * `out_Response` (`String`): Final response captured from the human operator.

* **Orchestrator Bindings:** Linked to `Get.Email`, `Email Answering Agent`, and `Human.Mail.Response`.

### 2. Email Answering Agent (UiPath AI Agent)

* **Role:** Low-code AI Agent (`targetRuntime: pythonAgent`) configured to handle customer support inquiries.

* **Model Settings:**

  * Model: `gpt-5.6-terra`

  * Temperature: `0` (deterministic, strictly following instructions)

  * Max Tokens: `128000`

* **Input / Output Schema:**

  * Input: `Body` (`String`)

  * Output: `Response` (`String`)

* **Knowledge & Rules:**

  * **Allowed topics:** Bank contact info (`12345678` / `support@commoncentsbank.com`) and physical address (`Broadway 147, New York, USA`).

  * **Fallback:** Strictly outputs `HUMAN` for any other topic (e.g., loan requests).

### 3. Get Email Workflow (UiPath Desktop RPA)

* **Role:** Reads incoming support emails from **Outlook Desktop**.

* **Activity:** `Get Outlook Desktop Mail Messages`

  * Mail Folder: `Inbox\Bank Support`

  * Filter: Only unread messages (`Top = 1`, `OrderByDate = NewestFirst`, `MarkAsRead = True`).

* **Output Arguments:**

  * `out_EmailBody` (`String`): Body of the fetched email.

  * `out_MoreEmails` (`Boolean`): `True` if 1 email was retrieved, `False` otherwise.

### 4. Human Mail Response Workflow (UiPath Desktop RPA)

* **Role:** Handles escalations via **UiPath Action Center** (`UiPath.Persistence.Activities`).

* **Key Activities:**

  * `Create Form Task`: Creates a high-priority task in the `Support Emails` task catalog with a read-only `EmailBody` field, an editable `Response` field, and a `Submit` button.

  * `Assign Tasks`: Assigns the task to a single user.

  * `Wait for Form Task and Resume`: Pauses execution until the human submits the response.

* **Arguments:**

  * `in_EmailBody` (`InArgument<String>`)

  * `out_Response` (`OutArgument<String>`)

## ⚙️ Prerequisites & Setup

1. **UiPath Platform:**

   * UiPath Studio Desktop (for the RPA workflows).

   * UiPath Studio Web / Maestro & Agents enabled in your Automation Cloud tenant.

   * UiPath Orchestrator & Action Center configured.

2. **Outlook Desktop:**

   * Ensure Outlook Desktop is installed, logged in, and contains the `Inbox\Bank Support` folder.

3. **Update Hardcoded Values Before Publishing:**

   * In the **Get Email** workflow: Update the `Account` property in `Get Outlook Desktop Mail Messages` to your target email address.

   * In the **Human Mail Response** workflow:

     * Update `FolderPath` in `Create Form Task` to your Orchestrator folder.

     * Update `UserNameOrEmail` in `Assign Tasks` to the designated human reviewer.

4. **Publish & Bind:**

   * Publish the email retrieval workflow as `Get.Email` and the human escalation workflow as `Human.Mail.Response` to Orchestrator.

   * Import and publish the AI Agent as `Email Answering Agent`.

   * Import the orchestration process into UiPath Maestro and verify the resource bindings match your Orchestrator folder paths.

   * Create the `Support Emails` **Task Catalog** in Orchestrator/Action Center if it does not already exist.

## 🔒 Security Note

Before pushing your project to a **public** GitHub repository, consider removing or replacing personal email addresses inside the RPA workflows with Orchestrator Assets or placeholder values.