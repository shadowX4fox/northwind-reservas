# Análisis de Dependencia de Proveedor — Reservas de Salas Northwind - Autoservicio de reservas de salas de reunión v1.11.1

**Fecha de análisis**: 2026-12-08  
**Fuente de arquitectura**: `ARCHITECTURE.md` v1.11.1 (Status: Released)  
**Analista**: Architecture Analysis Skill

---

## 1. Resumen Ejecutivo <!-- SECTION: Executive Summary -->

No hay capacidades L1: ningún componente documentado usa una API o runtime propietario de un proveedor. Las cuatro integraciones (I-01 a I-04) usan HTTPS/JSON, OIDC, OpenAPI 3.1 y JDBC/SQL.

El bloqueo es de nivel L2 y es interno: 3 hallazgos (L2-01 a L2-03), todos con costo de salida Medium. El mayor es la dependencia de Plataforma Northwind (Kubernetes, Helm, ingress, CDN, secretos, colector); el principio 8 de docs/02 lo admite: salir reescribe el chart de Helm, los secretos y la publicación.

Ningún proveedor alcanza el 60 % de los componentes clasificados (Plataforma Northwind: 2 de 5, 40 %). El costo mensual por proveedor es Not documented (docs/09 § 11.5), de modo que la concentración por costo no se puede evaluar. Ningún ADR fija una estrategia multinube.

Prioridad: documentar la ruta de salida de Plataforma Northwind (valores del chart, secretos, publicación del CDN) y la exportación de la Base de Datos de Reservas y del Servidor de Identidad Northwind.

---

## 2. Concentración por Proveedor <!-- SECTION: Vendor Concentration -->

| # | Vendor | Component Count | % of Architecture | Lock Tier Distribution |
|---|---|---|---|---|
| 1 | Plataforma Northwind (operador interno de PostgreSQL gestionado, Kubernetes, Helm, ingress, CDN, secretos, colector) | 2 | 40 % | 0 L1, 2 L2, 0 L3 |
| 2 | Open source / comunidad (React 18, Java 21, Spring Boot 3.3) | 2 | 40 % | 0 L1, 0 L2, 2 L3 |
| 3 | Proveedor de Identidad Northwind (Keycloak 25; proveedor del producto Not documented) | 1 | 20 % | 0 L1, 1 L2, 0 L3 |

## 3. Capacidades Bloqueadas (L1) <!-- SECTION: Locked Capabilities -->

_Sin hallazgos en esta corrida._

## 4. Capacidades Propensas al Bloqueo (L2) <!-- SECTION: Lock-prone Capabilities -->

| # | Component / Capability | Vendor | Open Standard Used | Vendor Extension | Migration Risk |
|---|---|---|---|---|---|
| L2-01 | Base de Datos de Reservas | Plataforma Northwind (operador); PostgreSQL comunidad | SQL, JDBC, PostgreSQL 16 | Restricción de exclusión (ADR-102), LISTEN/NOTIFY para invalidar la caché (ADR-109) y operación gestionada con respaldo diario y PITR de 7 días (docs/06 § 8.3) | Medium |
| L2-02 | Servidor de Identidad Northwind | Keycloak (proveedor Not documented); operado por Proveedor de Identidad Northwind | OpenID Connect con PKCE, JWT RS256, JWKS (ADR-002) | Rol recepcion y atributo sede emitidos como claims desde la configuración de Keycloak (docs/05 § I-01); configuración del realm Not documented | Medium |
| L2-03 | Runtime y publicación en Plataforma Northwind | Plataforma Northwind | Kubernetes, Helm, OCI, OpenTelemetry, TLS 1.2+ (ADR-004, ADR-005) | Emisión de certificados, inyección de secretos, CDN y colector propios de la plataforma (ADR-005, ADR-107); versiones de Kubernetes y Helm Not documented | Medium |

## 5. Componentes Portables (L3) <!-- SECTION: Portable Components -->

| # | Component | Standard | Alternative Provider(s) |
|---|---|---|---|
| 1 | Servicio de Reservas (Java 21, Spring Boot 3.3) | REST con contrato OpenAPI 3.1, imagen de contenedor, JWT/OIDC (ADR-001, ADR-002) | Cualquier clúster Kubernetes; cualquier IdP compatible con OIDC |
| 2 | Portal de Reservas (React 18) | Archivos estáticos HTML/JS, OIDC con PKCE (ADR-107) | Cualquier CDN o almacenamiento de objetos con hosting estático |
| 3 | Telemetría (SDK de OpenTelemetry) | OpenTelemetry, W3C Trace Context (ADR-004) | Cualquier backend compatible con OTLP |

## 6. Ranking de Costo de Salida <!-- SECTION: Exit Cost Ranking -->

| # | Component | Vendor | Exit Cost | Blocking Factor |
|---|---|---|---|---|
| L2-03 | Runtime y publicación en Plataforma Northwind | Plataforma Northwind | Medium | Reescritura del chart de Helm, de los secretos y de la publicación (docs/02 principio 8); sin ruta de salida documentada |
| L2-01 | Base de Datos de Reservas | Plataforma Northwind; PostgreSQL comunidad | Medium | Migración de datos con la restricción de exclusión y LISTEN/NOTIFY; formato de exportación y ubicación del respaldo Not documented |
| L2-02 | Servidor de Identidad Northwind | Keycloak | Medium | Reconfigurar claims de rol y sede y migrar el almacén de cuentas; exportación del realm Not documented |

