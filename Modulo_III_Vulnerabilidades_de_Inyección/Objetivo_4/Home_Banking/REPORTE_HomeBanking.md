**Cliente:** Software-Seguro
**Aplicación / Entorno:** Laboratorio "Home Banking" (`https://chl-9f4f2cd6-3ee8-477c-93e8-7331d80f6df8-home-banking.softwareseguro.com.ar/`)
**Ventana de prueba:** 29/11/2026 a 29/11/2026
**Fecha:** 29/11/2026 | **Clasificación:** Confidencial
**Elaborado por:** Juan Arones

---

## 1. Resumen Ejecutivo

### 1.1 Objetivo del Análisis
Acceder al sistema interno del banco y descubrir el PIN de acceso mediante la explotación de una vulnerabilidad de Inyección SQL en el formulario de inicio de sesión.

### 1.2 Nivel de Riesgo
**Crítico**

### 1.3 Resultados Clave e Impacto al Negocio
*   **Total de hallazgos:** `1` (Crítico).
*   **Riesgo más importante:** Inyección SQL (SQLi) en el parámetro `txtPin`. El servidor no sanitiza correctamente la entrada del usuario, permitiendo manipular la consulta SQL subyacente para evadir la autenticación y acceder a cuentas sin conocer el PIN real.
*   **Fortalezas observadas:** El sistema utiliza codificación URL para el envío de datos, pero no implementa consultas parametrizadas ni validación estricta de tipos de datos.

### 1.4 Prioridades de Remediación
1. **Prioridad Crítica:** Implementar Consultas Parametrizadas para separar la lógica SQL de los datos ingresados por el usuario.
*   **Responsable:** Equipo de Backend | **Plazo estimado:** 1 a 3 días.

---

## 2. Detalles Técnicos

*   **ID:** PT-01
*   **Título del Hallazgo:** Bypass de Autenticación mediante Inyección SQL (SQLi)
*   **Gravedad:** Crítico
*   **CVSS Base:** 9.8
*   **CWE:** `CWE-89` (Improper Neutralization of Special Elements used in an SQL Command)
*   **Activo Afectado:** Endpoint `/index.php` (Método `POST`), campo `txtPin`.
*   **Estado:** Abierto

---

## 3. Métricas CVSS
*   **Versión CVSS:** 3.1
*   **Puntuación Base:** 9.8
*   **Severidad:** Crítica
*   **Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N`

---

## 4. Prueba de Concepto (PoC)

### Descripción
El formulario de login envía el PIN mediante una petición `POST` al endpoint `/index.php`. La aplicación construye una consulta SQL dinámica con el valor recibido sin sanitizarlo. Al inyectar el payload `' or 1=1-- -`, el atacante cierra la cadena de texto original y añade una condición que siempre es verdadera (`1=1`), anulando el resto de la consulta con un comentario SQL (`-- -`). Esto permite al servidor devolver un usuario válido y otorgar acceso sin conocer el PIN real.

### Pasos de Reproducción
1. Acceder a la página de login del Home Banking.
2. Interceptar la petición `POST` con Burp Suite.
3. En el cuerpo de la petición, modificar el parámetro `txtPin` con el payload: `%27+or+1%3D1--+-` (URL Encoded de `' or 1=1-- -`).
4. Enviar la petición. El servidor responde con un código `200 OK` y en el cuerpo del HTML se observa el mensaje "Ingreso exitoso" y el código de resolución del desafío.

### Evidencia

![Evidencia: Bypass de autenticación con SQLi](evidenciasqli.png)
*Figura 1: Petición manipulada en Burp Suite inyectando el payload SQL en el campo `txtPin`, y la respuesta del servidor mostrando el "Ingreso exitoso" y el código de resolución (derecha).*

---

## 5. Recomendaciones de Remediación
- **Consultas Parametrizadas:** Utilizar Prepared Statements en todas las consultas SQL para evitar que los datos del usuario sean interpretados como código.
- **Validación de Entrada:** Implementar una validación estricta para el campo PIN, asegurando que solo acepte caracteres numéricos y una longitud específica.