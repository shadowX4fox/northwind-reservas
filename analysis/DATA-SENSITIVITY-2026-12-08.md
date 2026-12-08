# Análisis de Sensibilidad y Flujo de Datos — Reservas de Salas Northwind - Autoservicio de reservas de salas de reunión v1.11.1

**Fecha de análisis**: 2026-12-08  
**Fuente de arquitectura**: `ARCHITECTURE.md` v1.11.1 (Status: Released)  
**Analista**: Architecture Analysis Skill

---

## 1. Resumen Ejecutivo <!-- SECTION: Executive Summary -->

El hallazgo de mayor severidad es G2-01: la `Base de Datos de Reservas` (PostgreSQL 16) guarda nombre, correo, reservas y el registro de auditoría de cancelaciones, y ningún documento declara su cifrado en reposo. docs/07 § 9.3 solo dice que Plataforma Northwind gestiona la instancia. El mismo vacío alcanza los respaldos (G2-02), el almacén de cuentas del `Servidor de Identidad Northwind` (G2-03, ya abierto como TDR-005) y el gestor de secretos del clúster (G2-04).

El inventario cubre 8 almacenes: 4 en S1 (Restricted), 2 en S3, 1 en S4 y 1 destino de logs con sensibilidad Unknown. El tránsito está bien cubierto: I-01 e I-03 usan HTTPS, I-02 usa TLS 1.2 o superior con re-cifrado en el ingress, e I-04 usa JDBC con TLS. No hay brechas G1 ni G4.

Hallazgos: 0 G1 · 4 G2 · 1 G3 · 0 G4 · 1 G5. La brecha de retención G3-01 viene de los respaldos de 30 días, que conservan datos purgados más allá del límite de 24 meses de ADR-106. La primera prioridad es documentar el cifrado en reposo de la `Base de Datos de Reservas` y de sus respaldos, con la ubicación de los respaldos.

---

## 2. Inventario de Datos <!-- SECTION: Data Inventory -->

| # | Store / Queue / Cache | Type | Sensitivity Tier | Tags | Contains (examples) | Encryption at Rest | Encryption in Transit | Retention Policy | Source |
|---|---|---|---|---|---|---|---|---|---|
| 1 | `Base de Datos de Reservas` | relational DB (PostgreSQL 16) | S1 | — | nombre y correo del miembro, reservas con su dueño, registro de auditoría de cancelaciones (quién, cuándo, motivo) | Not Documented | Documented (JDBC con TLS, I-04) | 24 meses, luego purga programada (ADR-106) | docs/07-security-architecture.md § 9.3, § 9.4; docs/09-operational-considerations.md § 11.4 |
| 2 | Respaldos de la `Base de Datos de Reservas` | object store (respaldo diario y PITR) | S1 | — | copia completa de reservas, nombre y correo del miembro, registro de auditoría | Not Documented | Not Documented | 30 días; PITR de 7 días | docs/09-operational-considerations.md § 11.3; docs/07-security-architecture.md § 9.3 |
| 3 | Almacén de cuentas del `Servidor de Identidad Northwind` | relational DB (Keycloak 25; motor Not documented) | S1 | — | cuentas de miembros y recepcionistas, credenciales, segundo factor TOTP, rol `recepcion` y atributo `sede` | Not Documented | Not Documented | [NOT DOCUMENTED] | docs/10-risks-and-technical-debt.md § 13.2 (TDR-005); docs/07-security-architecture.md § 9.3 |
| 4 | Gestor de secretos del clúster Kubernetes de Plataforma Northwind | secret store | S1 | — | usuario y contraseña PostgreSQL del `Servicio de Reservas` | Not Documented | Not Documented | [NOT DOCUMENTED] | docs/07-security-architecture.md § 9.3 (Secretos); ADR-005 |
| 5 | Caché Caffeine en proceso del `Servicio de Reservas` | cache | S3 | — | disponibilidad de salas por sede y fecha | Not Documented | Not Documented | [NOT DOCUMENTED] (invalidación por `NOTIFY`, ADR-109) | docs/05-integration-points.md § 7 (I-04); ADR-109 |
| 6 | Canal `LISTEN/NOTIFY` `disponibilidad` de la `Base de Datos de Reservas` | message queue (canal PostgreSQL) | S3 | — | sede, fecha | Not Documented | Not Documented | [NOT DOCUMENTED] | docs/05-integration-points.md § 7 (I-04); ADR-109 |
| 7 | Colector OpenTelemetry de Plataforma Northwind | log | Unknown | — | `trace_id`, `span_id`, `service.name`; sin tokens ni datos personales completos | Not Documented | Not Documented | [NOT DOCUMENTED] | docs/09-operational-considerations.md § 11.2; ADR-004 |
| 8 | Archivos estáticos del `Portal de Reservas` en el CDN de Plataforma Northwind | object store (CDN) | S4 | — | HTML, JavaScript y CSS de la SPA | Not Documented | Not Documented | [NOT DOCUMENTED] | docs/09-operational-considerations.md § 11.1; ADR-107 |

