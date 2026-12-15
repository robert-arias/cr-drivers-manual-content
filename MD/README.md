# Manual para aspirante a conductor de automóvil — versión Markdown

Conversión a Markdown del **Manual oficial de educación y seguridad vial** de Costa Rica
(MOPT · Consejo de Seguridad Vial – COSEVI · Dirección General de Educación Vial, 1.ª edición, 2026 · ISBN 978-9977-61-062-7).

Idioma original: **español**. Fuente: `Manual carro cosevi.pdf` (324 páginas, escaneado).

## Cómo se generó

El PDF es un **escaneo** (imágenes, sin texto seleccionable). El texto se extrajo con
**OCR** (Tesseract 5, idioma `spa`, con binarizado previo de cada página) y luego se
estructuró en Markdown.

## Estructura

Una **carpeta por capítulo**; dentro, un **archivo `.md` por sección**. Los sub-apartados
aparecen como encabezados `##` / `###` dentro de cada archivo.

| Carpeta | Capítulo |
|---|---|
| `00-preliminares/` | Presentación e Introducción |
| `01-conceptos-y-generalidades/` | 01 · Conceptos y Generalidades para una Conducción Segura |
| `02-senalamiento-vial/` | 02 · Señalamiento Vial |
| `03-vehiculos-seguros/` | 03 · Vehículos Seguros: Características y Elementos de Seguridad del Vehículo |
| `04-conduccion-y-maniobras/` | 04 · Conducción y Maniobras Seguras en Carretera |
| `05-seguridad-vial-y-factores-de-riesgo/` | 05 · Seguridad Vial, Factores de Riesgo y Prevención de Accidentes de Tránsito |
| `06-normas-y-consecuencias/` | 06 · Normas y Consecuencias en la Ley de Tránsito: Seguridad y Regulaciones |

Los archivos van numerados (`00-`, `01-`, …) para conservar el orden de lectura.

## Limitaciones (importante)

Esta es una conversión **automática por OCR**. Téngase en cuenta:

- **Imágenes no incluidas.** Las señales de tránsito, fotografías, diagramas e infografías
  del libro no se reproducen. Donde una página es principalmente gráfica se deja la marca
  `> [Imagen]`.
- **Páginas con mucho diseño gráfico** (cuadros de señales, infografías, tablas, recuadros)
  pueden salir con el texto **desordenado o con errores**, porque el OCR no sigue bien la
  maquetación visual. El texto en prosa corrida sale con buena fidelidad; los apartados muy
  visuales (p. ej. la cuadrícula de señales en el cap. 02) son aproximados.
- **Errores de OCR menores** (acentos, letras confundidas, palabras partidas) pueden aparecer
  a lo largo del texto.
- **Contratapa no escaneada.** El PDF llega hasta el ejercicio de autoevaluación del capítulo 6.
  No incluye el solucionario ("Resolución de los ejercicios"), la Bibliografía ni las
  Atribuciones (páginas ~319–345 del libro), porque no están en el escaneo.

Para uso de estudio conviene contrastar los apartados muy visuales con el PDF original.
