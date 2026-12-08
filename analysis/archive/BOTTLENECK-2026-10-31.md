# Análisis de Cuellos de Botella — Reservas de Salas Northwind - Autoservicio de reservas de salas de reunión v1.10.4

**Fecha de análisis**: 2026-10-31  
**Fuente de arquitectura**: `ARCHITECTURE.md` v1.10.4 (Status: Released)  
**Analista**: Architecture Analysis Skill

---

## 1. Resumen Ejecutivo <!-- SECTION: Executive Summary -->

El corpus no documenta TPS, RPS máximo, tamaño de pool ni réplicas máximas para ningún componente (docs/08 § 10.1–10.3). El modelo de carga marca los 4 componentes como idle y no calcula puntos de saturación. Se clasifican 3 cuellos B2 y 1 riesgo de escalado B3; no hay B1 ni B4.

Hallazgo principal: `Base de Datos de Reservas` (B2-03) es la única ruta de persistencia de los 3 flujos vía I-04, con pool JDBC y capacidad sin documentar (docs/08 § 10.4). Cada réplica de `Servicio de Reservas` añade conexiones JDBC y una conexión `LISTEN` fuera del pool (B3-01).

Prioridad de remediación: documentar la demanda por flujo, el tamaño del pool, el máximo del HPA y los límites de `Proveedor de Identidad Northwind`; sin esas cifras el margen de capacidad no es evaluable.

---

## 2. Hallazgos <!-- SECTION: Findings -->

### 2.1 Cuellos de Botella Principales <!-- SECTION: Top Chokepoints -->

| # | Tier | Component | Max RPS / Limit | Current HPA | Fan-in Count | Bottleneck Reason | ADR Reference |
|---|---|---|---|---|---|---|---|
| B2-01 | B2 | Proveedor de Identidad Northwind | [NOT DOCUMENTED] | [NOT DOCUMENTED] | 2 (I-01, I-03) | Keycloak 25 recibe el login del Portal de Reservas (I-01) y las cargas JWKS de Servicio de Reservas (I-03); sin límite de tasa ni capacidad documentados; el login es la ruta de todo usuario. | ADR-002; docs/05 § 7 (I-01, I-03) |
| B2-02 | B2 | Servicio de Reservas | [NOT DOCUMENTED] | HPA por CPU, mínimo 2 réplicas en zonas distintas; máximo [NOT DOCUMENTED] | 1 (I-02) | Recibe todo el tráfico de los 3 flujos; sin máximo de réplicas ni límites de CPU y memoria documentados, el techo del escalado es desconocido; T8-D ya registra el agotamiento de las 2 réplicas. | ADR-005; ADR-001; docs/08 § 10.1 |
| B2-03 | B2 | Base de Datos de Reservas | [NOT DOCUMENTED]; pool JDBC [NOT DOCUMENTED] | [NOT DOCUMENTED] (PostgreSQL 16 gestionado, sin réplicas documentadas) | 1 (I-04) | Única ruta de persistencia (I-04); toda lectura con caché vencida y toda escritura la alcanzan; conexiones de cada réplica sin tope documentado; sin réplicas de lectura documentadas. | ADR-003; ADR-102; docs/08 § 10.4 |

### 2.2 Componentes con Riesgo de Escalado <!-- SECTION: Scaling Risk Components -->

| # | Tier | Component | Scale Blocker | Fan-in Count | Recommendation |
|---|---|---|---|---|---|
| B3-01 | B3 | Servicio de Reservas | Escala horizontalmente, pero cada réplica abre conexiones JDBC propias y una conexión LISTEN fuera del pool hacia una única Base de Datos de Reservas; el tope de conexiones del servidor no está documentado. | 1 (I-02) | Documentar el tamaño del pool y max_connections de PostgreSQL, y fijar el máximo del HPA de modo que réplicas × (pool + 1) no supere el límite del servidor. |

### 2.3 Resumen de Holgura de Capacidad <!-- SECTION: Capacity Headroom Summary -->

| # | Component | Current Load (est.) | Max Capacity | Headroom % | Risk Level |
|---|---|---|---|---|---|
| 1 | Portal de Reservas | [NOT DOCUMENTED] | [NOT DOCUMENTED] (archivos estáticos en CDN) | [NOT DOCUMENTED] | Bajo (estático en CDN, ADR-107) |
| 2 | Servicio de Reservas | [NOT DOCUMENTED] | [NOT DOCUMENTED]; mínimo 2 réplicas | [NOT DOCUMENTED] | B2 |
| 3 | Base de Datos de Reservas | [NOT DOCUMENTED] | [NOT DOCUMENTED] | [NOT DOCUMENTED] | B2 |
| 4 | Proveedor de Identidad Northwind | [NOT DOCUMENTED] | [NOT DOCUMENTED] | [NOT DOCUMENTED] | B2 |

### 2.4 Holgura de Capacidad por Componente <!-- SECTION: Capacity Headroom -->

