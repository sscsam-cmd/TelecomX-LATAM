# 📊 Telecom X – Análisis de Evasión de Clientes (Churn)

## 📌 Descripción del Proyecto

Este proyecto tiene como objetivo analizar la **evasión de clientes (Churn)** en la empresa Telecom X.
La compañía enfrenta una tasa significativa de cancelaciones y busca comprender los factores que influyen en la pérdida de clientes.

A través del uso de **Python y herramientas de análisis de datos**, se realizó un proceso completo que incluyó:

* Extracción de datos desde una API
* Limpieza y transformación de datos
* Análisis exploratorio (EDA)
* Visualización de patrones de comportamiento
* Generación de insights estratégicos

El objetivo final es identificar patrones que ayuden a **reducir la tasa de cancelación y mejorar la retención de clientes**.

---

# 🎯 Objetivos del análisis

* Analizar la distribución de la evasión de clientes.
* Identificar variables que influyen en la cancelación del servicio.
* Explorar patrones en variables categóricas y numéricas.
* Generar insights que apoyen la toma de decisiones estratégicas.

---

# 🗂️ Estructura del Proyecto

```
TelecomX-Churn-Analysis
│
├── TelecomX_LATAM.ipynb   # Notebook con todo el análisis
└── README.md              # Documentación del proyecto
```

---

# ⚙️ Tecnologías Utilizadas

Este proyecto fue desarrollado utilizando:

* **Python 3**
* **Pandas** → manipulación de datos
* **NumPy** → operaciones numéricas
* **Matplotlib** → visualización de datos
* **Seaborn** → gráficos estadísticos
* **Jupyter Notebook / Google Colab**

---

# 🔄 Proceso de Análisis

## 1️⃣ Extracción de Datos

Los datos fueron obtenidos desde una API en formato **JSON** y convertidos a un **DataFrame de Pandas** para su manipulación.

## 2️⃣ Limpieza y Transformación

Durante esta etapa se realizaron varias tareas:

* Eliminación de valores faltantes en la variable **Churn**
* Conversión de **TotalCharges** a formato numérico
* Eliminación de registros inconsistentes
* Creación de nuevas variables como **Cuentas_Diarias**
* Estandarización de variables categóricas

El dataset final quedó compuesto por:

**7032 registros y 22 variables sin valores nulos.**

---

# 📊 Análisis Exploratorio de Datos (EDA)

Se realizaron diferentes visualizaciones para identificar patrones en el comportamiento de los clientes.

### Distribución del Churn

* **73.4%** de los clientes permanecen en la empresa
* **26.6%** de los clientes cancelan el servicio

Esto indica que aproximadamente **1 de cada 4 clientes abandona la empresa**.

---

### Análisis por Variables Categóricas

Se analizaron variables como:

* Género
* Tipo de contrato
* Método de pago
* Servicio de internet

Principales hallazgos:

* El **género no tiene impacto significativo** en la cancelación.
* Los clientes con **contratos Month-to-month presentan la mayor tasa de evasión**.
* El método de pago **Electronic Check** tiene mayor número de cancelaciones.
* Los clientes con **internet de fibra óptica** presentan mayor churn.

---

### Análisis por Variables Numéricas

También se analizaron variables como:

* Tiempo como cliente (`tenure`)
* Cargos mensuales
* Total gastado
* Gasto diario

Principales hallazgos:

* **Clientes nuevos cancelan más frecuentemente.**
* Los clientes que cancelan tienen **cargos mensuales más altos**.
* Los clientes que cancelan presentan **menor gasto total**, debido a su menor tiempo en la empresa.

---

# 💡 Conclusiones

El análisis muestra que la evasión de clientes está principalmente relacionada con:

* Contratos **Month-to-month**
* **Altos cargos mensuales**
* **Clientes con poca antigüedad**
* Uso de **Electronic check** como método de pago

Estos factores indican que el compromiso contractual y los costos del servicio influyen significativamente en la cancelación.

---

# 🚀 Recomendaciones

Con base en el análisis realizado, se sugieren las siguientes acciones:

* Ofrecer **incentivos para contratos de largo plazo**.
* Mejorar la **experiencia de los clientes durante los primeros meses**.
* Promover **métodos de pago automáticos**.
* Analizar la calidad o percepción del servicio **Fiber Optic**.
* Evaluar estrategias de **retención temprana para clientes nuevos**.

---

Proyecto desarrollado como parte del desafío de **Data Science - Telecom X**.
