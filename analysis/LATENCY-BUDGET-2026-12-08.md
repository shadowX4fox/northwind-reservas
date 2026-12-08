# Análisis de Presupuesto de Latencia — Reservas de Salas Northwind - Autoservicio de reservas de salas de reunión v1.11.1

**Fecha de análisis**: 2026-12-08  
**Fuente de arquitectura**: `ARCHITECTURE.md` v1.11.1 (Status: Released)  
**Analista**: Architecture Analysis Skill

---

## 1. Resumen Ejecutivo <!-- SECTION: Executive Summary -->

Los tres flujos tienen un SLO p95 de extremo a extremo documentado: consulta ≤ 1 s, reserva y cancelación ≤ 2 s (docs/08 § 10.3, PO Spec §8). Ningún salto tiene p95 ni p99 documentado.

Sin valores por salto no se puede sumar ni clasificar ningún salto como Within Budget, Tight u Over Budget: los 10 saltos de los tres flujos quedan Untracked. No hay saltos fuera de presupuesto ni puntos calientes de cola, porque ninguno se puede demostrar con los documentos.

Prioridad: medir y documentar el p95 y p99 de I-02, I-03 e I-04 y repartir el SLO por salto en docs/04 § Presupuesto de latencia. Las alertas de docs/09 § 11.2 (p95 > 1 s y p95 > 2 s) ya existen, pero sin severidad ni guardia documentadas.

---

## 2. Hallazgos <!-- SECTION: Findings -->

### 2.1 Desglose de Presupuesto por Flujo <!-- SECTION: Per-Flow Budget Breakdown -->

#### Flow: Consultar disponibilidad — SLO: ≤ 1000 ms p95

Ningún salto tiene p95 documentado (docs/04 § Presupuesto de latencia: `Not documented`); no hay presupuesto por salto, por lo que cada salto queda Untracked y no se asume un reparto proporcional.

Consultar disponibilidad (SLO: ≤ 1000 ms p95)
|──────────────────────────────────────────────────| ≤ 1000 ms p95

Portal de Reservas → Servicio de R [no documentado]  p95: Not documented
Servicio de Reservas → Servidor de [no documentado]  p95: Not documented
Servicio de Reservas → caché Caffe [no documentado]  p95: Not documented
Servicio de Reservas → Base de Dat [no documentado]  p95: Not documented
──────────────
TOTAL  Not documented  (sin datos, no se evalúa)

| Hop # | Component | Role | p95 (ms) | % of SLO | Status |
|---|---|---|---|---|---|
| 1 | Portal de Reservas → Servicio de Reservas (I-02) | gateway/service | Not documented | Not documented | Untracked |
| 2 | Servicio de Reservas → Servidor de Identidad Northwind (I-03, JWKS, fuera del camino crítico salvo carga de claves) | external-API | Not documented | Not documented | Untracked |
| 3 | Servicio de Reservas → caché Caffeine (ADR-109) | cache | Not documented | Not documented | Untracked |
| 4 | Servicio de Reservas → Base de Datos de Reservas (I-04, sin entrada vigente) | database | Not documented | Not documented | Untracked |
| TOTAL | — | — | Not documented | Not documented | Sin datos: no se puede evaluar el presupuesto |

#### Flow: Reservar una sala — SLO: ≤ 2000 ms p95

Ningún salto tiene p95 documentado (docs/04 § Presupuesto de latencia: `Not documented`); no hay presupuesto por salto, por lo que cada salto queda Untracked y no se asume un reparto proporcional.

Reservar una sala (SLO: ≤ 2000 ms p95)
|──────────────────────────────────────────────────| ≤ 2000 ms p95

Portal de Reservas → Servicio de R [no documentado]  p95: Not documented
Servicio de Reservas → Servidor de [no documentado]  p95: Not documented
Servicio de Reservas → Base de Dat [no documentado]  p95: Not documented
──────────────
TOTAL  Not documented  (sin datos, no se evalúa)

| Hop # | Component | Role | p95 (ms) | % of SLO | Status |
|---|---|---|---|---|---|
| 1 | Portal de Reservas → Servicio de Reservas (I-02) | service | Not documented | Not documented | Untracked |
| 2 | Servicio de Reservas → Servidor de Identidad Northwind (I-03, JWKS) | external-API | Not documented | Not documented | Untracked |
| 3 | Servicio de Reservas → Base de Datos de Reservas (I-04) | database | Not documented | Not documented | Untracked |
| TOTAL | — | — | Not documented | Not documented | Sin datos: no se puede evaluar el presupuesto |

