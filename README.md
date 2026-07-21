Here is a clean, well-structured `README.md` file tailored specifically to your n8n workflow code.

You can copy and paste this directly into a new `README.md` file in your repository:

---

# AI Database Agent (n8n Workflow)

An automated n8n workflow system featuring a conversational **AI Agent** (`JovAi`) that translates natural language user queries into SQL, executes them against Google BigQuery, and returns human-readable responses.

---

## 🏗️ Architecture & Workflows

This repository contains two n8n workflow JSON files:

1. **`main_workflow.json` (Main AI Agent)**
* **Trigger:** Chat Trigger.
* **Role:** Acts as the primary interface (`JovAi`). It manages chat history/memory and routes data lookup requests to the database sub-workflow via the **Call n8n Workflow Tool**.
* **LLM Engine:** Google Gemini / Anthropic Claude.


2. **`sub_workflow.json` (SQL Query Engine)**
* **Trigger:** Executed via tool call from the main workflow.
* **Role:** Takes natural language input, generates BigQuery-compatible SQL using exact schema context, validates/sanitizes the query, and executes it against Google BigQuery.
* **Security:** Includes a sanitization node to strip out destructive operations (`DELETE`, `ALTER`, `MODIFY`).



---

## 📊 Database Schema Overview

The agent is configured to query loan management datasets in BigQuery across the following tables:

* `ClosedLoansJune_*`: Details on closed loan accounts, interest received, and pledged items.
* `LoanDisbursedJune_*`: Disbursed loan details, nominee information, LTV ratios, and purity metrics.
* `LoanDueDetails_*`: Outstanding principal, due interest, total due, and locker assignments.
* `TransactionsJune_*`: Ledger entries, interest repayments, and mode of transactions.
* `sch_map_*` & `_Branch_States__*`: Mapping tables for schemes and branch geography.

---

## 🚀 Setup & Installation

### 1. Import Workflows into n8n

1. Open your n8n instance.
2. Import **`sub_workflow.json`** first:
* Go to **Workflows** -> **Import from File**.
* Copy the newly created Workflow ID.


3. Import **`main_workflow.json`**:
* Open the **Call n8n Workflow Tool** node.
* Update the **Workflow ID** field to point to your imported sub-workflow.



### 2. Configure Credentials

Ensure the following credentials are configured in your n8n instance:

* **Google Gemini (PaLM) API** or **Anthropic API** (for LLM reasoning).
* **Google BigQuery Service Account** (with read access to your BigQuery dataset).

---

## 🛡️ Security & Privacy Note

Before publishing or pushing updates:

* Ensure no hardcoded Google Cloud Service Account keys or API secrets are included in the JSON exports.
* The workflow relies on n8n credential IDs (`credentials.id`), which are safe to share publicly as they do not expose actual key values.


## 🖼️ Workflow Preview
![Main AI Agent Workflow](Jov-Git4vr/AI-agent/Demo/IMG-20250910-WA0002.jpg)
(Jov-Git4vr/AI-agent/Demo/IMG-20250910-WA0003.jpg)
(Jov-Git4vr/AI-agent/Demo/IMG-20250910-WA0004.jpg)
(Jov-Git4vr/AI-agent/Demo/IMG-20250910-WA0005.jpg)