# # 1. Introducción

En este proyecto, llevaremos a cabo un análisis exhaustivo de datos utilizando dos datasets distintos: uno proveniente de un archivo CSV y otro almacenado en una base de datos. El objetivo es demostrar la capacidad de integración y análisis de datos utilizando diversas herramientas y bibliotecas de Python. A través de este proceso, se emplearán técnicas avanzadas para la manipulación, visualización y extracción de información valiosa de los datos, utilizando plataformas populares como Jupyter Lab, Google Colab, o DeepNote.

El proyecto se estructurará de la siguiente manera:

### Selección de la plataforma:
Se utilizará una de las plataformas mencionadas (Jupyter Lab, Google Colab, o DeepNote) para llevar a cabo el análisis. Estas plataformas proporcionan un entorno interactivo ideal para el trabajo con datos y la ejecución de notebooks.

### Uso de dos datasets:
Dataset 1: Proveniente de un archivo CSV.
Dataset 2: Almacenado en una base de datos.

### Consumo de información:
Utilizaremos la biblioteca Pandas para consumir y manipular la información de ambos datasets. Además, se agregarán cinco columnas al dataset,
basadas en el contexto de los datos, para enriquecer el análisis.

### Visualización de datos:
Realizaremos visualizaciones utilizando tres bibliotecas diferentes:
   Matplotlib: Se crearán dos visualizaciones.
   Bokeh: Se crearán dos visualizaciones interactivas.
   Pywalker: Se crearán dos visualizaciones para una exploración visual avanzada.



# 2. Marco teórico de las tecnologías/librerías usadas

En este proyecto, llevaremos a cabo un análisis exhaustivo de datos utilizando diversas herramientas y bibliotecas de Python. A continuación, se presenta una descripción teórica de cada una de las herramientas y librerías utilizadas.
## 1. Jupyter Lab

Jupyter Lab es una interfaz web interactiva para proyectos de Jupyter. Jupyter Lab permite trabajar con documentos y actividades computacionales como Jupyter notebooks, terminales, editores de texto y más, en una sola interfaz. Es una herramienta poderosa para la ciencia de datos y el análisis de datos debido a sus características interactivas y su capacidad para integrar múltiples herramientas en un solo entorno. Algunas de sus características clave incluyen:

* Interactividad: Permite ejecutar código en tiempo real y ver los resultados inmediatamente.
* Integración: Soporta múltiples lenguajes de programación y puede integrarse con herramientas como Git y Docker.
* Extensibilidad: Permite agregar extensiones para mejorar la funcionalidad y personalizar el entorno de trabajo según
    las necesidades del usuario.

## 2. Pandas

Pandas es una biblioteca de software escrita para el lenguaje de programación Python para manipulación y análisis de datos. En particular, ofrece estructuras de datos y operaciones para manipular tablas numéricas y series temporales. Sus componentes principales son:

* DataFrame: Es una estructura de datos bidimensional que puede almacenar datos heterogéneos en filas y columnas etiquetadas.
* Series: Es una matriz unidimensional con etiquetas que puede contener cualquier tipo de datos.

Pandas facilita operaciones como la lectura de datos desde diferentes fuentes (CSV, bases de datos, etc.), la limpieza y preparación de datos, el análisis exploratorio y la agregación de datos.

## 3. NumPy

NumPy (Numerical Python) es una biblioteca fundamental para la computación científica en Python. Proporciona:

*Un objeto de matriz multidimensional altamente eficiente.
*Diversas funciones para realizar operaciones matemáticas y estadísticas en matrices.
*Herramientas para integrar código C/C++ y Fortran.

NumPy es esencial para la manipulación de arreglos y matrices de datos numéricos, lo que lo hace indispensable para el análisis de datos y el desarrollo de algoritmos científicos.

## 4. pyodbc

pyodbc es una biblioteca de Python que facilita la conexión a bases de datos mediante el uso de ODBC (Open Database Connectivity). Permite:

