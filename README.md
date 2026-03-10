# Telecom X – Análisis de Evasión de Clientes (Churn)

## Descripción del proyecto

Este proyecto tiene como objetivo analizar el **comportamiento de cancelación de clientes (Churn)** en la empresa **Telecom X**.
La compañía enfrenta una alta tasa de evasión de clientes, por lo que es necesario identificar los factores que influyen en la cancelación del servicio.

A través de técnicas de **Análisis Exploratorio de Datos (EDA)** y el uso de herramientas de **Data Science en Python**, se busca descubrir patrones en el comportamiento de los clientes que permitan generar **insights estratégicos para mejorar la retención**.

El análisis realizado en este proyecto permitirá que el equipo de **Data Science** pueda posteriormente desarrollar **modelos predictivos de churn**.

---

# Objetivos del proyecto

* Importar datos desde una **API en formato JSON**.
* Aplicar procesos de **ETL (Extracción, Transformación y Carga)**.
* Realizar **limpieza y tratamiento de datos**.
* Explorar los datos mediante **Análisis Exploratorio (EDA)**.
* Crear **visualizaciones para identificar patrones de evasión**.
* Generar **insights y recomendaciones estratégicas** para reducir el churn.

---

# Problema de negocio

La evasión de clientes representa una pérdida importante de ingresos para las empresas de telecomunicaciones.

Comprender **por qué los clientes cancelan el servicio** permite:

* mejorar la experiencia del cliente
* diseñar estrategias de fidelización
* optimizar precios y planes
* anticipar cancelaciones mediante modelos predictivos

---

# Tecnologías utilizadas

El proyecto fue desarrollado utilizando herramientas comunes en proyectos de **Ciencia de Datos**:

* **Python**
* **Pandas** → manipulación de datos
* **NumPy** → operaciones numéricas
* **Matplotlib** → visualización de datos
* **Seaborn** → gráficos estadísticos
* **Google Colab / Jupyter Notebook**

---

# Instalación

Para ejecutar este proyecto en tu entorno local necesitas tener instalado **Python 3** y las siguientes librerías.

Instalar dependencias:

```bash
pip install pandas numpy matplotlib seaborn
```

También puedes ejecutar el proyecto directamente en:

**Google Colab** o **Jupyter Notebook**.

---

# Cómo ejecutar el proyecto

1. Clonar el repositorio:

2. Acceder a la carpeta del proyecto:

3. Abrir el notebook:

4. Ejecutar las celdas en orden para reproducir todo el análisis.

---

# Proceso de análisis

El proyecto se desarrolló siguiendo las etapas típicas de un flujo de **Data Science**.

## 1. Extracción de datos

Los datos fueron importados desde una API pública en formato **JSON** y convertidos a un **DataFrame de Pandas** para facilitar su manipulación.

## 2. Limpieza y transformación de datos

Se realizaron varias tareas de preparación:

* normalización de datos
* conversión de tipos de datos
* manejo de valores nulos
* estandarización de variables categóricas
* creación de la variable **cuentas_diarias**

Estas transformaciones permitieron obtener un dataset limpio y consistente.

## 3. Análisis Exploratorio de Datos (EDA)

Se analizaron distintas variables para comprender el comportamiento de los clientes.

Se realizaron visualizaciones sobre:

* distribución de churn
* churn por tipo de contrato
* churn por método de pago
* churn según cargos mensuales
* churn según antigüedad del cliente (tenure)

---

# Principales insights

El análisis reveló varios factores asociados con la evasión de clientes:

* Los clientes con **contratos mensuales** presentan una mayor probabilidad de cancelación.
* Los clientes con **menor tiempo de permanencia** tienden a cancelar con mayor frecuencia.
* **Cargos mensuales elevados** pueden aumentar la probabilidad de churn.
* Algunos **métodos de pago** muestran mayor asociación con cancelaciones.

Estos resultados permiten comprender mejor el comportamiento de los clientes.

---

# Recomendaciones

A partir del análisis se proponen las siguientes estrategias:

* Incentivar **contratos de largo plazo** mediante descuentos o beneficios.
* Implementar **programas de fidelización para nuevos clientes**.
* Revisar estrategias de **precio para clientes con cargos elevados**.
* Analizar el impacto de ciertos **métodos de pago en la cancelación**.

Estas acciones pueden ayudar a **reducir la tasa de churn y mejorar la retención de clientes**.

---

# Posibles mejoras del proyecto

Este proyecto puede ampliarse con:

* modelos de **Machine Learning para predicción de churn**
* dashboards interactivos con **Power BI o Tableau**
* análisis temporal del comportamiento de clientes
* segmentación de clientes mediante **clustering**

---

# Autor

Proyecto realizado como parte de un desafío de **Data Science aplicado al análisis de churn en telecomunicaciones**.

---

# Licencia

Este proyecto se utiliza con fines educativos y de aprendizaje en análisis de datos.
