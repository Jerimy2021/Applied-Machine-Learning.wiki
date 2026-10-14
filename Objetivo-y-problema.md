# Objetivo y problema

Detalle completo en el [README](https://github.com/Jerimy2021/Applied-Machine-Learning/blob/develop/README.md), secciones 1 a 4. Esta página resume el contexto para quien se suma al proyecto.

## Problema de negocio

El área de SST registra los accidentes que ocurren, pero no puede
anticipar cuáles van a derivar en días perdidos. Cuando se reporta un
evento, el jefe de SST decide cómo priorizar la atención por criterio
propio, sin evidencia histórica que lo respalde.

## Objetivo (medible)

Clasificar cada evento como incapacitante o no incapacitante, con recall
de al menos 0.70 sobre la clase no incapacitante (la minoritaria),
superando el baseline de predecir siempre la clase mayoritaria.

## Tipo de problema de ML

Supervisado, clasificación binaria:

- Supervisado porque el histórico ya trae el desenlace real de cada
  evento en la columna `gravedad`.
- Clasificación, no regresión, porque la variable objetivo es categórica.
- Binaria porque las categorías originales de `gravedad` se colapsan en
  dos.
- Por el desbalance de clases, la accuracy sola no sirve: se prioriza
  recall y F1 sobre la clase minoritaria.

## Variable objetivo: `es_incapacitante`

Booleana, derivada de `gravedad` solo en
`accidentes_historico_2012_2022.csv` (única fuente con esa columna).
`True` si el evento generó descanso médico, `False` si no incapacitante o
incidente. Reglas completas en el
[diccionario de datos](https://github.com/Jerimy2021/Applied-Machine-Learning/blob/develop/reports/diccionario_datos.md#3-variable-objetivo-es_incapacitante).

![Distribución de es_incapacitante](https://raw.githubusercontent.com/Jerimy2021/Applied-Machine-Learning/develop/reports/figures/eda_dirigido_distribucion_target.png)

El desbalance 85/15 que se ve en el gráfico mezcla dos épocas: entre 2012
y 2018 todos los registros con etiqueta son incapacitantes (el registro de
casos no incapacitantes empieza en 2019). Por eso el modelo se entrena
solo con 2019-2022, donde la proporción real es 72.5% / 27.5%. Ver
[Preparación de datos](Preparación-de-datos).
