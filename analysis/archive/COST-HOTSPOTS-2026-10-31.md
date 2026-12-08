# Análisis de Puntos Calientes de Costo — Reservas de Salas Northwind - Autoservicio de reservas de salas de reunión v1.10.4

**Fecha de análisis**: 2026-10-31  
**Fuente de arquitectura**: `ARCHITECTURE.md` v1.10.4 (Status: Released)  
**Analista**: Architecture Analysis Skill

---

## 1. Resumen Ejecutivo <!-- SECTION: Executive Summary -->

La documentación no contiene ninguna cifra mensual Q1 ni Q2. El único valor monetario es el presupuesto de desarrollo de USD 95.000 (desarrollo USD 85.000, contingencia USD 10.000), un costo único que no se normaliza a USD/mes (`docs/09-operational-considerations.md` § 11.5). El costo operativo mensual figura como `Not documented`.

Sin base de costos, el ranking de Pareto queda vacío y no se puede evaluar la concentración por proveedor (V). Se registran 2 menciones cualitativas (Q3) y ningún candidato O, porque la utilización de las 2 réplicas del `Servicio de Reservas` no está documentada.

Supuestos de normalización: /hora × 730, /día × 30, /año ÷ 12, rango por punto medio. Ninguna cifra documentada requirió normalización. Prioridad de remediación: documentar el costo mensual de Kubernetes, CDN y PostgreSQL gestionado de Plataforma Northwind.

---

## 2. Hallazgos <!-- SECTION: Findings -->

### 2.1 Tabla de Pareto de Costo <!-- SECTION: Pareto Cost Table -->

_Sin hallazgos en esta corrida._

### 2.2 Menciones Cualitativas de Costo <!-- SECTION: Qualitative Cost Mentions -->

| # | Component | Cost Mention | Source | Recommended Action |
|---|---|---|---|---|
| Q-01 | Servicio de Reservas | Costo fijo: dos réplicas permanentes, sin cifra en USD | docs/09-operational-considerations.md § 11.5; ADR-005 | Documentar el costo mensual por réplica y la utilización de CPU del HPA para evaluar el dimensionamiento |
| Q-02 | Reservas de Salas Northwind | Presupuesto de desarrollo USD 95.000 (desarrollo USD 85.000, contingencia USD 10.000), costo único aprobado el 2026-10-01; no es costo mensual | docs/09-operational-considerations.md § 11.5 | Registrar el costo operativo mensual por separado del presupuesto de desarrollo |

### 2.3 Concentración por Proveedor <!-- SECTION: Vendor Concentration Summary -->

| # | Vendor / Provider | Monthly Cost | % of Total |
|---|---|---|---|
| 1 | Total documented | Not documented | 100 % |

## 3. Cinco Recomendaciones de Ajuste de Capacidad <!-- SECTION: Recommendations -->

**1. Documentar costo y utilización de las réplicas del Servicio de Reservas (Q-01)**
Registrar el costo mensual de las 2 réplicas mínimas del HPA (ADR-005) y la utilización promedio de CPU. Con utilización menor a 40 % se evalúa como candidato O; hasta entonces el mínimo de 2 se mantiene por la disponibilidad de 99,5 %.
_Fuente: docs/09-operational-considerations.md § 11.5; docs/06-technology-stack.md § 8.4_

**2. Declarar el costo operativo mensual (Q-02)**
Completar `Costo operativo mensual` en la sección 11.5 con cifras Q1 de Kubernetes, CDN, PostgreSQL 16 gestionado y colector OpenTelemetry. Sin ellas el Pareto y el indicador V de concentración no se calculan.
_Fuente: docs/09-operational-considerations.md § 11.5_

---

## 4. Veredicto <!-- SECTION: Summary Verdict -->

La arquitectura documenta el costo fijo de 2 réplicas y un presupuesto de desarrollo de USD 95.000, pero ningún costo operativo mensual. El riesgo dominante es la ceguera de costos: no hay Pareto, concentración por proveedor ni sobredimensionamiento evaluables. El conjunto mínimo de remediación es registrar los costos mensuales de la plataforma de Plataforma Northwind y la utilización del HPA.

---

## 5. Brechas de Documentación <!-- SECTION: Documentation Gaps -->

- [ ] `[NOT DOCUMENTED]` Costo operativo mensual — Cifra en USD/mes de la operación completa (docs/09-operational-considerations.md § 11.5)
- [ ] `[NOT DOCUMENTED]` Kubernetes de Plataforma Northwind, CDN de Plataforma Northwind, PostgreSQL 16 gestionado — Costo o nivel de servicio de cada servicio de plataforma (docs/06-technology-stack.md § 8.4 y § 8.3)
- [ ] `[NOT DOCUMENTED]` Proveedor de Identidad Northwind (Keycloak 25) — Costo de licencia o de operación (docs/05-integration-points.md)
- [ ] `[NOT DOCUMENTED]` Servicio de Reservas — Utilización promedio de las 2 réplicas y valores del HPA (docs/08-scalability-and-performance.md; docs/components/reservas-de-salas-northwind/02-servicio-de-reservas.md)
- [ ] `[NOT DOCUMENTED]` Herramienta de CI/CD — Herramienta y costo (docs/06-technology-stack.md § 8.7)

---

**Fuentes citadas**: `ARCHITECTURE.md`, `docs/09-operational-considerations.md`, `docs/06-technology-stack.md`, `docs/05-integration-points.md`
