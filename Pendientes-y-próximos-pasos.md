# Pendientes y próximos pasos

**Hito 1 y Hito 2 están completos y entregados, sin pendientes abiertos**
(ver [Home](Home)). Esta página existe para que quede trazabilidad de:
(a) las decisiones de negocio que dependían del equipo de SST y ya se
cerraron, (b) lo que se difiere a propósito al Hito 3, y (c) lo que el
equipo decidió dejar fuera de alcance para siempre, con su justificación.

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

## Cerrado con el equipo de SST (2026-11-15)

- **Valores `6000` en días de descanso médico:** confirmado. Solo la fila
  de 2021 (con `cargo_ansi = 6000`, código ANSI Z16.1 de fatalidad) es un
  dato real, se restauró. Las otras 3 sí son error de tipeo, se
  mantienen en `NA`.
- **Posible doble registro:** confirmado que es el mismo accidente con 2
  lesiones registradas en filas separadas, no un doble tipeo. No se tocó
  ninguna fila.

## Fuera de alcance de esta fase (decisión del equipo, no un olvido)

- `experiencia_puesto` normalizada por separado de `experiencia_puesto_meses`,
  se conserva el texto original como referencia.
- Revisión humana adicional del texto libre redactado antes de
  compartirlo fuera del equipo (la heurística actual reduce el riesgo, no
  lo elimina del todo).

Detalle y justificación completa de cada punto en la
[bitácora de decisiones](https://github.com/Jerimy2021/Applied-Machine-Learning/blob/develop/reports/diccionario_datos.md#8-bitácora-de-decisiones)
del diccionario de datos.