#### Flow: Cancelar una reserva — SLO: ≤ 2000 ms p95

Ningún salto tiene p95 documentado (docs/04 § Presupuesto de latencia: `Not documented`); no hay presupuesto por salto, por lo que cada salto queda Untracked y no se asume un reparto proporcional.

Cancelar una reserva (SLO: ≤ 2000 ms p95)
|──────────────────────────────────────────────────| ≤ 2000 ms p95

Portal de Reservas → Servicio de R [no documentado]  p95: Not documented
Servicio de Reservas → Servidor de [no documentado]  p95: Not documented
Servicio de Reservas → Base de Dat [no documentado]  p95: Not documented
──────────────
TOTAL  Not documented  (sin datos, no se evalúa)

| Hop # | Component | Role | p95 (ms) | % of SLO | Status |
|---|---|---|---|---|---|
| 1 | Portal de Reservas → Servicio de Reservas (I-02) | service | Not documented | Not documented | Untracked |
| 2 | Servicio de Reservas → Servidor de Identidad Northwind (I-03, JWKS) | external-API | Not documented | Not documented | Untracked |
| 3 | Servicio de Reservas → Base de Datos de Reservas (I-04) | database | Not documented | Not documented | Untracked |
| TOTAL | — | — | Not documented | Not documented | Sin datos: no se puede evaluar el presupuesto |

### 2.2 Saltos Fuera de Presupuesto <!-- SECTION: Hops Over Budget -->

_Sin hallazgos en esta corrida._

## 3. Top 5 Recomendaciones de Latencia <!-- SECTION: Top 5 Remediation Recommendations -->

---

## 4. Veredicto Resumido <!-- SECTION: Summary Verdict -->

El SLO extremo a extremo está definido para los tres flujos, pero el presupuesto por salto no existe: docs/04 declara `Not documented` en los saltos I-02 e I-04 y no hay p95 ni p99 de componente. El riesgo dominante es esa ceguera de latencia; el conjunto mínimo de remediación es documentar el p95 y p99 de `Servicio de Reservas`, `Base de Datos de Reservas` y la validación JWKS de `Servidor de Identidad Northwind`, y repartir el SLO por salto.

---

## 5. Brechas de Documentación <!-- SECTION: Documentation Gaps -->

- [ ] `[NOT DOCUMENTED]` Presupuesto p95 de Portal de Reservas → Servicio de Reservas (I-02) — p95 por salto (docs/04-data-flow-patterns.md § Presupuesto de latencia)
- [ ] `[NOT DOCUMENTED]` Presupuesto p95 de Servicio de Reservas → Base de Datos de Reservas (I-04) — p95 de consulta y de escritura (docs/04-data-flow-patterns.md § Presupuesto de latencia; docs/components/reservas-de-salas-northwind/03-base-de-datos-de-reservas.md)
- [ ] `[NOT DOCUMENTED]` Validación JWKS con Servidor de Identidad Northwind (I-03) — p95 de carga de claves y de validación del token (docs/05-integration-points.md § I-03)
- [ ] `[NOT DOCUMENTED]` Caché Caffeine del Servicio de Reservas — p95 en acierto y tasa de aciertos (docs/08-scalability-and-performance.md § 10.4)
- [ ] `[NOT DOCUMENTED]` p50 y p99 de las cuatro operaciones — p50 y p99 (docs/08-scalability-and-performance.md § 10.3)
- [ ] `[NOT DOCUMENTED]` Reparto del SLO por fase — presupuesto de las fases 1 a 5 (docs/04-data-flow-patterns.md § Catálogo de fases)
- [ ] `[NOT DOCUMENTED]` Demanda (rps) de FLOW-1, FLOW-2 y FLOW-3 — carga medida y factor pico (docs/08-scalability-and-performance.md § 10.2)

---

**Fuentes citadas**: `ARCHITECTURE.md`, `docs/08-scalability-and-performance.md`, `docs/05-integration-points.md`, `docs/04-data-flow-patterns.md`