## 3. Mapa de Flujos de Datos Sensibles <!-- SECTION: Sensitive Data Flow Map -->

| # | Flow | Step | From | To | Protocol | Carries Sensitive Data? | Encryption in Transit | Gap |
|---|---|---|---|---|---|---|---|---|
| 1 | Flujo 1 — Consultar disponibilidad | 1 | `Portal de Reservas` (navegador) | `Servidor de Identidad Northwind` | HTTPS, OIDC con PKCE (I-01) | Sí — credenciales y TOTP (S1) | Documented (HTTPS) | None |
| 2 | Flujo 1 — Consultar disponibilidad | 2 | `Portal de Reservas` | `Servicio de Reservas` | HTTPS, TLS 1.2+ terminado y re-cifrado en el ingress (I-02) | Sí — JWT en `Authorization` (S1) | Documented | None |
| 3 | Flujo 1 — Consultar disponibilidad | 3 | `Servicio de Reservas` | `Servidor de Identidad Northwind` | HTTPS, JWKS público (I-03) | No — claves públicas | Documented (HTTPS con verificación del certificado) | None |
| 4 | Flujo 1 — Consultar disponibilidad | 4 | `Servicio de Reservas` | `Base de Datos de Reservas` | JDBC con TLS (I-04) | Sí — reservas leídas de un almacén S1 | Documented | None |
| 5 | Flujo 1 — Consultar disponibilidad | 5 | `Servicio de Reservas` | Colector OpenTelemetry de Plataforma Northwind | Not documented | Unknown — sin datos personales completos | Not Documented | G5 |
| 6 | Flujo 2 — Reservar una sala | 1 | `Portal de Reservas` | `Servicio de Reservas` | HTTPS, TLS 1.2+ re-cifrado en el ingress (I-02) | Sí — JWT y reserva del miembro con `Idempotency-Key` (S1) | Documented | None |
| 7 | Flujo 2 — Reservar una sala | 2 | `Servicio de Reservas` | `Servidor de Identidad Northwind` | HTTPS, JWKS público (I-03) | No — claves públicas | Documented | None |
| 8 | Flujo 2 — Reservar una sala | 3 | `Servicio de Reservas` | `Base de Datos de Reservas` | JDBC con TLS (I-04) | Sí — inserción de la reserva con su dueño (S1) | Documented | None |
| 9 | Flujo 2 — Reservar una sala | 4 | `Base de Datos de Reservas` | `Servicio de Reservas` (conexión `LISTEN` de cada réplica) | `NOTIFY` en el canal `disponibilidad` (ADR-109) | No — sede y fecha (S3) | Not Documented | None |
| 10 | Flujo 2 — Reservar una sala | 5 | `Servicio de Reservas` | Colector OpenTelemetry de Plataforma Northwind | Not documented | Unknown — sin datos personales completos | Not Documented | G5 |
| 11 | Flujo 3 — Cancelar una reserva | 1 | `Portal de Reservas` | `Servicio de Reservas` | HTTPS, TLS 1.2+ re-cifrado en el ingress (I-02) | Sí — JWT con rol `recepcion` y atributo `sede`, motivo de cancelación (S1) | Documented | None |
| 12 | Flujo 3 — Cancelar una reserva | 2 | `Servicio de Reservas` | `Servidor de Identidad Northwind` | HTTPS, JWKS público (I-03) | No — claves públicas | Documented | None |
| 13 | Flujo 3 — Cancelar una reserva | 3 | `Servicio de Reservas` | `Base de Datos de Reservas` | JDBC con TLS (I-04) | Sí — cancelación y registro de auditoría (quién, cuándo, motivo) en la misma transacción (S1) | Documented | None |
| 14 | Flujo 3 — Cancelar una reserva | 4 | `Base de Datos de Reservas` | `Servicio de Reservas` (conexión `LISTEN` de cada réplica) | `NOTIFY` en el canal `disponibilidad` (ADR-109) | No — sede y fecha (S3) | Not Documented | None |
| 15 | Flujo 3 — Cancelar una reserva | 5 | `Servicio de Reservas` | Colector OpenTelemetry de Plataforma Northwind | Not documented | Unknown — sin datos personales completos | Not Documented | G5 |

