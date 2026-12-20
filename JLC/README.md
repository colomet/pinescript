# JLC

Scripts que aplican reglas de José Luis Cava. Cada uno cita en su cabecera el capítulo y la página de donde sale la regla.

Las normas de nombres, versiones y licencia están en el [README principal](../README.md).

## Scripts por familia

La familia dice para qué sirve el script (primera cifra del número); el tipo de cálculo, cómo está calculado. Los scripts van por familia y, dentro de ella, por número.

Si una familia aún no tiene ningún script, aparece con una fila «n/a»: la familia existe en la nomenclatura, pero todavía no está creada.

### 1x · Sentimiento

¿Qué creen los participantes?

| Script | Versión | Tipo de cálculo | Qué hace | Guías |
|---|---|---|---|---|
| [JLC11_Sentimiento_VIX](JLC11_Sentimiento_VIX/) | 0.4.0.0 | — | VIX frente a su media de 10 sesiones, con bandas del −5 %, +5 % y +12 %. | [uso](JLC11_Sentimiento_VIX/JLC11_Sentimiento_VIX_user-guide.md) · [técnica](JLC11_Sentimiento_VIX/JLC11_Sentimiento_VIX_technical-guide.md) |
| [JLC12_Sentimiento_PutCall](JLC12_Sentimiento_PutCall/) | 0.5.0.0 | Volatilidad | Ratio put/call del CBOE con bandas de Bollinger (media de 20 sesiones, desviación 2) para señalar extremos de miedo. | [uso](JLC12_Sentimiento_PutCall/JLC12_Sentimiento_PutCall_user-guide.md) · [técnica](JLC12_Sentimiento_PutCall/JLC12_Sentimiento_PutCall_technical-guide.md) |

### 2x · Amplitud

¿Qué hacen los valores?

| Script | Versión | Tipo de cálculo | Qué hace | Guías |
|---|---|---|---|---|
| n/a | n/a | n/a | n/a: familia sin ningún script todavía. | n/a |

### 3x · Comparativa

¿Qué activo o sector es el fuerte?

| Script | Versión | Tipo de cálculo | Qué hace | Guías |
|---|---|---|---|---|
| [JLC31_Comparativa_MurphySMAMACD](JLC31_Comparativa_MurphySMAMACD/) | 0.4.0.0 | Tendencia + Oscilador | Medias de 10 y 40 semanas y MACD semanal sobre el ratio de dos valores. | [uso](JLC31_Comparativa_MurphySMAMACD/JLC31_Comparativa_MurphySMAMACD_user-guide.md) · [técnica](JLC31_Comparativa_MurphySMAMACD/JLC31_Comparativa_MurphySMAMACD_technical-guide.md) |
| [JLC32_Comparativa_OBVLiderazgo](JLC32_Comparativa_OBVLiderazgo/) | 0.5.0.0 | — | OBV (volumen acumulado) de un valor, para ver si el volumen confirma al precio. | [uso](JLC32_Comparativa_OBVLiderazgo/JLC32_Comparativa_OBVLiderazgo_user-guide.md) · [técnica](JLC32_Comparativa_OBVLiderazgo/JLC32_Comparativa_OBVLiderazgo_technical-guide.md) |

### 4x · Rector

¿Hay tendencia y hacia dónde?

| Script | Versión | Tipo de cálculo | Qué hace | Guías |
|---|---|---|---|---|
| [JLC41_Rector_Semaforo](JLC41_Rector_Semaforo/) | 0.3.0.0 | Tendencia + Oscilador | Semáforo de tendencia con el MACD mensual, el MACD semanal y el estocástico semanal. | [uso](JLC41_Rector_Semaforo/JLC41_Rector_Semaforo_user-guide.md) · [técnica](JLC41_Rector_Semaforo/JLC41_Rector_Semaforo_technical-guide.md) |
| [JLC42_Rector_Tablero](JLC42_Rector_Tablero/) | 0.3.0.0 | Tendencia + Oscilador | Tablero con los indicadores del método en los tres marcos (mensual, semanal y diario), sin dibujar nada sobre el precio. | [uso](JLC42_Rector_Tablero/JLC42_Rector_Tablero_user-guide.md) · [técnica](JLC42_Rector_Tablero/JLC42_Rector_Tablero_technical-guide.md) |

### 5x · Régimen

¿Qué tipo de sistema aplica hoy?

| Script | Versión | Tipo de cálculo | Qué hace | Guías |
|---|---|---|---|---|
| [JLC51_Regimen_ADXDI](JLC51_Regimen_ADXDI/) | 0.4.0.0 | Oscilador + Tendencia | ADX y DI de 14 períodos: fuerza de la tendencia (no su dirección), con los niveles 40, 30 y 20. | [uso](JLC51_Regimen_ADXDI/JLC51_Regimen_ADXDI_user-guide.md) · [técnica](JLC51_Regimen_ADXDI/JLC51_Regimen_ADXDI_technical-guide.md) |

