# Análisis de Dependencia de Proveedor — Reservas de Salas Northwind - Autoservicio de reservas de salas de reunión v1.10.4

**Fecha de análisis**: 2026-10-31  
**Fuente de arquitectura**: `ARCHITECTURE.md` v1.10.4 (Status: Released)  
**Analista**: Architecture Analysis Skill

---

## 1. Resumen Ejecutivo <!-- SECTION: Executive Summary -->

El stack usa estándares abiertos en todos los contenedores: React 18, Java 21 con Spring Boot 3.3, PostgreSQL 16, Keycloak 25, OpenAPI 3.1 y OpenTelemetry. Ningún proveedor comercial de nube o SaaS aparece en la documentación; no hay capacidad propietaria con API cerrada.

El bloqueo es interno: la dependencia de Plataforma Northwind. El hallazgo de mayor severidad es L1-01, la publicación del `Portal de Reservas` en el CDN de Plataforma Northwind, cuyo mecanismo no está documentado. El principio 8 reconoce que salir de la plataforma reescribe el chart de Helm, los secretos y la publicación (docs/02 § 8).

Resultado: 1 hallazgo L1, 3 L2 y 4 componentes L3 notables. Los 4 hallazgos tienen costo de salida Medium. Ningún ADR define una estrategia multinube; los ADR institucionales 001 a 005 fijan estándares abiertos. Concentración: Plataforma Northwind 25 %, componentes de código abierto 75 % (sin proveedor comercial único).

---

## 2. Concentración por Proveedor <!-- SECTION: Vendor Concentration -->

| # | Vendor | Component Count | % of Architecture | Lock Tier Distribution |
|---|---|---|---|---|
| 1 | Plataforma Northwind (plataforma interna: CDN, Kubernetes, Helm, secretos, colector) | 2 | 25 % | 1 L1, 1 L2 |
| 2 | Open source / comunidad (PostgreSQL, Keycloak, React, Java y Spring Boot, OpenAPI, OpenTelemetry) | 6 | 75 % | 2 L2, 4 L3 |

## 3. Capacidades Bloqueadas (L1) <!-- SECTION: Locked Capabilities -->

| # | Component / Capability | Vendor | Proprietary Surface | Exit Path | Exit Cost |
|---|---|---|---|---|---|
| L1-01 | Publicación del `Portal de Reservas` como archivos estáticos en el CDN de Plataforma Northwind | Plataforma Northwind | Mecanismo de publicación y configuración del CDN: Not documented; salir reescribe la publicación (docs/02 § 8, ADR-107) | Cualquier CDN o almacenamiento de objetos con hosting estático | Medium |

## 4. Capacidades Propensas al Bloqueo (L2) <!-- SECTION: Lock-prone Capabilities -->

| # | Component / Capability | Vendor | Open Standard Used | Vendor Extension | Migration Risk |
|---|---|---|---|---|---|
| L2-01 | `Base de Datos de Reservas` | Comunidad PostgreSQL, gestionada por Plataforma Northwind | SQL, JDBC, PostgreSQL 16 | Restricción de exclusión (ADR-102) y LISTEN/NOTIFY (ADR-109); gestión y respaldo PITR de la plataforma (ADR-003) | Medium |
| L2-02 | Despliegue del `Servicio de Reservas` en Kubernetes de Plataforma Northwind | Plataforma Northwind | Kubernetes, Helm, OCI, OpenTelemetry | Chart de Helm, gestor de secretos del clúster y colector de la plataforma (ADR-004, ADR-005) | Medium |
| L2-03 | `Proveedor de Identidad Northwind` | Comunidad Keycloak | OpenID Connect, PKCE, JWT RS256, JWKS | Rol `recepcion` y atributo `sede` en el token configurados en Keycloak (ADR-105) | Medium |

## 5. Componentes Portables (L3) <!-- SECTION: Portable Components -->

| # | Component | Standard | Alternative Provider(s) |
|---|---|---|---|
| 1 | `Servicio de Reservas` (Java 21, Spring Boot 3.3) | JVM, REST con contrato OpenAPI 3.1 (ADR-001) | Cualquier runtime de contenedores OCI |
| 2 | `Portal de Reservas` (React 18, TypeScript) | Archivos estáticos HTML, JS y CSS | Cualquier CDN o servidor web estático |
| 3 | Telemetría (SDK de OpenTelemetry) | OpenTelemetry, W3C Trace Context (ADR-004) | Cualquier backend compatible con OTLP |
| 4 | Contrato de la API | OpenAPI 3.1, RFC 9457 (ADR-001) | Cualquier implementación del contrato |

## 6. Ranking de Costo de Salida <!-- SECTION: Exit Cost Ranking -->

| # | Component | Vendor | Exit Cost | Blocking Factor |
|---|---|---|---|---|
| L1-01 | Publicación en el CDN de Plataforma Northwind | Plataforma Northwind | Medium | Mecanismo de publicación Not documented; reescritura de la publicación |
| L2-02 | Despliegue en Kubernetes de Plataforma Northwind | Plataforma Northwind | Medium | Reescritura del chart de Helm y de los secretos |
| L2-01 | `Base de Datos de Reservas` | Comunidad PostgreSQL, gestionada por Plataforma Northwind | Medium | Dependencia de la restricción de exclusión y LISTEN/NOTIFY; exportación estándar (SQL dump) |
| L2-03 | `Proveedor de Identidad Northwind` | Comunidad Keycloak | Medium | Mapeo de rol `recepcion` y atributo `sede` a otro IdP OIDC |

