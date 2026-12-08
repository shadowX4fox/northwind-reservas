# Análisis de Cuellos de Botella — Reservas de Salas Northwind - Autoservicio de reservas de salas de reunión v1.11.1

**Fecha de análisis**: 2026-12-08  
**Fuente de arquitectura**: `ARCHITECTURE.md` v1.11.1 (Status: Released)  
**Analista**: Architecture Analysis Skill

---

## 1. Resumen Ejecutivo <!-- SECTION: Executive Summary -->

La arquitectura no documenta ningún límite de capacidad: TPS, máximo de réplicas, tamaño del pool JDBC y capacidad de `Base de Datos de Reservas` figuran como Not documented en `docs/08 § 10.1–10.3`. El modelo de carga marca los 4 componentes como `idle`, por lo que no se puede calcular holgura.

Hallazgo principal: `Base de Datos de Reservas` (B1-01) es el único camino de datos (I-04) de los flujos 1, 2 y 3, es con estado y no documenta réplicas de lectura. Total: 1 B1, 2 B2, 1 B3, 0 B4.

Prioridad de remediación: medir la demanda por flujo y documentar el pool JDBC, el máximo de HPA y la capacidad de PostgreSQL antes de dimensionar. Ningún componente alcanza fan-in ≥ 3; el máximo es 2 (`Servidor de Identidad Northwind`).

---

## 2. Hallazgos <!-- SECTION: Findings -->

### 2.1 Cuellos de Botella Principales <!-- SECTION: Top Chokepoints -->

| # | Tier | Component | Max RPS / Limit | Current HPA | Fan-in Count | Bottleneck Reason | ADR Reference |
|---|---|---|---|---|---|---|---|
| B1-01 | B1 | Base de Datos de Reservas | [NOT DOCUMENTED] | No aplica (PostgreSQL 16 con estado); réplicas Not documented | 1 (Servicio de Reservas, I-04, con N réplicas) | Único camino de datos de los 3 flujos; con estado, sin réplicas de lectura documentadas, capacidad y pool sin documentar. La caché Caffeine (5 min) solo alivia la lectura de disponibilidad (flujo 1); la escritura y la restricción de exclusión (flujo 2) y la cancelación (flujo 3) no la usan. Fuente: docs/08 § 10.1, 10.4; docs/05 § I-04. | ADR-003, ADR-102, ADR-109 |
| B2-01 | B2 | Servidor de Identidad Northwind | [NOT DOCUMENTED] | [NOT DOCUMENTED] | 2 (Portal de Reservas I-01, Servicio de Reservas I-03) | Dependencia externa (Keycloak 25) sin límite de tasa ni capacidad documentados; si falta JWKS, el servicio rechaza toda solicitud (deny by default). Fuente: docs/05 § I-01, I-03. | ADR-002 |
| B2-02 | B2 | Servicio de Reservas | [NOT DOCUMENTED] | min 2 (zonas distintas) · max Not documented | 1 (Portal de Reservas, I-02) | Pool JDBC y máximo de réplicas sin documentar; es la entrada de todo el tráfico de clientes. Fuente: docs/08 § 10.1, 10.4. | ADR-005, ADR-109 |

### 2.2 Componentes con Riesgo de Escalado <!-- SECTION: Scaling Risk Components -->

| # | Tier | Component | Scale Blocker | Fan-in Count | Recommendation |
|---|---|---|---|---|---|
| B3-01 | B3 | Servicio de Reservas | Escala por HPA, pero cada réplica abre conexiones JDBC propias y una conexión LISTEN fuera del pool hacia una sola Base de Datos de Reservas (I-04); más réplicas agotan conexiones antes de elevar el caudal. Fuente: docs/08 § 10.4; docs/05 § I-04. | 1 | Documentar el pool por réplica y el máximo de réplicas del HPA; verificar que réplicas × (pool + 1 LISTEN) no supere el límite de conexiones de PostgreSQL. |

### 2.3 Resumen de Holgura de Capacidad <!-- SECTION: Capacity Headroom Summary -->

| # | Component | Current Load (est.) | Max Capacity | Headroom % | Risk Level |
|---|---|---|---|---|---|
| 1 | Portal de Reservas | [NOT DOCUMENTED] | [NOT DOCUMENTED] (CDN, sin réplicas propias) | [NOT DOCUMENTED] | Not documented |
| 2 | Servicio de Reservas | [NOT DOCUMENTED] | [NOT DOCUMENTED] (mínimo 2 réplicas; máximo Not documented) | [NOT DOCUMENTED] | Not documented |
| 3 | Base de Datos de Reservas | [NOT DOCUMENTED] | [NOT DOCUMENTED] | [NOT DOCUMENTED] | Not documented |
| 4 | Servidor de Identidad Northwind | [NOT DOCUMENTED] | [NOT DOCUMENTED] | [NOT DOCUMENTED] | Not documented |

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
| 1 | ADR-109 | Caché Caffeine en proceso con invalidación LISTEN/NOTIFY (reemplaza ADR-108) | Cada réplica mantiene una conexión LISTEN fuera del pool; la caché es por réplica, de modo que un reinicio o una réplica nueva arranca fría y lee de la base. Tamaño máximo de caché Not documented. | Medio: sin pool ni máximo de réplicas documentados no se puede acotar el consumo de conexiones. |
| 2 | ADR-003 | PostgreSQL como base de datos relacional institucional, dimensionada por Plataforma Northwind | Una sola base como único almacén; capacidad y réplicas de lectura Not documented. | Alto: ver B1-01. |

