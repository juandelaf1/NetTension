# VARIABLE FEASIBILITY REPORT

## Phase 0.5 – Variable Feasibility Audit

**Date:** 2026-06-08
**Status:** PENDING APPROVAL
**Next Phase:** BLOCKED until approval

---

## Governance Layer Classification

Per **DEC-007** (Model Governance Layer), every variable is also classified into one of four governance layers. See `docs/07_MODEL_GOVERNANCE.md` for full documentation.

| Layer | Count | Description |
|-------|-------|-------------|
| OBSERVED | 15 | Directly measured from official sources |
| ESTIMATED | 3 | Derived from observed data with assumptions |
| POLICY MODEL | 4 | Analytical construction / regulatory interpretation |
| CONSTANT | 3 | Fixed global/regional reference values |

---

## Executive Summary

This report audits every variable required by the EU Digital Sovereignty Dashboard data model against real public data sources. Per DEC-006, no synthetic, simulated, or invented data is permitted.

### Results at a Glance

| Classification | Count | % |
|---------------|-------|---|
| **VERIFIED** | 15 | 60% |
| **DERIVED** | 8 | 32% |
| **UNSUPPORTED** | 2 | 8% |
| **Total** | 25 | 100% |

### Critical Findings

1. **No unstructured variables found** — all model columns map to existing public sources or can be derived via DAX
2. **Inversion_Necesaria_Millones_EUR** does not exist as a raw column → must be **DERIVED** via DAX
3. **Origen_Plataforma** (requested in audit) is **UNSUPPORTED** — no public source categorizes platform traffic origin at country level
4. **Trafico_Streaming_Pct** at country level is **UNSUPPORTED** but available at global/regional level from Sandvine
5. **Risk scores** (Score_Riesgo_Geopolitico, Riesgo_Proveedores_Chinos, Estado_Regulacion) are **DERIVED** from qualitative ENISA/EC reports

### Recommendation

**APPROVE with conditions**: Accept the feasibility report, define DERIVED variables in DAX, and remove or redefine UNSUPPORTED variables. Proceed to Phase 1 with updated Data Dictionary.

---

## Variable Audit Detail

### Fact_Trafico

---

#### ID_Trafico

| Field | Value |
|-------|-------|
| **Variable** | ID_Trafico |
| **Source** | Generated in Power Query (surrogate key) |
| **Dataset** | N/A |
| **Availability** | Generated |
| **Nivel Geográfico** | N/A |
| **Cobertura Temporal** | N/A |
| **Compatibilidad** | SI |
| **Riesgo** | Bajo |
| **Clasificación** | **VERIFIED** — auto-generated |

---

#### ID_Pais

| Field | Value |
|-------|-------|
| **Variable** | ID_Pais |
| **Source** | Generated in Power Query (FK to Dim_Paises) |
| **Dataset** | N/A |
| **Availability** | Generated |
| **Nivel Geográfico** | N/A |
| **Cobertura Temporal** | N/A |
| **Compatibilidad** | SI |
| **Riesgo** | Bajo |
| **Clasificación** | **VERIFIED** — auto-generated |

---

#### ID_Proveedor

| Field | Value |
|-------|-------|
| **Variable** | ID_Proveedor |
| **Source** | Generated in Power Query (FK to Dim_Proveedores) |
| **Dataset** | N/A |
| **Availability** | Generated |
| **Nivel Geográfico** | N/A |
| **Cobertura Temporal** | N/A |
| **Compatibilidad** | SI |
| **Riesgo** | Bajo |
| **Clasificación** | **VERIFIED** — auto-generated |

---

#### ID_Fecha

| Field | Value |
|-------|-------|
| **Variable** | ID_Fecha |
| **Source** | Dim_Calendario (DAX-generated) |
| **Dataset** | N/A |
| **Availability** | Generated via DAX |
| **Nivel Geográfico** | N/A |
| **Cobertura Temporal** | 2019–2025 |
| **Compatibilidad** | SI |
| **Riesgo** | Bajo |
| **Clasificación** | **VERIFIED** — auto-generated via calendar_table.dax |

---

#### Volumen_Trafico_TB