## 4. Diagramas de Flujos Sensibles <!-- SECTION: Sensitive Flow Diagrams -->

### Flujo 1 — Consultar disponibilidad

El inicio de sesión lleva credenciales y TOTP por HTTPS (I-01). La consulta lleva el JWT por TLS 1.2+ con re-cifrado en el ingress (I-02) y lee reservas por JDBC con TLS (I-04).

```mermaid
sequenceDiagram
  participant P as Portal de Reservas
  participant IdP as Servidor de Identidad Northwind
  participant S as Servicio de Reservas
  participant DB as Base de Datos de Reservas (S1)
  P->>IdP: OIDC PKCE, credenciales y TOTP (HTTPS, cifrado, I-01)
  IdP-->>P: token de acceso (HTTPS, cifrado)
  P->>S: GET disponibilidad con JWT (TLS 1.2+ re-cifrado, I-02)
  S->>IdP: claves JWKS (HTTPS, cifrado, I-03)
  S->>DB: SELECT reservas (JDBC con TLS, cifrado, I-04)
  DB-->>S: filas
  S-->>P: disponibilidad (TLS 1.2+, cifrado)
```

### Flujo 2 — Reservar una sala

La reserva viaja con el JWT y la `Idempotency-Key` por I-02 y se inserta por I-04. El `NOTIFY` del canal `disponibilidad` lleva solo sede y fecha; su cifrado no está documentado.

```mermaid
sequenceDiagram
  participant P as Portal de Reservas
  participant S as Servicio de Reservas
  participant DB as Base de Datos de Reservas (S1)
  P->>S: POST reserva con JWT e Idempotency-Key (TLS 1.2+ re-cifrado, I-02)
  S->>DB: INSERT reserva con dueño (JDBC con TLS, cifrado, I-04)
  DB-->>S: OK o rechazo por restricción de exclusión
  DB-->>S: NOTIFY disponibilidad, sede y fecha (cifrado Not documented)
  S-->>P: 201 Created (TLS 1.2+, cifrado)
```

### Flujo 3 — Cancelar una reserva

La cancelación lleva el rol `recepcion`, el atributo `sede` y el motivo por I-02. El `Servicio de Reservas` escribe la cancelación y su auditoría en una transacción por I-04.

```mermaid
sequenceDiagram
  participant P as Portal de Reservas
  participant S as Servicio de Reservas
  participant DB as Base de Datos de Reservas (S1)
  P->>S: DELETE reserva con JWT y motivo (TLS 1.2+ re-cifrado, I-02)
  S->>DB: UPDATE reserva e INSERT auditoría (JDBC con TLS, cifrado, I-04)
  DB-->>S: OK
  DB-->>S: NOTIFY disponibilidad, sede y fecha (cifrado Not documented)
  S-->>P: 200 OK (TLS 1.2+, cifrado)
```

## 5. Brechas de Cifrado (G1 + G2) <!-- SECTION: Encryption Gaps -->

