# Competitor Research Automation

This repository contains an automated workflow for conducting competitor research and generating comprehensive audit reports. The workflow seamlessly integrates web scraping, AI analysis, document generation, and team notifications.

## 🚀 Overview

The **Competitor Audit Workflow** automatically:
1. Reads target company details from a Google Sheet.
2. Scrapes the competitor's website content using **Firecrawl**.
3. Analyzes the scraped data and generates insights using an **AI Agent (Gemini / LLM)**.
4. Generates a formatted report by copying a template from **Google Drive** and populating it via **Google Docs**.
5. Saves the raw data and AI results back into the Google Sheet.
6. Sends an automated alert to a **Slack** channel upon completion.

## 📂 Repository Structure

- `Competitor Audit Workflow.json` - The main workflow export file (likely for n8n or a similar node-based automation platform).
- `Configuration.txt` - List of required integrations and OAuth credentials.
- `Competitor Research Automation.xlsx` - An example or backup of the data tracking spreadsheet.
- `Technical_Documentation.docx` - Detailed technical explanation of how the workflow operates.
- `Explanation_&_Demo.mp4` - A video demonstration showing the workflow in action.
- **`Reports & template/`** - Contains the base report template (`Report Template1.docx`) and sample generated reports for various companies.
- **`Screenshots of nodes/`** - Visual breakdowns of the workflow's specific nodes and logic (Triggers, Web Scraping, AI Agent, Document Generation, Slack Alerts, and Error Handling).

## ⚙️ Prerequisites & Setup

To run this automation workflow, you need to configure the following API keys and OAuth connections:

1. **Google Sheets OAuth**: To read the target companies and write back raw data/AI results.
2. **Google Drive OAuth**: To copy the report template into client-specific folders.
3. **Google Docs OAuth**: To populate the sections of the copied template with the generated audit.
4. **Slack OAuth**: To send a notification when the report is completed.
5. **Firecrawl API Key**: For extracting information and scraping the target websites.
6. **Gemini / LLM API Key**: Used by the AI Agent to process the scraped text and generate the audit.

## 📖 Documentation & Demo

Please refer to the `Technical_Documentation.docx` for a step-by-step setup and architectural guide. You can also watch `Explanation_&_Demo.mp4` to see a live walkthrough of the automation in practice.
