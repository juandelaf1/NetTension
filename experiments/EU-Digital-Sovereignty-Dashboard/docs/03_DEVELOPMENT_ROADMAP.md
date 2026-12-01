# DEVELOPMENT ROADMAP

## Phase 0: Data Source Discovery
**Status:** In Progress — BLOCKING ALL FURTHER PHASES

### Objective
Identify, validate, and catalog all public data sources before any modeling or development begins.

### Context
Per DEC-006, synthetic data is prohibited. All model variables must be traceable to real public sources.

### Tasks
- [ ] Locate Eurostat datasets (traffic, TIC indicators, broadband)
- [ ] Locate OECD datasets (telecom indicators, investment)
- [ ] Identify operator annual reports (Telefonica, DT, Orange, Vodafone)
- [ ] Identify EU regulatory documentation (Fair Share, Digital Decade)
- [ ] Locate ENISA 5G risk assessments
- [ ] Create DATA_SOURCE_INVENTORY.md with all candidates
- [ ] Document source URL, query date, and usage for each column
- [ ] Present source inventory for user validation
- [ ] Await explicit approval before advancing to Phase 1

### Gate
**NO WORK ON PHASE 1+ UNTIL PHASE 0 IS APPROVED**

### Deliverables
- `docs/DATA_SOURCE_INVENTORY.md`
- Data dictionary with source metadata

---

## Phase 1: Data Discovery & Profiling
**Status:** IN PROGRESS (authorized by DEC-008)

### Context
Phase 1 runs in parallel with the Data Governance Metadata Extension (DEC-008). Both the data discovery work and the governance register must be complete before advancing to Phase 2.

### Tasks
- [ ] Download Eurostat ISOC_TF dataset (broadband traffic by country)
- [ ] Download OECD Telecom Database (CAPEX, revenue, investment)
- [ ] Download BEREC benchmark reports (market data)
- [ ] Collect ENISA 5G risk assessment reports
- [ ] Collect EC Digital Decade DESI country profiles
- [ ] Collect Sandvine/AppLogic Global Internet Phenomena Report
- [ ] Profile each dataset: dimensions, data types, nulls, duplicates
- [ ] Document cleaning strategy for each source
- [ ] Integrate datasets into unified star schema structure
- [ ] Validate cross-source compatibility (country codes, time periods)

### Data Governance (Parallel Track per DEC-008)
- [ ] `docs/08_DATA_GOVERNANCE_REGISTER.md` created
- [ ] Every variable assigned Governance_Layer, Confidence_Level, Review_Date
- [ ] ESTIMATED variables documented with assumptions
- [ ] POLICY_MODEL variables documented with weights + methodology
- [ ] CONSTANT variables documented with geographic limitations
- [ ] Audit trail verified: no unregistered variables

### Deliverables
- Raw data files in `data/raw/`
- Processed data files in `data/processed/`
- Data profiling report
- Updated data dictionary with governance metadata
- `docs/08_DATA_GOVERNANCE_REGISTER.md`

---

## Phase 2: Data Model Design
**Status:** Pending

### Tasks
- [ ] Define star schema: Fact_Trafico, Dim_Paises, Dim_Proveedores, Dim_Calendario
- [ ] Establish relationships (cardinality, cross-filter)
- [ ] Validate schema with test queries

### Deliverables
- Star schema diagram
- Relationship map

---

## Phase 3: DAX Measure Development
**Status:** Pending

### Tasks
- [ ] Develop base measures (Total Traffic, Total CAPEX)
- [ ] Develop calculated measures (Deficit de Inversion, % Streaming, Risk Score)
- [ ] Implement time intelligence (YOY, Moving Average)
- [ ] Handle division by zero with DIVIDE
- [ ] Validate measures against manual calculations

### Deliverables
- `src_dax/measures.md` with all measures
- `src_dax/validation_queries.md`

---

## Phase 4: Visual Design & Layout
**Status:** Pending

### Tasks
- [ ] Design wireframe (4-6 visuals layout)
- [ ] Implement 3 Executive KPIs
- [ ] Implement Scatter Plot
- [ ] Implement Traffic Comparison
- [ ] Implement Risk Matrix
- [ ] Implement Governance Section
- [ ] Add slicers (Year, Country, Vendor)
- [ ] Configure cross-filtering
- [ ] Apply accessible color palette
- [ ] Add tooltips

### Deliverables
- `dashboard/EU_Digital_Sovereignty.pbix`

---

## Phase 5: Governance & Bias Audit
**Status:** Pending

### Tasks
- [ ] Identify data biases (encrypted traffic, sampling, representation)
- [ ] Document financial impact
- [ ] Document reputational impact
- [ ] Add governance visual to dashboard
- [ ] Propose mitigation strategies

### Deliverables
- Governance section in dashboard
- Bias audit notes

---

## Phase 6: Documentation & Publishing
**Status:** Pending

### Tasks
- [ ] Complete README.md
- [ ] Capture screenshots
- [ ] Publish to Power BI Service
- [ ] Obtain Publish to Web URL
- [ ] Initialize Git repository
- [ ] Push to GitHub

### Deliverables
- Published dashboard URL
- GitHub repository
- `assets/screenshots/` with 3+ screenshots

---

## Milestones

| Milestone | Phase | Target Date |
|-----------|-------|-------------|
| M0: Sources Approved | Phase 0 | 2026-06-08 |
| M0.5: Feasibility Audited | Phase 0.5 | 2026-06-08 |
| M0.7: Governance Layer Approved | DEC-007 | 2026-06-08 |
| M0.8: Meta Extension Approved | DEC-008 | 2026-06-08 |
| M1: Data Ready | Phase 1 | TBD |
| M2: Model Approved | Phase 2 | BLOCKED |
| M3: Measures Validated | Phase 3 | BLOCKED |
| M4: Dashboard Built | Phase 4 | BLOCKED |
| M5: Audited | Phase 5 | BLOCKED |
| M6: Delivered | Phase 6 | BLOCKED |
