# ChurnPulse — Margin-Safe E-Commerce Win-Back Automation Engine

**ChurnPulse** is an automated customer retention and win-back engine built with **n8n, Python, Google Sheets, Groq, Gemini, and Klaviyo**. 

Unlike standard lifecycle flows that automatically fire discounts to every lapsed buyer, ChurnPulse validates **product margin floors**, **real-time safety stock**, and **human approval rules** before dispatching any incentive to Klaviyo—ensuring customer recovery never erodes net profit.

---

## 🎥 Walkthrough (2:28)

Watch the end-to-end architecture walkthrough covering RFM segmentation, margin and stock checks, multi-tier AI fallback, Google Sheets approval locking, and live Klaviyo event dispatch:

▶️ **[Watch ChurnPulse Walkthrough on YouTube](https://youtu.be/qIrqB5nbdOQ)**  
Direct link: `https://youtu.be/qIrqB5nbdOQ`

---

## 🎯 The Business Problem

Most e-commerce win-back campaigns optimize for conversion rate rather than contribution margin. When a discount triggers automatically:
* Low-margin SKUs lose money on every recovered order.
* Fast-moving or low-stock products get discounted unnecessarily, draining safety stock.
* High-intent customers who would have repurchased at full price receive margin-eroding coupons.
* API retries or re-runs risk sending duplicate win-back messages to the same customer.

**ChurnPulse** solves this by placing deterministic business rules and human-in-the-loop governance between customer segmentation and campaign execution.

---

## 🏗️ System Architecture & Workflow Logic

1. **RFM Segmentation & Churn-Risk Scoring**
   * Evaluates customer purchase recency, frequency, and monetary value to isolate high-value at-risk segments.
2. **Deterministic Margin & Inventory Guardrails**
   * Checks SKU-level contribution margins against a minimum profitability floor before approving any discount tier.
   * Validates available inventory against safety-stock thresholds so low-stock items are excluded from promotional offers.
3. **Resilient Multi-Tier Copy Generation**
   * Generates personalized win-back copy using **Groq** (`Llama 3.3 70B`) as primary inference, falls back to **Google Gemini** if rate-limited or unavailable, and routes to **deterministic static templates** if all LLM endpoints fail—guaranteeing zero broken sends.
4. **Human-in-the-Loop Governance (Google Sheets)**
   * Stages eligible offers in a structured **Google Sheets** approval queue where operators can review, approve, or hold high-impact campaigns prior to dispatch.
5. **Idempotent Klaviyo Event Dispatch**
   * Pushes approved customer profiles and dynamic offer attributes to **Klaviyo** via API with duplicate-send protection (`idempotency` tracking) so no customer receives repeat offers within the cooldown window.

---

## 🛠️ Tech Stack

* **Orchestration:** n8n (Self-hosted / Docker)
* **Data Processing & Scoring:** Python, JavaScript (n8n Code Nodes)
* **LLMs & Fallback:** Groq API, Google Gemini API, Static Template Fallback
* **Approval Queue & State Store:** Google Sheets
* **Execution & Delivery:** Klaviyo API

---

## 📂 Repository Structure

```text
├── workflows/
│   └── churnpulse_winback_engine.json   # Importable n8n workflow JSON
├── scripts/
│   └── rfm_margin_scoring.py            # RFM segmentation & margin/stock evaluation logic
├── templates/
│   └── fallback_copy_templates.json     # Deterministic static fallback messages
├── assets/
│   └── architecture-diagram.png         # System workflow diagram
└── README.md