# Faber BodyTrack v0.6

Prototipo educativo de código abierto de Dra. Faber · Health Tech. Comparador de informes de bioimpedancia para adultos, en español.

## Uso

Publicar `faber-bodytrack-v06.html` en GitHub Pages, o abrirlo en un navegador compatible. Seleccionar el informe anterior y actual mediante sus tarjetas, revisar y confirmar los valores y unidades detectados, responder las preguntas y generar el análisis. Los archivos PDF, JPG, PNG y WebP se leen en el navegador con PDF.js y Tesseract.js, que se descargan de CDN; no se requiere una API de IA. La primera lectura de imágenes necesita conexión y puede tardar. Límite de 10 MB por archivo y tres páginas de PDF. El lector se basa en etiquetas y distribución de dos formatos de ejemplo; no garantiza reconocer todos los datos. El ingreso manual está disponible.

## Cambios v0.6

- Diseño oscuro fijo, petróleo y champán, tarjetas con iconos de línea.
- Selección de archivos con controles nativos ocultos, lectura automática, indicador discreto y mensajes solo cuando se necesita intervenir.
- Revisión de datos desplegable, preguntas separadas y cuatro indicadores destacados cuando son comparables.
- Análisis narrativo basado en reglas, detalles numéricos opcionales y opción de impresión.
- Consulta opcional a ChatGPT por copia voluntaria del resumen revisado, sin integración API.

## Corrección v0.6

- El informe narrativo de tres párrafos permanece visible ante discrepancias de altura o de comparabilidad.
- Las cifras no comparables se describen como diferencias informadas; no se atribuyen a cambios reales de tejido.
- Inconsistencias internas graves excluyen la interpretación de composición, conservando una explicación y recomendaciones de revisión.
- La consulta opcional a ChatGPT incluye el estado de comparabilidad y se desactiva ante inconsistencias internas graves.

## Límites y privacidad

No diagnostica ni demuestra cambios reales de tejido. Comparar solo el mismo equipo, modo y protocolo; la hidratación, ejercicio, ingesta y ecuaciones del fabricante afectan las estimaciones. No usar datos identificables; la lectura local usa dependencias externas y no constituye una auditoría de seguridad. No publicar informes de pacientes. El prototipo requiere revisión independiente y pruebas de reconocimiento con documentos anonimizados. No hay datos de pacientes incluidos en el código. No cambiar tratamientos basándose en la aplicación.

## Pruebas

Pruebas locales de la lógica narrativa y de regresión descritas en esta versión. Pendiente prueba integral de PDF e imágenes en GitHub Pages y validación clínica independiente.

## Referencias

- https://pmc.ncbi.nlm.nih.gov/articles/PMC13197919/
- https://pubmed.ncbi.nlm.nih.gov/37142404/

Licencia del repositorio: MIT.
