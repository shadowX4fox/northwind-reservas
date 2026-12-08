# Análisis de Dependencia de Proveedor — Reservas de Salas Northwind - Autoservicio de reservas de salas de reunión v1.11.1

**Fecha de análisis**: 2026-12-08  
**Fuente de arquitectura**: `ARCHITECTURE.md` v1.11.1 (Status: Released)  
**Analista**: Architecture Analysis Skill

---

## 1. Resumen Ejecutivo <!-- SECTION: Executive Summary -->

La arquitectura no usa ningún servicio propietario de un proveedor externo: Java 21, Spring Boot 3.3, React 18, PostgreSQL 16, Keycloak 25, OpenAPI 3.1 y OpenTelemetry son estándares abiertos o código abierto. La dependencia es de plataforma: Plataforma Northwind aloja 3 de los 4 componentes (75 %), lo que supera el umbral de 60 % y se marca HIGH CONCENTRATION RISK.

Hallazgos: 1 L1 y 4 L2. El L1-01 es la publicación del `Portal de Reservas` en el CDN de Plataforma Northwind y la inyección de secretos del clúster, cuyas interfaces no están documentadas. El ADR-005 y el principio 8 (`docs/02-architecture-principles.md`) reconocen que salir de la plataforma reescribe el chart de Helm, los secretos y la publicación.

Ningún ADR define una estrategia multinube o multiproveedor. El costo de salida es Medium en los 5 hallazgos y ninguno alcanza High, porque el código de aplicación y los datos (SQL, `pg_dump`, JWT/OIDC) no cambian. La prioridad es documentar y aislar las interfaces de plataforma.

---

## 2. Concentración por Proveedor <!-- SECTION: Vendor Concentration -->

| # | Vendor | Component Count | % of Architecture | Lock Tier Distribution |
|---|---|---|---|---|
| 1 | Plataforma Northwind (hospedaje y operación) | 3 componentes (4 capacidades): `Portal de Reservas`, `Servicio de Reservas`, `Base de Datos de Reservas` | 75 % — HIGH CONCENTRATION RISK | 1 L1, 3 L2, 0 L3 |
| 2 | Proveedor de Identidad Northwind (sistema externo, Keycloak 25) | 1 componente: `Servidor de Identidad Northwind` | 25 % | 0 L1, 1 L2, 0 L3 |
| 3 | Código abierto / comunidad (software de la pila) | 4 componentes (React 18, Java 21, Spring Boot 3.3, PostgreSQL 16, Keycloak 25) | 100 % del software; sin licencia de proveedor documentada | 0 L1, 0 L2, 4 L3 |

## 3. Capacidades Bloqueadas (L1) <!-- SECTION: Locked Capabilities -->

| # | Component / Capability | Vendor | Proprietary Surface | Exit Path | Exit Cost |
|---|---|---|---|---|---|
| L1-01 | Publicación del `Portal de Reservas` en el CDN de Plataforma Northwind y gestor de secretos del clúster | Plataforma Northwind | Mecanismo de publicación de archivos estáticos en el CDN (ADR-107) y de inyección de secretos (ADR-005); la API de ambos es Not documented | None identified: CDN estándar y gestor de secretos de otro proveedor; no documentado | Medium |

## 4. Capacidades Propensas al Bloqueo (L2) <!-- SECTION: Lock-prone Capabilities -->

