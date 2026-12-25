# n8n-sec-edgar-dilution-monitor
Hourly n8n pipeline using Google Gemini API and Google Sheets to monitor SEC EDGAR Form 424B5 filings, deduplicate URLs to skip redundant LLM calls, score dilution risk (0–100), and log results to a dashboard.
