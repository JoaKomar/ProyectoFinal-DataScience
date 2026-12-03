# Predicción de Abandono de Clientes (Customer Churn)

Proyecto de Machine Learning desarrollado en Python para analizar y predecir el abandono de clientes de una empresa de telecomunicaciones mediante un modelo de clasificación.

## Objetivo

Identificar patrones en los datos de los clientes que permitan estimar si un cliente abandonará la compañía, utilizando diferentes características relacionadas con su antigüedad, facturación y uso del servicio.

## Tecnologías utilizadas

- **Python**
- **Pandas:** manipulación y análisis de datos.
- **Matplotlib y Seaborn:** visualización de datos.
- **Scikit-learn:** selección de características, entrenamiento y evaluación del modelo.
- **Random Forest:** algoritmo de clasificación.

## Variables del dataset

El conjunto de datos contiene 1.000 registros y las siguientes variables:

| Variable | Descripción |
|---|---|
| `antiguedad_meses` | Antigüedad del cliente en meses. |
| `factura_mensual` | Importe de la factura mensual. |
| `uso_datos_gb` | Consumo de datos en GB. |
| `llamadas_soporte` | Cantidad de llamadas al soporte técnico. |
| `tiene_contrato` | Indica si el cliente tiene contrato. |
| `abandono` | Variable objetivo: indica si el cliente abandonó la compañía. |

## Proceso de trabajo

1. **Carga y exploración de datos:** lectura del dataset y análisis inicial de sus características.
2. **Preparación de datos:** separación de las variables predictoras y la variable objetivo.
3. **División del dataset:** separación en conjuntos de entrenamiento (70%) y prueba (30%).
4. **Selección de características:** utilización de `SelectKBest` con `f_classif` para seleccionar las tres variables más relevantes.
5. **Entrenamiento:** implementación de un modelo `RandomForestClassifier` con 100 estimadores.
6. **Evaluación:** análisis del rendimiento mediante accuracy, matriz de confusión y reporte de clasificación.

## Resultados

El modelo obtuvo los siguientes resultados sobre el conjunto de prueba:

- **Accuracy:** 77,33%.
- **Precisión para detectar abandonos:** 0,32.
- **Recall para detectar abandonos:** 0,35.
- **F1-score para abandonos:** 0,33.

Las tres características seleccionadas fueron:

- `factura_mensual`
- `llamadas_soporte`
- `tiene_contrato`

## Conclusiones

Aunque el modelo alcanzó un accuracy del 77,33%, este resultado debe interpretarse considerando el desbalance de clases: solamente 49 de los 300 registros del conjunto de prueba corresponden a clientes que abandonaron la compañía.

El modelo identifica correctamente a una gran parte de los clientes que permanecen, pero todavía tiene dificultades para detectar a quienes abandonan.

Como posibles mejoras se plantea utilizar técnicas de balanceo de clases, probar otros algoritmos de clasificación y revisar valores atípicos del dataset.

## Autor

**Joaquín Márquez**

[GitHub](https://github.com/JoaKomar)
