# Análisis de Presupuesto de Latencia — Reservas de Salas Northwind - Autoservicio de reservas de salas de reunión v1.10.4

**Fecha de análisis**: 2026-10-31  
**Fuente de arquitectura**: `ARCHITECTURE.md` v1.10.4 (Status: Released)  
**Analista**: Architecture Analysis Skill

---

## 1. Resumen Ejecutivo <!-- SECTION: Executive Summary -->

La arquitectura documenta tres SLO de extremo a extremo (consulta de disponibilidad ≤ 1 s p95; reserva y cancelación ≤ 2 s p95) pero ningún p95 por salto. Los 3 flujos y sus 8 saltos quedan Untracked; no se puede sumar el p95 de ningún flujo ni clasificar un salto como Over Budget.

Hallazgo principal: `docs/04 § Presupuesto de latencia` declara Not documented para Portal de Reservas → Servicio de Reservas (I-02) y Servicio de Reservas → Base de Datos de Reservas (I-04). No hay p99 en ningún salto, así que no hay puntos calientes de latencia de cola evaluables. OB-01 es un marcador del salto I-04 sin p95: no confirma un exceso.

Prioridad: medir y documentar el p95 por salto de I-02 e I-04, y el p99 de las 4 operaciones de `docs/08 § 10.3`. Supuesto declarado: sin presupuestos por salto, la cuota proporcional sería SLO ÷ número de saltos, pero sin p95 no se aplica.

---

## 2. Hallazgos <!-- SECTION: Findings -->

### 2.1 Desglose de Presupuesto por Flujo <!-- SECTION: Per-Flow Budget Breakdown -->

#### Flow: Consultar disponibilidad — SLO: 1000 ms

SLO ≤ 1 s p95 (docs/08 § 10.3). Fases 2 y 3, síncronas (docs/04). Ningún salto tiene p95 documentado; el total no se puede calcular. Cuota proporcional por defecto (SLO ÷ 4 saltos) = 250 ms, no aplicada sin dato.

Consultar disponibilidad (SLO: 1000ms)
|──────────────────────────────────────────────────| 1000ms

Portal → Servicio [░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░]  Not documented
Servicio → IdP    [░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░]  Not documented
Caché Caffeine    [░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░]  Not documented
Base de Datos     [░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░]  Not documented
─────────────────────────────────────────────────
TOTAL                                                      Not documented

| Hop # | Component | Role | p95 (ms) | % of SLO | Status |
|---|---|---|---|---|---|
| 1 | Portal de Reservas → Servicio de Reservas (I-02) | gateway | Not documented | — | Untracked |
| 2 | Servicio de Reservas → Proveedor de Identidad Northwind (I-03, JWKS; fuera del camino crítico salvo carga de claves) | external-API | Not documented | — | Untracked |
| 3 | Servicio de Reservas (caché Caffeine, ADR-109) | cache | Not documented | — | Untracked |
| 4 | Servicio de Reservas → Base de Datos de Reservas (I-04, sin entrada vigente) | database | Not documented | — | Untracked |
| TOTAL | — | — | Not documented | — | Not documented |

#### Flow: Reservar una sala — SLO: 2000 ms

SLO ≤ 2 s p95 (docs/08 § 10.3). Fases 2 y 4, síncronas (docs/04); escritura con clave de idempotencia (ADR-103). Ningún salto tiene p95 documentado. Cuota proporcional por defecto (SLO ÷ 3 saltos) ≈ 667 ms, no aplicada sin dato.

Reservar una sala (SLO: 2000ms)
|──────────────────────────────────────────────────| 2000ms

Portal → Servicio [░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░]  Not documented
Servicio → IdP    [░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░]  Not documented
Base de Datos     [░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░]  Not documented
─────────────────────────────────────────────────
TOTAL                                                      Not documented

| Hop # | Component | Role | p95 (ms) | % of SLO | Status |
|---|---|---|---|---|---|
| 1 | Portal de Reservas → Servicio de Reservas (I-02) | gateway | Not documented | — | Untracked |
| 2 | Servicio de Reservas → Proveedor de Identidad Northwind (I-03, JWKS) | external-API | Not documented | — | Untracked |
| 3 | Servicio de Reservas → Base de Datos de Reservas (I-04, restricción de exclusión ADR-102) | database | Not documented | — | Untracked |
| TOTAL | — | — | Not documented | — | Not documented |

#### Flow: Cancelar una reserva — SLO: 2000 ms

SLO ≤ 2 s p95 (docs/08 § 10.3). Fases 2 y 5, síncronas (docs/04); autorización por dueño o rol `recepcion` (ADR-105). Ningún salto tiene p95 documentado. Cuota proporcional por defecto (SLO ÷ 3 saltos) ≈ 667 ms, no aplicada sin dato.

