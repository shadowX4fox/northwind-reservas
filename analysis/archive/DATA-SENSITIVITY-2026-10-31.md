# Análisis de Sensibilidad y Flujo de Datos — Reservas de Salas Northwind - Autoservicio de reservas de salas de reunión v1.10.4

**Fecha de análisis**: 2026-10-31  
**Fuente de arquitectura**: `ARCHITECTURE.md` v1.10.4 (Status: Released)  
**Analista**: Architecture Analysis Skill

---

## 1. Resumen Ejecutivo <!-- SECTION: Executive Summary -->

El hallazgo de mayor severidad es G2-01: la `Base de Datos de Reservas` guarda datos personales S1 (reservas del miembro, cancelaciones con motivo y el registro de auditoría) y docs/07 § 9.3 no documenta cifrado en reposo; solo dice que Plataforma Northwind gestiona PostgreSQL 16. G2-02 repite la misma ausencia en los respaldos diarios.

El inventario cubre 7 almacenes: 3 S1 (`Base de Datos de Reservas`, sus respaldos, el almacén de identidades del `Proveedor de Identidad Northwind`), 1 S3 (canal `NOTIFY disponibilidad`), 1 S4 (archivos estáticos en el CDN) y 2 Unknown (caché Caffeine de disponibilidad y logs OpenTelemetry). Hallazgos: 0 G1, 2 G2, 1 G3, 0 G4; los 2 Unknown son G5 y figuran en Brechas de Documentación.

El cifrado en tránsito está documentado en los tramos externos: TLS 1.2+ hasta el ingress (I-02), HTTPS hacia el `Proveedor de Identidad Northwind` (I-01, I-03) y JDBC con TLS (I-04). El tramo ingress → `Servicio de Reservas` no tiene cifrado documentado. G3-01 registra que los respaldos conservan datos purgados hasta 30 días más allá del límite de 24 meses de ADR-106.

Prioridad de remediación: documentar o activar el cifrado en reposo de la `Base de Datos de Reservas` y de sus respaldos (G2-01, G2-02) y registrar la ubicación de los respaldos.

---

## 2. Inventario de Datos <!-- SECTION: Data Inventory -->

| # | Store / Queue / Cache | Type | Sensitivity Tier | Tags | Contains (examples) | Encryption at Rest | Encryption in Transit | Retention Policy | Source |
|---|---|---|---|---|---|---|---|---|---|
| 1 | `Base de Datos de Reservas` | relational DB (PostgreSQL 16) | S1 | — | reservas del miembro (dueño, sala, sede, franja), cancelación y motivo, registro de auditoría de cancelaciones (quién, cuándo) | Not Documented | Documented (JDBC con TLS, I-04) | 24 meses, purga programada (ADR-106) | docs/07-security-architecture.md § 9.2, § 9.3, § 9.4; docs/09-operational-considerations.md § 11.4 |
| 2 | Respaldos de la `Base de Datos de Reservas` | object store (respaldo diario y PITR) | S1 | — | copia diaria de reservas y registro de auditoría, incluidos datos ya purgados | Not Documented | Not Documented | 30 días; PITR de 7 días | docs/09-operational-considerations.md § 11.3; docs/07-security-architecture.md § 9.3, § 9.4 |
| 3 | Almacén de identidades del `Proveedor de Identidad Northwind` (Keycloak 25) | almacén de identidades | S1 | — | credenciales de miembros y recepcionistas, rol `recepcion`, atributo `sede`, estado de la cuenta | Not Documented | Documented (HTTPS, I-01 e I-03) | [NOT DOCUMENTED] | docs/07-security-architecture.md § 9.3; docs/05-integration-points.md § 7 |
| 4 | Caché Caffeine de disponibilidad (en proceso, `Servicio de Reservas`) | cache | Unknown | — | disponibilidad por sede y fecha; campos de la entrada: Not documented | Not Documented | None (memoria de la JVM, sin tramo de red) | [NOT DOCUMENTED] (invalidación por `NOTIFY`, ADR-109) | docs/05-integration-points.md § 7 (I-04); adr/ADR-109 |
| 5 | Canal `NOTIFY disponibilidad` (PostgreSQL LISTEN/NOTIFY) | message queue | S3 | — | sede, fecha | Not Documented (mensaje transitorio) | Not Documented (conexión `LISTEN` fuera del pool) | [NOT DOCUMENTED] | docs/05-integration-points.md § 7; adr/ADR-109 |
| 6 | Logs, trazas y métricas hacia el `Colector OpenTelemetry de Plataforma Northwind` | log | Unknown | — | `trace_id`, `span_id`, `service.name`, nivel; "sin tokens ni datos personales completos" | Not Documented | Not Documented | [NOT DOCUMENTED] | docs/09-operational-considerations.md § 11.2; docs/07-security-architecture.md § 9.5; adr/ADR-004 |
| 7 | Archivos estáticos del `Portal de Reservas` en el CDN de Plataforma Northwind | object store | S4 | — | JavaScript, HTML y recursos de la SPA React 18 | Not Documented | Not Documented | [NOT DOCUMENTED] | docs/09-operational-considerations.md § 11.1; adr/ADR-107 |

