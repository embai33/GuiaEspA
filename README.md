# Paquete Markdown - Guía de práctica farmacéutica en espondiloartropatías

Contenido:

- `guia_espondiloartropatias.md`: transcripción estructurada y trazable por páginas.
- `informe_incidencias.md` y `incidencias.csv`: posibles erratas o ambigüedades pendientes de validación.
- `datos/tablas/tablas.json`: las nueve tablas en formato estructurado.
- `datos/tablas/tabla_1.csv` a `tabla_9.csv`: tablas individuales.
- `datos/algoritmos.json`: representación estructurada de los dos algoritmos de la página 42.
- `assets/`: imágenes recortadas de los algoritmos.
- `manifest.json`: metadatos y controles básicos de integridad.

El Markdown no corrige silenciosamente el texto clínico o editorial del PDF. Antes de publicar la aplicación debe aprobarse la resolución de las incidencias señaladas.

## Aplicación interactiva (PWA)

Archivos de la app:

- `index.html`: aplicación completa (navegación por apartados, buscador global, tablas filtrables, algoritmos interactivos y herramientas de consulta).
- `content-data.js`: contenido de la guía embebido (markdown + tablas + algoritmos + incidencias). Se regenera a partir del paquete markdown; no editar a mano.
- `manifest.webmanifest`, `service-worker.js`, `icon.svg`, `icon-maskable.svg`: envoltura PWA (instalable y offline).

Uso:

- **Abrir directamente**: doble clic en `index.html`. Funciona todo el contenido, la búsqueda y la interactividad (los datos van embebidos, no requiere conexión ni servidor).
- **Como PWA instalable / offline**: servir la carpeta por HTTP (cualquier servidor estático) y abrir la URL; el navegador ofrecerá "Instalar". El *service worker* usa estrategia *network-first* para HTML/JS (las actualizaciones se propagan solas) y cachea las imágenes.

Correcciones aplicadas: la app muestra el texto con las erratas tipográficas evidentes corregidas (p. ej. VSG, CYP3A4, TNF-α y tildes); el contenido clínico no se ha modificado. El markdown fuente conserva el texto original del PDF.
