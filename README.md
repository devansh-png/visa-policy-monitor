# visa-policy-monitor
Scrapes official government visa pages every week, uses SHA-256 hashing to detect changes, extracts rules (visa type, max stay, fee) with an LLM only when a page changes, validates them, and stores every version (SCD Type 2). Answers "what was the rule on a given date?"
