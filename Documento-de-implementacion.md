# Documento de implementación

Registro de cada instalación o actualización de InvenTI: **qué** se instaló, **dónde**, **cuándo**, **quién**
fue responsable y **qué versión**. Se actualiza en cada cambio para poder rastrear errores y hacer rollback.

## Instalaciones

| Fecha | Versión | Ambiente | Dónde | Componentes | Responsable | Resultado |
|---|---|---|---|---|---|---|
| 2026-11-29 | 0.1.0-beta | Desarrollo | MacBook de soporte técnico (macOS 26) | GlassFish 8.0.5, MySQL 26.10, JDK 25, base `inventi` con datos de prueba | Joel Valdez | Correcto: pruebas funcionales aprobadas |
| 2026-11-29 | 0.1.1-beta | Integración continua | GitHub Actions (ubuntu-latest, Temurin 17) | Workflow `ci.yml` | Joel Valdez | Correcto: 16 pruebas JUnit en verde |
| 2026-12-03 | 1.0.0 | Desarrollo / QA | MacBook de soporte técnico | WAR v1.0.0, script `sql/inventi.sql`, documentación | Joel Valdez | Correcto: casos de prueba aprobados |
| _Pendiente_ | 1.0.0 | Producción | Servidor interno de Element Alliance, acceso por Tailscale | GlassFish 8, MySQL 8, HTTPS 8181, respaldo diario | Joel Valdez | Programado (issue #22) |

## Detalle de la versión 1.0.0
| Elemento | Valor |
|---|---|
| Artefacto | `InvenTI.war` (release [v1.0.0](https://github.com/RavenJoel/inventi/releases/tag/v1.0.0)) |
| Ruta de la aplicación | `/InvenTI` |
| Base de datos | `inventi` (5 tablas), script `sql/inventi.sql` |
| Usuario de base de datos | `inventi_app` (SELECT, INSERT, UPDATE) |
| Java | Compilado para Java 17 |
| Commit | Etiqueta `v1.0.0` en `master` |

## Pasos realizados
1. Respaldo previo de la base de datos (si existía).
2. Ejecución de `sql/inventi.sql` (instalación nueva).
3. Despliegue del WAR en GlassFish.
4. Prueba de humo: inicio de sesión, tablero, búsqueda, asignación y reportes.
5. Ejecución de los [casos de prueba](Casos-de-prueba).

## Cómo registrar una nueva instalación
Agrega un renglón a la tabla con la fecha, la versión (etiqueta de Git), el ambiente, el servidor,
el responsable y el resultado; si hubo rollback, anótalo y liga el issue del incidente.
