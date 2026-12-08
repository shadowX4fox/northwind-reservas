# Análisis de Radio de Impacto — Reservas de Salas Northwind - Autoservicio de reservas de salas de reunión v1.11.1

**Fecha de análisis**: 2026-12-08  
**Fuente de arquitectura**: `ARCHITECTURE.md` v1.11.1 (Status: Released)  
**Analista**: Architecture Analysis Skill

---

## 1. Resumen Ejecutivo <!-- SECTION: Executive Summary -->

Los 4 contenedores L2 reciben tier S1: cada uno corta los 3 flujos de usuario de docs/04 (consultar, reservar, cancelar). Ninguno supera un fan-out total de 3; el máximo es 2 (`Base de Datos de Reservas` y `Servidor de Identidad Northwind`). El radio de impacto viene de la cadena síncrona I-01…I-04, no del número de dependientes.

El hallazgo de mayor severidad es B1, `Base de Datos de Reservas`: la caída de I-04 devuelve 5xx en las fases 3, 4 y 5, y la caché Caffeine (ADR-109) solo cubre consultas del Flujo 1 con entrada vigente. B2, `Servidor de Identidad Northwind`, aplica deny by default en I-03 y bloquea el inicio de sesión de la fase 1; la caché local de claves JWKS es su única contención.

Ningún componente tiene mampara completa documentada: no hay circuit breaker, timeout ni fallback en I-02 ni en I-04, y RTO, RPO y MTTR figuran como Not documented en docs/09 § 11.3. Ningún SPOF crítico (C1 `Servicio de Reservas`, C2 `Portal de Reservas`) tiene fan-out mayor que 3, pero ambos son S1 por cubrir el 100 % de los flujos.

Prioridad de remediación: servir disponibilidad desde la caché Caffeine ante falla de la `Base de Datos de Reservas` (B1) y documentar la vigencia de la caché JWKS ante caída del `Servidor de Identidad Northwind` (B2).

---

## 2. Hallazgos <!-- SECTION: Findings -->

### 2.1 Componentes de Alto Radio de Impacto <!-- SECTION: High-Blast Components -->

| # | Component | Tier | Direct Consumers | Indirect Consumers | Total Blast Fan-out | Cascade Risk | Bulkhead Present |
|---|---|---|---|---|---|---|---|
| B1 ⚡ SPOF+Blast | `Base de Datos de Reservas` (SPOF C2, O2) | S1 | 1 — `Servicio de Reservas` (I-04) | 1 — `Portal de Reservas` (I-02) | 2 | Cascading | Parcial — la caché Caffeine sirve el Flujo 1 solo con entrada vigente (ADR-109); fases 3–5 responden 5xx (docs/05 § 7 I-04; docs/04 Phase Catalog) |
| B2 ⚡ SPOF+Blast | `Servidor de Identidad Northwind` (SPOF C1) | S1 | 2 — `Portal de Reservas` (I-01), `Servicio de Reservas` (I-03) | 0 | 2 | Fail-closed | Parcial — caché local de claves JWKS en el `Servicio de Reservas` (I-03); sin claves rechaza toda solicitud, y la fase 1 queda sin sesión (docs/05 § 7; ADR-002) |
| B3 ⚡ SPOF+Blast | `Servicio de Reservas` (SPOF D1) | S1 | 1 — `Portal de Reservas` (I-02) | 0 | 1 | Cascading | No — 2 réplicas en zonas distintas (docs/09 § 11.1, ADR-005) dan redundancia, no mampara; I-02 no documenta timeout ni fallback |
| B4 ⚡ SPOF+Blast | `Portal de Reservas` (SPOF C4) | S1 | Actores (3 de 3 flujos de usuario) | 0 | 0 | Cascading | No — archivos estáticos en el CDN de Plataforma Northwind (ADR-107); origen alterno o página de respaldo: Not documented |

### 2.2 Componentes Aislados <!-- SECTION: Isolated Components -->

_Sin hallazgos en esta corrida._