| # | Component / Capability | Vendor | Open Standard Used | Vendor Extension | Migration Risk |
|---|---|---|---|---|---|
| L2-01 | `Base de Datos de Reservas` gestionada por Plataforma Northwind | Plataforma Northwind | PostgreSQL 16, SQL, JDBC (I-04) | Restricción de exclusión contra reservas dobles (ADR-102), LISTEN/NOTIFY con conexión fuera del pool (ADR-109), respaldo diario y PITR de 7 días gestionados (ADR-003) | Medium |
| L2-02 | `Servicio de Reservas` en el Kubernetes de Plataforma Northwind | Plataforma Northwind | Kubernetes, OCI, Helm, TLS 1.2+ | Chart de Helm de la plataforma, certificado interno emitido por la plataforma, imagen firmada, versiones de Kubernetes fijadas por la plataforma (ADR-005) | Medium |
| L2-03 | Telemetría OpenTelemetry de `Portal de Reservas` y `Servicio de Reservas` | Plataforma Northwind | OpenTelemetry, W3C Trace Context | Destino único: colector de Plataforma Northwind (ADR-004); sin extensiones propietarias documentadas | Low |
| L2-04 | `Servidor de Identidad Northwind` (Keycloak 25) | Proveedor de Identidad Northwind | OpenID Connect con PKCE, JWT RS256 con JWKS (I-01, I-03) | Claims propios `rol recepcion` y `sede` (ADR-105) y cuentas en el almacén de Keycloak; mapeo y exportación Not documented | Medium |

## 5. Componentes Portables (L3) <!-- SECTION: Portable Components -->

| # | Component | Standard | Alternative Provider(s) |
|---|---|---|---|
| 1 | `Servicio de Reservas` (Java 21, Spring Boot 3.3) | OCI, REST con contrato OpenAPI 3.1 (ADR-001) | Cualquier clúster Kubernetes u orquestador de contenedores |
| 2 | `Portal de Reservas` (React 18, archivos estáticos) | HTTP estático, OIDC con PKCE | Cualquier CDN o servidor de archivos estáticos (sujeto a L1-01) |
| 3 | Esquema y datos de `Base de Datos de Reservas` | SQL, PostgreSQL 16, migraciones Flyway (ADR-003) | Cualquier PostgreSQL 16 gestionado o propio |

## 6. Ranking de Costo de Salida <!-- SECTION: Exit Cost Ranking -->

| # | Component | Vendor | Exit Cost | Blocking Factor |
|---|---|---|---|---|
| L1-01 | Publicación del `Portal de Reservas` en el CDN de Plataforma Northwind y gestor de secretos del clúster | Plataforma Northwind | Medium | Interfaz de publicación y de secretos sin documentar; el principio 8 exige reescribir publicación y secretos |
| L2-01 | `Base de Datos de Reservas` gestionada por Plataforma Northwind | Plataforma Northwind | Medium | Respaldo y PITR gestionados; LISTEN/NOTIFY y restricción de exclusión exigen un PostgreSQL equivalente |
| L2-02 | `Servicio de Reservas` en el Kubernetes de Plataforma Northwind | Plataforma Northwind | Medium | Reescribir el chart de Helm, el certificado interno y la firma de imágenes |
| L2-04 | `Servidor de Identidad Northwind` (Keycloak 25) | Proveedor de Identidad Northwind | Medium | Migración de cuentas y de los claims `rol` y `sede`; exportación Not documented |
| L2-03 | Telemetría OpenTelemetry de `Portal de Reservas` y `Servicio de Reservas` | Plataforma Northwind | Low | Solo cambiar el destino del exportador OTLP |

## 7. Mapa de Calor de Dependencia de Proveedor <!-- SECTION: Vendor Lock-in Heat Map -->

```
LOCK SEVERITY │
HIGH (L1)     │                          │                          │ [L1-01]                  
              ├──────────────────────────┼──────────────────────────┼──────────────────────────
MID           │ [L2-03]                  │                          │ [L2-01] [L2-02] [L2-04]  
              ├──────────────────────────┼──────────────────────────┼──────────────────────────
LOW (L3)      │                          │                          │                          
              └──────────────────────────┴──────────────────────────┴──────────────────────────
                LOW                       MID                       HIGH                      
                STRATEGIC IMPORTANCE →
```

## 8. Cinco Recomendaciones de Portabilidad <!-- SECTION: Top 5 Portability Recommendations -->

**1. Documentar y aislar la publicación en CDN y los secretos (L1-01)**
Documentar la API de publicación del CDN y del gestor de secretos de Plataforma Northwind, y encapsularla en un único paso de CI. Mantener el chart de Helm sin referencias a la plataforma fuera de `values`. Reduce el costo de reescritura que admite el principio 8; la contrapartida es un paso de CI adicional.
_Fuente: docs/02-architecture-principles.md § 8; adr/ADR-005; adr/ADR-107_

