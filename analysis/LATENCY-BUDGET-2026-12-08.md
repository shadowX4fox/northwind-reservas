# Análisis de Presupuesto de Latencia — Reservas de Salas Northwind - Autoservicio de reservas de salas de reunión v1.11.1

**Fecha de análisis**: 2026-12-08  
**Fuente de arquitectura**: `ARCHITECTURE.md` v1.11.1 (Status: Released)  
**Analista**: Architecture Analysis Skill

---

## 1. Resumen Ejecutivo <!-- SECTION: Executive Summary -->

Los tres flujos de usuario tienen SLO p95 de extremo a extremo documentado: consulta ≤ 1 s, reserva y cancelación ≤ 2 s (docs/08 § 10.3, PO Spec §8). Ningún salto tiene p95 documentado, por lo que el presupuesto no se puede descomponer ni sumar.

Todos los saltos quedan Untracked: Portal de Reservas → Servicio de Reservas (I-02), Servicio de Reservas → Servidor de Identidad Northwind (I-03) y Servicio de Reservas → Base de Datos de Reservas (I-04). No hay p99 en ninguna operación, así que no se evalúa la varianza de cola. Sin saltos Over Budget ni Tail-Latency Hotspots: ausencia de evidencia, no cumplimiento.

Prioridad: documentar p95 y p99 por salto en docs/04 § Presupuesto de latencia y en las metas de docs/08 § 10.3, y medir la carga (TPS), hoy Not documented.

---

## 2. Hallazgos <!-- SECTION: Findings -->

### 2.1 Desglose de Presupuesto por Flujo <!-- SECTION: Per-Flow Budget Breakdown -->

#### Flow: Consultar disponibilidad — SLO: ≤ 1 s (1000 ms) p95

Saltos de las fases 2 y 3 (I-02, I-03, I-04). Ningún salto tiene p95 documentado; docs/04 § Presupuesto de latencia marca I-02 e I-04 como Not documented y I-03 (JWKS) fuera del camino crítico. Con acierto de caché (ADR-109) el salto a la base no aplica.

Presupuesto (SLO: 1000 ms)
|────────────────────────────────────────| 1000 ms
Portal de Reservas                       [sin p95 documentado]  Untracked
Servicio de Reservas                     [sin p95 documentado]  Untracked
Servidor de Identidad Northwind          [sin p95 documentado]  Untracked
Caché Caffeine del Servicio de Reservas  [sin p95 documentado]  Untracked
Base de Datos de Reservas                [sin p95 documentado]  Untracked
────────────────────────────────────────
TOTAL: Not documented (suma no calculable)

| Hop # | Component | Role | p95 (ms) | % of SLO | Status |
|---|---|---|---|---|---|
| 1 | Portal de Reservas | web (cliente) | Not documented | Not documented | Untracked |
| 2 | Servicio de Reservas | service | Not documented | Not documented | Untracked |
| 3 | Servidor de Identidad Northwind | external-API | Not documented | Not documented | Untracked |
| 4 | Caché Caffeine del Servicio de Reservas | cache | Not documented | Not documented | Untracked |
| 5 | Base de Datos de Reservas | database | Not documented | Not documented | Untracked |
| TOTAL | — | — | Not documented | Not documented | Sin dato: no verificable |

#### Flow: Reservar una sala — SLO: ≤ 2 s (2000 ms) p95

Saltos de las fases 2 y 4 (I-02, I-03, I-04). Sin p95 por salto; la restricción de exclusión (ADR-102) se evalúa en la base, su costo no está documentado.

Presupuesto (SLO: 2000 ms)
|────────────────────────────────────────| 2000 ms
Portal de Reservas                       [sin p95 documentado]  Untracked
Servicio de Reservas                     [sin p95 documentado]  Untracked
Servidor de Identidad Northwind          [sin p95 documentado]  Untracked
Base de Datos de Reservas                [sin p95 documentado]  Untracked
────────────────────────────────────────
TOTAL: Not documented (suma no calculable)

