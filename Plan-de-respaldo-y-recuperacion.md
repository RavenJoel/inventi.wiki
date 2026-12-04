# Plan de respaldo y recuperación

## 1. Qué se respalda
| Elemento | Dónde está | Respaldo |
|---|---|---|
| **Código fuente** | GitHub (`master`, `develop`, ramas y etiquetas) | GitHub es el respaldo; además, cada versión tiene su release con el WAR |
| **WAR de cada versión** | Releases de GitHub | Se conserva el de cada versión para poder regresar |
| **Base de datos** `inventi` | Servidor MySQL | `scripts/respaldo.sh`: diario, comprimido, en **otro disco**, se conservan 30 días |
| **Configuración** (`db.properties`, certificados) | Servidor | Copia cifrada en la bóveda de contraseñas del área de TI |

> Regla principal: **el respaldo nunca se guarda en el mismo disco que la base de datos.**

## 2. Respaldo automático de la base de datos
```bash
sudo mkdir -p /opt/inventi && sudo cp scripts/respaldo.sh /opt/inventi/
# crontab -e   (todos los días a las 2:30 a. m.)
30 2 * * *  MYSQL_PWD='<contraseña>' DESTINO=/Volumes/Respaldos/inventi /opt/inventi/respaldo.sh >> /var/log/inventi-respaldo.log 2>&1
```
Respaldo manual antes de cada actualización:
```bash
mysqldump --single-transaction -u inventi_respaldo -p inventi | gzip > inventi-antes-v1.1.sql.gz
```
**Verificación mensual:** restaurar el último respaldo en una base de prueba (`inventi_prueba`) y revisar que el
número de equipos coincida.

## 3. Restauración de la base de datos
```bash
mysql -u root -p -e "DROP DATABASE IF EXISTS inventi; CREATE DATABASE inventi CHARACTER SET utf8mb4;"
gunzip < /Volumes/Respaldos/inventi/inventi-20261203-0230.sql.gz | mysql -u root -p inventi
mysql -u root -p -e "GRANT SELECT, INSERT, UPDATE ON inventi.* TO 'inventi_app'@'localhost';"
```
Después, entra a InvenTI y revisa el tablero y la búsqueda (prueba de humo).

## 4. Rollback de una versión
Si una versión nueva falla después de instalarla:
1. Volver a desplegar el WAR de la versión anterior (de su release en GitHub):
   `asadmin redeploy --name InvenTI InvenTI-v1.0.0.war`
2. Si la versión nueva cambió la base de datos, restaurar el respaldo tomado **antes** de la actualización (sección 3).
3. Registrar el incidente y el rollback en el [Documento de implementación](Documento-de-implementacion) y abrir un issue.

## 5. Contingencias
| Situación | Qué hacer | Tiempo objetivo |
|---|---|---|
| Se cae GlassFish | `asadmin restart-domain`; revisar `domains/domain1/logs/server.log` | 15 min |
| MySQL no responde | `brew services restart mysql` o `systemctl restart mysql`; revisar el log de errores | 15 min |
| Falla el disco del servidor | Instalar en otro equipo ([Instalación](Instalacion) 3.1) y restaurar el último respaldo | 4 h |
| Datos borrados o modificados por error | Consultar la `bitacora`; restaurar el respaldo en `inventi_prueba` y recuperar los registros | 2 h |
| Sospecha de acceso no autorizado | Cambiar contraseñas de usuarios y de `inventi_app`, revisar la bitácora y los logs | Inmediato |
| No hay acceso al servidor | El último reporte exportado a Excel sirve como consulta temporal | — |

## 6. Contactos
| Rol | Responsable |
|---|---|
| Responsable técnico de InvenTI | Soporte técnico de TI (Joel Valdez) |
| Dueño del sistema y aprobación de cambios | Jefe de TI |
