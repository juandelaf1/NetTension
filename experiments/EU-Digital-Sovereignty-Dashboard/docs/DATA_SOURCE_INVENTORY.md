# DATA SOURCE INVENTORY

## Version: 1.0
## Status: PENDING APPROVAL
## Last Updated: 2026-06-08

---

## Instructions

This document catalogs all candidate public data sources for the EU Digital Sovereignty Dashboard.

Per **DEC-006** and **DG-001 through DG-005**:

- Every column in the data model must link to a source in this inventory
- Sources must be public, real, and verifiable
- No synthetic or simulated data is permitted
- This document must be approved before Phase 1 can begin

---

## Level 1: Priority Sources

### L1-001: Eurostat — Digital Economy & Society

| Field | Value |
|-------|-------|
| **Source Name** | Eurostat — Digital Economy and Society Statistics |
| **URL** | https://ec.europa.eu/eurostat/web/digital-economy-and-society |
| **Datasets** | ISOC_CII (ICT usage), ISOC_BB (_broadband), ISOC_TCP (_traffic) |
| **Coverage** | EU27 + EEA, 2010–2025 |
| **Target Columns** | Volumen_Trafico_TB, Poblacion_Millones |
| **Update Frequency** | Annual |
| **Access Type** | Free, open data |
| **Query Date** | 2026-06-08 |
| **Usage Justification** | Traffic volume and broadband penetration are core inputs for traffic concentration analysis |
| **License** | Eurostat (free reuse with attribution) |

### L1-002: OECD — Telecommunications Indicators

| Field | Value |
|-------|-------|
| **Source Name** | OECD Telecommunications and Internet Indicators |
| **URL** | https://www.oecd.org/en/topics/telecommunications.html |
| **Datasets** | Broadband subscriptions, mobile traffic, infrastructure investment |
| **Coverage** | OECD members (incl. EU countries), 2010–2025 |
| **Target Columns** | CAPEX_Millones_EUR, Ingresos_Millones_EUR, Inversion_Necesaria_Millones_EUR |
| **Update Frequency** | Annual |
| **Access Type** | Free, open data |
| **Query Date** | 2026-06-08 |
| **Usage Justification** | CAPEX and investment data essential for calculating investment deficit |
| **License** | OECD (free reuse with attribution) |

---

## Level 2: Operator Sources

### L2-001: Telefonica Annual Report

| Field | Value |
|-------|-------|
| **Source Name** | Telefonica Group Annual Report |
| **URL** | https://www.telefonica.com/en/shareholders-investors/annual-reports/ |
| **Coverage** | Telefonica markets (Spain, Germany, UK, Brazil, Hispam) |
| **Target Columns** | CAPEX_Millones_EUR, Ingresos_Millones_EUR |
| **Update Frequency** | Annual |
| **Access Type** | Public, PDF |
| **Query Date** | TBD |
| **Usage Justification** | Validates and complements OECD CAPEX figures |
| **License** | Public corporate report |

### L2-002: Deutsche Telekom Annual Report

| Field | Value |
|-------|-------|
| **Source Name** | Deutsche Telekom Annual Report |
| **URL** | https://www.telekom.com/en/investor-relations/publications |
| **Coverage** | DT markets (Germany, Europe, US) |
| **Target Columns** | CAPEX_Millones_EUR, Ingresos_Millones_EUR |
| **Update Frequency** | Annual |
| **Access Type** | Public, PDF |
| **Query Date** | TBD |
| **Usage Justification** | Largest EU operator; validates investment trends |
| **License** | Public corporate report |

### L2-003: Orange Annual Report

| Field | Value |
|-------|-------|
| **Source Name** | Orange Group Annual Report |
| **URL** | https://www.orange.com/en/orange-group/financial-data |
| **Coverage** | France, Europe, Africa |
| **Target Columns** | CAPEX_Millones_EUR, Ingresos_Millones_EUR |
| **Update Frequency** | Annual |
| **Access Type** | Public, PDF |
| **Query Date** | TBD |
| **Usage Justification** | Validates CAPEX figures for France and EU markets |
| **License** | Public corporate report |

### L2-004: Vodafone Annual Report

| Field | Value |
|-------|-------|
| **Source Name** | Vodafone Group Annual Report |
| **URL** | https://www.vodafone.com/about-vodafone/investors |
| **Coverage** | Europe, Africa |
| **Target Columns** | CAPEX_Millones_EUR, Ingresos_Millones_EUR |
| **Update Frequency** | Annual |
| **Access Type** | Public, PDF |
| **Query Date** | TBD |
| **Usage Justification** | Validates CAPEX figures for multiple EU markets |
| **License** | Public corporate report |

---

## Level 3: Regulatory & Policy Sources

### L3-001: European Commission — Digital Decade

| Field | Value |
|-------|-------|
| **Source Name** | European Commission — Digital Decade Policy |
| **URL** | https://digital-decade-desi.digital-strategy.ec.europa.eu/ |
| **Datasets** | DESI (Digital Economy & Society Index), connectivity targets |
| **Coverage** | EU27, 2021–2030 |
| **Target Columns** | Estado_Regulacion, Miembro_UE |
| **Update Frequency** | Annual |
| **Access Type** | Free, open data |
| **Query Date** | 2026-06-08 |
| **Usage Justification** | Regulatory status classification for each EU member state |
| **License** | EUPL (open data) |