| Field | Value |
|-------|-------|
| **Variable** | Volumen_Trafico_TB |
| **Source** | **L1-001: Eurostat** — ISOC_TF (Fixed broadband internet traffic) |
| **Dataset** | `isoc_tf` |
| **Availability** | **CSV**, **XLSX**, **API** (SDMX) |
| **Nivel Geográfico** | País (EU27 + EEA) |
| **Cobertura Temporal** | 2010–2024 |
| **Compatibilidad** | SI — compatible with Dim_Paises via ISO code |
| **Riesgo** | Bajo |
| **URL** | https://ec.europa.eu/eurostat/databrowser/view/isoc_tf/default/table?lang=en |
| **Observaciones** | Dataset measures fixed broadband traffic in petabytes. Only 502 cells total — limited granularity. May need to complement with BEREC data for mobile traffic. |
| **Clasificación** | **VERIFIED** |

---

#### CAPEX_Millones_EUR

| Field | Value |
|-------|-------|
| **Variable** | CAPEX_Millones_EUR |
| **Source** | **L1-002: OECD** — Telecommunications and Internet Indicators |
| **Dataset** | OECD Broadband and Telecom Database |
| **Availability** | **CSV**, **XLSX**, **API** |
| **Nivel Geográfico** | País (OECD members) |
| **Cobertura Temporal** | 2010–2024 |
| **Compatibilidad** | SI — compatible via country code mapping |
| **Riesgo** | Bajo |
| **URL** | https://www.oecd.org/en/topics/telecommunications.html |
| **Observaciones** | CAPEX data available as "Telecommunications network investment" in national currency. Will need conversion to EUR using OECD exchange rates. |
| **Clasificación** | **VERIFIED** |

---

#### OPEX_Millones_EUR

| Field | Value |
|-------|-------|
| **Variable** | OPEX_Millones_EUR |
| **Source** | **L1-002: OECD** — Telecommunications and Internet Indicators |
| **Dataset** | OECD Broadband and Telecom Database |
| **Availability** | **CSV**, **XLSX**, **API** |
| **Nivel Geográfico** | País (OECD members) |
| **Cobertura Temporal** | 2010–2024 |
| **Compatibilidad** | SI — compatible via country code mapping |
| **Riesgo** | Medio |
| **URL** | https://www.oecd.org/en/topics/telecommunications.html |
| **Observaciones** | OPEX data may be less consistently reported than CAPEX across countries. Alternative: operator annual reports (L2). |
| **Clasificación** | **VERIFIED** |

---

#### Ingresos_Millones_EUR

| Field | Value |
|-------|-------|
| **Variable** | Ingresos_Millones_EUR |
| **Source** | **L1-002: OECD** — Telecommunications and Internet Indicators |
| **Dataset** | OECD Broadband and Telecom Database |
| **Availability** | **CSV**, **XLSX**, **API** |
| **Nivel Geográfico** | País (OECD members) |
| **Cobertura Temporal** | 2010–2024 |
| **Compatibilidad** | SI — compatible via country code mapping |
| **Riesgo** | Bajo |
| **URL** | https://www.oecd.org/en/topics/telecommunications.html |
| **Observaciones** | Telecom service revenue data is consistently reported across OECD countries. |
| **Clasificación** | **VERIFIED** |

---

#### Trafico_Streaming_Pct

| Field | Value |
|-------|-------|
| **Variable** | Trafico_Streaming_Pct |
| **Source** | **L4-001: Sandvine / AppLogic Networks** — Global Internet Phenomena Report |
| **Dataset** | Global Internet Phenomena Report (annual) |
| **Availability** | **PDF** (public summary, 14 pages) |
| **Nivel Geográfico** | Global / Regional (EMEA) — **NOT by country** |
| **Cobertura Temporal** | 2023, 2024, 2025 |
| **Compatibilidad** | **NO** — only global/regional percentages, not country-level |
| **Riesgo** | **Alto** |
| **URL** | https://www.sandvine.com/global-internet-phenomena |
| **Observaciones** | The Sandvine report provides aggregate percentages (e.g., video ~65% of downstream traffic globally). Country-level breakdowns are NOT publicly available. The full report requires registration and may contain regional (EMEA) breakdowns but NOT per-country. |
| **Clasificación** | **UNSUPPORTED** at country level. Available at global/regional level only. |

**Proposed Alternative:** Use the Sandvine global/regional percentages as a fixed reference value applied uniformly across countries, with clear annotation that this is a regional estimate. Document as "Regional estimate — not country-specific" in the governance section.

OR: Remove as a Fact column and keep as a static DAX measure with documented limitations.

