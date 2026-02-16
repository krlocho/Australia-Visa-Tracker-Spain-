🇦🇺 Australia Visa Tracker (Spain) - n8n AI Agent
This project is an automated monitoring system built with n8n and Google Gemini 1.5 Flash. It tracks the availability of Working Holiday Visa caps for Spain on the Australian Home Affairs website, sends real-time Telegram alerts, and logs all checks in Google Sheets.

🚀 Features
AI-Powered Parsing: Uses Gemini 1.5 Flash to navigate complex HTML tables and identify the status of "Spain" accurately.

Real-time Alerts: Instant Telegram notifications when the visa status changes to "Open".

Historical Logging: Automatically appends the status, date, and time to a Google Sheet for every check.

Resource Efficient: Includes a Regex-based HTML cleaner to minimize token usage and avoid API rate limits.

🛠️ Tech Stack
n8n: Workflow automation.

Google Gemini API: AI Agent logic.

Telegram Bot API: Instant messaging.

Google Sheets API: Data logging.

📋 Prerequisites
Before importing the workflow, you will need:

n8n instance (Self-hosted or Desktop).

Google AI Studio API Key (for Gemini).

Telegram Bot Token (from @BotFather) and your Chat ID.

Google Cloud Console credentials for Google Sheets.

📥 Installation & Setup
Download the Workflow: Download the Agente_visados_australia.json file from this repository.

Import to n8n:

Open your n8n instance.

Go to Workflows > Import from File.

Select the .json file.

Configure Credentials:

Click on each node (Gemini, Telegram, Google Sheets) and create your own credentials.

Telegram Node: Set your Chat ID in the parameters.

Google Sheets Node: Select your target spreadsheet and sheet name.

Activate: Toggle the workflow to Active to start the 30-minute interval schedule.

🔒 Security Note
This repository contains a sanitized version of the workflow. All sensitive data (API keys, Chat IDs, and Spreadsheet IDs) has been removed. You must provide your own credentials within your n8n environment to run the automation.

📄 License
This project is open-source under the MIT License. Feel free to fork and adapt it for other countries or visa types!