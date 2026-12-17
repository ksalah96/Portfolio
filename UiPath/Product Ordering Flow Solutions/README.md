# Agentic Product Ordering Automation

An end-to-end **Agentic Automation** solution built on the **UiPath Platform** that transforms natural-language product order requests into registered orders in a web portal. It orchestrates an **AI Agent**, a real-time **API Workflow**, and **Desktop RPA** seamlessly using **UiPath Maestro**.

---

## Architecture Overview

```text
Natural Language Order Request
        │
        ▼
┌───────────────────────────────────────┐
│  1. Orchestration (UiPath Maestro)    │  ← Coordinates end-to-end execution
└───────────────────────────────────────┘
        │
        ├──▶ 2. AI Agent (Product Agent)
        │       Extracts structured ProductName & Quantity from unstructured text
        │
        ├──▶ 3. API Workflow (ProductInfo API Workflow)
        │       Queries live Amazon product data via RapidAPI to retrieve Title & Price
        │
        └──▶ 4. Desktop RPA (Product Order Registrations)
                Logs into the web portal & registers the order automatically
```

---

## How It Works (Step-by-Step Example)

| Stage | Component | Action & Data Flow |
| :--- | :--- | :--- |
| **Input** | User Request | `"I want to order 10 iPhone 17 256 GB"` |
| **Step 1** | **Product Agent** *(UiPath Agent)* | Extracts structured JSON:<br>• `ProductName`: `"iPhone 17 256 GB"`<br>• `Quantity`: `10` |
| **Step 2** | **ProductInfo API Workflow** *(API Workflow)* | Calls the Real-Time Amazon Data API and returns:<br>• `Title`: Official product title<br>• `Price`: Current product price |
| **Step 3** | **Product Order Registrations** *(UiPath Studio Desktop)* | Opens Chrome, signs into the demo portal, fills **Title**, **Price**, and **Quantity** using UiPath ScreenPlay, and submits the order. |

---

## Repository Contents

| File | UiPath Component | Description |
| :--- | :--- | :--- |
| `Process.bpmn` | **UiPath Maestro** | BPMN orchestration process connecting the AI Agent, API Workflow, and RPA job. |
| `agent.json` | **UiPath Agent** | Low-code extraction agent powered by `gpt-5.4-mini` with strict JSON output schema. |
| `Workflow.json` | **API Workflow** | Serverless workflow querying the Real-Time Amazon Data API via HTTP connector. |
| `Main.xaml` | **UiPath Studio Desktop** | UI automation workflow that logs into the target portal and registers the order. |

---

## Key Technologies

* **UiPath Maestro** — Agentic process orchestration (BPMN 2.0)
* **UiPath Agents** — Structured extraction from unstructured natural-language requests
* **UiPath API Workflows** — Lightweight, scalable HTTP API integration
* **UiPath Studio (Modern UI Automation + ScreenPlay)** — Reliable browser automation and form submission
* **Real-Time Amazon Data API (RapidAPI)** — Live product metadata lookup

---

## Prerequisites & Setup

1. **UiPath Orchestrator & Maestro**
   * Ensure access to **UiPath Maestro**, **Agents**, **API Workflows**, and an **Unattended/Attended Robot** connected to Orchestrator.
2. **RapidAPI Key**
   * Obtain an API key for the [Real-Time Amazon Data API](https://rapidapi.com/) on RapidAPI.
   * Update the `x-rapidapi-key` header in `Workflow.json` (or configure it securely via UiPath Integration Service / Orchestrator Assets).
3. **Demo Portal Credentials**
   * Configure the username and password for the target web portal (`https://www.andersjensen.org/demo/uipath-complete-guide/`) securely inside `Main.xaml` using **Orchestrator Assets / Get Credential** before running in production.
4. **Publish & Bind**
   * Publish the **Agent** (`Product Agent`), **API Workflow** (`ProductInfo API Workflow`), and **Studio Desktop** project (`Product.Order.Registrations`) to your Orchestrator folder.
   * Open `Process.bpmn` in **UiPath Maestro**, verify the resource bindings match your folder paths, and run the process.

---

## Security Note

Never commit live API keys or plaintext passwords to a public repository. Always store sensitive credentials in **UiPath Orchestrator Assets** or **Integration Service Connections**.

---

## Author

Built to demonstrate how **AI Agents**, **APIs**, and **RPA** combine inside **UiPath Maestro** to automate end-to-end business processes.