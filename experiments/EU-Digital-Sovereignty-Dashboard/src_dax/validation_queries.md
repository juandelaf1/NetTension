# DAX VALIDATION QUERIES

This document contains DAX queries used to validate measures against expected values.

---

## Total Traffic Validation

```dax
EVALUATE
SUMMARIZE(
    Fact_Trafico,
    Dim_Calendario[Anio],
    "Total Traffic (TB)", [Total Trafico],
    "Total CAPEX (M EUR)", [Total CAPEX]
)
ORDER BY Dim_Calendario[Anio]
```

**Expected:** Non-negative values, increasing trend year over year.

---

## Investment Deficit Validation

```dax
EVALUATE
SUMMARIZE(
    Fact_Trafico,
    Dim_Paises[Pais],
    "Required Investment", [Total Inversion Necesaria],
    "Actual CAPEX", [Total CAPEX],
    "Deficit %", [Deficit de Inversion]
)
ORDER BY [Deficit %] DESC
```

**Expected:** Deficit values between 0 and 1 (0% to 100%).

---

## Streaming Traffic % Validation

```dax
EVALUATE
SUMMARIZE(
    Fact_Trafico,
    Dim_Calendario[Anio],
    "Streaming %", [Porcentaje Trafico Streaming],
    "Web %", [Porcentaje Trafico Web],
    "P2P %", [Porcentaje Trafico P2P]
)
ORDER BY Dim_Calendario[Anio]
```

**Expected:** Streaming + Web + P2P + Others ≈ 100%.

---

## Geopolitical Risk Validation

```dax
EVALUATE
SUMMARIZE(
    Fact_Trafico,
    Dim_Paises[Pais],
    "Risk Score", [Score Riesgo Geopolitico],
    "Max Risk", [Max Riesgo por Pais]
)
ORDER BY [Risk Score] DESC
```

**Expected:** Risk scores between 0.00 and 1.00.

---

## Time Intelligence Validation

```dax
EVALUATE
SUMMARIZE(
    Dim_Calendario,
    Dim_Calendario[Anio],
    "Traffic YOY %", [YOY Traffic Growth],
    "CAPEX YOY %", [YOY CAPEX Change]
)
ORDER BY Dim_Calendario[Anio]
```

**Expected:** First year returns BLANK (no prior period to compare).

---

## Data Integrity Check

```dax
EVALUATE
ROW(
    "Total Rows", COUNTROWS(Fact_Trafico),
    "Null Traffic", COUNTROWS(FILTER(Fact_Trafico, ISBLANK(Fact_Trafico[Volumen_Trafico_TB]))),
    "Null CAPEX", COUNTROWS(FILTER(Fact_Trafico, ISBLANK(Fact_Trafico[CAPEX_Millones_EUR]))),
    "Negative CAPEX", COUNTROWS(FILTER(Fact_Trafico, Fact_Trafico[CAPEX_Millones_EUR] < 0)),
    "Negative Traffic", COUNTROWS(FILTER(Fact_Trafico, Fact_Trafico[Volumen_Trafico_TB] < 0))
)
```

**Expected:** Zero nulls, zero negative values for core metrics.

---

## DIVIDE/0 Protection Check

```dax
EVALUATE
ROW(
    "Investment Deficit (no data)", [Deficit de Inversion],
    "CAPEX per TB (no data)", [CAPEX por TB]
)
```

**Expected:** Returns BLANK or 0, never an error.
