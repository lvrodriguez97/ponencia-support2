# Plan de la Fase 1 — Definición del problema

**Creado:** 21 de diciembre de 2026
**Sustentación:** febrero de 2027

---

## Qué pide la guía, textualmente

La guía tiene **cuatro fases**. No hay fase 0: el trabajo de dominio **es la Fase 1**.

> **Fase 1: Definición del problema y selección de la base de datos (Dataset)**
>
> *Antes de construir cualquier modelo, es indispensable delimitar con claridad el problema a resolver y garantizar que la fuente de datos seleccionada permita abordarlo con rigor.*

Sus cuatro exigencias:

| | Exigencia | Estado |
|---|---|---|
| a | **Definición del problema y enfoque.** Contexto del dominio, relevancia práctica, justificación del tipo de tarea | 🔸 Material reunido, falta redactar |
| b | **Pregunta orientadora e hipótesis de trabajo.** Concreta y medible | ⬜ Pendiente — es el preregistro |
| c | **Selección y fuentes confiables.** Dataset real y verificable de repositorio reconocido | ✅ UCI 880, verificado |
| d | **Justificación técnica.** Origen, número de registros y variables, **diccionario de atributos**, adecuación del volumen y la calidad | 🔸 Falta el diccionario |

---

## Por qué este proyecto encaja con la guía

Dos exigencias de la guía coinciden con el eje del trabajo:

**Fase 2** pide explícitamente:
> *Partición rigurosa y prevención de fuga de datos (Data Leakage)*

**Fase 4** pide:
> *Contrasten los resultados con el objetivo y la hipótesis planteados en la Fase 1*

Es decir: la guía exige prevenir la fuga de datos, y exige volver al final sobre la hipótesis escrita al principio. El proyecto no se desvía de la guía — la toma en serio y la lleva hasta sus consecuencias.

---

## Estado actual

**Hecho:**
- Dataset descargado y verificado: 9.105 filas, 48 columnas, un paciente por fila, sin duplicados
- Documentación primaria obtenida: codebook del ICPSR, 547 páginas
- Criterios de inclusión y exclusión de las nueve categorías
- Exclusiones generales y edad mínima (18 años)
- Bibliografía con cinco referencias
- Cadena de fuga medida: 0,9989 → 0,8019
- Familia 1 del diccionario de atributos

**Falta:**
- Familias 2 a 7 del diccionario de atributos
- El preregistro
- La redacción del contexto de dominio

---

## Orden de lectura de la documentación

El codebook tiene 547 páginas. No se leen todas. Este es el orden:

| # | Qué leer | Páginas | Por qué |
|---|---|---|---|
| 1 | Codebook, sección 1 — *Summary of SUPPORT Project* | 15–28 | El diseño completo en catorce páginas. Sedes, instrumentos, exclusiones generales, datos faltantes, tasas de respuesta |
| 2 | Codebook, sección 3 — *Inclusion and Exclusion Criteria* | 41–52 | Una página por categoría. Leer de a una, junto con el perfil clínico |
| 3 | Codebook, sección 5 — *Naming Conventions* | 369–392 | Sufijos de día y fórmulas de las variables derivadas. Es la base del diccionario |
| 4 | Codebook, apéndices A y B | 525–540 | Estrategias de imputación y valores normales |
| 5 | `docs/fuentes/hbiostat-supportdesc.txt` | — | Contrastar con lo anterior. Ya descargado |
| 6 | Resumen de Annals 1995 | — | El 0,79 de referencia. Ya descargado |

**No leer:** sección 2 (es HELP, otro estudio), secciones 7, 8 y 9. La sección 4 solo para consulta puntual de una variable.

---

## Lo que falta, en orden

### Paso 1 — Diccionario de atributos (familias 2 a 7)

Es el entregable concreto que pide la guía. Para cada variable:

- Qué mide, en lenguaje claro
- Tipo: numérica continua, categórica nominal, categórica ordinal
- **Cuándo se midió** — la pregunta que decide si entra al modelo
- Porcentaje de datos faltantes y por qué faltan
- Decisión: se usa o no se usa, con el argumento

### Paso 2 — Preregistro

Documento que fija las decisiones **antes** de entrenar nada. Contenido:

1. **Pregunta orientadora**, concreta y medible
2. **Hipótesis de trabajo** sobre el desempeño esperado
3. **Variable objetivo** y su definición exacta
4. **Momento de la predicción** y qué variables existen en ese momento
5. **Lista de exclusión**, variable por variable, con la justificación de dominio
6. **Métrica principal** y por qué esa
7. **Esquema de validación**
8. **Criterio para declarar ganador** a un modelo

Una vez escrito, no se modifica para acomodar resultados. Si algo cambia, se registra el cambio y la razón.

### Paso 3 — Redacción del contexto de dominio

El texto que va al notebook y al informe: qué fue SUPPORT, a quién incluyó, qué se midió y cuándo, por qué este dataset es adecuado.

---

## Criterio de cierre

La Fase 1 termina cuando se pueda responder, sin consultar nada:

1. ¿Qué representa una fila?
2. ¿De dónde salieron estos pacientes?
3. ¿Qué se predice exactamente?
4. ¿En qué momento se hace la predicción?
5. ¿Qué variables existían en ese momento?
6. ¿Qué significa cada variable?
7. ¿Por qué faltan datos y qué significa que falten?
8. ¿Cómo se mide si el modelo sirve?
9. ¿Cómo se dividen los datos sin hacer trampa?

Las preguntas 1 y 2 están resueltas. Las 8 y 9 se resuelven en el preregistro.

---

## Fases siguientes

Solo esbozadas. Se detallan al cerrar la Fase 1.

- **Fase 2 — EDA y preprocesamiento.** Auditoría del dataset, visualizaciones, imputación, codificación, escalado, `Pipeline` y `ColumnTransformer`, partición estratificada
- **Fase 3 — Modelado.** Baseline más tres algoritmos, validación cruzada, búsqueda de hiperparámetros, manejo del desbalance. Y la cadena de siete escenarios de contaminación
- **Fase 4 — Evaluación.** Métricas, análisis de errores, interpretabilidad, contraste con la hipótesis de la Fase 1

## Entregables finales

| Archivo | Requisito |
|---|---|
| `.ipynb` | Ejecutado de principio a fin, con markdown explicando el porqué de cada decisión |
| `.pdf` | Informe de 5 a 8 páginas |
| `.pptx` | 8 a 12 diapositivas, **máximo 10 minutos** |
