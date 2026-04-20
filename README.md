# Global Climate Intelligence Pipeline

## Descripción del Proyecto
Este repositorio contiene el proyecto final para la asignatura de **Análisis Exploratorio de Datos** de la **Universidad Nueva Galicia (UNG)**. El objetivo principal es la construcción de un pipeline de datos *end-to-end* que procesa el historial climático de las capitales de los estados de México para predecir y segmentar comportamientos atmosféricos.

## Estructura del Repositorio y Fases

El proyecto está dividido en tres fases principales, siguiendo las mejores prácticas de ingeniería y minería de datos:

* ** Fase 1: Adquisición y ETL Local**
    * Extracción automatizada de datos climáticos históricos (últimos 2 años) usando la API de **Open-Meteo**.
    * Limpieza, estructuración y generación de un dataset con más de 20,000 registros utilizando `pandas`.
* ** Fase 2: Minería de Datos (Scikit-Learn)**
    * **Regresión Lineal:** Predicción de la temperatura máxima en función de la velocidad del viento y la humedad.
    * **Clasificación (Árboles de Decisión):** Predicción de precipitación (variable objetivo binaria) basada en el clima del día anterior.
    * **Clustering (K-Means):** Segmentación de tipos de clima aplicando `StandardScaler` y optimización de *K* mediante el Método del Codo.
* ** Fase 3: Escalabilidad y Big Data (Apache Spark)**
    * Migración del flujo de trabajo a **PySpark** para demostrar el procesamiento distribuido en el "Punto de Inflexión".
    * Aplicación de RDDs y consultas nativas con SparkSQL.
    * Entrenamiento de un modelo de Regresión Lineal Distribuida utilizando `Spark MLlib` para la comparativa de coeficientes métricos.

## Tecnologías y Herramientas Utilizadas
* **Lenguaje Base:** Python 3.x
* **Ingeniería de Datos:** `pandas`, `requests`
* **Machine Learning:** `scikit-learn`
* **Procesamiento Distribuido:** `pyspark` (Apache Spark)
* **Visualización:** `matplotlib`, `seaborn`

## Requisitos e Instalación

Para replicar este proyecto o evaluar el código fuente, es necesario instalar las dependencias principales. El entorno virtual de desarrollo original ha sido excluido del repositorio por eficiencia.

Ejecute el siguiente comando para instalar las librerías necesarias:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn pyspark requests