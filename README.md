# 🤖 Proyecto: Modelos Predictivos y Clasificatorios con Validación Cruzada  
### Evaluación Modular – Módulo 6 · Fundamentos de Ingeniería de Datos

---

## 📘 Descripción

Este proyecto implementa **modelos supervisados de Machine Learning** (regresión y clasificación) aplicados a un conjunto de datos de **seguros médicos (insurance.csv)**.  
El objetivo es predecir el **costo del seguro (`charges`)** y clasificar si dicho costo supera un umbral determinado, utilizando **técnicas de validación cruzada** para evaluar el rendimiento y la estabilidad de los modelos.

---

## 🎯 Objetivos

- Aplicar técnicas de **preprocesamiento de datos**: limpieza, codificación y escalado.  
- Entrenar modelos de **regresión y clasificación supervisada**.  
- Evaluar los modelos con **métricas cuantitativas** adecuadas.  
- Comparar resultados mediante **validación cruzada** (Holdout, K-Fold, LOOCV).  
- Documentar y reflexionar sobre el proceso completo en un informe técnico.

---

## 🧩 Componentes del Proyecto

```plaintext
insurance-ml-crossvalidation/
│
├── data/
│ └── insurance.csv
│
├── notebooks/
│ ├── modelo_regresion.ipynb
│ ├── modelo_clasificacion.ipynb
│ └── validacion_cruzada.ipynb
│
├── docs/
│ ├── informe_final_Daniela_Mendez.pdf
│ └── esquema_modelo.png
│
├── scripts/
│ ├── funciones_utiles.py
│ └── visualizaciones.py
│
└── README.md
```

---

## ⚙️ Flujo del Proyecto

1. **Preprocesamiento**  
   - Limpieza y preparación de los datos (`insurance.csv`).  
   - Codificación de variables categóricas y escalado de numéricas.  

2. **Modelo de Regresión**  
   - Entrenamiento de un modelo para predecir el costo del seguro (`charges`).  
   - Uso de **LinearRegression** o **KNeighborsRegressor**.  
   - Evaluación con **MAE**, **RMSE** y **R²**.

3. **Modelo de Clasificación**  
   - Clasificación binaria (`charges > 10000`).  
   - Uso de **LogisticRegression** o **KNeighborsClassifier**.  
   - Evaluación con **Matriz de confusión**, **Precisión**, **Recall**, **ROC-AUC**.

4. **Validación Cruzada**  
   - Comparación entre **Holdout**, **K-Fold** y **Leave-One-Out (LOOCV)**.  
   - Reflexión sobre varianza, bias y estabilidad de los resultados.

5. **Informe Final**  
   - Contiene capturas, resultados, interpretación y conclusiones técnicas.  
   - Archivo: `informe_final_Daniela_Mendez.pdf`.

---

## 📊 Métricas Utilizadas

| Tipo de Modelo | Métricas Principales |
|----------------|----------------------|
| **Regresión** | MAE, RMSE, R² |
| **Clasificación** | Precisión, Recall, ROC-AUC, Matriz de Confusión |

---

## 🧠 Herramientas y Tecnologías

- **Python 3.x**
- **Pandas / NumPy**
- **Scikit-Learn**
- **Matplotlib / Seaborn**
- **Jupyter Notebook / Google Colab**
- **Draw.io / PowerPoint** (para el esquema visual)
- **Markdown / PDF** para la documentación final

---

## 🚀 Ejecución

Puedes ejecutar los notebooks desde **Google Colab** o localmente:

```bash
# Clonar el repositorio
git clone https://github.com/danielamendezgandara/evaluacion-modulo6.git
cd evaluacion-modulo6

# Instalar dependencias
pip install -r requirements.txt
