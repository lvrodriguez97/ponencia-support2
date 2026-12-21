# Inventario de documentación — SUPPORT2

Todo lo que existe para entender este dataset, en orden de prioridad.

**Última actualización:** 21 de diciembre de 2026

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

Contiene los **criterios de inclusión y exclusión**, el diseño completo y la descripción de la cohorte.

> ⬜ Pendiente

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

https://www.icpsr.umich.edu/web/HMCA/studies/2957

Contiene el **protocolo completo y el codebook**: documentación exhaustiva de cada variable y de los procedimientos del estudio. Es la fuente más completa que existe.

Está alojado en el **HMCA** (*Health and Medical Care Archive*), el archivo de datos de la Robert Wood Johnson Foundation — la misma fundación que financió SUPPORT.

> ⬜ Pendiente — **es la prioridad**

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
- **ICPSR**: bloquea herramientas automatizadas con verificación anti-bot. Requiere acceso manual desde un navegador.
- **PubMed**: exige verificación anti-bot. Los resúmenes se obtuvieron por Europe PMC.
