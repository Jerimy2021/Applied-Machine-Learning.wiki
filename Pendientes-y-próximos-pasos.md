# Pendientes y próximos pasos

## Siguiente paso inmediato

Con el primer modelo base ya evaluado (ver [Modelado](Modelado)), lo
siguiente es sumar el año 2024 al entrenamiento, para tener más casos
reales de la clase minoritaria, y repetir la partición train/test con
varias semillas para reportar un rango de recall, no un solo número (el
test actual tiene solo 31 casos no incapacitantes).

## Decisiones que requieren al equipo de SST

- **Valores `6000` en días de descanso médico:** confirmar si el caso con
  gravedad `MORTAL` es un dato real (lo parece) y qué hacer con los otros
  3 casos sin cargo ANSI registrado.
- **Posible doble registro:** 2 casos de una misma persona el mismo día
  con gravedad distinta.
- **Sumar el año 2024 al entrenamiento:** validar con SST si `días de
  descanso > 0` equivale a incapacitante en esa fuente antes de sumarla.
- **Agrupar `lugar`, `fuente_peligro` y `puesto_trabajo`:** tienen
  cientos de categorías, varias con un solo caso. Agruparlas requiere
  criterio de dominio de SST que todavía no está disponible.

## Fuera de alcance de esta fase

- `experiencia_puesto` normalizada por separado de `experiencia_puesto_meses`,
  se conserva el texto original como referencia.
- Revisión humana adicional del texto libre redactado antes de
  compartirlo fuera del equipo (la heurística actual reduce el riesgo, no
  lo elimina del todo).

Detalle y justificación completa de cada punto en la
[bitácora de decisiones](https://github.com/Jerimy2021/Applied-Machine-Learning/blob/develop/reports/diccionario_datos.md#8-bitácora-de-decisiones)
del diccionario de datos.
