# Análisis de Cuellos de Botella — Reservas de Salas Northwind - Autoservicio de reservas de salas de reunión v1.11.1

**Fecha de análisis**: 2026-12-08  
**Fuente de arquitectura**: `ARCHITECTURE.md` v1.11.1 (Status: Released)  
**Analista**: Architecture Analysis Skill

---

## 1. Resumen Ejecutivo <!-- SECTION: Executive Summary -->

El hallazgo de mayor severidad es la Base de Datos de Reservas (B2-02): atiende las cuatro operaciones de datos por I-04, y ni el tamaño del pool JDBC ni el máximo de réplicas del Servicio de Reservas están documentados. Cada réplica añade conexiones JDBC y una conexión LISTEN fuera del pool (ADR-109), así que el escalado horizontal puede agotar las conexiones.

El inventario cuenta 2 hallazgos B2, 1 B3, 0 B1 y 0 B4. Ningún componente recibe tráfico de 3 o más llamadores: el mayor fan-in es 2, el del Servidor de Identidad Northwind (I-01, I-03). La corpus no documenta TPS, capacidad por réplica ni máximos de HPA, por lo que el modelo de carga no calcula holgura para ningún componente.

Prioridad de remediación: medir la demanda de FLOW-1 a FLOW-3, fijar el pool JDBC y el máximo de réplicas, y documentar la capacidad del Servidor de Identidad Northwind.

---

## 2. Hallazgos <!-- SECTION: Findings -->

### 2.1 Cuellos de Botella Principales <!-- SECTION: Top Chokepoints -->

| # | Tier | Component | Max RPS / Limit | Current HPA | Fan-in Count | Bottleneck Reason | ADR Reference |
|---|---|---|---|---|---|---|---|
| B2-01 | B2 | Servidor de Identidad Northwind | [NOT DOCUMENTED] | [NOT DOCUMENTED] | 2 (I-01, I-03) | Keycloak 25 es dependencia externa de Portal de Reservas y Servicio de Reservas sin límite de tasa ni capacidad documentados; la caché JWKS amortigua solo la validación (I-03), no el inicio de sesión (I-01). SPOF C1 y T3-D ya registran su caída y el bloqueo por 5 intentos. | ADR-002 · docs/05 § 7 (I-01, I-03) |
| B2-02 | B2 | Base de Datos de Reservas | [NOT DOCUMENTED] | [NOT DOCUMENTED] (no aplica HPA; capacidad dimensionada por Plataforma Northwind) | 1 (I-04) | Tamaño del pool JDBC no documentado; cada réplica abre sus conexiones y una conexión LISTEN fuera del pool, con máximo de réplicas no documentado. Toda lectura sin entrada en caché y toda escritura pasan por una única base (T12-D, SPOF C2). | ADR-003 · ADR-109 · docs/08 § 10.4 |

### 2.2 Componentes con Riesgo de Escalado <!-- SECTION: Scaling Risk Components -->

| # | Tier | Component | Scale Blocker | Fan-in Count | Recommendation |
|---|---|---|---|---|---|
| B3-01 | B3 | Servicio de Reservas | Escala por HPA de CPU desde 2 réplicas (máximo no documentado), pero su rendimiento efectivo lo limita la Base de Datos de Reservas (I-04) y el Servidor de Identidad Northwind (I-03); la caché Caffeine es por réplica, con tamaño máximo no documentado. | 1 (I-02) | Documentar el máximo de réplicas y fijarlo según el pool JDBC y el límite de conexiones de la base; documentar el tamaño máximo de Caffeine. |

### 2.3 Resumen de Holgura de Capacidad <!-- SECTION: Capacity Headroom Summary -->

| # | Component | Current Load (est.) | Max Capacity | Headroom % | Risk Level |
|---|---|---|---|---|---|
| 1 | Portal de Reservas | [NOT DOCUMENTED] | [NOT DOCUMENTED] (archivos estáticos en CDN, ADR-107) | [NOT DOCUMENTED] | Sin evaluar |
| 2 | Servicio de Reservas | [NOT DOCUMENTED] | [NOT DOCUMENTED] (mínimo 2 réplicas; máximo no documentado) | [NOT DOCUMENTED] | Sin evaluar |
| 3 | Base de Datos de Reservas | [NOT DOCUMENTED] | [NOT DOCUMENTED] | [NOT DOCUMENTED] | Sin evaluar |
| 4 | Servidor de Identidad Northwind | [NOT DOCUMENTED] | [NOT DOCUMENTED] | [NOT DOCUMENTED] | Sin evaluar |

### 2.4 Holgura de Capacidad por Componente <!-- SECTION: Capacity Headroom -->

```
Capacity Headroom by Component (estimated)
══════════════════════════════════════════
Portal de Reservas               [NOT DOCUMENTED]
Servicio de Reservas             [NOT DOCUMENTED]
Base de Datos de Reservas        [NOT DOCUMENTED]
Servidor de Identidad Northwind  [NOT DOCUMENTED]
```