*Conectar a una amplia variedad de bases de datos como SQL Server, MySQL, PostgreSQL, entre otras.
*Ejecutar consultas SQL y obtener resultados de manera eficiente.
*Manejar transacciones y procedimientos almacenados.

pyodbc es crucial para acceder a datos almacenados en bases de datos relacionales, permitiendo la extracción y manipulación de datos directamente desde Python.

## 5. Matplotlib

Matplotlib es una biblioteca de visualización en Python que produce figuras de calidad de publicación en una variedad de formatos y entornos interactivos. pyplot es una colección de funciones que hacen que Matplotlib funcione como MATLAB:

*Permite crear gráficos estáticos, animados e interactivos.
*Soporta una amplia gama de visualizaciones como gráficos de líneas, barras, dispersión, histogramas, etc.
*Es altamente personalizable, lo que permite modificar cada aspecto de una figura.

Matplotlib es ampliamente utilizado en la comunidad científica para la visualización de datos y la creación de gráficos informativos.

## 6. Bokeh

Bokeh es una biblioteca de visualización interactiva para Python que permite crear gráficos interactivos y aplicaciones de visualización de datos en el navegador:

*Genera gráficos interactivos y altamente personalizables utilizando JavaScript.
*Facilita la creación de visualizaciones complejas y dashboards interactivos.
*Integra bien con otras bibliotecas como Pandas y NumPy para la visualización de datos.

Bokeh es ideal para la creación de visualizaciones que requieren interactividad y dinamismo, permitiendo al usuario explorar los datos de manera más profunda.

## 7. Pywalker

Pywalker (también conocido como Pygwalker) es una biblioteca que proporciona una interfaz gráfica interactiva para la exploración visual de datos:

*Facilita la visualización rápida y exploración interactiva de DataFrames de Pandas.
*Permite a los usuarios crear gráficos y realizar análisis exploratorios sin necesidad de escribir mucho código.
*Es útil para el análisis exploratorio de datos (EDA), proporcionando una manera intuitiva de entender las tendencias y patrones en los datos.

Pywalker es valioso para analistas y científicos de datos que buscan una herramienta interactiva y visual para explorar y comprender sus datos rápidamente.

# 3. Descripción del dataset usado

En este proyecto, se utilizan dos datasets distintos, cada uno con un origen diferente: uno proveniente de un archivo CSV y otro almacenado en una base de datos. A continuación, se proporciona una descripción detallada de cada uno de estos datasets, incluyendo su estructura, las variables que contiene y su relevancia para el análisis realizado.

## Dataset 1: Archivo CSV

### Nombre del Archivo: dataset_csv.csv

### Descripción General:

Este dataset contiene información detallada sobre los clientes de una empresa, incluyendo datos personales, información geográfica y puntuaciones de crédito. Fue obtenido de un repositorio interno de la empresa.

Estructura del Dataset:

    Columnas:
        Unnamed: 0: Identificador automático del registro.
        CustomerId: Identificador único del cliente.
        Surname: Apellido del cliente.
        Name: Nombre del cliente.
        Email: Dirección de correo electrónico del cliente.
        CreditScore: Puntuación de crédito del cliente.
        Geography: País de residencia del cliente.
        Gender: Género del cliente.
        Age: Edad del cliente.

Tamaño:

    Número de filas: 10,000
    Número de columnas: 9

Relevancia:
Este dataset es fundamental para identificar patrones y tendencias en el comportamiento de los clientes, analizar la distribución geográfica y demográfica, y evaluar la relación entre las puntuaciones de crédito y otros atributos personales.

## Dataset 2: Base de Datos

### Nombre de la Tabla: dataset_bd

### Descripción General:
Este dataset se almacena en una base de datos relacional y contiene información sobre las transacciones realizadas por los clientes de la empresa. Fue recopilado a través del sistema de gestión de transacciones de la empresa.