### 6x · Diagnóstico

¿Cuándo entro?

| Script | Versión | Tipo de cálculo | Qué hace | Guías |
|---|---|---|---|---|
| [JLC61_Diagnostico_PrecioEMA20](JLC61_Diagnostico_PrecioEMA20/) | 0.4.0.0 | Tendencia | Media exponencial de 20 y máximos y mínimos aislados sobre el gráfico de precio. | [uso](JLC61_Diagnostico_PrecioEMA20/JLC61_Diagnostico_PrecioEMA20_user-guide.md) · [técnica](JLC61_Diagnostico_PrecioEMA20/JLC61_Diagnostico_PrecioEMA20_technical-guide.md) |
| [JLC62_Diagnostico_Estocastico](JLC62_Diagnostico_Estocastico/) | 0.3.0.0 | Oscilador | Estocástico de 14 períodos, con las líneas %K y %D y los niveles 80, 60, 40 y 20. | [uso](JLC62_Diagnostico_Estocastico/JLC62_Diagnostico_Estocastico_user-guide.md) · [técnica](JLC62_Diagnostico_Estocastico/JLC62_Diagnostico_Estocastico_technical-guide.md) |
| [JLC63_Diagnostico_CCI](JLC63_Diagnostico_CCI/) | 0.4.0.0 | Oscilador | CCI de 14 períodos, con umbral de ±50 para entrar y 0 para cancelar. | [uso](JLC63_Diagnostico_CCI/JLC63_Diagnostico_CCI_user-guide.md) · [técnica](JLC63_Diagnostico_CCI/JLC63_Diagnostico_CCI_technical-guide.md) |

### 7x · Gestión

¿Cuándo salgo?

| Script | Versión | Tipo de cálculo | Qué hace | Guías |
|---|---|---|---|---|
| [JLC71_Gestion_Stops](JLC71_Gestion_Stops/) | 0.4.0.0 | Tendencia + Volatilidad | Tres reglas de salida: stop bajo el soporte, stop bajo la media de 20 y cierre por invalidación del MACD. | [uso](JLC71_Gestion_Stops/JLC71_Gestion_Stops_user-guide.md) · [técnica](JLC71_Gestion_Stops/JLC71_Gestion_Stops_technical-guide.md) |

### 8x · Pack

Varios de los anteriores reunidos en un solo indicador.

| Script | Versión | Tipo de cálculo | Qué hace | Guías |
|---|---|---|---|---|
| [JLC81_Pack_Precio](JLC81_Pack_Precio/) | 0.4.0.0 | Tendencia | Medias, medias desplazadas y pivotes sobre el precio, en un solo indicador. | [uso](JLC81_Pack_Precio/JLC81_Pack_Precio_user-guide.md) · [técnica](JLC81_Pack_Precio/JLC81_Pack_Precio_technical-guide.md) |
| [JLC82_Pack_Momento](JLC82_Pack_Momento/) | 0.4.0.0 | Oscilador + Tendencia | Estocástico, ADX/DI y CCI en un solo panel. | [uso](JLC82_Pack_Momento/JLC82_Pack_Momento_user-guide.md) · [técnica](JLC82_Pack_Momento/JLC82_Pack_Momento_technical-guide.md) |

### 9x · Backtest

¿Habría funcionado?

| Script | Versión | Tipo de cálculo | Qué hace | Guías |
|---|---|---|---|---|
| [JLC91_Backtest_Sistemas](JLC91_Backtest_Sistemas/) | 0.4.0.0 | Tendencia + Oscilador | Backtest (strategy) de dos sistemas del libro: EMA 55 con MACD diario y retroceso a la EMA 20 con ADX. | [uso](JLC91_Backtest_Sistemas/JLC91_Backtest_Sistemas_user-guide.md) · [técnica](JLC91_Backtest_Sistemas/JLC91_Backtest_Sistemas_technical-guide.md) |

La versión vigente de cada script está en la cabecera del código y su historial, en el [CHANGELOG](../CHANGELOG.md).

## Qué es el tipo de cálculo

Dice cómo está calculado el script, no para qué sirve: eso lo dice la familia. Valores: Tendencia (media o regresión del precio), Oscilador (valor acotado o centrado en un nivel, leído por niveles o cruces), Volatilidad (desviación típica, rango o ATR) y «—» si no encaja en ninguno. Con dos valores, el primero es el predominante.

## Estado de pruebas

Los 14 scripts se han probado en TradingView y funcionan sin errores de código. Falta verificar su funcionamiento (que las señales sean las que dice la regla); hasta entonces están en fase de pruebas.

## Qué es de la regla y qué no

Lo que no viene de la regla del libro lleva una marca en el código. La lista de marcas está en el [README principal](../README.md), en la sección «Marcas que aparecen en el código».

## Qué falta

- Guías: las de uso y las técnicas están escritas para los 14 scripts; cada una indica en su cabecera la versión del script para la que se escribió.
- Verificación funcional de las señales, pendiente.
