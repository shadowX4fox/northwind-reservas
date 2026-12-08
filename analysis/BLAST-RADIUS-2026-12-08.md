# Análisis de Radio de Impacto — Reservas de Salas Northwind - Autoservicio de reservas de salas de reunión v1.11.1

**Fecha de análisis**: 2026-12-08  
**Fuente de arquitectura**: `ARCHITECTURE.md` v1.11.1 (Status: Released)  
**Analista**: Architecture Analysis Skill

---

## 1. Resumen Ejecutivo <!-- SECTION: Executive Summary -->

El hallazgo de mayor severidad es B1: una caída del `Servidor de Identidad Northwind` corta los 3 flujos de usuario. Sin él no hay inicio de sesión (fase 1) y, al vencer la caché JWKS, el `Servicio de Reservas` rechaza toda solicitud por deny by default (I-03). Es además el SPOF crítico C1.

Los 4 componentes L2 son de alto radio de impacto: 3 en S1 (`Servidor de Identidad Northwind`, `Servicio de Reservas`, `Portal de Reservas`) y 1 en S2 (`Base de Datos de Reservas`). Ningún componente queda aislado. El abanico máximo es 2; ningún SPOF crítico supera un abanico de 3.

Las 4 integraciones (I-01 a I-04) son síncronas request-response, sin cortacircuitos ni tiempos de espera documentados. La única contención documentada es la caché local de claves JWKS de I-03; la caché Caffeine de la fase 3 no documenta servir datos vencidos ante una caída de la base.

Prioridad de remediación: documentar el TTL de la caché JWKS y la vida del token, y definir un fallback de solo lectura para la consulta de disponibilidad. El RTO y el MTTR de los 4 componentes no están documentados (docs/09 § 11.3).

---

## 2. Hallazgos <!-- SECTION: Findings -->

### 2.1 Componentes de Alto Radio de Impacto <!-- SECTION: High-Blast Components -->

| # | Component | Tier | Direct Consumers | Indirect Consumers | Total Blast Fan-out | Cascade Risk | Bulkhead Present |
|---|---|---|---|---|---|---|---|
| B1 ⚡ SPOF+Blast | `Servidor de Identidad Northwind` (SPOF C1) | S1 | `Portal de Reservas` (I-01), `Servicio de Reservas` (I-03) | 0 (el `Portal de Reservas` ya es consumidor directo) | 2 | Fail-closed — sin sesión no hay operación (fase 1); sin claves JWKS el servicio rechaza la solicitud (docs/05 § 7, I-03) | Parcial — caché local de claves JWKS en el `Servicio de Reservas` (docs/05 § 7, I-03); TTL Not documented |
| B2 ⚡ SPOF+Blast | `Base de Datos de Reservas` (SPOF C2) | S2 | `Servicio de Reservas` (I-04) | `Portal de Reservas` (vía I-02) | 2 | Cascading — falla de conexión responde error de servicio (docs/05 § 7, I-04); reserva y cancelación (flujos 2 y 3) quedan indisponibles | No — la caché Caffeine de la fase 3 (ADR-109) no documenta servir disponibilidad con la base caída |
| B3 ⚡ SPOF+Blast | `Servicio de Reservas` (SPOF D1) | S1 | `Portal de Reservas` (I-02) | 0 | 1 | Cascading — I-02 es request-response síncrono; los 3 flujos pasan por la fase 2 (docs/04, Phase Catalog) | No — 2 réplicas en zonas distintas (docs/09 § 11.1, ADR-005) dan redundancia, no mampara; sin cortacircuitos ni timeout documentados en I-02 |
| B4 ⚡ SPOF+Blast | `Portal de Reservas` (SPOF C3) | S1 | Actores (3 de 3 flujos de usuario) | 0 | 0 | Fail-closed — componente de entrada; sin portal los miembros y recepcionistas no ejecutan ningún flujo (docs/05 § 7, Actores) | No — archivos estáticos en el CDN de Plataforma Northwind (ADR-107, docs/09 § 11.1); origen alterno o página de fallback Not documented |

