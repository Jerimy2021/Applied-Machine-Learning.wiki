# Modelado

Hito 2 del curso. Implementado en
[src/prepare.py](https://github.com/Jerimy2021/Applied-Machine-Learning/blob/develop/src/prepare.py)
y
[src/model.py](https://github.com/Jerimy2021/Applied-Machine-Learning/blob/develop/src/model.py),
el notebook
[04_modelado](https://github.com/Jerimy2021/Applied-Machine-Learning/blob/develop/notebooks/04_modelado.ipynb)
solo importa y muestra.

## Objetivo

Recall de al menos 0.70 sobre la clase no incapacitante (la minoritaria),
sobre la población definida en [Preparación de datos](Preparación-de-datos)
(histórico 2019-2022, 451 filas de train y 113 de test).

## Comparación de 5 algoritmos

Regresión Logística, KNN, SVM (RBF), Random Forest y Gradient Boosting,
cada uno afinado con `RandomizedSearchCV` (40 combinaciones, validación
cruzada de 5 pliegues agrupada por evento, solo en train). 4 de los 5
superan el recall de 0.70 en validación cruzada; KNN queda abajo porque no
soporta ponderar las clases.

![Comparación de 5 algoritmos](https://raw.githubusercontent.com/Jerimy2021/Applied-Machine-Learning/develop/reports/figures/modelado_comparacion_cv.png)

## Experimentación y resultado final

Se afinaron con `GridSearchCV` los dos modelos más relevantes de la
comparación (mayor recall y mejor F1): SVM y Random Forest.

| Modelo | Recall en validación cruzada | Recall en test | AUC-ROC en test |
|---|---|---|---|
| SVM (RBF) | 0.880 | 0.258 | 0.792 |
| Random Forest | 0.783 | 0.806 | 0.889 |

SVM lideraba la comparación, pero se desploma en el test: predice casi
todo como incapacitante. Es un caso de sobreajuste a los pliegues de
validación cruzada, con tan pocos datos de la clase minoritaria el score
de CV no fue un buen predictor del desempeño real. Random Forest se
mantiene estable entre CV y test.

![Curvas ROC en test](https://raw.githubusercontent.com/Jerimy2021/Applied-Machine-Learning/develop/reports/figures/modelado_curvas_roc.png)

## Modelo recomendado

**Random Forest**, con `max_depth=12`, `max_features=sqrt`,
`min_samples_leaf=7` y `n_estimators=1000`. En test: recall 0.806
(intervalo de confianza del 95%: 0.637 a 0.908), precisión 0.694, F1 0.746
y AUC-ROC 0.889. Cumple el objetivo de recall con un balance razonable de
precisión.

## Limitaciones

- El test tiene solo 31 casos no incapacitantes, el intervalo de
  confianza del recall es amplio.
- Resultado de una sola partición train/test; puede cambiar algo con otra
  semilla.
- `experiencia_puesto_meses`, `sexo`, `area_responsabilidad` y `anio`
  quedan fuera de X (ver [Preparación de datos](Preparación-de-datos)).
- `descripcion_accidente` (texto libre) no se usa en esta fase.

Siguiente paso en
[Pendientes y próximos pasos](Pendientes-y-próximos-pasos).
