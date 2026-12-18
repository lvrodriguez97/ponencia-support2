# Ponencia SUPPORT2 — Predicción de mortalidad hospitalaria

Proyecto final de Machine Learning · Semillero de Investigación en Bioinformática e IA

> 🚧 **En construcción.** Este repositorio se irá llenando conforme avanza el proyecto.

---

## El problema

A partir del estado clínico de un paciente gravemente enfermo en su **tercer día** de hospitalización, predecir si fallecerá durante esa misma hospitalización.

Es una tarea de **clasificación binaria supervisada** sobre datos clínicos tabulares.

---

## El dataset

**SUPPORT2** — *Study to Understand Prognoses and Preferences for Outcomes and Risks of Treatments*

| | |
|---|---|
| Fuente | [UCI Machine Learning Repository, dataset 880](https://archive.ics.uci.edu/dataset/880/support2) |
| Registros | 9.105 pacientes (uno por fila) |
| Variables | 48 columnas |
| Objetivo | `hospdead` — muerte intrahospitalaria |
| Distribución | 25,9% fallecidos / 74,1% sobrevivientes |
| Origen | 5 centros médicos de EE.UU., 1989–1994 |

El estudio original reclutó adultos gravemente enfermos en dos fases (4.301 + 4.804 pacientes) para evaluar si entregar estimaciones pronósticas a los médicos mejoraba las decisiones al final de la vida.

**Referencia:**
Knaus, W. A., Harrell, F. E., Lynn, J., et al. (1995). *The SUPPORT prognostic model: Objective estimates of survival for seriously ill hospitalized adults.* Annals of Internal Medicine, 122(3), 191–203.

---

## Cómo reproducir

**1. Clonar e instalar dependencias**

```powershell
git clone https://github.com/lvrodriguez97/ponencia-support2.git
cd ponencia-support2
pip install -r requirements.txt
```

**2. Descargar los datos**

Los datos no se versionan en el repositorio. Para obtenerlos:

```powershell
Invoke-WebRequest -Uri "https://archive.ics.uci.edu/static/public/880/data.csv" -OutFile "datos\crudo\support2.csv"
```

**3. Ejecutar el notebook**

Abrir `notebooks/01_proyecto.ipynb` y ejecutar todas las celdas en orden.

---

## Estructura

```
.
├── datos/
│   ├── crudo/          Datos tal como se descargaron. No se modifican nunca.
│   └── procesado/      Datos transformados, generados por el notebook.
├── notebooks/
│   ├── 01_proyecto.ipynb    Notebook entregable
│   └── borradores/          Exploración que no se entrega
├── figuras/            Gráficas exportadas para el informe y la presentación.
├── docs/               Apuntes de dominio, diccionario de variables, referencias.
├── entregables/        Informe (.pdf) y presentación (.pptx).
└── requirements.txt    Versiones exactas de las librerías.
```

---

## Entregables

| Componente | Formato | Estado |
|---|---|---|
| Notebook de desarrollo | `.ipynb` | 🚧 En progreso |
| Informe técnico | `.pdf` | ⬜ Pendiente |
| Presentación | `.pptx` | ⬜ Pendiente |

---

## Reproducibilidad

- Semillas aleatorias fijas (`random_state=42`) en todo proceso estocástico.
- Versiones de librerías fijadas en `requirements.txt`.
- Preprocesamiento encapsulado en `Pipeline` / `ColumnTransformer` para evitar fuga de datos.
- Enlace directo a la fuente original de los datos.

---

## Autor

Semillero de Investigación en Bioinformática e Inteligencia Artificial
