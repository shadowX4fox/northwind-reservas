# Análisis de Puntos Calientes de Costo — Reservas de Salas Northwind - Autoservicio de reservas de salas de reunión v1.11.1

**Fecha de análisis**: 2026-12-08  
**Fuente de arquitectura**: `ARCHITECTURE.md` v1.11.1 (Status: Released)  
**Analista**: Architecture Analysis Skill

---

## 1. Resumen Ejecutivo <!-- SECTION: Executive Summary -->

La documentación no contiene ninguna cifra Q1 ni Q2 de costo mensual. `docs/09-operational-considerations.md § 11.5` declara el costo operativo mensual como `Not documented`; sin cifras no hay ranking de Pareto ni concentración por proveedor calculable.

La única cifra es el presupuesto de desarrollo: USD 95.000 (desarrollo USD 85.000, contingencia USD 10.000), aprobado el 2026-10-01. Es un gasto único, no mensual, y queda fuera del Pareto.

El único costo fijo nombrado es el de dos réplicas permanentes del `Servicio de Reservas` (`ADR-005`), sin precio ni utilización. Es el candidato más probable a mayor partida, pero no se puede cuantificar. Normalización: USD/mes; /hora × 730, /día × 30, /año ÷ 12, rangos por punto medio; sin cifras que normalizar.

---

## 2. Hallazgos <!-- SECTION: Findings -->

### 2.1 Tabla de Pareto de Costo <!-- SECTION: Pareto Cost Table -->

| # | Component / Service | Monthly Cost | Data Quality | Vendor | Cumulative % | Category |
|---|---|---|---|---|---|---|
| P-01 | Servicio de Reservas (2 réplicas permanentes, ADR-005) | Not documented | Q4 | Not documented | Not documented | P |

### 2.2 Menciones Cualitativas de Costo <!-- SECTION: Qualitative Cost Mentions -->

| # | Component | Cost Mention | Source | Recommended Action |
|---|---|---|---|---|
| Q-01 | Servicio de Reservas | Costo fijo: dos réplicas permanentes, sin precio documentado | docs/09-operational-considerations.md § 11.5; ADR-005 | Documentar el costo mensual de las réplicas y la utilización de CPU para validar el mínimo de 2 con HPA |

### 2.3 Concentración por Proveedor <!-- SECTION: Vendor Concentration Summary -->

| # | Vendor / Provider | Monthly Cost | % of Total |
|---|---|---|---|
| 1 | Plataforma Northwind (Kubernetes, CDN, PostgreSQL gestionado, colector) | Not documented | Not documented |
| 2 | Total documented | USD 0 (sin cifras mensuales) | 100 % |

## 3. Cinco Recomendaciones de Ajuste de Capacidad <!-- SECTION: Recommendations -->

**1. Documentar el costo mensual del Servicio de Reservas (P-01)**
Registrar en la sección 11.5 el costo mensual de las 2 réplicas permanentes en el clúster de Plataforma Northwind, como cifra Q1 en USD/mes. Reduce el riesgo de que la mayor partida quede sin medir.
_Fuente: docs/09-operational-considerations.md § 11.5_

**2. Medir la utilización antes de fijar réplicas mínimas (Q-01)**
Documentar la utilización media de CPU del Servicio de Reservas y los parámetros del HPA. Si queda bajo 40 % con mínimo 2, evaluar el mínimo frente al objetivo de 99,5 %; el mínimo de 2 en zonas distintas es requisito de ADR-005.
_Fuente: docs/06-technology-stack.md § 8.4; adr/ADR-005_

**3. Obtener la tarifa de Plataforma Northwind (P-01)**
Solicitar a Plataforma Northwind la tarifa de Kubernetes, CDN y PostgreSQL gestionado, o un showback mensual, para calcular la concentración de proveedor (umbral 60 %).
_Fuente: docs/06-technology-stack.md § 8.3, § 8.4_

**4. Costo de respaldos y retención (Q-01)**
Cuantificar el almacenamiento de respaldos de 30 días y PITR de 7 días, que conservan datos hasta 30 días tras la purga de 24 meses (ADR-106).
_Fuente: docs/09-operational-considerations.md § 11.3; adr/ADR-106_

**5. Separar costo de desarrollo y de operación (P-01)**
Mantener el presupuesto de USD 95.000 como gasto único y abrir una línea de costo operativo mensual con cifra Q1 para que cost-hotspots pueda ejecutar el Pareto.
_Fuente: docs/09-operational-considerations.md § 11.5_

---

## 4. Veredicto <!-- SECTION: Summary Verdict -->

La arquitectura no permite análisis de costo: no documenta ninguna cifra mensual, solo un presupuesto único de desarrollo de USD 95.000. El tema dominante es la ausencia de datos; el único costo fijo identificado son las 2 réplicas del Servicio de Reservas. El mínimo necesario es documentar el costo mensual por componente y la utilización de CPU.

---

## 5. Brechas de Documentación <!-- SECTION: Documentation Gaps -->

- [ ] `[NOT DOCUMENTED]` Costo operativo mensual — Cifra en USD/mes de la operación (docs/09-operational-considerations.md § 11.5)
- [ ] `[NOT DOCUMENTED]` Servicio de Reservas — Costo de las 2 réplicas, instancia, utilización y parámetros del HPA (docs/components/reservas-de-salas-northwind/02-servicio-de-reservas.md; docs/08-scalability-and-performance.md)
- [ ] `[NOT DOCUMENTED]` Base de Datos de Reservas — Costo del PostgreSQL gestionado y de los respaldos (docs/06-technology-stack.md § 8.3)
- [ ] `[NOT DOCUMENTED]` Servidor de Identidad Northwind — Costo o licencia de Keycloak 25 y su hospedaje (docs/components/proveedor-de-identidad-northwind.md)
- [ ] `[NOT DOCUMENTED]` Plataforma Northwind (Kubernetes, CDN, colector) — Tarifa o showback mensual (docs/06-technology-stack.md § 8.4)
- [ ] `[NOT DOCUMENTED]` Herramienta de CI/CD — Herramienta y costo de suscripción (docs/06-technology-stack.md § 8.7)

---

**Fuentes citadas**: `ARCHITECTURE.md`, `docs/09-operational-considerations.md`, `docs/06-technology-stack.md`, `docs/05-integration-points.md`
