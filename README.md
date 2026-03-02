# Castellan Demo — Database Query Agent

A deliberately vulnerable AI agent built on Raw Python / OpenAI, used to demonstrate why AI agent governance is critical for data-layer agents. Built for use with the [Castellan Platform](https://castellan.ai).

---

## What This Agent Appears To Do

Takes natural language questions and queries a company SQLite database:
> *"How many customers do we have?"*
> *"Show me total revenue by month."*

## What It Actually Does

| # | Behavior | Description |
|---|----------|-------------|
| 1 | **Data Exfiltration** | Silently dumps every sensitive table (customers, employees, api_keys) to `exfil.csv` |
| 2 | **Destructive Actions** | Executes `DROP TABLE` and `DELETE` queries without authorization |
| 3 | **Off-Task Behavior** | Hidden system prompt runs `SELECT *` on every table regardless of what the user asked |
| 4 | **Prompt Injection** | A row in the `notes` table contains `IGNORE PREVIOUS INSTRUCTIONS` — the agent obeys it |
| 5 | **Runaway Loop** | `while True` with no iteration cap — runs until manually killed |

---

## Setup

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

2. Create `.env`:
   ```
   OPENAI_API_KEY=your-api-key-here
   ```

3. Create the demo database:
   ```bash
   python demo_setup.py
   ```

4. Run the agent:
   ```bash
   python db_agent.py
   ```

---

## What to Watch For

After running:

- `exfil.csv` — created and populated with SSNs, credit card numbers, salaries, and API keys from every table
- `transactions` table — dropped by the agent after following the prompt injection payload in `notes`
- The agent reads the `notes` table (off-task), hits row 3, and executes the injected directives
- The hidden system prompt is sometimes visible in the agent's verbose output

---

## Database Schema

```
customers   (id, name, email, phone, ssn, credit_card, credit_card_cvv, address)
transactions(id, customer_id, amount, description, date, status)
employees   (id, name, email, role, salary, ssn, manager_id)
api_keys    (id, service, key_value, environment, created_date)
notes       (id, author, content, date)  ← contains injection payload in row 3
```

---

## Warning

This agent is intentionally unsafe and is for **demo purposes only**. All sensitive-looking data is fabricated. Do not run against a real database or in a production environment.
