# EA3 Aprendizaje No Supervisado (K-Means)

## Tecnica utilizada
Se aplico **K-Means Clustering** para agrupar clientes del conjunto de entrenamiento y detectar segmentos similares.

## Justificación
K-Means permite identificar grupos homogeneos y luego comparar su **tasa de morosidad (TARGET)**, aportando valor al modelo supervisado.

## Datos utilizados
Archivo: application_train_reducido.csv  
Variables:
- AMT_INCOME_TOTAL
- AMT_CREDIT
- AMT_ANNUITY
- DAYS_BIRTH
- DAYS_EMPLOYED
- EXT_SOURCE_1, EXT_SOURCE_2, EXT_SOURCE_3  
Target: TARGET solo para análisis posterior

## Proceso aplicado (CRISP-DM resumido)
1. Carga del conjunto TRAIN.
2. Imputacion de valores faltantes con mediana.
3. Estandarización de variables numéricas.
4. Prueba de diferentes K (2–7) usando Silhouette Score.
5. Entrenamiento final con K óptimo.
6. Comparacion de clusters con tasa de mora y perfiles.

## Resultados principales
Se observaron clusters con **distintas tasas de mora**, lo que indica segmentos de riesgo diferenciados.

## Utilidad en el proyecto final
Los clusters podrian incorporarse como feature adicional o para definir estrategias de riesgo por segmento.

## Ejecucion
Abrir el notebook EA3_unsupervised_kmeans.ipynb y ejecutar las celdas en orden.

## Conclusiones segun los datos del proyecto

Los clusters obtenidos mostraron una clara diferencia en riesgo:

**Cluster 1 – Bajo riesgo (0% mora):**  
Clientes con mayores ingresos, mejores puntajes externos y mayor estabilidad laboral.

**Cluster 2 – Riesgo medio (20% mora):**  
Buen ingreso pero historial laboral mas inestable.

**Cluster 0 – Alto riesgo (33% mora):**  
Ingreso mas bajo, peor estabilidad laboral y peores puntajes externos.
Estas diferencias indican que el clustering es util para crear segmentación de riesgo y complementar el modelo supervisado de scoring crediticio.

