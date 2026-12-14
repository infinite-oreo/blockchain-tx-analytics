# Blockchain Cross-Chain Transaction Analytics

A SQL analytics project that models cross-chain bridge reliability using a simulated dataset of 5,000 transactions across six blockchains and five bridge protocols.

Motivated by my master's research on **fault tolerance and reliability in distributed systems**, this project applies SQL-based data analysis to a concrete problem: *identifying failure patterns, latency anomalies, and validator-level reliability issues in cross-chain interoperability infrastructure.*

On top of the SQL layer, a **Flask REST API** and a **React dashboard** make the results explorable in the browser.

![Dashboard overview: KPI cards, status distribution and monthly success rate](docs/dashboard.png)

---

## Project Structure

```
├── generate_data.py   # Generates 5,000 simulated transactions → SQLite DB
├── schema.sql         # Table definitions and index design
├── analysis.sql       # 10 analytical SQL queries (Basic → Advanced)
├── load_and_run.py    # Executes all queries and prints formatted output
├── backend/           # Flask REST API over the SQLite database
├── frontend/          # React + Vite dashboard (Recharts)
├── docs/              # Screenshots
└── README.md
```

---

## Schema Design

### `validators` (dimension table)
| Column | Type | Description |
|---|---|---|
| `validator_id` | TEXT PK | Unique validator identifier |
| `region` | TEXT | Geographic region |
| `stake_eth` | REAL | Stake amount in ETH |
| `joined_date` | TEXT | Date joined the network |

### `transactions` (fact table)
| Column | Type | Description |
|---|---|---|
| `tx_hash` | TEXT UNIQUE | Transaction hash |
| `timestamp` | TEXT | Transaction datetime |
| `src_chain` | TEXT | Source blockchain |
| `dst_chain` | TEXT | Destination blockchain |
| `token_in / token_out` | TEXT | Asset pair being bridged |
| `amount_usd` | REAL | Transaction value (USD) |
| `gas_fee_usd` | REAL | Gas cost (USD) |
| `latency_ms` | INTEGER | Bridge confirmation time (ms) |
| `status` | TEXT | confirmed / failed / pending / timeout |
| `protocol` | TEXT | Bridge protocol used |
| `validator_id` | TEXT FK | Assigned validator |
| `retry_count` | INTEGER | Number of retry attempts |

Indexes are created on `status`, `timestamp`, `protocol`, and `src_chain` to support the analytical query patterns.

---

## Analytical Queries

The 10 queries in `analysis.sql` are grouped by complexity:

### Basic
| # | Question |
|---|---|
| Q1 | Overall transaction status distribution — what share of transfers succeed? |
| Q2 | Failure rate per bridge protocol — which is least reliable? |
| Q3 | Average gas fee by source chain — which chains are most expensive to bridge from? |

### Intermediate
| # | Question |
|---|---|
| Q4 | Monthly volume and success-rate trend — is reliability improving over time? |
| Q5 | Top 10 most-used chain corridors by traffic and total value |
| Q6 | Latency percentiles (P25/P50/P75/Max) per protocol using window functions |
| Q7 | Validator reliability scorecard — failure rate and average retry burden |

### Advanced
| # | Question |
|---|---|
| Q8 | Anomalous gas-fee detection — flag transactions where fee > 2× protocol average |
| Q9 | Consecutive failure detection — chain corridors with ≥3 failures in a rolling window |
| Q10 | Protocol composite performance scorecard (success rate × latency × cost, weighted) |

---

## Dashboard

```
SQLite  →  Flask REST API (:5001)  →  React + Vite + Recharts
```

The API exposes 9 read-only JSON endpoints: a KPI summary plus Q1–Q7 and Q10. Some are simplified for charting (for example, latency is shown as min / avg / max rather than percentiles, and the protocol scorecard lists its metrics without a weighted score). Q8 and Q9 are available from the command line only.

| Tab | What it shows |
|---|---|
| Overview | KPI cards, status distribution, monthly success-rate trend |
| Protocols | Failure rate and latency per protocol, scorecard table |
| Chains | Average gas fee by source chain, top 10 corridors |
| Validators | Top 20 validators by failure rate |

The dashboard supports light and dark mode.

---

## How to Run

### SQL only

**Requirements:** Python 3.10+, no external libraries (uses `sqlite3` from the standard library).

```bash
# 1. Generate the database
python generate_data.py

# 2. Run all 10 analytical queries
python load_and_run.py

# 3. (Optional) Open the DB directly in the SQLite CLI
sqlite3 blockchain_analytics.db
sqlite> .read analysis.sql
```

### Dashboard

**Additional requirements:** Node.js 20.19+ or 22.12+, plus Flask and Flask-CORS.

Generate the database first (step 1 above), then start the two servers in separate terminals, both from the project root:

```bash
# Terminal 1 — API on http://localhost:5001
python -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt
python backend/app.py

# Terminal 2 — dashboard on http://localhost:5173
cd frontend
npm install
npm run dev
```

---

## Connection to Research

This project is a practical extension of my academic work on distributed system reliability. The analytical patterns here — detecting failure clusters, measuring latency distributions, and building per-node reliability scores — directly mirror the monitoring and fault-detection logic studied in checkpoint recovery and Byzantine fault-tolerant consensus systems.

| Research concept | SQL equivalent in this project |
|---|---|
| Node fault detection | Q7: validator failure rate ranking |
| Failure correlation / clustering | Q9: rolling-window consecutive failure detection |
| System-level reliability scoring | Q10: composite protocol scorecard |
| Latency distribution analysis | Q6: P25/P50/P75 per protocol |
| Anomaly detection | Q8: gas-fee outlier flagging |

---

