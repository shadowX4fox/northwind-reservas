# Análisis de Sensibilidad y Flujo de Datos — Reservas de Salas Northwind - Autoservicio de reservas de salas de reunión v1.11.1

**Fecha de análisis**: 2026-12-08  
**Fuente de arquitectura**: `ARCHITECTURE.md` v1.11.1 (Status: Released)  
**Analista**: Architecture Analysis Skill

---

## 1. Resumen Ejecutivo <!-- SECTION: Executive Summary -->

La brecha de mayor severidad es G2-02: el almacén de cuentas del `Servidor de Identidad Northwind` (Keycloak 25) guarda nombre, correo y secretos TOTP sin cifrado en reposo documentado ni retención (TDR-005, Open). G2-01 repite la ausencia de cifrado en reposo documentado para la `Base de Datos de Reservas` (PostgreSQL 16) y sus respaldos de 30 días.

El inventario registra 7 almacenes: 4 S1, 1 S3 y 2 Unknown. Los 3 flujos de docs/04 tocan almacenes S1 y viajan cifrados en sus 4 integraciones: HTTPS en I-01 e I-03, TLS 1.2 o superior re-cifrado en I-02, JDBC con TLS en I-04. No hay G1 ni G4: el cruce hacia el `Servidor de Identidad Northwind` lo autoriza ADR-002 y la telemetría hacia el colector de Plataforma Northwind lo autoriza ADR-004.

Hallazgos: 2 críticos (G2-01, G2-02) y 1 alto (G3-01: los respaldos diarios conservan datos purgados hasta 30 días después del límite de 24 meses de ADR-106). La prioridad de remediación es documentar o habilitar el cifrado en reposo de la `Base de Datos de Reservas`, de sus respaldos y del almacén de cuentas de Keycloak 25.

---

## 2. Inventario de Datos <!-- SECTION: Data Inventory -->

| # | Store / Queue / Cache | Type | Sensitivity Tier | Tags | Contains (examples) | Encryption at Rest | Encryption in Transit | Retention Policy | Source |
|---|---|---|---|---|---|---|---|---|---|
| 1 | `Base de Datos de Reservas` (tablas de salas y reservas) | relational DB (PostgreSQL 16) | S1 | — | nombre y correo del miembro, reservas por dueño, `Idempotency-Key` | Not Documented | Documented (JDBC con TLS, I-04) | 24 meses, purga programada (ADR-106) | docs/07-security-architecture.md § 9.3; docs/09-operational-considerations.md § 11.4 |
| 2 | Registro de auditoría de cancelaciones (en `Base de Datos de Reservas`) | relational DB (PostgreSQL 16) | S1 | — | quién cancela, cuándo, motivo de `recepcion` | Not Documented | Documented (JDBC con TLS, I-04) | 24 meses (ADR-106) | docs/07-security-architecture.md § 9.4; docs/09-operational-considerations.md § 11.4 |
| 3 | Respaldos de la `Base de Datos de Reservas` | object store (respaldo diario y PITR) | S1 | — | copia completa de reservas, datos personales y auditoría | Not Documented | Not Documented | 30 días; PITR de 7 días | docs/09-operational-considerations.md § 11.3; docs/07-security-architecture.md § 9.3 |
| 4 | Almacén de cuentas del `Servidor de Identidad Northwind` | relational DB (Keycloak 25; motor Not documented) | S1 | — | nombre, correo, secretos TOTP, rol `recepcion` y atributo `sede` | Not Documented | Documented (HTTPS, I-01 e I-03) | [NOT DOCUMENTED] | docs/10-risks-and-technical-debt.md § 13.2 (TDR-005); docs/07-security-architecture.md § 9.3 |
| 5 | Caché Caffeine en proceso del `Servicio de Reservas` | cache | Unknown | — | disponibilidad por sede y fecha (ADR-109); campos Not documented | Not Documented | Not Documented | [NOT DOCUMENTED] | adr/ADR-109; docs/05-integration-points.md § 7 (I-04) |
| 6 | Canal `disponibilidad` de PostgreSQL LISTEN/NOTIFY | message queue | S3 | — | sede, fecha | Not Documented | Documented (conexión JDBC con TLS, I-04) | [NOT DOCUMENTED] | docs/05-integration-points.md § 7 (I-04); adr/ADR-109 |
| 7 | Telemetría OpenTelemetry en el colector de Plataforma Northwind | log | Unknown | — | `trace_id`, `span_id`, `service.name`; sin tokens ni datos personales completos | Not Documented | Not Documented | [NOT DOCUMENTED] | docs/09-operational-considerations.md § 11.2; adr/ADR-004 |

