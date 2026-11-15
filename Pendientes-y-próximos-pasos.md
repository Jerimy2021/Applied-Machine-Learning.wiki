# Pendientes y próximos pasos

**Hito 1 y Hito 2 están completos y entregados, sin pendientes abiertos**
(ver [Home](Home)). Esta página solo lista lo que sigue abierto hacia
adelante. El historial de decisiones ya cerradas (incluidas las que
dependían del equipo de SST) y el alcance que el equipo dejó fuera a
propósito están en la
[bitácora de decisiones](https://github.com/Jerimy2021/Applied-Machine-Learning/blob/develop/reports/diccionario_datos.md#8-bitácora-de-decisiones)
del diccionario de datos, no acá.

## Hacia el Hito 3

- **Llevar el modelo a producción o seguir iterando con más fuentes:**
  SST ya confirmó la recomendación oficial (Random Forest sobre
  2019-2022 + 2024, recall 0.868 en test, ver [Modelado](Modelado)); el
  Hito 3 decide el siguiente paso sobre esa base.
- **Agrupar `lugar`, `fuente_peligro` y `puesto_trabajo`:** tienen
  cientos de categorías, varias con un solo caso. El equipo decidió
  (2026-11-15) diferir esta agrupación al Hito 3, como parte del
  *feature engineering* del próximo modelo, no como limpieza pendiente
  de este hito.