### 2.5 Cuellos de Botella Introducidos por ADR <!-- SECTION: ADR-Driven Bottlenecks -->

| # | ADR | Decision | Bottleneck Introduced | Current Risk |
|---|---|---|---|---|
| 1 | ADR-109 | Caché Caffeine por réplica con invalidación LISTEN/NOTIFY (sustituye a ADR-108) | Una conexión LISTEN por réplica fuera del pool; las conexiones totales crecen con las réplicas. Tras un NOTIFY, cada réplica relee la base. | Medio: máximo de réplicas y límite de conexiones no documentados. |
| 2 | ADR-003 | PostgreSQL 16 gestionado por Plataforma Northwind como único almacén | Capacidad dimensionada por la plataforma, sin cifras ni réplicas de lectura documentadas. | Medio: no se puede evaluar la saturación. |

## 3. Top 5 Recomendaciones de Escalado <!-- SECTION: Top 5 Scaling Recommendations -->

**1. Fijar el pool JDBC y el tope de conexiones de la base (B2-02)**
Documentar el tamaño del pool HikariCP por réplica y el max_connections de PostgreSQL 16, y verificar que réplicas máximas × pool + conexiones LISTEN no lo excedan. Reduce el riesgo T12-D; acepta limitar el HPA.
_Fuente: docs/08-scalability-and-performance.md § 10.4; docs/05-integration-points.md § 7 (I-04)_

**2. Declarar el máximo de réplicas del HPA (B3-01)**
Fijar maxReplicas del HPA del Servicio de Reservas acorde con la capacidad de la base y el IdP, y registrarlo en el descriptor del componente. Hoy solo el mínimo de 2 (ADR-005) está documentado.
_Fuente: docs/08-scalability-and-performance.md § 10.1; ADR-005_

**3. Documentar capacidad y límites del Servidor de Identidad Northwind (B2-01)**
Registrar RPS soportados por Keycloak 25, réplicas y límites de tasa, y dimensionarlos contra el pico de inicios de sesión y revalidaciones JWKS. Reduce el riesgo C1/T3-D.
_Fuente: docs/05-integration-points.md § 7 (I-01, I-03); ADR-002_

**4. Medir la demanda de FLOW-1 a FLOW-3 (B2-02)**
Registrar TPS promedio y pico en docs/08 § 10.2 para que el modelo de carga calcule ρ y holgura; sin ellos ninguna capacidad se puede evaluar.
_Fuente: docs/08-scalability-and-performance.md § 10.2_

---

## 4. Veredicto Resumen <!-- SECTION: Summary Verdict -->

La arquitectura de 4 componentes escala sin estado y con caché por réplica, y ningún componente recibe 3 o más llamadores. El riesgo dominante es la ausencia de cifras: sin TPS, pool JDBC, máximo de réplicas ni capacidad de Keycloak, la Base de Datos de Reservas y el Servidor de Identidad Northwind no pueden descartarse como cuellos de botella. El conjunto mínimo es medir la demanda, fijar pool y máximo de réplicas, y documentar la capacidad del IdP.

---

## 5. Brechas de Documentación <!-- SECTION: Documentation Gaps -->

- [ ] `[NOT DOCUMENTED]` Demanda FLOW-1, FLOW-2, FLOW-3 — TPS promedio y pico, factor de pico (docs/08-scalability-and-performance.md § 10.2; docs/01-system-overview.md § 1)
- [ ] `[NOT DOCUMENTED]` Servicio de Reservas — Máximo de réplicas del HPA, capacidad por réplica, solicitudes y límites de CPU/memoria, tamaño máximo de Caffeine (docs/08-scalability-and-performance.md § 10.1 y § 10.4)
- [ ] `[NOT DOCUMENTED]` Base de Datos de Reservas — Tamaño del pool JDBC, max_connections, réplicas de lectura, capacidad dimensionada (docs/08-scalability-and-performance.md § 10.1 y § 10.4; docs/06-technology-stack.md)
- [ ] `[NOT DOCUMENTED]` Servidor de Identidad Northwind — Capacidad, réplicas y límite de tasa; sin tabla Capacity (docs/components/proveedor-de-identidad-northwind.md)
- [ ] `[NOT DOCUMENTED]` Portal de Reservas — Límites del CDN (docs/08-scalability-and-performance.md § 10.1)
- [ ] `[NOT DOCUMENTED]` Presupuesto de latencia por salto (I-02, I-04) — Presupuesto p95 por salto (docs/04-data-flow-patterns.md § Presupuesto de latencia)

---

**Fuentes citadas**: `ARCHITECTURE.md`, `docs/08-scalability-and-performance.md`, `docs/05-integration-points.md`, `docs/04-data-flow-patterns.md`, `adr/ADR-003`, `adr/ADR-005`, `adr/ADR-109`