## 3. Mapa de Flujos de Datos Sensibles <!-- SECTION: Sensitive Data Flow Map -->

| # | Flow | Step | From | To | Protocol | Carries Sensitive Data? | Encryption in Transit | Gap |
|---|---|---|---|---|---|---|---|---|
| 1 | Flujo 1 — Consultar disponibilidad | 1 | `Portal de Reservas` | `Servidor de Identidad Northwind` | HTTPS (OIDC con PKCE, I-01) | Sí: credenciales, TOTP, token con `recepcion` y `sede` | Documented (HTTPS; versión TLS Not documented) | None |
| 2 | Flujo 1 — Consultar disponibilidad | 2 | `Portal de Reservas` | `Servicio de Reservas` | HTTPS, TLS 1.2+ re-cifrado en el ingress (I-02) | Sí: JWT en `Authorization: Bearer` | Documented | None |
| 3 | Flujo 1 — Consultar disponibilidad | 3 | `Servicio de Reservas` | `Servidor de Identidad Northwind` | HTTPS, JWKS público (I-03) | No: claves públicas | Documented | None |
| 4 | Flujo 1 — Consultar disponibilidad | 4 | `Servicio de Reservas` | `Base de Datos de Reservas` | JDBC con TLS (I-04) | Sí: lectura de reservas de la sede | Documented | None |
| 5 | Flujo 2 — Reservar una sala | 1 | `Portal de Reservas` | `Servicio de Reservas` | HTTPS, TLS 1.2+ re-cifrado en el ingress (I-02) | Sí: JWT, `Idempotency-Key`, datos de la reserva | Documented | None |
| 6 | Flujo 2 — Reservar una sala | 2 | `Servicio de Reservas` | `Servidor de Identidad Northwind` | HTTPS, JWKS público (I-03) | No: claves públicas | Documented | None |
| 7 | Flujo 2 — Reservar una sala | 3 | `Servicio de Reservas` | `Base de Datos de Reservas` | JDBC con TLS (I-04) | Sí: INSERT de la reserva con su dueño | Documented | G2 (G2-01, destino sin cifrado en reposo documentado) |
| 8 | Flujo 3 — Cancelar una reserva | 1 | `Portal de Reservas` | `Servicio de Reservas` | HTTPS, TLS 1.2+ re-cifrado en el ingress (I-02) | Sí: JWT con `recepcion` y `sede`, motivo | Documented | None |
| 9 | Flujo 3 — Cancelar una reserva | 2 | `Servicio de Reservas` | `Servidor de Identidad Northwind` | HTTPS, JWKS público (I-03) | No: claves públicas | Documented | None |
| 10 | Flujo 3 — Cancelar una reserva | 3 | `Servicio de Reservas` | `Base de Datos de Reservas` | JDBC con TLS (I-04) | Sí: cancelación y registro de auditoría en la misma transacción | Documented | G2 (G2-01, destino sin cifrado en reposo documentado) |

## 4. Diagramas de Flujos Sensibles <!-- SECTION: Sensitive Flow Diagrams -->

### Flujo 1 — Consultar disponibilidad

Inicio de sesión por I-01, validación del token por I-03 y lectura de reservas por I-04. Todos los saltos van cifrados; la versión TLS de I-01 no está documentada.

```mermaid
sequenceDiagram
  participant Portal as Portal de Reservas
  participant IdP as Servidor de Identidad Northwind (S1 - cuentas)
  participant Svc as Servicio de Reservas
  participant DB as Base de Datos de Reservas (S1 - PII)
  Portal->>IdP: OIDC con PKCE, credenciales y TOTP (HTTPS, cifrado)
  IdP-->>Portal: Token de acceso (HTTPS, cifrado)
  Portal->>Svc: GET disponibilidad con JWT (HTTPS TLS 1.2+, cifrado)
  Svc->>IdP: GET JWKS (HTTPS, cifrado)
  Svc->>DB: SELECT reservas (JDBC TLS, cifrado)
  DB-->>Svc: Filas de reservas
  Svc-->>Portal: 200 disponibilidad (HTTPS, cifrado)
```

