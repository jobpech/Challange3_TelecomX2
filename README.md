# 📑 Proyecto Telecom X - Parte 2

## 1. 📌 Propósito del Análisis
El objetivo principal de este proyecto es **predecir la cancelación de clientes (Churn)** en una empresa de telecomunicaciones, a partir de un conjunto de variables relevantes que describen características demográficas, de servicios contratados y de facturación.  
Este análisis busca **identificar los factores más influyentes en la cancelación** para proponer estrategias de retención que mejoren la lealtad de los clientes y reduzcan pérdidas de ingresos.

---

## 2. 📂 Estructura del Proyecto
![git](https://raw.githubusercontent.com/jobpech/Challange3_TelecomX2/refs/heads/desarrollo/Img/git.png)

## Contenido del repositorio
**README.md** Documento que contiene las instrucciones de uso y guía general del proyecto.

**TelecomX2.ipynb** Notebook de Google Colab con el análisis de datos realizado.

**df_limpo.csv** Archivo CSV que contiene la base de datos utilizada para el análisis con los datos limpios.

**Img/** Carpeta que contiene las imágenes utilizadas en el análisis y documentación.

## 🛠️ Tecnologías Utilizadas

**Lenguaje de programación:**

Python 3.9+

**Análisis y Manipulación de Datos:**

Pandas → manejo y limpieza de datos

NumPy → cálculos numéricos

**Visualización de Datos:**

Matplotlib → gráficos estáticos

Seaborn → visualizaciones estadísticas

**Machine Learning:**

Scikit-learn → entrenamiento de modelos (Regresión Logística, KNN, Random Forest, SVM)

Imbalanced-learn (SMOTE) → balanceo de clases

**Entorno de desarrollo:**

Jupyter Notebook → análisis interactivo

**Control de versiones (opcional):**

Git y GitHub → gestión y documentación del proyecto


---
## 3. 📌 Descripción del proceso de preparación de los datos, incluyendo:
## ⚙️ Preparación de los Datos

1. **Clasificación de Variables:**
   - **Categóricas:** `gender`, `Contract`, `InternetService`, `PaymentMethod`, `TechSupport`, `OnlineSecurity`, entre otras.  
   - **Numéricas:** `tenure`, `MonthlyCharges`, `TotalCharges`.  

2. **Tratamiento de Valores:**
   - Eliminación de valores nulos y registros inconsistentes.  
   - Conversión de `TotalCharges` a formato numérico.  

3. **Codificación y Normalización:**
   - Variables categóricas: **One-Hot Encoding** para modelos lineales y de árboles.  
   - Variables numéricas: **Estandarización (StandardScaler)** para modelos sensibles a la escala (SVM, KNN, Regresión Logística).  

4. **Separación de Datos:**
   - 80% entrenamiento – 20% prueba.  
   - Balanceo de clases (uso de **SMOTE**) para evitar sesgo hacia la clase mayoritaria (clientes que no cancelan).  

5. **Justificación de Modelización:**
   - **Regresión Logística:** interpretabilidad de los coeficientes.  
   - **KNN:** identificación de patrones por similitud.  
   - **Random Forest:** robustez y ranking de variables importantes.  
   - **SVM:** potencia para fronteras de decisión complejas.  

---

## 4. Ejemplos de gráficos e insights obtenidos 

**Distribución de Cancelación:**
  Muestra un desequilibrio: ~27% de clientes cancelan frente a ~73% que permanecen.  


- **Mapa de calor de correlaciones:**
  Detecta que `tenure` está negativamente correlacionado con churn.  

- **Boxplots (cargos mensuales vs. churn):**
  Clientes con cargos mensuales más altos presentan mayor probabilidad de cancelación.  

- **Importancia de Variables (Random Forest):**
  Los factores más relevantes fueron: `Contract`, `Tenure`, `MonthlyCharges`, `TechSupport` y `OnlineSecurity`.  

## 5. Instrucciones para ejecutar el cuaderno, incluyendo qué bibliotecas deben instalarse y cómo cargar los datos tratados.

1. Enlace al Repositorio [Enlace](https://github.com/jobpech/Challange3_TelecomX2)
2. Descargar repositorio 
![g](https://raw.githubusercontent.com/jobpech/Challange3_TelecomX2/refs/heads/desarrollo/Img/g2.png)

3. Ejecutar en google colab jupyter notebook


4. Ejecuta las celdas en orden para:

- Importar los datos.
![g3](https://raw.githubusercontent.com/jobpech/Challange3_TelecomX2/refs/heads/desarrollo/Img/g3.png)

- Realizar la preparación (limpieza, codificación, normalización).
![g4](https://raw.githubusercontent.com/jobpech/Challange3_TelecomX2/refs/heads/desarrollo/Img/g4.png)

- Entrenar y evaluar los modelos (Regresión Logística, KNN, Random Forest, SVM).
![g5](https://raw.githubusercontent.com/jobpech/Challange3_TelecomX2/refs/heads/desarrollo/Img/g5.png)



## 6. Licencia y Créditos

- Datos ficticios/internos para fines de análisis.

- Licencia: MIT (si aplicable)
- Autor: Job Rodolfo Pech Lara- Pagina personal :[jobpech.com](https://jobpech.com/)

## Agradecimientos

![one](https://www.oracle.com/a/ocom/img/rh03-one-logo-with-slogan-lad.png)

![ALURA](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTAEX-HY8btG6ccSdB_3oUIOg9QO1tRKnliIQ&s)


![ORACLE](https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Oracle_logo.svg/2560px-Oracle_logo.svg.png)