| # | Gap | Data Store / Flow | Sensitivity | Protocol / Storage | Missing Control | Source |
|---|---|---|---|---|---|---|
| G2-01 | G2 | `Base de Datos de Reservas` | S1 | PostgreSQL 16 gestionado por Plataforma Northwind | Cifrado en reposo no documentado (ni TDE ni cifrado de volumen); registro de acceso no documentado | docs/07-security-architecture.md § 9.3 (Datos); ADR-003 |
| G2-02 | G2 | Respaldos de la `Base de Datos de Reservas` | S1 | respaldo diario y PITR de 7 días; ubicación Not documented | Cifrado en reposo y ubicación de los respaldos no documentados | docs/09-operational-considerations.md § 11.3 |
| G2-03 | G2 | Almacén de cuentas del `Servidor de Identidad Northwind` | S1 | Keycloak 25; motor de almacenamiento Not documented | Cifrado en reposo y retención no documentados (TDR-005, Open) | docs/10-risks-and-technical-debt.md § 13.2 (TDR-005) |
| G2-04 | G2 | Gestor de secretos del clúster Kubernetes de Plataforma Northwind | S1 | gestor de secretos del clúster; producto Not documented | Cifrado en reposo de las credenciales PostgreSQL del `Servicio de Reservas` no documentado | docs/07-security-architecture.md § 9.3 (Secretos); ADR-005 |

## 6. Brechas de Retención (G3) <!-- SECTION: Retention Gaps -->

| # | Data Store | Documented Retention | Retention Limit | Overage | Source |
|---|---|---|---|---|---|
| G3-01 | Respaldos de la `Base de Datos de Reservas` | 24 meses en la base más 30 días de respaldo | 24 meses (ley de protección de datos personales aplicable, ADR-106) | hasta 30 días sobre datos ya purgados, aceptado como costo en docs/07 § 9.4; calendario de la purga Not documented | docs/07-security-architecture.md § 9.4; docs/09-operational-considerations.md § 11.3, § 11.4; ADR-106 |

## 7. Mapa de Calor de Sensibilidad <!-- SECTION: Heat Map -->

```
SENSITIVITY     │
S1 - RESTRICTED │                          │ [G2-01] [G2-02] [G3-01]  │ [G2-03] [G2-04]          
                ├──────────────────────────┼──────────────────────────┼──────────────────────────
MID             │                          │                          │                          
                ├──────────────────────────┼──────────────────────────┼──────────────────────────
S4 - PUBLIC     │                          │                          │                          
                └──────────────────────────┴──────────────────────────┴──────────────────────────
                  FULL                      MID                       NONE                      
                  CONTROL COVERAGE →
```

## 8. Top 5 Recomendaciones de Protección del Dato <!-- SECTION: Recommendations -->

**1. Documentar el cifrado en reposo de la Base de Datos de Reservas (G2-01)**
Confirmar con Plataforma Northwind el cifrado del almacenamiento de PostgreSQL 16 (volumen cifrado con llaves en un KMS) y registrarlo en docs/07 § 9.3 y en el descriptor de la `Base de Datos de Reservas`. Documentar también el registro de acceso. Si el cifrado no existe, habilitarlo; el costo es la gestión de llaves. Reduce la divulgación de nombre, correo y auditoría ya señalada en T8-I.
_Fuente: docs/07-security-architecture.md § 9.3_

**2. Documentar ubicación y cifrado de los respaldos (G2-02)**
Registrar en docs/09 § 11.3 dónde viven los respaldos diarios y el PITR de 7 días, y con qué llave se cifran. Los respaldos copian todos los datos S1 durante 30 días. Reduce la exposición de copias fuera del control del `Servicio de Reservas`.
_Fuente: docs/09-operational-considerations.md § 11.3_

**3. Cerrar TDR-005 del almacén de cuentas (G2-03)**
Documentar el motor, el cifrado en reposo y la retención de cuentas del `Servidor de Identidad Northwind` (Keycloak 25), con el equipo dueño del proveedor de identidad. Guarda credenciales y TOTP de miembros y recepcionistas. Reduce el riesgo T2-I.
_Fuente: docs/10-risks-and-technical-debt.md § 13.2 (TDR-005)_

**4. Documentar el cifrado del gestor de secretos del clúster (G2-04)**
Registrar qué gestor de secretos usa el clúster Kubernetes de Plataforma Northwind y si cifra en reposo (cifrado de Secrets en etcd con proveedor KMS o un almacén externo). Reduce la exposición de las credenciales PostgreSQL del `Servicio de Reservas`, que dan acceso total a I-04.
_Fuente: docs/07-security-architecture.md § 9.3 (Secretos)_

