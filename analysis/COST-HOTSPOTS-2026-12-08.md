# Análisis de Puntos Calientes de Costo — Reservas de Salas Northwind - Autoservicio de reservas de salas de reunión v1.11.1

**Fecha de análisis**: 2026-12-08  
**Fuente de arquitectura**: `ARCHITECTURE.md` v1.11.1 (Status: Released)  
**Analista**: Architecture Analysis Skill

---

## 1. Resumen Ejecutivo <!-- SECTION: Executive Summary -->

La documentación no registra ningún costo mensual Q1 o Q2: `docs/09-operational-considerations.md § 11.5` declara el costo operativo mensual como Not documented y `docs/06-technology-stack.md` no cita precios. El Pareto queda vacío y el total documentado es USD 0/mes.

Hay dos menciones Q3: las 2 réplicas permanentes del `Servicio de Reservas` (costo fijo, ADR-005) y el presupuesto de desarrollo de USD 95.000, un gasto único y no mensual. No hay candidatos a sobredimensionamiento: falta la utilización documentada.

Prioridad: documentar el costo mensual de Plataforma Northwind (Kubernetes, PostgreSQL gestionado, CDN, colector) antes de cualquier ajuste de capacidad. Supuestos de normalización: USD/mes, rangos a punto medio, componentes de código abierto a USD 0.

---

## 2. Hallazgos <!-- SECTION: Findings -->

### 2.1 Tabla de Pareto de Costo <!-- SECTION: Pareto Cost Table -->

_Sin hallazgos en esta corrida._

### 2.2 Menciones Cualitativas de Costo <!-- SECTION: Qualitative Cost Mentions -->

| # | Component | Cost Mention | Source | Recommended Action |
|---|---|---|---|---|
| Q-01 | Servicio de Reservas | Costo fijo: dos réplicas permanentes en zonas distintas, sin cifra en USD | docs/09-operational-considerations.md § 11.5; adr/ADR-005 | Documentar el costo mensual de las 2 réplicas y la utilización de CPU del HPA para justificar el mínimo |
| Q-02 | Reservas de Salas Northwind | Presupuesto de desarrollo USD 95.000 (85.000 + 10.000 de contingencia), único y no mensual | docs/09-operational-considerations.md § 11.5 | Registrar aparte el costo operativo mensual, hoy Not documented, para poder construir el Pareto |

### 2.3 Concentración por Proveedor <!-- SECTION: Vendor Concentration Summary -->

| # | Vendor / Provider | Monthly Cost | % of Total |
|---|---|---|---|
| 1 | Plataforma Northwind (Kubernetes, PostgreSQL gestionado, CDN, colector) | Not documented | Not documented |
| 2 | Total documented | USD 0 | 100 % |

## 3. Cinco Recomendaciones de Ajuste de Capacidad <!-- SECTION: Recommendations -->

**1. Documentar el costo mensual de la plataforma (Q-01)**
Registrar en la sección 11.5 el costo mensual de Kubernetes, PostgreSQL 16 gestionado, CDN y colector OpenTelemetry, en USD/mes. Sin esas cifras no se puede construir el Pareto ni detectar concentración en Plataforma Northwind. Riesgo reducido: decisiones de capacidad a ciegas.
_Fuente: docs/09-operational-considerations.md § 11.5_

**2. Medir la utilización de las 2 réplicas (Q-01)**
Documentar CPU media y umbral del HPA del `Servicio de Reservas` en `docs/08-scalability-and-performance.md`. Si la utilización queda bajo 40 %, el mínimo de 2 réplicas pasa a ser candidato; hoy lo exige la disponibilidad (ADR-005), así que el ahorro tendría un costo de resiliencia.
_Fuente: adr/ADR-005; docs/09-operational-considerations.md § 11.5_

**3. Separar gasto único de costo recurrente (Q-02)**
Mantener el presupuesto de USD 95.000 como gasto de desarrollo y abrir un campo de costo operativo mensual con un presupuesto aprobado, para vigilar desviaciones tras el lanzamiento.
_Fuente: docs/09-operational-considerations.md § 11.5_

---

## 4. Veredicto <!-- SECTION: Summary Verdict -->

El análisis no puede clasificar puntos calientes: ningún componente tiene costo mensual documentado. Lo único cuantificado es el presupuesto de desarrollo de USD 95.000, y el costo fijo de 2 réplicas carece de cifra. El conjunto mínimo de remediación es documentar el costo mensual de Plataforma Northwind y la utilización del HPA.

---

## 5. Brechas de Documentación <!-- SECTION: Documentation Gaps -->

- [ ] `[NOT DOCUMENTED]` Costo operativo mensual — Cifra en USD/mes de la operación (docs/09-operational-considerations.md § 11.5)
- [ ] `[NOT DOCUMENTED]` Servicio de Reservas — Costo de las 2 réplicas, utilización y valor máximo del HPA (docs/components/reservas-de-salas-northwind/02-servicio-de-reservas.md; docs/08-scalability-and-performance.md)
- [ ] `[NOT DOCUMENTED]` Base de Datos de Reservas — Costo del PostgreSQL 16 gestionado y de los respaldos de 30 días (docs/06-technology-stack.md § 8.3)
- [ ] `[NOT DOCUMENTED]` CDN, Kubernetes y colector de Plataforma Northwind — Costo o tarifa de cada servicio (docs/06-technology-stack.md § 8.4, 8.5)
- [ ] `[NOT DOCUMENTED]` Servidor de Identidad Northwind — Costo de Keycloak 25 (alojamiento y operación) (docs/06-technology-stack.md § 8.6)

---

**Fuentes citadas**: `ARCHITECTURE.md`, `docs/09-operational-considerations.md`, `docs/06-technology-stack.md`, `docs/05-integration-points.md`
