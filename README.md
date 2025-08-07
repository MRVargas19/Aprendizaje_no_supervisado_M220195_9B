# Aprendizaje_no_supervisado_M220195_9B

# 🧠 Análisis de Clientes con K-Means y PCA

## 👤 Presentación

**Nombre del alumno:** Martín Vargas  
**Materia:** Ciencia de Datos / Machine Learning  
**Fecha:** 7 de Agosto de 2025  
**Proyecto:** Segmentación de clientes del sector minorista mediante clustering no supervisado.

---

## 🔍 Introducción

El análisis de datos se ha convertido en una herramienta esencial para que las empresas comprendan mejor a sus clientes. En este proyecto se utiliza un conjunto de datos de clientes del sector minorista para aplicar técnicas de Machine Learning no supervisado con el objetivo de **identificar patrones de consumo** y segmentar a los clientes de forma efectiva.

Se aplicaron las siguientes técnicas:

- 📉 **Reducción de Dimensionalidad con PCA (Análisis de Componentes Principales)**: para visualizar los datos en 2D.
- 🧩 **Clustering con K-Means**: para agrupar a los clientes en diferentes segmentos según sus características de consumo.

Esto permite generar una representación visual clara de los segmentos detectados, facilitando la toma de decisiones para estrategias de marketing, inventario y atención personalizada.

---

## 📦 Dataset

El dataset original contiene datos de gasto en seis categorías:
- Fresh
- Milk
- Grocery
- Frozen
- Detergents_Paper
- Delicassen

Estas variables fueron transformadas logarítmicamente para mejorar la normalidad y la calidad del análisis.

---

## 🧪 Tecnologías utilizadas

- Python 3.x
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

---

*Desarrollado como parte del curso de Ciencia de Datos. Todos los análisis, gráficos y resultados fueron realizados utilizando Jupyter Notebook.*
---

## ✅ Conclusión

A través de la reducción de dimensionalidad con PCA y la aplicación del algoritmo de clustering K-Means, se logró identificar **segmentos claros de clientes** basados en sus patrones de gasto. Estos grupos revelan que ciertos productos como **"Detergents_Paper", "Milk" y "Grocery"** están altamente correlacionados y permiten distinguir comportamientos de compra similares entre los clientes.

Además, el análisis evidenció que los datos están **sesgados a la derecha**, con muchos valores cercanos a cero, lo que justificó la transformación logarítmica inicial. También se detectaron **valores atípicos importantes** que podrían representar clientes inusuales o de alto valor para el negocio.

Estos hallazgos pueden ser útiles para:
- Aplicar **estrategias de marketing personalizadas**,
- Identificar **clientes prioritarios** o de alto valor,
- Mejorar la gestión de inventarios y campañas promocionales.

Este proyecto demuestra el valor del aprendizaje no supervisado como herramienta para **descubrir patrones ocultos en los datos**, incluso cuando no se cuenta con etiquetas o categorías predefinidas.