**2. Probar una restauración portable de la base de datos (L2-01)**
Ejecutar `pg_dump` y restauración periódicos en un PostgreSQL 16 ajeno a la plataforma, incluida la restricción de exclusión y el canal LISTEN/NOTIFY. Documentar RPO y RTO, hoy Not documented. Reduce el riesgo de datos atrapados; costo: una prueba trimestral.
_Fuente: docs/09-operational-considerations.md § 11.3; adr/ADR-003; adr/ADR-109_

**3. Documentar el mapeo de claims y la exportación de cuentas de Keycloak (L2-04)**
Registrar los mapeadores de `rol recepcion` y `sede` y el procedimiento de exportación de realm y cuentas de Keycloak 25. Mantener los claims como JWT estándar. Reduce el riesgo de migración de identidad de Medium a Low.
_Fuente: adr/ADR-002; adr/ADR-105; docs/06-technology-stack.md § 8.6_

**4. Mantener el chart de Helm y la imagen OCI neutrales (L2-02)**
Fijar la versión de Kubernetes y Helm en el stack (hoy Not documented) y validar el chart en un clúster de referencia distinto del de la plataforma. Limita el cambio de salida a certificados y firma de imágenes.
_Fuente: docs/06-technology-stack.md § 8.4; adr/ADR-005_

**5. Registrar una decisión multiproveedor y mantener OTLP (L2-03)**
Mantener el exportador OTLP configurable por variable de entorno y registrar en un ADR la estrategia de salida de Plataforma Northwind, hoy ausente. Reduce la concentración de 75 % en una sola plataforma; costo: un ADR y su revisión.
_Fuente: adr/ADR-004; docs/02-architecture-principles.md § 8_

---

## 9. Veredicto Resumen <!-- SECTION: Summary Verdict -->

La arquitectura se apoya en estándares abiertos y no tiene bloqueo propietario de un proveedor externo, pero concentra 75 % de sus componentes en Plataforma Northwind (HIGH CONCENTRATION RISK) con interfaces de publicación y secretos sin documentar. El conjunto mínimo de remediación es documentar L1-01, probar la restauración portable de la base de datos (L2-01) y documentar la exportación de Keycloak (L2-04).

---

## 10. Brechas de Documentación <!-- SECTION: Documentation Gaps -->

- [ ] `[NOT DOCUMENTED]` Publicación en el CDN de Plataforma Northwind — API o mecanismo de publicación y alternativa de salida (docs/06-technology-stack.md § 8.4; adr/ADR-107)
- [ ] `[NOT DOCUMENTED]` Gestor de secretos del clúster — Producto e interfaz de inyección de secretos (docs/06-technology-stack.md § 8.6; adr/ADR-005)
- [ ] `[NOT DOCUMENTED]` Kubernetes de Plataforma Northwind y Helm — Versiones (docs/06-technology-stack.md § 8.4)
- [ ] `[NOT DOCUMENTED]` Servidor de Identidad Northwind — Versión del componente, mapeo de claims `rol`/`sede` y procedimiento de exportación de cuentas (docs/components/proveedor-de-identidad-northwind.md)
- [ ] `[NOT DOCUMENTED]` Costo operativo mensual por proveedor — Costo mensual, necesario para el umbral de 60 % por costo (docs/09-operational-considerations.md § 11.5)
- [ ] `[NOT DOCUMENTED]` Base de Datos de Reservas — Ubicación del respaldo, RTO y RPO (docs/09-operational-considerations.md § 11.3)
- [ ] `[NOT DOCUMENTED]` Estrategia multiproveedor — Ningún ADR define estrategia multinube o de salida de la plataforma (adr/)

---

**Fuentes citadas**: `ARCHITECTURE.md`, `docs/06-technology-stack.md`, `docs/05-integration-points.md`, `docs/09-operational-considerations.md`, `docs/02-architecture-principles.md`
