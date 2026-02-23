# 📊 TelecomX — Análisis de Evasión de Clientes (Churn)

---

## 📌 Descripción del Proyecto

Análisis completo del comportamiento de clientes de una empresa de telecomunicaciones, con el objetivo de identificar los factores que influyen en la **evasión de clientes (Churn)**.

El proyecto aplica un flujo completo de trabajo de Data Analytics:

```
Extracción (API) → Transformación (ETL) → Carga → EDA → Informe de Insights
```

---

## 🎯 Objetivos

- Importar y manipular datos desde una API en formato JSON.
- Aplicar los conceptos de **ETL** en la preparación de los datos.
- Crear **visualizaciones estratégicas** para identificar patrones y tendencias.
- Realizar un **Análisis Exploratorio de Datos (EDA)** completo.
- Generar un **informe con insights y recomendaciones accionables**.

---

## 🗂️ Estructura del Proyecto

```
telecomx-churn-analysis/
│
├── TelecomX_Analisis_Churn.ipynb   # Notebook principal con todo el análisis
├── TelecomX_limpio.csv             # Dataset procesado y limpio
└── README.md                       # Este archivo
```

---

## 🔗 Fuente de Datos

Los datos fueron extraídos directamente desde la API pública:

```
https://raw.githubusercontent.com/ingridcristh/challenge2-data-science-LATAM/refs/heads/main/TelecomX_Data.json
```

| Característica | Valor |
|---|---|
| Formato | JSON anidado |
| Registros originales | 7,267 |
| Registros tras limpieza | 7,032 |
| Variables | 21 originales + 1 derivada |

---

## ⚙️ Instalación y Uso

### 1. Clonar el repositorio

```bash
git clone https://github.com/4L4st0r-K41s3r/challenge-Telecom-x-pt1.git
cd telecomx-churn-analysis
```

### 2. Instalar dependencias

```bash
pip install pandas numpy matplotlib seaborn requests
```

### 3. Ejecutar el notebook

Abre el archivo `TelecomX_Analisis_Churn.ipynb` en **Google Colab** o **Jupyter Notebook** y ejecuta las celdas en orden.

---

## 🔄 Flujo del Análisis

### Etapa 1 — Extracción
- Conexión a la API con `requests`
- Conversión del JSON anidado a DataFrame con `pd.json_normalize()`

### Etapa 2 — Transformación (ETL)
- Detección y eliminación de duplicados y nulos
- Conversión de tipos de datos (`Charges.Total`, `Charges.Monthly`)
- Limpieza y codificación de la variable `Churn` → (0/1)
- Renombrado de columnas (eliminación de prefijos anidados)
- Creación de variable derivada `daily_charges`

### Etapa 3 — Carga
- Exportación del dataset limpio a CSV
- Análisis descriptivo: media, mediana, desviación estándar, IQR, asimetría

### Etapa 4 — EDA
- Distribución de Churn (pastel + barras)
- Churn por variables categóricas (género, contrato, método de pago, etc.)
- Churn por variables numéricas (boxplot + histograma + KDE)
- Matriz de correlación

---

## 📈 Principales Hallazgos

| Hallazgo | Dato |
|---|---|
| Tasa de Churn global | **26.5%** — superior al promedio del sector |
| Mayor Churn por contrato | Contratos mensuales → **~43%** |
| Mayor Churn por pago | Electronic Check → **~45%** |
| Variable más predictiva | `tenure` — diferencia del **52%** entre grupos |
| Perfil de riesgo | Cliente nuevo + fibra óptica + sin soporte técnico |

---

## 🛠️ Tecnologías Utilizadas

| Librería | Uso |
|---|---|
| `requests` | Conexión y extracción desde la API |
| `pandas` | Manipulación y transformación de datos |
| `numpy` | Cálculo de métricas estadísticas |
| `matplotlib` | Visualizaciones base |
| `seaborn` | Visualizaciones estadísticas avanzadas |

---

Desarrollado como parte del **Challenge 2 — Data Science LATAM**.

---

## 📝 Licencia

Este proyecto es de uso educativo y libre distribución.