### 2.3 Rutas de Cascada — Los 3 Peores Escenarios <!-- SECTION: Cascade Paths -->

#### Escenario 1 — Falla de la `Base de Datos de Reservas` (B1)

La conexión JDBC de I-04 falla y el `Servicio de Reservas` responde error de servicio. Las fases 4 y 5 fallan: los Flujos 2 y 3 quedan fuera de servicio. La fase 3 responde solo desde la caché Caffeine con entrada vigente; sin entrada, 5xx. La conexión `LISTEN` de cada réplica cae y la invalidación de ADR-109 se detiene.

```mermaid
flowchart TB
  DB["Base de Datos de Reservas — falla"]:::cascading
  SVC["Servicio de Reservas — 5xx en fases 4 y 5 (I-04)"]:::cascading
  CACHE["caché Caffeine — entradas vigentes del Flujo 1"]:::contained
  PORTAL["Portal de Reservas — error al usuario (I-02)"]:::cascading
  F1["Flujo 1 — Consultar disponibilidad (parcial)"]:::contained
  F2["Flujo 2 — Reservar una sala"]:::cascading
  F3["Flujo 3 — Cancelar una reserva"]:::cascading
  DB --> SVC
  SVC --> CACHE
  CACHE --> F1
  SVC --> PORTAL
  PORTAL --> F2
  PORTAL --> F3
  classDef cascading fill:#f8d7da,stroke:#c0392b,color:#000
  classDef contained fill:#d4edda,stroke:#27ae60,color:#000
```

#### Escenario 2 — Falla del `Servidor de Identidad Northwind` (B2)

El `Portal de Reservas` no completa el flujo OIDC con PKCE de I-01: sin sesión no hay operación (fase 1). El `Servicio de Reservas` valida tokens vigentes mientras conserve las claves JWKS en caché; sin claves, rechaza toda solicitud por deny by default (I-03, ADR-002). La vigencia de esa caché es Not documented.

```mermaid
flowchart TB
  IDP["Servidor de Identidad Northwind — falla"]:::cascading
  PORTAL["Portal de Reservas — sin inicio de sesión (I-01)"]:::cascading
  JWKS["caché local JWKS del Servicio de Reservas"]:::contained
  SVC["Servicio de Reservas — 401 sin claves (I-03)"]:::cascading
  F123["Flujos 1, 2 y 3 — usuarios nuevos sin sesión"]:::cascading
  FV["Flujos 1, 2 y 3 — sesiones vigentes con claves en caché"]:::contained
  IDP --> PORTAL
  IDP --> JWKS
  JWKS --> FV
  JWKS --> SVC
  PORTAL --> F123
  SVC --> F123
  classDef cascading fill:#f8d7da,stroke:#c0392b,color:#000
  classDef contained fill:#d4edda,stroke:#27ae60,color:#000
```

#### Escenario 3 — Falla del `Servicio de Reservas` (B3)

Con las 2 réplicas caídas, I-02 deja de responder y el `Portal de Reservas` no consulta, reserva ni cancela. No hay timeout, circuit breaker ni página de respaldo documentados en I-02. El inicio de sesión de I-01 sigue operativo, pero no habilita ninguna operación.

```mermaid
flowchart TB
  SVC["Servicio de Reservas — 2 réplicas caídas"]:::cascading
  PORTAL["Portal de Reservas — sin respuesta en I-02"]:::cascading
  IDP["Servidor de Identidad Northwind — inicio de sesión operativo (I-01)"]:::contained
  F1["Flujo 1 — Consultar disponibilidad"]:::cascading
  F2["Flujo 2 — Reservar una sala"]:::cascading
  F3["Flujo 3 — Cancelar una reserva"]:::cascading
  SVC --> PORTAL
  PORTAL --> F1
  PORTAL --> F2
  PORTAL --> F3
  PORTAL -.-> IDP
  classDef cascading fill:#f8d7da,stroke:#c0392b,color:#000
  classDef contained fill:#d4edda,stroke:#27ae60,color:#000
```

### 2.4 MTTR Estimado por Componente <!-- SECTION: MTTR Estimate -->

