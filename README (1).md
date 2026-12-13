# Faber BodyTrack

Prototipo educativo de código abierto en español para comparar dos informes de bioimpedancia de adultos. No diagnostica ni confirma cambios de tejido o resultados clínicos. Versión 0.2 experimental.

## Uso
Abre `index.html` en un navegador o publica la raíz del repositorio mediante GitHub Pages. No requiere servidor propio ni API de pago. El modo manual no necesita bibliotecas externas. El importador descarga PDF.js 5.4.149 y Tesseract.js 6.0.1 desde CDN; se necesita conexión para cargar esos recursos. Introduce pares de mediciones con unidades equivalentes y marca las condiciones de medición. Los cálculos y lectura de archivos se diseñaron para ejecutarse localmente, sin envío a servicios de análisis. Los CDN reciben solicitudes de recursos; no se ha realizado una auditoría de seguridad. Utilizar solo informes anonimizados en este prototipo. No publiques datos identificables de pacientes. El informe puede imprimirse o guardarse como PDF desde el navegador.

## Metodología
Se calcula la diferencia actual menos anterior. Para porcentajes se informa en puntos porcentuales. Los indicadores de grasa visceral se comparan únicamente en la misma escala del equipo. No se utilizan umbrales universales de significación ni se diagnostica retención hídrica. La interpretación considera condiciones no comparables, actividad física y posibles cambios de fluidos. Los compartimentos no son aditivos. La aplicación requiere revisión independiente, pruebas adicionales y validación antes de su uso clínico.

## Referencias
- Methodological standards for body composition assessment—an expert-endorsed guide for research and clinical applications (2026). https://pmc.ncbi.nlm.nih.gov/articles/PMC13197919/
- Protocol Standardization May Improve Precision Error of InBody 720 Body Composition Analysis (2023). https://pubmed.ncbi.nlm.nih.gov/37142404/

## Contribuciones
Se agradecen revisiones científicas, pruebas con datos ficticios, mejoras de accesibilidad y correcciones mediante Issues y Pull Requests. No enviar información clínica identificable. El proyecto no utiliza una API de IA; la interpretación se basa en reglas explícitas y revisables.

## Próximos pasos
- Validar reglas y unidades con expertos y reportes sintéticos de distintos equipos.
- Añadir pruebas automatizadas y traducciones.
- Probar extracción con informes anonimizados de diferentes equipos y navegadores móviles; mejorar plantillas y revisar dependencias.

Licencia propuesta: MIT (añadir al crear el repositorio).

## Importación experimental
Selecciona un PDF, JPG, PNG o WebP para cada fecha, pulsa Leer y comprueba todos los valores propuestos. PDF digital: extracción de texto; PDF escaneado e imágenes: OCR local español/inglés. Hasta 10 MB y primeras 3 páginas. La extracción conservadora reconoce etiquetas y unidades explícitas en líneas simples; no interpreta de manera fiable tablas complejas, gráficos ni históricos. Si no detecta un parámetro, introdúcelo manualmente. También puedes pegar texto anonimizado. Se omiten parámetros sin ambos valores.

Dependencias: [PDF.js](https://github.com/mozilla/pdf.js) (Apache-2.0) y [Tesseract.js](https://github.com/naptha/tesseract.js) (Apache-2.0). El código propio mantiene la licencia MIT.

Pruebas: extracción de texto sintético y flujo manual en navegador local; la lectura real de archivos mediante CDN requiere prueba en el dispositivo de destino. No utilizar para decisiones clínicas sin revisión.
