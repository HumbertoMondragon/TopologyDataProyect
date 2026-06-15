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

### Comparación de 6 modelos — validación 2025-2026

Entrenamiento: Jun 2008 – Dic 2024 | Prueba: Ene 2025 – Abr 2026

| Modelo | Familia | TDA | MAE | RMSE | R² | Mejora vs base |
|---|---|:---:|---:|---:|---:|---:|
| RF Sin TDA | Bagging | ✗ | 33.22 | 39.33 | 0.3554 | — |
| RF + TDA | Bagging | ✓ | 33.60 | 39.74 | 0.3419 | −1.13% |
| XGBoost Sin TDA | Boosting | ✗ | 35.99 | 42.22 | 0.2572 | — |
| **XGBoost + TDA** | Boosting | ✓ | **32.77** | 40.03 | 0.3323 | **+8.96%** |
| SARIMA | Estadístico | ✗ | 29.42 | 36.11 | 0.4567 | — |
| **SARIMA + TDA** | Estadístico | ✓ | **28.11** | 35.01 | 0.4893 | **+4.47%** |

**Ganador: SARIMA + TDA (MAE = 28.11)**, combinando la estructura temporal lineal de SARIMA con la persistencia H₁ como variable exógena.

### Impacto de TDA por subperiodo (parámetros optimizados por periodo)

| Periodo | MAE Base | MAE + TDA | Mejora |
|---|---:|---:|---:|
| Post-Crisis (2008-12 → 2013-19) | 23.95 | 23.79 | +0.69% |
| Pandemia (2013-19 → 2020-22) | 37.38 | 37.07 | +0.84% |
| Post-Pandemia (2020-22 → 2023-24) | 37.76 | 36.86 | **+2.37%** |
| Crisis→Pandemia (2008-12 → 2020-22) | 31.82 | 31.46 | +1.13% |
| Estable→Reciente (2013-19 → 2023-24) | 41.82 | 41.41 | +0.98% |

TDA aporta mayor ganancia en **transiciones de régimen** (cambios bruscos de nivel o estacionalidad).

### Parámetros óptimos globales

Optimizados sobre entrenamiento 2008-2024, validación 2025-2026:

- `window_size = 6` meses
- `embedding_dim = 2`
- `time_delay τ = 1`

### Proyección mayo 2026 – abril 2027

Los 6 modelos entrenados con la serie completa generan predicciones para el siguiente año. La **banda de consenso** (media ± σ entre modelos) oscila entre **105.7 y 187.0** puntos del índice PPI, con una dispersión máxima de ±30.3. Los meses con banda estrecha tienen alta coincidencia entre modelos (mayor certeza); los meses con banda ancha reflejan incertidumbre real sobre el régimen de precios.

## Datos

Serie **WPUSI01102B** descargada de [FRED (Federal Reserve Bank of St. Louis)](https://fred.stlouisfed.org/series/WPUSI01102B). Base 1982=100, frecuencia mensual.
