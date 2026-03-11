# 🇦🇺 Australia Visa Tracker (Spain) - n8n AI Agent

This project is an automated monitoring system built with **n8n** and **Google Gemini**. It tracks the availability of Working Holiday Visa caps for Spain on the Australian Home Affairs website, sends real-time **Telegram alerts**, **Gmail emails**, and logs all checks in **Google Sheets**. It also fetches the current weather in Australia as part of the notification.

---

## 🚀 Features

- **AI-Powered Parsing**: Uses Google Gemini to parse the Australian Home Affairs HTML page and accurately identify the visa status for "Spain".
- **Real-time Telegram Alerts**: Instant Telegram notifications when the visa status changes to "Open" or is still "Closed".
- **Gmail Email Notifications**: When the visa opens, sends a congratulatory email including the current temperature in Australia.
- **Live Weather Data**: Fetches the current temperature in Australia (Canberra) via the free Open-Meteo API — no API key needed.
- **Historical Logging**: Appends the status message, date, and time (Europe/Madrid timezone) to a Google Sheet on every check.
- **Resource Efficient**: Uses a Regex-based HTML cleaner to strip tags and minimize token usage before passing data to the AI.
- **User Configuration Node**: All personal settings (email, Telegram ID, Google Sheet ID, sheet name) are centralized in a single `Configuracion_usuario` node for easy setup.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| **n8n** | Workflow automation |
| **Google Gemini (PaLM API)** | AI Agent logic & HTML parsing |
| **Telegram Bot API** | Instant messaging alerts |
| **Gmail API** | Email notifications |
| **Google Sheets API** | Data logging |
| **Open-Meteo API** | Free public weather data (no key needed) |

---

## 🔄 Workflow Flow

```
Schedule Trigger (every 30 min)
  → Configuracion_usuario (set personal config)
  → Public_API_Weather (fetch AU temperature)
  → HTTP Request (fetch AU Home Affairs page)
  → AI Agent (Gemini)
      ├── Telegram Tool (always: open or closed status)
      ├── Google Sheets Tool (always: log status)
      └── Gmail Tool (only if OPEN: send congratulation email)
```

---

## 📋 Prerequisites

Before importing the workflow, you will need:

- **n8n** instance (Self-hosted or Desktop).
- **Google AI Studio API Key** (for Gemini / PaLM API).
- **Telegram Bot Token** (from [@BotFather](https://t.me/BotFather)) and your **Chat ID**.
- **Google Cloud Console credentials** for Google Sheets OAuth2.
- **Gmail OAuth2 credentials** configured in n8n.

---

## 📥 Installation & Setup

1. **Download the Workflow**: Download the `australia-visa-tracker-spain.json` file from this repository.

2. **Import to n8n**:
   - Open your n8n instance.
   - Go to **Workflows > Import from File**.
   - Select the `.json` file.

3. **Configure the `Configuracion_usuario` node**:
   Set the following values directly inside this node:

   | Field | Description |
   |---|---|
   | `email_destino` | Your destination email address |
   | `telegram_id` | Your Telegram Chat ID |
   | `nombre_hoja` | Name of the Google Sheet tab (e.g. `Hoja 1`) |
   | `google_sheet_id` | The ID of your Google Spreadsheet |

4. **Configure Credentials**:
   - Click on the **Gemini**, **Telegram**, **Google Sheets**, and **Gmail** nodes and assign your own credentials.

5. **Activate**: Toggle the workflow to **Active** to start the 30-minute interval schedule.

---

## 🔒 Security Note

This repository contains a **sanitized version** of the workflow. All sensitive data (API keys, Chat IDs, Spreadsheet IDs, and email addresses) has been removed or replaced. You must provide your own credentials and configuration within your n8n environment to run the automation.

---

## 📄 License

This project is open-source under the **MIT License**. Feel free to fork and adapt it for other countries or visa types!