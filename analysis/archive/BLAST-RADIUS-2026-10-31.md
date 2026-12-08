# Análisis de Radio de Impacto — Reservas de Salas Northwind - Autoservicio de reservas de salas de reunión v1.10.4

**Fecha de análisis**: 2026-10-31  
**Fuente de arquitectura**: `ARCHITECTURE.md` v1.10.4 (Status: Released)  
**Analista**: Architecture Analysis Skill

---

## 1. Resumen Ejecutivo <!-- SECTION: Executive Summary -->

Ningún componente supera el umbral de alto radio de impacto (fan-out total > 3): el máximo es 2, en `Proveedor de Identidad Northwind` (consumido por `Portal de Reservas` vía I-01 y `Servicio de Reservas` vía I-03) y en `Base de Datos de Reservas` (`Servicio de Reservas` directo vía I-04, `Portal de Reservas` indirecto vía I-02). La topología tiene 4 componentes L2 y 4 integraciones síncronas request-response, sin integraciones asíncronas (docs/05 § 7).

El radio de impacto es pequeño en componentes pero total en flujos: la falla de `Proveedor de Identidad Northwind`, `Servicio de Reservas` o `Base de Datos de Reservas` interrumpe los 3 flujos de usuario (docs/04, Fases 2 a 5), es decir, severidad S1 por criterio de flujos. La única contención documentada es parcial: la caché de claves JWKS en I-03 y la caché Caffeine de disponibilidad (ADR-109), que solo cubre lecturas del Flujo 1.

Los tres componentes coinciden con hallazgos SPOF críticos (C1 `Proveedor de Identidad Northwind`, C2 `Base de Datos de Reservas`) o de degradación (D1, D2 `Servicio de Reservas`) de `analysis/SPOF-2026-10-31.md`; ninguno cruza el umbral de fan-out > 3, así que no aplica el marcador SPOF+Blast. La prioridad de remediación es documentar el comportamiento ante falla de I-02 e I-04 (timeouts, circuit breaker) y el RTO/RPO, hoy `Not documented` en docs/09 § 11.3.

---

## 2. Hallazgos <!-- SECTION: Findings -->

### 2.1 Componentes de Alto Radio de Impacto <!-- SECTION: High-Blast Components -->

_Sin hallazgos en esta corrida._

### 2.2 Componentes Aislados <!-- SECTION: Isolated Components -->

| # | Component | Type | Why Isolated |
|---|---|---|---|
| 1 | `Portal de Reservas` | Web Application | Fan-out 0: ningún componente lo consume (docs/05 § 7). Su falla no se propaga a otros componentes, pero deja sin interfaz los 3 flujos de usuario (SPOF C3). |

### 2.3 Rutas de Cascada — Los 3 Peores Escenarios <!-- SECTION: Cascade Paths -->

#### Escenario 1 — Falla de `Proveedor de Identidad Northwind` (S1, Fail-closed)

La falla corta I-01 e I-03. En I-01 el `Portal de Reservas` redirige al inicio de sesión: sin sesión no hay operación (docs/04, Fase 1). En I-03 el `Servicio de Reservas` valida tokens con caché local de claves JWKS; sin claves disponibles rechaza la solicitud por deny by default (docs/05 § 7, I-03). La caché JWKS contiene la falla mientras sus claves sigan vigentes; su TTL es `Not documented`. Al vencer, los 3 flujos fallan con 401.

```mermaid
flowchart TB
  IDP["Proveedor de Identidad Northwind"]:::cascading
  PORTAL["Portal de Reservas"]:::cascading
  SVC["Servicio de Reservas"]:::contained
  F1["Flujo 1 Consultar disponibilidad"]:::cascading
  F2["Flujo 2 Reservar una sala"]:::cascading
  F3["Flujo 3 Cancelar una reserva"]:::cascading
  IDP -->|I-01 sin sesion| PORTAL
  IDP -->|I-03 cache JWKS absorbe hasta vencer| SVC
  PORTAL --> F1
  PORTAL --> F2
  PORTAL --> F3
  classDef cascading fill:#f8d7da,stroke:#b02a37,color:#000
  classDef contained fill:#d1e7dd,stroke:#146c43,color:#000
```

#### Escenario 2 — Falla de `Base de Datos de Reservas` (S1, Cascading)

La falla corta I-04: el `Servicio de Reservas` responde error de servicio (5xx) en cada solicitud que llega a la base (docs/05 § 7, I-04). Los Flujos 2 y 3 fallan sin contención (Fases 4 y 5). El Flujo 1 sobrevive solo para entradas vigentes de la caché Caffeine; sin entrada vigente, la Fase 3 devuelve 5xx. La conexión `LISTEN` de ADR-109 también cae, y las entradas cacheadas dejan de invalidarse.

```mermaid
flowchart TB
  DB["Base de Datos de Reservas"]:::cascading
  SVC["Servicio de Reservas"]:::cascading
  CACHE["Cache Caffeine de disponibilidad"]:::contained
  PORTAL["Portal de Reservas"]:::cascading
  F1["Flujo 1 Consultar disponibilidad"]:::contained
  F2["Flujo 2 Reservar una sala"]:::cascading
  F3["Flujo 3 Cancelar una reserva"]:::cascading
  DB -->|I-04 error 5xx| SVC
  SVC --> CACHE
  CACHE -->|solo entradas vigentes| F1
  SVC -->|I-02| PORTAL
  PORTAL --> F2
  PORTAL --> F3
  classDef cascading fill:#f8d7da,stroke:#b02a37,color:#000
  classDef contained fill:#d1e7dd,stroke:#146c43,color:#000
```

