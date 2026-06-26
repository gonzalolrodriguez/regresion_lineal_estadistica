# Trabajo Práctico II: Regresión Lineal y Correlación

Este proyecto contiene la resolución del **Trabajo Práctico II** de la materia **Estadística** del **Instituto Politécnico Formosa**. Consiste en un análisis de regresión lineal simple y correlación utilizando Python (Pandas, NumPy y Matplotlib) a través de entornos de Jupyter Notebook.

---

## Introducción

El objetivo principal de este trabajo es analizar y modelar la relación entre dos variables en dos escenarios de estudio diferentes:

- **Caso 1: Altura vs Peso**
  - **Variable independiente (X):** Altura (cm)
  - **Variable dependiente (Y):** Peso (kg)
  - **Muestra ($N$):** 39 observaciones
- **Caso 2: Horas de Estudio vs Calificación**
  - **Variable independiente (X):** Cantidad de horas de estudio
  - **Variable dependiente (Y):** Calificación
  - **Muestra ($N$):** 11 observaciones

Para cada caso, el análisis abarca las siguientes fases:

1.  **Carga de Datos y Definición de Variables:** Identificación de variables independientes y dependientes.
2.  **Tabla de Cálculos:** Generación de un DataFrame en Pandas con columnas calculadas de los productos y cuadrados ($x \cdot y$, $x^2$, $y^2$).
3.  **Sumatorias:** Cálculo de las sumatorias fundamentales ($\sum x$, $\sum y$, $\sum xy$, $\sum x^2$, $\sum y^2$).
4.  **Regresión Lineal:** Obtención de la pendiente ($b$), la ordenada al origen ($a$) y la ecuación de la recta de regresión ($y_c = a + b \cdot x$).
5.  **Correlación:** Cálculo del coeficiente de correlación de Pearson ($r$) y del coeficiente de determinación ($r^2$), interpretando el tipo de correlación y el porcentaje de variabilidad explicada.
6.  **Visualización Gráfica:** Gráfico de dispersión con la recta de regresión trazada sobre los puntos mediante la librería Matplotlib, evaluando la tendencia lineal del modelo.

---

## Estructura del repositorio

- **`tp2_caso1_altura_peso.ipynb`**: Notebook de Jupyter con todo el desarrollo y análisis del Caso 1 (Altura vs Peso).
- **`tp2_caso2_horas_calificacion.ipynb`**: Notebook de Jupyter con todo el desarrollo y análisis del Caso 2 (Horas de Estudio vs Calificación).
- **`TP2Python_Estadistica.pdf`**: Archivo PDF con las pautas y enunciados originales provistos por la cátedra.
- **`requirements.txt`**: Lista de dependencias de Python requeridas para ejecutar el proyecto.

---

### Comparativa de modelos

| Métrica / Resultado                |      Caso 1: Altura vs Peso       | Caso 2: Horas de Estudio vs Calificación |
| :--------------------------------- | :-------------------------------: | :--------------------------------------: |
| **Tamaño de muestra ($N$)**        |                39                 |                    11                    |
| **Sumatoria $\sum x$**             |              $6680$               |                $3722.60$                 |
| **Sumatoria $\sum y$**             |              $2881$               |                   $67$                   |
| **Pendiente ($b$)**                |             $0.9476$              |                 $0.0131$                 |
| **Ordenada al origen ($a$)**       |            $-88.4378$             |                 $1.6579$                 |
| **Ecuación de la recta ($y_c$)**   |   $y_c = -88.44 + 0.95 \cdot x$   |      $y_c = 1.66 + 0.0131 \cdot x$       |
| **Coef. de Correlación ($r$)**     |        $0.4470$ (Positiva)        |           $0.8404$ (Positiva)            |
| **Coef. de Determinación ($r^2$)** |       $0.1998$ ($19.98\%$)        |           $0.7062$ ($70.62\%$)           |
| **Tendencia Lineal**               | Leve tendencia, mucha dispersión. |  Tendencia lineal ascendente muy clara.  |

### Conclusiones

- **Caso 1 (Altura vs Peso):** Aunque existe una relación positiva (a mayor altura, tiende a haber mayor peso), el coeficiente de determinación es bajo ($r^2 \approx 20\%$). Esto indica que la altura por sí sola no explica bien el peso, y que hay una gran dispersión de los datos debido a otros factores (ej. diferencias corporales o valores atípicos como una observación de $160\text{ cm}$ y $120\text{ kg}$).
- **Caso 2 (Horas vs Calificación):** Hay una correlación positiva fuerte ($r \approx 0.84$). El modelo lineal explica el $70.62\%$ de la variabilidad en las calificaciones. Los datos siguen una tendencia ascendente clara y bien definida: a mayor cantidad de horas dedicadas al estudio, mayor es la calificación obtenida.

---

## Instalación y ejecución

Para ejecutar los notebooks de este proyecto de manera local, sigue los pasos descritos a continuación:

### Requisitos

- Tener instalado **Python 3.8** o superior en el sistema.

### Pasos a seguir

1.  **Clonar o descargar el repositorio** en tu máquina local.
2.  **Crear y activar un entorno virtual** (opcional pero recomendado):
    - **En Linux/macOS:**
      ```bash
      python3 -m venv .venv
      source .venv/bin/activate
      ```
    - **En Windows:**
      ```bash
      python -m venv .venv
      .venv\Scripts\activate
      ```
3.  **Instalar las dependencias necesarias:**
    ```bash
    pip install -r requirements.txt
    ```
4.  **Iniciar Jupyter Notebook:**
    ```bash
    jupyter notebook
    ```
    _Esto abrirá la interfaz de Jupyter en tu navegador, desde la cual podrás abrir y ejecutar los archivos `.ipynb` paso a paso._

---

- **Autor:** Rodriguez, Gonzalo
