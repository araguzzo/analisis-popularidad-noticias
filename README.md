# Análisis de Popularidad de Noticias

Proyecto desarrollado en el marco de la materia *Aprendizaje Automático* (Licenciatura en Ciencia de Datos, UNSAM).

## 🎯 Objetivo
El objetivo del trabajo fue analizar un conjunto de datos de artículos periodísticos y predecir si una noticia sería **popular o no**, en base a sus características (canal de publicación, promedio de palabras clave, día de la semana, etc.).

## 📊 Descripción del Dataset
Se utilizó el dataset **Online News Popularity** del repositorio de Machine Learning de la Universidad de California (UCI).  
Contiene más de 39.000 registros de artículos publicados en *Mashable.com* con variables sobre contenido, temporalidad y comportamiento de usuarios.

## 🧠 Enfoque del proyecto
- Limpieza y análisis exploratorio (EDA) con **pandas** y **matplotlib**  
- Creación de una variable binaria `popular` usando la mediana de `shares` como umbral  
- Modelado supervisado con **Regresión Logística** y **Árboles de Decisión**  
- Comparación de desempeño frente al modelo trivial  
- Visualización de fronteras de decisión y métricas de evaluación

## 🧰 Tecnologías utilizadas
- Python (pandas, numpy, scikit-learn, matplotlib, seaborn)
- Google Colab

## 📈 Resultados
El modelo de regresión logística alcanzó una **precisión del 58% y un recall del 81%**, superando al modelo base (54%).  
El análisis permitió identificar que variables como `LDA_02`, `kw_avg_avg` y `data_channel_is_entertainment` tienen mayor peso en la predicción de popularidad.

## 👩‍💻 Autor
**Araceli Guzzo**  
Estudiante de Ciencia de Datos – Universidad Nacional de San Martín  
[LinkedIn](https://www.linkedin.com/in/araceli-guzzo/)