## 7. Mapa de Calor de Dependencia de Proveedor <!-- SECTION: Vendor Lock-in Heat Map -->

```
LOCK SEVERITY │
HIGH (L1)     │                          │                          │                          
              ├──────────────────────────┼──────────────────────────┼──────────────────────────
MID           │                          │                          │ [L2-01] [L2-02] [L2-03]  
              ├──────────────────────────┼──────────────────────────┼──────────────────────────
LOW (L3)      │                          │                          │                          
              └──────────────────────────┴──────────────────────────┴──────────────────────────
                LOW                       MID                       HIGH                      
                STRATEGIC IMPORTANCE →
```

## 8. Cinco Recomendaciones de Portabilidad <!-- SECTION: Top 5 Portability Recommendations -->

**1. Documentar la ruta de salida de Plataforma Northwind (L2-03)**
Separar en el chart de Helm los valores propios de la plataforma (certificados, secretos, ingress) de los generales, y registrar el procedimiento de reemplazo en un ADR. Reduce el costo de reescritura que admite el principio 8; acepta mantener un chart parametrizado.
_Fuente: docs/02-architecture-principles.md § 8; adr/ADR-005; docs/09-operational-considerations.md § 11.1_

**2. Definir la exportación y la alternativa a LISTEN/NOTIFY (L2-01)**
Documentar un volcado estándar (pg_dump) de la Base de Datos de Reservas, su ubicación y su prueba de restauración. Registrar cómo se invalida la caché si el motor no soporta LISTEN/NOTIFY (por ejemplo, TTL corto).
_Fuente: adr/ADR-109; adr/ADR-003; docs/09-operational-considerations.md § 11.3_

**3. Versionar la configuración del realm de Keycloak (L2-02)**
Exportar el realm (roles, atributo sede, mappers) a un repositorio y documentar los claims esperados por el Servicio de Reservas, para que cualquier IdP OIDC pueda reemplazarlo cambiando configuración. Reduce el riesgo al migrar; exige mantener el export.
_Fuente: adr/ADR-002; adr/ADR-105; docs/05-integration-points.md § I-01_

**4. Mantener el Portal de Reservas independiente del CDN (L2-03)**
Conservar el portal como archivos estáticos sin reglas propias del CDN y documentar el script de publicación. Permite pasar a otro CDN o almacenamiento de objetos con solo cambiar el destino.
_Fuente: adr/ADR-107; docs/06-technology-stack.md § 8.4_

**5. Registrar versiones y herramientas hoy Not documented (L2-03)**
Documentar las versiones de Kubernetes y Helm, la herramienta de CI/CD y el estado de la infraestructura como código, para poder evaluar un reemplazo. Completar también el costo mensual por proveedor.
_Fuente: docs/06-technology-stack.md § 8.4, § 8.7; docs/09-operational-considerations.md § 11.1, § 11.5_

---

## 9. Veredicto Resumen <!-- SECTION: Summary Verdict -->

La arquitectura se apoya en estándares abiertos (OIDC, OpenAPI, SQL, OpenTelemetry, Kubernetes) y no tiene capacidades L1. El riesgo dominante es la dependencia interna de Plataforma Northwind, con tres hallazgos L2 de costo de salida Medium. El mínimo de remediación es documentar la ruta de salida del runtime (L2-03), la exportación de la base (L2-01) y la configuración del realm (L2-02).

---

## 10. Brechas de Documentación <!-- SECTION: Documentation Gaps -->

- [ ] `[NOT DOCUMENTED]` Proveedor de Keycloak 25 — Proveedor o distribución y soporte del producto (docs/06-technology-stack.md § 8.6)
- [ ] `[NOT DOCUMENTED]` Kubernetes y Helm de Plataforma Northwind — Versiones (docs/06-technology-stack.md § 8.4)
- [ ] `[NOT DOCUMENTED]` Herramienta de CI/CD — Producto y proveedor (docs/06-technology-stack.md § 8.7)
- [ ] `[NOT DOCUMENTED]` Costo operativo mensual por proveedor — Costo mensual para evaluar concentración por costo (docs/09-operational-considerations.md § 11.5)
- [ ] `[NOT DOCUMENTED]` Base de Datos de Reservas — Ubicación del respaldo, formato de exportación, RTO y RPO (docs/09-operational-considerations.md § 11.3)
- [ ] `[NOT DOCUMENTED]` Servidor de Identidad Northwind — Configuración del realm y exportación del almacén de cuentas (docs/components/proveedor-de-identidad-northwind.md)
- [ ] `[NOT DOCUMENTED]` Infraestructura como código — Repositorio y gestión de estado (docs/09-operational-considerations.md § 11.1)

---

**Fuentes citadas**: `ARCHITECTURE.md`, `docs/06-technology-stack.md`, `docs/05-integration-points.md`, `docs/09-operational-considerations.md`, `docs/02-architecture-principles.md`
