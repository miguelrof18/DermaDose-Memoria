# DermaDose: memoria técnica y científica

Edición de 28 de noviembre de 2026; describe DermaDose 0.8.0. Idioma: español.

## Cambios de esta edición

- Nuevo capítulo 4, «Sistemas de referencia y colocación del paciente»: cadena TC → tablero → isocentro, evidencia de cada eslabón, estimaciones, calibración de la mesa y signos de las lecturas del Azurion.
- Nuevo capítulo 12, «Verificación con el conjunto experimental RFM 2024»: las 27 medidas de Gañán Mora et al. (2024) calculadas con DermaDose, comparación con SkinDose2D y diagnóstico de las discrepancias.
- Nueva sección sobre el ajuste vigente de la calidad del haz del Azurion (4,27 mm Al, serie «Calibración Radimetrics») y su comprobación con las series filtradas.
- Actualizaciones por los cambios del programa en las versiones 0.6.0 a 0.8.0: nombres físicos de las salidas, primera entrada por proyección central, mapas dispersos y caché acotada, perfil Azurion vigente, interpolación entre familias de Al, lanzador de casos y claves nuevas del JSON.
- Revisión de las conclusiones, la discusión (líneas de mejora), la auditoría y los anexos.
- Se retiran del control de versiones los ficheros auxiliares de compilación, que procedían de otra versión de babel e impedían compilar en una instalación limpia.

36 figuras en TikZ/PGFPlots. `INVENTARIO_FIGURAS.md` relaciona cada figura con su archivo editable y su objetivo didáctico.

## Abrir y compilar

El archivo principal es `memoria.tex`. Los capítulos se encuentran en `capitulos/`, las figuras en `figuras/` y los datos de los gráficos en `datos/`. Todos los diagramas y curvas son vectoriales; no se necesitan imágenes externas ni servicios web para compilar.

En Overleaf: subir el ZIP como proyecto, elegir `memoria.tex` y pdfLaTeX. Localmente, instalar TeX Live o MiKTeX con TikZ, PGFPlots, natbib, xurl, needspace, tcolorbox, babel y títulos:

    latexmk -pdf -interaction=nonstopmode -halt-on-error memoria.tex

Alternativa: pdfLaTeX, BibTeX y dos pasadas de pdfLaTeX. Se recomiendan babel-spanish y siunitx; hay alternativas en el preámbulo cuando no están instalados.

## Convenciones de las figuras

- Esquemas conceptuales: geometría y valores inventados se identifican en el pie. No representan anatomía ni mediciones clínicas.
- Gráficos numéricos: conservan las condiciones del espectro, la tabla y el estudio del que proceden.
- Color, texto y estilo de línea se complementan para permitir lectura en escala de grises.
- Los parámetros del perfil histórico y los del refinamiento condicionado permanecen diferenciados.

## Datos de las curvas de la edición de noviembre

`rfm2024_resultados.csv` contiene, por caso del conjunto RFM 2024, la dosis medida y su intervalo del 95 %, el resultado de DermaDose 0.8.0, el valor publicado de SkinDose2D y la diferencia con el área del Canon referida a 1000 mm. `rfm2024_diferencias.dat` es su extracto para la figura. `hvl_radimetrics.dat` contiene la HVL1 medida en la sala y la calculada con 4,27 mm Al. Los RDSR del conjunto RFM 2024 son material suplementario del artículo y no se incluyen.

## Datos de las curvas de la edición de octubre

`mono_s5.csv`, `mono_s20.csv` y `mono_s35.csv` seleccionan nodos de la tabla monoenergética original y añaden su producto B*f. `kernel_integracion.csv` combina la densidad de kerma conservada a 80 kVp, 4,1 mm Al, 0,1 mm Cu y 12 grados con el producto monoenergético interpolado a lado 20 cm. Su integral es un factor relativo, no un rendimiento ni una nueva medición.

Los esquemas HVL y dosis-área usan ejemplos adimensionales declarados. La comparación condicionada reutiliza las observaciones y resultados que ya figuraban en la memoria; no se añaden resultados experimentales ni incertidumbres supuestas.

## Anexos de uso

Los apéndices G y H de la memoria explican el contrato de configuración JSON y el subconjunto de datos por evento y acumulados que interpreta el lector RDSR. Incluyen unidades, campos requeridos, datos opcionales, conversiones y límites relevantes (por ejemplo, ausencia de filtración declarada no equivale a filtración cero).

## Alcance

La memoria documenta el programa; no forma parte de su distribución. No incluye RDSR, TC, STL del paciente ni documentos originales de la instalación. La memoria no constituye una validación clínica. El ZIP es el proyecto documental, no una distribución del programa.

Los scripts de `scripts/` corresponden a los estudios numéricos previos. Requieren el código DermaDose y SpekPy 2.5.4 para repetirlos. Los gráficos se compilan directamente con los datos CSV incluidos.
