# ACCEPTANCE CRITERIA

## Dashboard

### Visuals
- [ ] 3 Executive KPIs (Traffic Volume, CAPEX Deficit, Risk Score)
- [ ] Scatter Plot (Investment vs. Traffic by Country)
- [ ] Traffic Comparison Visual (Platform vs. Operator)
- [ ] Risk Matrix (Geopolitical Risk by Country)
- [ ] Governance Section (bias warnings & impact assessment)

### Interactivity
- [ ] Cross-filtering enabled between all visuals
- [ ] Slicers for: Year, Country, Vendor Type
- [ ] Tooltip descriptions on every KPI
- [ ] Drill-through from country to detail page

## Data Model

### Tables (4-Layer Architecture per DEC-007)
- [ ] Fact_Observed_Data (OBSERVED: traffic, CAPEX, revenue)
- [ ] Fact_Estimated_Data (ESTIMATED: derived investment)
- [ ] Fact_Policy_Scores (POLICY MODEL: risk scores, regulations)
- [ ] Dim_Constants (CONSTANT: global/regional reference values)
- [ ] Dim_Paises (country metadata, region)
- [ ] Dim_Proveedores (vendor metadata, HQ country)
- [ ] Dim_Calendario (date dimension for time intelligence)

### Schema
- [ ] Star Schema validated across all 4 fact tables
- [ ] OBSERVED and POLICY MODEL physically separated
- [ ] Relationships defined with proper cardinality
- [ ] Cross-filter direction configured correctly

## DAX Metrics

### Mandatory Measures
- [ ] Deficit de Inversion (Investment Deficit)
- [ ] Porcentaje Trafico Streaming (Streaming Traffic %)
- [ ] Score Riesgo Geopolitico (Geopolitical Risk Score)

### Validation
- [ ] Measures return correct values on sample data
- [ ] Measures handle DIVIDE/0 gracefully
- [ ] Time intelligence measures respect calendar boundaries

## Governance

### Bias Assessment
- [ ] Encrypted Traffic Bias identified and documented
- [ ] Financial Impact of bias estimated
- [ ] Reputational Impact of bias described
- [ ] Visual mitigation implemented in dashboard

### Model Governance Layer
- [ ] Every variable classified as OBSERVED / ESTIMATED / POLICY MODEL / CONSTANT
- [ ] Fact tables physically separated per governance layer
- [ ] POLICY MODEL variables include version + weights
- [ ] ESTIMATED variables include assumption documentation
- [ ] CONSTANTS labeled as regional/global in visuals
- [ ] Dashboard displays governance layer per KPI

### Data Governance Register (DEC-008)
- [ ] `docs/08_DATA_GOVERNANCE_REGISTER.md` created and complete
- [ ] Every variable has Governance_Layer assigned
- [ ] Every variable has Confidence_Level documented (High/Medium/Low)
- [ ] Every variable has Review_Date recorded
- [ ] Every variable has Review_Owner identified
- [ ] Every variable has Documentation_Reference
- [ ] Every variable has Source_Type classified
- [ ] Every variable has Reproducible flag set
- [ ] ESTIMATED variables have Model_Version + documented assumptions
- [ ] POLICY_MODEL variables have Model_Version + weights + methodology
- [ ] CONSTANT variables have geographic limitations documented
- [ ] Model is auditable variable-by-variable without consulting DAX or external sources

## Data Quality

### Source Traceability
- [ ] All variables have a documented public source
- [ ] All sources include URL, query date, and usage justification
- [ ] Full traceability exists from column to origin
- [ ] No synthetic or simulated data in the model
- [ ] Data dictionary includes source metadata for all columns

### Completeness
- [ ] Data source inventory approved before Phase 1
- [ ] Multiple public sources integrated (minimum 2)
- [ ] Coverage across traffic, CAPEX, regulatory, and risk dimensions

## Delivery

### Files
- [ ] PBIX file exported and stored in `dashboard/`
- [ ] README.md complete with all required sections
- [ ] Screenshots captured in `assets/screenshots/`
- [ ] Publish to Web URL obtained
- [ ] GitHub repository initialized and pushed

### Documentation
- [ ] Data Dictionary (`docs/06_DATA_DICTIONARY.md`) complete
- [ ] DAX measures documented (`src_dax/measures.md`)
- [ ] Decision Log (`docs/04_DECISION_LOG.md`) updated
- [ ] Development Roadmap (`docs/03_DEVELOPMENT_ROADMAP.md`) current
