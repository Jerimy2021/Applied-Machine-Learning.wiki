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

**En palabras simples:** SVM identifica 9 de cada 10 casos leves durante
el entrenamiento, pero en datos nuevos esa cifra cae a solo 8 de 31 (~1
de cada 4). Random Forest acierta 25 de los mismos 31 casos leves (8 de
cada 10), tanto en entrenamiento como en datos nuevos.

SVM lideraba la comparación, pero se desploma en el test: predice casi
todo como incapacitante (acierta las 82 filas de esa clase, pero solo 8
de 31 no incapacitantes). Es un caso de sobreajuste a los pliegues de
validación cruzada, con tan pocos datos de la clase minoritaria el score
de CV no fue un buen predictor del desempeño real. Random Forest se
mantiene estable entre CV y test.

![Matrices de confusión en test](https://raw.githubusercontent.com/Jerimy2021/Applied-Machine-Learning/develop/reports/figures/modelado_matrices_confusion.png)

Cada celda muestra el conteo y, debajo, el % de esa fila (el recall de
esa clase real): se ve de un vistazo que Random Forest acierta el 81% de
los no incapacitantes, mientras SVM solo el 26%.

![Curvas ROC en test](https://raw.githubusercontent.com/Jerimy2021/Applied-Machine-Learning/develop/reports/figures/modelado_curvas_roc.png)

## Validación con varias semillas

Una sola partición train/test puede ser optimista o pesimista por azar
con solo 564 filas. Reajustando el mismo Random Forest (mismos
hiperparámetros, sin volver a buscarlos) sobre 10 particiones distintas:

| | Recall mínimo | Recall promedio | Recall máximo | Desviación |
|---|---|---|---|---|
| Random Forest (2019-2022) | 0.710 | 0.813 | 0.968 | 0.080 |

Las 10 particiones superan el 0.70 que fija el objetivo: el modelo no
depende de haber tenido suerte con la partición del notebook.

## Modelo recomendado (2019-2022)

**Random Forest**, con `max_depth=12`, `max_features=sqrt`,
`min_samples_leaf=7` y `n_estimators=1000`. Recall promedio 0.813 en 10
particiones de test (rango 0.710 a 0.968). Cumple el objetivo de recall
con un balance razonable de precisión. Esta es la salida de la
comparación de algoritmos de arriba; más abajo, la extensión con 2024
la actualiza como recomendación oficial.

## Cómo se eligieron los hiperparámetros

Un Random Forest es un conjunto de árboles de decisión que votan la
predicción final. 3 números resumen cómo quedó configurado: cuántos
árboles vota el bosque (`n_estimators`), qué tan profundo puede llegar
cada árbol antes de decidir (`max_depth`) y cuántos casos mínimos necesita
una rama final antes de poder decidir ahí (`min_samples_leaf`, para que no
decida en base a 1-2 casos sueltos). La búsqueda de estos 3 números pasó
por 3 etapas, todas optimizando el recall de la clase minoritaria:

| Etapa | n_estimators | max_depth | min_samples_leaf | Recall |
|---|---|---|---|---|
| 1. Exploración (`RandomizedSearchCV`, 40 combinaciones al azar, 2019-2022) | 850 | 12 | 8 | 0.783 (CV) |
| 2. Afinado (`GridSearchCV` acotado, 2019-2022) | 1000 | 12 | 7 | 0.806 (test) |
| 3. Final (búsqueda completa + 2024, recomendado) | 358 | 16 | 3 | 0.868 (test) |

![Evolución de hiperparámetros de Random Forest por etapa de búsqueda](https://raw.githubusercontent.com/Jerimy2021/Applied-Machine-Learning/develop/reports/figures/modelado_radar_hiperparametros.png)

**En palabras simples:** de la etapa 1 a la 2 casi no cambia nada, porque
el afinado solo prueba variantes cercanas al mejor resultado de la
exploración. El salto grande es de la 2 a la 3: con 828 filas en vez de
564 (47% más datos, y mejor balanceadas), el modelo puede permitirse
árboles más profundos y ramas finales más chicas sin memorizar ruido, y
necesita menos árboles para que el voto se estabilice. `max_features='sqrt'`
no cambia en ninguna etapa. Resultado: el mejor recall de las 3 (0.868 en
test, ver [Extensión validada: sumar 2024](#extensión-validada-sumar-2024)
abajo).

## Experimento adicional: ¿ayuda el sobremuestreo sintético (SMOTENC)?

**¿Qué es SMOTENC?** Genera filas sintéticas de la clase minoritaria
interpolando entre casos reales similares, respetando que la mayoría de
las columnas de X son categóricas (a diferencia del `SMOTE` clásico, que
solo funciona con variables numéricas). Se evaluó como alternativa a
`class_weight="balanced"`, corriendo solo dentro de cada fold de train,
nunca sobre test. No es lo mismo que generar un dataset simulado
completo, que sigue descartado (ver
[Preparación de datos](Preparación-de-datos): un accidente inventado no
es evidencia de SST).

Se comparó el mismo Random Forest recomendado, con y sin SMOTENC, en 5
intensidades de balanceo, sobre las mismas 10 particiones de la
validación con semillas:

| Configuración | Recall medio (10 semillas) | Recall mínimo | Semillas ≥ 0.70 |
|---|---|---|---|
| Random Forest recomendado (sin SMOTENC) | **0.813** | 0.710 | **10/10** |
| SMOTENC `sampling_strategy=0.4` | 0.806 | 0.677 | 9/10 |
| SMOTENC `sampling_strategy=0.5` | 0.768 | 0.677 | 7/10 |
| SMOTENC `sampling_strategy=0.6` | 0.745 | 0.645 | 6/10 |
| SMOTENC `sampling_strategy=0.75` | 0.713 | 0.613 | 5/10 |
| SMOTENC 1:1 (balance completo) | 0.690 | 0.581 | 6/10 |

![Comparación de recall con y sin SMOTENC](https://raw.githubusercontent.com/Jerimy2021/Applied-Machine-Learning/develop/reports/figures/modelado_comparacion_smote.png)

A más balanceo sintético, menos recall, sin excepciones en las 5
intensidades probadas: el modelo recomendado es el único que supera el
objetivo (recall ≥ 0.70) en las 10 semillas. SMOTENC mejora precisión y
F1, pero no es lo que pide el objetivo de este proyecto. **No se adopta
SMOTENC**; se documenta como alternativa evaluada y descartada con
evidencia, no como una idea sin probar. Código completo en
`notebooks/04_modelado.ipynb` y en
[reports/estrategia_data_preparation.md](https://github.com/Jerimy2021/Applied-Machine-Learning/blob/develop/reports/estrategia_data_preparation.md).

## Extensión validada: sumar 2024

`accidentes_2024.csv` no trae `gravedad`, así que `es_incapacitante` se
deriva con un proxy: `dias_dm > 0`. Coincide con la etiqueta real en 458
de 459 filas del histórico 2019-2022, y **SST confirmó que la misma
equivalencia aplica a la fuente 2024**.

Con la población combinada (828 filas, mejor balanceada: 59.3% / 40.7%
frente al 72.5% / 27.5% de 2019-2022 solo), Random Forest reafinado da un
recall de 0.868 en test (IC 95%: 0.767 a 0.929) y, en 10 semillas, un
rango de 0.806 a 0.882 (media 0.852, desviación 0.025): más alto y más
estable que con 2019-2022 solo (media 0.813, desviación 0.080).

![Comparación de recall: 2019-2022 solo vs. con 2024](https://raw.githubusercontent.com/Jerimy2021/Applied-Machine-Learning/develop/reports/figures/modelado_comparacion_2024.png)

**Con el proxy ya confirmado por SST, este modelo pasa a ser la
recomendación oficial del Hito 2**, en lugar del entrenado solo con
2019-2022: mismo algoritmo y mismo criterio de selección, sobre una
población más grande y mejor balanceada.

## Limitaciones

- `experiencia_puesto_meses`, `sexo`, `area_responsabilidad` y `anio`
  quedan fuera de X (ver [Preparación de datos](Preparación-de-datos)).
- `descripcion_accidente` (texto libre) no se usa en esta fase.
