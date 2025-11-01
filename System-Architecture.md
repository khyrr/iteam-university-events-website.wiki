---

## 🏗️ System Architecture

            ┌────────────────────┐
            │   Mobile Device    │
            └─────────┬──────────┘
                      │  IMEI
                      ▼
            ┌────────────────────┐
            │       MSC          │
            │ (Mobile Switching) │
            └─────────┬──────────┘
                      │  REST API Call
                      ▼
            ┌────────────────────┐
            │  FastAPI Backend   │
            │  /verify/imei      │
            └─────────┬──────────┘
                      │  SQL Query
                      ▼
            ┌────────────────────┐
            │   PostgreSQL DB    │
            └────────────────────┘
