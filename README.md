Predicción de Precios de Casas - Técnicas Avanzadas de Regresión
════════════════════════════════════════════════════════════════════

Descripción
───────────
Este proyecto predice los precios de venta de casas en Ames, Iowa (dataset de la competencia de Kaggle "House Prices - Advanced Regression Techniques"), utilizando técnicas avanzadas de
regresión como Random Forest y Gradient Boosting, con ingeniería de características, detección de outliers y validación cruzada.

Resultados
──────────

Se entrenaron y compararon dos modelos sobre SalePrice (en escala logarítmica). Métricas obtenidas directamente de las corridas del notebook:

┌───────────────────┬─────────────────┬───────────────────────────┐
│ Modelo            │ RMSE (hold-out) │ RMSE promedio (CV 3-fold) │
╞═══════════════════╪═════════════════╪═══════════════════════════╡
│ Random Forest     │ 0.1378          │ 0.0237                    │
├───────────────────┼─────────────────┼───────────────────────────┤
│ Gradient Boosting │ 0.1180          │ 0.0139                    │
└───────────────────┴─────────────────┴───────────────────────────┘

Conclusión: Gradient Boosting superó a Random Forest en ambas métricas (menor error y menor variabilidad entre folds), por lo que fue el modelo elegido para generar las predicciones finales
(submission_gbr). La validación cruzada confirma que la mejora no es producto del azar de un único split de datos.

Contenido
─────────
• House_Prices___Advanced_Regression_Techniques.ipynb: notebook con el análisis exploratorio, limpieza, feature engineering, entrenamiento y evaluación de modelos.
• train.csv y test.csv: Conjuntos de datos utilizados (dataset oficial de la competencia de Kaggle).
• README.md: Este archivo con la descripción del proyecto.

Cómo Ejecutar
─────────────
 1. Clona el repositorio:
 bash ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
   git clone https://github.com/Yusbleidyk/House_Prices___Advanced_Regression_Techniques.git
──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 1. Abre House_Prices___Advanced_Regression_Techniques.ipynb en Jupyter o Google Colab y ejecuta las celdas en orden.
