# GenAI Inventory Assistant

An inventory planner for a small shop, built as a team of AI agents. It imports sales and stock data, forecasts demand, watches stock levels on its own, prepares purchase drafts, and waits for a person to approve every order.

## Live demo

**Dashboard:** https://agentic-ai-dashboard-qefv.onrender.com/

The app is hosted on Render. If nobody has opened it for a while, the first visit can take about a minute while the server wakes up; after that it is fast.

What to try:

1. **Overview:** see how many days of stock each product has left, compared with its delivery time.
2. **Import data:** upload a stock list and sales history (CSV). Switch on "Replace" to start a fresh shop.
3. **Alerts:** the Monitoring Agent's warnings and a log of everything the agents did.
4. **Assistant:** ask "What is running low and what should I order?" and open "How the agents worked on this".
5. **Approvals:** approve or reject the purchase drafts the agents prepared.

**Submitted by:** Roopam Bargali (Reg. No. 245805045), B.Tech CSE, Section C, MIT Manipal, Bengaluru

## Features

- **Multi-agent AI:** a Supervisor Agent plans and delegates to four specialist agents (Inventory, Forecasting, Procurement, Monitoring), each with its own tools.
- **Demand forecast:** weekday averages over the last 56 days, so busier weekends are kept.
- **Days of stock left:** one bar per product with the exact number of days and a mark for the supplier's delivery time; red = low, yellow = reorder soon, green = OK.
- **Proactive monitoring:** the Monitoring Agent checks every product after each import and on a schedule, raises alerts and prepares drafts.
- **Human approval:** agents can only prepare purchase drafts; the manager approves or rejects each one.
- **Dynamic dataset:** upload any shop's CSV files. Re-uploading a file overwrites the same days instead of doubling them, and the Replace switches start fresh.
- **Works offline:** without a Groq key or internet, a rule-based planner runs the same agents.

## How the agents work

```
User question / inventory event / scheduled check
        |
Supervisor Agent (LLM)  - understands the goal, plans, delegates, combines the answers
        |
Inventory Agent | Forecasting Agent | Procurement Agent | Monitoring Agent
        |
Shared memory   - conversation history, sales history, previous decisions, agent activity
        |
Human approval  - every purchase draft waits for the manager
```

- Each agent is an LLM with its own tools (Python functions in `api/tools.py`). The model decides which tool to call; the tool calculates the numbers from the database, so answers never contain invented figures.
- Supervisor model: `openai/gpt-oss-120b`. Specialist agents: `openai/gpt-oss-20b`. Both run on Groq.
- Without a `GROQ_API_KEY` (or without internet) a rule-based planner runs the same specialists, so the app keeps working.
- The Monitoring Agent runs after every CSV import, every `MONITOR_INTERVAL_MINUTES`, and on demand. It raises alerts and can prepare drafts; it can never approve them.

## Project layout

| Path | What it is |
|---|---|
| `api/app.py` | FastAPI routes and the three triggers (question, import event, schedule) |
| `api/agents.py` | Supervisor Agent and the four specialist agents |
| `api/tools.py` | Forecast, stock, reorder and decision tools the agents call |
| `api/memory.py` | Shared memory: conversations and agent activity |
| `api/monitor.py` | Monitoring Agent's stock check and alerts |
| `api/db.py` | Database connection and tables |
| `api/seed.py` | Sample data (5 products, 90 days of sales) |
| `dashboard/app.py` | Streamlit dashboard (Overview, Alerts, Approvals, Assistant, Import data) |
| `tests/test_api.py` | 24 tests, including the agents with a fake LLM and CSV re-imports |
| `docker-compose.yml` | Database + API + dashboard in one command |

## Run it

**With Docker** (recommended):

```bash
# open .env and paste your Groq key after GROQ_API_KEY=
docker compose up --build
```

Dashboard: http://localhost:8501 · API docs: http://localhost:8000/docs

**Without Docker** (Python 3.12):

```bash
python3.12 -m venv .venv
source .venv/bin/activate                 # Windows: .venv\Scripts\activate
pip install -r api/requirements.txt -r dashboard/requirements.txt

# terminal 1
cd api
# (the Groq key is read from the .env file automatically)
python -m uvicorn app:app --host 127.0.0.1 --port 8000

# terminal 2
cd dashboard
python -m streamlit run app.py
```

Without Docker the data is kept in `api/inventory.db` (SQLite).

## Tests

```bash
pip install pytest httpx
python -m pytest tests -v
```

## Deploying

See [DEPLOY.md](DEPLOY.md). Every setting comes from environment variables, so no code changes are needed.

## Import your own data

Upload two CSV files on the Import data page (stock first). Stock: `sku,name,on_hand` plus optional `lead_time_days,safety_stock,supplier`. Sales: `date,sku,quantity` plus optional `promotion`. Dates use `YYYY-MM-DD`. Templates can be downloaded from the page.

- Importing a product that already exists updates it. Importing a sales day that already exists overwrites it, so uploading the same file twice never doubles the numbers.
- **Replace all products (start fresh)** removes the old products with their sales, alerts and drafts before importing. **Replace all sales history** removes the old sales first. Nothing is removed unless the whole new file is valid.
- On the API, the same option is `?replace=true` on `POST /api/import/stock` and `POST /api/import/sales`.