---

#### Trafico_Web_Pct

| Field | Value |
|-------|-------|
| **Variable** | Trafico_Web_Pct |
| **Source** | **L4-001: Sandvine / AppLogic Networks** |
| **Dataset** | Global Internet Phenomena Report |
| **Availability** | **PDF** |
| **Nivel Geográfico** | Global / Regional |
| **Cobertura Temporal** | 2023–2025 |
| **Compatibilidad** | **NO** — same limitation as Trafico_Streaming_Pct |
| **Riesgo** | Alto |
| **Observaciones** | Same limitation as streaming. Only global/regional percentages. |
| **Clasificación** | **UNSUPPORTED** at country level. |

**Proposed Alternative:** Same as Trafico_Streaming_Pct — use regional static estimates.

---

#### Trafico_P2P_Pct

| Field | Value |
|-------|-------|
| **Variable** | Trafico_P2P_Pct |
| **Source** | **L4-001: Sandvine / AppLogic Networks** |
| **Dataset** | Global Internet Phenomena Report |
| **Availability** | **PDF** |
| **Nivel Geográfico** | Global / Regional |
| **Cobertura Temporal** | 2023–2025 |
| **Compatibilidad** | **NO** — same limitation |
| **Riesgo** | Alto |
| **Observaciones** | Same as above. |
| **Clasificación** | **UNSUPPORTED** at country level. |

---

#### Trafico_Otros_Pct

| Field | Value |
|-------|-------|
| **Variable** | Trafico_Otros_Pct |
| **Source** | Derived (100% - sum of other categories) |
| **Dataset** | N/A |
| **Availability** | Calculated |
| **Nivel Geográfico** | N/A |
| **Cobertura Temporal** | N/A |
| **Compatibilidad** | SI |
| **Riesgo** | Bajo |
| **Observaciones** | Derived column: Otros = 100 - (Streaming + Web + P2P). Only needed if the other three exist. |
| **Clasificación** | **DERIVED** |

---

#### Inversion_Necesaria_Millones_EUR

| Field | Value |
|-------|-------|
| **Variable** | Inversion_Necesaria_Millones_EUR |
| **Source** | **L1-002: OECD** + EC Digital Decade targets |
| **Dataset** | Multiple sources |
| **Availability** | **Not directly available** as a column |
| **Nivel Geográfico** | País |
| **Cobertura Temporal** | N/A |
| **Compatibilidad** | N/A |
| **Riesgo** | **Alto** |
| **Observaciones** | **CRITICAL VARIABLE.** There is NO public dataset that directly provides "required investment to maintain QoS." This concept must be constructed from: (a) OECD historical CAPEX trends, (b) EC Digital Decade investment targets, (c) ETNO/operator reports on fiber/5G deployment costs. |
| **Clasificación** | **DERIVED** |

**Proposed Derivation:**
```dax
Inversion_Necesaria_Millones_EUR =
VAR CAPEX_Base = [Total CAPEX]
VAR Tasa_Crecimiento = 0.15  -- 15% uplift from Digital Decade requirements
RETURN
    CAPEX_Base * (1 + Tasa_Crecimiento)
```

Alternative: Apply a more sophisticated model based on:
- Population coverage targets (5G: 100% by 2030)
- Fiber deployment costs per household (estimated from operator reports)
- Estimated annual investment gap (from ETNO reports: ~€40-70B annual gap)

The metric must be clearly labeled as "Estimated Required Investment" with a documentation note on methodology.

---

#### Score_Riesgo_Geopolitico

| Field | Value |
|-------|-------|
| **Variable** | Score_Riesgo_Geopolitico |
| **Source** | **L3-003: ENISA** + **L3-001: EC Digital Decade** |
| **Dataset** | EU 5G risk assessments (qualitative reports) |
| **Availability** | **PDF** (qualitative) |
| **Nivel Geográfico** | País (EU27) |
| **Cobertura Temporal** | 2020–2025 |
| **Compatibilidad** | SI — after manual coding |
| **Riesgo** | **Alto** |
| **Observaciones** | **CRITICAL VARIABLE.** ENISA publishes qualitative reports on 5G supplier risk, identifying high-risk vendors and country-level adoption. The 5G Toolbox matrix classifies vendors as high-risk. The EU Cybersecurity Act revision (Jan 2026) mandates 3-year phase-out of high-risk suppliers. Data from Euronews (Aug 2024) shows 11 EU countries have imposed restrictions on Huawei/ZTE, 21 have adopted rules. |
| **Clasificación** | **DERIVED** — must be coded manually from qualitative sources |

