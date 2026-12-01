# BUSINESS QUESTION COVERAGE MATRIX

## Version: 1.0
## Status: COMPLETED — pre-Phase 1 validation
## Date: 2026-06-08

---

## Executive Summary

### Coverage Verdict

| # | Business Question | Coverage | Confidence |
|---|-------------------|----------|------------|
| 1 | Who generates the majority of network traffic? | **PARTIAL** | Medium |
| 2 | Who pays for infrastructure? | **YES** | High |
| 3 | Is Europe underinvesting? | **PARTIAL** | Medium |
| 4 | Is infrastructure sovereignty at risk? | **PARTIAL** | Medium |
| 5 | Which countries face the highest exposure? | **PARTIAL** | Medium |

### Bottom Line

**Ninguna pregunta puede responderse con datos públicos al 100% de granularidad.** Sin embargo, las 5 pueden responderse parcialmente combinando OBSERVED + ESTIMATED + POLICY MODEL. El dashboard será una herramienta direccional válida para policy makers, no un informe de auditoría.

---

## Question 1: Who generates the majority of network traffic?

### KPI Asociado
- **Porcentaje Trafico Streaming** (CONSTANT — Sandvine regional)
- **Total Trafico** (OBSERVED — Eurostat ISOC_TF)

### Variables Requeridas

| Variable | Governance Layer | Status |
|----------|-----------------|--------|
| Volumen_Trafico_TB | OBSERVED | DES CARGADO — Eurostat ISOC_TF |
| Trafico_Streaming_Pct | CONSTANT | Pendiente de extraer de Sandvine GIPR |
| Trafico_Web_Pct | CONSTANT | Pendiente de extraer de Sandvine GIPR |
| Trafico_P2P_Pct | CONSTANT | Pendiente de extraer de Sandvine GIPR |
| Origen_Plataforma | — | **UNSUPPORTED** — No existe fuente pública |

### Dataset Candidato

| Fuente | Dato | Estado |
|--------|------|--------|
| Eurostat ISOC_TF | Tráfico fijo (EB/año) por país | Descargado |
| Sandvine GIPR 2024/2025 | % tráfico por categoría de app (global/regional) | Pendiente de extracción |
| BEREC Benchmark Reports | Tráfico intra-EU por operador | No descargado |

### Cobertura Geográfica

- ISOC_TF: **29 países** (faltan ~10 EU27: FR, NL, SE, LT, EE, LU, MT, NO, etc.)
- Sandvine: **Global / EMEA regional** — SIN granularidad por país
- BEREC: **EU27** — descarga pendiente

### Cobertura Temporal
- ISOC_TF: 2010–2024 (anual)
- Sandvine: 2023–2025 (anual)
- BEREC: 2019–2025

### Nivel de Confianza
**Medium** — podemos mostrar tráfico fijo real por país, pero el reparto por plataforma es regional estimado, no medido.

### Governance Layer
OBSERVED (tráfico) + CONSTANT (reparto regional)

### Limitaciones Conocidas
1. ISOC_TF solo cubre **banda ancha fija** — no incluye tráfico móvil (creciente)
2. Faltan **10 países EU27** en ISOC_TF
3. El reparto por plataforma (streaming vs web vs P2P) es **regional estimado**, no país-específico
4. **Origen_Plataforma** (qué plataforma genera cuánto) es **imposible** con datos públicos

### ¿Puede Responderse la Pregunta?
**PARTIAL** — Podemos mostrar:
- Cuánto tráfico fijo genera cada país (OBSERVED)
- Qué % aproximado es streaming vs web (CONSTANT regional)
- **No podemos** atribuir tráfico a plataformas específicas por país

---

## Question 2: Who pays for infrastructure?

### KPI Asociado
- **Total CAPEX** (OBSERVED)
- **Total Ingresos** (OBSERVED)
- **CAPEX por TB** (ESTIMATED)