### Flujo 2 — Reservar una sala

Única escritura con `Idempotency-Key`; la restricción de exclusión de la `Base de Datos de Reservas` rechaza la superposición (ADR-102).

```mermaid
sequenceDiagram
  participant Portal as Portal de Reservas
  participant Svc as Servicio de Reservas
  participant IdP as Servidor de Identidad Northwind
  participant DB as Base de Datos de Reservas (S1 - PII)
  Portal->>Svc: POST reserva con JWT e Idempotency-Key (HTTPS TLS 1.2+, cifrado)
  Svc->>IdP: GET JWKS si la caché expira (HTTPS, cifrado)
  Svc->>DB: INSERT reserva con dueño (JDBC TLS, cifrado)
  DB-->>Svc: OK o violación de exclusión
  Svc-->>Portal: 201 Created (HTTPS, cifrado)
```

### Flujo 3 — Cancelar una reserva

La autorización usa el dueño o el rol `recepcion` con el atributo `sede` (ADR-105); el registro de auditoría se escribe en la misma transacción (ADR-106).

```mermaid
sequenceDiagram
  participant Portal as Portal de Reservas
  participant Svc as Servicio de Reservas
  participant IdP as Servidor de Identidad Northwind
  participant DB as Base de Datos de Reservas (S1 - PII y auditoría)
  Portal->>Svc: DELETE reserva con JWT y motivo (HTTPS TLS 1.2+, cifrado)
  Svc->>IdP: GET JWKS si la caché expira (HTTPS, cifrado)
  Svc->>DB: UPDATE reserva e INSERT auditoría (JDBC TLS, cifrado)
  DB-->>Svc: OK
  Svc-->>Portal: 200 OK (HTTPS, cifrado)
```

## 5. Brechas de Cifrado (G1 + G2) <!-- SECTION: Encryption Gaps -->

| # | Gap | Data Store / Flow | Sensitivity | Protocol / Storage | Missing Control | Source |
|---|---|---|---|---|---|---|
| G2-01 | G2 | `Base de Datos de Reservas` y sus respaldos de 30 días (destino de I-04) | S1 | PostgreSQL 16 gestionado por Plataforma Northwind; respaldo diario, ubicación Not documented | Cifrado en reposo (TDE o cifrado de volumen) de datos y respaldos; registro de accesos | docs/07-security-architecture.md § 9.3; docs/09-operational-considerations.md § 11.3 |
| G2-02 | G2 | Almacén de cuentas del `Servidor de Identidad Northwind` (I-01, I-03) | S1 | Keycloak 25; motor y ubicación Not documented | Cifrado en reposo de nombre, correo y secretos TOTP; retención | docs/10-risks-and-technical-debt.md § 13.2 (TDR-005) |

## 6. Brechas de Retención (G3) <!-- SECTION: Retention Gaps -->

| # | Data Store | Documented Retention | Retention Limit | Overage | Source |
|---|---|---|---|---|---|
| G3-01 | Respaldos de la `Base de Datos de Reservas` | 30 días tras cada respaldo diario; PITR de 7 días | 24 meses para reservas y auditoría (ADR-106, ley de protección de datos personales aplicable) | Hasta 30 días después de la purga de 24 meses; ADR-106 lo acepta como costo | docs/07-security-architecture.md § 9.4; docs/09-operational-considerations.md § 11.3 |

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

**1. Cerrar TDR-005: cifrado en reposo y retención del almacén de cuentas (G2-02)**
Documentar el motor de base de datos de Keycloak 25 y habilitar su cifrado de volumen o TDE con llaves del gestor de secretos del clúster. Fijar la retención de cuentas dadas de baja. Costo: dependencia de la gestión de llaves de Plataforma Northwind. Reduce la divulgación de secretos TOTP registrada como T2-I.
_Fuente: docs/10-risks-and-technical-debt.md § 13.2 (TDR-005)_

