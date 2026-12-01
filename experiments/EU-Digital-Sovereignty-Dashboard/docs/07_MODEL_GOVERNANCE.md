# MODEL GOVERNANCE LAYER

## Version: 2.0
## Status: MANDATORY — applies from Phase 1 onward
## Last Updated: 2026-06-08
## Extended by: DEC-008 (Data Governance Metadata Extension)

---

## Purpose

This document defines the Model Governance Layer (MGL), a mandatory classification and architecture framework for all variables in the EU Digital Sovereignty Dashboard. Every variable must be classified into exactly one of four categories, and physically separated into corresponding tables in the star schema.

---

## Classification Framework

Every model variable (VERIFIED, DERIVED, or CONSTANT from the feasibility audit) must be assigned to exactly ONE of these categories:

### 1. OBSERVED

Directly measured values from official public sources.

| Property | Rule |
|----------|------|
| **Source** | Official statistics (Eurostat, OECD, BEREC, ENISA) |
| **Transformations** | Only aggregation (SUM, AVERAGE) |
| **Traceability** | Direct link to source dataset + query date |
| **Risk** | Low — verifiable and reproducible |
| **Examples** | Volumen_Trafico_TB, CAPEX_Millones_EUR, Poblacion_Millones |

### 2. ESTIMATED

Numerical values derived from observed data with explicit assumptions.

| Property | Rule |
|----------|------|
| **Source** | Derived from OBSERVED variables + documented assumption |
| **Transformations** | DAX calculation with explicit formula |
| **Traceability** | Formula must reference source variables + assumption source |
| **Risk** | Medium — assumption must be documented with justification |
| **Examples** | Inversion_Necesaria_Millones_EUR, CAPEX_per_TB |

### 3. POLICY MODEL

Variables that represent analytical construction or regulatory interpretation. These are NOT observed data — they are models of policy reality.

| Property | Rule |
|----------|------|
| **Source** | Qualitative public sources (ENISA reports, EC policy docs) |
| **Transformations** | Manual coding into scores + DAX composition |
| **Traceability** | Must include: formula, explicit weights, model version |
| **Risk** | High — subjective interpretation documented |
| **Examples** | Score_Riesgo_Geopolitico, Estado_Regulacion, Riesgo_Proveedores_Chinos |

### 4. CONSTANT (Global / Regional)

Fixed values from aggregate sources without country-level granularity.

| Property | Rule |
|----------|------|
| **Source** | Global/regional reports (Sandvine, ITU) |
| **Granularity** | Global or regional — NOT country-level |
| **Usage** | Reference values only — cannot be mixed with per-country facts |
| **Storage** | Stored in dedicated Dim_Constants table |
| **Risk** | Medium — must be clearly labeled as non-country-specific |
| **Examples** | Sandvine global traffic share %, Regional streaming averages |

---

## Architecture

### Physical Table Separation

OBSERVED and POLICY MODEL variables MUST be physically separated in the data model (not just documented).

```
┌─────────────────────────────┐     ┌──────────────────────┐
│    Fact_Observed_Data       │     │    Dim_Paises        │
│  - Volumen_Trafico_TB       │────◄│  - Pais              │
│  - CAPEX_Millones_EUR       │     │  - Codigo_ISO        │
│  - OPEX_Millones_EUR        │     │  - Region            │
│  - Ingresos_Millones_EUR    │     │  - Poblacion         │
│  - Cuota_Mercado_Pct        │     │  - PIB               │
└─────────────────────────────┘     │  - Miembro_UE        │
                                    └──────────────────────┘
┌─────────────────────────────┐              │
│    Fact_Estimated_Data      │              │
│  - Inversion_Necesaria      │──────────────┤
└─────────────────────────────┘              │
                                             │
┌─────────────────────────────┐              │
│    Fact_Policy_Scores       │              │
│  - Score_Riesgo_Geopolitico │──────────────┤
│  - Riesgo_Proveedores_Chinos│              │
│  - Estado_Regulacion        │              │
│  - Presencia_Paises         │              │
└─────────────────────────────┘              │
                                             │
┌─────────────────────────────┐     ┌────────┴──────────────┐
│    Dim_Constants            │     │  Dim_Calendario       │
│  - Streaming_Share_Pct      │     │  - Anio               │
│  - Web_Share_Pct            │     │  - Mes                │
│  - P2P_Share_Pct            │     │  - Trimestre          │
│  - CAPEX_Uplift_Factor      │     │  ...                  │
└─────────────────────────────┘     └───────────────────────┘

┌──────────────────────────────┐
│    Dim_Proveedores           │
│  - Proveedor                 │
│  - Tipo                      │
│  - Pais_Origen               │
└──────────────────────────────┘
```

