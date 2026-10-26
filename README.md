# ChurnPulse: Automated Customer Churn Prevention & RFM Scoring Engine

An automated e-commerce retention pipeline that ingests customer transactional and behavior data from **Shopify**, computes dynamic Recency, Frequency, and Monetary (RFM) customer health scores via a **Python** analysis engine, syncs enriched profiles to **Klaviyo**, and visualizes cohort retention metrics in **Looker Studio**.

---

## Technical Architecture & Data Flow

```text
[ Shopify Storefront / Admin API ] 
              │ (Order & Customer Webhooks)
              ▼
    ┌───────────────────┐
    │ n8n Orchestration │
    └───────────────────┘
              │ (Normalized Payload)
              ▼
    ┌───────────────────┐
    │ Python Analytics  │
    │  (RFM Scoring)    │
    └───────────────────┘
         │              │
         ▼              ▼
┌─────────────────┐  ┌──────────────────┐
│  Klaviyo API    │  │  Looker Studio   │
│ (Dynamic Flows) │  │  (Data Warehouse)│
└─────────────────┘  └──────────────────┘
```

---

## Core Engineering Achievements

* **Deterministic RFM Health Scoring:** Engineered an algorithm in Python (`Pandas` / `NumPy`) that evaluates transactional recency, purchase frequency, and monetary value to classify customers into discrete risk tiers without heuristic bias.
* **Bi-Directional Event Synchronization:** Built asynchronous webhook pipelines in n8n to capture real-time order completions and customer updates from Shopify, reducing data latency between storefront actions and CRM profile updates to under 500ms.
* **Targeted Lifecycle Activation:** Programmatically enriched Klaviyo subscriber profiles with custom event metrics and tags (`churn_risk_tier`, `rfm_score`), triggering automated win-back and replenishment campaigns based on behavioral thresholds.
* **Scalable Data Schema & Persistence:** Designed a unified customer ledger structure supporting both local development testing (via synthetic data generators) and live Shopify Admin API payloads.

---

## Tech Stack & Infrastructure

| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Data Ingestion** | Shopify Admin API / Webhooks | Captures raw order events, line items, and customer transaction histories |
| **Pipeline Orchestration** | n8n (Self-Hosted / Production) | Handles event routing, payload transformation, and API rate-limit management |
| **Analytics & Scoring** | Python 3.x (`Pandas`, `NumPy`, `Faker`) | Computes RFM matrices, customer health scores, and risk tier assignments |
| **CRM Activation** | Klaviyo REST API | Receives dynamic profile updates, custom metrics, and event triggers |
| **Business Intelligence** | Looker Studio / GA4 | Visualizes executive metrics, cohort retention, and churn forecasting |

---

## RFM Matrix & Risk Classification Rules

The scoring engine processes customer records through a mathematical evaluation matrix, calculating scores across three core dimensions (scaled 1–5):

| Parameter | Metric Definition | Scoring Weight |
| :--- | :--- | :--- |
| **Recency (R)** | Days elapsed since the customer's most recent order | 40% |
| **Frequency (F)** | Total count of successfully fulfilled orders | 30% |
| **Monetary (M)** | Total cumulative spend across customer lifetime | 30% |

### Segment Mapping Strategy

```json
{
  "segments": [
    {
      "tier": "Champions / VIP",
      "criteria": "R >= 4 AND F >= 4 AND M >= 4",
      "action": "Trigger VIP Early Access & Loyalty Reward Flows"
    },
    {
      "tier": "At-Risk",
      "criteria": "R <= 2 AND F >= 3 AND M >= 3",
      "action": "Trigger Win-Back Discount & Re-Engagement Flow"
    },
    {
      "tier": "Lost / Churned",
      "criteria": "R == 1 AND F <= 2",
      "action": "Suppress High-Frequency Marketing / Add to Sunset Segment"
    }
  ]
}
```

---

## Repository Structure

```text
├── src/
│   ├── rfm_calculator.py    # Python scoring logic and Pandas data manipulation
│   ├── generator.py         # Synthetic e-commerce order/customer payload generator
│   └── klaviyo_sync.py      # REST API connector for enrichment and tagging
├── workflows/
│   └── churnpulse_n8n.json  # Sanitized n8n workflow definition
├── config/
│   └── settings.env.example # Environment variable template for API keys
├── LICENSE                  # MIT License
└── README.md                # Technical project documentation
```

---

## Deployment & Local Execution

### 1. Prerequisites & Environment Setup
Clone the repository and set up the Python execution environment:

```bash
git clone https://github.com/sUBITCHAKA-NAGASUNDARAM/ChurnPulse.git
cd ChurnPulse
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 2. Configuration
Copy the configuration template and populate your credentials:

```bash
cp config/settings.env.example .env
```

Define the following environment variables:
```env
SHOPIFY_STORE_URL=your-store.myshopify.com
SHOPIFY_ADMIN_TOKEN=shpat_xxxxxxxxxxxxxxxxxxxxxxxx
KLAVIYO_PRIVATE_API_KEY=pk_xxxxxxxxxxxxxxxxxxxxxxxx
```

### 3. Pipeline Execution
Execute the pipeline locally to run test evaluations against synthetic or staged payloads:

```bash
python src/rfm_calculator.py --input data/sample_orders.json --export klaviyo
```

---

## License

Distributed under the [MIT License](LICENSE).
