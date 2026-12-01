# Análisis Tensorial de Mortalidad Prematura, Cobertura SIS y Grupos Etarios — Perú

## Objetivo
Explorar patrones multidimensionales en las defunciones registradas por cáncer y diabetes en población menor de 70 años, considerando departamento, tipo de seguro y grupo etario; y examinar su asociación departamental con la cobertura del Seguro Integral de Salud (SIS).

## Preguntas de análisis
- ¿Cómo se distribuyen los registros seleccionados por causa, edad y seguro?
- ¿Qué patrones de concentración aparecen al combinar departamento, seguro y edad?
- ¿Cómo se comportan las tasas departamentales de mortalidad seleccionada y la cobertura SIS?
- ¿Existe una asociación estadística entre cobertura SIS y la mortalidad seleccionada?

## Datos y unidad de análisis
- **SINADEF:** defunciones registradas; causas seleccionadas de cáncer y diabetes; población menor de 70 años.
- **SIS/SUSALUD:** afiliaciones por departamento, año, plan y edad, agregadas para estimar cobertura.
- **INEI:** población departamental para denominadores y tasas.
- **Geografía:** 25 departamentos. El flujo trabaja a nivel departamental; no infiere provincias.
- **Períodos:** mortalidad disponible en el flujo, 2017–2024; SIS, 2022–2024; INEI, series 2000–2026. Para asociación se utiliza el período coincidente 2022–2024.

## Estructura del análisis
1. Carga y normalización de archivos.
2. Filtrado de registros SINADEF: edad menor de 70, causas objetivo, departamento válido y clasificación de seguro/edad.
3. Exploración: distribuciones, conteos anuales, cobertura SIS y revisión de valores superiores a 100%.
4. Tensor de conteos \(Z\), dimensiones departamento × seguro × edad (25 × 7 × 5).
5. Despliegue por modo y matrices de Gram sin centrar; análisis espectral.
6. Tucker y comparación de rangos \([1,1,1]\) y \([2,2,2]\) mediante error de reconstrucción.
7. Tasas departamentales 2022–2024 y asociación cobertura SIS–mortalidad mediante Pearson y Spearman, con análisis de sensibilidad leave-one-department-out.
8. Exportación de tablas y resultados.

## Categorías
- **Edad:** 0–14, 15–29, 30–44, 45–59 y 60–69. Se excluye edad de 70 años o más.
- **Seguro:** SIS, EsSalud, Privados, Sanidad FFAA/PNP, Usuario/Exonerado, Otros/No especificado e Ignorado.
- **Causa:** cáncer, diabetes y ambas, mutuamente excluyentes.

## Ejecución
El notebook está preparado para Google Colab. Carga los archivos de entrada conforme a las rutas y nombres definidos en la sección de configuración, ejecuta las celdas en orden y genera las tablas/gráficos de análisis y archivos exportados en `outputs_v2`. Las dependencias se instalan desde el propio notebook.

## Hallazgos de la ejecución incorporada
- Registros seleccionados SINADEF: **94,674** de 1,110,168 leídos (8.53%); no representa proporción nacional de mortalidad.
- Causas: cáncer **65,909**; diabetes **27,512**; ambas **1,253**.
- 45–69 años: **81.22%** de los registros seleccionados.
- SIS: **57.50%** de registros de muerte seleccionados en 2022–2024. Cobertura SIS agregada ponderada del período: **76.38%**; no son tasas comparables ni estiman riesgo por seguro.
- Tensor: **25 × 7 × 5**, 94,674 conteos, densidad no nula **81.5%**.
- Tucker: rango **[2,2,2]**, error de reconstrucción **8.99%**; rank-1 error **18.02%**. El error mide aproximación al tensor, no desempeño predictivo.
- Asociación cobertura SIS–tasa de mortalidad (25 departamentos): Pearson **r = −0.440, p = 0.0279**; Spearman **ρ = −0.429, p = 0.0323**. Asociación ecológica, no causal.
- La tasa anual promedio seleccionada más alta en 2022–2024 fue Tumbes (**37.37 por 100,000**), seguida por Huancavelica (**37.12**) y Callao (**36.87**). No está ajustada por edad.

## Consideraciones de interpretación
Los conteos reflejan registros y no riesgo individual. La tasa no está ajustada por edad. Las correlaciones son ecológicas, con 25 observaciones departamentales, y no establecen causalidad. Valores de cobertura SIS >100% se conservan para investigar posibles diferencias de universos, fechas, proyecciones, definiciones o duplicidad. Los cambios anuales abruptos en registros deben interpretarse considerando completitud y calidad de los datos. SOAT no se considera seguro integral y no se incorpora como categoría equivalente a seguro de salud.

## Archivos
- `Proyecto_Tensorial_Salud_Peru_ENTREGA.ipynb`: notebook principal.
- `Informe_Proyecto_Tensorial_Salud_Peru.docx`: informe académico.
- `README.md`: guía y documentación del proyecto.

## Reproducibilidad
El notebook documenta las transformaciones, clasificaciones, fórmulas, análisis y exportaciones. Para reproducir los resultados, utilizar los archivos fuente correspondientes, respetar la configuración de rutas y ejecutar las celdas en orden.
