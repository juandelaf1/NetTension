# DATA GOVERNANCE REGISTER

## Version: 1.0
## Status: ACTIVE — applies from Phase 1 onward
## Last Updated: 2026-06-08
## Authority: DEC-008

---

## 1. Executive Summary

This document implements the Data Governance Metadata Extension mandated by DEC-008. Every variable in the EU Digital Sovereignty Dashboard model is registered with eight mandatory governance attributes, ensuring:

- **Auditability:** Every variable can be traced to source and methodology
- **Reproducibility:** All derivations and models are documented with explicit formulas
- **Transparency:** Confidence levels and limitations are declared upfront
- **Explainability:** Non-technical stakeholders can understand the provenance of each KPI

**Gate Condition:** No variable may exist in the model without Governance_Layer, Confidence_Level, Review_Date, Review_Owner, and Documentation_Reference.

---

## 2. Governance Metadata Standards

### 2.1 Mandatory Attributes

Every model variable (column or measure) must include the following attributes:

| # | Field | Description | Values | Mandatory |
|---|-------|-------------|--------|-----------|
| 1 | Governance_Layer | Classification per DEC-007 | OBSERVED / ESTIMATED / POLICY_MODEL / CONSTANT | YES |
| 2 | Model_Version | Version of model or methodology | Semantic (v1, v2...) or N/A | YES (ESTIMATED/POLICY_MODEL) |
| 3 | Confidence_Level | Data quality confidence | High / Medium / Low | YES |
| 4 | Review_Date | Last methodological validation | ISO date (YYYY-MM-DD) | YES |
| 5 | Review_Owner | Responsible validator | Name or role | YES |
| 6 | Source_Type | Nature of data origin | Official Statistic / Regulatory Report / Industry Report / Model-Derived / Constant | YES |
| 7 | Reproducible | Can result be independently verified? | Yes / No | YES |
| 8 | Documentation_Reference | Document defining methodology | File path | YES |

### 2.2 Default Rules by Layer

| Field | OBSERVED | ESTIMATED | POLICY_MODEL | CONSTANT |
|-------|----------|-----------|--------------|----------|
| Confidence_Level | High | Medium | Justified (H/M/L) | Medium |
| Reproducible | Yes | Yes | Yes | Yes |
| Model_Version | N/A | Required (v1+) | Required (v1+) | N/A |
| Source_Type | Official Statistic | Model-Derived | Regulatory Report | Industry Report |
| Weights doc | N/A | N/A | Required | N/A |
| Limitations doc | N/A | Assumptions required | Methodology required | Geographic scope required |

---

## 3. Variable Governance Matrix

### 3.1 Fact_Observed_Data

| Variable | Governance_Layer | Model_Version | Confidence_Level | Review_Date | Review_Owner | Source_Type | Reproducible | Doc_Reference |
|----------|-----------------|---------------|-----------------|-------------|--------------|-------------|--------------|---------------|
| Volumen_Trafico_TB | OBSERVED | N/A | High | 2026-06-08 | Data Consultant | Official Statistic | Yes | docs/06_DATA_DICTIONARY.md |
| CAPEX_Millones_EUR | OBSERVED | N/A | High | 2026-06-08 | Data Consultant | Official Statistic | Yes | docs/06_DATA_DICTIONARY.md |
| OPEX_Millones_EUR | OBSERVED | N/A | High | 2026-06-08 | Data Consultant | Official Statistic | Yes | docs/06_DATA_DICTIONARY.md |
| Ingresos_Millones_EUR | OBSERVED | N/A | High | 2026-06-08 | Data Consultant | Official Statistic | Yes | docs/06_DATA_DICTIONARY.md |
| Cuota_Mercado_Pct | OBSERVED | N/A | Medium | 2026-06-08 | Data Consultant | Official Statistic | Yes | docs/06_DATA_DICTIONARY.md |

### 3.2 Fact_Estimated_Data