Estructura del Dataset:

    Columnas:
        Column 0: Identificador automático del registro.
        CustomerId: Identificador único del cliente.
        Tenure: Duración de la relación del cliente con la empresa (en años).
        Balance: Saldo actual del cliente.
        NumOfProducts: Número de productos que el cliente ha adquirido.
        HasCrCard: Indica si el cliente tiene una tarjeta de crédito (1 = Sí, 0 = No).
        IsActiveMember: Indica si el cliente es un miembro activo (1 = Sí, 0 = No).
        EstimatedSalary: Salario estimado del cliente.
        Exited: Indica si el cliente ha dejado de ser cliente (1 = Sí, 0 = No).

Tamaño:

    Número de filas: 10,000
    Número de columnas: 9

Relevancia:
Este dataset es crucial para evaluar el rendimiento financiero de la empresa, analizar el comportamiento de compra de los clientes y identificar patrones en los métodos de pago utilizados. Los datos almacenados en la base de datos permiten realizar consultas complejas y obtener insights detallados sobre las transacciones.
Integración y Análisis

Ambos datasets serán integrados y analizados utilizando la biblioteca Pandas. Se agregarán cinco nuevas columnas al dataset, basadas en el contexto de los datos y las necesidades del análisis. Estas nuevas columnas podrían incluir cálculos derivados, categorizaciones adicionales o indicadores clave de rendimiento.

La combinación de estos dos datasets permite obtener una visión más completa y detallada del fenómeno en estudio, proporcionando una base sólida para la visualización y el análisis avanzado.

# 4. Descripción de los pasos realizados en el proyecto

Este código establece el entorno necesario para realizar análisis de datos y visualizaciones en Python, configurando e importando varias bibliotecas esenciales:


<h2>Python</h2>
<pre><code>

import pandas as pd
import numpy as np
import pyodbc
import warnings
import matplotlib.pyplot as plt
warnings.simplefilter("ignore")

</code></pre>


* pandas as pd: Pandas es una herramienta poderosa para la manipulación y análisis de datos en Python.
* Numpy as np: Es utilizada para trabajar con arreglos y realizar operaciones matemáticas de manera eficiente.
* pyodbc:  Permite conectarse y ejecutar consultas en bases de datos utilizando ODBC (Open Database Connectivity).
* warnings: Maneja los mensajes de advertencia en Python.
* matplotlib.pyplot as plt: Es una biblioteca para crear visualizaciones en Python.

<h2>Python</h2>
<pre><code>

# Leemos el archivo csv
df_csv = pd.read_csv('informacion_personal.csv')

</code></pre>
    Este código tiene como objetivo leer un archivo CSV y cargar su contenido en un DataFrame de pandas para su posterior manipulación y análisis.

Detalle de la Línea de Código:

    df_csv = pd.read_csv('informacion_personal.csv'):
        pd.read_csv('informacion_personal.csv'): Utiliza la función read_csv de la biblioteca pandas para leer el archivo informacion_personal.csv. Esta función convierte el contenido del archivo CSV en un DataFrame, que es una estructura de datos bidimensional con etiquetas en filas y columnas.
        df_csv: Asigna el DataFrame resultante a la variable df_csv, que contendrá los datos del archivo CSV en formato tabular.

Funcionalidad General:

    Lectura de Datos: Este código es fundamental en cualquier análisis de datos, ya que permite importar datos desde un archivo CSV a un entorno de pandas, facilitando la manipulación y el análisis posterior.
    Facilidad de Uso: La función read_csv de pandas es extremadamente versátil y admite diversos parámetros para manejar diferentes formatos y estructuras de archivos CSV, como especificar el delimitador, manejar valores faltantes, y más.

Este fragmento de código es esencial para cargar datos desde un archivo CSV y comenzar el análisis utilizando las poderosas herramientas de pandas en Python.



![Descripción de la imagen](https://files.fm/u/5metwejknc#/view/9ezemurc7t)