### L3-002: European Commission — Fair Share Debate

| Field | Value |
|-------|-------|
| **Source Name** | European Commission — Fair Share / Connectivity Ecosystem |
| **URL** | https://digital-strategy.ec.europa.eu/en/policies/connectivity |
| **Coverage** | EU policy documents, 2022–2025 |
| **Target Columns** | Estado_Regulacion, Score_Riesgo_Geopolitico |
| **Update Frequency** | Ongoing |
| **Access Type** | Public |
| **Query Date** | 2026-06-08 |
| **Usage Justification** | Regulatory context for traffic concentration and platform contribution |
| **License** | EU public documents |

### L3-003: ENISA — 5G Cybersecurity

| Field | Value |
|-------|-------|
| **Source Name** | ENISA — 5G Cybersecurity and Supplier Risk |
| **URL** | https://www.enisa.europa.eu/topics/5g |
| **Reports** | EU 5G risk assessments, supplier dependency reports |
| **Coverage** | EU27 |
| **Target Columns** | Riesgo_Proveedores_Chinos, Score_Riesgo_Geopolitico |
| **Update Frequency** | Annual |
| **Access Type** | Public |
| **Query Date** | TBD |
| **Usage Justification** | Geopolitical risk scoring based on 5G vendor dependency |
| **License** | EU public documents |

---

## Level 4: Supplementary Sources

### L4-001: Sandvine — Global Internet Phenomena Report

| Field | Value |
|-------|-------|
| **Source Name** | Sandvine Global Internet Phenomena Report |
| **URL** | https://www.sandvine.com/global-internet-phenomena |
| **Coverage** | Global, annual |
| **Target Columns** | Trafico_Streaming_Pct, Trafico_Web_Pct, Trafico_P2P_Pct |
| **Update Frequency** | Annual |
| **Access Type** | Public (summary), full report requires registration |
| **Query Date** | TBD |
| **Usage Justification** | Application-level traffic composition (streaming vs web vs P2P) |
| **License** | Public summary |

### L4-002: BEREC — Reports on Digital Markets

| Field | Value |
|-------|-------|
| **Source Name** | BEREC — Body of European Regulators for Electronic Communications |
| **URL** | https://www.berec.europa.eu/ |
| **Reports** | International roaming, net neutrality, market analysis |
| **Coverage** | EU27 |
| **Target Columns** | Volumen_Trafico_TB, Cuota_Mercado_Pct |
| **Update Frequency** | Annual |
| **Access Type** | Public |
| **Query Date** | TBD |
| **Usage Justification** | Regulatory data on traffic, market shares, and competition |
| **License** | EU public documents |

---

## Governance Layer Mapping

Per DEC-007, each column is assigned to a governance layer. See `docs/07_MODEL_GOVERNANCE.md`.

| Layer | Storage Table | Rules |
|-------|---------------|-------|
| OBSERVED | Fact_Observed_Data | Directly measured, no estimation |
| ESTIMATED | Fact_Estimated_Data | Derived with documented assumptions |
| POLICY MODEL | Fact_Policy_Scores | Interpretive model, versioned |
| CONSTANT | Dim_Constants | Regional aggregates, not per-country |

---

## Column-to-Source Mapping (Preliminary)

| Column | Primary Source | Secondary Source | Governance Layer |
|--------|---------------|------------------|------------------|
| Volumen_Trafico_TB | L1-001: Eurostat | L4-002: BEREC | OBSERVED |
| CAPEX_Millones_EUR | L1-002: OECD | L2-001/L2-002/L2-003/L2-004 | OBSERVED |
| OPEX_Millones_EUR | L1-002: OECD | L2-001: Telefonica | OBSERVED |
| Ingresos_Millones_EUR | L1-002: OECD | L2-001: Telefonica | OBSERVED |
| Trafico_Streaming_Pct | L4-001: Sandvine | — | CONSTANT |
| Trafico_Web_Pct | L4-001: Sandvine | — | CONSTANT |
| Trafico_P2P_Pct | L4-001: Sandvine | — | CONSTANT |
| Inversion_Necesaria_Millones_EUR | L1-002: OECD | L2-001/L2-002 | ESTIMATED |
| Score_Riesgo_Geopolitico | L3-003: ENISA | L3-002: EC | POLICY MODEL |
| Riesgo_Proveedores_Chinos | L3-003: ENISA | — | POLICY MODEL |
| Poblacion_Millones | L1-001: Eurostat | — | OBSERVED |
| PIB_Miles_Millones_EUR | L1-001: Eurostat | — | OBSERVED |
| Estado_Regulacion | L3-001: EC Digital Decade | L3-002: EC | POLICY MODEL |
| Cuota_Mercado_Pct | L4-002: BEREC | — | OBSERVED |

---

## Notes & Observations

1. **Eurostat** and **OECD** are the highest-priority sources due to their open data APIs and EU-wide coverage.
2. **Operator reports** (Level 2) serve as validation/cross-check for OECD CAPEX data, not as primary sources.
3. **Sandvine** data is from public summaries; full detail may require registration.
4. **ENISA** reports are qualitative; geopolitical risk scores will need to be derived from their qualitative assessments.
5. All sources listed here are real and publicly accessible as of 2026-06-08.
6. This inventory must be approved before any modeling, DAX, or visual work begins.