## 3. Mapa de Flujos de Datos Sensibles <!-- SECTION: Sensitive Data Flow Map -->

| # | Flow | Step | From | To | Protocol | Carries Sensitive Data? | Encryption in Transit | Gap |
|---|---|---|---|---|---|---|---|---|
| 1 | Flujo 1 — Consultar disponibilidad | 1 | `Portal de Reservas` | `Proveedor de Identidad Northwind` | HTTPS/JSON, OIDC con PKCE (I-01) | Sí: credenciales y tokens (S1) | Documented (HTTPS) | None |
| 2 | Flujo 1 — Consultar disponibilidad | 2 | `Portal de Reservas` | `Servicio de Reservas` | HTTPS/JSON con `Authorization: Bearer` (I-02) | Sí: token de acceso con rol y `sede` | Documented hasta el ingress (TLS 1.2+); tramo ingress → pod Not documented | None |
| 3 | Flujo 1 — Consultar disponibilidad | 3 | `Servicio de Reservas` | `Proveedor de Identidad Northwind` | HTTPS, endpoint JWKS (I-03) | No: claves públicas | Documented (HTTPS con verificación del certificado) | None |
| 4 | Flujo 1 — Consultar disponibilidad | 4 | `Servicio de Reservas` | Caché Caffeine de disponibilidad | en proceso (memoria de la JVM) | Not documented | None (sin tramo de red) | G5 |
| 5 | Flujo 1 — Consultar disponibilidad | 5 | `Servicio de Reservas` | `Base de Datos de Reservas` | JDBC/SQL con TLS (I-04), lectura ante fallo de caché | Not documented: campos devueltos de las reservas | Documented (TLS) | None |
| 6 | Flujo 2 — Reservar una sala | 1 | `Portal de Reservas` | `Servicio de Reservas` | HTTPS/JSON con Bearer e `Idempotency-Key` (I-02) | Sí: token del miembro y datos de la reserva | Documented hasta el ingress (TLS 1.2+); tramo ingress → pod Not documented | None |
| 7 | Flujo 2 — Reservar una sala | 2 | `Servicio de Reservas` | `Proveedor de Identidad Northwind` | HTTPS, endpoint JWKS (I-03) | No: claves públicas | Documented (HTTPS) | None |
| 8 | Flujo 2 — Reservar una sala | 3 | `Servicio de Reservas` | `Base de Datos de Reservas` | JDBC/SQL con TLS (I-04), INSERT de la reserva | Sí: reserva vinculada al miembro (S1) | Documented (TLS) | G2 |
| 9 | Flujo 2 — Reservar una sala | 4 | `Servicio de Reservas` | Canal `NOTIFY disponibilidad` | PostgreSQL LISTEN/NOTIFY | No: sede y fecha | Not documented | None |
| 10 | Flujo 3 — Cancelar una reserva | 1 | `Portal de Reservas` | `Servicio de Reservas` | HTTPS/JSON con Bearer (I-02) | Sí: token con rol `recepcion` y `sede`, motivo de cancelación | Documented hasta el ingress (TLS 1.2+); tramo ingress → pod Not documented | None |
| 11 | Flujo 3 — Cancelar una reserva | 2 | `Servicio de Reservas` | `Proveedor de Identidad Northwind` | HTTPS, endpoint JWKS (I-03) | No: claves públicas | Documented (HTTPS) | None |
| 12 | Flujo 3 — Cancelar una reserva | 3 | `Servicio de Reservas` | `Base de Datos de Reservas` | JDBC/SQL con TLS (I-04), cancelación y auditoría en una transacción | Sí: dueño de la reserva, quién canceló, cuándo y motivo (S1) | Documented (TLS) | G2 |
| 13 | Flujo 3 — Cancelar una reserva | 4 | `Servicio de Reservas` | Canal `NOTIFY disponibilidad` | PostgreSQL LISTEN/NOTIFY | No: sede y fecha | Not documented | None |
| 14 | Respaldo diario (docs/09 § 11.3) | 1 | `Base de Datos de Reservas` | Respaldos de la `Base de Datos de Reservas` | Not documented (respaldo gestionado por Plataforma Northwind) | Sí: reservas y auditoría completas (S1) | Not documented | G2, G3 |

