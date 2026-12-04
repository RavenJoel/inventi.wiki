# Casos de prueba

Las pruebas se hicieron en tres niveles: **unitarias** (automáticas, JUnit 5), **funcionales** (manuales, sobre la
aplicación desplegada) y de **seguridad**. Ambiente: MacBook de desarrollo, GlassFish 8.0.5, MySQL 26.10,
datos de `sql/inventi.sql`. Fecha de ejecución: **3 de diciembre de 2026**. Responsable: Joel Valdez.

## 1. Pruebas unitarias (automáticas)
Se ejecutan con `mvn test` y en [GitHub Actions](https://github.com/RavenJoel/inventi/actions) en cada push y pull request.

| Clase | Pruebas | Qué valida | Resultado |
|---|---|---|---|
| `ValidadorTest` | 5 | Datos obligatorios del equipo, serie normalizada, garantía posterior a la compra, correo del colaborador | ✅ 5/5 |
| `ReglasNegocioTest` | 4 | Solo se asigna un equipo disponible, estado tras devolución, garantías por vencer, bloqueo por intentos | ✅ 4/4 |
| `SeguridadUtilTest` | 3 | Cifrado PBKDF2: verificación, sal aleatoria, hash mal formado | ✅ 3/3 |
| `ImportadorCSVTest` | 4 | CSV de Monday: encabezados en desorden, renglones inválidos, comillas y punto y coma, estado "Asignado" | ✅ 4/4 |
| **Total** | **16** | | **✅ 16/16, 0 fallas** |

## 2. Pruebas funcionales y de seguridad (manuales)

| ID | Caso | Pasos | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|---|
| CP-01 | Inicio de sesión correcto | Entrar con `jvaldez` / `Inventi#2026` | Abre el tablero | Abrió el tablero | ✅ Aprobado |
| CP-02 | Acceso sin sesión | Abrir `/InvenTI/equipos` sin haber entrado | Redirige al login | Redirigió a `/login` | ✅ Aprobado |
| CP-03 | Alta de equipo válido | Nuevo equipo con serie `hp450 g10 020` | Se guarda con la serie `HP450G10020` | Guardado y serie normalizada | ✅ Aprobado |
| CP-04 | Serie duplicada | Alta de otro equipo con serie ` Hp450G10020 ` | Rechaza: ya existe la serie | Mensaje "Ya existe un equipo con esa etiqueta o con ese número de serie" | ✅ Aprobado |
| CP-05 | Garantía antes de la compra | Compra 01/06/2026, garantía 01/01/2026 | Rechaza el formulario | Mensaje "El fin de la garantía no puede ser anterior a la fecha de compra" | ✅ Aprobado |
| CP-06 | Asignar equipo disponible | Asignar EA-LAP-020 a un colaborador | Queda asignado y abre el resguardo | Abrió el resguardo `RES-7` | ✅ Aprobado |
| CP-07 | Asignar equipo ya asignado | Enviar otra asignación del mismo equipo | Rechaza la asignación | Mensaje "El equipo no está disponible para asignarse" | ✅ Aprobado |
| CP-08 | Devolución con daño | Registrar devolución marcando "Requiere reparación" | El equipo queda "En reparación" y el historial guarda la devolución | Estado "En reparación"; historial completo | ✅ Aprobado |
| CP-09 | Importación desde Monday | Importar CSV con 4 renglones (uno sin serie) | 3 cargados, 1 rechazado con su motivo | 3 cargados; "Renglón 5: El número de serie es obligatorio" | ✅ Aprobado |
| CP-10 | Rol Consulta | Entrar con `jefe.ti`; intentar guardar un equipo y abrir Importar | Solo consulta: 403 al modificar; reportes visibles | POST y Importar respondieron 403; reportes 200 | ✅ Aprobado |
| CP-11 | Bloqueo por intentos fallidos | 5 contraseñas incorrectas con `jefe.ti` y luego la correcta | La cuenta queda bloqueada 15 minutos; otros usuarios no se afectan | Bloqueada aun con la contraseña correcta; `jvaldez` entra normal | ✅ Aprobado |
| CP-12 | Inyección SQL en la búsqueda | Buscar `' OR '1'='1` | No muestra datos de más ni errores | "No se encontraron equipos", HTTP 200 | ✅ Aprobado |
| CP-13 | Código malicioso (XSS) | Colaborador llamado `<script>alert(1)</script>` | Se muestra como texto, no se ejecuta | Se mostró escapado (`&lt;script&gt;`) | ✅ Aprobado |
| CP-14 | Exportar a Excel | Reportes → Exportar inventario a Excel | Descarga CSV UTF-8 con BOM | `text/csv;charset=UTF-8` con BOM; 10 equipos | ✅ Aprobado |
| CP-15 | Equipo de baja | Intentar modificar EA-TAB-001 (De baja) | Rechaza la modificación | Mensaje "Un equipo dado de baja ya no se puede modificar" | ✅ Aprobado |

**Resultado:** 15 de 15 casos aprobados. No se encontraron defectos.

![Importación](https://raw.githubusercontent.com/RavenJoel/inventi/master/docs/capturas/10-importar.png)

## 3. Pendientes de prueba (versión 1.1)
- Pruebas de estrés (máximo de usuarios y conexiones simultáneas) — issue [#25](https://github.com/RavenJoel/inventi/issues/25).
- Prueba de restauración del respaldo en el servidor de producción — [Plan de respaldo](Plan-de-respaldo-y-recuperacion).