| # | Component | Failure Type | Estimated MTTR | Source |
|---|---|---|---|---|
| 1 | `Base de Datos de Reservas` | Indisponibilidad o pérdida de datos; respaldo diario y PITR de 7 días | [NOT DOCUMENTED] | docs/09 § 11.3 (RTO y RPO: Not documented) |
| 2 | `Servidor de Identidad Northwind` | Indisponibilidad de inicio de sesión y JWKS | [NOT DOCUMENTED] | docs/09 § 11 (sin entrada para el proveedor) |
| 3 | `Servicio de Reservas` | Caída de las 2 réplicas | [NOT DOCUMENTED] | docs/09 § 11.1 (reversión: Not documented) |
| 4 | `Portal de Reservas` | Indisponibilidad del CDN o publicación defectuosa | [NOT DOCUMENTED] | docs/09 § 11.1 (reversión: Not documented) |

### 2.5 Recomendaciones de Mampara <!-- SECTION: Bulkhead Recommendations -->

| # | Component | Recommended Pattern | Trade-off | ADR Reference |
|---|---|---|---|---|
| B1 ⚡ SPOF+Blast | `Base de Datos de Reservas` (SPOF C2, O2) | timeout + fallback — timeout JDBC en I-04 y respuesta de disponibilidad desde la caché Caffeine marcada como desactualizada | El Flujo 1 muestra disponibilidad posiblemente vencida; reservas y cancelaciones siguen fallando cerradas, como exige ADR-102 | ADR-109, ADR-003; nueva ADR para el modo degradado |
| B2 ⚡ SPOF+Blast | `Servidor de Identidad Northwind` (SPOF C1) | timeout + fallback — conservar las últimas claves JWKS válidas durante la caída, con vigencia máxima documentada | Una clave rotada o revocada se acepta hasta que vence la vigencia de la caché | ADR-002 |
| B3 ⚡ SPOF+Blast | `Servicio de Reservas` (SPOF D1) | circuit breaker — timeout y circuit breaker en el cliente REST del `Portal de Reservas` (I-02), con mensaje de servicio no disponible | No evita la pérdida de los 3 flujos; acota la espera del usuario y la carga de reintentos sobre las réplicas | ADR-001, ADR-005 |
| B4 ⚡ SPOF+Blast | `Portal de Reservas` (SPOF C4) | timeout + fallback — página estática de mantenimiento y origen alterno en el CDN de Plataforma Northwind | Costo y operación de un segundo origen; la página de respaldo no habilita operaciones | ADR-107 |

## 3. Mapa de Calor <!-- SECTION: Heat Map -->

```
FAN-OUT  │
HIGH     │             │             │             │             
         ├─────────────┼─────────────┼─────────────┼─────────────
HIGH-MID │             │             │             │             
         ├─────────────┼─────────────┼─────────────┼─────────────
LOW-MID  │             │             │ [B2]        │             
         ├─────────────┼─────────────┼─────────────┼─────────────
LOW      │             │             │ [B1]        │ [B3] [B4]   
         └─────────────┴─────────────┴─────────────┴─────────────
           BULKHEADED   LOW-MID      HIGH-MID     CASCADING    
           CASCADE RISK →
```

## 4. Top 5 Recomendaciones de Remediación <!-- SECTION: Top Recommendations -->

**1. Modo degradado de lectura ante falla de la `Base de Datos de Reservas` (B1)**
Configurar timeout de consulta JDBC en I-04 y, ante falla, servir el Flujo 1 desde la caché Caffeine con un indicador de dato desactualizado. Reservas y cancelaciones siguen rechazadas: la restricción de exclusión de ADR-102 vive en la base. Reduce la pérdida de 3 a 2 flujos; acepta disponibilidad vencida durante la caída.
_Fuente: docs/05 § 7 (I-04); docs/04 Phase Catalog fase 3; adr/ADR-109_