## 4. Diagramas de Flujos Sensibles <!-- SECTION: Sensitive Flow Diagrams -->

### Flujo 2 — Reservar una sala

El `Servicio de Reservas` escribe la reserva S1 por JDBC con TLS (I-04). El tramo ingress → pod no tiene cifrado documentado; el destino carece de cifrado en reposo documentado (G2-01).

```mermaid
sequenceDiagram
  participant N as Portal de Reservas (navegador)
  participant G as Ingress del clúster (TLS 1.2+)
  participant S as Servicio de Reservas
  participant K as Proveedor de Identidad Northwind (JWKS)
  participant D as Base de Datos de Reservas (S1)
  N->>G: POST reserva + Bearer + Idempotency-Key (HTTPS, cifrado)
  G->>S: Reenvío interno (cifrado Not documented)
  S->>K: GET JWKS si la caché venció (HTTPS, cifrado)
  K-->>S: Claves públicas (HTTPS, cifrado)
  S->>D: INSERT reserva (JDBC con TLS, cifrado)
  D-->>S: OK o rechazo por exclusión (JDBC con TLS)
  S-->>N: 201 Created (HTTPS, cifrado)
```

### Flujo 3 — Cancelar una reserva

La cancelación y el registro de auditoría (quién, cuándo, motivo) viajan en una transacción JDBC con TLS (I-04) y quedan en un almacén S1 sin cifrado en reposo documentado (G2-01).

```mermaid
sequenceDiagram
  participant N as Portal de Reservas (navegador)
  participant G as Ingress del clúster (TLS 1.2+)
  participant S as Servicio de Reservas
  participant D as Base de Datos de Reservas (S1)
  N->>G: Cancelar reserva + Bearer con rol y sede (HTTPS, cifrado)
  G->>S: Reenvío interno (cifrado Not documented)
  S->>D: UPDATE reserva + INSERT auditoría con motivo (JDBC con TLS, cifrado)
  D-->>S: COMMIT (JDBC con TLS)
  S->>D: NOTIFY disponibilidad con sede y fecha (cifrado Not documented)
  S-->>N: Respuesta (HTTPS, cifrado)
```

### Flujo 1 — Consultar disponibilidad (con inicio de sesión)

Las credenciales viajan solo hacia el `Proveedor de Identidad Northwind` por HTTPS (I-01); el token queda en memoria del navegador (ADR-104). La lectura de la base solo ocurre ante fallo de la caché Caffeine.

