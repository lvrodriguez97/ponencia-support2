# Inventario de documentación — SUPPORT2

Todo lo que existe para entender este dataset, en orden de prioridad.

**Última actualización:** 21 de diciembre de 2026

> **Estado:** el vacío principal de la Fase 1 — los criterios de inclusión y exclusión — quedó **resuelto** con el codebook del ICPSR (Nivel 3). Lo del Nivel 2 pasa a ser deseable, no bloqueante.

---

## Nivel 1 — Libre y ya descargado

Guardado en `docs/fuentes/`. Punto de partida.

| Fuente | Qué aporta | Estado |
|---|---|---|
| Ficha UCI del dataset 880 | Resumen, composición de las dos fases, valores de imputación recomendados, nota de datos sensibles | ✅ Leído |
| Documentación de Harrell (hbiostat.org) | Valores normales de relleno, codificación de `sfdm2`, advertencia sobre variables que no deben usarse | ✅ Leído |
| Resumen JAMA 1995 | Diseño de las dos fases, tamaños, intervención, mortalidad a 6 meses (47%), resultados | ✅ Leído |
| Resumen Annals 1995 (122:3) | Variables del modelo, "día 3 tras la entrada al estudio", desempeño original (ROC 0,79 / 0,78) | ✅ Leído |

---

## Nivel 2 — Esencial, requiere acceso institucional

Los tres son de suscripción. Ninguno tiene acceso abierto.

### El artículo del ensayo clínico
**JAMA** 1995; 274(20): 1591–1598
PMID `7474243` · DOI `10.1001/jama.274.20.1591`

Diseño completo del ensayo, descripción de la cohorte y discusión de los resultados.

> ⬜ Pendiente — ya no bloqueante. Los criterios se obtuvieron del codebook (Nivel 3); este artículo sirve para citar el ensayo y su interpretación.

### El artículo del modelo pronóstico de supervivencia
**Annals of Internal Medicine** 1995; 122(3): 191–203
PMID `7810938` · DOI `10.7326/0003-4819-122-3-199502010-00007`

Define cada variable fisiológica, cómo y cuándo se midió. Explica el origen de `aps`, `sps`, `surv2m` y `surv6m`.

> ⬜ Pendiente

### El artículo del modelo de estado funcional
**Annals of Internal Medicine** 1995; 122(5): 342–350
PMID `7847645`

El segundo modelo de SUPPORT. Explica la columna `sfdm2` y la escala SIP (Sickness Impact Profile).

> ⬜ Pendiente

### Corrección publicada
**JAMA** 1996; 275(16): 1232 — corrección al artículo del ensayo. Revisar si se consigue el original.

> ⬜ Pendiente

---

## Nivel 3 — Archivo oficial del estudio

**ICPSR, estudio 2957**
*Study to Understand Prognoses and Preferences for Outcomes and Risks of Treatment (SUPPORT) and Hospitalized Elderly Longitudinal Project (HELP), 1989–1997*

https://www.icpsr.umich.edu/web/ICPSR/studies/2957 · DOI `10.3886/ICPSR02957.v2`

> ✅ **Obtenido — 21 de diciembre de 2026.** Archivo **DS0 (Study-Level Files)**, descarga gratuita sin suscripción.
>
> Guardado en `docs/fuentes/icpsr-2957/`. Son 547 páginas.

**Resolvió lo que faltaba:** los criterios de inclusión y exclusión de las nueve categorías, la lista general de exclusiones y la edad mínima.

Mapa del documento:

| Sección | Páginas | Para qué sirve |
|---|---|---|
| 1. Summary of SUPPORT Project | 15–28 | Diseño, las cinco sedes, exclusiones generales, instrumentos, datos faltantes |
| 2. Summary of HELP Project | 29–40 | **El otro estudio. No es nuestro dataset** |
| 3. Inclusion and Exclusion Criteria | 41–52 | ⭐ Una página por categoría diagnóstica |
| 4. File Summaries and Frequencies | 53–368 | Frecuencias por archivo. Consulta puntual |
| 5. Naming Conventions & Calculated Variables | 369–392 | ⭐ Sufijos de día, fórmulas de variables derivadas |
| 6. SUPPORT Model Development | 393–396 | Cómo se construyó el modelo pronóstico |
| 7. Data Formats | 397–432 | Formatos técnicos |
| 8. Final Report | 433–478 | Informe final del proyecto |
| 9. Bibliography | 479–522 | Publicaciones del estudio |
| Apéndices A–D | 523–547 | A: imputación · B: valores normales · C: asignación de intervención · D: scores de riesgo |

**Nota:** la ruta `/web/HMCA/studies/2957` da error 408. Usar `/web/ICPSR/studies/2957`.

---

## Nivel 4 — Contexto, opcional

Útiles para columnas específicas, no para la Fase 1.

| Artículo | Para qué | PMID |
|---|---|---|
| *Factors associated with do-not-resuscitate orders* — Ann Intern Med 1996; 125(4): 284–293 | Explica la columna `dnr` y cómo se tomaban esas decisiones | `8678391` |
| *The effectiveness of right heart catheterization in the initial care of critically ill patients* — JAMA 1996; 276(11): 889–897 | El estudio derivado más citado de SUPPORT | `8782638` |
| *Outcomes following acute exacerbation of severe COPD* — Am J Respir Crit Care Med 1996; 154(4 Pt 1): 959–967 | Profundiza en una de las nueve categorías | `8887592` |
| *The impact of serious illness on patients' families* — JAMA 1994; 272(23): 1839–1844 | Contexto sobre el impacto familiar | `7990218` |

---

## Vías de acceso a lo que está tras suscripción

En orden de facilidad:

1. **Biblioteca de la universidad.** Portal de bases de datos, búsqueda por PMID o DOI. Primera opción.
2. **Préstamo interbibliotecario.** Si no hay suscripción propia, la biblioteca lo pide a otra institución. Gratis, tarda días.
3. **Los profesores del semillero.** Investigadores activos con accesos propios. Pedir un artículo es normal en ese entorno.
4. **ICPSR.** Para el protocolo y el codebook.

---

## Lo que no se pudo obtener automáticamente

- **JAMA y Annals**: texto completo bajo suscripción.
- **ICPSR**: bloquea herramientas automatizadas con verificación anti-bot. **Resuelto manualmente el 21 de diciembre de 2026.**
- **PubMed**: exige verificación anti-bot. Los resúmenes se obtuvieron por Europe PMC.

---

## Preguntas que siguen abiertas

1. **De qué día viene cada medición fisiológica.** El codebook (p. 371) explica que las variables originales llevan sufijo de día (`alb1`, `alb3`, `alb7`, `alb14`, `alb25`). En `support2.csv` el sufijo no está. Hay que determinar cuál se conservó — la evidencia apunta al día 3, pero conviene confirmarlo.

2. **Valores normales de `bun` y `urine`.** El Apéndice B del codebook (p. 539) lista valores normales para temperatura, frecuencia cardíaca, bilirrubina, creatinina, sodio, leucocitos, albúmina, PaO₂ y FiO₂. No incluye `bun` ni `urine`, pese a que la documentación de Harrell sí les asigna valor de relleno. Falta ubicar esa fuente.

3. **Cuánta imputación ya venía hecha.** El codebook (p. 373) dice que en los archivos de fisiología se sustituían mediciones faltantes por las del día anterior, y si no había, por el valor normal. Queda por establecer si `support2.csv` conserva esa sustitución o si sus faltantes son previos a ella.
