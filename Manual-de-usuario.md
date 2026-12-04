# Manual de usuario

Este manual es para las personas que **consultan** el inventario, por ejemplo el jefe de TI (rol **Consulta**),
y explica las funciones que también usa el administrador. Las tareas de alta, asignación e importación están
en el [Manual de administrador](Manual-de-administrador).

> InvenTI funciona en el navegador (Chrome, Safari o Edge), en computadora o en celular. No necesitas instalar nada.

## 1. Entrar al sistema
1. Abre la dirección de InvenTI que te dio el área de TI (en pruebas: <http://localhost:8080/InvenTI>).
2. Escribe tu **usuario** y tu **contraseña** y presiona **Entrar**.

![Inicio de sesión](https://raw.githubusercontent.com/RavenJoel/inventi/master/docs/capturas/01-login.png)

- Si te equivocas **5 veces seguidas**, la cuenta se bloquea **15 minutos** por seguridad. Espera o pide al
  administrador que la desbloquee.
- Si no usas el sistema durante **15 minutos**, la sesión se cierra sola y tendrás que entrar de nuevo.

## 2. Tablero principal
Es la primera pantalla. Muestra:
- **Totales** de equipos y cuántos están disponibles, asignados, en reparación o de baja.
- **Equipos por sistema operativo** (Windows, macOS, iOS, Android).
- **Garantías que vencen en los próximos 30 días**, en rojo, con el colaborador que tiene el equipo.
- **Últimos movimientos** de entregas y devoluciones.

![Tablero](https://raw.githubusercontent.com/RavenJoel/inventi/master/docs/capturas/02-tablero.png)

En la esquina superior derecha hay un **buscador**: escribe una serie, una etiqueta o el nombre de un colaborador.

## 3. Consultar equipos
Menú **Equipos**. Puedes:
- **Buscar** por etiqueta, número de serie, marca, modelo o nombre del colaborador.
- **Filtrar por estado** (Disponible, Asignado, En reparación, De baja).
- Ver la **solución de seguridad** (antivirus) y **quién lo tiene** hoy.

![Equipos](https://raw.githubusercontent.com/RavenJoel/inventi/master/docs/capturas/03-equipos.png)

Con el rol **Consulta** no aparecen el botón **Nuevo equipo** ni el menú **Importar**, y cualquier intento de guardar
cambios muestra "No tienes permiso para esta acción".

![Vista con rol Consulta](https://raw.githubusercontent.com/RavenJoel/inventi/master/docs/capturas/11-rol-consulta.png)

Botones de cada renglón:
- ✏️ **Ver**: todos los datos del equipo y su historial de asignaciones.
- 👤 **Asignaciones**: quién lo tiene, desde cuándo y quién lo tuvo antes.

## 4. Ver el historial de un equipo
En **Asignaciones** verás la asignación activa y, abajo, el **historial completo**: cada colaborador, fechas de
entrega y devolución y el estado en que se entregó y se recibió. El ícono 📄 abre el **resguardo** de cada entrega.

![Historial](https://raw.githubusercontent.com/RavenJoel/inventi/master/docs/capturas/07-historial.png)

## 5. Consultar colaboradores
Menú **Colaboradores**: lista con área, puesto y cuántos equipos tiene cada uno. Con 👁️ ves **todos los equipos
que ha tenido** esa persona.

## 6. Reportes y exportar a Excel
Menú **Reportes**: equipos por estado, por sistema operativo, por solución de seguridad y por área.
El botón **Exportar inventario a Excel** descarga un archivo CSV que se abre directamente en Excel con acentos correctos.

![Reportes](https://raw.githubusercontent.com/RavenJoel/inventi/master/docs/capturas/08-reportes.png)

## 7. Ver o imprimir un resguardo
Desde el historial, el ícono 📄 abre el resguardo. El botón **Imprimir o guardar como PDF** usa la impresión del
navegador; elige "Guardar como PDF" para tener el archivo.

![Resguardo](https://raw.githubusercontent.com/RavenJoel/inventi/master/docs/capturas/06-resguardo.png)

## 8. Salir
Botón **Salir** en la esquina superior derecha. Ciérrala siempre si usas un equipo compartido.

## Preguntas frecuentes
| Situación | Qué hacer |
|---|---|
| "Usuario o contraseña incorrectos" | Revisa mayúsculas y minúsculas. Al quinto intento la cuenta se bloquea 15 minutos. |
| "No tienes permiso para esta acción" | Tu rol es **Consulta**: puedes ver, pero no modificar. Pide el cambio al administrador. |
| No aparece un equipo | Quita el filtro de estado y busca por número de serie. |
| El Excel muestra símbolos raros | Ábrelo con doble clic (no con "Importar"); el archivo ya viene en UTF-8. |