### 2.2 Componentes Aislados <!-- SECTION: Isolated Components -->

_Sin hallazgos en esta corrida._

### 2.3 Rutas de Cascada — Los 3 Peores Escenarios <!-- SECTION: Cascade Paths -->

#### Escenario 1 — Caída del Servidor de Identidad Northwind (B1, SPOF C1)

El `Portal de Reservas` pierde el inicio de sesión OIDC (I-01): ningún usuario nuevo obtiene token. El `Servicio de Reservas` valida tokens con la caché local JWKS (I-03) hasta que vence; luego rechaza toda solicitud. Los 3 flujos caen. La duración de la contención depende del TTL de la caché y de la vida del token, ambos Not documented.

```mermaid
flowchart TB
  IDP["Servidor de Identidad Northwind (falla)"]:::cascading
  PORTAL["Portal de Reservas — sin inicio de sesión (I-01)"]:::cascading
  JWKS["Caché local JWKS del Servicio de Reservas (I-03)"]:::contained
  SVC["Servicio de Reservas — rechaza al vencer la caché"]:::cascading
  FLOWS["Flujos 1, 2 y 3 indisponibles"]:::cascading
  IDP --> PORTAL
  IDP --> JWKS
  JWKS --> SVC
  PORTAL --> FLOWS
  SVC --> FLOWS
  classDef cascading fill:#fde2e2,stroke:#c0392b,color:#000
  classDef contained fill:#e2f5e2,stroke:#27ae60,color:#000
```

#### Escenario 2 — Caída del Servicio de Reservas (B3, SPOF D1)

El `Portal de Reservas` llama al servicio por I-02, síncrono y sin cortacircuitos documentado. Con las 2 réplicas caídas, la consulta, la reserva y la cancelación fallan. La `Base de Datos de Reservas` y el `Servidor de Identidad Northwind` no se ven afectados.

```mermaid
flowchart TB
  SVC["Servicio de Reservas (falla)"]:::cascading
  PORTAL["Portal de Reservas — error en I-02"]:::cascading
  FLOWS["Flujos 1, 2 y 3 indisponibles"]:::cascading
  DB["Base de Datos de Reservas — sin impacto"]:::contained
  IDP["Servidor de Identidad Northwind — sin impacto"]:::contained
  SVC --> PORTAL
  PORTAL --> FLOWS
  SVC -.-> DB
  SVC -.-> IDP
  classDef cascading fill:#fde2e2,stroke:#c0392b,color:#000
  classDef contained fill:#e2f5e2,stroke:#27ae60,color:#000
```

#### Escenario 3 — Caída de la Base de Datos de Reservas (B2, SPOF C2)

El `Servicio de Reservas` responde error de servicio ante la falla de conexión JDBC (I-04). La reserva (fase 4) y la cancelación (fase 5) fallan. La consulta (fase 3) depende de la caché Caffeine; servir entradas vencidas con la base caída no está documentado (ADR-109). La conexión `LISTEN` también se pierde.

```mermaid
flowchart TB
  DB["Base de Datos de Reservas (falla)"]:::cascading
  SVC["Servicio de Reservas — error de servicio (I-04)"]:::cascading
  CACHE["Caché Caffeine — consulta, comportamiento no documentado"]:::contained
  PORTAL["Portal de Reservas — error en I-02"]:::cascading
  FLOWS["Flujos 2 y 3 indisponibles"]:::cascading
  DB --> SVC
  SVC --> CACHE
  SVC --> PORTAL
  PORTAL --> FLOWS
  classDef cascading fill:#fde2e2,stroke:#c0392b,color:#000
  classDef contained fill:#e2f5e2,stroke:#27ae60,color:#000
```

### 2.4 MTTR Estimado por Componente <!-- SECTION: MTTR Estimate -->