### Variables Requeridas

| Variable | Governance Layer | Status |
|----------|-----------------|--------|
| CAPEX_Millones_EUR | OBSERVED | Fuente identificada: OECD Telecom DB |
| OPEX_Millones_EUR | OBSERVED | Fuente identificada: OECD Telecom DB |
| Ingresos_Millones_EUR | OBSERVED | Fuente identificada: OECD Telecom DB |

### Dataset Candidato

| Fuente | Dato | Estado |
|--------|------|--------|
| OECD Telecom DB | CAPEX, ingresos, inversión por país | No descargado — requiere API key o descarga manual |
| Operator Reports (L2) | CAPEX desglosado por operador | PDF públicos — no estructurados |

### Cobertura Geográfica
- OECD Telecom DB: **Países OECD** (~22 EU27 + UK, CH, NO, TR)
- Operator Reports: Operadores individuales (Telefonica: España, Alemania, UK, Brasil)

### Cobertura Temporal
- OECD: 2010–2024 (anual)
- Operator Reports: 2019–2024 (anual)

### Nivel de Confianza
**High** — OECD publica datos de inversión telecom estandarizados por país. Es la fuente más fiable para CAPEX agregado.

### Governance Layer
OBSERVED

### Limitaciones Conocidas
1. OECD cubre ~22 EU27 (faltan algunos países pequeños)
2. Datos agregados por país — no hay desglose por operador individual
3. Moneda: puede requerir conversión a EUR
4. Operator reports (L2) no son estructurados — solo validación cualitativa

### ¿Puede Responderse la Pregunta?
**YES** — Los operadores pagan la infraestructura. Podemos mostrar:
- CAPEX total por país y año (OBSERVED)
- Ingresos totales por país y año (OBSERVED)
- Ratios de eficiencia (CAPEX por TB)
- **Limitación:** No podemos desglosar por operador individual

---

## Question 3: Is Europe underinvesting?

### KPI Asociado
- **Deficit de Inversion** (ESTIMATED)

### Variables Requeridas

| Variable | Governance Layer | Status |
|----------|-----------------|--------|
| CAPEX_Millones_EUR | OBSERVED | OECD Telecom DB |
| Inversion_Necesaria_Millones_EUR | ESTIMATED | Debe derivarse (CAPEX × 1.15) |

### Dataset Candidato

| Fuente | Dato | Estado |
|--------|------|--------|
| OECD Telecom DB | CAPEX real | No descargado |
| ETNO 2024 Report | Gap estimado: €174B needed vs €148B actual → 15% | Público |
| EC Digital Decade | Targets de inversión 2030 | Documento público |

### Cobertura Geográfica
- CAPEX real: Países OECD (~22 EU27)
- Gap estimado: **UE agregado** (ETNO no publica gap por país)

### Cobertura Temporal
- CAPEX: 2010–2024
- Gap: Estimación puntual 2024

### Nivel de Confianza
**Medium** — El déficit se calcula con un supuesto (15% uplift) basado en ETNO. Es una estimación razonable pero no un dato observado.

### Governance Layer
ESTIMATED

### Limitaciones Conocidas
1. **Inversion_Necesaria no existe como variable observada** — es una construcción analítica
2. El gap del 15% es un **promedio europeo** — puede variar significativamente por país
3. ETNO representa operadores europeos — puede tener sesgo de sobreestimación
4. No hay datos de "inversión requerida" desglosados por país en fuente pública

### ¿Puede Responderse la Pregunta?
**PARTIAL** — Podemos mostrar:
- CAPEX real por país (OBSERVED) → tendencia decreciente o estancada
- Déficit estimado con supuesto documentado (ESTIMATED)
- **No podemos** afirmar con precisión cuánto falta invertir en cada país
- El dashboard debe etiquetar esta métrica como **"Estimated Investment Gap"**

---

## Question 4: Is infrastructure sovereignty at risk?

