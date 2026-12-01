# DECISION LOG

## DEC-001

**Date:** 2026-06-08

**Decision:**
Power BI is the primary platform.

**Reason:**
Required by project constraints. Enterprise-grade BI tool with native DAX support, star schema modeling, and publish-to-web capabilities.

**Alternatives Considered:**
- Tableau: Strong visualization but higher licensing cost
- Looker Studio: Limited offline modeling
- Streamlit + Plotly: Full flexibility but requires Python knowledge

**Status:**
APPROVED

---

## DEC-002

**Date:** 2026-06-08

**Decision:**
Project Topic: EU Digital Sovereignty Dashboard

**Reason:**
High business relevance for current EU regulatory context. Strong portfolio differentiation for data analytics. Direct alignment with BEREC, ETNO, and EU Digital Decade policy objectives.

**Alternatives Considered:**
- Telecom Churn Analysis: Overused topic
- E-commerce Sales Dashboard: Low differentiation
- COVID-19 Tracking: Outdated relevance

**Status:**
APPROVED

---

## DEC-003

**Date:** 2026-06-08

**Decision:**
Methodology: Spec Driven Development (SDD)

**Reason:**
Ensures traceability and controlled execution. Each phase has defined deliverables and acceptance criteria. Prevents scope creep and maintains alignment with business questions.

**Alternatives Considered:**
- Agile Scrum: Too process-heavy for single developer
- Waterfall: Insufficient flexibility
- Lean: Insufficient documentation rigor

**Status:**
APPROVED

---

## DEC-004

**Date:** 2026-06-08

**Decision:**
Data Sources: Synthetic dataset based on BEREC, ITU, and Sandvine reports

**Reason:**
Real telecom infrastructure data is proprietary. A synthetic dataset calibrated to public benchmarks enables demonstration of all dashboard capabilities without confidentiality issues.

**Status:**
APPROVED — SUPERSEDED BY DEC-006

---

## DEC-006

**Date:** 2026-06-08

**Decision:**
Synthetic data is PROHIBITED. All data must be traceable to real public sources.

**Reason:**
Project integrity requires full traceability to public sources. Synthetic data introduces unverifiable assumptions that compromise governance and bias assessment.

**Impact:**
- DEC-004 is superseded
- All synthetic datasets are discarded
- New Phase 0 (Data Source Discovery) added to roadmap
- Data Source Inventory document created

**Regulatory Framework:**
- DG-001: Dataset must integrate multiple public sources
- DG-002: Every column needs source, URL, query date, justification
- DG-003: Source discovery must complete before any Power BI work

**Status:**
APPROVED

---

## DEC-007

**Date:** 2026-06-08

**Decision:**
Mandatory Model Governance Layer (MGL) with 4-tier classification and physical table separation.

**Classification Tiers:**
1. **OBSERVED** — Directly measured from official sources (Eurostat, OECD)
2. **ESTIMATED** — Derived from observed data with explicit assumptions
3. **POLICY MODEL** — Analytical construction / regulatory interpretation (NOT observed data)
4. **CONSTANT** — Fixed global/regional values without country granularity

**Architecture Requirements:**
- Fact_Observed_Data: OBSERVED variables only
- Fact_Estimated_Data: ESTIMATED variables only
- Fact_Policy_Scores: POLICY MODEL variables only (version + weights mandatory)
- Dim_Constants: CONSTANT values (cannot be used as per-country data)
- OBSERVED and POLICY MODEL must be physically separated tables
- Dashboard must show governance layer indicator per KPI

**Reason:**
Ensures the model is auditable, reproducible, and transparent in assumptions. Prevents mixing of observed data with policy interpretations. Required for validity in EU digital policy analysis.

**Status:**
APPROVED

---

## DEC-005

**Date:** 2026-06-08

**Decision:**
Language: English for all dashboard labels and documentation

**Reason:**
Target audience includes European Commission officials and international stakeholders. English ensures accessibility across all EU member states.

**Status:**
APPROVED

---

## DEC-008

**Date:** 2026-06-08

**Decision:**
Phase Gate Approval for Phase 1 + Mandatory Data Governance Metadata Extension.

**Phase 1 Authorization:**
- Variable Feasibility Report: APPROVED
- Model Governance Layer (DEC-007): APPROVED
- Architecture (4-layer, OBSERVED/ESTIMATED/POLICY_MODEL/CONSTANT): APPROVED
- No architectural blockers remain

**Data Governance Metadata Extension:**
Every model variable must include the following mandatory attributes:
- Governance_Layer, Model_Version, Confidence_Level, Review_Date
- Review_Owner, Source_Type, Reproducible, Documentation_Reference

**Rules:**
- OBSERVED: Confidence_Level = High, Reproducible = Yes, Model_Version = N/A
- ESTIMATED: Confidence_Level = Medium, Reproducible = Yes, Model_Version mandatory
- POLICY_MODEL: Confidence_Level justified, Reproducible = Yes, Model_Version mandatory, weights documented
- CONSTANT: Confidence_Level = Medium, Reproducible = Yes, geographic limitations documented

**New Deliverable:** `docs/08_DATA_GOVERNANCE_REGISTER.md`

**Acceptance Criterion:** No variable may exist in the model without Governance_Layer, Confidence_Level, Review_Date, Review_Owner, and Documentation_Reference.

**Status:**
APPROVED