| # | Component | Failure Type | Estimated MTTR | Source |
|---|---|---|---|---|
| 1 | `Servidor de Identidad Northwind` | Indisponibilidad del proveedor OIDC | [NOT DOCUMENTED] | docs/09 § 11.3 (RTO y RPO: Not documented) |
| 2 | `Base de Datos de Reservas` | Pérdida de la instancia o restauración desde respaldo (diario, PITR de 7 días) | [NOT DOCUMENTED] | docs/09 § 11.3 (RTO y RPO: Not documented) |
| 3 | `Servicio de Reservas` | Caída de las 2 réplicas | [NOT DOCUMENTED] | docs/09 § 11.1, § 11.3 |
| 4 | `Portal de Reservas` | Origen del CDN no disponible o publicación defectuosa | [NOT DOCUMENTED] | docs/09 § 11.1 (método y reversión: Not documented) |

### 2.5 Recomendaciones de Mampara <!-- SECTION: Bulkhead Recommendations -->

| # | Component | Recommended Pattern | Trade-off | ADR Reference |
|---|---|---|---|---|
| B1 ⚡ SPOF+Blast | `Servidor de Identidad Northwind` (SPOF C1) | timeout + fallback — caché JWKS con TTL documentado y uso de claves vencidas ante error del proveedor (stale-if-error) en I-03 | Una clave revocada sigue aceptada hasta el fin de la ventana stale; no cubre el inicio de sesión de la fase 1 | ADR-002 |
| B2 ⚡ SPOF+Blast | `Base de Datos de Reservas` (SPOF C2) | timeout + fallback — timeout de conexión JDBC en I-04 y respuesta de disponibilidad desde la caché Caffeine marcada como desactualizada | La consulta puede mostrar salas ya ocupadas; reserva y cancelación siguen fail-closed, coherente con ADR-102 | ADR-003, ADR-109 |
| B3 ⚡ SPOF+Blast | `Servicio de Reservas` (SPOF D1) | circuit breaker — timeout y cortacircuitos en el cliente de I-02 del `Portal de Reservas`, con mensaje de servicio degradado | No restaura la operación; reduce reintentos que agravan la carga sobre las 2 réplicas | ADR-001 |
| B4 ⚡ SPOF+Blast | `Portal de Reservas` (SPOF C3) | timeout + fallback — página estática de mantenimiento y origen alterno en el CDN de Plataforma Northwind | Un segundo origen duplica el proceso de publicación; la página de fallback no ejecuta flujos | ADR-107 |

## 3. Mapa de Calor <!-- SECTION: Heat Map -->

```
FAN-OUT  │
HIGH     │                 │                 │                 │                 
         ├─────────────────┼─────────────────┼─────────────────┼─────────────────
HIGH-MID │                 │                 │                 │                 
         ├─────────────────┼─────────────────┼─────────────────┼─────────────────
LOW-MID  │                 │                 │ [B1]            │                 
         ├─────────────────┼─────────────────┼─────────────────┼─────────────────
LOW      │                 │                 │                 │ [B2] [B3] [B4]  
         └─────────────────┴─────────────────┴─────────────────┴─────────────────
           BULKHEADED       LOW-MID          HIGH-MID         CASCADING        
           CASCADE RISK →
```

## 4. Top 5 Recomendaciones de Remediación <!-- SECTION: Top Recommendations -->

**1. Acotar la ventana de supervivencia sin el Servidor de Identidad Northwind (B1)**
Documentar el TTL de la caché JWKS y la vida del token de acceso en I-03, y usar claves en caché ante error del proveedor. Se acepta que una clave revocada siga válida durante esa ventana. Reduce la caída total de los 3 flujos a la pérdida de nuevos inicios de sesión (SPOF C1, STRIDE T8-D).
_Fuente: docs/05-integration-points.md § 7 (I-03); adr/ADR-002_