## 7. Mapa de Calor de Dependencia de Proveedor <!-- SECTION: Vendor Lock-in Heat Map -->

```
LOCK SEVERITY │
HIGH (L1)     │                          │                          │ [L1-01]                  
              ├──────────────────────────┼──────────────────────────┼──────────────────────────
MID           │                          │                          │ [L2-01] [L2-02] [L2-03]  
              ├──────────────────────────┼──────────────────────────┼──────────────────────────
LOW (L3)      │                          │                          │                          
              └──────────────────────────┴──────────────────────────┴──────────────────────────
                LOW                       MID                       HIGH                      
                STRATEGIC IMPORTANCE →
```

## 8. Cinco Recomendaciones de Portabilidad <!-- SECTION: Top 5 Portability Recommendations -->

**1. Documentar y aislar la publicación en el CDN (L1-01)**
Documentar el mecanismo de publicación del CDN y mantener el build del `Portal de Reservas` como artefacto estático neutro, publicado por un paso de CI aislado. Reduce el riesgo de reescritura de L1-01 a un cambio de un paso.
_Fuente: docs/02-architecture-principles.md § 8; adr/ADR-107_

**2. Separar el chart de Helm de los valores de la plataforma (L2-02)**
Parametrizar en `values.yaml` los secretos, el ingress y el destino de OTLP, sin referencias fijas a Plataforma Northwind. Acepta mantener una capa de valores por entorno; reduce el costo de salida de L2-02.
_Fuente: adr/ADR-005; docs/09-operational-considerations.md § 11.1_

**3. Registrar las extensiones PostgreSQL y probar contra PostgreSQL estándar (L2-01)**
Listar las extensiones que exige la restricción de exclusión (ADR-102) y ejecutar las migraciones de Flyway en CI contra PostgreSQL 16 vanilla. Acepta un job de CI adicional; confirma que L2-01 migra con SQL dump estándar.
_Fuente: adr/ADR-102; adr/ADR-109; docs/06-technology-stack.md § 8.3_

**4. Exportar la configuración del realm y limitar claims a estándares (L2-03)**
Versionar el export del realm de Keycloak y documentar el contrato de claims `recepcion` y `sede`, de modo que otro IdP OIDC los emita. Reduce el riesgo de L2-03 sin cambiar el código del `Servicio de Reservas`.
_Fuente: adr/ADR-002; adr/ADR-105_

**5. Registrar una decisión de portabilidad frente a Plataforma Northwind (L1-01)**
Emitir un ADR que fije la dependencia de Plataforma Northwind como aceptada, con su criterio de salida (CDN, Helm, secretos). Hoy ningún ADR cubre una estrategia multinube o de salida.
_Fuente: docs/02-architecture-principles.md § 8_

---

## 9. Veredicto Resumen <!-- SECTION: Summary Verdict -->

La arquitectura se apoya en estándares abiertos (SQL, OIDC, OpenAPI, OpenTelemetry, Kubernetes) y no tiene dependencia de un proveedor comercial. El riesgo dominante es la dependencia interna de Plataforma Northwind (CDN, Helm, secretos, colector), con costo de salida Medium en los 4 hallazgos. El conjunto mínimo de remediación: documentar el mecanismo del CDN, parametrizar el chart de Helm y registrar un ADR de salida.

---

## 10. Brechas de Documentación <!-- SECTION: Documentation Gaps -->

- [ ] `[NOT DOCUMENTED]` Mecanismo de publicación del CDN de Plataforma Northwind — API o herramienta de publicación y formato de configuración (docs/06-technology-stack.md § 8.4 o docs/09-operational-considerations.md § 11.1)
- [ ] `[NOT DOCUMENTED]` Versiones de Kubernetes y Helm — Versión de ambos (docs/06-technology-stack.md § 8.4)
- [ ] `[NOT DOCUMENTED]` Costo operativo mensual por proveedor — Costo mensual para calcular la concentración por costo (docs/09-operational-considerations.md § 11.5)
- [ ] `[NOT DOCUMENTED]` Herramienta de CI/CD — Nombre del producto y proveedor (docs/06-technology-stack.md § 8.7)
- [ ] `[NOT DOCUMENTED]` Extensiones de PostgreSQL y ruta de exportación de datos — Extensiones requeridas por la restricción de exclusión y procedimiento de exportación (docs/components/reservas-de-salas-northwind/03-base-de-datos-de-reservas.md; docs/09-operational-considerations.md § 11.3)
- [ ] `[NOT DOCUMENTED]` Estrategia multinube o de salida — Ningún ADR la define (adr/ (sección 12 de ARCHITECTURE.md))

---

**Fuentes citadas**: `ARCHITECTURE.md`, `docs/06-technology-stack.md`, `docs/05-integration-points.md`, `docs/09-operational-considerations.md`, `docs/02-architecture-principles.md`
