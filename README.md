# Forecasting de Precios de Berries con TDA

Pipeline completo de análisis topológico y predicción del **Producer Price Index: Berries (WPUSI01102B)** publicado por la Reserva Federal (FRED), para el periodo Junio 2008 – Abril 2026.

## Descripción

Se combinan técnicas de **Topological Data Analysis (TDA)** con modelos de machine learning para mejorar el forecasting de precios mensuales de berries. El enfoque principal consiste en extraer características topológicas de la serie temporal (ciclos, componentes conectadas) mediante el embedding de Takens y la homología persistente, y añadirlas como features adicionales a un Random Forest.

### Pipeline

1. **Carga y exploración** — serie temporal mensual del PPI de berries.
2. **Análisis por subperiodos** — Crisis 2008-2012, Estabilidad 2013-2019, Pandemia 2020-2021, Post-pandemia 2022-2026.
3. **Embedding de Takens** — reconstrucción del espacio de fase de la serie.
4. **Homología Persistente** (Vietoris-Rips) — extracción de ciclos H₀ y H₁ por subperiodo.
5. **Descriptores topológicos** — persistencia máxima, media, desviación estándar, número de ciclos, entropía.
6. **Optimización de hiperparámetros** — búsqueda secuencial de `window_size`, `embedding_dim` y `time_delay`.
7. **Forecasting** — Random Forest con y sin características TDA; predicción recursiva.
8. **Comparación de modelos** — evaluación en múltiples subperiodos y proyección 2026-2027.

## Estructura del repositorio

```
TopologyDataProyect/
├── TDA_Berries_Pipeline_Completo.ipynb   # Notebook principal (pipeline completo)
├── WPUSI01102B.csv                       # Datos originales (FRED, mensual)
├── environment.yml                       # Entorno conda reproducible
├── predicciones_berries_2026_2027.csv    # Predicciones (modelo base)
├── predicciones_6modelos_2026_2027.csv   # Predicciones comparativas 6 modelos
└── fig_*.png                             # Figuras generadas
```

## Requisitos e instalación

Requiere **conda**. Para crear el entorno:

```bash
conda env create -f environment.yml
conda activate tda-berries
```

Dependencias principales:

| Paquete | Versión |
|---|---|
| Python | 3.10.14 |
| giotto-tda | 0.6.0 |
| scikit-learn | 1.3.2 |
| xgboost | 2.0.3 |
| statsmodels | 0.14.1 |
| pandas | 2.1.4 |

## Uso

Con el entorno activado, abrir el notebook en Jupyter:

```bash
jupyter notebook "TDA_Berries_Pipeline_Completo.ipynb"
```

Ejecutar las celdas en orden. El notebook descarga y procesa los datos desde `WPUSI01102B.csv` (debe estar en el mismo directorio).

## Resultados

- Las características topológicas extraídas mediante TDA mejoran el MAE del Random Forest en varios subperiodos, especialmente en transiciones de régimen (Crisis→Pandemia, Estable→Reciente).
- Se generan predicciones mensuales hasta 2027 bajo 6 modelos distintos para comparación.

## Datos

Serie **WPUSI01102B** descargada de [FRED (Federal Reserve Bank of St. Louis)](https://fred.stlouisfed.org/series/WPUSI01102B). Base 1982=100, frecuencia mensual.