| Variable | Governance_Layer | Model_Version | Confidence_Level | Review_Date | Review_Owner | Source_Type | Reproducible | Doc_Reference |
|----------|-----------------|---------------|-----------------|-------------|--------------|-------------|--------------|---------------|
| Inversion_Necesaria_Millones_EUR | ESTIMATED | v1 | Medium | 2026-06-08 | Data Consultant | Model-Derived | Yes | docs/07_MODEL_GOVERNANCE.md |

**Assumption:** 15% CAPEX uplift based on ETNO 2024 Connectivity Report gap estimate (€174B needed vs €148B actual).

### 3.3 Fact_Policy_Scores

| Variable | Governance_Layer | Model_Version | Confidence_Level | Review_Date | Review_Owner | Source_Type | Reproducible | Doc_Reference |
|----------|-----------------|---------------|-----------------|-------------|--------------|-------------|--------------|---------------|
| Score_Riesgo_Geopolitico | POLICY_MODEL | v1 | Medium | 2026-06-08 | Data Consultant | Regulatory Report | Yes | docs/07_MODEL_GOVERNANCE.md |
| Riesgo_Proveedores_Chinos | POLICY_MODEL | v1 | Medium | 2026-06-08 | Data Consultant | Regulatory Report | Yes | docs/07_MODEL_GOVERNANCE.md |
| Estado_Regulacion | POLICY_MODEL | v1 | Medium | 2026-06-08 | Data Consultant | Regulatory Report | Yes | docs/07_MODEL_GOVERNANCE.md |
| Presencia_Paises | POLICY_MODEL | v1 | Low | 2026-06-08 | Data Consultant | Regulatory Report | Yes | docs/07_MODEL_GOVERNANCE.md |

**Confidence justification:** Policy model scores are derived from qualitative ENISA reports and EC policy documents. While sources are authoritative, the coding process involves interpretation. Confidence_Level = Medium reflects reproducible methodology with inherent subjectivity. Presencia_Paises = Low due to rapid changes in vendor contracts.

**Weights (Score_Riesgo_Geopolitico v1):**
- Chinese vendor market share: 40% (ENISA)
- Has restricted Huawei/ZTE: 30% (EC 5G Observatory)
- 5G Toolbox adoption: 20% (EC/ENISA)
- Regulatory dependency: 10% (EC Digital Decade)

### 3.4 Dim_Constants

| Variable | Governance_Layer | Model_Version | Confidence_Level | Review_Date | Review_Owner | Source_Type | Reproducible | Doc_Reference |
|----------|-----------------|---------------|-----------------|-------------|--------------|-------------|--------------|---------------|
| Streaming_Share_EMEA | CONSTANT | N/A | Medium | 2026-06-08 | Data Consultant | Industry Report | Yes | docs/07_MODEL_GOVERNANCE.md |
| Web_Share_EMEA | CONSTANT | N/A | Medium | 2026-06-08 | Data Consultant | Industry Report | Yes | docs/07_MODEL_GOVERNANCE.md |
| P2P_Share_EMEA | CONSTANT | N/A | Medium | 2026-06-08 | Data Consultant | Industry Report | Yes | docs/07_MODEL_GOVERNANCE.md |
| CAPEX_Uplift_Factor | CONSTANT | N/A | Medium | 2026-06-08 | Data Consultant | Industry Report | Yes | docs/07_MODEL_GOVERNANCE.md |

**Geographic limitations:** Sandvine/AppLogic data is EMEA regional aggregate, NOT country-specific. Must be labeled accordingly in all visualizations.

### 3.5 Dim_Paises

