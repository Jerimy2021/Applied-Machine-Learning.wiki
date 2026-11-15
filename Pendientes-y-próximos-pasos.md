# Pendientes y próximos pasos

**Ninguno de los puntos de esta página bloquea Hito 1 ni Hito 2: ambos
están completos y entregados** (ver [Home](Home)). Lo que sigue acá es
(a) decisiones de negocio que dependen del equipo de SST, no de más
trabajo técnico de nuestro lado, y (b) alcance que el equipo decidió
dejar fuera de esta fase a propósito, con su justificación documentada.

## Siguiente paso inmediato

SST confirmó la equivalencia `días de descanso > 0` = incapacitante para
la fuente 2024, así que el modelo reafinado sobre 2019-2022 + 2024
(recall 0.868 en test) ya es la recomendación oficial (ver
[Modelado](Modelado)). El siguiente paso es evaluar si conviene llevarlo
a producción o seguir iterando con más fuentes.

## Cerrado con el equipo de SST (2026-11-15)

Las 3 decisiones que quedaban abiertas ya se resolvieron con el equipo:

- **Valores `6000` en días de descanso médico:** confirmado. Solo la fila
  de 2021 (con `cargo_ansi = 6000`, código ANSI Z16.1 de fatalidad) es un
  dato real, se restauró. Las otras 3 sí son error de tipeo, se
  mantienen en `NA`.
- **Posible doble registro:** confirmado que es el mismo accidente con 2
  lesiones registradas en filas separadas, no un doble tipeo. No se tocó
  ninguna fila.
- **Agrupar `lugar`, `fuente_peligro` y `puesto_trabajo`:** el equipo
  decide diferirlo al Hito 3, como parte del *feature engineering* del
  próximo modelo (no es una limpieza pendiente de este hito).

## Fuera de alcance de esta fase (decisión del equipo, no un olvido)

- `experiencia_puesto` normalizada por separado de `experiencia_puesto_meses`,
  se conserva el texto original como referencia.
- Revisión humana adicional del texto libre redactado antes de
  compartirlo fuera del equipo (la heurística actual reduce el riesgo, no
  lo elimina del todo).

Detalle y justificación completa de cada punto en la
[bitácora de decisiones](https://github.com/Jerimy2021/Applied-Machine-Learning/blob/develop/reports/diccionario_datos.md#8-bitácora-de-decisiones)
del diccionario de datos.
