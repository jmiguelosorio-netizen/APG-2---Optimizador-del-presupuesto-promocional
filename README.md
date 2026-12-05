# Optimización del presupuesto promocional en clientes estratégicos de e-commerce mediante Machine Learning y programación entera

Código del informe final de la Actividad Práctica de Graduación del Magíster en Business Analytics, Escuela de Negocios, Universidad Adolfo Ibáñez.

- **Autor:** José Miguel Osorio Nickel
- **Profesora guía:** Claudia Arellano
- **Empresa:** Unilever Chile, área de Digital Commerce B2B
- **Fecha:** diciembre de 2026

Este repositorio corresponde al **Anexo C (Código y repositorio)** del informe.

## Resumen del proyecto

Unilever Chile destina un presupuesto promocional mensual a sus clientes estratégicos de e-commerce, PedidosYa (PEYA) y Mercado Libre (MELI). El aporte promocional se paga sobre todas las unidades vendidas durante la campaña, y no solo sobre las incrementales, por lo que una promoción puede aumentar la venta y aun así destruir valor. La herramienta recomienda qué productos promocionar y con qué descuento para maximizar la ganancia neta de Unilever, sujeta al presupuesto, al costo del acuerdo comercial con cada canal y a las reglas comerciales vigentes.

La solución tiene cuatro capas, iguales en ambos canales (informe, sección 5.1):

1. **Predicción de ventas con LightGBM.** En PEYA, con historia desde septiembre de 2024, el modelo aprende directamente la respuesta al descuento a partir del aporte planificado. En MELI, con historia solo desde enero de 2026, se usa un modelo híbrido: LightGBM predice la venta base y una curva de elasticidad por SKU, acotada en −3 (Bijmolt et al., 2005), estima la respuesta al descuento.
2. **Valoración económica.** Cada opción de descuento se traduce en inversión, unidades incrementales y ganancia neta con márgenes reales, el aporte pagado sobre todas las unidades y el acuerdo comercial (sección 5.4).
3. **Optimización entera** con OR-Tools y el solver SCIP (sección 5.5 y Anexo A).
4. **Validación:** WAPE ex-ante, sesgo, backtest rolling, contraste con datos observados y pruebas de sensibilidad (sección 5.7).

## Contenido

```
optimizador-promociones/
├── APG_peya.ipynb
├── APG_meli.ipynb
├── README.md
├── requirements.txt
├── .gitignore
├── scripts/
│   └── promos_limpieza_v3.py
└── figuras/
    ├── figuras_informe.py
    └── Figura_*.png        (figuras del informe, solo razones e índices)
```

| Archivo | Descripción |
|---|---|
| `APG_peya.ipynb` | Modelo directo de PedidosYa: limpieza, panel producto × semana, modelos LightGBM v1 y v2, margen, plan mensual óptimo, backtest y contraste con datos observados. |
| `APG_meli.ipynb` | Modelo híbrido de Mercado Libre: venta base con LightGBM, curva de elasticidad, plan semanal óptimo, backtest y sensibilidad a la elasticidad. |
| `scripts/promos_limpieza_v3.py` | Limpieza y regeneración de la base de ventas de MELI (genera `base_modelo_meli_final.csv`). |
| `figuras/figuras_informe.py` | Código de las figuras del informe (ver «Figuras del informe»). |

## Relación entre el código y el informe

**APG_peya.ipynb**

| Sección del notebook | Sección del informe |
|---|---|
| 0–2. Configuración, carga, limpieza y panel semanal | 4.1 Fuentes de información y reglas de limpieza; 4.2 Construcción del panel |
| 3. Análisis descriptivo | 4.1 (distribución histórica de descuentos) |
| 4. Elasticidad log-log (referencia interpretativa) | 5.2 Modelo de predicción en PedidosYa |
| 5. Modelo v1 (descuento observado, referencia) | 5.2 y 6.1 (WAPE ex-post) |
| 6. Optimizador: parámetros y formulación entera | 5.5 Optimización; 5.6 Regla de descuentos; Anexo A |
| 7. Modelo v2: aporte planificado | 5.2 y 6.1 Validación predictiva |
| 8. Margen unitario por EAN | 4.3 Márgenes y resguardo de información |
| 9. Plan mensual óptimo | 6.2.1 Plan propuesto para PedidosYa |
| 10. Comparativo histórico vs. sugerido | 6.3 Backtest |
| 11. Backtest y resultado con datos observados | 6.3 Backtest; 6.4 Contraste con datos observados |
| 12. Exportar plan y análisis complementarios | 6.5 Sensibilidad; Anexo B |
| 13. Análisis post-mortem con datos observados | 6.4 Contraste con datos observados |

