# Análisis de Cuellos de Botella — Reservas de Salas Northwind - Autoservicio de reservas de salas de reunión v1.11.1

**Fecha de análisis**: 2026-12-08  
**Fuente de arquitectura**: `ARCHITECTURE.md` v1.11.1 (Status: Released)  
**Analista**: Architecture Analysis Skill

---

## 1. Resumen Ejecutivo <!-- SECTION: Executive Summary -->

El hallazgo de mayor severidad es B2-01: el `Servidor de Identidad Northwind` atiende I-01 e I-03 sin capacidad, HPA ni límite de tasa documentados. Se mantiene sin cambios respecto al informe del 2026-11-03.

Ningún componente alcanza B1: el `Servicio de Reservas` escala por HPA con mínimo 2 réplicas sin estado y la caché Caffeine (ADR-109) descarga la consulta de disponibilidad. Hay 2 hallazgos B2, 1 B3 y 0 B4; el fan-in máximo es 2.

La brecha dominante es la ausencia de cifras: TPS, máximo de réplicas, tamaño del pool JDBC y capacidad de la `Base de Datos de Reservas` figuran como Not documented, así que la holgura no es calculable. Prioridad uno: documentar el pool y el máximo de réplicas frente al máximo de conexiones de PostgreSQL.

---

## 2. Hallazgos <!-- SECTION: Findings -->

### 2.1 Cuellos de Botella Principales <!-- SECTION: Top Chokepoints -->

| # | Tier | Component | Max RPS / Limit | Current HPA | Fan-in Count | Bottleneck Reason | ADR Reference |
|---|---|---|---|---|---|---|---|
| B2-01 | B2 | Servidor de Identidad Northwind | [NOT DOCUMENTED] | [NOT DOCUMENTED] | 2 (I-01, I-03) | Dependencia de autenticación para el Portal de Reservas (I-01) y la validación JWKS del Servicio de Reservas (I-03); sin capacidad ni límite de tasa documentados (docs/08 § 10.1). Sin claves JWKS, el servicio rechaza toda solicitud (docs/05 § I-03). Sin cambios en esta corrida. | ADR-002 |
| B2-02 | B2 | Base de Datos de Reservas | [NOT DOCUMENTED] | [NOT DOCUMENTED] | 1 (I-04) | Cada réplica del Servicio de Reservas abre su propio pool JDBC (tamaño no documentado) y una conexión LISTEN fuera del pool; con máximo de réplicas no documentado, las conexiones al PostgreSQL 16 pueden agotarse. Réplicas de lectura no documentadas (docs/08 § 10.1, § 10.4; docs/05 § I-04). | ADR-003, ADR-109 |

### 2.2 Componentes con Riesgo de Escalado <!-- SECTION: Scaling Risk Components -->

| # | Tier | Component | Scale Blocker | Fan-in Count | Recommendation |
|---|---|---|---|---|---|
| B3-01 | B3 | Servicio de Reservas | Escala por HPA de CPU desde 2 réplicas, pero el máximo de réplicas es Not documented y toda escritura (CU2, CU3) y cada fallo de caché de CU1 convergen en la única Base de Datos de Reservas (I-04), que limita el caudal efectivo (docs/08 § 10.1). | 1 (I-02) | Fijar un máximo de réplicas coherente con el máximo de conexiones de PostgreSQL y documentar el tamaño del pool por réplica. |

### 2.3 Resumen de Holgura de Capacidad <!-- SECTION: Capacity Headroom Summary -->

| # | Component | Current Load (est.) | Max Capacity | Headroom % | Risk Level |
|---|---|---|---|---|---|
| 1 | Portal de Reservas | [NOT DOCUMENTED] | [NOT DOCUMENTED] (estático en CDN, ADR-107) | [NOT DOCUMENTED] | Bajo (no está en el camino caliente del clúster) |
| 2 | Servicio de Reservas | [NOT DOCUMENTED] | [NOT DOCUMENTED] (mínimo 2 réplicas; máximo no documentado) | [NOT DOCUMENTED] | Medio (B3-01) |
| 3 | Base de Datos de Reservas | [NOT DOCUMENTED] | [NOT DOCUMENTED] | [NOT DOCUMENTED] | Alto (B2-02) |
| 4 | Servidor de Identidad Northwind | [NOT DOCUMENTED] | [NOT DOCUMENTED] | [NOT DOCUMENTED] | Alto (B2-01) |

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
| 1 | ADR-109 (reemplaza a ADR-108) | Caché Caffeine en proceso por réplica, con invalidación por LISTEN/NOTIFY y expiración de 5 minutos; sin caché distribuida. | Cada réplica mantiene una conexión LISTEN fuera del pool; las conexiones crecen con las réplicas y cada réplica con caché fría consulta la base. Tamaño máximo de la caché Not documented. | Medio; mitigado por la caché de 5 minutos, pero sin tope de réplicas ni de conexiones documentado (docs/08 § 10.4). |

