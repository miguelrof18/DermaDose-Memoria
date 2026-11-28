# Inventario de figuras

Edición de 28 de noviembre de 2026: **36 figuras**, todas en TikZ o PGFPlots y compiladas desde `memoria.tex`. Respecto a la revisión gráfica de 26 de octubre (32 figuras), se añaden la cadena de sistemas de referencia, la verificación RFM 2024 y el ajuste de HVL del perfil vigente, y se recupera la figura de filtración, que no se incluía en el documento. La columna «Página» es el número impreso.

| Figura | Página | Archivo | Revisión | Objetivo |
|---|---:|---|---|---|
| 2.1 | 5 | `figuras/distancia_pka.tex` | Sin cambios | Relacionar divergencia, inverso del cuadrado y producto kerma-área. |
| 2.2 | 7 | `figuras/ecuacion.tex` | Sin cambios | Leer la ecuación del motor por función física y por unidades. |
| 2.3 | 10 | `figuras/mesa.tex` | Sin cambios | Distinguir cruce del segmento, transmisión escalar y endurecimiento futuro. |
| 2.4 | 11 | `figuras/superposicion.tex` | Sin cambios | Mostrar suma espacial y diferencia entre máximo de suma y suma de máximos. |
| 3.1 | 12 | `figuras/coordenadas.tex` | Sin cambios | Distinguir cambio de base, unidades y registro anatómico. |
| 3.2 | 13 | `figuras/geometria.tex` | Sin cambios | Separar distancia axial de distancia foco-punto. |
| 3.3 | 14 | `figuras/areas_campo.tex` | Sin cambios | Separar campo normal, huella oblicua y argumento tabulado. |
| 3.4 | 14 | `figuras/primera_entrada.tex` | Sin cambios | Ilustrar oclusión, caras de salida y primera intersección. |
| 3.5 | 15 | `figuras/centroides.tex` | Sin cambios | Mostrar error de clasificación en una cara parcialmente irradiada. |
| 3.6 | 16 | `figuras/metricas.tex` | Sin cambios | Explicar ponderación por área e histograma acumulado. |
| 4.1 | 19 | `figuras/cadena_referencias.tex` | Nueva | Mostrar los marcos C, T e I, el anclaje, el punto diana y el vector t_k de la cadena de colocación. |
| 5.1 | 24 | `figuras/flujo.tex` | Sin cambios | Integrar las tres entradas, cálculo por evento y salidas auditables. |
| 5.2 | 25 | `figuras/estados_filtro.tex` | Sin cambios | Separar ausencia declarada, material conocido e información indeterminada. |
| 6.1 | 28 | `figuras/slicer.tex` | Sin cambios | Mostrar segmentación, validación y conservación de la original si falla reducción. |
| 7.1 | 34 | `figuras/monoenergeticos.tex` | Sin cambios | Visualizar dependencia energética y de campo de B y C nodales. |
| 7.2 | 35 | `figuras/dominio.tex` | Sin cambios | Mostrar familias discretas de Al y límites de Cu sin extrapolación. |
| 8.1 | 38 | `figuras/filtracion.tex` | Actualizada | Representar Al fijo efectivo y capas añadidas sin equivalencias materiales constantes. |
| 9.1 | 42 | `figuras/espectral.tex` | Sin cambios | Explicar generación de espectro, producto nodal, dominio e integración. |
| 9.2 | 46 | `figuras/espectros_grafico.tex` | Sin cambios | Comparar distribuciones de fotones y de kerma con normalización explícita. |
| 9.3 | 47 | `figuras/kernel_integracion.tex` | Sin cambios | Mostrar el integrando cuyo área da el combinado espectral. |
| 10.1 | 49 | `figuras/convergencia.tex` | Sin cambios | Mostrar estabilidad numérica histórica, sin identificarla con exactitud física. |
| 11.1 | 53 | `figuras/validacion.tex` | Sin cambios | Separar niveles y evidencia necesaria para cada tipo de evaluación. |
| 11.2 | 55 | `figuras/incertidumbre.tex` | Sin cambios | Relacionar fuentes físicas, geométricas, numéricas y de adecuación. |
| 12.1 | 62 | `figuras/rfm2024_diferencias.tex` | Nueva | Comparar DermaDose y SkinDose2D con las 27 medidas frente a las tolerancias del 6,5 y el 13 %. |
| 14.1 | 70 | `figuras/ponderacion.tex` | Sin cambios | Conectar fluencia, energía, kerma normalizado y respuesta superficial. |
| 14.2 | 71 | `figuras/retrodispersion.tex` | Sin cambios | Distinguir primarios, retorno disperso y región superficial central. |
| 14.3 | 72 | `figuras/kerma_dosis.tex` | Sin cambios | Explicar transferencia inicial y depósito con transporte a través de límites. |
| 14.4 | 73 | `figuras/promedios.tex` | Sin cambios | Demostrar la no conmutatividad con ejemplo algebraico verificable. |
| 14.5 | 73 | `figuras/hvl.tex` | Sin cambios | Distinguir HVL1 y HVL2 adicional con igual HVL1 para curvas diferentes. |
| 14.6 | 74 | `figuras/discretizacion.tex` | Sin cambios | Separar error de forma, error de muestreo y error de registro. |
| 15.1 | 76 | `figuras/ajuste_hvl.tex` | Sin cambios | Distinguir grupos de ajuste, grupo reservado y residuos sin errores supuestos. |
| 15.2 | 77 | `figuras/impacto_factores.tex` | Sin cambios | Visualizar cambio entre perfiles sin convertirlo en incertidumbre o exactitud. |
| 15.3 | 77 | `figuras/malla_dataset.tex` | Sin cambios | Separar 182 espectros de 910 filas con eje de campo. |
| 15.4 | 78 | `figuras/consulta_C.tex` | Sin cambios | Comparar políticas combinada y separada, respetando versiones de datasets. |
| 15.5 | 79 | `figuras/hvl_radimetrics.tex` | Nueva | Contrastar el ajuste de 4,27 mm Al con la serie sin filtro y las tres series filtradas reservadas. |
| 17.1 | 85 | (en `capitulos/mrc200.tex`) | Sin cambios | Esquema TikZ en el propio capítulo: contabilidad de la filtración del conjunto MRC 200 0407. |

## Comprobaciones gráficas y científicas

- Revisión visual de las figuras en su contexto de página; corrección de cruces de texto, tamaños, flechas y leyendas.
- Compilación final con bibliografía y referencias resueltas, sin desbordamientos de cajas.
- 36 figuras vectoriales; ausencia de imágenes rasterizadas dentro del PDF.
- Valores de los gráficos conservados; las nuevas curvas monoenergéticas son selecciones y productos de datos existentes.
- Ejemplos docentes adimensionales identificados; sin trayectorias de transporte atribuidas al motor.
- Perfil de 12 grados y 3,1 mm Al separado del perfil condicionado de 11 grados y Al efectivo ajustado.
- Edición científica posterior: correcciones de código documentadas en el capítulo de revisión; sin nuevos resultados de dosis clínica.
- Edición de noviembre: las tres figuras nuevas se revisaron renderizadas para evitar cruces de rótulos; sus datos están en `datos/`.
