# DS-008-TF-IDF-LogisticRegresion-NaiveBayes-CecisionTree-Model-Metrics-ConfusionMatrix-Comparison

# 📊 Comparación de Métricas y Matrices de Confusión entre Modelos de Clasificación de Sentimientos

## 📌 Descripción

Este repositorio contiene notebooks dedicados a la comparación del desempeño de distintos modelos de clasificación de sentimientos, utilizando métricas de evaluación y matrices de confusión como herramientas principales de análisis.

Los modelos analizados son:
- Decision Tree
- Naive Bayes
- TF-IDF + Regresión Logística

El objetivo es identificar qué modelo ofrece el mejor equilibrio entre precisión, estabilidad y capacidad de generalización para la clasificación de sentimientos negativo, neutro y positivo.

## 📂 Archivos incluidos

- `metrics_analysis_all_mod.ipynb`

Notebook enfocado en la comparación de métricas de desempeño entre los modelos analizados.
- `confusion_matrix_analisis_all_mod.ipynb`

Notebook dedicado a la comparación de matrices de confusión para analizar los aciertos y errores de cada modelo por clase.

## 🎯 Objetivos del análisis
- Comparar el rendimiento global de los modelos mediante métricas estándar.
- Analizar el comportamiento de cada modelo frente a las distintas clases de sentimiento.
- Identificar fortalezas y debilidades específicas de cada enfoque.
- Fundamentar la selección del modelo más adecuado desde una perspectiva técnica.

## 📐 Metodología
1. Entrenamiento de modelos

Cada modelo es entrenado bajo condiciones comparables, utilizando el mismo esquema de clases y preprocesamiento del texto.

2. Evaluación mediante métricas

Se analizan métricas como:
  - Accuracy: desempeño global del modelo.
  - Precision: calidad de las predicciones positivas.
  - Recall: capacidad para identificar correctamente cada clase.
  - F1-score: equilibrio entre precision y recall.

Estas métricas permiten una comparación cuantitativa directa entre modelos.

3. Análisis con matrices de confusión

Las matrices de confusión permiten:
- Visualizar los aciertos por clase (diagonal principal).
- Identificar confusiones frecuentes entre sentimientos.
- Detectar sesgos o debilidades en modelos específicos.

## 📊 Interpretación de resultados

El análisis conjunto de métricas y matrices de confusión permite observar que:
- TF-IDF + Regresión Logística suele presentar el mejor equilibrio entre precisión y estabilidad, con menor confusión entre clases.
- Naive Bayes es eficiente y rápido, pero puede presentar dificultades al distinguir clases con características similares.
- Decision Tree puede lograr buenos resultados en ciertos escenarios, pero tiende a ser más sensible a variaciones en los datos y al sobreajuste.

Las matrices de confusión complementan las métricas al mostrar cómo y dónde se producen los errores.

## 🧠 Importancia del enfoque

Este análisis es relevante porque:
- Las métricas globales pueden ocultar errores críticos por clase.
- La comparación visual facilita la interpretación del comportamiento real de los modelos.
- Permite justificar la elección de un modelo no solo por rendimiento, sino por confiabilidad.

## 🛠️ Tecnologías utilizadas
- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib / Seaborn
- Jupyter Notebook / Google Colab

## 🚀 Ejecución

1. Abrir los notebooks:
    - `metrics_analysis_all_mod.ipynb`
    - `confusion_matrix_analisis_all_mod.ipynb`
2. Ejecutar las celdas en orden para reproducir las comparaciones.
3. Analizar los resultados obtenidos para cada modelo.
