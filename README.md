# Sellador de PDFs

Página estática para aplicar el sello del centro educativo y la firma de director(a) a informes PDF. El procesamiento y la detección de la fila de firmas se realizan en el navegador usando `pdf-lib` y PDF.js; los archivos no se suben a ningún servidor.

## Uso

1. Abre `index.html` o la página publicada en GitHub Pages.
2. Selecciona el PDF. El sellado inicia automáticamente y el resultado aparece en la vista previa para descargar o imprimir.
3. En los archivos cuyo nombre contiene `2026`, se aplica el sello y la firma a las páginas pares (páginas 2, 4, 6, etc.), alineados con la fila de firmas detectada en cada página. El PDF debe tener un número par de páginas.
4. En otros PDF, el sello y la firma se aplican a todas las páginas.

El sello y la firma predeterminados son `SELLO2.png` y `firmadirector.png`, ubicados en la raíz del repositorio.

## GitHub Pages

Publica `index.html`, `styles.css`, `stamp.js`, `SELLO2.png` y `firmadirector.png` desde la rama `main` y la carpeta raíz del repositorio.