```mermaid
sequenceDiagram
  participant N as Portal de Reservas (navegador)
  participant K as Proveedor de Identidad Northwind
  participant G as Ingress del clúster (TLS 1.2+)
  participant S as Servicio de Reservas
  participant D as Base de Datos de Reservas (S1)
  N->>K: Código de autorización OIDC con PKCE (HTTPS, cifrado)
  K-->>N: Tokens solo en memoria (HTTPS, cifrado)
  N->>G: GET disponibilidad + Bearer (HTTPS, cifrado)
  G->>S: Reenvío interno (cifrado Not documented)
  S->>D: SELECT salas y reservas ante fallo de caché (JDBC con TLS, cifrado)
  D-->>S: Filas (JDBC con TLS)
  S-->>N: Disponibilidad (HTTPS, cifrado)
```

## 5. Brechas de Cifrado (G1 + G2) <!-- SECTION: Encryption Gaps -->

| # | Gap | Data Store / Flow | Sensitivity | Protocol / Storage | Missing Control | Source |
|---|---|---|---|---|---|---|
| G2-01 | G2 | `Base de Datos de Reservas` | S1 | PostgreSQL 16 gestionado por Plataforma Northwind | Cifrado en reposo (TDE o cifrado de volumen) no documentado; registro de accesos no documentado | docs/07-security-architecture.md § 9.3 (Datos) |
| G2-02 | G2 | Respaldos de la `Base de Datos de Reservas` | S1 | Respaldo diario y PITR de 7 días; ubicación Not documented | Cifrado en reposo y ubicación de los respaldos no documentados | docs/09-operational-considerations.md § 11.3 |

## 6. Brechas de Retención (G3) <!-- SECTION: Retention Gaps -->

| # | Data Store | Documented Retention | Retention Limit | Overage | Source |
|---|---|---|---|---|---|
| G3-01 | Respaldos de la `Base de Datos de Reservas` | 30 días por respaldo; conserva datos ya purgados | 24 meses (ley de protección de datos personales aplicable, ADR-106) | Hasta 30 días sobre 24 meses; ADR-106 lo registra como costo aceptado | docs/07-security-architecture.md § 9.4; docs/09-operational-considerations.md § 11.3 |

## 7. Mapa de Calor de Sensibilidad <!-- SECTION: Heat Map -->

```
SENSITIVITY     │
S1 - RESTRICTED │                          │ [G2-01] [G2-02] [G3-01]  │                          
                ├──────────────────────────┼──────────────────────────┼──────────────────────────
MID             │                          │                          │                          
                ├──────────────────────────┼──────────────────────────┼──────────────────────────
S4 - PUBLIC     │                          │                          │                          
                └──────────────────────────┴──────────────────────────┴──────────────────────────
                  FULL                      MID                       NONE                      
                  CONTROL COVERAGE →
```

## 8. Top 5 Recomendaciones de Protección del Dato <!-- SECTION: Recommendations -->

**1. Documentar o activar el cifrado en reposo de la Base de Datos de Reservas (G2-01)**
Confirmar con Plataforma Northwind el cifrado de volumen o TDE de PostgreSQL 16 con llaves gestionadas (KMS) y registrarlo en docs/07 § 9.3; activar `pgaudit` o el registro de accesos del servicio gestionado. Costo aceptado: gestión de llaves a cargo de la plataforma. Reduce la exposición de datos personales ante robo de disco o instantánea (STRIDE T10-T).
_Fuente: docs/07-security-architecture.md § 9.3_

**2. Cifrar los respaldos y registrar su ubicación (G2-02)**
Exigir cifrado en reposo de los respaldos diarios y del PITR de 7 días, con las mismas llaves de G2-01, y documentar ubicación y acceso en docs/09 § 11.3. Costo aceptado: dependencia de la gestión de llaves para restaurar. Reduce la exposición de datos purgados retenidos (STRIDE T12-I).
_Fuente: docs/09-operational-considerations.md § 11.3_

**3. Acotar el exceso de retención de los respaldos frente al límite de 24 meses (G3-01)**
Mantener la excepción de ADR-106 solo si la ley aplicable admite el desfase de 30 días; si no, reducir la retención de respaldos o ejecutar la purga 30 días antes del vencimiento de 24 meses. Documentar el calendario de la purga en docs/09 § 11.4. Costo aceptado: ventana de recuperación menor. Reduce el riesgo de incumplimiento de protección de datos.
_Fuente: docs/07-security-architecture.md § 9.4; adr/ADR-106_

