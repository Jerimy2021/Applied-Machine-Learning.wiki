# Preparación de datos

Estrategia aprobada por el equipo, documentada en
[reports/estrategia_data_preparation.md](https://github.com/Jerimy2021/Applied-Machine-Learning/blob/develop/reports/estrategia_data_preparation.md)
e implementada en
[src/prepare.py](https://github.com/Jerimy2021/Applied-Machine-Learning/blob/develop/src/prepare.py)
y
[src/model.py](https://github.com/Jerimy2021/Applied-Machine-Learning/blob/develop/src/model.py).
El resultado del modelado está en [Modelado](Modelado).

## Decisiones clave

**Población de entrenamiento:** solo histórico 2019-2022 (564 filas con
etiqueta), no el histórico completo. Antes de 2019, el 100% de los casos
con etiqueta son incapacitantes: incluirlos haría que el modelo aprenda la
época, no el riesgo.

**Variables predictoras (X):** `edad_anios` más 7 categóricas (`turno`,
`programa`, `lugar`, `puesto_trabajo`, `fuente_peligro`,
`actividad_realizada`, `mes`). Se excluyen `experiencia_puesto_meses`,
`sexo`, `area_responsabilidad` y `anio`, porque en 2019-2022 su
disponibilidad depende de la clase objetivo.

**Nulos:** no se eliminan filas. `edad_anios` se imputa con la mediana de
train; los nulos de las categóricas pasan a una categoría `SIN_DATO`.

**Duplicados:** no hay filas idénticas. Los eventos con varios
trabajadores afectados se mantienen juntos en la partición.

**Aumento de datos:** no se genera un dataset simulado. Un accidente
inventado no es evidencia de SST. Si hacen falta más datos, la vía es
sumar 2024 (fuente real con casos no incapacitantes).

**Outliers:** se corrige a `NA` solo lo que viola una regla de negocio
verificable (por ejemplo, edad menor o igual a 0). `edad_anios` no tiene
ningún valor fuera de rango en 2019-2022.

**Transformación y encoding:** `StandardScaler` para `edad_anios`,
`OneHotEncoder` para las categóricas (agrupando categorías poco frecuentes
en `OTROS`). Sin Label Encoding.

**Partición train/test:** 80/20, estratificada por `es_incapacitante`,
`random_state=42`, con los eventos de varios trabajadores juntos en el
mismo lado.

**Prevención de fuga de información:** todo lo que aprende de los datos
(imputación, escalado, encoding) se ajusta solo con train, dentro de un
pipeline.

## Hallazgos ya cerrados con SST (2026-11-15)

- Los valores `6000` en días de descanso médico: solo la fila con
  `cargo_ansi = 6000` (código ANSI Z16.1 de fatalidad) era un dato real,
  se restauró. Las otras 3 sí eran error de digitación, se mantienen en
  `NA`.
- Los 2 casos de una misma persona registrada el mismo día con gravedad
  distinta: confirmado que es un mismo accidente con 2 lesiones en filas
  separadas, no un doble registro.

Detalle en [Pendientes y próximos pasos](Pendientes-y-próximos-pasos).