Cancelar una reserva (SLO: 2000ms)
|──────────────────────────────────────────────────| 2000ms

Portal → Servicio [░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░]  Not documented
Servicio → IdP    [░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░]  Not documented
Base de Datos     [░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░]  Not documented
─────────────────────────────────────────────────
TOTAL                                                      Not documented

| Hop # | Component | Role | p95 (ms) | % of SLO | Status |
|---|---|---|---|---|---|
| 1 | Portal de Reservas → Servicio de Reservas (I-02) | gateway | Not documented | — | Untracked |
| 2 | Servicio de Reservas → Proveedor de Identidad Northwind (I-03, JWKS) | external-API | Not documented | — | Untracked |
| 3 | Servicio de Reservas → Base de Datos de Reservas (I-04) | database | Not documented | — | Untracked |
| TOTAL | — | — | Not documented | — | Not documented |

### 2.2 Saltos Fuera de Presupuesto <!-- SECTION: Hops Over Budget -->

| # | Flow | Hop # | Component | p95 (ms) | Proportional Share (ms) | Overage (ms) | Severity |
|---|---|---|---|---|---|---|---|
| OB-01 | Reservar una sala y Cancelar una reserva (SLO 2000 ms) | 3 | Servicio de Reservas → Base de Datos de Reservas (I-04) | Not documented | ≈ 667 (SLO ÷ 3 saltos, supuesto por defecto) | Not documented | LOW (provisional: sin p95 documentado) |

## 3. Top 5 Recomendaciones de Latencia <!-- SECTION: Top 5 Remediation Recommendations -->

**1. Documentar el p95 y el p99 de los saltos I-02 e I-04 (OB-01)**
Medir con las trazas OpenTelemetry (ADR-004) el p95 y el p99 de Portal de Reservas → Servicio de Reservas (I-02) y de Servicio de Reservas → Base de Datos de Reservas (I-04), y registrarlos en `docs/04 § Presupuesto de latencia`. Fijar un presupuesto por salto que sume ≤ 1 s (consulta) y ≤ 2 s (reserva, cancelación). Costo: una campaña de medición; reduce el riesgo de SLO no verificable. OB-01 es un marcador de dato faltante, no un exceso confirmado.
_Fuente: docs/04-data-flow-patterns.md § Presupuesto de latencia; docs/08-scalability-and-performance.md § 10.3_

---

## 4. Veredicto Resumido <!-- SECTION: Summary Verdict -->

El SLO de extremo a extremo está definido para los 3 flujos, pero ningún salto lleva p95 ni p99, por lo que el presupuesto no es verificable: 0 saltos Over Budget y 0 puntos calientes de cola significan ausencia de dato, no cumplimiento. El conjunto mínimo de remediación es documentar el p95 y el p99 de I-02 e I-04 en `docs/04` y `docs/08`.

---

## 5. Brechas de Documentación <!-- SECTION: Documentation Gaps -->

- [ ] `[NOT DOCUMENTED]` Portal de Reservas → Servicio de Reservas (I-02) — p95 del salto en los 3 flujos (docs/04-data-flow-patterns.md § Presupuesto de latencia)
- [ ] `[NOT DOCUMENTED]` Servicio de Reservas → Base de Datos de Reservas (I-04) — p95 de consulta y de escritura (docs/04-data-flow-patterns.md § Presupuesto de latencia; docs/components/reservas-de-salas-northwind/03-base-de-datos-de-reservas.md)
- [ ] `[NOT DOCUMENTED]` Servicio de Reservas → Proveedor de Identidad Northwind (I-03, JWKS) — p95 de la carga de claves JWKS (solo se indica que está fuera del camino crítico) (docs/05-integration-points.md § I-03)
- [ ] `[NOT DOCUMENTED]` Caché Caffeine del Servicio de Reservas — p95 de acierto de caché (docs/components/reservas-de-salas-northwind/02-servicio-de-reservas.md)
- [ ] `[NOT DOCUMENTED]` Fases 1 a 5 del catálogo de fases — Latency budget (p95) por fase (docs/04-data-flow-patterns.md § Fases 1 a 5)
- [ ] `[NOT DOCUMENTED]` Metas de rendimiento — p50 y p99 de las 4 operaciones; sin p99 no se evalúa la cola (docs/08-scalability-and-performance.md § 10.3)
- [ ] `[NOT DOCUMENTED]` Demanda por caso de uso (FLOW-1, FLOW-2, FLOW-3) — rps y factor pico (docs/08-scalability-and-performance.md § 10.2)

---

**Fuentes citadas**: `ARCHITECTURE.md`, `docs/04-data-flow-patterns.md`, `docs/05-integration-points.md`, `docs/08-scalability-and-performance.md`