| Hop # | Component | Role | p95 (ms) | % of SLO | Status |
|---|---|---|---|---|---|
| 1 | Portal de Reservas | web (cliente) | Not documented | Not documented | Untracked |
| 2 | Servicio de Reservas | service | Not documented | Not documented | Untracked |
| 3 | Servidor de Identidad Northwind | external-API | Not documented | Not documented | Untracked |
| 4 | Base de Datos de Reservas | database | Not documented | Not documented | Untracked |
| TOTAL | — | — | Not documented | Not documented | Sin dato: no verificable |

#### Flow: Cancelar una reserva — SLO: ≤ 2 s (2000 ms) p95

Saltos de las fases 2 y 5 (I-02, I-03, I-04). Sin p95 por salto documentado.

Presupuesto (SLO: 2000 ms)
|────────────────────────────────────────| 2000 ms
Portal de Reservas                       [sin p95 documentado]  Untracked
Servicio de Reservas                     [sin p95 documentado]  Untracked
Servidor de Identidad Northwind          [sin p95 documentado]  Untracked
Base de Datos de Reservas                [sin p95 documentado]  Untracked
────────────────────────────────────────
TOTAL: Not documented (suma no calculable)

| Hop # | Component | Role | p95 (ms) | % of SLO | Status |
|---|---|---|---|---|---|
| 1 | Portal de Reservas | web (cliente) | Not documented | Not documented | Untracked |
| 2 | Servicio de Reservas | service | Not documented | Not documented | Untracked |
| 3 | Servidor de Identidad Northwind | external-API | Not documented | Not documented | Untracked |
| 4 | Base de Datos de Reservas | database | Not documented | Not documented | Untracked |
| TOTAL | — | — | Not documented | Not documented | Sin dato: no verificable |

### 2.2 Saltos Fuera de Presupuesto <!-- SECTION: Hops Over Budget -->

_Sin hallazgos en esta corrida._

## 3. Top 5 Recomendaciones de Latencia <!-- SECTION: Top 5 Remediation Recommendations -->

---

## 4. Veredicto Resumido <!-- SECTION: Summary Verdict -->

La arquitectura fija SLO claros por flujo y un diseño síncrono corto, de dos a tres saltos, con caché Caffeine invalidada por LISTEN/NOTIFY (ADR-109) en la consulta. El riesgo dominante es la falta de p95 y p99 por salto: no se puede demostrar que los SLO de 1 s y 2 s se cumplan. El mínimo de remediación es documentar p95 y p99 de I-02, I-03 e I-04 y la carga esperada por flujo.

---

## 5. Brechas de Documentación <!-- SECTION: Documentation Gaps -->

- [ ] `[NOT DOCUMENTED]` p95 de Portal de Reservas → Servicio de Reservas (I-02) — Presupuesto de latencia del salto (docs/04-data-flow-patterns.md § Presupuesto de latencia)
- [ ] `[NOT DOCUMENTED]` p95 de Servicio de Reservas → Base de Datos de Reservas (I-04) — Presupuesto de latencia del salto y de las consultas (docs/04-data-flow-patterns.md § Presupuesto de latencia; docs/08 § 10.4)
- [ ] `[NOT DOCUMENTED]` p95 de Servicio de Reservas → Servidor de Identidad Northwind (I-03) y de la fase 1 (I-01) — Latencia de la validación JWKS y del inicio de sesión (docs/05-integration-points.md § 7; docs/04 Fases 1 y 2)
- [ ] `[NOT DOCUMENTED]` p99 de todas las operaciones — Valores p50 y p99 de la consulta, reserva y cancelación (docs/08-scalability-and-performance.md § 10.3)
- [ ] `[NOT DOCUMENTED]` Acierto de caché de disponibilidad — Tasa de acierto y latencia con acierto o fallo (ADR-109) (docs/08 § 10.4)
- [ ] `[NOT DOCUMENTED]` Carga por flujo (FLOW-1, FLOW-2, FLOW-3) — rps y factor pico (docs/08 § 10.2)

---

**Fuentes citadas**: `ARCHITECTURE.md`, `docs/08-scalability-and-performance.md`, `docs/05-integration-points.md`, `docs/04-data-flow-patterns.md`