---

## 9. Veredicto de Protección del Dato <!-- SECTION: Summary Verdict -->

La arquitectura protege bien el tránsito: TLS 1.2+ en el ingress, HTTPS en I-01 e I-03, JDBC con TLS en I-04 y tokens solo en memoria del navegador (ADR-104); la retención de 24 meses con purga y auditoría tiene decisión propia (ADR-106). El riesgo dominante es el almacenamiento S1 sin cifrado en reposo documentado en la `Base de Datos de Reservas` y sus respaldos. El conjunto mínimo de remediación: G2-01 y G2-02, más clasificar la caché Caffeine y los logs OpenTelemetry (hoy Unknown).

---

## 10. Brechas de Documentación <!-- SECTION: Documentation Gaps -->

- [ ] `[NOT DOCUMENTED]` `Base de Datos de Reservas` — Cifrado en reposo y registro de accesos (docs/07-security-architecture.md § 9.3; docs/components/reservas-de-salas-northwind/03-base-de-datos-de-reservas.md)
- [ ] `[NOT DOCUMENTED]` `Base de Datos de Reservas` — Dónde residen el nombre y el correo del miembro (tabla o solo el token) (docs/components/reservas-de-salas-northwind/03-base-de-datos-de-reservas.md (Gestión de Datos))
- [ ] `[NOT DOCUMENTED]` Respaldos de la `Base de Datos de Reservas` — Ubicación, cifrado en reposo y cifrado en tránsito (docs/09-operational-considerations.md § 11.3)
- [ ] `[NOT DOCUMENTED]` Almacén de identidades del `Proveedor de Identidad Northwind` — Cifrado en reposo y retención de cuentas dadas de baja (docs/components/proveedor-de-identidad-northwind.md)
- [ ] `[NOT DOCUMENTED]` Caché Caffeine de disponibilidad — Clasificación (G5), campos de la entrada y TTL (docs/components/reservas-de-salas-northwind/02-servicio-de-reservas.md (Gestión de Datos); adr/ADR-109)
- [ ] `[NOT DOCUMENTED]` Canal `NOTIFY disponibilidad` — TLS de la conexión `LISTEN` fuera del pool (docs/05-integration-points.md § 7 (I-04))
- [ ] `[NOT DOCUMENTED]` Logs y trazas hacia el `Colector OpenTelemetry de Plataforma Northwind` — Clasificación (G5), qué datos personales parciales contienen y su enmascaramiento, cifrado del envío y retención (docs/09-operational-considerations.md § 11.2; docs/07-security-architecture.md § 9.5)
- [ ] `[NOT DOCUMENTED]` Archivos estáticos del `Portal de Reservas` en el CDN — Cifrado en tránsito navegador → CDN, cifrado en reposo y retención (S4, sin control exigido) (docs/07-security-architecture.md § 9.3; adr/ADR-107)
- [ ] `[NOT DOCUMENTED]` I-02 tramo ingress → `Servicio de Reservas` — Cifrado del tramo interno después del ingress (docs/07-security-architecture.md § 9.3; docs/05-integration-points.md § 7)
- [ ] `[NOT DOCUMENTED]` Flujo 1 — Consultar disponibilidad — Campos devueltos de las reservas (si incluyen al dueño) (docs/04-data-flow-patterns.md (Flujo 1); contrato OpenAPI 3.1)
- [ ] `[NOT DOCUMENTED]` Purga de 24 meses — Calendario de la purga (docs/09-operational-considerations.md § 11.4)
- [ ] `[NOT DOCUMENTED]` Clasificación de datos — Tabla de clasificación por almacén (S1–S4) (docs/07-security-architecture.md § 9.3)

---

**Fuentes citadas**: `ARCHITECTURE.md`, `docs/07-security-architecture.md`, `docs/05-integration-points.md`, `docs/09-operational-considerations.md`, `docs/04-data-flow-patterns.md`, `adr/ADR-003`, `adr/ADR-004`, `adr/ADR-104`, `adr/ADR-106`, `adr/ADR-107`, `adr/ADR-109`
