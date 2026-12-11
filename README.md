# Multimodel-Document-Analysis-

Multimodal Transformer-Based Intelligent Document Understanding, Institutional Financial Intelligence, and AI-Powered Tax Preparation System.

---

## 📌 Architecture Overview

This project provides an end-to-end multimodal document analysis and automated filing framework:

1. **Multimodal Document AI (LayoutLMv3)**: Token-level and entity-level extraction across scanned invoices, receipts, and government forms (SROIE, FUNSD, CORD datasets) using 2D spatial layout coordinates, visual features, and OCR text.
2. **Institutional Financial Document Intelligence Platform (Phases 11–16)**:
   - Multi-document batch ingestion & SHA-256 deduplication
   - Document registry, multi-criteria search, pagination, and audit trails
   - Financial analytics dashboards (Plotly KPIs, Indian Fiscal Year Apr–Mar cycles, HHI category concentration)
   - Rule-based anomaly detection & duplicate discrepancy triage
   - Institutional report generation (PDF, 7-sheet Excel, CSV, JSON)
3. **AI-Powered Indian Income Tax Return (ITR-1 SAHAJ) Preparation System**:
   - Automated ingestion of Form 16 (Part A & B), Salary Slips, Bank Interest Certificates, AIS/TIS, and Form 26AS
   - Cross-document financial reconciliation with exact monetary precision (`Decimal`)
   - Rule 12 statutory eligibility engine for ITR-1
   - Deterministic dual-regime tax optimization (Old vs. New Section 115BAC)
   - Official Draft-07 schema JSON export ready for the Income Tax Department offline utility

---

## 🚀 Quick Start & Running the Applications

All application components are located in the [`multimodal-document-ai`](./multimodal-document-ai) directory.

### Environment Setup

```bash
cd multimodal-document-ai
# Create and activate environment
python -m venv .venv312
.\.venv312\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Running Streamlit Applications

```bash
cd multimodal-document-ai

# 1. Launch the 8-Screen Income Tax Return (ITR-1) Preparation System
streamlit run app_tax.py

# 2. Launch the Institutional Financial Document Intelligence Platform
streamlit run app_phase11.py

# 3. Launch the Multimodal Document AI Benchmark Application
streamlit run app.py
```

---

## 🧪 Testing

The repository contains an exhaustive automated test suite covering all modules:

```bash
cd multimodal-document-ai
pytest tests/ -v
```

