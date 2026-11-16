# Conclusiones finales

El objetivo medible del proyecto ([Objetivo y problema](Objetivo-y-problema))
era clasificar cada evento como incapacitante/no incapacitante con
**recall ≥ 0.70** sobre la clase no incapacitante. El modelo recomendado
(Random Forest sobre 2019-2022 + 2024, `class_weight="balanced"`, ver
[Modelado](Modelado)) lo supera con margen: **recall 0.868 en test** (IC
95%: 0.767-0.929), consistente en 10 particiones distintas (media 0.852,
desviación 0.025).

De los 5 algoritmos comparados, Random Forest ganó no por el mejor score
en validación cruzada (ahí lideraba SVM, 0.880), sino por ser el único
estable entre CV y test: SVM se desplomó a 0.258 en test, un caso de
sobreajuste a los pliegues de validación con pocos datos de la clase
minoritaria. Esa diferencia entre "qué dice la validación cruzada" y
"qué pasa en datos nuevos" es, en retrospectiva, el hallazgo
metodológico más importante del Hito 2.

SMOTENC (sobremuestreo sintético) se evaluó como alternativa para el
desbalance de clases y se descartó con evidencia cuantitativa: empeora
el recall de forma monótona cuanto más balanceo sintético se agrega,
porque suaviza la frontera de decisión justo en la dirección contraria a
la que pide el objetivo del proyecto.

## El proyecto está completo: Hito 3 también

El modelo recomendado quedó desplegado en una app pública y gratis, con
un dashboard de resultados y un formulario de predicción en vivo:
**[applied-machine-learning-ntgcxzubih4xqpmq8rpfay.streamlit.app](https://applied-machine-learning-ntgcxzubih4xqpmq8rpfay.streamlit.app)**
(código en [app/](https://github.com/Jerimy2021/Applied-Machine-Learning/tree/develop/app),
ver [README sección 11](https://github.com/Jerimy2021/Applied-Machine-Learning#11-app-del-hito-3-dashboard--predicción)).
La app usa el modelo del Hito 2 **sin cambios**.

## Limitaciones

- `lugar`, `fuente_peligro` y `puesto_trabajo` (cientos de categorías,
  muchas con un solo caso) no se agruparon; el modelo las usa tal cual
  (agruparlas requiere un criterio de dominio de SST que no estuvo
  disponible, ver la bitácora del
  [diccionario de datos](https://github.com/Jerimy2021/Applied-Machine-Learning/blob/develop/reports/diccionario_datos.md#8-bitácora-de-decisiones)).
- `experiencia_puesto_meses`, `sexo`, `area_responsabilidad` y `anio`
  quedan fuera de X (su disponibilidad depende de la clase objetivo en
  el período de entrenamiento, ver [Preparación de datos](Preparación-de-datos)).
- El texto libre (`descripcion_accidente`) tampoco se usa.