```
Capacity Headroom by Component (estimated)
══════════════════════════════════════════
Portal de Reservas                [NOT DOCUMENTED]
Servicio de Reservas              [NOT DOCUMENTED]
Base de Datos de Reservas         [NOT DOCUMENTED]
Proveedor de Identidad Northwind  [NOT DOCUMENTED]
```

### 2.5 Cuellos de Botella Introducidos por ADR <!-- SECTION: ADR-Driven Bottlenecks -->

| # | ADR | Decision | Bottleneck Introduced | Current Risk |
|---|---|---|---|---|
| 1 | ADR-109 (reemplaza ADR-108) | Caché Caffeine en proceso por réplica, TTL de 5 minutos, invalidación con LISTEN/NOTIFY; sin caché distribuida | Cada réplica nueva arranca con caché fría y lee de la Base de Datos de Reservas; añade una conexión LISTEN por réplica fuera del pool; tamaño máximo de caché [NOT DOCUMENTED]. | Medio: la carga de lectura sobre la base crece con las réplicas y las invalidaciones; no hay cifras. |
| 2 | ADR-101 | SPA y un microservicio dueño de su base; todos los flujos síncronos, sin procesamiento asíncrono | Sin cola que amortigüe picos: la carga llega directa a Servicio de Reservas y a la base. | Medio: sin backpressure documentado más allá del HPA. |

## 3. Top 5 Recomendaciones de Escalado <!-- SECTION: Top 5 Scaling Recommendations -->

**1. Documentar pool JDBC, max_connections y réplicas de lectura de la base (B2-03)**
Registrar en docs/08 el tamaño del pool HikariCP por réplica, max_connections de PostgreSQL 16 y la capacidad dimensionada por Plataforma Northwind. Valorar una réplica de lectura si la tasa de fallos de caché lo exige. Reduce el riesgo de agotamiento de conexiones (T13-D).
_Fuente: docs/08-scalability-and-performance.md § 10.4; ADR-003_

**2. Fijar máximo del HPA y límites de CPU y memoria (B2-02)**
Declarar el máximo de réplicas y los requests/limits de Servicio de Reservas, y medir RPS por réplica. Acepta mayor costo en picos; reduce el riesgo de techo desconocido y de la inundación T8-D.
_Fuente: docs/08-scalability-and-performance.md § 10.1; ADR-005_

**3. Acotar réplicas × conexiones frente al límite del servidor (B3-01)**
Calcular réplicas máximas × (pool + 1 conexión LISTEN) y mantenerlo bajo max_connections, con margen para mantenimiento. Evita saturar PostgreSQL al escalar.
_Fuente: docs/05-integration-points.md § 7 (I-04); ADR-109_

**4. Documentar capacidad y límite de tasa de Keycloak (B2-01)**
Registrar el dimensionamiento de Keycloak 25 y el pico de logins esperado de 1.850 miembros y 6 recepcionistas; confirmar la caché JWKS de Servicio de Reservas para mantener I-03 fuera del camino crítico.
_Fuente: docs/05-integration-points.md § 7 (I-01, I-03); ADR-002_

---

## 4. Veredicto Resumen <!-- SECTION: Summary Verdict -->

La arquitectura evita estado compartido en el servicio (HPA, JWT sin sesión) y el portal estático en CDN, pero ninguna cifra de capacidad está documentada. El riesgo dominante es la base única con pool y conexiones LISTEN por réplica sin tope. El mínimo de remediación: demanda por flujo, pool, máximo del HPA y capacidad de Keycloak.

---

## 5. Brechas de Documentación <!-- SECTION: Documentation Gaps -->

- [ ] `[NOT DOCUMENTED]` Demanda (TPS/RPS) por flujo FLOW-1, FLOW-2, FLOW-3 — Valores y factor de pico (docs/08-scalability-and-performance.md § 10.2 y docs/01-system-overview.md)
- [ ] `[NOT DOCUMENTED]` Servicio de Reservas — Máximo de réplicas, RPS por réplica, requests y limits de CPU y memoria (docs/08-scalability-and-performance.md § 10.1; docs/components/reservas-de-salas-northwind/02-servicio-de-reservas.md)
- [ ] `[NOT DOCUMENTED]` Base de Datos de Reservas — Capacidad, max_connections, tamaño del pool JDBC, réplicas de lectura (docs/08-scalability-and-performance.md § 10.4; docs/06-technology-stack.md)
- [ ] `[NOT DOCUMENTED]` Proveedor de Identidad Northwind — Tabla de capacidad, réplicas y límite de tasa (docs/components/proveedor-de-identidad-northwind.md)
- [ ] `[NOT DOCUMENTED]` Caché Caffeine — Tamaño máximo (docs/08-scalability-and-performance.md § 10.4)

---

**Fuentes citadas**: `ARCHITECTURE.md`, `docs/08-scalability-and-performance.md`, `docs/05-integration-points.md`
