# Análisis Predictivo de Accidentes SST

Proyecto del curso de Machine Learning Aplicado, Ingeniería Industrial.
Clasifica cada accidente reportado como incapacitante o no incapacitante,
para que el área de SST priorice la atención con evidencia histórica en
vez de solo criterio del supervisor.

**Estado:** Hito 1 (ingesta, limpieza, EDA) e Hito 2 (modelado)
**completos y entregados, sin pendientes abiertos.** Modelo recomendado:
Random Forest sobre 2019-2022 + 2024 (confirmado por SST), recall 0.868
en test y 0.852 en promedio sobre 10 particiones (rango 0.806 a 0.882).
Las 3 decisiones de negocio que dependían del equipo de SST ya se
cerraron (2026-11-15); el único punto que sigue abierto es agrupar
categorías de alta cardinalidad, diferido a propósito al Hito 3 (ver
[Pendientes y próximos pasos](Pendientes-y-próximos-pasos)).

## Mapa del proyecto

| Página | Qué encuentras ahí |
|---|---|
| [Objetivo y problema](Objetivo-y-problema) | Contexto de negocio, tipo de problema de ML, variable objetivo |
| [Datos y limpieza](Datos-y-limpieza) | Fuentes, columnas, valores faltantes, outliers, privacidad |
| [Exploración de datos (EDA)](Exploración-de-datos) | Qué cubre cada notebook y los hallazgos principales |
| [Preparación de datos](Preparación-de-datos) | Estrategia de preparación, implementada en `src/` |
| [Modelado](Modelado) | Comparación de 5 algoritmos, experimentación y modelo recomendado |
| [Conclusiones](Conclusiones) | Síntesis del Hito 2: qué se logró, qué se descartó y por qué, qué sigue abierto |
| [Pendientes y próximos pasos](Pendientes-y-próximos-pasos) | Lo único que sigue abierto hacia el Hito 3 |

## Dónde está cada cosa en el repositorio

Esta wiki es un mapa, no reemplaza al repositorio: los documentos
completos y el código viven ahí.

| Qué buscas | Dónde está |
|---|---|
| Resumen técnico completo del proyecto | [README.md](https://github.com/Jerimy2021/Applied-Machine-Learning/blob/develop/README.md) |
| Diccionario de datos y bitácora de decisiones | [reports/diccionario_datos.md](https://github.com/Jerimy2021/Applied-Machine-Learning/blob/develop/reports/diccionario_datos.md) |
| Estrategia de preparación de datos | [reports/estrategia_data_preparation.md](https://github.com/Jerimy2021/Applied-Machine-Learning/blob/develop/reports/estrategia_data_preparation.md) |
| Notebooks (ingesta, EDA, estadística descriptiva) | [notebooks/](https://github.com/Jerimy2021/Applied-Machine-Learning/tree/develop/notebooks) |
| Código reutilizable (limpieza, ingesta, EDA, modelado) | [src/](https://github.com/Jerimy2021/Applied-Machine-Learning/tree/develop/src) |
| Flujo de limpieza paso a paso | [CONTRIBUTING.md](https://github.com/Jerimy2021/Applied-Machine-Learning/blob/develop/CONTRIBUTING.md) |
