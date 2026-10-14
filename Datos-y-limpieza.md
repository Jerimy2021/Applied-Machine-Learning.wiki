# Datos y limpieza

Esta página resume el [diccionario de datos](https://github.com/Jerimy2021/Applied-Machine-Learning/blob/develop/reports/diccionario_datos.md), que es la fuente completa: ahí está cada columna, cada decisión de limpieza y su justificación.

## Fuentes

5 archivos en `data/raw/` (solo lectura, nunca se commitean). 4 se
procesaron a CSV anonimizados en `data/processed/`:

| Fuente | Procesado como | Filas |
|---|---|---|
| Base de Accidentes 2023 | `accidentes_2023.csv` | 107 |
| Base Accidentes 2024 | `accidentes_2024.csv` | 281 |
| Histórico 2012-2022 (única con `gravedad`) | `accidentes_historico_2012_2022.csv` | 1028 |
| Tablero de accidentes 2025-2026 | `accidentes_2025_2026.csv` | 151 |
| Tablero de incidentes 2025-2026 | `incidentes_2025_2026.csv` | 340 |

`BASE CALCULO INDICADORES 2024.xlsx` no se procesó: son indicadores ya
agregados, no filas por evento.

## Valores faltantes

No se imputa ningún nulo todavía. El patrón depende del año en varias
columnas del histórico, lo que afecta qué variables se pueden usar como X
(ver [Preparación de datos](Preparación-de-datos)).

![Nulos por columna, histórico](https://raw.githubusercontent.com/Jerimy2021/Applied-Machine-Learning/develop/reports/figures/descriptiva_nulos_por_columna.png)
![Nulos por año, histórico](https://raw.githubusercontent.com/Jerimy2021/Applied-Machine-Learning/develop/reports/figures/descriptiva_nulos_por_anio.png)

## Outliers

Se detectan con el rango intercuartílico, pero solo se corrigen a `NA` los
que violan una regla de negocio verificable (por ejemplo, una edad de 0
años es imposible). Un valor extremo no es, por sí solo, un error.

![Boxplot de edad por fuente](https://raw.githubusercontent.com/Jerimy2021/Applied-Machine-Learning/develop/reports/figures/outliers_boxplot_edad_anios.png)

## Privacidad

Los 5 CSV están anonimizados: nombre, apellido y DNI se reemplazan por un
hash (`id_persona`). El texto libre (descripción del accidente) pasa por
una heurística de enmascarado de nombres, revisada a mano dos veces tras
encontrar fugas reales. Detalle completo, incluida la limitación conocida
de esa heurística, en la sección de privacidad del
[diccionario de datos](https://github.com/Jerimy2021/Applied-Machine-Learning/blob/develop/reports/diccionario_datos.md#7-privacidad-anonimización-y-pii).
