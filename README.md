# 💰 MODELOS PREDICTIVOS EN DATOS: DETECCIÓN DE FRAUDE

[![Python](https://img.shields.io/badge/Python-3670A0?style=flat&logo=python&logoColor=ffdd54)](https://www.python.org/)  
[![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)](https://numpy.org/)  
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)](https://pandas.pydata.org/)  
[![Scipy](https://img.shields.io/badge/SciPy-0C5F9C?style=flat&logo=scipy&logoColor=white)](https://scipy.org/)  
[![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=flat&logo=matplotlib&logoColor=white)](https://matplotlib.org/)  
[![Seaborn](https://img.shields.io/badge/Seaborn-0099CC?style=flat&logo=seaborn&logoColor=white)](https://seaborn.pydata.org/)

Este proyecto se enfoca en el **desarrollo de modelos predictivos** para la **detección de fraude** en transacciones, utilizando un enfoque comparativo que incluye técnicas de Machine Learning **supervisado** y **no supervisado**.

---

## 🧠 Contenido del Proyecto

### 1️⃣ Preparación y Análisis de Datos
- Carga de la base principal de datos de fraude (`Fraud_Data.csv`) y una base de apoyo de direcciones IP (`IpAddress_to_Country.csv`).
- La base de fraude incluye: ID de operación, tiempos de registro y compra, valor, ID de dispositivo, fuente (SEO, Ads), navegador, género, edad, dirección IP y la marcación binaria de fraude (0/1).
- Uso de la base de IP para identificar el País correspondiente a cada dirección IP.
- Procesamiento y *feature engineering* (inferido) para preparar los datos para los modelos.

### 2️⃣ Entrenamiento y Modelado
- Implementación de dos enfoques de Machine Learning para la detección de fraude:
  - **Modelo Supervisado:** Implementación de un modelo de **Regresión Logística**.
  - **Modelo No Supervisado:** Implementación de un algoritmo de ML no supervisado (algoritmo específico no especificado, pero se utiliza el enfoque).

### 3️⃣ Evaluación Comparativa
- Análisis detallado de **indicadores de *performance*** para ambos modelos.
- Enfoque crítico en la métrica de **Falsos Negativos** (fraudes comprobados que el modelo no detectó), destacando su importancia en la detección de fraude.
- Generación de la **Curva AUC (Area Under the Curve)** para confirmar el rendimiento comparativo.

---

## 🛠️ Librerías Utilizadas

| Librería       | Uso principal                               |
|----------------|---------------------------------------------|
| **Pandas**     | Manipulación y análisis de datos tabulares (carga y procesamiento de DataFrames)|
| **NumPy**      | Cálculos numéricos y manipulación de arrays|
| **SciPy**      | Funciones matemáticas y científicas especializadas (módulo `scipy.special` mencionado)|
| **Matplotlib** | Visualización de datos y gráficos estáticos|
| **Seaborn**    | Visualización estadística de datos y análisis exploratorio|

---

## 🎯 Objetivo del Proyecto
Construir y contrastar la eficacia de modelos de Machine Learning Supervisado y No Supervisado en la identificación de patrones de fraude, con el fin de seleccionar el modelo que mejor minimice los **Falsos Negativos** y maximice la precisión operativa del sistema.

---

## 📈 Resultados Esperados
- El **Modelo No Supervisado** se espera que demuestre ser ligeramente superior, obteniendo un **AUC de 0.79** en comparación con el **AUC de 0.77** del modelo Supervisado.
- El modelo No Supervisado exhibe un **menor número de Falsos Negativos** (aproximadamente 1600 casos), lo cual es crucial, ya que estos representan fraudes no detectados.
- Conclusión sobre la importancia de mitigar los Falsos Negativos en la detección de fraude, incluso a costa de un mayor número de Falsos Positivos que pueden ser gestionados con análisis manual.

***