## 3. Top 5 Recomendaciones de Escalado <!-- SECTION: Top 5 Scaling Recommendations -->

**1. Documentar la capacidad de PostgreSQL y evaluar réplicas de lectura (B1-01)**
Registrar en docs/08 el máximo de conexiones, IOPS y la topología (réplicas de lectura, failover) de Base de Datos de Reservas que provee Plataforma Northwind. Si la lectura de disponibilidad supera la capacidad del primario, dirigirla a una réplica de lectura; el costo es aceptar retraso de replicación en flujo 1. Reduce el riesgo del único camino de datos.
_Fuente: docs/08-scalability-and-performance.md § 10.1; adr/ADR-003_

**2. Fijar máximo de HPA y tamaño del pool JDBC del Servicio de Reservas (B2-02)**
Declarar el máximo de réplicas del HPA (hoy mínimo 2) y el pool JDBC por réplica, y comprobar que réplicas × (pool + 1 LISTEN) quede por debajo del límite de conexiones de PostgreSQL. Evita agotar conexiones al escalar.
_Fuente: docs/08-scalability-and-performance.md § 10.1, 10.4_

**3. Documentar capacidad y límites de tasa del Servidor de Identidad Northwind (B2-01)**
Registrar el caudal máximo de Keycloak 25 y los límites de tasa de I-01 e I-03, y la validez de la caché JWKS. Sin ese dato, una saturación del proveedor rechaza toda solicitud (deny by default).
_Fuente: docs/05-integration-points.md § I-01, I-03_

**4. Medir la demanda por flujo para calcular holgura (B3-01)**
Medir TPS promedio y pico de los flujos 1, 2 y 3 y cargarlos en docs/08 § 10.2 con su factor pico. Con esos valores, el modelo de carga puede calcular ρ y puntos de saturación del Servicio de Reservas frente a la base.
_Fuente: docs/08-scalability-and-performance.md § 10.2_

---

## 4. Veredicto Resumen <!-- SECTION: Summary Verdict -->

La arquitectura es sencilla y sin estado en el servicio, con 2 réplicas mínimas, caché Caffeine invalidada por LISTEN/NOTIFY y un fan-in máximo de 2. El riesgo dominante es la falta de datos de capacidad: ningún límite, pool ni demanda está documentado, y Base de Datos de Reservas es el único camino de datos. El mínimo de remediación es medir la demanda, documentar el pool y el máximo de HPA, y documentar la capacidad de PostgreSQL.

---

## 5. Brechas de Documentación <!-- SECTION: Documentation Gaps -->

- [ ] `[NOT DOCUMENTED]` Demanda (TPS) de FLOW-1, FLOW-2 y FLOW-3 — Valores, unidad y factor pico (docs/08-scalability-and-performance.md § 10.2; docs/01-system-overview.md)
- [ ] `[NOT DOCUMENTED]` Servicio de Reservas — Máximo de réplicas del HPA, solicitudes y límites de CPU/memoria, capacidad por réplica (docs/08-scalability-and-performance.md § 10.1; docs/components/reservas-de-salas-northwind/02-servicio-de-reservas.md)
- [ ] `[NOT DOCUMENTED]` Base de Datos de Reservas — Capacidad, réplicas, tamaño del pool JDBC y límite de conexiones (docs/08-scalability-and-performance.md § 10.1, 10.4; docs/06-technology-stack.md)
- [ ] `[NOT DOCUMENTED]` Servidor de Identidad Northwind — Capacidad y límites de tasa (docs/components/proveedor-de-identidad-northwind.md)
- [ ] `[NOT DOCUMENTED]` Portal de Reservas (CDN) — Límites del CDN de Plataforma Northwind (docs/08-scalability-and-performance.md § 10.1)
- [ ] `[NOT DOCUMENTED]` Caché Caffeine — Tamaño máximo de la caché (docs/08-scalability-and-performance.md § 10.4)
- [ ] `[NOT DOCUMENTED]` Presupuesto de latencia por salto — Portal → Servicio y Servicio → Base de datos (docs/04-data-flow-patterns.md)

---

**Fuentes citadas**: `ARCHITECTURE.md`, `docs/08-scalability-and-performance.md`, `docs/05-integration-points.md`, `docs/04-data-flow-patterns.md`
