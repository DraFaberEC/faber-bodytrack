# Faber BodyTrack v0.8

Prototipo educativo de código abierto de Dra. Faber · Health Tech. Comparación longitudinal de bioimpedancia para adultos, en español.

## Publicación

Subir `faber-bodytrack-v08.html` a la raíz del repositorio público, en la rama principal de GitHub Pages. Mantener las versiones previas como respaldo. No requiere una API de inteligencia artificial ni un servidor propio.

## Novedades

- Diseño oscuro en la aplicación; informe A4 independiente con fondo blanco, verde petróleo, champán e iconos de línea.
- Flujo: selección de los dos informes, cuestionario completo (12 preguntas y campo opcional de dosis de creatina), revisión y confirmación de los datos, generación de análisis.
- Tres párrafos personalizados mediante reglas: qué cambió, posibles factores y recomendaciones. Conserva las advertencias de comparabilidad y los detalles numéricos en pantalla.
- PDF con indicadores visuales, fechas, valores anterior y actual, narrativa y prioridades del próximo control. Sin portada vacía; la paginación se adapta a la longitud del informe. El botón usa la impresión del navegador y la opción Guardar como PDF.

## Lectura y privacidad

PDF, JPG, PNG y WebP (hasta 10 MB; primeras tres páginas de PDF). PDF.js y Tesseract.js se descargan de CDN y procesan los documentos en el navegador. El reconocimiento por formato y etiquetas puede equivocarse; se exige revisar los valores importados. No publicar documentos de pacientes ni usar identificadores. La consulta opcional a ChatGPT requiere copiar voluntariamente un resumen revisado, sin envío automático.

## Límites clínicos

La bioimpedancia estima composición corporal; sus valores dependen del equipo, perfil, hidratación, ingesta y ejercicio. Utilizar el mismo equipo, modo y protocolo. Las diferencias no equivalen a cambios reales de tejidos demostrados. Las inconsistencias graves excluyen la interpretación de composición. No sustituye la valoración médica ni autoriza modificar tratamientos.

## Pruebas de esta versión

Comprobación local en Chromium a 390 px: orden del formulario, 13 campos de contexto, tres bloques narrativos, generación de PDF con datos sintéticos. Ejemplo sencillo: una página con contenido; escenario con altura discordante, equipo no confirmado y múltiples factores: dos páginas con contenido. Sin errores de JavaScript en estas pruebas. Pendiente verificar importación de PDF e imágenes y diálogo de impresión en Android/GitHub Pages, y validación clínica independiente.

Licencia del repositorio: MIT.