## 3. Top 5 Recomendaciones de Escalado <!-- SECTION: Top 5 Scaling Recommendations -->

**1. Documentar y acotar las conexiones a PostgreSQL (B2-02)**
Documentar el tamaño del pool JDBC por réplica y el máximo de conexiones de la Base de Datos de Reservas; sumar la conexión LISTEN por réplica y fijar el máximo de réplicas del HPA para que el total quede bajo el límite. Evaluar un pooler o réplica de lectura si la medición lo exige. Reduce el riesgo de agotamiento de conexiones; costo: tope explícito de escalado.
_Fuente: docs/08-scalability-and-performance.md § 10.4; docs/05-integration-points.md § I-04_

**2. Dimensionar y proteger el Servidor de Identidad Northwind (B2-01)**
Obtener de Plataforma Northwind la capacidad, las réplicas y el límite de tasa de Keycloak 25, y documentar el TTL de la caché JWKS del Servicio de Reservas. Reduce el riesgo de saturación en I-01 e I-03; ya registrado como B2-01.
_Fuente: docs/05-integration-points.md § I-01, I-03; adr/ADR-002_

**3. Fijar el máximo de réplicas del Servicio de Reservas (B3-01)**
Declarar el máximo del HPA por CPU y las solicitudes y límites de CPU y memoria, y medir el TPS de CU1, CU2 y CU3 para calcular la holgura. Compromiso: un tope limita el escalado ante picos; reduce el riesgo de trasladar la saturación a la base.
_Fuente: docs/08-scalability-and-performance.md § 10.1, § 10.2_

---

## 4. Veredicto Resumen <!-- SECTION: Summary Verdict -->

La arquitectura escala sin estado el Servicio de Reservas, sirve el Portal de Reservas desde CDN y descarga la lectura con caché Caffeine, sin fan-in mayor que 2. El riesgo dominante es la falta de cifras de capacidad: pool JDBC, máximo de réplicas, TPS y capacidad de Keycloak. El conjunto mínimo de remediación es B2-02, B2-01 y B3-01: documentar pool, tope de réplicas y capacidad de identidad.

---

## 5. Brechas de Documentación <!-- SECTION: Documentation Gaps -->

- [ ] `[NOT DOCUMENTED]` Demanda FLOW-1, FLOW-2, FLOW-3 (TPS) — Valores de rps y factor de pico (docs/08-scalability-and-performance.md § 10.2; docs/01-system-overview.md)
- [ ] `[NOT DOCUMENTED]` Servicio de Reservas — Máximo de réplicas del HPA, solicitudes y límites de CPU y memoria (docs/08-scalability-and-performance.md § 10.1; docs/components/reservas-de-salas-northwind/02-servicio-de-reservas.md)
- [ ] `[NOT DOCUMENTED]` Base de Datos de Reservas — Capacidad, máximo de conexiones, réplicas de lectura y tamaño del pool JDBC (docs/08-scalability-and-performance.md § 10.1, § 10.4; docs/06-technology-stack.md)
- [ ] `[NOT DOCUMENTED]` Servidor de Identidad Northwind — Capacidad, réplicas, HPA y límite de tasa (docs/components/proveedor-de-identidad-northwind.md (tabla Capacity))
- [ ] `[NOT DOCUMENTED]` Portal de Reservas — Límites del CDN (docs/08-scalability-and-performance.md § 10.1)
- [ ] `[NOT DOCUMENTED]` Caché Caffeine — Tamaño máximo de la caché (docs/08-scalability-and-performance.md § 10.4)

---

**Fuentes citadas**: `ARCHITECTURE.md`, `docs/08-scalability-and-performance.md`, `docs/05-integration-points.md`, `docs/04-data-flow-patterns.md`, `adr/ADR-002`, `adr/ADR-003`, `adr/ADR-109`
