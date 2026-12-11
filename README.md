# visa-policy-monitor

Scrapes official government visa pages every week, uses SHA-256 hashing to detect changes, extracts rules (visa type, max stay, fee) with an LLM only when a page changes, validates them, and stores every version (SCD Type 2). Answers *"what was the rule on a given date?"*

> **Status:** In development (v1). See [PLAN.md](PLAN.md) for the build plan and edge cases.

---

## Why

Visa rules change quietly. Government pages get edited with no changelog, and old versions disappear. This project keeps a dated, source-linked record of every rule so anyone can see:

- what the rule is **now**,
- what it **was** on any past date,
- what **changed** this week.

---

## How It Works

```mermaid
flowchart TD
    A["Weekly schedule"] --> B["Fetch page with Playwright"]
    B --> C{"Gate 1: Transport<br/>loaded, HTTP 200?"}
    C -- "Timeout / 429 / 5xx" --> R{"Retries left?"}
    R -- Yes --> B
    R -- No --> X1["Log failure + alert"]
    C -- "404 / wrong redirect" --> X2["Alert: URL may have moved"]
    C -- Yes --> D["Clean + normalize text<br/>(remove menus, scripts, 'last updated')"]
    D --> E{"Gate 2: Content<br/>real visa page?"}
    E -- "Empty / CAPTCHA / soft 404 / too short" --> X3["Mark failed + alert"]
    E -- Yes --> F["SHA-256 hash of clean text"]
    F --> G{"Same as last<br/>processed hash?"}
    G -- Yes --> U["Unchanged: log check, stop"]
    G -- "No / first time" --> H["Save snapshot<br/>(status: pending)"]
    H --> J["LLM extracts structured fields"]
    J --> K["Normalize values + validate<br/>(schema, business rules, quote grounding)"]
    K --> L{"Valid?"}
    L -- No --> Q["Quarantine + alert<br/>(retried next run)"]
    L -- Yes --> M{"Tracked field changed?"}
    M -- No --> N1["Wording only: no new version"]
    M -- Yes --> S["SCD2: close old row, open new row"]
    S --> P["Weekly feed, dataset, dashboard"]
```

### Key ideas

| Idea | What it means |
| --- | --- |
| **Two gates** | Gate 1 checks the page loaded. Gate 2 checks it is a real visa page, not a CAPTCHA or an error page returned with HTTP 200. |
| **Hash first, LLM second** | Comparing hashes costs nothing. The LLM runs only when the text actually changed. |
| **Field-level compare** | A new version is created only when a tracked field (fee, stay, entries…) changes, not when wording changes. |
| **SCD Type 2 history** | Old rows are closed, never overwritten, so any past date can be queried. |
| **Quarantine, not crash** | Bad or unsupported LLM output is held for review and retried; it never reaches the public data. |
| **Replayable** | Raw HTML and clean text are stored, so extraction can be re-run with a new prompt or model without scraping again. |

---

## Data Model

```mermaid
erDiagram
    sources ||--o{ fetch_log : "checked in"
    sources ||--o{ raw_snapshots : "has"
    raw_snapshots ||--o{ visa_rules_history : "source of"
    raw_snapshots ||--o{ quarantine : "may go to"
    visa_rules_history ||--o{ changes_feed : "produces"

    sources {
        string id PK
        string country
        string passport
        string url
        bool active
    }
    fetch_log {
        int id PK
        string source_id FK
        datetime fetched_at
        string outcome
        int http_status
    }
    raw_snapshots {
        int id PK
        string source_id FK
        string content_hash
        text clean_text
        bytes raw_html_gz
        string processing_status
        datetime fetched_at
    }
    visa_rules_history {
        int id PK
        string country
        string passport
        string visa_type
        int max_stay_days
        decimal fee_amount
        string fee_currency
        date effective_from
        date observed_at
        date valid_from
        date valid_to
        bool is_current
        int snapshot_id FK
        string model_version
        string prompt_version
    }
    quarantine {
        int id PK
        int snapshot_id FK
        string reason
        datetime resolved_at
    }
    changes_feed {
        int id PK
        int history_id FK
        string field
        string old_value
        string new_value
        string change_type
    }
```

**Query: what was the rule on a given date?**

```sql
SELECT *
FROM visa_rules_history
WHERE country = 'US'
  AND passport = 'IN'
  AND visa_type = 'B1/B2'
  AND valid_from <= DATE '2026-03-01'
  AND (valid_to IS NULL OR valid_to > DATE '2026-03-01');
```

