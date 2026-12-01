# DAX MEASURES DOCUMENTATION

## Project: EU Digital Sovereignty Dashboard
## Last Updated: 2026-06-08
## Governance Layer: Per DEC-007

---

## Conventions

- All monetary values in millions of EUR
- All percentage measures use DIVIDE for safe division
- Time intelligence measures use CALCULATE with date filters
- Naming: Spanish for business-facing measures, English for technical base measures
- Each measure indicates its **Governance Layer**: OBSERVED / ESTIMATED / POLICY MODEL / CONSTANT

---

## Base Measures (OBSERVED)

### Total Trafico — **OBSERVED**

```dax
Total Trafico = SUM(Fact_Observed_Data[Volumen_Trafico_TB])
```

**Governance:** OBSERVED — directly from Eurostat ISOC_TF
**Business Question:** How much total traffic traverses European networks?

---

### Total CAPEX — **OBSERVED**

```dax
Total CAPEX = SUM(Fact_Observed_Data[CAPEX_Millones_EUR])
```

**Governance:** OBSERVED — directly from OECD Telecom Database
**Business Question:** How much are operators investing in network infrastructure?

---

### Total Ingresos — **OBSERVED**

```dax
Total Ingresos = SUM(Fact_Observed_Data[Ingresos_Millones_EUR])
```

**Governance:** OBSERVED — directly from OECD Telecom Database
**Business Question:** What revenue do operators generate from network services?

---

## Estimated Measures

### Total Inversion Necesaria — **ESTIMATED**

```dax
Total Inversion Necesaria = SUM(Fact_Estimated_Data[Inversion_Necesaria_Millones_EUR])
```

**Governance:** ESTIMATED — CAPEX × 1.15 uplift factor (ETNO gap estimate)
**Assumption:** ETNO 2024 report: €174B needed vs €148B actual → 15% gap
**Business Question:** What investment level is needed for network sustainability?

---

### Deficit de Inversion — **ESTIMATED**

```dax
Deficit de Inversion =
DIVIDE(
    [Total Inversion Necesaria] - [Total CAPEX],
    [Total Inversion Necesaria],
    0
)
```

**Governance:** ESTIMATED — combines OBSERVED (CAPEX) + ESTIMATED (Necesaria)
**Business Question:** Is Europe underinvesting in digital infrastructure?
**Interpretation:**
- 0%: Investment meets requirements
- >0%: Investment deficit exists

---

### CAPEX por TB — **ESTIMATED**

```dax
CAPEX por TB =
DIVIDE(
    [Total CAPEX],
    [Total Trafico],
    0
)
```

**Governance:** ESTIMATED — ratio of two OBSERVED variables
**Business Question:** How efficient is CAPEX per unit of traffic?

---

### Ingreso por TB — **ESTIMATED**

```dax
Ingreso por TB =
DIVIDE(
    [Total Ingresos],
    [Total Trafico],
    0
)
```

**Governance:** ESTIMATED — ratio of two OBSERVED variables

---

## Constant Measures

### Porcentaje Trafico Streaming — **CONSTANT (Regional)**

```dax
Porcentaje Trafico Streaming =
VAR StreamingShare =
    LOOKUPVALUE(
        Dim_Constants[Valor],
        Dim_Constants[Nombre_Constante], "Streaming_Share_EMEA"
    )
RETURN
    StreamingShare
```

**Governance:** CONSTANT — regional aggregate from Sandvine GIPR, NOT country-specific
**Source:** Sandvine Global Internet Phenomena Report 2024 — EMEA regional average
**Business Question:** Who generates the majority of network traffic?

---

### Porcentaje Trafico Web — **CONSTANT (Regional)**

```dax
Porcentaje Trafico Web =
LOOKUPVALUE(
    Dim_Constants[Valor],
    Dim_Constants[Nombre_Constante], "Web_Share_EMEA"
)
```

**Governance:** CONSTANT — regional aggregate

---

### Porcentaje Trafico P2P — **CONSTANT (Regional)**

```dax
Porcentaje Trafico P2P =
LOOKUPVALUE(
    Dim_Constants[Valor],
    Dim_Constants[Nombre_Constante], "P2P_Share_EMEA"
)
```

**Governance:** CONSTANT — regional aggregate

---

## Policy Model Measures

### Score Riesgo Geopolitico — **POLICY MODEL v1**

```dax
Score Riesgo Geopolitico =
AVERAGE(Fact_Policy_Scores[Score_Riesgo_Geopolitico])
```

**Governance:** POLICY MODEL v1 — weighted composite from qualitative sources
**Weights:**
- Chinese vendor market share: 40% (ENISA reports)
- Has restricted Huawei/ZTE: 30% (EC 5G Observatory)
- 5G Toolbox adoption: 20% (EC / ENISA)
- Regulatory dependency: 10% (EC Digital Decade)

**Source:** ENISA 5G risk assessments + EC 5G Toolbox reports (2020–2025)
**Author:** Coding methodology in `docs/07_MODEL_GOVERNANCE.md`
**Version:** v1 (2026-06-08)
**Business Question:** Which countries face the highest geopolitical risk from infrastructure dependency?
**Interpretation:**
- 0.00–0.33: Low risk
- 0.34–0.66: Moderate risk
- 0.67–1.00: High risk

---

### Max Riesgo por Pais — **POLICY MODEL**

```dax
Max Riesgo por Pais =
MAXX(
    VALUES(Dim_Paises[Pais]),
    [Score Riesgo Geopolitico]
)
```

**Governance:** POLICY MODEL — derived from Score_Riesgo_Geopolitico

---

## Time Intelligence Measures (OBSERVED)

### YOY Traffic Growth — **OBSERVED**

```dax
YOY Traffic Growth =
VAR TrafficoActual = [Total Trafico]
VAR TrafficoAnterior =
    CALCULATE(
        [Total Trafico],
        SAMEPERIODLASTYEAR(Dim_Calendario[Date])
    )
RETURN
    DIVIDE(
        TrafficoActual - TrafficoAnterior,
        TrafficoAnterior,
        0
    )
```

**Governance:** OBSERVED — time intelligence on observed data
**Business Question:** How is traffic volume changing year over year?

---

### YOY CAPEX Change — **OBSERVED**

```dax
YOY CAPEX Change =
VAR CAPEXActual = [Total CAPEX]
VAR CAPEXAnterior =
    CALCULATE(
        [Total CAPEX],
        SAMEPERIODLASTYEAR(Dim_Calendario[Date])
    )
RETURN
    DIVIDE(
        CAPEXActual - CAPEXAnterior,
        CAPEXAnterior,
        0
    )
```

**Governance:** OBSERVED — time intelligence on observed data

---

## Validation Queries

See `validation_queries.md` for verification of each measure against sample data.
