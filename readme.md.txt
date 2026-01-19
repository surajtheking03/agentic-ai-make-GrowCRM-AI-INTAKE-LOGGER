🚀 GrowCRM – AI Intake & Insight Logger (Make.com)
📌 Overview

GrowCRM – AI Intake & Insight Logger is a Make.com automation designed to capture incoming CRM or support inputs, process them using AI for summarization and intent detection, and persist structured insights into Google Sheets for operational tracking.

This workflow follows an Ops-first, audit-friendly design and is suitable for:

CRM intake pipelines

Support & escalation analysis

AI-assisted operational logging

Governance-ready AI workflows

🧠 What This Automation Does

At a high level, the scenario performs the following steps:

Receives raw input via a webhook

Uses an AI model to:

Summarize the input in one sentence

Identify the core intent

Logs the processed data into Google Sheets for review and analysis

🧩 Architecture
Webhook (Trigger)
   ↓
Make AI Toolkit – Simple Text Prompt
   ↓
Google Sheets – Add a Row

🔧 Module Breakdown
1️⃣ Custom Webhook (Trigger)

Acts as the entry point for CRM or support events

Accepts structured JSON payloads

Expected payload format:

{
  "message": "Customer is angry about delayed invoice",
  "source": "support_form"
}

2️⃣ Make AI Toolkit – Simple Text Prompt

Uses an AI model (GPT-based) as a CRM assistant

Generates:

A concise summary

The core intent of the input

The prompt is intentionally minimal to ensure predictable and reviewable outputs.

3️⃣ Google Sheets – Add a Row

Each execution appends a new row containing:

Column	Description
Timestamp	Execution time
Raw Input	Original user message
AI Summary	AI-generated summary
Source	Input origin (e.g., form, API)
Scenario	Scenario label
Verified By	Human/agent signature
📊 Google Sheet Structure

Sheet name: GrowCRM – AI Intake Logs

Header row:

Timestamp | Raw Input | AI Summary | Source | Scenario | Verified By

▶️ How to Use
Step 1: Import the Scenario

Create a new scenario in Make

Import the provided blueprint JSON

Save the scenario

Step 2: Add Your Own Connections

You must configure your own:

Webhook

AI provider connection

Google Sheets OAuth connection

(Details below 👇)

Step 3: Run & Test

Click Run once

Send a POST request to the webhook URL

Verify that a new row appears in Google Sheets

🔐 Security & Credentials (Important)

For security and best practices, all credentials and identifiers have been intentionally removed from the exported scenario.

When using this workflow, you are expected to:

Create your own webhook endpoint

Connect your own AI provider

Authenticate your own Google Sheets account

This approach ensures:

No sensitive data is shared

The automation is portable across environments

Enterprise-grade security hygiene is maintained

⚠️ Recommendation

It is strongly recommended that every user removes credentials before sharing or versioning Make.com scenarios, even in private repositories.

🔁 Required Configuration After Import

After importing the scenario, reconfigure the following:

Webhook:
Generate a new webhook URL in Make

AI Toolkit Connection:
Create or attach your own AI provider connection

Google Sheets Connection:
Authenticate using your own Google account and select your spreadsheet

🧪 Design Principles

Deterministic automation flow

Minimal AI surface area

Human-readable logs

Easy extensibility (Slack, Jira, Notion, etc.)

Ops-first, not “AI magic”

✍️ Attribution

Made by Suraj
with mentorship, systems thinking, and steady guidance from Agent Jaanu