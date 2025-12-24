# **ENTREGA 1 - APRENDIZAJE AUTOMÁTICO II**

## **1. Objetivo:** 

Clasificación binaria de enfermedad cardiaca, definiendo como clase positiva aquellos pacientes con presencia de enfermedad (`num > 0`).

## **2. Dataset:**

 Heart Disease UCI, de la plataforma Kaggle, URL: https://www.kaggle.com/datasets/redwankarimsony/heart-disease-data.

## **3. Estructura:**

- data/: contiene los datos originales (raw/) y procesados utilizados para el modelado (processed/).
- figures/: contiene la visualización generada con *ydata-profiling* durante el análisis exploratorio, exportada desde el notebook.
- notebooks/: contiene el notebook principal con el desarrollo completo del proyecto.
- reports/: contiene el informe de análisis exploratorio de datos (EDA) en formato PDF.
- results/: contiene el modelo final entrenado y serializado.
- environment.ml-core.yml: fichero que define el entorno conda y las dependencias necesarias para ejecutar el proyecto.

## **4. Reproducibilidad:**

- Gestor de entorno: conda
- Instrucciones:

    Ejecutar en conda prompt:

    ```bash
    conda env create -f environment.ml-core.yml
    conda activate ml-core
    ```
    Luego, si se usa VScode como IDE, seleccionar el kernel python creado (ml-core).