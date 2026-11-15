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

## Decisiones que requieren al equipo de SST (no bloquean la entrega)

Los 3 puntos siguientes ya tienen una propuesta concreta documentada;
solo falta que SST los confirme, no es trabajo pendiente nuestro:

- **Valores `6000` en días de descanso médico:** confirmar si el caso con
  gravedad `MORTAL` es un dato real (lo parece) y qué hacer con los otros
  3 casos sin cargo ANSI registrado.
- **Posible doble registro:** 2 casos de una misma persona el mismo día
  con gravedad distinta.
- **Agrupar `lugar`, `fuente_peligro` y `puesto_trabajo`:** tienen
  cientos de categorías, varias con un solo caso. Agruparlas requiere
  criterio de dominio de SST que todavía no está disponible.

## Fuera de alcance de esta fase (decisión del equipo, no un olvido)

- `experiencia_puesto` normalizada por separado de `experiencia_puesto_meses`,
  se conserva el texto original como referencia.
- Revisión humana adicional del texto libre redactado antes de
  compartirlo fuera del equipo (la heurística actual reduce el riesgo, no
  lo elimina del todo).

Detalle y justificación completa de cada punto en la
[bitácora de decisiones](https://github.com/Jerimy2021/Applied-Machine-Learning/blob/develop/reports/diccionario_datos.md#8-bitácora-de-decisiones)
del diccionario de datos.