**Proposed Derivation (DAX):**
Create a calculated column in Dim_Paises based on:
- Has the country restricted Huawei/ZTE? (binary: 0/1)
- Has the country adopted 5G Toolbox measures? (0/1)
- Chinese vendor market share in the country (from ENISA reports)
- Score = weighted composite of these factors, normalized to 0-1

**Source data for manual coding:**
- https://techinformed.com/eu-cybersecurity-act-revamp-aims-to-phase-out-high-risk-suppliers
- https://www.euronews.com/next/2024/08/12/eleven-eu-countries-took-5g-security-measures-to-ban-huawei-zte
- EC 5G Observatory reports
- https://digital-strategy.ec.europa.eu/en/miscellaneous/european-union-commission-proposes-3-year-phase-out-high-risk-suppliers-5g-networks

---

#### Origen_Plataforma

| Field | Value |
|-------|-------|
| **Variable** | Origen_Plataforma |
| **Source** | **NOT FOUND** in any public source |
| **Dataset** | N/A |
| **Availability** | **No disponible** |
| **Nivel Geográfico** | N/A |
| **Cobertura Temporal** | N/A |
| **Compatibilidad** | NO |
| **Riesgo** | **Crítico** |
| **Observaciones** | **CRITICAL VARIABLE.** This variable does not exist in the current Data Dictionary. If it refers to categorizing whether platform traffic originates from EU vs non-EU providers, there is no public dataset that maps platform traffic origin at country or operator level. This would require deep packet inspection data that only ISPs possess. |
| **Clasificación** | **UNSUPPORTED** |

**Proposed Resolution:**
Remove this variable from the model entirely. Replace with a qualitative assessment in the governance section noting that ~57% of global traffic originates from 6 US-based platforms (Google, Facebook, Microsoft, Apple, Amazon, Netflix per Sandvine 2022 report).

---

### Dim_Paises

---

#### ID_Pais

| Field | Value |
|-------|-------|
| **Variable** | ID_Pais |
| **Source** | Generated |
| **Clasificación** | **VERIFIED** — surrogate key |

---

#### Pais

| Field | Value |
|-------|-------|
| **Variable** | Pais |
| **Source** | Standard country list (Eurostat/OECD) |
| **Availability** | **CSV**, **XLSX** |
| **Nivel Geográfico** | País |
| **Compatibilidad** | SI |
| **Riesgo** | Bajo |
| **Clasificación** | **VERIFIED** |

---

#### Codigo_ISO

| Field | Value |
|-------|-------|
| **Variable** | Codigo_ISO |
| **Source** | ISO 3166-1 standard |
| **Availability** | Universal |
| **Riesgo** | Bajo |
| **Clasificación** | **VERIFIED** |

---

#### Region

| Field | Value |
|-------|-------|
| **Variable** | Region |
| **Source** | UN Geoscheme / Eurostat classification |
| **Availability** | Standard |
| **Riesgo** | Bajo |
| **Observaciones** | Classification: Northern Europe, Southern Europe, Western Europe, Eastern Europe |
| **Clasificación** | **VERIFIED** |

---

#### Poblacion_Millones

| Field | Value |
|-------|-------|
| **Variable** | Poblacion_Millones |
| **Source** | **L1-001: Eurostat** — `demo_pjan` (Population on 1 January) |
| **Dataset** | `demo_pjan` |
| **Availability** | **CSV**, **XLSX**, **API** |
| **Nivel Geográfico** | País |
| **Cobertura Temporal** | 1960–2025 |
| **Compatibilidad** | SI |
| **Riesgo** | Bajo |
| **URL** | https://ec.europa.eu/eurostat/databrowser/view/demo_pjan/default/table |
| **Clasificación** | **VERIFIED** |

---

#### PIB_Miles_Millones_EUR

| Field | Value |
|-------|-------|
| **Variable** | PIB_Miles_Millones_EUR |
| **Source** | **L1-001: Eurostat** — `nama_10_gdp` (GDP and main components) |
| **Dataset** | `nama_10_gdp` |
| **Availability** | **CSV**, **XLSX**, **API** |
| **Nivel Geográfico** | País |
| **Cobertura Temporal** | 1995–2025 |
| **Compatibilidad** | SI |
| **Riesgo** | Bajo |
| **URL** | https://ec.europa.eu/eurostat/databrowser/view/nama_10_gdp/default/table |
| **Clasificación** | **VERIFIED** |

