# DATA DICTIONARY

## Overview
This document defines all tables, columns, and measures used in the EU Digital Sovereignty Dashboard data model. The model follows a layered star schema per DEC-007 (Model Governance Layer), with four physically separated fact tables.

---

## Architecture

```
OBSERVED ──── Fact_Observed_Data
ESTIMATED ─── Fact_Estimated_Data
POLICY MODEL ─ Fact_Policy_Scores
CONSTANT ───── Dim_Constants
```

Each layer maps to a governance classification. OBSERVED and POLICY MODEL are physically separated. CONSTANTS are reference values only.

---

## Fact_Observed_Data (OBSERVED)

Variables directly measured from official public sources. No estimation or interpretation applied.

**Governance metadata** (per DEC-008): Confidence_Level = High, Model_Version = N/A, Source_Type = Official Statistic, Reproducible = Yes. Full register in `docs/08_DATA_GOVERNANCE_REGISTER.md`.

| Column | Type | Description | Example | Source | Governance |
|--------|------|-------------|---------|--------|------------|
| ID_Observed | INTEGER | Surrogate key | 1001 | Auto-generated | — |
| ID_Pais | INTEGER | FK to Dim_Paises | 1 | Dim_Paises | — |
| ID_Proveedor | INTEGER | FK to Dim_Proveedores | 1 | Dim_Proveedores | — |
| ID_Fecha | INTEGER | FK to Dim_Calendario | 20260101 | Dim_Calendario | — |
| Volumen_Trafico_TB | DECIMAL(12,2) | Total network traffic in Terabytes | 15234.50 | Eurostat ISOC_TF | OBSERVED |
| CAPEX_Millones_EUR | DECIMAL(10,2) | Capital expenditure in millions EUR | 450.30 | OECD Telecom DB | OBSERVED |
| OPEX_Millones_EUR | DECIMAL(10,2) | Operational expenditure in millions EUR | 120.75 | OECD Telecom DB | OBSERVED |
| Ingresos_Millones_EUR | DECIMAL(10,2) | Revenue in millions EUR | 890.10 | OECD Telecom DB | OBSERVED |
| Cuota_Mercado_Pct | DECIMAL(5,2) | Vendor market share percentage | 28.50 | BEREC | OBSERVED |

---

## Fact_Estimated_Data (ESTIMATED)

Variables derived from OBSERVED data with explicit, documented assumptions.

**Governance metadata** (per DEC-008): Confidence_Level = Medium, Model_Version = v1, Source_Type = Model-Derived, Reproducible = Yes. Full register in `docs/08_DATA_GOVERNANCE_REGISTER.md`.

| Column | Type | Description | Example | Derivation | Governance |
|--------|------|-------------|---------|------------|------------|
| ID_Estimated | INTEGER | Surrogate key | 2001 | Auto-generated | — |
| ID_Pais | INTEGER | FK to Dim_Paises | 1 | Dim_Paises | — |
| ID_Fecha | INTEGER | FK to Dim_Calendario | 20260101 | Dim_Calendario | — |
| Inversion_Necesaria_Millones_EUR | DECIMAL(10,2) | Estimated required investment | 517.85 | CAPEX × 1.15 (ETNO gap estimate) | ESTIMATED |

**Assumption:** ETNO 2024 report estimates €174B needed vs €148B actual → ~15% uplift factor applied to CAPEX.

---

## Fact_Policy_Scores (POLICY MODEL)

Analytical constructions that represent regulatory interpretation, NOT observed data. Each variable includes version and weighting documentation.

**Governance metadata** (per DEC-008): Confidence_Level = Medium (Low for Presencia_Paises), Model_Version = v1, Source_Type = Regulatory Report, Reproducible = Yes. Full register in `docs/08_DATA_GOVERNANCE_REGISTER.md`.

| Column | Type | Description | Example | Version | Governance |
|--------|------|-------------|---------|---------|------------|
| ID_Score | INTEGER | Surrogate key | 3001 | — | — |
| ID_Pais | INTEGER | FK to Dim_Paises | 1 | — | — |
| ID_Fecha | INTEGER | FK to Dim_Calendario | 20260101 | — | — |
| Score_Riesgo_Geopolitico | DECIMAL(3,2) | Composite geopolitical risk (0-1) | 0.65 | v1 | POLICY MODEL |
| Riesgo_Proveedores_Chinos | DECIMAL(3,2) | Chinese vendor dependency risk (0-1) | 0.45 | v1 | POLICY MODEL |
| Estado_Regulacion | VARCHAR(50) | Regulatory status classification | "Monitoring" | v1 | POLICY MODEL |
| Presencia_Paises | INTEGER | EU countries with vendor infrastructure | 18 | v1 | POLICY MODEL |

**Weights documentation:** See `docs/07_MODEL_GOVERNANCE.md` for explicit weighting formulas and source attribution.

---

## Dim_Constants (CONSTANT)

Reference values from aggregate sources. Cannot be used as per-country data. Must be labeled as global/regional averages in visualizations.