### Table Definitions

#### Fact_Observed_Data

| Column | Type | Classification | Source |
|--------|------|---------------|--------|
| ID_Observed (PK) | INTEGER | — | Auto-generated |
| ID_Pais (FK) | INTEGER | — | Dim_Paises |
| ID_Proveedor (FK) | INTEGER | — | Dim_Proveedores |
| ID_Fecha (FK) | INTEGER | — | Dim_Calendario |
| Volumen_Trafico_TB | DECIMAL(12,2) | OBSERVED | Eurostat ISOC_TF |
| CAPEX_Millones_EUR | DECIMAL(10,2) | OBSERVED | OECD |
| OPEX_Millones_EUR | DECIMAL(10,2) | OBSERVED | OECD |
| Ingresos_Millones_EUR | DECIMAL(10,2) | OBSERVED | OECD |
| Cuota_Mercado_Pct | DECIMAL(5,2) | OBSERVED | BEREC |

#### Fact_Estimated_Data

| Column | Type | Classification | Derivation |
|--------|------|---------------|------------|
| ID_Estimated (PK) | INTEGER | — | Auto-generated |
| ID_Pais (FK) | INTEGER | — | Dim_Paises |
| ID_Fecha (FK) | INTEGER | — | Dim_Calendario |
| Inversion_Necesaria_Millones_EUR | DECIMAL(10,2) | ESTIMATED | CAPEX × 1.15 (ETNO gap) |

#### Fact_Policy_Scores

| Column | Type | Classification | Version | Weighting |
|--------|------|---------------|---------|-----------|
| ID_Score (PK) | INTEGER | — | — | — |
| ID_Pais (FK) | INTEGER | — | — | — |
| ID_Fecha (FK) | INTEGER | — | — | — |
| Score_Riesgo_Geopolitico | DECIMAL(3,2) | POLICY MODEL | v1 | Weighted composite |
| Riesgo_Proveedores_Chinos | DECIMAL(3,2) | POLICY MODEL | v1 | ENISA qualitative → score |
| Estado_Regulacion | VARCHAR(50) | POLICY MODEL | v1 | Categorical (3 levels) |
| Presencia_Paises | INTEGER | POLICY MODEL | v1 | Count from ENISA |

#### Dim_Constants

| Column | Type | Classification | Source |
|--------|------|---------------|--------|
| ID_Constante (PK) | INTEGER | — | — |
| Nombre_Constante | VARCHAR(100) | — | Constant identifier |
| Valor | DECIMAL(10,4) | CONSTANT | Source value |
| Unidad | VARCHAR(50) | — | Unit of measurement |
| Fuente | VARCHAR(200) | — | Source attribution |
| Nivel_Geografico | VARCHAR(50) | — | Global / Regional / EMEA |
| Fecha_Referencia | DATE | — | Reference period |

---

## Variable Classification Matrix

### Fact Tables

| Variable | Feasibility | Governance Layer | Table |
|----------|-------------|------------------|-------|
| Volumen_Trafico_TB | VERIFIED | OBSERVED | Fact_Observed_Data |
| CAPEX_Millones_EUR | VERIFIED | OBSERVED | Fact_Observed_Data |
| OPEX_Millones_EUR | VERIFIED | OBSERVED | Fact_Observed_Data |
| Ingresos_Millones_EUR | VERIFIED | OBSERVED | Fact_Observed_Data |
| Cuota_Mercado_Pct | VERIFIED | OBSERVED | Fact_Observed_Data |
| Inversion_Necesaria_Millones_EUR | DERIVED | ESTIMATED | Fact_Estimated_Data |
| Score_Riesgo_Geopolitico | DERIVED | POLICY MODEL | Fact_Policy_Scores |
| Riesgo_Proveedores_Chinos | DERIVED | POLICY MODEL | Fact_Policy_Scores |
| Estado_Regulacion | DERIVED | POLICY MODEL | Fact_Policy_Scores |
| Presencia_Paises | DERIVED | POLICY MODEL | Fact_Policy_Scores |

### Dimension Tables