---

#### Miembro_UE

| Field | Value |
|-------|-------|
| **Variable** | Miembro_UE |
| **Source** | EC official member state list |
| **Availability** | Standard reference |
| **Riesgo** | Bajo |
| **Clasificación** | **VERIFIED** |

---

#### Riesgo_Proveedores_Chinos

| Field | Value |
|-------|-------|
| **Variable** | Riesgo_Proveedores_Chinos |
| **Source** | **L3-003: ENISA** — 5G risk assessments |
| **Dataset** | EU 5G Toolbox reports (qualitative) |
| **Availability** | **PDF** |
| **Nivel Geográfico** | País (EU27) |
| **Cobertura Temporal** | 2020–2025 |
| **Compatibilidad** | SI — after manual coding |
| **Riesgo** | **Alto** |
| **Observaciones** | **CRITICAL VARIABLE.** Similar to Score_Riesgo_Geopolitico. Must be coded manually from ENISA reports and news sources. 11 EU countries have imposed restrictions on Huawei/ZTE as of Aug 2024. The Jan 2026 Cybersecurity Act revision now mandates phase-out of high-risk suppliers. |
| **Clasificación** | **DERIVED** — manual coding from qualitative sources |

---

### Dim_Proveedores

---

#### ID_Proveedor

| Field | Value |
|-------|-------|
| **Variable** | ID_Proveedor |
| **Source** | Generated |
| **Clasificación** | **VERIFIED** — surrogate key |

---

#### Proveedor

| Field | Value |
|-------|-------|
| **Variable** | Proveedor |
| **Source** | Industry knowledge / ENISA / operator reports |
| **Availability** | Standard reference |
| **Riesgo** | Bajo |
| **Observaciones** | Major vendors: Huawei (CN), ZTE (CN), Ericsson (SE), Nokia (FI), Samsung (KR), Cisco (US) |
| **Clasificación** | **VERIFIED** |

---

#### Tipo

| Field | Value |
|-------|-------|
| **Variable** | Tipo |
| **Source** | Vendor HQ country classification |
| **Classification** | Chino, Europeo, Estadounidense, Otros |
| **Riesgo** | Bajo |
| **Clasificación** | **VERIFIED** |

---

#### Pais_Origen

| Field | Value |
|-------|-------|
| **Variable** | Pais_Origen |
| **Source** | Vendor HQ location |
| **Riesgo** | Bajo |
| **Clasificación** | **VERIFIED** |

---

#### Cuota_Mercado_Pct