**APG_meli.ipynb**

| Sección del notebook | Sección del informe |
|---|---|
| 0–1. Configuración y carga de la base semanal | 4.1 Fuentes de información y reglas de limpieza |
| 2. Elasticidad por SKU (contracción hacia la BU) | 5.3 Modelo híbrido de Mercado Libre |
| 3–4. Variables, entrenamiento y referencias simples | 5.3 y 6.1 Validación predictiva |
| 5. Validaciones | 6.1 Validación predictiva |
| 6. Tabla de respuesta híbrida | 5.3 Modelo híbrido de Mercado Libre |
| 7. Economía: margen, aporte real y valoración | 4.3 Márgenes; 5.4 Valoración económica |
| 8. Plan semanal y optimización | 5.5 Optimización; 6.2.2 Plan propuesto para Mercado Libre |
| 9. Backtest y validación del modelo híbrido | 6.3 Backtest |
| 10. Frontera de presupuesto y sensibilidad a la elasticidad | 6.5 Sensibilidad |
| 11. Planificación de la próxima semana y exportación | Anexo B |
| 12. Análisis post-mortem con datos observados | 6.4 Contraste con datos observados |

## Figuras del informe

`figuras/figuras_informe.py` genera las figuras de resultados a partir de las salidas de los notebooks. Las imágenes finales están en `figuras/` con la numeración del informe:

| Archivo | Figura del informe |
|---|---|
| — | Figura 1: balance económico de una promoción de 30% OFF (ejemplo ilustrativo, 2.2; gráfico hecho en Word) |
| `Figura_2_Flujo_PedidosYa.png` | Figura 2: flujo metodológico de PedidosYa (5.2) |
| `Figura_3_Flujo_MercadoLibre.png` | Figura 3: flujo metodológico de Mercado Libre (5.3) |
| `Figura_4_WAPE_ex_ante.png` | Figura 4: WAPE mensual ex-ante frente a las referencias simples (6.1) |
| `Figura_5_Backtest_PedidosYa.png` | Figura 5: backtest de PedidosYa, plan ejecutado frente a óptimo (6.3) |
| `Figura_6_Venta_necesaria_vs_observada.png` | Figura 6: venta necesaria para recuperar el aporte frente a la observada (6.4) |
| `Figura_7_Sensibilidad.png` | Figura 7: sensibilidad, ganancia frente a volumen (PEYA) y tope de elasticidad (MELI) (6.5) |

Los diagramas de flujo (figuras 2 y 3) no se generan con código.

## Datos (no incluidos por confidencialidad)

Los costos, márgenes, precios y condiciones comerciales con los clientes son información confidencial de Unilever (informe, secciones 4.3 y 7.4) y **no se incluyen en este repositorio**. Los datos son de nivel producto, canal y semana, y no contienen información personal de consumidores. Para ejecutar el código, copia los archivos de entrada con estos nombres:

`data/peya/`

- `sell_out_peya.xlsx`: venta por EAN y fecha (hoja "SO")
- `aportes_peya.xlsx`: aportes por campaña
- `historico_aportes_peya.xlsx`: aportes consolidados 2024–2026
- `maestra_peya.xlsx`: catálogo del cliente (precio regular s/IVA)
- `costos_sap.xlsx`: costo de producto terminado
- `sabana_productos.csv`: cruce EAN ↔ código SAP

`data/meli/`

- `base_modelo_meli_final.csv`: salida de `scripts/promos_limpieza_v3.py`
- `aportes_meli.xlsx`: aporte real por campaña (hoja "RESUMEN AO")
- `maestra_meli.xlsx`: maestra del cliente
- `costos_sap.xlsx`: costo de producto terminado

La carpeta `data/` está en el `.gitignore`. Las rutas se pueden cambiar con las variables de entorno `APG_DATOS_PEYA` y `APG_DATOS_MELI`.

### Qué no se incluye

