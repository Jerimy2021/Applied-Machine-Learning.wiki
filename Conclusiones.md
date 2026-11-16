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

## Qué sigue abierto, a propósito

Agrupar `lugar`, `fuente_peligro` y `puesto_trabajo` (cientos de
categorías, muchas con un solo caso) queda diferido al Hito 3 como
trabajo de *feature engineering*, no es un pendiente de limpieza de este
modelo (ver [Pendientes y próximos pasos](Pendientes-y-próximos-pasos)).
La app del Hito 3 (dashboard + predicción, ver
[README sección 11](https://github.com/Jerimy2021/Applied-Machine-Learning#11-app-del-hito-3-dashboard--predicción))
despliega el modelo del Hito 2 **sin cambios**: el agrupamiento de
categorías no es parte de esa entrega.

## Limitaciones

`experiencia_puesto_meses`, `sexo`, `area_responsabilidad` y `anio`
quedan fuera de X (su disponibilidad depende de la clase objetivo en el
período de entrenamiento, ver [Preparación de datos](Preparación-de-datos)).
El texto libre (`descripcion_accidente`) tampoco se usa todavía.