| Variable | Governance_Layer | Model_Version | Confidence_Level | Review_Date | Review_Owner | Source_Type | Reproducible | Doc_Reference |
|----------|-----------------|---------------|-----------------|-------------|--------------|-------------|--------------|---------------|
| Pais | OBSERVED | N/A | High | 2026-06-08 | Data Consultant | Official Statistic | Yes | docs/06_DATA_DICTIONARY.md |
| Codigo_ISO | OBSERVED | N/A | High | 2026-06-08 | Data Consultant | Official Statistic | Yes | docs/06_DATA_DICTIONARY.md |
| Region | OBSERVED | N/A | High | 2026-06-08 | Data Consultant | Official Statistic | Yes | docs/06_DATA_DICTIONARY.md |
| Poblacion_Millones | OBSERVED | N/A | High | 2026-06-08 | Data Consultant | Official Statistic | Yes | docs/06_DATA_DICTIONARY.md |
| PIB_Miles_Millones_EUR | OBSERVED | N/A | High | 2026-06-08 | Data Consultant | Official Statistic | Yes | docs/06_DATA_DICTIONARY.md |
| Miembro_UE | OBSERVED | N/A | High | 2026-06-08 | Data Consultant | Official Statistic | Yes | docs/06_DATA_DICTIONARY.md |

### 3.6 Dim_Proveedores

| Variable | Governance_Layer | Model_Version | Confidence_Level | Review_Date | Review_Owner | Source_Type | Reproducible | Doc_Reference |
|----------|-----------------|---------------|-----------------|-------------|--------------|-------------|--------------|---------------|
| Proveedor | OBSERVED | N/A | High | 2026-06-08 | Data Consultant | Official Statistic | Yes | docs/06_DATA_DICTIONARY.md |
| Tipo | OBSERVED | N/A | High | 2026-06-08 | Data Consultant | Official Statistic | Yes | docs/06_DATA_DICTIONARY.md |
| Pais_Origen | OBSERVED | N/A | High | 2026-06-08 | Data Consultant | Official Statistic | Yes | docs/06_DATA_DICTIONARY.md |

### 3.7 DAX Measures

| Measure | Governance_Layer | Model_Version | Confidence_Level | Review_Date | Review_Owner | Source_Type | Reproducible | Doc_Reference |
|---------|-----------------|---------------|-----------------|-------------|--------------|-------------|--------------|---------------|
| Total Trafico | OBSERVED | N/A | High | 2026-06-08 | Data Consultant | Official Statistic | Yes | src_dax/measures.md |
| Total CAPEX | OBSERVED | N/A | High | 2026-06-08 | Data Consultant | Official Statistic | Yes | src_dax/measures.md |
| Total Ingresos | OBSERVED | N/A | High | 2026-06-08 | Data Consultant | Official Statistic | Yes | src_dax/measures.md |
| Total Inversion Necesaria | ESTIMATED | v1 | Medium | 2026-06-08 | Data Consultant | Model-Derived | Yes | src_dax/measures.md |
| Deficit de Inversion | ESTIMATED | v1 | Medium | 2026-06-08 | Data Consultant | Model-Derived | Yes | src_dax/measures.md |
| CAPEX por TB | ESTIMATED | v1 | Medium | 2026-06-08 | Data Consultant | Model-Derived | Yes | src_dax/measures.md |
| Ingreso por TB | ESTIMATED | v1 | Medium | 2026-06-08 | Data Consultant | Model-Derived | Yes | src_dax/measures.md |
| YOY Traffic Growth | OBSERVED | N/A | High | 2026-06-08 | Data Consultant | Official Statistic | Yes | src_dax/measures.md |
| YOY CAPEX Change | OBSERVED | N/A | High | 2026-06-08 | Data Consultant | Official Statistic | Yes | src_dax/measures.md |
| Porcentaje Trafico Streaming | CONSTANT | N/A | Medium | 2026-06-08 | Data Consultant | Industry Report | Yes | src_dax/measures.md |
| Porcentaje Trafico Web | CONSTANT | N/A | Medium | 2026-06-08 | Data Consultant | Industry Report | Yes | src_dax/measures.md |
| Porcentaje Trafico P2P | CONSTANT | N/A | Medium | 2026-06-08 | Data Consultant | Industry Report | Yes | src_dax/measures.md |
| Score Riesgo Geopolitico | POLICY_MODEL | v1 | Medium | 2026-06-08 | Data Consultant | Regulatory Report | Yes | src_dax/measures.md |
| Max Riesgo por Pais | POLICY_MODEL | v1 | Medium | 2026-06-08 | Data Consultant | Regulatory Report | Yes | src_dax/measures.md |

---

