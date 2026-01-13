# Optimización de Pozos Petroleros mediante ML y Bootstrapping (OilyGiant)

![Python](https://img.shields.io/badge/Python-3.x-blue.svg)
![Scikit-Learn](https://img.shields.io/badge/Library-Scikit--Learn-orange)
![Machine Learning](https://img.shields.io/badge/Focus-Machine%20Learning-green)

## 📌 Objetivo
Seleccionar las mejores ubicaciones para 200 pozos petroleros nuevos en tres regiones distintas, maximizando el beneficio total y analizando los riesgos financieros asociados mediante técnicas de remuestreo.

## ⚙️ Tecnologías Utilizadas
* **Lenguaje:** Python
* **Librerías:** Pandas, Scikit-Learn (LinearRegression), NumPy, Matplotlib.
* **Técnicas:** Regresión Lineal, Bootstrapping, Análisis de Riesgo y Punto de Equilibrio.

## 📈 Metodología
1. **Modelado:** Se entrenó un modelo de regresión lineal para predecir el volumen de reservas en cada pozo.
2. **Análisis de Beneficio:** Se calculó el volumen mínimo necesario por pozo para cubrir la inversión de 100 millones de USD por región.
3. **Bootstrapping:** Se simularon 1,000 escenarios para cada región para obtener:
   * Beneficio promedio.
   * Intervalo de confianza del 95%.
   * Probabilidad de pérdida (riesgo).

## 📊 Visualización de Resultados


## 🎯 Conclusión
El modelo identificó la región con el mejor balance entre beneficio proyectado y nivel de riesgo, asegurando que la probabilidad de pérdidas fuera inferior al umbral del 2.5% exigido por la compañía.

---
*Proyecto desarrollado para el análisis estratégico de extracción de recursos.*
