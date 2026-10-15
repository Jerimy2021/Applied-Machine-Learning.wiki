# Pendientes y próximos pasos

## Siguiente paso inmediato

El modelo base ya está evaluado con un rango de recall robusto (ver
[Modelado](Modelado)), y se probó como experimento sumar 2024 (recall
0.868 en test, mejor que 0.806 con 2019-2022 solo). Lo que falta para
adoptarlo como modelo oficial es la confirmación de SST de la equivalencia
`días de descanso > 0` = incapacitante en la fuente 2024.

## Decisiones que requieren al equipo de SST

- **Confirmar el experimento de 2024:** validar si `días de descanso > 0`
  equivale a incapacitante en `accidentes_2024.csv`. Si se confirma, ese
  modelo (recall 0.868, más estable que el de 2019-2022 solo) pasa a ser
  la recomendación oficial.
- **Valores `6000` en días de descanso médico:** confirmar si el caso con
  gravedad `MORTAL` es un dato real (lo parece) y qué hacer con los otros
  3 casos sin cargo ANSI registrado.
- **Posible doble registro:** 2 casos de una misma persona el mismo día
  con gravedad distinta.
- **Agrupar `lugar`, `fuente_peligro` y `puesto_trabajo`:** tienen
  cientos de categorías, varias con un solo caso. Agruparlas requiere
  criterio de dominio de SST que todavía no está disponible.
- **Turno de 2024:** confirmar qué significan los códigos `M` y `C` antes
  de intentar unificarlos con el esquema del histórico.

## Fuera de alcance de esta fase

- `experiencia_puesto` normalizada por separado de `experiencia_puesto_meses`,
  se conserva el texto original como referencia.
- Revisión humana adicional del texto libre redactado antes de
  compartirlo fuera del equipo (la heurística actual reduce el riesgo, no
  lo elimina del todo).

Detalle y justificación completa de cada punto en la
[bitácora de decisiones](https://github.com/Jerimy2021/Applied-Machine-Learning/blob/develop/reports/diccionario_datos.md#8-bitácora-de-decisiones)
del diccionario de datos.
