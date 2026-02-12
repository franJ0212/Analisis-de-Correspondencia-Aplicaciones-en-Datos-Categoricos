# Análisis de Correspondencia: Aplicaciones en Datos Categóricos

Este repositorio contiene un conjunto de ejercicios prácticos sobre **Análisis de Correspondencia Simple (CA)**, enfocados en la reducción de dimensionalidad y la interpretación de asociaciones en tablas de contingencia utilizando Python y R.

## Descripción del Proyecto

El análisis aborda tres casos de estudio distintos, explorando cómo las técnicas multivariadas pueden revelar estructuras latentes en datos que no siempre son evidentes con pruebas de independencia tradicionales. Se combina teoría y práctica para interpretar mapas perceptuales y perfiles de asociación.

## Contenido del Repositorio

### 1. Relación Ingresos - Satisfacción Laboral
- **Notebook:** `E1_Tarea6_FranciscoJavierHernandezVelasco.ipynb`
- **Enfoque:** Análisis de una muestra de 901 personas para explorar la relación entre niveles de ingreso y satisfacción laboral.
- **Observación:** Se contrasta el resultado de la prueba $\chi^2$ con el análisis de correspondencia, observando cómo la representación gráfica captura relaciones lineales en una dimensión principal.

### 2. Esperanza de Vida Global (Hombres vs. Mujeres)
- **Notebook:** `E2_Tarea6_FranciscoJavierHernandezVelasco.ipynb`
- **Enfoque:** Estudio demográfico sobre 91 países, comparando rangos de edad en la esperanza de vida entre géneros.
- **Observación:** Las proyecciones muestran una clara dependencia entre las categorías de ambos grupos, consistente con los resultados de las pruebas de hipótesis.

### 3. Patrones de Crimen en EE. UU. (1985)
- **Notebook:** `E3_Tarea6_FranciscoJavierHernandezVelasco.ipynb` (R)
- **Datos:** `uscrime.csv`
- **Enfoque:** Análisis de 7 tipos de delitos a través de 50 estados.
- **Observación:** Identificación de patrones regionales y tipos de crimen asociados mediante visualizaciones en 2D y 3D, permitiendo caracterizar el comportamiento delictivo según la geografía.

### 4. Fundamentos Teóricos
- **Documento:** `Tarea6_FranciscoJavierHernandezVelasco.pdf`
- **Tema:** Desarrollo matemático relacionado con el Teorema de Eckart-Young y la aproximación de matrices mediante mínimos cuadrados ponderados en el contexto del CA.

## Herramientas Utilizadas
*   **Python:** Prince, Pandas, Seaborn, Scipy.
*   **R:** FactoMineR, Factoextra, Plotly.

---
*Autor: Francisco Javier Hernández Velasco*
