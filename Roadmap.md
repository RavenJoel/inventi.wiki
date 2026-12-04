# Roadmap

Requerimientos que se implementarán en versiones futuras. Cada uno está registrado como issue en GitHub.

## Versión 1.1 — Operación en producción (milestone GA)
| Issue | Requerimiento | Prioridad |
|---|---|---|
| [#22](https://github.com/RavenJoel/inventi/issues/22) | RA-02 Despliegue en el servidor interno con HTTPS y acceso por Tailscale | Alta |
| [#21](https://github.com/RavenJoel/inventi/issues/21) | RA-05 Respaldo automático diario programado (script ya incluido en `scripts/respaldo.sh`) | Alta |
| [#20](https://github.com/RavenJoel/inventi/issues/20) | RF-14 Aviso semanal por correo de garantías por vencer | Baja |
| [#25](https://github.com/RavenJoel/inventi/issues/25) | Pruebas de estrés: máximo de usuarios y conexiones simultáneas | Baja |

## Versión 2.0 — Arquitectura
| Issue | Requerimiento | Prioridad |
|---|---|---|
| [#23](https://github.com/RavenJoel/inventi/issues/23) | Separar la aplicación en microservicios (autenticación, inventario, asignaciones, reportes) con API Gateway, como se planteó en la Fase 2 | Media |
| — | Publicación opcional en la nube (contenedor con Payara/GlassFish y MySQL administrado, por ejemplo en Heroku) | Baja |
| — | Pruebas de integración automatizadas contra una base de datos de prueba | Media |

## Ideas para después (fuera del alcance de la versión 1)
| Issue | Idea |
|---|---|
| [#27](https://github.com/RavenJoel/inventi/issues/27) | Detección automática de equipos en la red |
| [#28](https://github.com/RavenJoel/inventi/issues/28) | Integración con la consola de la nueva solución endpoint |
| [#29](https://github.com/RavenJoel/inventi/issues/29) | Aplicación móvil nativa |
| [#30](https://github.com/RavenJoel/inventi/issues/30) | Firma electrónica del resguardo |
| [#31](https://github.com/RavenJoel/inventi/issues/31) | Sincronización continua con Monday |
| — | Inicio de sesión con la cuenta de Microsoft 365 de la empresa |
| — | Etiquetas con código QR para cada equipo |

El seguimiento de estas tareas está en el tablero de Zube y en los [milestones](https://github.com/RavenJoel/inventi/milestones).
