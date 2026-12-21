# Bibliografía

Fuentes consultadas para la Fase 1 del proyecto: definición del problema y caracterización del dataset.

**Última actualización:** 21 de diciembre de 2026

---

## Fuente del dataset

**[1]** UCI Machine Learning Repository. *SUPPORT2* [Conjunto de datos]. University of California, Irvine, School of Information and Computer Sciences.
https://archive.ics.uci.edu/dataset/880/support2
*Consultado: 18 de diciembre de 2026.*

---

## Artículos originales del estudio

**[2]** The SUPPORT Principal Investigators. (1995). A controlled trial to improve care for seriously ill hospitalized patients: The Study to Understand Prognoses and Preferences for Outcomes and Risks of Treatments (SUPPORT). *JAMA, 274*(20), 1591–1598.
DOI: [10.1001/jama.274.20.1591](https://doi.org/10.1001/jama.274.20.1591) · PMID: 7474243

> Artículo del ensayo clínico. Describe el diseño de las dos fases, el tamaño de cada una y la intervención evaluada. Reporta la mortalidad global a 6 meses de la cohorte (47%) y los resultados del ensayo.
>
> *Acceso: resumen público vía Europe PMC. Texto completo bajo suscripción.*

**[3]** Knaus, W. A., Harrell, F. E., Lynn, J., Goldman, L., Phillips, R. S., Connors, A. F., Dawson, N. V., Fulkerson, W. J., Califf, R. M., Desbiens, N., Layde, P., Oye, R. K., Bellamy, P. E., Hakim, R. B., & Wagner, D. P. (1995). The SUPPORT prognostic model: Objective estimates of survival for seriously ill hospitalized adults. *Annals of Internal Medicine, 122*(3), 191–203.
DOI: [10.7326/0003-4819-122-3-199502010-00007](https://doi.org/10.7326/0003-4819-122-3-199502010-00007) · PMID: 7810938

> Artículo del modelo pronóstico original. Documenta los criterios de selección (diagnóstico y severidad), el momento de medición de las variables fisiológicas (día 3 tras la entrada al estudio) y el desempeño del modelo original (área bajo la curva ROC: 0,79 en fase I; 0,78 en la validación de fase II).
>
> *Acceso: resumen público vía Europe PMC. Texto completo bajo suscripción.*

---

## Documentación técnica del dataset

**[4]** Harrell, F. E., Jr. *SUPPORT: Study to Understand Prognoses Preferences Outcomes and Risks of Treatment* [Documentación del conjunto de datos]. Department of Biostatistics, Vanderbilt University.
https://hbiostat.org/data/repo/supportdesc
*Consultado: 18 de diciembre de 2026.*

> Documentación del autor original. Especifica los valores normales recomendados para imputar variables fisiológicas basales faltantes, la codificación de la variable `sfdm2`, y la advertencia explícita sobre qué variables no deben usarse al construir un modelo propio.

---

## Archivo del estudio

**[5]** Knaus, W., & Lynn, J. (2020). *Study to Understand Prognoses and Preferences for Outcomes and Risks of Treatment (SUPPORT) and Hospitalized Elderly Longitudinal Project (HELP), 1989–1997* (ICPSR 2957) [Conjunto de datos y documentación]. Inter-university Consortium for Political and Social Research.
DOI: [10.3886/ICPSR02957.v2](https://doi.org/10.3886/ICPSR02957.v2)
*Consultado: 21 de diciembre de 2026.*

> **Fuente primaria de la documentación del estudio.** El archivo DS0 (*Study-Level Files*) contiene el codebook completo: 547 páginas con el resumen del proyecto, los criterios de inclusión y exclusión de las nueve categorías diagnósticas, las convenciones de nombres de variables, las estrategias de imputación y el informe final.
>
> Resuelve el vacío que dejaban los resúmenes de [2] y [3]. Secciones usadas en la Fase 1:
>
> | Sección | Páginas | Contenido |
> |---|---|---|
> | 1. Summary of SUPPORT Project | 15–28 | Diseño, centros, criterios generales de exclusión, instrumentos |
> | 3. Inclusion and Exclusion Criteria for SUPPORT | 41–52 | Formularios de categoría, una página por enfermedad |
> | 5. Naming Conventions & Calculated Variables | 369–392 | Sufijos de día, variables derivadas, imputación |
> | Apéndice B | 539 | Valores normales usados para fisiología faltante |
> | Apéndice C | 543 | Asignación de intervención por servicio y sede |

---

## Nota de atribución exigida por el archivo

El codebook (sección B, p. 18) pide que los trabajos basados en estos datos incluyan una adaptación del siguiente descargo:

> *"Los datos de SUPPORT fueron recolectados originalmente por el Dr. William Knaus, la Dra. Joanne Lynn y otros coinvestigadores. Ni la fuente original ni quienes recolectaron los datos, ni el distribuidor de los mismos, se hacen responsables de los análisis o interpretaciones presentados aquí."*

Debe incluirse en el informe técnico.

---

## Nota sobre los archivos descargados

Las capturas de estas fuentes están en `docs/fuentes/` para consulta local. No se versionan en el repositorio por tratarse de material de terceros; esta bibliografía sí, porque las referencias son datos factuales.
