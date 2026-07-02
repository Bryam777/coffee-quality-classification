# Coffee Quality Classification 

Este proyecto implementa un flujo completo de Ciencia de Datos y Machine Learning para analizar y clasificar la calidad del café basándose en sus características sensoriales y de origen. El objetivo principal es predecir si un lote de café cumple con altos estándares de calidad (clasificación binaria) mediante la evaluación y comparación de múltiples modelos estadísticos y de aprendizaje supervisado.

---

## Tecnologías y Herramientas
* **Lenguaje:** Python
* **Entorno:** Jupyter Notebook
* **Bibliotecas Clave:** Pandas, NumPy, Scikit-Learn, Matplotlib, Seaborn

---

## Fases del Proyecto

### 1. Extracción, Transformación y Carga (ETL)
* **Limpieza de Datos:** Manejo de valores nulos, eliminación de duplicados y filtrado de variables irrelevantes.
* **Ingeniería de Características:** Transformación de variables categóricas, normalización de datos numéricos y preparación del dataset para el modelado.

### 2. Análisis Exploratorio de Datos (EDA)
* Análisis de correlación entre los atributos sensoriales del café (aroma, sabor, cuerpo, acidez, balance) y la calificación final.
* Visualización de distribuciones y detección de valores atípicos (outliers).

### 3. Modelado y Aprendizaje Supervisado
Se entrenaron y evaluaron cuatro algoritmos diferentes para comparar su rendimiento en la tarea de clasificación binaria:
* **Regresión Logística**
* **Máquinas de Vectores de Soporte (SVC)**
* **Árbol de Decisión**
* **Random Forest**

---

## Evaluación de Modelos
Los modelos fueron evaluados utilizando métricas estándar de la industria para asegurar su precisión y capacidad de generalización:
* Matriz de Confusión
* Precisión (Accuracy), Exhaustividad (Recall) y Funtuación F1 (F1-Score)
* Curva ROC y Área Bajo la Curva (AUC)

---

## Cómo Ejecutar el Proyecto

1. Clona este repositorio:
   ```bash
   git clone [https://github.com/TU_USUARIO/coffee-quality-classification.git](https://github.com/TU_USUARIO/coffee-quality-classification.git)
