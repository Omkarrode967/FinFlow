# AI-Powered Stock Trading Agent with n8n

This repository contains the n8n workflow for an AI-powered agent that analyzes stocks on the Indian market (NSE) to provide `BUY`, `SELL`, or `HOLD` recommendations.

The workflow is triggered via a Telegram message, processes a hybrid strategy combining multi-timeframe technicals and news sentiment, and logs the final AI-driven recommendation to a Google Sheet.

## 📈 Key Features

* **Telegram Triggered:** Start the analysis for one or more stocks via a simple Telegram message (e.g., `/trade RIL.NS,TCS.NS`).
* **Hybrid Strategy:** Combines multi-timeframe Technical Analysis (1D, 1W, 1M SMAs) with aggregated news Sentiment Analysis.
* **AI-Driven Decisions:** Uses an OpenAI model (`gpt-4.1-mini`) with a detailed prompt to act as a tactical analyst, identifying *overnight* trade opportunities.
* **Local Financial Sentiment:** Employs a locally-hosted FinBERT model (at `http://127.0.0.1:8000/analyze`) for high-accuracy sentiment analysis, bypassing public API rate limits.
* **Automated Logging:** Logs all trade recommendations—including ticker, entry price, target, stop-loss, and the AI's reasoning—directly to a Google Sheet.

## ⚙️ How the Workflow Works

This workflow acts as a central orchestrator, executing a complex analysis pipeline in parallel.

1.  **Trigger:** A user sends a message to a Telegram bot (e.g., `/trade RIL.NS,TCS.NS`).
2.  **Parse Input:** A `TickerParser` node splits the message to get a list of stock tickers to process.
3.  **Parallel Data Fetching:** The workflow splits into two main branches for each ticker:
    * **Branch A (Technicals):** Makes three parallel HTTP requests to the Yahoo Finance API to get 1-day (1y range), 1-week (5y range), and 1-month (10y range) chart data.
    * **Branch B (Sentiment):** Makes an HTTP request to Google News RSS (`news.google.com`) to find recent articles for the ticker.
4.  **Parallel Processing:**
    * **Technicals:** A `TechnicalAnalysis` node calculates the 20-period Simple Moving Averages (SMAs) for all three timeframes (1D, 1W, 1M).
    * **Sentiment:**
        * Articles are cleaned and extracted by the `GetArticle` node.
        * Each article summary is sent to the local FinBERT API (`GetSentiments` node).
        * A final `Code` node aggregates all sentiment scores for a single ticker, calculating a `normalizedSentimentScore` and a `dominantSentimentLabel`.
5.  **Combine & Decide:**
    * A `Combined` merge node joins the technical analysis (SMAs) and the sentiment analysis (dominant label) for each ticker.
    * This final, rich dataset is passed to the AI Agent.
6.  **AI Agent (The "Brains"):**
    * The agent's prompt instructs it to act as a *tactical trading analyst* for a short-term **overnight** trade.
    * **Strategy:** It uses the Weekly/Monthly SMAs as a **filter** (to determine the primary trend) and the Daily-level data + sentiment as a **trigger** (to time the entry).
    * It generates a JSON *string* with the recommendation, entry price, stop-loss, target price, and detailed reasoning.
7.  **Log Output:**
    * A `Code2` node *parses* the AI's JSON string into a structured object.
    * The final, clean data is appended as a new row in a Google Sheet using the `Append row in sheet` node.

## 🛠️ Technology Stack

* **Trigger:** Telegram
* **Orchestration:** n8n
* **Data Sources:** Yahoo Finance API, Google News RSS
* **Sentiment Analysis:** Local FinBERT Model (self-hosted)
* **AI Decision Layer:** OpenAI (`gpt-4.1-mini`)
* **Output:** Google Sheets

## 🚀 How to Use This Workflow

1.  **Download:** Download the `workflow.json` file from this repository.
2.  **Import:** In your n8n instance, select "Import" > "From File" and upload the JSON file.
3.  **Configure Credentials:** You will need to set up credentials for:
    * **Telegram:** For the `Telegram Trigger` node.
    * **OpenAI:** For the `OpenAI Chat Model` node.
    * **Google Sheets:** For the `Append row in sheet` node.
4.  **Set Up Local FinBERT:** This workflow requires a locally-hosted FinBERT model. The `GetSentiments` node is pre-configured to send POST requests to `http://127.0.0.1:8000/analyze`. Ensure your local API is running at this address.
5.  **Configure Output:** Update the `Append row in sheet` node with your Google Sheet ID and desired sheet name.
6.  **Activate:** Activate the workflow. You can now send a message to your Telegram bot to trigger the analysis.