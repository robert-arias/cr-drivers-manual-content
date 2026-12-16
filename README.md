# Manual para aspirante a conductor de automóvil — versión Markdown

Transcripción a Markdown del **Manual para aspirante a conductor de automóvil** de Costa Rica
(MOPT · Consejo de Seguridad Vial – COSEVI · Dirección General de Educación Vial, 1.ª edición,
2026 · ISBN 978-9977-61-062-7), para estudiar el examen teórico.

Idioma: **español**. Fuente: un PDF de 324 páginas fotografiadas, sin texto seleccionable (no
incluido en el repositorio).

## Cómo se generó

1. **OCR.** El texto se extrajo con Tesseract 5 (idioma `spa`, con binarizado previo de cada
   página) y se repartió en un archivo Markdown por sección.
2. **Revisión contra el escaneo.** Cada archivo se comparó con sus páginas del PDF y se
   reescribió como transcripción fiel del libro:
   - se completó el texto que faltaba, incluido el de tablas, recuadros, infografías,
     actividades de aprendizaje, palabras clave y ejercicios de autoevaluación;
   - se movieron a su archivo los apartados que el OCR había dejado en otro, según el índice
     del libro;
   - se quitaron los restos del OCR (encabezados y números de página, rótulos laterales del
     capítulo, fragmentos sueltos);
   - se corrigieron las erratas, también las del propio libro, y se eliminó el contenido
     repetido por páginas escaneadas más de una vez.

   Los preliminares y el capítulo 01 hasta `04-factores-de-riesgo.md` se revisaron a mano;
   el resto, de `MD/01-conceptos-y-generalidades/05-accidentes-de-transito.md` en adelante, con
   ayuda de un modelo de lenguaje que leyó las páginas del escaneo.

## Estructura

El texto del libro está en `MD/`: una **carpeta por capítulo**; dentro, un **archivo `.md`
por sección**, numerado (`00-`, `01-`, …) en el orden de lectura del libro. Cada archivo
empieza con un título `#`, y los apartados y sub-apartados del libro aparecen como `##` /
`###`.

| Carpeta | Capítulo | Páginas del libro |
|---|---|---|
| `MD/00-preliminares/` | Presentación e Introducción | — |
| `MD/01-conceptos-y-generalidades/` | 01 · Conceptos y Generalidades para una Conducción Segura | hasta 83 |
| `MD/02-senalamiento-vial/` | 02 · Señalamiento Vial | 85–108 |
| `MD/03-vehiculos-seguros/` | 03 · Vehículos Seguros: Características y Elementos de Seguridad del Vehículo | 109–165 |
| `MD/04-conduccion-y-maniobras/` | 04 · Conducción y Maniobras Seguras en Carretera | 167–248 |
| `MD/05-seguridad-vial-y-factores-de-riesgo/` | 05 · Seguridad Vial, Factores de Riesgo y Prevención de Accidentes de Tránsito | 249–294 |
| `MD/06-normas-y-consecuencias/` | 06 · Normas y Consecuencias en la Ley de Tránsito: Seguridad y Regulaciones | 295–317 |

Cada capítulo empieza con `00-introduccion-y-objetivos.md` (introducción, objetivos y el
esquema de contenidos del capítulo) y termina con `…-palabras-clave-y-autoevaluacion.md`
(glosario del capítulo y su ejercicio de autoevaluación). El sitio no publica la introducción
como sección: solo toma de ella la primera oración de `## Introducción` para describir el
capítulo.

`questions/` tiene las preguntas de práctica: un archivo `<carpeta-del-capítulo>.json` por
capítulo, en el formato que usa `cr-drivers-manual-web`. El campo `src` de cada pregunta es el título
de la sección de donde sale la respuesta, tal como lo muestra el sitio (sin lo marcado con
`<Ignore>`).

## Convenciones

- `> [Imagen]` marca una fotografía, señal, diagrama o infografía. Si la imagen lleva texto,
  este va transcrito justo después, como lista o tabla.
