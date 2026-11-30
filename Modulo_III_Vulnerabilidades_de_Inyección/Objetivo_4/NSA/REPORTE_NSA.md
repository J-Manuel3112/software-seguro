**Cliente:** Software-Seguro
**Aplicación / Entorno:** Laboratorio "NSA" (`https://chl-a3f4e6e9-7888-4012-833e-55f085eeb53c-nsa.softwareseguro.com.ar/`)
**Ventana de prueba:** 29/11/2026 a 29/11/2026
**Fecha:** 29/11/2026 | **Clasificación:** Confidencial
**Elaborado por:** Juan Arones

---

## 1. Resumen Ejecutivo

### 1.1 Objetivo del Análisis
Acceder a los proyectos de tipo "APT" con nivel de acceso "Top Secret", los cuales están restringidos para el cliente, mediante la explotación de una vulnerabilidad de Inyección SQL.

### 1.2 Nivel de Riesgo
**Crítico**

### 1.3 Resultados Clave e Impacto al Negocio
*   **Total de hallazgos:** `1` (Crítico).
*   **Riesgo más importante:** Inyección SQL (SQLi) en el parámetro GET `type`. Un atacante puede manipular la consulta SQL para evadir los controles de acceso lógicos y obtener información confidencial.
*   **Fortalezas observadas:** El sistema implementa autenticación y control de acceso a nivel de aplicación, pero falla en el filtro de los parámetros que se envían a la base de datos.

### 1.4 Prioridades de Remediación
1. **Prioridad Crítica:** Implementar Consultas Parametrizadas en el backend para separar el código SQL de los datos ingresados por el usuario.
*   **Responsable:** Equipo de Backend | **Plazo estimado:** 1 a 3 días.

---

## 2. Detalles Técnicos

*   **ID:** PT-01
*   **Título del Hallazgo:** Inyección SQL (SQLi) en Filtro de Proyectos (Bypass de Control de Acceso)
*   **Gravedad:** Crítico
*   **CVSS Base:** 9.1
*   **CWE:** `CWE-89` (Improper Neutralization of Special Elements used in an SQL Command)
*   **Activo Afectado:** Endpoint `/backend/index.php?type=` (Método `GET`).
*   **Estado:** Abierto

---

## 3. Métricas CVSS
*   **Versión CVSS:** 3.1
*   **Puntuación Base:** 9.1
*   **Severidad:** Crítica
*   **Vector:** `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N`

---

## 4. Prueba de Concepto (PoC)

### Descripción
La aplicación construye una consulta SQL dinámica basada en el parámetro type enviado por el usuario. La consulta original filtra los proyectos con nivel "Top Secret". Al inyectar el carácter de comentario `--` al final del parámetro, se anula la condición que filtraba los proyectos secretos, permitiendo al atacante evadir el control de acceso.

### Pasos de Reproducción
1. Ingresar al laboratorio.
2. Usar el filtro de proyectos para dar una referencia de los parámetros que envía.
3. Interceptar la petición con Burp Suite y observar el parámetro `type=3`.
4. Modificar la URL inyectando un comentario SQL: `?type=3 --`.
5. Enviar la petición. El servidor responde con un código `200 OK` y devuelve el JSON con los proyectos "Top Secret".

### Evidencia

![Evidencia: Inyección SQL manual](evidencia.png)
*Figura 1: Respuesta del servidor al inyectar `--` en el parámetro `type`, mostrando los proyectos Top Secret que deberían estar restringidos.*

---

## 5. Recomendaciones de Remediación
- **Consultas Parametrizadas:** Utilizar Prepared Statements en todas las consultas SQL para evitar que los parámetros de entrada sean interpretados como código.
- **Validación de Entrada:** Implementar una lista blanca (whitelist) de valores permitidos para el parámetro `type`.