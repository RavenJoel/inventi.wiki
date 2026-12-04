# Manual de administrador

Para el **Administrador** (soporte técnico de TI), que puede dar de alta, modificar, asignar e importar.
Las funciones de consulta están en el [Manual de usuario](Manual-de-usuario).

## 1. Roles
| Rol | Puede |
|---|---|
| **Administrador** | Todo: equipos, colaboradores, asignaciones, devoluciones, importación y reportes. |
| **Consulta** | Solo ver información, historial, resguardos y reportes. Cualquier intento de modificar responde 403. |

## 2. Dar de alta o modificar un equipo
1. **Equipos → Nuevo equipo**.
2. Captura **etiqueta interna** (ej. `EA-LAP-014`), **tipo**, **número de serie** y **sistema operativo** (obligatorios),
   y si los tienes: marca, modelo, fecha de compra, fin de garantía, solución de seguridad y su versión.
3. **Guardar**.

![Formulario de equipo](https://raw.githubusercontent.com/RavenJoel/inventi/master/docs/capturas/04-equipo-form.png)

Reglas que aplica el sistema:
- El número de serie se guarda en **mayúsculas y sin espacios**, y **no se puede repetir**.
- El fin de garantía no puede ser anterior a la fecha de compra, y la compra no puede ser futura.
- El estado **Asignado** no se elige en el formulario: lo pone la opción **Asignar** para que quede en el historial.
- Un equipo **De baja** ya no se puede modificar ni asignar.

Para modificar: ✏️ en el listado → cambia los datos → **Guardar**. Para dar de baja: cambia el estado a **De baja**.

## 3. Colaboradores
**Colaboradores** → formulario de la derecha: nombre, área, puesto y correo (único). Para alguien que dejó la empresa,
desmarca **Activo**: conserva su historial pero ya no aparece al asignar.

![Colaboradores](https://raw.githubusercontent.com/RavenJoel/inventi/master/docs/capturas/09-colaboradores.png)

## 4. Asignar un equipo y generar el resguardo
1. En **Equipos**, botón 👤 del equipo (debe estar **Disponible**).
2. Elige al **colaborador**, escribe el **estado en que se entrega** (ej. "Nuevo, con cargador y funda").
3. **Asignar y generar resguardo**: se abre el resguardo con folio `RES-<número>`.
4. **Imprimir o guardar como PDF**, recaba la firma del colaborador y archiva el documento.

![Asignar](https://raw.githubusercontent.com/RavenJoel/inventi/master/docs/capturas/05-asignar.png)

Si dos personas intentan asignar el mismo equipo al mismo tiempo, la base de datos solo acepta la primera.

## 5. Registrar una devolución
1. En **Asignaciones** del equipo, sección **Asignación activa**.
2. Escribe el **estado en que se recibe**; marca **Requiere reparación** si llega dañado.
3. **Registrar devolución**: el equipo queda **Disponible** o **En reparación**.

## 6. Importar desde el tablero de Monday
1. En Monday, exporta el tablero a Excel y guárdalo como **CSV UTF-8**.
2. **Importar** → selecciona el archivo → **Importar**.
3. Revisa el resumen: equipos cargados y renglones rechazados con su motivo.

![Importar](https://raw.githubusercontent.com/RavenJoel/inventi/master/docs/capturas/10-importar.png)

Columnas reconocidas (en cualquier orden, con o sin acentos): **Name/Etiqueta**, **Número de serie**,
**Sistema operativo**, **Tipo**, **Marca**, **Modelo**, **Estado**, **Fecha de compra**, **Fin de garantía**,
**Antivirus/Solución de seguridad**, **Notas**. Separador coma o punto y coma; fechas `dd/mm/aaaa` o `aaaa-mm-dd`.
Hay un ejemplo en [docs/ejemplo-monday.csv](https://github.com/RavenJoel/inventi/blob/master/docs/ejemplo-monday.csv).
Los equipos marcados como "Asignado" en Monday entran como **Disponibles** con una nota para registrar su asignación en InvenTI.

## <a name="crear-usuarios"></a>7. Crear usuarios del sistema
Los usuarios se crean en MySQL con la contraseña cifrada:
```bash
# 1. Genera el hash de la contraseña
java -cp target/classes com.joel.inventi.modelo.SeguridadUtil "ContraseñaSegura#2026"
```
```sql
-- 2. Inserta el usuario (rol ADMIN o CONSULTA)
INSERT INTO inventi.usuario (nombre_usuario, nombre, contrasena_hash, rol)
VALUES ('pespinosa', 'Nombre del usuario', '<hash generado>', 'CONSULTA');
```
Para quitar el acceso a alguien: `UPDATE inventi.usuario SET contrasena_hash = 'x' WHERE nombre_usuario = '...';`

## 8. Desbloquear una cuenta
```sql
UPDATE inventi.usuario SET intentos_fallidos = 0, bloqueado_hasta = NULL WHERE nombre_usuario = 'jefe.ti';
```

## 9. Consultar la bitácora
Cada alta, modificación, asignación, devolución e importación queda registrada:
```sql
SELECT fecha, usuario, accion, entidad, id_entidad, detalle FROM inventi.bitacora ORDER BY fecha DESC LIMIT 50;
```

## 10. Mantenimiento
| Tarea | Frecuencia | Cómo |
|---|---|---|
| Respaldo de la base de datos | Diario (automático) | [Plan de respaldo](Plan-de-respaldo-y-recuperacion) |
| Revisar garantías por vencer | Semanal | Tablero principal |
| Actualizar Java, GlassFish y librerías | Trimestral | [Instalación](Instalacion) → actualizar a una versión nueva |
| Revisar usuarios activos | Trimestral | `SELECT nombre_usuario, rol FROM inventi.usuario;` |
| Registrar cada instalación | En cada cambio | [Documento de implementación](Documento-de-implementacion) |
