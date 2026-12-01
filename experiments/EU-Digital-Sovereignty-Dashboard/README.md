# EU Digital Sovereignty Dashboard

## Executive Summary

The EU Digital Sovereignty Dashboard is an executive Business Intelligence tool built with Power BI that visualizes the strategic infrastructure crisis facing Europe. It enables non-technical decision-makers to understand network traffic concentration, infrastructure investment deficits, Chinese vendor dependency, and regulatory risks across EU member states.

**Status:** Phase 0 (Data Source Discovery) — BLOCKING all further phases pending source approval per DEC-006.

---

## Business Problem

Large digital platforms (Netflix, YouTube, Google, Meta, TikTok) generate the majority of network traffic while telecommunications operators continue financing the physical infrastructure. Chinese vendors (Huawei, ZTE) are increasing participation in critical digital infrastructure through low-cost network equipment. This combination creates measurable risks to European digital sovereignty.

### Primary Business Questions

1. Who generates the majority of network traffic?
2. Who finances network infrastructure?
3. Is there a measurable CAPEX deficit?
4. Is there a dependency on non-European infrastructure vendors?
5. Which countries face the highest geopolitical risk?

---

## Strategic Context

- **Fair Share Debate:** The European Commission is evaluating whether large platforms should contribute to network infrastructure costs
- **Digital Decade:** EU targets 5G coverage for all populated areas and gigabit connectivity by 2030
- **5G Supplier Diversification:** ENISA has identified high-risk vendors and recommends diversification
- **Open Strategic Autonomy:** The EU seeks to reduce dependency on non-European technology providers

---

## Data Sources

Per **DEC-006**, all data must be sourced from real public sources. No synthetic or simulated data is permitted.

| Level | Source | Purpose |
|-------|--------|---------|
| L1 | Eurostat | Traffic volume, broadband penetration |
| L1 | OECD | CAPEX, investment, revenue indicators |
| L2 | Operator Reports (Telefonica, DT, Orange, Vodafone) | CAPEX validation |
| L3 | EC Digital Decade / Fair Share | Regulatory status |
| L3 | ENISA 5G Risk Assessments | Geopolitical risk scoring |
| L4 | Sandvine Global Internet Phenomena | Traffic composition |
| L4 | BEREC Reports | Market analysis, regulation |

Full details: `docs/DATA_SOURCE_INVENTORY.md`

---

## Data Dictionary

Complete data dictionary with column definitions, types, and source mappings:

[`docs/06_DATA_DICTIONARY.md`](docs/06_DATA_DICTIONARY.md)

---

## Data Model

### Star Schema

```
Dim_Calendario ─────┐
                    ├── Fact_Trafico
Dim_Paises ─────────┘
                    ┌── Fact_Trafico
Dim_Proveedores ────┘
```

### Tables

| Table | Type | Description |
|-------|------|-------------|
| Fact_Trafico | Fact | Traffic, CAPEX, revenue, risk scores |
| Dim_Paises | Dimension | Country metadata, region, risk |
| Dim_Proveedores | Dimension | Vendor metadata, HQ, market share |
| Dim_Calendario | Dimension | Date hierarchy for time intelligence |

---

## DAX Measures

| Measure | KPI | Description |
|---------|-----|-------------|
| Deficit de Inversion | Executive KPI | Investment gap % |
| Porcentaje Trafico Streaming | Executive KPI | Platform traffic share |
| Score Riesgo Geopolitico | Executive KPI | Geopolitical risk (0-1) |
| YOY Traffic Growth | Time Intel | Year-over-year traffic change |
| CAPEX por TB | Efficiency | Investment per traffic unit |

Full documentation: [`src_dax/measures.md`](src_dax/measures.md)

---

## Dashboard Architecture

### Pages

1. **Executive Overview** — 3 KPIs + key insights
2. **Traffic Analysis** — Traffic concentration, platform vs operator
3. **Investment Analysis** — CAPEX deficit by country
4. **Risk Matrix** — Geopolitical exposure by country
5. **Governance** — Bias warnings, ethical impact assessment

### Visuals

- 3 Executive KPI cards
- Scatter plot: Investment vs Traffic by Country
- Traffic comparison: Platform vs Operator traffic share
- Risk matrix: Geopolitical risk by country
- Governance section: Bias impact + mitigation

### Interactivity

- Cross-filtering across all visuals
- Slicers: Year, Country, Vendor Type
- Drill-through: Country detail page
- Tooltips on all KPIs

---

## Governance & Bias Audit

### Identified Biases

| Bias Type | Impact | Mitigation |
|-----------|--------|------------|
| Encrypted Traffic Bias | Underestimation of platform traffic | Explicit warning in governance section |
| Operator Reporting Bias | CAPEX may be overstated | Cross-validation with OECD data |
| Coverage Gap | Some EU countries lack data | Visual indicator for missing data |

### Financial Impact

Basing automated decisions on biased data could lead to:
- Misallocation of infrastructure investment (€Millions)
- Incorrect regulatory penalties
- Flawed policy recommendations to the EC

### Reputational Impact

- Loss of credibility with European Commission stakeholders
- Public perception of biased analysis
- Regulatory pushback on recommendations

---

## Key Findings

*(To be populated after Phase 5: Governance & Bias Audit)*

---

## Strategic Recommendations

*(To be populated after Phase 5: Governance & Bias Audit)*

---

## Deployment

1. Open `dashboard/EU_Digital_Sovereignty.pbix` in Power BI Desktop
2. Verify data source connections (if using live sources)
3. Publish to Power BI Service
4. Configure Publish to Web for public sharing

---

## Repository Structure

```
EU-Digital-Sovereignty-Dashboard/
├── data/
│   ├── raw/                    # Raw source data files
│   └── processed/              # Cleaned/transformed data
├── dashboard/
│   └── EU_Digital_Sovereignty.pbix
├── docs/
│   ├── 00_PROJECT_CHARTER.md
│   ├── 01_SYSTEM_PROMPT_SPEC.md
│   ├── 02_ACCEPTANCE_CRITERIA.md
│   ├── 03_DEVELOPMENT_ROADMAP.md
│   ├── 04_DECISION_LOG.md
│   ├── 05_AGENT_PROTOCOL.md
│   ├── 06_DATA_DICTIONARY.md
│   └── DATA_SOURCE_INVENTORY.md
├── src_dax/
│   ├── calendar_table.dax
│   ├── measures.md
│   └── validation_queries.md
├── assets/
│   ├── screenshots/
│   └── diagrams/
├── README.md
├── .gitignore
└── LICENSE
```

---

## Screenshots

*(To be captured after dashboard completion — Phase 6)*

---

## Future Improvements

- Integration with live Eurostat/OECD APIs
- Additional EU member state coverage
- Automated data refresh via Power BI Gateway
- Mobile-optimized layout
- Drill-through to operator-level detail
- Regulatory sentiment analysis from EC documents

---

## License

MIT License — see [LICENSE](LICENSE)

---

## Methodology

This project follows **Spec Driven Development (SDD)** — each phase has defined deliverables and acceptance criteria. Full traceability is maintained through the Decision Log and Agent Protocol.

*Version 1.0 — 2026-06-08*
