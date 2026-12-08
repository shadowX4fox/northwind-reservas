# Análisis de Puntos Calientes de Costo — Reservas de Salas Northwind - Autoservicio de reservas de salas de reunión v1.11.1

**Fecha de análisis**: 2026-12-08  
**Fuente de arquitectura**: `ARCHITECTURE.md` v1.11.1 (Status: Released)  
**Analista**: Architecture Analysis Skill

---

## 1. Resumen Ejecutivo <!-- SECTION: Executive Summary -->

La documentación no contiene ninguna cifra de costo mensual Q1 ni Q2. `docs/09-operational-considerations.md § 11.5` declara el costo operativo mensual como Not documented. La tabla de Pareto queda vacía y no hay hotspot P ni concentración V calculable.

Las únicas cifras son el presupuesto de desarrollo de USD 95.000 (desarrollo USD 85.000, contingencia USD 10.000), un gasto único que no se normaliza a USD/mes, y el costo fijo cualitativo de 2 réplicas permanentes del `Servicio de Reservas`.

Prioridad principal: documentar el costo mensual de la plataforma de Plataforma Northwind (Kubernetes, CDN, PostgreSQL gestionado, colector OpenTelemetry) para poder ejecutar el Pareto. Normalización aplicada: /año ÷ 12, /hora × 730, rango por punto medio; ningún dato la activó.

---

## 2. Hallazgos <!-- SECTION: Findings -->

### 2.1 Tabla de Pareto de Costo <!-- SECTION: Pareto Cost Table -->

_Sin hallazgos en esta corrida._

### 2.2 Menciones Cualitativas de Costo <!-- SECTION: Qualitative Cost Mentions -->

| # | Component | Cost Mention | Source | Recommended Action |
|---|---|---|---|---|
| Q-01 | `Servicio de Reservas` | Costo fijo: 2 réplicas permanentes en zonas distintas, sin importe ni utilización documentados | docs/09-operational-considerations.md § 11.5; docs/06-technology-stack.md § 8.4 (ADR-005) | Documentar el costo por réplica y la utilización de CPU del HPA antes de evaluar sobredimensionamiento |
| Q-02 | `Reservas de Salas Northwind` | Costo operativo mensual del sistema: Not documented; sin cifra que permita clasificarlo en el Pareto | docs/09-operational-considerations.md § 11.5 | Registrar el costo mensual del sistema en `docs/09-operational-considerations.md § 11.5` |
| Q-03 | `Reservas de Salas Northwind` | Presupuesto de desarrollo USD 95.000 (USD 85.000 desarrollo, USD 10.000 contingencia), aprobado el 2026-10-01; gasto único, no mensual | docs/09-operational-considerations.md § 11.5 (PO Spec §7) | Mantener fuera del Pareto mensual; añadir el costo operativo recurrente aparte |

### 2.3 Concentración por Proveedor <!-- SECTION: Vendor Concentration Summary -->

| # | Vendor / Provider | Monthly Cost | % of Total |
|---|---|---|---|
| 1 | Total documented | USD 0 (Not documented: sin costo mensual Q1/Q2) | 100 % |

## 3. Cinco Recomendaciones de Ajuste de Capacidad <!-- SECTION: Recommendations -->

**1. Documentar el costo operativo mensual (Q-02)**
Registrar en `docs/09-operational-considerations.md § 11.5` el costo mensual en USD de Kubernetes, CDN, PostgreSQL 16 gestionado y colector OpenTelemetry de Plataforma Northwind, o su cargo interno. Sin esto el Pareto y el umbral V de 60 % no se calculan.
_Fuente: docs/09-operational-considerations.md § 11.5_

**2. Medir la utilización de las 2 réplicas del Servicio de Reservas (Q-01)**
Documentar CPU media y objetivo del HPA en `docs/08-scalability-and-performance.md`. El mínimo de 2 réplicas es una decisión de disponibilidad (ADR-005); reducirlo aumentaría el riesgo SPOF ya registrado (C3), por lo que solo se reevalúa con utilización bajo 40 %.
_Fuente: docs/06-technology-stack.md § 8.4; adr/ADR-005_

**3. Separar el gasto único del recurrente (Q-03)**
Mantener el presupuesto de USD 95.000 como línea de desarrollo y abrir una línea de costo operativo mensual con dueño y fecha de revisión.
_Fuente: docs/09-operational-considerations.md § 11.5_

---

## 4. Veredicto <!-- SECTION: Summary Verdict -->

La arquitectura usa componentes de código abierto sobre una plataforma compartida y una sola decisión de costo fijo, las 2 réplicas del `Servicio de Reservas`. El riesgo dominante es la ausencia de cualquier cifra operativa mensual, que impide el Pareto, la concentración por proveedor y la detección de sobredimensionamiento. El conjunto mínimo de remediación es documentar el costo mensual de plataforma y la utilización de las réplicas.

---

## 5. Brechas de Documentación <!-- SECTION: Documentation Gaps -->

- [ ] `[NOT DOCUMENTED]` Costo operativo mensual del sistema — Importe USD/mes de Kubernetes, CDN, PostgreSQL gestionado y OpenTelemetry (docs/09-operational-considerations.md § 11.5)
- [ ] `[NOT DOCUMENTED]` `Servicio de Reservas` — Costo por réplica, CPU media y límites del HPA (docs/08-scalability-and-performance.md y docs/components/reservas-de-salas-northwind/02-servicio-de-reservas.md)
- [ ] `[NOT DOCUMENTED]` `Servidor de Identidad Northwind` (Keycloak 25) — Costo o cargo por uso del sistema externo (docs/05-integration-points.md)
- [ ] `[NOT DOCUMENTED]` Herramienta de CI/CD — Herramienta y costo de suscripción (docs/06-technology-stack.md § 8.7)

---

**Fuentes citadas**: `ARCHITECTURE.md`, `docs/09-operational-considerations.md`, `docs/06-technology-stack.md`, `docs/05-integration-points.md`
