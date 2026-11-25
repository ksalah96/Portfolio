# 🤖 UiPath HR Assistant (Agentic Automation)

An intelligent, AI-powered **HR Assistant** built using **UiPath Studio Web** and **UiPath Agent Builder**. This agent automates employee HR inquiries by grounding its responses in official company policy documents and performing automated actions—such as sending emails via Microsoft Outlook 365.

---

## 📋 Table of Contents
- [Overview](#-overview)
- [Key Features](#-key-features)
- [Project Architecture](#-project-architecture)
- [Knowledge Base (Context Grounding)](#-knowledge-base-context-grounding)
- [Prerequisites](#-prerequisites)
- [Setup & Deployment](#-setup--deployment)
- [Evaluations & Testing](#-evaluations--testing)
- [Author](#-author)

---

## 🌟 Overview

HR teams frequently handle repetitive queries regarding Paid Time Off (PTO), regional holidays, and travel expense policies. The **UiPath HR Assistant** leverages Agentic Automation to understand natural language requests from employees, retrieve accurate policy details from indexed company documents, and execute follow-up workflows seamlessly.

---

## ✨ Key Features

* **Context-Grounded Q&A:** Uses UiPath Context Grounding (Orchestrator Storage Buckets & Indexes) to provide accurate, hallucination-free answers based strictly on official HR PDFs.
* **Automated Email Dispatch:** Integrated with **Microsoft Outlook 365** (`Send Outlook Email` workflow/API tool) to send summaries, approvals, or policy details directly to employees or HR representatives.
* **Built-in Agent Evaluations:** Includes pre-configured evaluation sets and trajectory evaluators to ensure response accuracy and reliable tool execution.
* **Cloud-Native Design:** Developed entirely in **UiPath Studio Web** for effortless cloud deployment and scalability.

---

## 🏗️ Project Architecture

The repository is structured into modular UiPath solution components:

```text
UiPath HR Assistant/
├── UiPath HR Assistant/                 # Main Agent Builder Project
│   ├── .agent-builder/                  # Agent configuration, bindings, and entry points
│   ├── evals/                           # Evaluation sets & trajectory evaluators
│   ├── resources/                       # Connected tools & knowledge base references
│   │   ├── Send Outlook Email/          # Outlook email tool definition
│   │   └── UiPath HR Document/          # Context grounding index reference
│   ├── agent.json                       # Core agent prompt, instructions, and model config
│   └── project.uiproj                   # UiPath Studio Web project manifest
├── Send Outlook Email/                  # API Workflow for Microsoft Outlook 365 integration
│   ├── Workflow.json                    # Email dispatch workflow logic
│   ├── bindings_v2.json                 # Integration Service connection bindings
│   └── project.uiproj                   # Sub-project manifest
├── UiPath HR assistant input context/   # Source HR Policy Documents (PDFs)
│   ├── agentcorp_country_specific_holidays_2025.pdf
│   ├── agentcorp_pto_guidelines_2025.pdf
│   └── agentcorp_travel_expense_2025.pdf
└── resources/solution_folder/           # Solution deployment packages, buckets, & connections
```

---

## 📚 Knowledge Base (Context Grounding)

The agent is grounded using the following 2025 corporate policy documents stored in the Orchestrator Storage Bucket (`orchestratorBucket`) and indexed under `UiPath_HR_Document`:

1. **Country-Specific Holidays (`agentcorp_country_specific_holidays_2025.pdf`):** Regional public holidays and observances across global office locations.
2. **PTO Guidelines (`agentcorp_pto_guidelines_2025.pdf`):** Rules for annual leave accrual, carry-over policies, and time-off request procedures.
3. **Travel & Expense Policy (`agentcorp_travel_expense_2025.pdf`):** Guidelines for corporate travel bookings, per diems, and expense reimbursement.

---

## 🛠️ Prerequisites

Before importing and running this project in your UiPath environment, ensure you have:

* A **UiPath Automation Cloud** account with access to **UiPath Studio Web** and **Agent Builder**.
* **UiPath Integration Service** configured with an active **Microsoft Outlook 365** connection (`uipath-microsoft-outlook365`).
* **UiPath Orchestrator** permissions to create/manage **Storage Buckets** and **Context Grounding Indexes**.

---

## 🚀 Setup & Deployment

1. **Clone or Download the Repository:**
   ```bash
   git clone https://github.com/<your-username>/uipath-hr-assistant.git
   ```
2. **Import into UiPath Studio Web:**
   * Open [UiPath Studio Web](https://cloud.uipath.com/).
   * Upload the solution archive or import the `UiPath HR Assistant` and `Send Outlook Email` projects.
3. **Configure Context Grounding:**
   * Navigate to **Orchestrator > Storage Buckets** and ensure `orchestratorBucket` exists.
   * Upload the three PDF files from the `UiPath HR assistant input context/` folder into the bucket.
   * Verify or recreate the Context Grounding Index (`UiPath_HR_Document`) pointing to those uploaded files.
4. **Bind Connections:**
   * Open the **Send Outlook Email** workflow and link your active **Microsoft Outlook 365** connection in Integration Service.
   * Ensure the **UiPath HR Assistant** agent links properly to both the `UiPath HR Document` index and the `Send Outlook Email` tool.
5. **Test & Publish:**
   * Use the built-in **Debug / Test** panel in Studio Web to ask sample HR questions (e.g., *"What is our 2025 PTO carry-over policy? Please email me the details."*).
   * Publish the agent to Orchestrator for production use.

---

## 🧪 Evaluations & Testing

This project includes automated evaluation suites located in `UiPath HR Assistant/evals/`:
* **Evaluation Set (`evaluation-set-default.json`):** Contains benchmark prompts and expected outputs to validate policy retrieval accuracy.
* **Trajectory Evaluator (`evaluator-default-trajectory.json`):** Verifies that the agent selects the right tools (Context Grounding vs. Outlook Email) in the proper sequence.

---

## 👨‍💻 Author

**Khaled Salah**