**Governance metadata** (per DEC-008): Confidence_Level = Medium, Model_Version = N/A, Source_Type = Industry Report, Reproducible = Yes. Full register in `docs/08_DATA_GOVERNANCE_REGISTER.md`.

| Column | Type | Description | Example | Governance |
|--------|------|-------------|---------|------------|
| ID_Constante | INTEGER | Surrogate key | 1 | — |
| Nombre_Constante | VARCHAR(100) | Constant identifier | "Streaming_Share_EMEA" | — |
| Valor | DECIMAL(10,4) | Numeric value | 65.40 | CONSTANT |
| Unidad | VARCHAR(50) | Unit | "%" | — |
| Fuente | VARCHAR(200) | Source attribution | Sandvine GIPR 2024 | — |
| Nivel_Geografico | VARCHAR(50) | Geographic scope | "EMEA Regional" | — |
| Fecha_Referencia | DATE | Reference period | 2024-03-01 | — |

**Note:** CONSTANT values are unified across all countries. They represent regional or global aggregates, not country-specific measurements.

---

## Dim_Paises

| Column | Type | Description | Example | Governance |
|--------|------|-------------|---------|------------|
| ID_Pais | INTEGER | Surrogate key | 1 | — |
| Pais | VARCHAR(100) | Country name | Spain | OBSERVED |
| Codigo_ISO | VARCHAR(3) | ISO 3166-1 alpha-3 | ESP | OBSERVED |
| Region | VARCHAR(50) | European region | Southern Europe | OBSERVED |
| Poblacion_Millones | DECIMAL(8,2) | Population in millions | 47.42 | OBSERVED |
| PIB_Miles_Millones_EUR | DECIMAL(10,2) | GDP in billions EUR | 1400.50 | OBSERVED |
| Miembro_UE | BOOLEAN | EU member state | TRUE | OBSERVED |

---

## Dim_Proveedores

| Column | Type | Description | Example | Governance |
|--------|------|-------------|---------|------------|
| ID_Proveedor | INTEGER | Surrogate key | 1 | — |
| Proveedor | VARCHAR(100) | Vendor name | Huawei | OBSERVED |
| Tipo | VARCHAR(50) | Vendor type | Chino | OBSERVED |
| Pais_Origen | VARCHAR(100) | HQ country | China | OBSERVED |

---

## Dim_Calendario

| Column | Type | Description | Example |
|--------|------|-------------|---------|
| ID_Fecha | INTEGER | Surrogate key (YYYYMMDD) | 20260101 |
| Fecha | DATE | Calendar date | 2026-01-01 |
| Anio | INTEGER | Year | 2026 |
| Mes | INTEGER | Month (1-12) | 1 |
| Nombre_Mes | VARCHAR(20) | Month name | January |
| Trimestre | INTEGER | Quarter (1-4) | 1 |
| Nombre_Trimestre | VARCHAR(10) | Quarter display | Q1 |
| Semana | INTEGER | Week (1-53) | 1 |
| Dia_Semana | INTEGER | Day of week (1=Monday) | 4 |
| Nombre_Dia | VARCHAR(20) | Day name | Wednesday |
| Es_Festivo | BOOLEAN | Is holiday | FALSE |

All Dim_Calendario columns are auto-generated via `src_dax/calendar_table.dax`.

---

## DAX Measures

| Measure | Description | Governance Layer | Formula Location |
|---------|-------------|------------------|------------------|
| Total Trafico | Sum of traffic volume | OBSERVED | `src_dax/measures.md` |
| Total CAPEX | Sum of capital expenditure | OBSERVED | `src_dax/measures.md` |
| Total Ingresos | Sum of revenue | OBSERVED | `src_dax/measures.md` |
| Deficit de Inversion | Investment gap % | ESTIMATED | `src_dax/measures.md` |
| Porcentaje Trafico Streaming | Streaming traffic share | CONSTANT | `src_dax/measures.md` |
| Score Riesgo Geopolitico | Geopolitical risk composite | POLICY MODEL | `src_dax/measures.md` |
| YOY Traffic Growth | Year-over-year growth | OBSERVED | `src_dax/measures.md` |
| CAPEX per TB | CAPEX efficiency | ESTIMATED | `src_dax/measures.md` |

---

## Data Sources

| Source | Data Type | Coverage | Access | Layer |
|--------|-----------|----------|--------|-------|
| Eurostat ISOC_TF | Broadband traffic | EU 2010-2024 | CSV/API | OBSERVED |
| OECD Telecom DB | CAPEX, revenue, investment | OECD 2010-2024 | CSV/API | OBSERVED |
| BEREC Reports | Market data, regulation | EU 2019-2025 | XLSX/PDF | OBSERVED |
| ENISA Reports | 5G risk, suppliers | EU 2020-2025 | PDF | POLICY MODEL |
| EC Digital Decade | Regulatory status | EU 2021-2030 | CSV/API | POLICY MODEL |
| Sandvine GIPR | Traffic composition | Global/Regional | PDF | CONSTANT |