**2. Cortacircuitos y timeout en I-02 (B3)**
Agregar timeout y circuit breaker al cliente del `Portal de Reservas` hacia el `Servicio de Reservas`, con mensaje de servicio degradado. Se acepta que la operación no continúa; se evitan reintentos que saturan las 2 réplicas (SPOF D1).
_Fuente: docs/05-integration-points.md § 7 (I-02); docs/09-operational-considerations.md § 11.1_

**3. Fallback estático del Portal de Reservas (B4)**
Publicar una página de mantenimiento y un origen alterno en el CDN de Plataforma Northwind. Se acepta un segundo destino de publicación. Reduce el impacto del SPOF C4 sobre los 3 flujos de usuario a un aviso controlado.
_Fuente: docs/09-operational-considerations.md § 11.1; adr/ADR-107_

**4. Consulta de disponibilidad degradada y RTO de la Base de Datos de Reservas (B2)**
Fijar timeout JDBC en I-04, servir la consulta desde la caché Caffeine marcada como desactualizada y documentar RTO y RPO en docs/09 § 11.3. Se acepta disponibilidad vencida en el flujo 1; reserva y cancelación siguen fail-closed (ADR-102). Reduce el SPOF C2 a 2 de 3 flujos con tiempo de recuperación conocido.
_Fuente: docs/05-integration-points.md § 7 (I-04); docs/09-operational-considerations.md § 11.3; adr/ADR-109_

---

## 5. Veredicto <!-- SECTION: Summary Verdict -->

La arquitectura delimita bien la propiedad de datos: solo el `Servicio de Reservas` accede a la `Base de Datos de Reservas` (I-04), y la caché JWKS de I-03 contiene parte de una caída del `Servidor de Identidad Northwind`. El riesgo dominante es una cadena síncrona sin mamparas: los 4 componentes son de alto impacto y 3 son S1. El mínimo de remediación es documentar el TTL JWKS, agregar timeout y circuit breaker en I-02 e I-04, y documentar RTO y MTTR en docs/09 § 11.3.

---

## 6. Brechas de Documentación <!-- SECTION: Documentation Gaps -->

- [ ] `[NOT DOCUMENTED]` `Servidor de Identidad Northwind` — TTL de la caché local JWKS y vida del token de acceso; MTTR (docs/05-integration-points.md § 7 (I-03); docs/07-security-architecture.md; docs/09-operational-considerations.md § 11.3)
- [ ] `[NOT DOCUMENTED]` `Base de Datos de Reservas` — RTO, RPO y MTTR; ubicación de los respaldos; comportamiento de la caché Caffeine con la base caída (docs/09-operational-considerations.md § 11.3; docs/04-data-flow-patterns.md (fase 3); adr/ADR-109)
- [ ] `[NOT DOCUMENTED]` `Servicio de Reservas` — Timeouts y circuit breaker en I-02 e I-04; MTTR (docs/08-scalability-and-performance.md; docs/05-integration-points.md § 7; docs/09-operational-considerations.md § 11.3)
- [ ] `[NOT DOCUMENTED]` `Portal de Reservas` — Origen alterno o página de fallback en el CDN; método de reversión; MTTR (docs/09-operational-considerations.md § 11.1; adr/ADR-107)
- [ ] `[NOT DOCUMENTED]` Fases 1 y 2 de docs/04 — Los Hops nombran `Proveedor de Identidad Northwind` (el sistema L1) en lugar del contenedor canónico `Servidor de Identidad Northwind`; el conteo de flujos por código no los asocia (docs/04-data-flow-patterns.md (Phase Catalog))

---

**Fuentes citadas**: `ARCHITECTURE.md`, `docs/04-data-flow-patterns.md`, `docs/05-integration-points.md`, `docs/09-operational-considerations.md`, `adr/ADR-002-oidc-keycloak-identity.md`, `adr/ADR-005-kubernetes-container-runtime.md`, `adr/ADR-107-publicacion-del-portal-de-reservas-como-archivos-estaticos.md`, `adr/ADR-109-invalidacion-de-la-cache-con-listen-notify.md`, `analysis/SPOF-2026-12-08.md`
