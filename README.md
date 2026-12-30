# AI-Powered-Smart-Healthcare-Supply-Chain-Intelligence-System



┌──────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                 1. CLIENT PRESENTATION TIER                                     │
│                                                                                                  │
│   ┌──────────────────────────────────────────────────────────────────────────────────────────┐   │
│   │                    Hospital Procurement Officer / Clinical Admin                         │   │
│   └─────────────────────────────────────────────┬────────────────────────────────────────────┘   │
│                                                 ▼                                                │
│   ┌─────────────────────────── Single-Page Application (index.html) ─────────────────────────┐   │
│   │                                                                                          │   │
│   │  [Header KPI Bar]         [Risk Priority Queue]        [SKU Detail Drawer & Fan Chart]   │   │
│   │  • Critical SKU counts    • Composite risk ranking     • Chart.js Quantile Fan Chart     │   │
│   │  • Overdue units alerts   • Branch & category filters  • 80% CI & p95 Hazard Limits      │   │
│   │  • Expiry loss value      • Real-time text search      • What-If Surge Demand Sliders    │   │
│   │                           • FEFO stock indicators      • AI Clinical Risk Rationale      │   │
│   │                                                                                          │   │
│   │  [Lateral Transfers Tab]  [Procurement POs Tab]        [Intelligence & Compliance Tab]   │   │
│   │  • Surplus re-balancing   • Budget-constrained recs    • Supplier delivery scorecards    │   │
│   │  • 1-Click dispatch       • Batch PO generator         • EWMA/CUSUM anomaly flags        │   │
│   │  • Transfer audit ledger  • CSV export                 • Executive compliance modal      │   │
│   │                                                                                          │   │
│   │  [User Session Pill]      [Interactive Login Modal]                                      │   │
│   │  • Facility context       • Role-based interface                                         │   │
│   └─────────────────────────────────────────────┬────────────────────────────────────────────┘   │
│                                                 ▼                                                │
│   ┌──────────────────────────── Modular Application Logic (ES6) ─────────────────────────────┐   │
│   │  auth.js (Login & Roles)   ◄──►  ui.js (Toasts & Cards)   ◄──►  charts.js (Fan Chart)    │   │
│   │  riskTable.js (Catalog)    ◄──►  detailDrawer.js (Surge)  ◄──►  operations.js (PO/Xfer)  │   │
│   │  intelligence.js (Sentinel)◄──►  config.js (State/URL)    ◄──►  api.js (Fetch Client)    │   │
│   └─────────────────────────────────────────────┬────────────────────────────────────────────┘   │
│                                                 │ HTTP JSON (REST API) + Bearer Token            │
│                                                 │ Port 8000                                      │
├─────────────────────────────────────────────────┼────────────────────────────────────────────────┤
│                                                 ▼                                                │
│                                 2. BACKEND API & ROUTING GATEWAY                                 │
│                                                                                                  │
│   ┌─────────────────────────── FastAPI Application (main.py) ────────────────────────────────┐   │
│   │  CORS Middleware  •  In-Memory Token Auth  •  Pydantic Schemas  •  Scoped Cache (state.py)│   │
│   └───────┬──────────────┬──────────────┬──────────────┬──────────────┬──────────────┬───────┘   │
│           │              │              │              │              │              │           │
│           ▼              ▼              ▼              ▼              ▼              ▼           │
│         /auth       /dashboard     /inventory     /procurement    /transfers    /simulations     │
│         /me         /categories    /anomalies     /suppliers      /dispatch     /audit /explain  │
│                                                                                                  │
│   [Server-Side Isolation Layer]                                                                  │
│   • resolve_branch_scope(): Branch users strictly locked to their assigned hospital facility     │
│   • require_admin(): Blocks branch users from cross-facility transfers and macro stress-testing │
├──────────────────────────────────────────────────────────────────────────────────────────────────┤
│                               3. INTELLIGENCE & ANALYTIC ENGINES                                 │
│                                                                                                  │
│   ┌──────────────────────────────┐  ┌──────────────────────────────┐  ┌──────────────────────┐   │
│   │   forecasting.py             │  │   risk_scoring.py            │  │ anomaly_detection.py │   │
│   │   • XGBoost Quantile Reg.    │  │   • Monte Carlo Stockout     │  │ • Control Chart EWMA │   │
│   │   • p10, p50, p90, p95       │  │     Vectorized 5,000 runs    │  │ • CUSUM Drift Test   │   │
│   │   • Non-crossing pinball     │  │   • FEFO Expiry Projection   │  │ • Ground-truth recall│   │
│   │   • In-memory forecast cache │  │   • Criticality Weighting    │  │   validation (80%)   │   │
│   └──────────────┬───────────────┘  └──────────────┬───────────────┘  └──────────┬───────────┘   │
│                  │                                 │                             │               │
│                  ▼                                 ▼                             ▼               │
│   ┌──────────────────────────────┐  ┌──────────────────────────────┐  ┌──────────────────────┐   │
│   │   procurement_optimizer.py   │  │   llm_explain.py             │  │ data_loader.py       │   │
│   │   • Greedy budget allocator  │  │   • Multi-Provider Gateway   │  │ • Pandas In-Memory   │   │
│   │   • Lateral transfer finder  │  │   • OpenAI / Claude / Groq   │  │ • Clean Schema Store │   │
│   │   • Emergency reserve floors │  │   • Auditable Rule Fallback  │  │ • Fast O(1) Indexing │   │
│   └──────────────────────────────┘  └──────────────────────────────┘  └──────────┬───────────┘   │
├──────────────────────────────────────────────────────────────────────────────────┼───────────────┤
│                                                                                  ▼               │
│                            4. RELATIONAL DATABASE & DATA LAKE (MySQL 8.0 / CSV)                  │
│                                                                                                  │
│   [MySQL: supply_chain_db]                   [Standalone SQL Dump & CSV Flat Lake]               │
│   • branches            • suppliers          • data/schema.sql (DDL + Indexes)                   │
│   • medicines           • consumption_hist   • data/supply_chain.sql (Full Data Dump)            │
│   • inventory_snapshot  • procurement_hist   • data/*.csv (Seed Data Lake & Resilient Fallback)  │
│   • supply_events       • usage_anomalies    • scripts/migrate_to_mysql.py (Auto-Migrator)       │
│   • dispatched_transfers (Audit Ledger)                                                          │
└──────────────────────────────────────────────────────────────────────────────────────────────────┘