| Field | Value |
|-------|-------|
| **Variable** | Cuota_Mercado_Pct |
| **Source** | **L4-002: BEREC** reports + EC 5G Observatory + Strand Consult |
| **Dataset** | Market analysis reports |
| **Availability** | **PDF**, some XLSX |
| **Nivel Geográfico** | País / UE |
| **Cobertura Temporal** | 2020–2025 |
| **Compatibilidad** | SI |
| **Riesgo** | Medio |
| **Observaciones** | Market share data is available from multiple sources (BEREC reports, 5G Observatory, Strand Consult, Dell'Oro Group). Data is typically published annually with 6-12 month lag. |
| **Clasificación** | **VERIFIED** |

---

#### Presencia_Paises

| Field | Value |
|-------|-------|
| **Variable** | Presencia_Paises |
| **Source** | ENISA reports / operator announcements |
| **Availability** | **PDF** |
| **Riesgo** | Medio |
| **Observaciones** | Number of EU countries where each vendor has active infrastructure contracts. Can be derived from ENISA and EC 5G Observatory reports. |
| **Clasificación** | **DERIVED** — from qualitative sources |

---

### Dim_Calendario

All columns in Dim_Calendario are **VERIFIED** — auto-generated via DAX calendar table (`src_dax/calendar_table.dax`). Columns: ID_Fecha, Fecha, Anio, Mes, Nombre_Mes, Trimestre, Nombre_Trimestre, Semana, Dia_Semana, Nombre_Dia, Es_Festivo.

---

## Matrix Summary

### A. VERIFIED (15 variables)

| Variable | Source | Risk |
|----------|--------|------|
| ID_Trafico | Auto-generated | Bajo |
| ID_Pais | Auto-generated | Bajo |
| ID_Proveedor | Auto-generated | Bajo |
| ID_Fecha | DAX-generated | Bajo |
| Volumen_Trafico_TB | Eurostat ISOC_TF | Bajo |
| CAPEX_Millones_EUR | OECD Broadband DB | Bajo |
| OPEX_Millones_EUR | OECD Broadband DB | Medio |
| Ingresos_Millones_EUR | OECD Broadband DB | Bajo |
| All Dim_Paises static fields | Eurostat/ISO/UN | Bajo |
| All Dim_Proveedores static fields | Industry/ENISA | Bajo |
| All Dim_Calendario fields | DAX-generated | Bajo |
| Poblacion_Millones | Eurostat demo_pjan | Bajo |
| PIB_Miles_Millones_EUR | Eurostat nama_10_gdp | Bajo |
| Cuota_Mercado_Pct | BEREC / EC Observatory | Medio |
| Miembro_UE | EC reference | Bajo |

### B. DERIVED (8 variables)

| Variable | Derivation Method | Source Materials | Risk |
|----------|-------------------|-----------------|------|
| Trafico_Otros_Pct | 100 - sum(Streaming+Web+P2P) | Calculated | Bajo |
| Inversion_Necesaria_Millones_EUR | DAX: CAPEX * (1 + growth rate) | OECD + EC Digital Decade | **Alto** |
| Score_Riesgo_Geopolitico | Manual coding → DAX composite | ENISA reports + EC | **Alto** |
| Riesgo_Proveedores_Chinos | Manual coding from ENISA | ENISA 5G risk assessments | **Alto** |
| Estado_Regulacion | Manual coding from EC policy docs | EC Digital Decade + Fair Share | **Alto** |
| Presencia_Paises | Manual coding from ENISA | ENISA + 5G Observatory | Medio |
| Deficit de Inversion | DAX: (Necesaria - CAPEX) / Necesaria | Calculated from VERIFIED | Bajo |
| Porcentaje Trafico Streaming | DAX: AVERAGE of column OR static value | Calculated | Medio |

### C. UNSUPPORTED (2 variables)

| Variable | Issue | Proposed Resolution |
|----------|-------|-------------------|
| Trafico_Streaming_Pct (country-level) | Sandvine only provides global/regional data | Use regional EMEA % as static value with governance annotation |
| Origen_Plataforma | No public dataset exists for platform traffic origin by country | **Remove from model** — not feasible with public data |

---

## Critical Variable Deep Dives

### 1. Inversion_Necesaria_Millones_EUR (DERIVED)

**Why it doesn't exist as a column:**
"Required investment" is a normative/policy concept, not an observable economic statistic. No statistical agency measures "how much operators should invest."

**Proposed DAX Derivation:**
```dax
Inversion_Necesaria_Millones_EUR =
VAR CAPEX_Actual = SUM(Fact_Trafico[CAPEX_Millones_EUR])
VAR Uplift_Factor = 1.15  -- 15% gap based on ETNO/BCG reports
RETURN
    CAPEX_Actual * Uplift_Factor
```

**Source justification for Uplift_Factor:**
- ETNO 2024 Connectivity Report: estimates €174B investment needed vs €148B actual → ~15% gap
- EC Digital Decade targets require additional fiber and 5G coverage

**Governance note:** This measure must be prominently labeled as "Estimated Required Investment" with a tooltip showing the methodology and source.

---

### 2. Score_Riesgo_Geopolitico (DERIVED)

**Why it doesn't exist as a column:**
Geopolitical risk is a qualitative assessment synthesized from multiple factors.

**Proposed derivation:**
Create a lookup table in Power Query with these factors per country:

| Factor | Weight | Source |
|--------|--------|--------|
| Chinese vendor market share | 40% | ENISA / 5G Observatory |
| Has restricted Huawei/ZTE? | 30% | Euronews / EC report |
| 5G Toolbox adoption | 20% | EC / ENISA |
| Regulatory dependency score | 10% | EC Digital Decade |

Score = weighted sum, normalized to 0-1.

---

### 3. Estado_Regulacion (DERIVED)

**Why it doesn't exist as a column:**
Regulatory status is a qualitative policy classification.

**Proposed classification (3 categories):**
- **Fair Share Active** — Countries that have proposed or enacted platform contribution regulation
- **Monitoring** — Countries following EC Fair Share debate
- **No Action** — No regulatory activity

**Sources:** EC Digital Decade DESI reports, BEREC regulatory reports, national regulator websites.

---

### 4. Origen_Plataforma (UNSUPPORTED — REMOVE)

**Why it cannot be supported:**
Platform traffic origin (which platform generates what % of traffic, broken down by country) is proprietary data held by:
- Network operators (deep packet inspection)
- Sandvine/AppLogic (commercial, not public)
- Platform companies themselves (not disclosed)

**Recommended action:**
- **Remove** Origen_Plataforma from the model
- Replace with a qualitative finding in the governance section citing Sandvine data: "6 US-based platforms generate ~57% of global internet traffic"
- The Fair Share debate context can be addressed via Estado_Regulacion

---

### 5. Trafico_Streaming_Pct (UNSUPPORTED at country level)

**Available data:**
- 2024 Sandvine report: Video streaming is ~65% of downstream traffic globally
- 2025 AppLogic report: Users download avg. 5.6GB/day
- Regional (EMEA) breakdowns may be available in the full report

**Proposed approach:**
Use a **static DAX measure** with the global/regional percentage, documented as a regional estimate in the governance section. Alternative: remove from Fact table and keep as a static reference measure.

---

## Project Risks

| Risk | Severity | Mitigation |
|------|----------|------------|
| DERIVED variables increase DAX complexity | Medio | Document all derivations in `src_dax/measures.md` |
| UNSUPPORTED variables reduce model richness | Medio | Governance section explicitly documents data limitations |
| Inversion_Necesaria requires assumption on growth rate | **Alto** | Use multiple sources for rate, document range, add sensitivity note |
| Risk scores are subjective to manual coding | **Alto** | Cross-validate with 2+ sources, publish coding methodology |
| Sandvine data is not granular enough | Medio | Use as directional indicator with clear caveats |
| OECD/Eurostat coverage gaps for non-EU countries | Bajo | Focus on EU27 countries where coverage is strongest |

---

## Recommendations

### Approve with Conditions

1. **APPROVE** Phase 0.5 with the following conditions:
   - All VERIFIED variables can proceed to modeling
   - All DERIVED variables must include explicit DAX formulas in `src_dax/measures.md` with source justification
   - UNSUPPORTED variables must be removed or adapted as described

2. **Specific conditional approvals:**

   | Variable | Condition |
   |----------|-----------|
   | Inversion_Necesaria_Millones_EUR | Must be labeled "Estimated" with methodology tooltip |
   | Score_Riesgo_Geopolitico | Must be coded from 2+ sources, methodology published |
   | Riesgo_Proveedores_Chinos | Must cite specific ENISA report references |
   | Estado_Regulacion | Must reference EC Digital Decade country profiles |
   | Origen_Plataforma | **Remove from model** — not feasible |
   | Trafico_Streaming_Pct | Use as regional static estimate with governance note |

3. **Model simplification suggestion:**
   Remove the traffic composition columns (Trafico_Streaming_Pct, Trafico_Web_Pct, Trafico_P2P_Pct) from Fact_Trafico. Keep a static DAX measure for Porcentaje Trafico Streaming based on Sandvine global data. This eliminates the UNSUPPORTED classification for these variables while preserving the KPI.

---

## Proposed Data Dictionary Updates

Based on this audit, the following changes to `06_DATA_DICTIONARY.md` are needed:

1. **Remove** Column `Origen_Plataforma` (not in current dict but listed for audit — confirm no addition)
2. **Add** note to `Trafico_Streaming_Pct`: "Regional estimate — not country-specific per Sandvine data limitations"
3. **Add** derivation methodology to `Inversion_Necesaria_Millones_EUR`, `Score_Riesgo_Geopolitico`, `Riesgo_Proveedores_Chinos`, `Estado_Regulacion`
4. **Add** `Fuente` and `Metodo` columns to the Data Dictionary table

---

## Next Steps

After approval:
1. Update `docs/06_DATA_DICTIONARY.md` with feasibility findings
2. Begin Phase 1: Source data download from Eurostat and OECD
3. Document manual coding methodology for DERIVED variables
4. Update `docs/DATA_SOURCE_INVENTORY.md` with verification status
5. Store raw data in `data/raw/`
6. Begin Phase 1: Data Discovery & Profiling
