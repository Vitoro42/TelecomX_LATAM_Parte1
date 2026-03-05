# 📊 Telecom X - Análisis de Evasión de Clientes (Churn)

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.0+-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Status-Finalizado-success?style=for-the-badge)

## 📝 Descripción del Proyecto
Este repositorio contiene el análisis de datos realizado para **Telecom X**, enfocado en entender el fenómeno del **Churn** (evasión de clientes). El objetivo principal fue procesar datos crudos desde una API, limpiarlos y realizar un Análisis Exploratorio de Datos (EDA) para identificar por qué los clientes abandonan la compañía.

---

## 🛠️ Tecnologías y Librerías
* **Pandas**: Manipulación de DataFrames y limpieza.
* **Requests**: Extracción de datos desde formato JSON.
* **Matplotlib & Seaborn**: Generación de visualizaciones estadísticas.
* **JSON**: Procesamiento de estructuras anidadas.

---

## 🔄 Proceso de ETL (Extracción, Transformación y Carga)

El desafío técnico principal fue la estructura del archivo original, que presentaba múltiples niveles de anidación.

1. **Extracción**: Conexión a la API de GitHub para obtener el JSON.
2. **Transformación**:
   * Uso de `pd.json_normalize()` para aplanar los diccionarios internos.
   * Limpieza de espacios vacíos en la columna `Churn`.
   * Conversión de la columna `total_cobrado` de tipo objeto a numérico (float).
   * Renombrado de 21 columnas al español para facilitar el análisis de negocio.
3. **Carga**: Preparación del DataFrame final con **7,032 registros** listos para el análisis.

---

## 📊 Hallazgos Principales (Insights)

### 1. Perfil de la Evasión
La tasa de evasión general se sitúa en un **26.6%**. 

<img width="637" height="266" alt="image" src="https://github.com/user-attachments/assets/8044a09a-fb91-429a-851b-b842f837a0d2" />

### 2. Factores de Riesgo
A través de las visualizaciones, detectamos que:
* **Tipo de Contrato**: Los clientes con contrato **mes a mes** representan el mayor volumen de fugas.
* **Servicio de Internet**: Sorprendentemente, los usuarios de **Fibra Óptica** tienen una mayor tendencia a la evasión que los de DSL.
* **Cargos Mensuales**: Los clientes que se van pagan, en promedio, un **21% más** mensualmente que los que permanecen.

| Variable | Promedio (Se quedan) | Promedio (Se van) |
| :--- | :--- | :--- |
| Tiempo de Contrato | 37.6 meses | 17.9 meses |
| Valor Mensual | $61.30 | $74.44 |

<img width="364" height="251" alt="image" src="https://github.com/user-attachments/assets/1c6f286d-85b1-4dc3-a4d9-4d32c9e4c620" />
<img width="354" height="243" alt="image" src="https://github.com/user-attachments/assets/a38d6f13-f400-44e9-a97d-ee2a6bdd39c1" />
<img width="361" height="278" alt="image" src="https://github.com/user-attachments/assets/19827aeb-5796-4935-b3d8-294f028231bb" />





### 3. Comportamiento en el Tiempo
Identificamos que la "zona de peligro" se encuentra en los primeros **6 meses**. Si el cliente supera el primer año, la probabilidad de abandono cae drásticamente.

<img width="740" height="214" alt="image" src="https://github.com/user-attachments/assets/965bc2aa-194d-4eaa-a8e9-5e7493b02967" />


---

## 💡 Recomendaciones Estratégicas
1. **Fidelización Temprana**: Crear un programa de beneficios exclusivo para los primeros 6 meses de contrato.
2. **Migración de Contratos**: Incentivar económicamente a los clientes de pago mensual para que se trasladen a contratos de 1 o 2 años.
3. **Revisión de Fibra**: Analizar si el Churn en fibra óptica se debe a problemas de estabilidad técnica o de precio percibido.

---

## 🚀 Cómo ejecutar el proyecto
1. Clona este repositorio: `git clone https://github.com/Vitoro42/TelecomX_LATAM_Parte1`
2. Instala las dependencias: `pip install pandas requests matplotlib seaborn`
3. Ejecuta el Jupyter Notebook o el script principal.

---
**Análisis realizado por:** Victor Rubilar  
**LinkedIn:** www.linkedin.com/in/victor-rubilar-inostroza
