# Faber BodyTrack v0.3

Herramienta educativa de código abierto de Dra. Faber para comparar dos reportes de composición corporal. No sustituye una evaluación médica ni está validada para decisiones clínicas.

## Uso

Abrir `bodytrack-v03.html` en el navegador o publicarlo en GitHub Pages. Seleccionar un PDF digital, un PDF escaneado o una imagen JPG, PNG o WebP para cada fecha (hasta 10 MB, tres páginas por archivo). La selección inicia la lectura. Si falla, usar el botón Leer, elegir explícitamente el formato, pegar texto o introducir datos manualmente. Se deben revisar todas las propuestas, unidades, fechas y equipo antes de comparar.

## Reconocimiento

- Capturas largas: etiquetas de métricas corporales en español, con soporte para etiquetas partidas en dos líneas.
- Fitdays: tabla de composición corporal (valor medido, intervalo de referencia, proporción porcentual) y otros indicadores. Se recortan las regiones principales del informe para reducir interferencias del diseño de columnas.
- Los valores no reconocidos o ambiguos quedan vacíos. Las mediciones segmentarias de diagramas requieren ingreso manual; no se deducen de imágenes de figuras. No se interpretan valores fuera de rangos mediante OCR ni se confunden los rangos con la medición.
- Masa muscular total y esquelética, agua en kg y L, proteína en kg y %, edad corporal y metabólica, masa esquelética y hueso se mantienen separados. Los índices propietarios no son intercambiables.

## Contexto e interpretación

Preguntas separadas sobre creatina (uso, cambio y dosis), alimentación, carbohidratos, proteínas, hidratación habitual y previa a la medición, entrenamiento de fuerza, ejercicio reciente, condiciones de medición, menstruación, hinchazón y medicamentos. La aplicación presenta cambios descriptivos, no causalidad, ni confirma hipertrofia, inflamación, deshidratación, pérdida de grasa real o rejuvenecimiento. Si no se confirma el mismo equipo y protocolo, no interpreta cambios de composición corporal. Una diferencia de altura registrada activa una advertencia. Los porcentajes cambian en puntos porcentuales.

## Privacidad

No se requieren nombres, identificadores o contactos. Los cálculos y la lectura están diseñados para ejecutarse localmente; no hay API de análisis ni almacenamiento de informes. Se descargan recursos externos para PDF.js y Tesseract.js; se requiere conexión para la primera lectura y aún se necesita una revisión independiente de seguridad. Usar exclusivamente documentos anonimizados durante las pruebas. Nunca incluir informes reales en el repositorio, issues o pull requests.

## Dependencias y referencias

- PDF.js: https://github.com/mozilla/pdf.js
- Tesseract.js: https://github.com/naptha/tesseract.js
- Estándares metodológicos de composición corporal: https://pmc.ncbi.nlm.nih.gov/articles/PMC13197919/
- Protocol Standardization May Improve Precision Error of InBody 720 Body Composition Analysis: https://pubmed.ncbi.nlm.nih.gov/37142404/

## Estado de desarrollo

Prototipo v0.3. Pruebas locales de sintaxis, extracción desde transcripciones de ambos formatos, formulario y comparación. Evaluación exploratoria de OCR nativo sobre los ejemplos, no equivalente a validación del lector web. Pendiente probar PDF.js y Tesseract.js en dispositivos reales, distintos diseños y resolución de archivos, además de revisión científica y de seguridad independientes. No se incluyen reportes de pacientes en el código.

Licencia MIT del repositorio; las dependencias conservan sus propias licencias.