- Los datos de entrada anteriores (ventas, aportes, maestras y costos).
- Los márgenes y precios por producto (los ajustes manuales `PRECIO_MANUAL`, `PRECIO_ESCALADO` y `COSTO_CAJA_MANUAL` están vacíos).
- El porcentaje del acuerdo comercial con cada canal (φ en la sección 5.4 del informe; `FEE_AO` en el código), que se define con una variable de entorno.
- Los archivos que genera el código: panel, base del modelo, planes óptimos, backtest y escenarios. Contienen montos y no se publican. Su contenido se describe en el Anexo B.
- Las salidas de las celdas de los notebooks, que se guardaron limpias.

## Parámetros confidenciales

El porcentaje del acuerdo comercial no está escrito en el código. Antes de ejecutar, defínelo como fracción (por ejemplo, `0.10` equivale a 10%):

```bash
export APG_FEE_AO_PEYA=0.10
export APG_FEE_AO_MELI=0.10
```

En Windows (PowerShell): `$env:APG_FEE_AO_PEYA="0.10"`. Si falta la variable, el notebook se detiene con un mensaje explicativo. Los valores de ejemplo no corresponden a los del proyecto, por lo que los resultados no reproducen exactamente los del informe.

## Hiperparámetros principales de LightGBM

Ambos canales usan la misma configuración base (`LGBMRegressor`):

| Parámetro | Valor base | Búsqueda |
|---|---|---|
| `objective` | `tweedie` | — |
| `tweedie_variance_power` | 1,4 | PEYA: {1,3; 1,5} · MELI: {1,4; 1,5} |
| `learning_rate` | 0,03 | — |
| `num_leaves` | 15 | {7; 15} |
| `max_depth` | 6 | — |
| `min_child_samples` | 40 | PEYA: {40; 80} · MELI: {40; 60; 80} |
| `n_estimators` | — | PEYA: {300; 600} · MELI: {300; 500} |
| `subsample` / `colsample_bytree` | 0,8 / 0,7 | — |
| `reg_lambda` / `reg_alpha` | 1,0 / 1,0 | — |
| `random_state` | 42 | — |

La combinación final se elige por WAPE ex-ante en cortes temporales (solo información anterior al período que se predice). Se imponen **restricciones monótonas**: más descuento, más días de aporte o más días de evento nunca reducen la predicción (sección 5.2), lo que evita que el optimizador aproveche relaciones sin sentido económico.

## Cómo ejecutar

1. Instalar las dependencias: `pip install -r requirements.txt`.
2. Copiar los archivos de entrada a `data/peya/` y `data/meli/`, y definir las variables de entorno.
3. Para MELI, generar primero `base_modelo_meli_final.csv` con `scripts/promos_limpieza_v3.py`.
4. Abrir cada notebook y ejecutar las celdas **de arriba hacia abajo**, porque cada una depende de las anteriores. PEYA y MELI son independientes entre sí.

El notebook de PEYA se ejecutó con Python 3.14.

## Principales resultados (según el informe)

Las cifras económicas se expresan como razones por confidencialidad y son estimaciones según el modelo, salvo las marcadas como datos observados.

| Indicador | PedidosYa | Mercado Libre |
|---|---|---|
| WAPE ex-ante del modelo frente a referencias simples | 27,4% frente a 33,3%–34,6% | 63% frente a 69,7%–73,8% |
| Ganancia por peso invertido del plan ejecutado (backtest) | −0,41 | 0,00 |
| Ganancia por peso invertido del plan óptimo (backtest) | +0,35, con 53% menos inversión | +0,41, con el 70% del aporte pagado |
| Períodos en que el óptimo supera al ejecutado | 4 de 4 meses | 12 de 12 semanas |
| Ganancia por peso invertido con datos observados | −0,40 | −0,64 |

Como el optimizador elige donde el modelo predice mejor respuesta, la ventaja estimada puede estar sobreestimada (Smith y Winkler, 2006). Por eso lo más robusto es la dirección del resultado y el orden de prioridad de los productos; el monto debe confirmarse con un piloto (informe, secciones 6.7 y 6.8).

## Referencias citadas en este README

- Bijmolt, T. H. A., van Heerde, H. J., & Pieters, R. G. M. (2005). New empirical generalizations on the determinants of price elasticity. *Journal of Marketing Research, 42*(2), 141–156.
- Smith, J. E., & Winkler, R. L. (2006). The optimizer's curse: Skepticism and postdecision surprise in decision analysis. *Management Science, 52*(3), 311–322.

## Uso y difusión

Código anonimizado con fines académicos. La difusión de este trabajo requiere autorización de Unilever Chile.
