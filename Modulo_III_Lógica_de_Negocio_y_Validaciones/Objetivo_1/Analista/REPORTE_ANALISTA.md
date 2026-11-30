**Cliente:** Software-Seguro
**Aplicación / Entorno:** Laboratorio "El Analista" (`https://chl-cf1600f5-9d1f-461d-b5eb-3f62b5c6e88c-el-analista.softwareseguro.com.ar/`)
**Ventana de prueba:** 28/11/2026 a 28/11/2026
**Fecha:** 28/11/2026 | **Clasificación:** Confidencial
**Elaborado por:** Juan Arones

---

## 1. Resumen Ejecutivo

### 1.1 Objetivo del Análisis
Explotar una falla de lógica de negocio para asociar todas las ventas a 3 vendedores, evadiendo la restricción que impide que un vendedor tenga más de una venta asignada.

### 1.2 Nivel de Riesgo
**Alto**

### 1.3 Resultados Clave e Impacto al Negocio
*   **Total de hallazgos:** `1` (Alto).
*   **Riesgo más importante:** Condición de Carrera (Race Condition) en el endpoint de asociación. El servidor verifica la disponibilidad del vendedor y la venta, pero no bloquea el recurso durante el proceso, permitiendo que múltiples peticiones concurrentes se procesen simultáneamente y asignen varias ventas al mismo vendedor.
*   **Fortalezas observadas:** El sistema cuenta con una validación lógica que impide asociaciones duplicadas en peticiones secuenciales (una por una).

### 1.4 Prioridades de Remediación
1. **Prioridad Alta:** Implementar mecanismos de bloqueo (Pessimistic Locking) o transacciones atómicas en el backend para que la verificación y la actualización se realicen como una sola operación indivisible.
*   **Responsable:** Equipo de Backend | **Plazo estimado:** 1 a 5 días.

---

## 2. Detalles Técnicos

*   **ID:** PT-01
*   **Título del Hallazgo:** Condición de Carrera en Asociación de Ventas
*   **Gravedad:** Alto
*   **CVSS Base:** 7.5
*   **CWE:** `CWE-362` (Concurrent Execution using Shared Resource with Improper Synchronization)
*   **Activo Afectado:** Endpoint `/asociar/`.
*   **Estado:** Abierto

---

## 3. Métricas CVSS
*   **Versión CVSS:** 3.1
*   **Puntuación Base:** 7.5
*   **Severidad:** Alto
*   **Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N`

---

## 4. Prueba de Concepto (PoC)

### Descripción
El endpoint `/asociar/` recibe `id_venta` e `id_vendedor` y verifica si ambos están libres antes de asociarlos. Si se envían dos peticiones de forma secuencial, la segunda es rechazada con el mensaje "Vendedor ya asociado" o "Venta ya asociada". Sin embargo, si se envían **dos peticiones de forma simultánea** (aprovechando la ventana de tiempo entre la verificación y la escritura en la base de datos), el servidor procesa ambas y asigna dos ventas al mismo vendedor.

### Pasos de Reproducción(para comprobar vulnerabilidad)
1. Acceder al laboratorio y observar que hay 4 ventas y 4 vendedores.
2. Asociar la Venta 1 al Vendedor 1 y la Venta 2 al Vendedor 2 (operaciones normales).
3. Abrir la consola del navegador y ejecutar un script que dispare varias peticiones `POST` a `/asociar/` de forma simultánea, enviando varias ventas a un vendedor, repetidas veces con distintos vendedores.
4. Las peticiones devuelven `200 OK` con el mensaje `"Venta asociada al vendedor"`.
5. Recargar la página.

### Evidencia

![Evidencia: Ataque de condición de carrera](prueba1.png)
*Figura 1: Script en la consola del navegador ejecutando las peticiones simultáneas para el mismo vendedor.*

---

## 5. Recomendaciones de Remediación
- **Bloqueo de Recursos:** Utilizar bloqueos pesimistas en la base de datos para que, mientras una petición esté verificando y actualizando un vendedor, las demás esperen su turno.
- **Transacciones Atómicas:** Asegurar que la verificación y la actualización se realicen dentro de una única transacción de base de datos con el nivel de aislamiento adecuado.
- **Idempotencia:** Implementar tokens de idempotencia en las peticiones para que el servidor detecte y descarte peticiones duplicadas que lleguen en ráfaga.