#### Escenario 3 — Falla de `Servicio de Reservas` (S1, Cascading)

La falla corta I-02: el `Portal de Reservas` pierde la API REST de consulta, reserva y cancelación, y los 3 flujos fallan (docs/05 § 7, I-02). El despliegue con al menos 2 réplicas en zonas distintas contiene la falla de una réplica (docs/09 § 11.1, ADR-005). Un defecto común a ambas réplicas o la falla del ingress no tiene contención documentada; el timeout y el circuit breaker del portal en I-02 son `Not documented`.

```mermaid
flowchart TB
  SVC["Servicio de Reservas"]:::cascading
  REPLICA["Segunda replica en otra zona"]:::contained
  PORTAL["Portal de Reservas"]:::cascading
  F1["Flujo 1 Consultar disponibilidad"]:::cascading
  F2["Flujo 2 Reservar una sala"]:::cascading
  F3["Flujo 3 Cancelar una reserva"]:::cascading
  SVC -.->|falla de una replica| REPLICA
  SVC -->|I-02 falla total| PORTAL
  PORTAL --> F1
  PORTAL --> F2
  PORTAL --> F3
  classDef cascading fill:#f8d7da,stroke:#b02a37,color:#000
  classDef contained fill:#d1e7dd,stroke:#146c43,color:#000
```

### 2.4 MTTR Estimado por Componente <!-- SECTION: MTTR Estimate -->

| # | Component | Failure Type | Estimated MTTR | Source |
|---|---|---|---|---|
| 1 | `Base de Datos de Reservas` | Pérdida o corrupción de datos; base no disponible | [NOT DOCUMENTED] — respaldo diario y PITR de 7 días documentados; RTO y RPO no | docs/09 § 11.3 |
| 2 | `Servicio de Reservas` | Réplica o despliegue fallido | [NOT DOCUMENTED] — método de reversión no documentado | docs/09 § 11.1 |
| 3 | `Portal de Reservas` | Publicación defectuosa en el CDN | [NOT DOCUMENTED] | docs/09 § 11.1 |
| 4 | `Proveedor de Identidad Northwind` | Indisponibilidad del IdP o del endpoint JWKS | [NOT DOCUMENTED] | docs/components/proveedor-de-identidad-northwind.md |

### 2.5 Recomendaciones de Mampara <!-- SECTION: Bulkhead Recommendations -->

_Sin hallazgos en esta corrida._

## 3. Mapa de Calor <!-- SECTION: Heat Map -->

_Sin hallazgos en esta corrida._

## 4. Top 5 Recomendaciones de Remediación <!-- SECTION: Top Recommendations -->

---

## 5. Veredicto <!-- SECTION: Summary Verdict -->

La arquitectura mantiene el radio de impacto acotado en componentes: 4 componentes L2, 4 integraciones (I-01 a I-04), fan-out máximo de 2 y ningún ciclo. El tema de riesgo dominante es la cadena síncrona de I-02 e I-04: `Servicio de Reservas` y `Base de Datos de Reservas` interrumpen los 3 flujos al fallar, con contención solo parcial (caché Caffeine de ADR-109, caché JWKS en I-03, 2 réplicas en zonas distintas). El conjunto mínimo de remediación es documentar timeouts y circuit breaker en I-02 e I-04, el TTL de la caché JWKS y el RTO/RPO en docs/09 § 11.3.

---

## 6. Brechas de Documentación <!-- SECTION: Documentation Gaps -->

- [ ] `[NOT DOCUMENTED]` `Base de Datos de Reservas` — RTO y RPO; MTTR estimado (docs/09-operational-considerations.md § 11.3)
- [ ] `[NOT DOCUMENTED]` `Servicio de Reservas` — Método de reversión del despliegue; MTTR estimado (docs/09-operational-considerations.md § 11.1)
- [ ] `[NOT DOCUMENTED]` `Portal de Reservas` — MTTR ante publicación defectuosa en el CDN (docs/09-operational-considerations.md § 11.1)
- [ ] `[NOT DOCUMENTED]` `Proveedor de Identidad Northwind` — MTTR o SLA de disponibilidad del IdP y del endpoint JWKS (docs/components/proveedor-de-identidad-northwind.md)
- [ ] `[NOT DOCUMENTED]` I-03 (`Servicio de Reservas` → `Proveedor de Identidad Northwind`) — TTL de la caché local de claves JWKS (docs/05-integration-points.md § 7 (I-03) o docs/components/reservas-de-salas-northwind/02-servicio-de-reservas.md)
- [ ] `[NOT DOCUMENTED]` I-02 (`Portal de Reservas` → `Servicio de Reservas`) — Timeout, reintentos y circuit breaker del portal hacia la API (docs/08-scalability-and-performance.md o docs/components/reservas-de-salas-northwind/01-portal-de-reservas.md)
- [ ] `[NOT DOCUMENTED]` I-04 (`Servicio de Reservas` → `Base de Datos de Reservas`) — Timeout de conexión y de consulta, tamaño del pool y circuit breaker (docs/08-scalability-and-performance.md o docs/components/reservas-de-salas-northwind/02-servicio-de-reservas.md)

---

**Fuentes citadas**: `ARCHITECTURE.md`, `docs/04-data-flow-patterns.md`, `docs/05-integration-points.md`, `docs/09-operational-considerations.md`, `docs/components/proveedor-de-identidad-northwind.md`, `adr/ADR-005-kubernetes-container-runtime.md`, `adr/ADR-109-invalidacion-de-la-cache-con-listen-notify.md`, `analysis/SPOF-2026-10-31.md`