**2. Documentar el cifrado en reposo de la Base de Datos de Reservas y de sus respaldos (G2-01)**
Confirmar con Plataforma Northwind el cifrado de volumen de PostgreSQL 16 y de los respaldos diarios, y registrarlo en docs/07 § 9.3 con la ubicación del respaldo en docs/09 § 11.3. Si falta, habilitarlo. Costo: rotación de llaves a cargo de la plataforma. Reduce T11-I.
_Fuente: docs/07-security-architecture.md § 9.3; docs/09-operational-considerations.md § 11.3_

**3. Alinear la retención de los respaldos con el límite de 24 meses (G3-01)**
Mantener la excepción de 30 días aceptada en ADR-106 y declararla en el aviso de privacidad, o adelantar la purga 30 días para que los respaldos no superen los 24 meses. Costo: 30 días menos de historial consultable. Reduce el riesgo de incumplimiento de la ley de protección de datos personales.
_Fuente: adr/ADR-106; docs/09-operational-considerations.md § 11.3_

---

## 9. Veredicto de Protección del Dato <!-- SECTION: Summary Verdict -->

Las 4 integraciones (I-01 a I-04) viajan cifradas, los tokens viven solo en memoria (ADR-104), un solo servicio accede a la `Base de Datos de Reservas` y ADR-106 fija 24 meses con purga y auditoría. El riesgo dominante es el cifrado en reposo sin documentar en los 2 almacenes S1 y en los respaldos (G2-01, G2-02). El mínimo de remediación es cerrar TDR-005, documentar el cifrado en reposo de PostgreSQL 16 y sus respaldos, y declarar la excepción de 30 días de G3-01.

---

## 10. Brechas de Documentación <!-- SECTION: Documentation Gaps -->

- [ ] `[NOT DOCUMENTED]` `Base de Datos de Reservas` — Cifrado en reposo (TDE o cifrado de volumen) y registro de accesos (docs/07-security-architecture.md § 9.3; docs/components/reservas-de-salas-northwind/03-base-de-datos-de-reservas.md)
- [ ] `[NOT DOCUMENTED]` Respaldos de la `Base de Datos de Reservas` — Ubicación, cifrado en reposo y en tránsito, RTO y RPO (docs/09-operational-considerations.md § 11.3)
- [ ] `[NOT DOCUMENTED]` Almacén de cuentas del `Servidor de Identidad Northwind` — Cifrado en reposo, motor de base de datos y retención de cuentas (docs/components/proveedor-de-identidad-northwind.md; TDR-005)
- [ ] `[NOT DOCUMENTED]` Caché Caffeine del `Servicio de Reservas` — Clasificación (G5), campos cacheados y expiración (docs/components/reservas-de-salas-northwind/02-servicio-de-reservas.md § Gestión de Datos)
- [ ] `[NOT DOCUMENTED]` Telemetría OpenTelemetry en el colector de Plataforma Northwind — Clasificación (G5), protocolo y cifrado de la exportación, retención en el colector (docs/09-operational-considerations.md § 11.2)
- [ ] `[NOT DOCUMENTED]` Canal `disponibilidad` de LISTEN/NOTIFY — Retención o persistencia del canal (docs/05-integration-points.md § 7 (I-04))
- [ ] `[NOT DOCUMENTED]` I-01 `Portal de Reservas` → `Servidor de Identidad Northwind` — Versión mínima de TLS (docs/05-integration-points.md § 7; docs/07-security-architecture.md § 9.3)
- [ ] `[NOT DOCUMENTED]` Clasificación de datos — Tabla de clasificación por almacén (S1–S4) (docs/07-security-architecture.md § 9.3)
- [ ] `[NOT DOCUMENTED]` Purga de 24 meses — Calendario de la purga (docs/09-operational-considerations.md § 11.4)

---

**Fuentes citadas**: `ARCHITECTURE.md`, `docs/04-data-flow-patterns.md`, `docs/05-integration-points.md`, `docs/07-security-architecture.md`, `docs/09-operational-considerations.md`, `docs/10-risks-and-technical-debt.md`, `adr/ADR-002`, `adr/ADR-004`, `adr/ADR-106`, `adr/ADR-109`