### KPI Asociado
- **Riesgo_Proveedores_Chinos** (POLICY MODEL v1)
- **Score_Riesgo_Geopolitico** (POLICY MODEL v1)
- **Cuota_Mercado_Pct** (OBSERVED)

### Variables Requeridas

| Variable | Governance Layer | Status |
|----------|-----------------|--------|
| Cuota_Mercado_Pct | OBSERVED | BEREC / EC 5G Observatory |
| Riesgo_Proveedores_Chinos | POLICY MODEL | Codificación manual desde ENISA |
| Presencia_Paises | POLICY MODEL | Codificación manual desde ENISA |

### Dataset Candidato

| Fuente | Dato | Estado |
|--------|------|--------|
| ENISA 5G Risk Assessments | Identificación de proveedores de alto riesgo | Público — PDF |
| EC 5G Observatory | Despliegue 5G por país, proveedores | Público — web |
| BEREC Reports | Cuotas de mercado por operador | No descargado |
| Euronews / Strand Consult | País ha restringido Huawei/ZTE? | Artículos públicos |

### Cobertura Geográfica
- ENISA: EU27
- EC 5G Observatory: EU27 + UK
- BEREC: EU27

### Cobertura Temporal
- ENISA 5G Toolbox: 2020–2025
- EC 5G Observatory: 2020–2025
- Restricciones a Huawei/ZTE: 11 países (2024) → 21 con reglas adoptadas

### Nivel de Confianza
**Medium** — Las fuentes son autoritativas (ENISA, EC) pero el proceso de codificación requiere interpretación.

### Governance Layer
POLICY MODEL + OBSERVED (Cuota_Mercado_Pct)

### Limitaciones Conocidas
1. ENISA reports son **cualitativos** — no hay "score de riesgo" numérico descargable
2. La codificación manual introduce **subjetividad documentada**
3. Las cuotas de mercado exactas de Huawei/ZTE por país no son públicas con precisión
4. El panorama regulatorio cambia rápido (EU Cybersecurity Act revision Jan 2026)

### ¿Puede Responderse la Pregunta?
**PARTIAL** — Podemos mostrar:
- Qué países han restringido a Huawei/ZTE (basado en EC/ENISA)
- Score compuesto de riesgo por país (POLICY MODEL v1)
- **No podemos** proporcionar cuota de mercado exacta de proveedores chinos por país

---

## Question 5: Which countries face the highest geopolitical or regulatory risk?

### KPI Asociado
- **Score_Riesgo_Geopolitico** (POLICY MODEL v1)
- **Estado_Regulacion** (POLICY MODEL v1)

### Variables Requeridas

| Variable | Governance Layer | Status |
|----------|-----------------|--------|
| Score_Riesgo_Geopolitico | POLICY MODEL | v1 — compuesto ponderado |
| Estado_Regulacion | POLICY MODEL | Categorización (3 niveles) |
| Riesgo_Proveedores_Chinos | POLICY MODEL | ENISA qualitative → score |

### Dataset Candidato

| Fuente | Dato | Estado |
|--------|------|--------|
| ENISA | Riesgo 5G por proveedor | Público — PDF |
| EC Digital Decade DESI | Estado regulatorio por país | Público — CSV/API |
| EC Fair Share Debate | Posición regulatoria por país | Documentos públicos |

### Cobertura Geográfica
- ENISA: EU27
- EC DESI: EU27
- Fair Share: UE en debate — pocos países con posición definida

### Cobertura Temporal
- ENISA: 2020–2025
- DESI: 2021–2025
- Fair Share: 2022–2025

### Nivel de Confianza
**Medium** — El score es un modelo interpretativo con pesos documentados y reproducible.

### Governance Layer
POLICY MODEL v1

