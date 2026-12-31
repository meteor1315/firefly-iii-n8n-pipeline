# Self-Hosted Personal Finance Pipeline: Firefly III + Enable Banking (PSD2) + n8n 3.0 + AI

**🇬🇧 English** | **[🇫🇷 Lire en français](README.fr.md)**

![Self-Hosted](https://img.shields.io/badge/Self--Hosted-100%25-059669?style=flat-square)
![Network](https://img.shields.io/badge/Tailscale_Sidecars-0_Open_Ports-0F172A?style=flat-square)
![Orchestration](https://img.shields.io/badge/n8n-3.0%2B-EA4B71?style=flat-square)
![Ledger](https://img.shields.io/badge/Firefly_III-API_Sync-2563EB?style=flat-square)
![Open Banking](https://img.shields.io/badge/Enable_Banking-PSD2_RS256-4F46E5?style=flat-square)

Architecture write-up and field notes on building a **100% self-hosted, zero-open-port personal finance pipeline** that aggregates multiple European bank accounts via Open Banking (PSD2), pairs cross-bank internal transfers without duplicates, categorizes strictly new expenses with AI, and maintains penny-accurate historical balances in **Firefly III** and an incremental **n8n 3.0 Data Table**.

---

## Why This Architecture Exists

Connecting bank accounts to an open-source ledger looks straightforward on paper. In practice, as soon as you combine a traditional bank, multi-currency fintech accounts, and transfers between your own accounts, naive "import everything first, clean up duplicates later" pipelines break down:

- Cross-bank transfers (debit on Bank A today, credit on Bank B 1 to 4 days later) get imported twice and inflate account balances.
- Deleting mirror deposits permanently causes standard importers to re-import them on the next run, while trashing them around rolling lookback windows creates edge-case duplicates.
- Calling an AI model on every nightly sync wastes tokens re-classifying transactions that were already categorized days ago.

Instead of stacking post-import cleanup patches, this pipeline computes a **pure pre-write differential** directly against the **Firefly III API** before calling AI or writing a single record.

---

## Pipeline Architecture

```mermaid
flowchart TB
    subgraph S1["1. Daily Open Banking & Ledger Fetch (n8n 3.0 - 22:00)"]
        direction LR
        T["Plan: 22:00 Schedule\n+ auto-create Data Table"] --> EB["Enable Banking API (PSD2 - RS256 JWT)\nLive balances + recent transactions\n(checking & multi-currency fintech accounts)"]
        EB --> FF_R["Read Firefly III API\nAsset accounts + recent history"]
    end

    subgraph S2["2. Pure Differential Engine & Surgical AI (Zero Duplicates)"]
        direction LR
        D["Differential Filter\n• Skips already-imported entry references\n• Pairs cross-bank internal transfers (±4 days)\n• Auto-links checking-to-savings transfers\n• Filters out pending card holds (PDNG)"] -->|"Strictly new or uncategorized"| AI["TypeSafe AI\nTargeted expense categorization\nonly on delta rows"]
        AI --> M["Merge synchronized\nitems"]
        D -->|"Already categorized (0 AI calls)"| M
    end

    subgraph S3["3. Incremental Storage & Zero-Open-Port Stack (Proxmox LXC + Docker)"]
        direction LR
        OUT_START["Validated stream"] --> DT["n8n Data Table (Bank Expenses)\nStrictly incremental append + CSV / Excel"]
        OUT_START --> FF_W["Write Firefly III API\nPOST new operations / PUT categories\n(0 calls when already up to date)"]
        FF_W --> FF_DB[("Firefly III + MariaDB")]
        TS["Tailscale Sidecars\nPrivate HTTPS • 0 exposed host ports"] -.-> FF_DB
    end

    S1 --> S2 --> S3

    classDef trigger fill:#FEF3C7,stroke:#D97706,stroke-width:2px,color:#0F172A;
    classDef api fill:#EFF6FF,stroke:#2563EB,stroke-width:2px,color:#0F172A;
    classDef core fill:#EEF2FF,stroke:#4F46E5,stroke-width:2px,color:#0F172A;
    classDef ai fill:#FAF5FF,stroke:#9333EA,stroke-width:2px,color:#0F172A;
    classDef out fill:#ECFDF5,stroke:#059669,stroke-width:2px,color:#0F172A;
    classDef infra fill:#F1F5F9,stroke:#0F172A,stroke-width:2px,color:#0F172A;

    class T trigger;
    class EB,FF_R api;
    class D,M core;
    class AI ai;
    class OUT_START,DT,FF_W out;
    class TS,FF_DB infra;
```

---

## How the 4 Core Layers Work

### 1. Private Hosting with Zero Open Ports
- **Firefly III** and **MariaDB** run inside Docker Compose (on a Proxmox LXC container) behind dedicated **Tailscale sidecars** (`network_mode: service:ts-<name>`).
- Automatic HTTPS certificates are served exclusively on the private tailnet via `tailscale serve`. Zero ports are exposed on the host firewall or public Internet.

### 2. Direct Open Banking Aggregation (PSD2)
- Every evening at `22:00`, a single **n8n 3.0** workflow signs a short-lived `RS256` JWT and queries **Enable Banking** directly across 3 financial institutions (traditional checking account + multi-currency fintech accounts).
- Retrieves live sub-account balances and recent transactions without relying on any third-party consumer budget cloud.

### 3. Pure Differential Sync via API (Zero Duplicates)
Before writing anything, n8n compares incoming bank records against Firefly III's REST API:
- **Idempotent reference matching:** Any bank `entry_reference` already recorded in Firefly III is skipped immediately.
- **Cross-bank transfer pairing:** Both legs of an internal transfer (debit on Bank A, credit on Bank B arriving up to 4 days later, even across the boundary of a 7-day rolling lookback window) are paired and merged into a single Firefly III `transfer`.
- **PSD2 savings account workaround:** Under European PSD2 rules, regulated APIs only expose *payment accounts* (`CACC`), which means French banks exclude regulated savings accounts (*Livret*) from Open Banking responses. Because every transfer to or from a French savings account legally transits through the main checking account, the differential filter detects the savings account reference on the checking leg and updates the savings account automatically in Firefly III.
- **Pending card hold filtering:** Temporary card authorizations (`PDNG`) are excluded from permanent storage until settled (`BOOK`).
- **Clean counterparty extraction:** Raw SEPA and card remittance strings are normalized into clean merchant and sender names at creation time.

### 4. Surgical AI Categorization & Incremental Storage
- **TypeSafe AI** is called **strictly** on brand-new expenses or existing withdrawals missing a category. When everything is already up to date, the workflow makes **0 AI calls** and **0 Firefly III write requests**.
- Settled expenses are appended chronologically to an auto-created native **n8n Data Table** (`Bank Expenses`, checked by `External_ID` so historical rows never duplicate), alongside downloadable `.csv` (UTF-8 BOM) and `.xlsx` exports.

---

## Approach Comparison

| Capability | Bulk Import + Post-Cleanup | Pure Differential API Pipeline | Consumer Cloud Budget Apps |
| --- | --- | --- | --- |
| **Zero duplicates on delayed cross-bank transfers** | — | ✓ | — |
| **Zero AI calls & zero API writes when already synced** | — | ✓ | — |
| **Cumulative table history without overwriting files** | — | ✓ | ✓ |
| **100% self-hosted data & zero open server ports** | ✓ | ✓ | — |
| **Compatible with n8n 3.0 (`binaryMode: separate` & SSRF)** | — | ✓ | — |

---

## 3 Debugging Lessons Tutorials Never Mention

1. **Firefly III intra-day priority runs highest-first**  
   In Firefly III, a higher intra-day `order` value is executed *first* within the same date. Without adjusting priorities, same-day card purchases are subtracted before an incoming transfer on that day, creating phantom negative historical dips (`balance_after < 0`) even when the end-of-day balance is positive.

2. **Clearing the web cache does not recalculate intermediate balances**  
   Flushing the web cache (`/flush`) after editing historical transactions or opening balances leaves stale `balance_after` values in MariaDB. Rebuilding clean running balances requires:
   ```bash
   php artisan firefly-iii:refresh-running-balance --force
   php artisan cache:clear
   ```

3. **n8n 3.0 SSRF protection blocks internal containers by default**  
   Starting with **n8n 3.0**, outbound HTTP requests to private Docker or Tailscale hostnames are blocked by SSRF protection unless explicitly whitelisted in your n8n environment:
   ```env
   N8N_SSRF_ALLOWED_HOSTNAMES=firefly-iii,ts-firefly
   ```
   *(n8n 3.0 also replaces legacy in-memory binary storage with `binaryMode: "separate"` for CSV/Excel exports.)*

---

## Companion Stack & n8n 3.0 Template

- **Firefly III + MariaDB + Tailscale Sidecars Stack (1-command install, 0 open ports + Enable Banking setup guide):**  
  👉 **[https://github.com/meteor1315/firefly-iii](https://github.com/meteor1315/firefly-iii)** *(see `deploy/tailscale-stack`)*
- **n8n 3.0 Workflow Template (Enable Banking + differential Firefly III sync + Data Table + TypeSafe AI):**  
  👉 **[Classify bank expenses from Enable Banking with TypeSafe AI and Firefly III on n8n.io](https://n8n.io/workflows/26209-classify-bank-expenses-from-enable-banking-with-typesafe-ai-and-firefly-iii/)** *(official n8n Creators template `#26209`)*

---

## License

Released under the [MIT License](LICENSE).