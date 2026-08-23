# Pronóstico de Series de Tiempo con Prophet

Proyectos de análisis y pronóstico de series de tiempo, del curso **Aprendizaje Automático II** (y su curso previo de Análisis de Datos en Series de Tiempo), usando la biblioteca **Prophet** y modelos de comparación.

## Contenido

### `google_stock_forecasting_prophet.ipynb`
**Trabajo Final.** Pronóstico del precio de cierre de la acción de Google (GOOG) comparando tres enfoques:
- Modelo Naive (último valor observado)
- Prophet con configuración por defecto
- Prophet con hiperparámetros ajustados

Resultado: el modelo Prophet ajustado obtuvo el mejor desempeño (menor RMSE) de los tres.

### `multi_dataset_forecasting_prophet.ipynb`
Flujo completo de pronóstico de series de tiempo con Prophet aplicado a 4 datasets distintos, comparando modelo por defecto vs. modelo ajustado en cada uno. En los cuatro casos el modelo ajustado superó al modelo por defecto según RMSE. Trabajo individual (curso Aprendizaje Automático II).

### `time_series_trend_linear_regression.ipynb`
Análisis de componentes y tendencia de una serie de tiempo, con ingeniería de características y modelado básico usando regresión lineal (paso previo a trabajar con Prophet). Trabajo individual (curso Análisis de Datos en Series de Tiempo — Semana 2).
