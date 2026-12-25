# Live SEC EDGAR Dilution & Risk Monitor (n8n)

<img width="1225" height="514" alt="workflow" src="https://github.com/user-attachments/assets/6d0b3efa-0043-421c-a915-8b1563489083" />

<img width="1310" height="486" alt="image" src="https://github.com/user-attachments/assets/0e92f4e1-313d-4803-bf52-b39b9bc5d4fe" />

<img width="1189" height="485" alt="image" src="https://github.com/user-attachments/assets/014ed4ae-caa1-47f7-848a-48a3e303bb68" />

Automated hourly pipeline built on **n8n Cloud**, **Google Gemini API**, and **Google Sheets** to monitor live SEC EDGAR **Form 424B5** prospectus supplements, deduplicate previously processed filings, score equity dilution risk (0–100), and upsert results into a tracking sheet with an executive dashboard.

## Architecture & Flow

The canvas is organized into four stages:

1. **Fetch latest filings:** Hourly schedule trigger pulls the live SEC EDGAR Form 424B5 Atom feed and parses up to the 5 most recent filings.
2. **Skip processed filings:** Reads existing `SEC URL` keys from `Sheet1` and filters out already-processed or duplicate URLs before invoking the LLM (zero Gemini tokens spent on known filings).
3. **Score dilution risk:** Gemini agent scores each new filing from `0` to `100` along with event type, baby-shelf check, a concise brief, and recommended action; a validation step cleans JSON output and preserves URL mapping.
4. **Route and log:** Splits on `risk_score >= 70` into `HIGH RISK DILUTION ALERT` and `ROUTINE LOG` branches (currently wired with Set nodes ready for Slack/Email/Webhook sinks) and upserts into `Sheet1` keyed on `SEC URL` with Cairo-time timestamps (`yyyy-MM-dd HH:mm`).

## Google Sheets & Dashboard

- **`Sheet1`:** Filing tracker keyed by `SEC URL` (`Processed At` formatted as `yyyy-MM-dd HH:mm` in `Africa/Cairo`).
- **`Dashboard`:** Executive KPI cards (`Total Filings`, `High Risk Alerts`, `Avg Risk Score`, `Last Sheet Update`) plus a `Priority Level | Count | Share (%)` breakdown and chart.

## Verification Notes

- Published active version `081b17c3` with hourly schedule enabled.
- Verified live ingestion and zero-token skip behavior on previously seen filings; demo dataset contains 5 real filings (`NewGen Global Ltd`, `Radiopharm`, `FG Communities`, `Belpointe`, `EZGO`).
- Timestamp formatting was updated for readable display (`yyyy-MM-dd HH:mm`); the new write expression is deployed and awaits the next unseen 424B5 filing for end-to-end confirmation.

## Scope & Next Iterations

- **Routine branch (`< 70`):** Awaiting a live below-threshold filing to exercise that path naturally.
- **Notifications:** High-risk branch currently uses a `Set` node and can be connected to Slack, Email, or webhook alerts without changing scoring logic.
- **Observability:** Optional `Execution_Logs` tab or dedicated n8n error workflow for run-level telemetry.

## Repository Contents

- `workflow.json` — Exported n8n workflow definition (credentials excluded).
- `workflow.png` — Canvas overview across the four groups.
- `output_dashboard.png` — Executive dashboard snapshot.
