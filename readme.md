# ChurnPulse: Win-Back Automation Built Around Margin and Stock

An automated e-commerce customer win-back workflow built with **n8n, Python, Google Sheets, Groq, Gemini, and Klaviyo**. Unlike standard win-back flows that send discounts to every lapsed buyer automatically, ChurnPulse checks SKU profit margins, available stock, and approval rules before triggering an offer in Klaviyo.

Walkthrough (2:28): https://youtu.be/qIrqB5nbdOQ

<img width="1322" height="727" alt="Screenshot 2026-12-15 113654" src="https://github.com/user-attachments/assets/f0025aa5-8752-453b-b545-b23bf7427924" />


---

## Architecture and Data Flow

```text
[ Customer & Order Data / Google Sheets ]
                   │
                   ▼
       ┌───────────────────────┐
       │   n8n Workflow Engine │
       └───────────────────────┘
                   │
                   ▼
       ┌───────────────────────┐
       │  RFM, Margin & Stock  │
       │   Evaluation Logic    │
       └───────────────────────┘
          │               │
          ▼               ▼
┌───────────────────┐  ┌─────────────────────┐
│ Groq / Gemini /   │  │ Google Sheets       │
│ Static Copy Rules │  │ Approval Queue      │
└───────────────────┘  └─────────────────────┘
          │                       │
          └───────────┬───────────┘
                      ▼
          ┌───────────────────────┐
          │    Klaviyo API        │
          │ (Idempotent Events)   │
          └───────────────────────┘
```

---

## Core Engineering Achievements

* **Margin and Stock Checks Before Offers:** Evaluates product margin floors and stock levels against safety thresholds before allowing a discount, helping avoid promos on low-margin or tight-inventory items.
* **Multi-Tier Copy Generation with Fallback:** Uses **Groq** and **Google Gemini** to draft win-back copy and falls back to fixed static templates if model calls fail or hit limits, keeping workflow runs moving without broken sends.
* **Human Approval Queue in Google Sheets:** Routes eligible campaigns through a **Google Sheets** approval queue so team members can review, approve, or hold sends before dispatch.
* **Duplicate-Send Protection for Klaviyo:** Tracks prior sends and cooldown states so retries or re-runs do not push duplicate win-back events to the same customer.

---

## Tech Stack & Infrastructure

| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Workflow Orchestration** | n8n (Self-hosted / Docker) | Coordinates triggers, branching logic, and API calls |
| **Scoring & Logic** | Python, JavaScript | Computes RFM tiers, margin checks, and stock rules |
| **Copy Generation** | Groq API, Google Gemini API, Static Templates | Generates win-back copy with fallback to static templates |
| **Queue & State** | Google Sheets | Stores input rows, SKU margin/stock data, and approval status |
| **CRM & Messaging** | Klaviyo API | Receives approved win-back events and profile updates |

---

## RFM Matrix & Risk Classification Rules

Customer records are scored across Recency, Frequency, and Monetary value (scaled 1-5) alongside margin and inventory checks:

| Parameter | Metric Definition | Weight |
| :--- | :--- | :--- |
| **Recency (R)** | Days since the customer's most recent order | 40% |
| **Frequency (F)** | Number of completed orders | 30% |
| **Monetary (M)** | Total spend across customer history | 30% |

### Segment Mapping Strategy

```json
{
  "segments": [
    {
      "tier": "Champions / VIP",
      "criteria": "R >= 4 AND F >= 4 AND M >= 4",
      "action": "Route to retention/loyalty flow without unnecessary discounting"
    },
    {
      "tier": "At-Risk",
      "criteria": "R <= 2 AND F >= 3 AND M >= 3",
      "action": "Check margin floor and safety stock, queue for approval, then trigger Klaviyo win-back"
    },
    {
      "tier": "Lost / Churned",
      "criteria": "R == 1 AND F <= 2",
      "action": "Hold from heavy promotional sends or route to low-frequency win-back"
    }
  ]
}
```

---

## Repository Structure

```text
├── workflows/
│   └── churnpulse_winback_engine.json   # Sanitized n8n workflow JSON
├── scripts/
│   └── rfm_margin_scoring.py            # RFM scoring and margin/stock check logic
├── templates/
│   └── fallback_copy_templates.json     # Static fallback templates
├── assets/
│   └── architecture-diagram.png         # Workflow diagram
├── LICENSE                              # MIT License
└── README.md                            # Project documentation
```

---

## License

Distributed under the [MIT License](LICENSE).
