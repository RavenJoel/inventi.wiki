# Instalación

## 1. ¿Cómo instalar el ambiente de desarrollo?

Probado en macOS con Homebrew; en Windows o Linux los pasos son equivalentes.

### 1.1 Instalar las herramientas
```bash
brew install --cask temurin          # JDK (17 o superior)
brew install mysql git gh            # MySQL, Git y GitHub CLI
brew services start mysql            # deja MySQL corriendo como servicio
brew install --cask netbeans         # IDE con Maven integrado (opcional)
```
Descarga **Eclipse GlassFish 8.0.5** de <https://glassfish.org/download> y descomprímelo (por ejemplo en `~/glassfish8`).
En NetBeans: **Tools → Servers → Add Server → GlassFish Server** y selecciona esa carpeta.

### 1.2 Obtener el código
```bash
git clone https://github.com/RavenJoel/inventi.git
cd inventi
git checkout develop
```

### 1.3 Crear la base de datos
```bash
mysql -u root -p < sql/inventi.sql      # si root no tiene contraseña:  mysql -u root < sql/inventi.sql
```
El script crea la base `inventi`, el usuario de la aplicación `inventi_app` (solo `SELECT`, `INSERT` y `UPDATE`),
las tablas con sus reglas y datos de prueba ficticios. Comprobación:
```bash
mysql -u root -e "SELECT etiqueta, estado FROM inventi.equipo;"
```

### 1.4 Configurar la conexión
```bash
cp src/main/resources/db.properties.ejemplo src/main/resources/db.properties
```
Ajusta la contraseña si la cambiaste (ver [Configuración](Configuracion)). Puedes probar la conexión con clic derecho
sobre `ConexionBD.java` → **Run File**.

### 1.5 Ejecutar
- **NetBeans:** File → Open Project → carpeta `inventi` → clic derecho → **Run** (elige GlassFish).
- **Terminal:**
  ```bash
  mvn package
  ~/glassfish8/bin/asadmin start-domain
  ~/glassfish8/bin/asadmin deploy --force=true target/InvenTI.war
  ```
Abre <http://localhost:8080/InvenTI> y entra con `jvaldez` / `Inventi#2026`.

## 2. ¿Cómo ejecutar pruebas manualmente?

### 2.1 Pruebas unitarias (JUnit 5)
```bash
mvn test                                   # las 16 pruebas
mvn -Dtest=ValidadorTest test              # una sola clase
mvn -Dtest=ReglasNegocioTest#bloqueoPorIntentos test   # un solo método
```
En NetBeans: clic derecho sobre el proyecto → **Test**, o sobre una clase de prueba → **Test File**.
Los reportes quedan en `target/surefire-reports/`. Las mismas pruebas se ejecutan solas en
[GitHub Actions](https://github.com/RavenJoel/inventi/actions) en cada push y pull request.

### 2.2 Pruebas funcionales
Con la aplicación corriendo, sigue los pasos de cada caso de la página [Casos de prueba](Casos-de-prueba)
(inicio de sesión, alta de equipo, serie duplicada, asignación, devolución, importación, rol de consulta, etc.)
y compara el resultado con el esperado. Para volver a los datos iniciales, ejecuta de nuevo `sql/inventi.sql`.

## 3. ¿Cómo implementar la solución en producción?

### 3.1 Ambiente local (servidor interno de la empresa) — opción elegida
1. Instala JDK 17+, MySQL 8 y GlassFish 8 en el servidor (pasos de la sección 1.1, sin NetBeans).
2. Ejecuta `sql/inventi.sql` **sin los datos de prueba** (borra la sección de `INSERT` de colaboradores, equipos y
   asignaciones) y cambia la contraseña de `inventi_app`.
3. Crea el usuario administrador real (ver [Manual de administrador](Manual-de-administrador#crear-usuarios)).
4. Prepara el WAR con la conexión real (la contraseña nunca se sube a GitHub):
   - **Opción A:** compila tú con tu `db.properties` real: `mvn package` → `target/InvenTI.war`.
   - **Opción B:** descarga `InvenTI.war` de la [release v1.0.0](https://github.com/RavenJoel/inventi/releases/tag/v1.0.0)
     (trae la conexión de prueba) y reemplaza su configuración:
     ```bash
     mkdir -p WEB-INF/classes && cp db.properties WEB-INF/classes/
     jar uf InvenTI.war WEB-INF/classes/db.properties
     ```
5. Despliega:
   ```bash
   asadmin start-domain
   asadmin deploy --contextroot InvenTI InvenTI.war
   asadmin enable-secure-admin       # consola de administración solo por HTTPS
   ```
6. Usa el puerto **8181 (HTTPS)** con un certificado de la empresa y permite el acceso solo desde la red
   privada de **Tailscale** (por ejemplo `https://inventi.<tailnet>.ts.net:8181/InvenTI`).
7. Programa el respaldo diario (`scripts/respaldo.sh`, ver [Plan de respaldo](Plan-de-respaldo-y-recuperacion)).
8. Registra la instalación en el [Documento de implementación](Documento-de-implementacion).

**Actualizar a una versión nueva:** respaldo de la base → `asadmin redeploy --name InvenTI InvenTI.war` →
prueba de humo (login, tablero, búsqueda). Si falla, se aplica el rollback del plan de respaldo.

### 3.2 En la nube (Heroku u otro proveedor)
La primera versión se instaló en un servidor interno porque el inventario contiene datos personales y la
empresa ya cuenta con Tailscale. Para publicarla en la nube se necesitaría:
- Un contenedor (Dockerfile) con GlassFish o Payara y el WAR, porque Heroku no ofrece GlassFish nativo.
- Una base MySQL administrada (por ejemplo el complemento JawsDB) y las credenciales en variables de entorno.
- Un plan de pago: Heroku ya no tiene plan gratuito.

Está registrado en el [Roadmap](Roadmap) como mejora futura.