**2. Vigencia documentada de la caché JWKS ante caída del `Servidor de Identidad Northwind` (B2)**
Documentar en I-03 la vigencia de la caché de claves y conservar las últimas claves válidas mientras el proveedor no responda. Las sesiones vigentes continúan; los inicios de sesión nuevos siguen bloqueados. Acepta que una clave rotada siga válida hasta esa vigencia.
_Fuente: docs/05 § 7 (I-03); adr/ADR-002_

**3. Timeout y circuit breaker en I-02 (B3)**
Agregar timeout y circuit breaker en el cliente REST del `Portal de Reservas` hacia el `Servicio de Reservas`, con mensaje de servicio no disponible. Acota la espera del usuario y evita reintentos en cascada sobre las 2 réplicas; no recupera los flujos.
_Fuente: docs/05 § 7 (I-02); docs/09 § 11.1; adr/ADR-001_

**4. Respaldo estático del `Portal de Reservas` en el CDN (B4)**
Publicar una página de mantenimiento y un origen alterno en el CDN de Plataforma Northwind, y documentar la reversión de la publicación en docs/09 § 11.1. Acepta el costo de un segundo origen; reduce el tiempo sin respuesta ante una publicación defectuosa.
_Fuente: docs/09 § 11.1; adr/ADR-107_

---

## 5. Veredicto <!-- SECTION: Summary Verdict -->

La arquitectura acota el radio por diseño: 4 integraciones, sin ciclos, fan-out total máximo de 2, una sola base con dueño único (ADR-101) y 2 réplicas del `Servicio de Reservas` en zonas distintas. El riesgo dominante es la cadena síncrona sin mamparas: cualquiera de los 4 componentes corta los 3 flujos de usuario. El conjunto mínimo es B1 (lectura degradada desde Caffeine), B2 (vigencia de la caché JWKS) y documentar RTO, RPO y MTTR en docs/09 § 11.3.

---

## 6. Brechas de Documentación <!-- SECTION: Documentation Gaps -->

- [ ] `[NOT DOCUMENTED]` `Base de Datos de Reservas` — RTO, RPO y MTTR (docs/09-operational-considerations.md § 11.3)
- [ ] `[NOT DOCUMENTED]` `Servidor de Identidad Northwind` — MTTR y vigencia de la caché local de claves JWKS ante caída (docs/09-operational-considerations.md § 11; docs/05-integration-points.md § 7 (I-03))
- [ ] `[NOT DOCUMENTED]` `Servicio de Reservas` — MTTR, método de reversión y timeout o circuit breaker en I-02 e I-04 (docs/09-operational-considerations.md § 11.1; docs/05-integration-points.md § 7; docs/08-scalability-and-performance.md)
- [ ] `[NOT DOCUMENTED]` `Portal de Reservas` — MTTR, origen alterno o página de respaldo en el CDN y método de reversión (docs/09-operational-considerations.md § 11.1; adr/ADR-107)
- [ ] `[NOT DOCUMENTED]` caché Caffeine del `Servicio de Reservas` — comportamiento ante falla de la `Base de Datos de Reservas` (servir entradas vencidas o 5xx) (docs/04-data-flow-patterns.md Phase Catalog fase 3; docs/components/reservas-de-salas-northwind/02-servicio-de-reservas.md)
- [ ] `[NOT DOCUMENTED]` Nombre del proveedor de identidad en fases — las fases 1 y 2 y la prosa de I-01 e I-03 nombran `Proveedor de Identidad Northwind` (sistema L1) en lugar del contenedor `Servidor de Identidad Northwind`; la tabla Flow reach no lo asigna a ningún flujo (docs/04-data-flow-patterns.md Phase Catalog; docs/05-integration-points.md § 7)

---

**Fuentes citadas**: `ARCHITECTURE.md`, `docs/04-data-flow-patterns.md`, `docs/05-integration-points.md`, `docs/09-operational-considerations.md`, `adr/ADR-002`, `adr/ADR-005`, `adr/ADR-101`, `adr/ADR-102`, `adr/ADR-107`, `adr/ADR-109`, `analysis/SPOF-2026-12-08.md`
