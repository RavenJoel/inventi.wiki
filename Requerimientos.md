# Requerimientos

## Servidores

| Componente | Versión probada | Mínimo | Uso |
|---|---|---|---|
| Servidor de aplicaciones | Eclipse GlassFish **8.0.5** (Jakarta EE 11) | Servidor compatible con Jakarta EE 11 Web Profile (Servlet 6.1, JSP 4.0, JSTL 3.0) | Ejecuta el WAR |
| Servidor web | El conector HTTP de GlassFish (puerto 8080; 8181 con HTTPS) | — | Atiende al navegador |
| Base de datos | MySQL **26.10** (Homebrew) | MySQL **8.0.16** (por los `CHECK` y columnas generadas) | Datos del inventario |
| Sistema operativo | macOS 26 (desarrollo) | Linux, macOS o Windows con JDK 17 | — |

**Hardware sugerido para producción** (≈200 equipos y pocos usuarios simultáneos): 2 vCPU, 4 GB de RAM,
20 GB de disco para el sistema y un **segundo disco o unidad de red para los respaldos**.

## Java

| Elemento | Versión |
|---|---|
| Versión de compilación | Java **17** (`maven.compiler.release` = 17) |
| JDK probado | Eclipse Temurin **25** (LTS) en desarrollo; Temurin 17 en la integración continua |
| Herramienta de construcción | Apache Maven 3.9 (incluido en NetBeans 31) |

## Paquetes adicionales

| Paquete | Versión | Alcance | Para qué |
|---|---|---|---|
| `jakarta.platform:jakarta.jakartaee-api` | 11.0.0 | provided (lo aporta GlassFish) | Servlets, JSP, JSTL |
| `com.mysql:mysql-connector-j` | 9.4.0 | se empaqueta en el WAR | Conexión JDBC con MySQL |
| `org.junit.jupiter:junit-jupiter-api` y `-engine` | 5.11.0 | test | Pruebas unitarias |
| Bootstrap | 5.3.3 (CDN jsDelivr) | navegador | Estilos y diseño responsivo |
| Bootstrap Icons | 1.11.3 (CDN jsDelivr) | navegador | Íconos |

> Bootstrap se carga desde internet. Si el servidor no tiene salida a internet, descarga los archivos y cambia
> las ligas en `WEB-INF/includes/head.jspf` y `pie.jspf`.

## Clientes

Navegadores actuales: Chrome, Safari, Edge o Firefox, en computadora o celular. No requiere instalar nada.

## Herramientas de desarrollo (opcionales)

Apache NetBeans 31 · Git 2.4x · GitHub CLI (`gh`) · MySQL Workbench.