| Variable | Feasibility | Governance Layer | Table |
|----------|-------------|------------------|-------|
| Pais | VERIFIED | OBSERVED | Dim_Paises |
| Codigo_ISO | VERIFIED | OBSERVED | Dim_Paises |
| Region | VERIFIED | OBSERVED | Dim_Paises |
| Poblacion_Millones | VERIFIED | OBSERVED | Dim_Paises |
| PIB_Miles_Millones_EUR | VERIFIED | OBSERVED | Dim_Paises |
| Miembro_UE | VERIFIED | OBSERVED | Dim_Paises |
| Proveedor | VERIFIED | OBSERVED | Dim_Proveedores |
| Tipo | VERIFIED | OBSERVED | Dim_Proveedores |
| Pais_Origen | VERIFIED | OBSERVED | Dim_Proveedores |

### Constants

| Variable | Feasibility | Governance Layer | Table |
|----------|-------------|------------------|-------|
| Trafico_Streaming_Pct | UNSUPPORTED (country) | CONSTANT (Regional) | Dim_Constants |
| Trafico_Web_Pct | UNSUPPORTED (country) | CONSTANT (Regional) | Dim_Constants |
| Trafico_P2P_Pct | UNSUPPORTED (country) | CONSTANT (Regional) | Dim_Constants |
| Trafico_Otros_Pct | DERIVED | CONSTANT (Calculated) | Dim_Constants |
| CAPEX_Uplift_Factor | DERIVED | CONSTANT (Parameter) | Dim_Constants |

---

## DAX Measure Classification

| Measure | Governance Layer | Tables Referenced |
|---------|-----------------|-------------------|
| Total Trafico | OBSERVED | Fact_Observed_Data |
| Total CAPEX | OBSERVED | Fact_Observed_Data |
| Total Ingresos | OBSERVED | Fact_Observed_Data |
| Total Inversion Necesaria | ESTIMATED | Fact_Estimated_Data |
| Deficit de Inversion | ESTIMATED | Fact_Observed_Data + Fact_Estimated_Data |
| CAPEX por TB | ESTIMATED | Fact_Observed_Data |
| Ingreso por TB | ESTIMATED | Fact_Observed_Data |
| YOY Traffic Growth | OBSERVED | Fact_Observed_Data |
| YOY CAPEX Change | OBSERVED | Fact_Observed_Data |
| Porcentaje Trafico Streaming | CONSTANT | Dim_Constants |
| Porcentaje Trafico Web | CONSTANT | Dim_Constants |
| Porcentaje Trafico P2P | CONSTANT | Dim_Constants |
| Score Riesgo Geopolitico | POLICY MODEL | Fact_Policy_Scores |
| Max Riesgo por Pais | POLICY MODEL | Fact_Policy_Scores |

---

## Policy Model Version Control

All POLICY MODEL variables must track:

| Field | Rule |
|-------|------|
| **Version** | Semantic versioning (v1, v2, etc.) |
| **Date** | Date of model creation/modification |
| **Weights** | Explicit weight values for composite scores |
| **Formula** | Reproducible DAX or pseudo-DAX |
| **Sources** | Qualitative reports used for coding |
| **Author** | Person/agent who coded the model |

### Score_Riesgo_Geopolitico v1

```dax
Score_Riesgo_Geopolitico v1 =
VAR Peso_Vendor = 0.40
VAR Peso_Restriccion = 0.30
VAR Peso_Toolbox = 0.20
VAR Peso_Regulatorio = 0.10
RETURN
    (Riesgo_Proveedores_Chinos * Peso_Vendor)
    + (Ha_Restringido_Huawei * Peso_Restriccion)
    + (Toolbox_Adoptado * Peso_Toolbox)
    + (Dependencia_Regulatoria * Peso_Regulatorio)
```

**Weights source:** Expert judgment calibrated to ENISA 5G Toolbox methodology (2020–2025).

### Estado_Regulacion v1

| Category | Code | Description |
|----------|------|-------------|
| Fair Share Active | 2 | Country has proposed/enacted platform contribution regulation |
| Monitoring | 1 | Country following EC Fair Share debate |
| No Action | 0 | No regulatory activity detected |

**Source:** EC Digital Decade DESI country profiles + BEREC regulatory reports.

---

## Governance Metadata Attributes (DEC-008)

Every model variable must include the following eight metadata attributes:

| # | Field | Description | Mandatory |
|---|-------|-------------|-----------|
| 1 | Governance_Layer | Classification per DEC-007 | YES |
| 2 | Model_Version | Version of model/methodology (v1, v2...) or N/A | YES (ESTIMATED/POLICY_MODEL) |
| 3 | Confidence_Level | High / Medium / Low | YES |
| 4 | Review_Date | Last methodological validation (YYYY-MM-DD) | YES |
| 5 | Review_Owner | Responsible validator | YES |
| 6 | Source_Type | Official Statistic / Regulatory Report / Industry Report / Model-Derived / Constant | YES |
| 7 | Reproducible | Yes / No | YES |
| 8 | Documentation_Reference | File path to methodology document | YES |

### Default Values by Layer

| Attribute | OBSERVED | ESTIMATED | POLICY_MODEL | CONSTANT |
|-----------|----------|-----------|--------------|----------|
| Confidence_Level | High | Medium | Medium | Medium |
| Reproducible | Yes | Yes | Yes | Yes |
| Model_Version | N/A | Required (v1+) | Required (v1+) | N/A |
| Source_Type | Official Statistic | Model-Derived | Regulatory Report | Industry Report |

The full governance register with all variable-level metadata is maintained in `docs/08_DATA_GOVERNANCE_REGISTER.md`.

---

## Rules

### Rule MGL-01: Every variable must have exactly one classification

No variable may be unclassified. The four categories (OBSERVED, ESTIMATED, POLICY MODEL, CONSTANT) are mutually exclusive and collectively exhaustive.

### Rule MGL-02: OBSERVED and POLICY MODEL must be physically separated

Variables classified as OBSERVED must reside in `Fact_Observed_Data`. Variables classified as POLICY MODEL must reside in `Fact_Policy_Scores`. They cannot coexist in the same table.

### Rule MGL-03: CONSTANTS cannot be used as per-country data

Constant values from Dim_Constants can only be used as reference values. When displayed alongside country data, they must be clearly labeled as "Global average" or "Regional estimate."

### Rule MGL-04: POLICY MODEL variables must document version and weights

Every POLICY MODEL variable must include: version number, explicit weights, reproducible formula, and source attribution for the qualitative inputs used.

### Rule MGL-05: ESTIMATED variables must document assumptions

Every ESTIMATED variable must include: the base OBSERVED variables used, the assumption applied (with source), and the DAX formula.

### Rule MGL-06: Governance layer must be visible in the dashboard

The dashboard must include a visual indicator showing which governance layer each KPI belongs to, enabling the user to distinguish OBSERVED from POLICY MODEL data at a glance.

### Rule MGL-07: Every variable must have a governance register entry

No variable may exist in the model without a complete entry in `docs/08_DATA_GOVERNANCE_REGISTER.md` including Governance_Layer, Confidence_Level, Review_Date, Review_Owner, and Documentation_Reference. The model must be auditable variable-by-variable without consulting DAX code or external sources.

---

## Compliance Checklist

### Model Governance Layer
- [ ] Every model variable classified as OBSERVED / ESTIMATED / POLICY MODEL / CONSTANT
- [ ] Fact_Observed_Data created and populated with OBSERVED variables only
- [ ] Fact_Estimated_Data created and populated with ESTIMATED variables
- [ ] Fact_Policy_Scores created and populated with POLICY MODEL variables
- [ ] Dim_Constants created and populated with CONSTANT values
- [ ] Dim_Paises, Dim_Proveedores, Dim_Calendario as shared dimensions
- [ ] Relationships established with proper cross-filter direction
- [ ] All POLICY MODEL variables have version + weights documented
- [ ] All ESTIMATED variables have assumption documentation
- [ ] Dashboard includes governance layer indicator
- [ ] Cross-filtering respects table boundaries

### Governance Metadata (DEC-008)
- [ ] Every variable has Governance_Layer assigned
- [ ] Every variable has Confidence_Level documented
- [ ] Every variable has Review_Date recorded
- [ ] Every variable has Review_Owner identified
- [ ] Every variable has Documentation_Reference
- [ ] Every variable has Source_Type classified
- [ ] Every variable has Reproducible flag set
- [ ] ESTIMATED variables have Model_Version + documented assumptions
- [ ] POLICY_MODEL variables have Model_Version + weights + methodology
- [ ] CONSTANT variables have geographic limitations documented
- [ ] Governance register (`docs/08_DATA_GOVERNANCE_REGISTER.md`) complete
- [ ] Model is auditable variable-by-variable without external DAX consultation
