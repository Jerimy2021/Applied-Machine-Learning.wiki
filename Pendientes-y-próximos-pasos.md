# Pendientes y próximos pasos

**El proyecto tiene 3 hitos. Los 3 están completos y entregados, sin
pendientes abiertos** (ver [Home](Home)). No queda ningún hito
siguiente al que diferir trabajo. El historial de decisiones ya
cerradas (incluidas las que dependían del equipo de SST) está en la
[bitácora de decisiones](https://github.com/Jerimy2021/Applied-Machine-Learning/blob/develop/reports/diccionario_datos.md#8-bitácora-de-decisiones)
del diccionario de datos.

## Cerrado en el Hito 3

- **Llevar el modelo a producción:** hecho. El modelo recomendado
  (Random Forest sobre 2019-2022 + 2024, recall 0.868 en test, ver
  [Modelado](Modelado)) está desplegado en una app pública con
  dashboard y predicción en vivo:
  [applied-machine-learning-ntgcxzubih4xqpmq8rpfay.streamlit.app](https://applied-machine-learning-ntgcxzubih4xqpmq8rpfay.streamlit.app).

## Fuera de alcance del proyecto (no diferido, cerrado)

- **Agrupar `lugar`, `fuente_peligro` y `puesto_trabajo`:** tienen
  cientos de categorías, varias con un solo caso; el modelo las usa tal
  cual. Una entrada anterior de esta página decía que esto quedaba
  "diferido al Hito 3" — era impreciso: el Hito 3 de este curso es
  visualización y comunicación, no *feature engineering*, y con los 3
  hitos completos no hay un hito futuro al que diferir esto. Queda
  fuera de alcance del proyecto tal como se entregó, no pendiente.
