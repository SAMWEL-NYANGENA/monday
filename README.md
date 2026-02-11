# Telegram Support Router: Automated Ticket & Task Management
![Workflow Visual](./n8n.png)

This n8n workflow transforms a Telegram Bot into a smart customer support assistant. It automatically categorizes incoming messages, creates helpdesk tickets, notifies the customer, and logs tasks for your internal team.

## ROI Statement

Manual support triage is slow and prone to human error. This workflow provides:

*   **Instant Response Time:** Customers receive a confirmation message in milliseconds, increasing brand trust.
*   **Zero Manual Entry:** Support tickets (Freshdesk) and internal tasks (Monday.com) are created automatically, saving roughly 5-10 minutes of manual work per inquiry.
*   **Automatic Categorization:** Keywords like "refund" are detected to route high-priority issues to the right tags immediately.
*   **Centralized Tracking:** Ensures no customer request is "lost in the chat" by forcing every message into a structured project management pipeline.

---

## How It Works

1.  **Trigger:** A user sends a message to your Telegram Bot.
2.  **Logic:** The workflow scans the text for the keyword **"refund"**.
3.  **Ticket Creation:** 
    *   If it contains "refund", a Freshdesk ticket is tagged `#refund`.
    *   Otherwise, it is tagged `#complaint`.
4.  **Acknowledgment:** The user receives a personalized reply on Telegram based on their issue.
5.  **Internal Logging:** The request is synced to a **Monday.com** board for team tracking.

---

## Requirements

To use this workflow, you will need accounts and API credentials for:

*   **n8n** (Self-hosted or Cloud)
*   **Telegram:** A Bot Token (created via [@BotFather](https://t.me/botfather)).
*   **Freshdesk:** Your API Key and your instance domain (e.g., `company.freshdesk.com`).
*   **Monday.com:** An API Version 2 Token and a Board ID where items will be created.

---

## Setup & Installation

### 1. Clone the Workflow
Since this is provided as a `workflow.json` file, follow these steps:
1.  Copy the raw text content of the `workflow.json` file in this repository.
2.  Open your n8n instance.
3.  Press `Ctrl + V` (Windows) or `Cmd + V` (Mac) anywhere on the empty canvas. 
4.  Alternatively, click on the **Workflow Menu** (three dots in the corner) and select **Import from File**.

### 2. Configure Credentials
You must update the credentials for each node:
*   **Telegram Trigger:** Click "Add New Credential" and enter your Bot Token.
*   **Freshdesk Nodes:** Enter your API Key and Domain.
*   **Monday.com Nodes:** Enter your Personal API Token.

### 3. Customize IDs
*   **Monday.com:** Open the Monday.com nodes and ensure the **Board ID** and **Group ID** match a board existing in your account.
*   **Freshdesk:** Update the `requesterIdentificationValue` (currently set to a placeholder `ABC-124`) to map to the user's actual data if available.

---

## Workflow Structure

*   **Telegram Trigger:** Listens for new messages.
*   **IF Node:** Splits logic based on the "refund" keyword.
*   **Freshdesk Nodes:** Creates the support ticket.
*   **Telegram Nodes:** Sends the confirmation reply back to the user.
*   **Monday.com Nodes:** Creates a task on your internal board.

---

## Security Notes
*   **Never** share your exported `workflow.json` if it contains hardcoded credentials. (This template uses credential placeholders for safety).
*   Use n8n **Environments** or **Variables** for sensitive Board IDs if deploying across multiple instances.