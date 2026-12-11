# Modelado Estadístico y Predicción de Precios de Airbnb en CDMX

Este repositorio contiene la implementación en **R** (en formato Jupyter Notebook) del proyecto de análisis exploratorio, modelado lineal y no lineal, validación cruzada, selección de variables, regularización, reducción de dimensionalidad (PCA), remuestreo (Bootstrap) y ensambles (*Gradient Boosting*) aplicado al conjunto de datos de alojamientos de Airbnb en la Ciudad de México (`listings.csv`).

## Estructura del Repositorio

El repositorio está compuesto por los siguientes archivos principales:

* `Proyecto_Final_Airbnb_CDMX_R.ipynb`: Notebook de Jupyter con todo el código en R, análisis, visualizaciones y resultados del proyecto.
* `listings.csv`: Conjunto de datos de alojamientos de Airbnb en la Ciudad de México utilizado para entrenar y evaluar los modelos.
* `README.md`: Documentación con instrucciones de instalación, uso y explicación del funcionamiento del código.

## Requisitos e Instalación

### 1. Entorno de ejecución

Para abrir y ejecutar el notebook necesitas contar con alguno de los siguientes entornos configurado con soporte para **R**:

* **Google Colab** (con entorno de ejecución / runtime en **R**).
* **Jupyter Notebook / JupyterLab** o **VS Code** con el kernel de R (`IRkernel`) instalado ($R \ge 4.1.0$ recomendado).

### 2. Instalación de paquetes en R

La primera celda del notebook verifica e instala automáticamente las librerías necesarias si no están presentes en el entorno. Si deseas instalarlas manualmente antes de ejecutar el análisis, corre el siguiente código en R:

```r
paquetes <- c(
  "tidyverse",
  "jsonlite",
  "glmnet",
  "leaps",
  "splines",
  "patchwork",
  "hexbin",
  "GGally",
  "lmtest",
  "xgboost"
)

faltantes <- paquetes[!paquetes %in% installed.packages()[, "Package"]]
if (length(faltantes) > 0) {
  install.packages(faltantes)
}
```

## Cómo Utilizar el Código

### Ejecución en Google Colab (Recomendado)

1. Descarga `Proyecto_Final_Airbnb_CDMX_R.ipynb` y `listings.csv` de este repositorio.
2. Abre [Google Colab](https://colab.research.google.com/) y sube el archivo `Proyecto_Final_Airbnb_CDMX_R.ipynb`.
3. En el menú superior, ve a **Entorno de ejecución > Cambiar tipo de entorno de ejecución** y verifica que esté seleccionado **R**.
4. En el panel izquierdo de **Archivos** (ícono de carpeta), sube `listings.csv` (quedará ubicado en `/content/listings.csv`).
5. Ejecuta todas las celdas en orden secuencial de arriba hacia abajo (**Entorno de ejecución > Ejecutar todas**).

### Ejecución en Jupyter Local / VS Code

1. Clona este repositorio:

   ```bash
   git clone <URL_DE_TU_REPOSITORIO_PUBLICO>
   cd <NOMBRE_DEL_REPOSITORIO>
   ```

2. Asegúrate de que `Proyecto_Final_Airbnb_CDMX_R.ipynb` y `listings.csv` estén en la misma carpeta (o actualiza la ruta de lectura del CSV en la celda correspondiente si es necesario).
3. Abre el notebook, selecciona el kernel de **R** y ejecuta todas las celdas secuencialmente.

## Documentación del Funcionamiento

El notebook está estructurado en etapas secuenciales diseñadas para garantizar la reproducibilidad y evitar la fuga de datos (*data leakage*):

1. **Configuración y Preprocesamiento de Datos**: Carga de librerías (`tidyverse`, `jsonlite`, entre otras) e importación de `listings.csv`. Se realiza el parseo de campos estructurados, limpieza de valores faltantes (`NA`), filtrado de valores atípicos extremos en precios y características del alojamiento, transformación de variables y división en conjuntos de entrenamiento y prueba (*train/test split*).
2. **Análisis Exploratorio de Datos (EDA)**: Cálculo de estadísticos descriptivos y generación de visualizaciones (`ggplot2`, `patchwork`, `hexbin`, `GGally`) para analizar la distribución de precios, relaciones bivariadas, correlaciones entre predictores y comportamiento por alcaldía y tipo de propiedad.
3. **Modelado Lineal**: Ajuste de modelos de regresión lineal múltiple y evaluación de supuestos estadísticos (linealidad, homocedasticidad con `lmtest`, normalidad de residuos y multicolinealidad).
4. **Modelado No Lineal y Validación Cruzada**: Incorporación de términos polinomiales y *splines* (`splines`) para capturar relaciones no lineales, evaluando el error de generalización fuera de muestra mediante validación cruzada de $k$-pliegues (*k-fold Cross-Validation*).
5. **Selección de Variables y Regularización**: Optimización de la complejidad del modelo mediante selección de subconjuntos (`leaps`) y regresión penalizada con **Ridge** ($L_2$) y **Lasso** ($L_1$) utilizando `glmnet`, ajustando el hiperparámetro $\lambda$.
6. **Reducción de Dimensionalidad (PCA), Bootstrap y Evaluación Final**: Aplicación de Análisis de Componentes Principales (PCA) sobre predictores numéricos, estimación de intervalos de confianza mediante remuestreo *Bootstrap*, modelado comparativo con `xgboost` y evaluación integral de desempeño usando métricas como RMSE y $R^2$.