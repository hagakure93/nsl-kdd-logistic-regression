# Detección de intrusiones en red

Clasificador para la detección de intrusiones en red (IDS): distingue conexiones normales de conexiones anómalas con regresión logística, hecho con [scikit-learn](https://scikit-learn.org/stable/api/index.html) sobre el dataset NSL-KDD.

## Resultados

El modelo se entrena con 75.583 conexiones.

| Notebook | Conjunto | Conexiones | Precisión | Recall | F1 |
|---|---|---|---|---|---|
| [deteccion_intrusiones.ipynb](deteccion_intrusiones.ipynb) | Validación | 25.195 | 97,8 % | 96,5 % | 97,2 % |
| [deteccion_intrusiones.ipynb](deteccion_intrusiones.ipynb) | Test | 25.195 | – | – | 96,9 % |

Las métricas toman `anomaly` como clase positiva, es decir, miden lo bien que el modelo detecta las intrusiones:

- **Precisión:** de las conexiones que el modelo marca como anómalas, qué porcentaje lo es de verdad. Si es baja, hay muchas falsas alarmas.
- **Recall:** de las conexiones anómalas reales, qué porcentaje detecta el modelo. Si es bajo, se escapan ataques.
- **F1:** media armónica de precisión y recall. Resume las dos en un solo número.

En validación, el modelo detecta 11.459 de las 11.874 conexiones anómalas y se le escapan 415. Además, marca como anómalas 256 de las 13.321 conexiones normales (falsas alarmas). En test solo se calcula el F1.

## Cómo funciona

1. **Carga de datos.** Se lee `KDDTrain+.arff` con `liac-arff` y se convierte en un DataFrame de pandas.
2. **División del dataset** en entrenamiento, validación y test (60 / 20 / 20).
3. **Preparación de los datos**, con transformadores propios (`DataFramePreparer` y `CustomOneHotEncoder`):
   - atributos numéricos: rellenar valores nulos con la mediana y escalar con `RobustScaler`
   - atributos categóricos (protocolo, servicio, flag...): codificación One-Hot
   - el transformador se ajusta solo con el conjunto de entrenamiento, para evitar fuga de datos
4. **Entrenamiento** de un modelo [`LogisticRegression`](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html) (`solver="newton-cg"`, 1.000 iteraciones).
5. **Evaluación** con [métricas de scikit-learn](https://scikit-learn.org/stable/modules/model_evaluation.html): matriz de confusión, precisión, recall, F1 y curvas ROC y Precision-Recall sobre el conjunto de validación. Al final se comprueba el modelo con el conjunto de test.

## Dataset

Los datos no se incluyen en el repositorio por su tamaño (unos 70 MB). Se pueden descargar de la web del Canadian Institute for Cybersecurity (UNB): [NSL-KDD](https://iscxdownloads.cs.unb.ca/iscxdownloads/NSL-KDD/#NSL-KDD).

Solo hace falta `KDDTrain+.arff`. Hay que guardarlo así:

```
NSL-KDD/
└── KDDTrain+.arff
```

## Cómo ejecutarlo

Requiere Python 3.

```bash
pip install -r requirements.txt
jupyter notebook
```
