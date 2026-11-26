# Detección de tráfico de red sospechoso con Regresión Logística

Clasificador binario (`normal` / `anomaly`) entrenado sobre el dataset **NSL-KDD** para identificar conexiones de red potencialmente maliciosas.

El notebook [`05_evals.ipynb`](05_evals.ipynb) recoge el flujo completo:

1. Carga del dataset en formato ARFF.
2. División en entrenamiento / validación / test (60 / 20 / 20).
3. Preparación de datos con transformadores propios de scikit-learn, ajustados solo con el conjunto de entrenamiento para evitar fuga de datos:
   - Atributos numéricos: imputación por mediana + `RobustScaler`.
   - Atributos categóricos: One-Hot Encoding.
4. Entrenamiento de un modelo `LogisticRegression` (`solver="newton-cg"`).
5. Evaluación: matriz de confusión, precisión, recall, F1, curvas ROC y Precision-Recall.

## Resultados

Clase positiva: `anomaly`.

| Conjunto   | Precisión | Recall | F1     |
|------------|-----------|--------|--------|
| Validación | 0.978     | 0.965  | 0.972  |
| Test       | –         | –      | 0.969  |

## Dataset

**NSL-KDD** es una versión revisada del dataset KDD Cup 99 que corrige algunos de sus problemas, como los registros duplicados. Es un benchmark habitual para comparar métodos de detección de intrusiones en red.

El dataset no se incluye en el repositorio. Puedes descargarlo aquí:

- Descarga directa de los ficheros: https://iscxdownloads.cs.unb.ca/iscxdownloads/NSL-KDD/#NSL-KDD
- Página oficial del Canadian Institute for Cybersecurity (UNB): https://www.unb.ca/cic/datasets/nsl.html

El notebook solo usa **`KDDTrain+.arff`**, el conjunto de entrenamiento completo con etiquetas binarias en formato ARFF. Otros ficheros de la descarga:

| Fichero                    | Contenido                                                              |
|----------------------------|------------------------------------------------------------------------|
| `KDDTrain+.arff`           | Train completo, etiquetas binarias (ARFF) — **el que se usa aquí**     |
| `KDDTrain+.txt`            | Train completo con tipo de ataque y nivel de dificultad (CSV)          |
| `KDDTrain+_20Percent.arff` | Subconjunto del 20 % de `KDDTrain+.arff`                               |
| `KDDTest+.arff`            | Test oficial completo, etiquetas binarias (ARFF)                       |
| `KDDTest+.txt`             | Test oficial con tipo de ataque y nivel de dificultad (CSV)            |
| `KDDTest-21.arff`          | Subconjunto de `KDDTest+` sin los registros de dificultad 21/21        |

Coloca los ficheros en una carpeta `NSL-KDD/` junto al notebook:

```
.
├── 05_evals.ipynb
└── NSL-KDD/
    └── KDDTrain+.arff
```

## Instalación

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook 05_evals.ipynb
```

Probado con Python 3.13.

## Referencias

M. Tavallaee, E. Bagheri, W. Lu y A. Ghorbani, *"A Detailed Analysis of the KDD CUP 99 Data Set"*, Second IEEE Symposium on Computational Intelligence for Security and Defense Applications (CISDA), 2009.
