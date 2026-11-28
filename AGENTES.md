# Sistema orquestador + agentes · Test C2

## Orquestador
Recibe "haz el Tema N", reparte el trabajo a los agentes en orden, y solo pasa a la app lo que el Verificador aprueba.

| Agente | Qué hace | Entrega |
|---|---|---|
| 1. Buscador BOE | Localiza la convocatoria vigente (hoy: BOE-A-2025-26262, AGE C2) y el título exacto del tema y sus leyes | Título del tema + artículos/leyes a cubrir |
| 2. Verificador de fuentes | Comprueba en boe.es que el texto legal es la versión consolidada vigente | Lista de artículos confirmados |
| 3. Analista de exámenes | Revisa exámenes oficiales anteriores (INAP) y detecta qué se pregunta más de ese tema | Lista de "puntos calientes" |
| 4. Generador de preguntas | Crea preguntas de 4 opciones al estilo examen, cada una con artículo de referencia | Borrador de preguntas |
| 5. Verificador de preguntas | Revisa cada respuesta contra el artículo; descarta las dudosas o con dos respuestas válidas | `preguntas.js` aprobado |
| 6. Integrador | Añade el tema a `app/src/main/assets/preguntas.js` y sube a GitHub; GitHub crea el APK | Nueva versión del APK |

## Cómo pedir un tema nuevo
"Orquestador: haz el Tema 2 siguiendo AGENTES.md, 20 preguntas, y añádelo a preguntas.js."