---

## Tech Stack

| Area | Tool |
| --- | --- |
| Language | Python 3.12 |
| Fetching | Playwright (Chromium) |
| Cleaning | selectolax / trafilatura |
| Database | PostgreSQL (SQLite for local dev), SQLAlchemy, Alembic |
| Validation | Pydantic v2 |
| Extraction | Anthropic API (structured output, pinned model) |
| Scheduling | GitHub Actions (weekly cron) |
| Dashboard | Streamlit |
| Export | Parquet + CSV |
| Quality | pytest, ruff, mypy |

---

## Project Structure

```
visa-policy-monitor/
├── config/                 # sources.yaml, settings.yaml
├── migrations/             # Alembic migrations
├── src/visa_policy_monitor/
│   ├── fetch/              # Playwright fetch + retries (Gate 1)
│   ├── clean/              # HTML -> normalized text
│   ├── health/             # Gate 2 content checks
│   ├── hashing.py
│   ├── extract/            # LLM schema, prompt, client
│   ├── validate/           # business rules, grounding, value normalization
│   ├── history/            # field compare + SCD2
│   ├── publish/            # weekly feed + dataset export
│   ├── db/                 # models + repository
│   ├── alerts.py
│   ├── pipeline.py
│   └── cli.py
├── dashboard/app.py        # Streamlit dashboard
├── tests/                  # unit tests, fixtures, golden set
└── .github/workflows/      # CI + weekly run
```

---

## Getting Started

> These commands describe the planned v1 interface.

```bash
# 1. Clone and install
git clone https://github.com/<your-username>/visa-policy-monitor.git
cd visa-policy-monitor
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
playwright install chromium

# 2. Configure
cp .env.example .env          # add DATABASE_URL, ANTHROPIC_API_KEY, ALERT_WEBHOOK_URL

# 3. Create the database
alembic upgrade head

# 4. Run
python -m visa_policy_monitor.cli run                       # all sources
python -m visa_policy_monitor.cli run --source us-b1b2      # one source
python -m visa_policy_monitor.cli reprocess --status quarantined
python -m visa_policy_monitor.cli export

# 5. Dashboard
streamlit run dashboard/app.py
```

### Adding a source

Add an entry to `config/sources.yaml`:

```yaml
- id: us-b1b2
  country: US
  passport: IN
  url: https://travel.state.gov/...
  expected_keywords: ["visa", "stay"]
  min_length: 800
```

---

## Outputs

1. **Weekly changes feed**: every rule change from the last 7 days, old value → new value, with a source link.
2. **Public dataset**: full history as Parquet and CSV, with a generated `CHANGELOG.md`.
3. **Dashboard**: country search, rule timeline, recent changes, and a freshness badge per source.

Every published value links to the snapshot it came from and the exact quote on the page.

---

## Failure Handling

| Failure | Response |
| --- | --- |
| Timeout, 429, 5xx | Retry with backoff, then alert |
| 404 or unexpected redirect | No retry; alert that the URL may have moved |
| CAPTCHA, block page, soft 404, empty page | Fail Gate 2, alert, no extraction |
| LLM output invalid or out of range | Quarantine, alert, retry next run |
| Quote not found on page | Treated as possible hallucination, quarantined |
| Visa type missing from page | Alert; closed only after 2 missed runs or reviewer approval |

---

## Known Limitations

- **Weekly checks:** a change is detected up to 7 days after it happens. When a page states an effective date, that date is used instead.
- **One passport in v1:** rules often depend on nationality; more passports come later.
- **Blocking:** some sites block automated browsers; a proxy may be needed.
- **PDFs:** rules published only as PDFs have limited support in v1.
- **Not legal advice:** always confirm with the official source before travelling.

---

## Roadmap

- [ ] M1: Repo, config, database
- [ ] M2: Fetch, clean, health gate, hashing
- [ ] M3: LLM extraction + validation
- [ ] M4: SCD2 history + CLI
- [ ] M5: Feed, dataset export, dashboard
- [ ] M6: Golden-set accuracy in CI + weekly cron

---

## Contributing

Issues and pull requests are welcome. To add a country, open an issue with the official URL and a sample of the rules on the page.

## License

MIT, see [LICENSE](LICENSE).