### Limitaciones Conocidas
1. **Score_Riesgo_Geopolitico** es un **modelo**, no un dato observado
2. Los pesos (40% vendor, 30% restricción, 20% toolbox, 10% regulatorio) son **juicio experto**
3. Estado_Regulacion es una simplificación (3 categorías) de una realidad regulatoria compleja
4. Fair Share debate está en evolución — la categorización puede quedar obsoleta

### ¿Puede Responderse la Pregunta?
**PARTIAL** — Podemos mostrar:
- Ranking de países por riesgo geopolítico (POLICY MODEL v1)
- Mapa de calor regulatorio (Estado_Regulacion)
- **No podemos** afirmar que el score refleje la realidad con precisión — debe presentarse como "Modelo de Riesgo v1"

---

## Summary Matrix

| # | Pregunta | KPI Principal | Governance | Confianza | Cobertura |
|---|----------|---------------|------------|-----------|-----------|
| 1 | ¿Quién genera el tráfico? | % Streaming + Total Trafico | OBSERVED + CONSTANT | Medium | **PARTIAL** |
| 2 | ¿Quién paga infraestructura? | Total CAPEX / Total Ingresos | OBSERVED | High | **YES** |
| 3 | ¿Hay déficit de inversión? | Deficit de Inversion | ESTIMATED | Medium | **PARTIAL** |
| 4 | ¿Riesgo de soberanía? | Riesgo_Proveedores_Chinos | POLICY MODEL | Medium | **PARTIAL** |
| 5 | ¿Países con más riesgo? | Score_Riesgo_Geopolitico | POLICY MODEL | Medium | **PARTIAL** |

---

## Conclusión y Recomendación

### Qué podemos responder completamente (YES)
- **Q2: ¿Quién paga?** — Sí, con OECD Telecom DB. Es la pregunta más sólida del proyecto.

### Qué podemos responder parcialmente (PARTIAL)
- **Q1: ¿Quién genera tráfico?** — Podemos mostrar tráfico fijo real y % streaming regional, pero no atribución por plataforma
- **Q3: ¿Hay déficit?** — Podemos estimarlo con supuestos documentados, pero no medirlo
- **Q4: ¿Riesgo de soberanía?** — Podemos codificar fuentes cualitativas en scores reproducibles
- **Q5: ¿Países con más riesgo?** — Podemos construir un modelo compuesto con pesos explícitos

### Qué NO podemos responder (NO)
- **Ninguna pregunta es completamente imposible** — todas tienen al menos una aproximación viable
- **El mayor gap** es la atribución de tráfico por plataforma a nivel país (Q1)

### Recomendación Estratégica

El dashboard es viable como **herramienta direccional para policy makers**, no como informe de auditoría. La clave del valor no está en la precisión absoluta de cada métrica, sino en:

1. **Transparencia:** Cada KPI muestra su governance layer y nivel de confianza
2. **Direccionalidad:** Las tendencias (tráfico creciente, CAPEX estancado, riesgo creciente) son claras aunque las cifras exactas sean estimadas
3. **Narrativa:** El storytelling ejecutivo se basa en el patrón general, no en cifras aisladas

**Próximo paso:** Completar descarga de datos restantes (OECD Telecom DB, BEREC, ENISA reports) para empezar el EDA con datasets reales y documentar perfiles.

---

## Appendix: Data Gaps Impact Assessment

| Gap | Impacto en Dashboard | Mitigación |
|-----|---------------------|------------|
| Faltan 10 EU27 en ISOC_TF | Mapa de tráfico incompleto | Nota de gobernanza: "Datos disponibles para 29 países" |
| Sin móvil en ISOC_TF | Tráfico total subestimado | Estimación complementaria con BEREC |
| Sin atribución por plataforma | No se puede responder "quién" exactamente | CONSTANT regional con disclaimer |
| Inversion_Necesaria no existe | Déficit es estimado, no medido | Labelled "Estimated" con metodología visible |
| Scores cualitativos | Subjetividad en POLICY MODEL | Pesos documentados, versión v1 |
