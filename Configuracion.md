# Configuración

## 1. Configuración del producto (archivos de configuración)

| Archivo | Ubicación | Qué configura |
|---|---|---|
| `db.properties` | `src/main/resources/` (en el WAR: `WEB-INF/classes/`) | Conexión a MySQL. **No se sube a GitHub.** |
| `db.properties.ejemplo` | `src/main/resources/` | Plantilla con las mismas llaves |
| `web.xml` | `src/main/webapp/WEB-INF/` | Tiempo de sesión, codificación UTF-8, páginas de error |
| `glassfish-web.xml` | `src/main/webapp/WEB-INF/` | Ruta de la aplicación (`/InvenTI`) |
| `ReglasNegocio.java` | `src/main/java/com/joel/inventi/modelo/` | Parámetros de las reglas del negocio |
| `pom.xml` | raíz | Versión de Java, dependencias y versión del producto |
| `.github/workflows/ci.yml` y `.travis.yml` | raíz | Integración continua |

### `db.properties`
```properties
db.url=jdbc:mysql://localhost:3306/inventi?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=America/Mexico_City&characterEncoding=UTF-8
db.usuario=inventi_app
db.contrasena=CambiaEstaContrasena#2026
```
| Llave | Descripción |
|---|---|
| `db.url` | Servidor, puerto y base de datos. En producción con MySQL en otro equipo, cambia `localhost` y usa `useSSL=true`. |
| `db.usuario` | Usuario de la aplicación (solo `SELECT`, `INSERT`, `UPDATE`). |
| `db.contrasena` | Contraseña de ese usuario. |

### `web.xml`
| Elemento | Valor | Motivo |
|---|---|---|
| `session-timeout` | 15 minutos | Requerimiento RA-02: la sesión expira por inactividad |
| `cookie-config/http-only` | `true` | La cookie de sesión no es accesible desde JavaScript |
| `request/response-character-encoding` | UTF-8 | Acentos y ñ correctos |
| `error-page` 403, 404 y 500 | `error.jsp` | Mensajes amigables sin detalles técnicos |

### Parámetros de las reglas del negocio (`ReglasNegocio.java`)
| Constante | Valor | Efecto |
|---|---|---|
| `MAX_INTENTOS` | 5 | Intentos fallidos antes de bloquear la cuenta |
| `MINUTOS_BLOQUEO` | 15 | Duración del bloqueo |
| `DIAS_AVISO_GARANTIA` | 30 | Anticipación del aviso de garantías por vencer en el tablero |

Después de cambiarlos, vuelve a compilar y desplegar el WAR.

## 2. Configuración de los requerimientos

### MySQL
- El script crea el usuario de la aplicación con privilegios mínimos:
  ```sql
  CREATE USER 'inventi_app'@'localhost' IDENTIFIED BY '<contraseña>';
  GRANT SELECT, INSERT, UPDATE ON inventi.* TO 'inventi_app'@'localhost';
  ```
  La aplicación **no puede borrar** registros: los equipos se dan de baja con un estado y las asignaciones se cierran.
- Cambiar la contraseña: `ALTER USER 'inventi_app'@'localhost' IDENTIFIED BY '<nueva>';` y actualizar `db.properties`.
- Para respaldos, crea un usuario aparte de solo lectura:
  ```sql
  CREATE USER 'inventi_respaldo'@'localhost' IDENTIFIED BY '<contraseña>';
  GRANT SELECT, LOCK TABLES, SHOW VIEW ON inventi.* TO 'inventi_respaldo'@'localhost';
  ```
- Zona horaria: `serverTimezone=America/Mexico_City` en la URL para que las fechas de entrega sean correctas.

### GlassFish
- No requiere un pool JDBC: el conector de MySQL viaja dentro del WAR.
- Puertos por defecto: 8080 (HTTP), 8181 (HTTPS), 4848 (consola de administración).
- En producción: `asadmin enable-secure-admin` y `asadmin change-admin-password`.
- Para que inicie con el equipo: `asadmin create-service` (Linux/Windows) o un `launchd` en macOS.

### Java
- Compila con `--release 17`; funciona con cualquier JDK 17 o superior. Verifica con `java -version`.

### Red
- En producción, el acceso es solo por la red privada de Tailscale y por HTTPS (puerto 8181).
