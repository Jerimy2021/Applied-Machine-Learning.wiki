# Exploración de datos (EDA)

4 notebooks, cada uno solo importa funciones de `src/` y muestra
resultados: la lógica vive en el código, no en el notebook.

| Notebook | Qué cubre |
|---|---|
| [00_inventario_fuentes](https://github.com/Jerimy2021/Applied-Machine-Learning/blob/develop/notebooks/00_inventario_fuentes.ipynb) | Hojas, dimensiones, tipos y reporte de nulos de las 5 fuentes crudas |
| [01_eda_accidentes](https://github.com/Jerimy2021/Applied-Machine-Learning/blob/develop/notebooks/01_eda_accidentes.ipynb) | Accidentes por mes, año, área y sexo (2023-2024); boxplots de outliers |
| [02_eda_dirigido](https://github.com/Jerimy2021/Applied-Machine-Learning/blob/develop/notebooks/02_eda_dirigido.ipynb) | 6 preguntas sobre `es_incapacitante`: distribución, correlación de Pearson, Cramér's V, tasas por año y turno |
| [03_estadistica_descriptiva](https://github.com/Jerimy2021/Applied-Machine-Learning/blob/develop/notebooks/03_estadistica_descriptiva.ipynb) | Histórico 2012-2022: numéricas (media, mediana, percentiles, asimetría), categóricas (frecuencias, dominante, cardinalidad), nulos |

## Hallazgos principales

- **Asimetría:** `experiencia_puesto_meses` (mediana 21 meses frente a una
  media de 61) y `dias_perdidos` (máximo 4500) tienen colas largas hacia
  valores altos.
- **Cardinalidad:** `puesto_trabajo`, `lugar` y `fuente_peligro` tienen
  entre 344 y 371 categorías, cerca de 75% con un solo registro.
- **Grafías duplicadas:** `SETIEMBRE` y `SEPTIEMBRE` en `mes` son el mismo
  mes escrito distinto.
- **El registro de casos no incapacitantes empieza en 2019,** no antes
  (ver [Objetivo y problema](Objetivo-y-problema)).

![Distribuciones de las variables numéricas](https://raw.githubusercontent.com/Jerimy2021/Applied-Machine-Learning/develop/reports/figures/descriptiva_histogramas_numericas.png)

Todas las figuras generadas están en
[reports/figures/](https://github.com/Jerimy2021/Applied-Machine-Learning/tree/develop/reports/figures).
