**Cliente:** Software-Seguro
**Aplicación / Entorno:** Laboratorio "Logs" (`https://chl-7ce3f8ed-f766-4d1b-b479-c00f6f6246bf-logs.softwareseguro.com.ar/`)
**Ventana de prueba:** 30/11/2026 a 30/11/2026
**Fecha:** 30/11/2026 | **Clasificación:** Confidencial
**Elaborado por:** Juan Arones

---

## 1. Resumen Ejecutivo

### 1.1 Objetivo del Análisis
Descubrir el usuario administrador y su contraseña, aprovechando una vulnerabilidad de inyección SQL en el registro de User-Agent de la página web.

### 1.2 Nivel de Riesgo
**Crítico**

### 1.3 Resultados Clave e Impacto al Negocio
*   **Total de hallazgos:** `1` (Crítico).
*   **Riesgo más importante:** Inyección SQL (SQLi) en el campo `User-Agent`. La aplicación guarda este valor en la base de datos sin sanitizarlo, permitiendo a un atacante ejecutar consultas SQL arbitrarias y extraer información sensible como nombres de tablas, usuarios y contraseñas.
*   **Fortalezas observadas:** La aplicación refleja los logs en una sección visible (`/logs`), pero no implementa consultas parametrizadas para el User-Agent.

### 1.4 Prioridades de Remediación
1. **Prioridad Crítica:** Implementar Consultas Parametrizadas (Prepared Statements) para separar la lógica SQL de los datos ingresados por el usuario.
2. **Prioridad Media:** Sanitizar el campo `User-Agent` antes de almacenarlo o mostrarlo en la interfaz.

---

## 2. Detalles Técnicos

*   **ID:** PT-01
*   **Título del Hallazgo:** Inyección SQL (SQLi) en el registro de User-Agent
*   **Gravedad:** Crítico
*   **CVSS Base:** 9.1
*   **CWE:** `CWE-89` (Improper Neutralization of Special Elements used in an SQL Command)
*   **Activo Afectado:** Endpoint `/index.php` (Método `GET`) y página `/logs`.
*   **Estado:** Abierto

---

## 3. Métricas CVSS
*   **Versión CVSS:** 3.1
*   **Puntuación Base:** 9.1
*   **Severidad:** Crítica
*   **Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N`

---

## 4. Prueba de Concepto (PoC)

### Descripción
La aplicación web registra cada visita en una tabla de logs, almacenando el `User-Agent` del navegador. Al interceptar la petición con Burp Suite y modificar el `User-Agent` con un payload de inyección SQL, el atacante puede manipular la consulta que se ejecuta en la base de datos SQLite subyacente. Utilizando la función `GROUP_CONCAT` y consultas a `sqlite_master`, es posible extraer los nombres de las tablas y, posteriormente, el nombre del usuario administrador y su contraseña.

### Pasos de Reproducción
1. Interceptar la petición principal con Burp Suite.
2. Modificar el `User-Agent` con el payload: `'||(SELECT GROUP_CONCAT(name) FROM sqlite_master WHERE type='table')||'`.
3. Enviar la petición. Luego, acceder a la página `/logs` y recargar. El nombre de las tablas aparece en la columna "Dispositivo" (ej. `logs,sqlite_sequence,users`).
4. Modificar el `User-Agent` con el payload: `'||(SELECT username FROM users LIMIT 1)||'`.
5. Enviar la petición y recargar `/logs`. El nombre del administrador (`admin`) aparece en la tabla.
6. Modificar el `User-Agent` con el payload: `'||(SELECT password FROM users WHERE username='admin')||'`.
7. Enviar la petición y recargar `/logs`. El hash de la contraseña (`7c16e2dead8630673e7b1cb8570fe32a`) aparece en la tabla.

### Evidencia

![Evidencia 1: Payload en Burp Suite](evi1.png)
*Figura 1: Petición modificada en Burp Suite inyectando el payload SQL en el User-Agent para extraer la contraseña del administrador.*

![Evidencia 2: Resultado en la tabla de logs](evi2.png)
*Figura 2: Tabla de logs mostrando el hash de la contraseña del administrador extraído exitosamente.*

---

## 5. Recomendaciones de Remediación
- **Consultas Parametrizadas:** Utilizar Prepared Statements en todas las consultas SQL para evitar que los datos del usuario sean interpretados como código.
- **Sanitización de Entrada:** Validar y sanitizar el campo `User-Agent` antes de almacenarlo en la base de datos.
- **Manejo de Errores:** Configurar el servidor para que no muestre errores detallados de SQL en producción.