- Los recuadros de nota ("Nota de atención para la conducción segura" y similares) van
  entre líneas `---`, con el título del recuadro en su propia línea.
- Las tablas del libro son tablas Markdown. Cuando una celda tiene varios párrafos o
  viñetas, se separan con `<br>`.
- Las **actividades de aprendizaje** y los **ejercicios de autoevaluación** se transcriben
  sin responder: los paréntesis `( )` y las líneas `____` quedan vacíos, como en el libro.

### Etiquetas para el sitio

El texto del libro queda intacto; estas etiquetas solo indican a [`cr-drivers-manual-web`](https://github.com/robert-arias/cr-drivers-manual-web) qué hacer con
él al importarlo (`npm run content:import` en ese repositorio).

- `<Keep>…</Keep>` marca lo esencial: es lo que queda visible en el modo **Resumen**.
  Va dentro de un párrafo o de una viñeta, nunca alrededor de varios bloques.
- `<Ignore>…</Ignore>` marca lo que no se publica en el sitio. En línea, por ejemplo la
  numeración de un título: `## <Ignore>4. </Ignore>Intersecciones`. Como bloque, con
  `<Ignore>` y `</Ignore>` cada una en su propia línea, rodeadas de líneas en blanco: así van
  las actividades de aprendizaje y el archivo final de palabras clave y autoevaluación de
  cada capítulo. Una etiqueta sin pareja hace fallar la importación.

## Limitaciones (importante)

Aunque todo el texto se revisó contra el escaneo, téngase en cuenta:

- **Imágenes no incluidas.** Las señales de tránsito, fotografías, diagramas e infografías
  no se reproducen; en su lugar queda la marca `> [Imagen]`. El texto que aparece dentro de
  ellas (nombres de señales, rótulos, pasos de una infografía, tablas) sí está transcrito
  justo después de la marca. Las señales que solo tienen pictograma, sin texto impreso,
  quedan cubiertas únicamente por la marca.
- **Nombres de señales sin tilde.** Los rótulos de las señales (p. ej. `UNA VIA`,
  `VELOCIDAD MAXIMA`) se transcriben tal como aparecen en la señal, en mayúsculas y sin tilde.
- **Pasajes ilegibles en el escaneo.** Donde la foto corta o tapa el texto se indica con
  `> [Texto ilegible en el escaneo]` o `[…]`, sin inventar el contenido:
  - Cap. 01, `08-licencia-de-conducir.md` (p. 38 del libro): la columna derecha de la
    infografía del sistema de puntos ("Requisitos para descontar puntos…").
  - Cap. 02, `01-senales-de-transito.md`: el rótulo de la última señal de reglamentación
    ("NO VIRAR A LA…", probablemente "DERECHA").
  - Cap. 04, `02-la-conduccion-en-la-via.md` (p. 196): el inicio de la fila "Condiciones de
    las llantas" en la tabla de frenado.
- **Huecos que deja el contenido repetido.** Al quitar texto duplicado quedaron vacíos:
  - Cap. 04, `03-detencion-o-finalizacion-del-viaje.md`: la celda del consejo en la fila
    "Evitar paradas repentinas".
  - Cap. 04, `04-palabras-clave-y-autoevaluacion.md`: la columna de situaciones de la
    pregunta 19 del ejercicio de autoevaluación.
- **Dato dudoso.** Cap. 05, `03-sistemas-de-proteccion-y-seguridad.md`: el asiento sin
  respaldo aparece con el mismo rango de estatura (75–110 cm) que la silla anterior.
- **Contratapa no escaneada.** El PDF llega hasta el final del capítulo 6 (p. 317 del libro,
  incluido su ejercicio de autoevaluación completo). No incluye el solucionario ("Resolución
  de los ejercicios"), la Bibliografía ni las Atribuciones, porque no están en el escaneo.