**5. Hacer explícita la retención efectiva de 24 meses más 30 días (G3-01)**
Documentar el calendario de la purga en docs/09 § 11.4 y declarar en ADR-106 que el plazo efectivo es 24 meses más 30 días de respaldo, con la base legal que lo admite. La alternativa es reducir la retención de respaldos, a costa de menor ventana de recuperación. Reduce el riesgo de incumplir la ley de protección de datos.
_Fuente: docs/07-security-architecture.md § 9.4; ADR-106_

---

## 9. Veredicto de Protección del Dato <!-- SECTION: Summary Verdict -->

La arquitectura protege bien el dato en tránsito: TLS en I-01 a I-04, re-cifrado en el ingress, tokens solo en memoria (ADR-104), logs sin tokens ni datos personales completos y retención de 24 meses con purga (ADR-106). El riesgo dominante es el cifrado en reposo no documentado de los 4 almacenes S1: la `Base de Datos de Reservas`, sus respaldos, el almacén de cuentas del `Servidor de Identidad Northwind` y el gestor de secretos. El conjunto mínimo es G2-01, G2-02 y G2-03, más el calendario de purga de G3-01.

---

## 10. Brechas de Documentación <!-- SECTION: Documentation Gaps -->

- [ ] `[NOT DOCUMENTED]` `Base de Datos de Reservas` — cifrado en reposo y registro de acceso (docs/07-security-architecture.md § 9.3; docs/components/reservas-de-salas-northwind/03-base-de-datos-de-reservas.md)
- [ ] `[NOT DOCUMENTED]` Respaldos de la `Base de Datos de Reservas` — ubicación, cifrado en reposo y cifrado en tránsito; RTO y RPO (docs/09-operational-considerations.md § 11.3)
- [ ] `[NOT DOCUMENTED]` Almacén de cuentas del `Servidor de Identidad Northwind` — motor, cifrado en reposo, cifrado de la conexión interna y retención (TDR-005) (docs/components/proveedor-de-identidad-northwind.md; docs/07-security-architecture.md § 9.3)
- [ ] `[NOT DOCUMENTED]` Gestor de secretos del clúster Kubernetes de Plataforma Northwind — producto, cifrado en reposo y rotación de credenciales (docs/07-security-architecture.md § 9.3 (Secretos))
- [ ] `[NOT DOCUMENTED]` Colector OpenTelemetry de Plataforma Northwind — clasificación de los datos de telemetría, protocolo y cifrado del envío, cifrado en reposo y retención de logs y trazas (docs/09-operational-considerations.md § 11.2; docs/07-security-architecture.md § 9.5)
- [ ] `[NOT DOCUMENTED]` Canal `LISTEN/NOTIFY` `disponibilidad` — si la conexión `LISTEN` fuera del pool usa TLS como I-04 (docs/05-integration-points.md § 7 (I-04))
- [ ] `[NOT DOCUMENTED]` Caché Caffeine en proceso del `Servicio de Reservas` — tiempo de vida de las entradas y cifrado en reposo (docs/components/reservas-de-salas-northwind/02-servicio-de-reservas.md § Gestión de Datos)
- [ ] `[NOT DOCUMENTED]` Purga de 24 meses — calendario de la purga programada (docs/09-operational-considerations.md § 11.4)
- [ ] `[NOT DOCUMENTED]` Archivos estáticos del `Portal de Reservas` en el CDN de Plataforma Northwind — cifrado en tránsito del CDN, cifrado en reposo y retención (docs/09-operational-considerations.md § 11.1; ADR-107)
- [ ] `[NOT DOCUMENTED]` Clasificación de datos — tabla de clasificación por almacén; los niveles S1–S4 de este informe se derivan del contenido documentado (docs/07-security-architecture.md § 9.3)

---

**Fuentes citadas**: `ARCHITECTURE.md`, `docs/04-data-flow-patterns.md`, `docs/05-integration-points.md`, `docs/06-technology-stack.md`, `docs/07-security-architecture.md`, `docs/09-operational-considerations.md`, `docs/10-risks-and-technical-debt.md`, `adr/ADR-002`, `adr/ADR-003`, `adr/ADR-004`, `adr/ADR-005`, `adr/ADR-104`, `adr/ADR-106`, `adr/ADR-107`, `adr/ADR-109`
