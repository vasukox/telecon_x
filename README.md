# 📊 Telecom X: Análisis y Prevención de Evasión de Clientes (Churn)

## 🎯 Propósito del Proyecto
Telecom X, una empresa líder en telecomunicaciones, se enfrenta a un alto índice de evasión de clientes (Churn) de origen desconocido. El propósito de este proyecto es actuar como Analista de Datos para extraer, limpiar y explorar la información histórica de los clientes. El objetivo final es diagnosticar los motivos principales de la fuga y entregar un conjunto de datos estructurado y "limpio" para que el equipo de ciencia de datos pueda implementar modelos predictivos de retención.

## 📂 Estructura del Proyecto
El repositorio contiene los siguientes archivos principales:
* `Telecom_X_Analysis.ipynb`: Cuaderno de Google Colab que documenta todo el proceso de código (ETL y EDA).
* `README.md`: Documentación de hallazgos, instrucciones y presentación del proyecto.

## 🛠️ Herramientas y Tecnologías Utilizadas
* **Lenguaje:** Python
* **Extracción de Datos:** Librería `requests` (consumo de API REST / JSON).
* **Tratamiento y Limpieza (ETL):** `pandas` (aplanamiento de JSON, imputación de nulos, feature engineering).
* **Visualización de Datos:** `matplotlib` y `seaborn`.

## 💡 Insights y Descubrimientos Clave (EDA)
A través del Análisis Exploratorio de Datos, identificamos patrones críticos en el comportamiento de los clientes que abandonan la empresa:

1. **El Riesgo del "Mes a Mes":** Más del 50% de la base de clientes tiene contratos mensuales. Las visualizaciones demostraron que la inmensa mayoría de las cancelaciones provienen de este grupo, evidenciando una falta de fidelización a largo plazo.
2. **Fuga Temprana (Antigüedad):** Los diagramas de distribución cruzada (Boxplots) mostraron que los clientes tienden a irse durante sus primeros meses. Esto señala una fuerte fricción en el proceso de adopción inicial (*onboarding*) o expectativas incumplidas.
3. **La Paradoja de la Fibra Óptica:** A pesar de ser el servicio premium, los clientes de Fibra Óptica presentan una tasa de evasión notablemente