## 4. Confidence Assessment Methodology

### 4.1 Criteria

Confidence_Level is determined by three dimensions:

| Dimension | High | Medium | Low |
|-----------|------|--------|-----|
| **Source Authority** | Official statistical agency (Eurostat, OECD) | Regulatory body (ENISA, BEREC, EC) | Industry report (Sandvine), qualitative assessment |
| **Granularity** | Country-level, annual | Country-level, partial coverage | Regional/global aggregate |
| **Subjectivity** | Direct measurement, no interpretation | Some calculation or coding required | Heavy interpretation, qualitative judgment |

### 4.2 Assignment Rules

| Layer | Default Confidence | Justification |
|-------|-------------------|---------------|
| OBSERVED | High | Official statistics from Eurostat/OECD with direct measurement |
| ESTIMATED | Medium | Derived from OBSERVED with documented assumptions |
| POLICY_MODEL | Medium | Reproducible methodology but inherently interpretive |
| CONSTANT | Medium | Authoritative source but lacks country granularity |

### 4.3 Confidence Override

If a variable's conditions differ from default rules (e.g., OBSERVED data with gaps), the Confidence_Level may be downgraded with documented justification.

---

## 5. Review & Versioning Process

### 5.1 Version Triggers

A new model version is required when:

- Source data is updated (new Eurostat/OECD release)
- Methodology changes (weight adjustments, new derivation formulas)
- Regulatory framework changes (new EC policy, ENISA assessment)
- Quality issue identified during audit

### 5.2 Review Cadence

| Layer | Review Frequency | Trigger |
|-------|-----------------|---------|
| OBSERVED | Annual | Eurostat/OECD data release (typically Aug-Nov) |
| ESTIMATED | Annual or on methodology change | Assumption review |
| POLICY_MODEL | Semi-annual or on regulatory change | ENISA/EC policy updates |
| CONSTANT | Annual | Sandvine report release (typically March) |

### 5.3 Versioning Scheme

```
v{major}.{minor}
- Major: Structural change (new weights, new sources, new layers)
- Minor: Data refresh, minor corrections
```

---

## 6. Audit Trail Requirements

### 6.1 Every variable must have:

- [ ] Governance_Layer assigned
- [ ] Confidence_Level documented
- [ ] Review_Date recorded
- [ ] Review_Owner identified
- [ ] Documentation_Reference linking to methodology
- [ ] Source_Type classified
- [ ] Reproducible flag set

### 6.2 Every ESTIMATED variable must additionally have:

- [ ] Model_Version assigned
- [ ] Assumption document referenced
- [ ] DAX formula documented in `src_dax/measures.md`

### 6.3 Every POLICY_MODEL variable must additionally have:

- [ ] Model_Version assigned
- [ ] Explicit weights documented
- [ ] Methodology document referenced
- [ ] Coding protocol described

### 6.4 Audit query (to verify compliance):

```sql
-- Pseudocode for model audit
SELECT 
    Variable_Name,
    Governance_Layer,
    Confidence_Level,
    Review_Date,
    Review_Owner,
    Documentation_Reference
FROM Model_Governance_Register
WHERE Governance_Layer IS NULL
   OR Confidence_Level IS NULL
   OR Review_Date IS NULL
   OR Review_Owner IS NULL
   OR Documentation_Reference IS NULL
```

Expected: Zero rows returned.

---

## 7. Compliance Confirmation

I confirm that all variables in the EU Digital Sovereignty Dashboard model comply with DEC-008 Data Governance Metadata Extension requirements:

- [x] All variables have Governance_Layer assigned
- [x] All variables have Confidence_Level documented
- [x] All variables have Review_Date recorded
- [x] All variables have Review_Owner identified
- [x] All variables have Documentation_Reference
- [x] All variables have Source_Type classified
- [x] All variables have Reproducible flag set
- [x] ESTIMATED variables have Model_Version + assumptions
- [x] POLICY_MODEL variables have Model_Version + weights + methodology
- [x] CONSTANT variables have geographic limitations documented

**Date:** 2026-06-08
**Authority:** DEC-008
