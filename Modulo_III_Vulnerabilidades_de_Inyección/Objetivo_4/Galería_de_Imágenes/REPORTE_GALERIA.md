**Cliente:** Software-Seguro
**Aplicación / Entorno:** Laboratorio "Galería de imágenes" (`https://chl-4995dc43-210d-4617-94f6-0ae9e902d3ce-galeria-imagenes.softwareseguro.com.ar/`)
**Ventana de prueba:** 29/11/2026 a 29/11/2026
**Fecha:** 29/11/2026 | **Clasificación:** Confidencial
**Elaborado por:** Juan Arones

---

## 1. Resumen Ejecutivo

### 1.1 Objetivo del Análisis
Descubrir el nombre del archivo de base de datos SQLite utilizado por la aplicación, aprovechando una vulnerabilidad de inyección SQL en los metadatos EXIF de las imágenes subidas.

### 1.2 Nivel de Riesgo
**Crítico**

### 1.3 Resultados Clave e Impacto al Negocio
*   **Total de hallazgos:** `1` (Crítico).
*   **Riesgo más importante:** Inyección SQL (SQLi) en el campo "Fabricante de cámara" de las imágenes. La aplicación no sanitiza los metadatos antes de insertarlos en la base de datos, permitiendo a un atacante ejecutar consultas SQL arbitrarias y extraer información sensible del servidor (como rutas y nombres de archivos).
*   **Fortalezas observadas:** La aplicación valida el tamaño y el tipo de archivo, pero falla en la validación del contenido de los metadatos.

### 1.4 Prioridades de Remediación
1. **Prioridad Crítica:** Implementar Consultas Parametrizadas para separar la lógica SQL de los datos ingresados por el usuario.
2. **Prioridad Media:** Sanitizar o eliminar los metadatos EXIF de las imágenes antes de almacenarlas o procesarlas en la base de datos.

---

## 2. Detalles Técnicos

*   **ID:** PT-01
*   **Título del Hallazgo:** Inyección SQL en Metadatos EXIF (SQLi)
*   **Gravedad:** Crítico
*   **CVSS Base:** 9.1
*   **CWE:** `CWE-89` (Improper Neutralization of Special Elements used in an SQL Command)
*   **Activo Afectado:** Endpoint de subida de imágenes, campo `Make` (Fabricante) de los metadatos EXIF.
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
La aplicación web permite subir imágenes y extrae los metadatos (fabricante de la cámara) para mostrarlos en la galería. Al modificar el campo "Make" (Fabricante) de la imagen con un payload de inyección SQL, el atacante puede manipular la consulta que se ejecuta en la base de datos SQLite subyacente. Utilizando la función `sqlite3_db_filename` o consultas a `sqlite_master`, es posible extraer el nombre del archivo de la base de datos.

### Pasos de Reproducción
1. Descargar una imagen de la galería.
2. Utilizar una herramienta de edición para modificar el campo "Fabricante de cámara".
3. Inyectar el payload: `'||(SELECT file FROM pragma_database_list LIMIT 1)||'`.
4. Subir la imagen modificada a la galería del laboratorio.
5. La aplicación procesa la imagen y muestra el resultado de la consulta SQL en el campo "Fabricante" de la galería, revelando la ruta y el nombre del archivo: `/app/DESAFIO-SUPERADO-3f8ca106a5118b3c418ec00907120d6a.db`.

### Evidencia

![Evidencia: Inyección SQL en EXIF](evidenciadato.png)
*Se cambia el valor del dato "Fabricante de cámara" por `'||(SELECT file FROM pragma_database_list LIMIT 1)||'`.*

![Evidencia 2: Resultado de la inyección](evidenciafinal.png)
*Galería mostrando el resultado de la inyección SQL, revelando el nombre del archivo de la base de datos.*

---

## 5. Recomendaciones de Remediación
- **Consultas Parametrizadas:** Utilizar Prepared Statements en todas las consultas SQL para evitar que los datos de los metadatos sean interpretados como código.
- **Sanitización de Metadatos:** Eliminar o sanitizar los metadatos EXIF de las imágenes antes de procesarlas o almacenarlas en la base de datos.
- **Validación de Entrada:** Implementar una lista blanca (whitelist) de caracteres permitidos para los campos de metadatos.