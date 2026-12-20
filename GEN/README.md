# GEN

Scripts que no aplican una regla de José Luis Cava: los propios y las adaptaciones de scripts de otros autores. Los de otro autor llevan siempre su crédito.

Las normas de nombres, versiones y licencia están en el [README principal](../README.md).

## Scripts por familia

La familia dice para qué sirve el script (primera cifra del número); el tipo de cálculo, cómo está calculado. Los scripts van por familia y, dentro de ella, por número.

Si una familia aún no tiene ningún script, aparece con una fila «n/a»: la familia existe en la nomenclatura, pero todavía no está creada.

### 1x · Sentimiento

¿Qué creen los participantes?

| Script | Tipo de cálculo | Qué hace | Crédito y licencia | Guías |
|---|---|---|---|---|
| n/a | n/a | n/a: familia sin ningún script todavía. | n/a | n/a |

### 2x · Amplitud

¿Qué hacen los valores?

| Script | Tipo de cálculo | Qué hace | Crédito y licencia | Guías |
|---|---|---|---|---|
| [GEN21_Amplitud_SPXAmplitud](GEN21_Amplitud_SPXAmplitud/) | Oscilador | Amplitud del S&P 500: el % de valores sobre su media de 50 sesiones (S5FI) y de 200 (S5TH). Marca una divergencia cuando el índice hace máximos o mínimos y la amplitud no lo acompaña. | Código propio (colomet) · MPL 2.0. No reutiliza código ajeno. | [uso](GEN21_Amplitud_SPXAmplitud/GEN21_Amplitud_SPXAmplitud_user-guide.md) · [técnica](GEN21_Amplitud_SPXAmplitud/GEN21_Amplitud_SPXAmplitud_technical-guide.md) |

### 3x · Comparativa

¿Qué activo o sector es el fuerte?

| Script | Tipo de cálculo | Qué hace | Crédito y licencia | Guías |
|---|---|---|---|---|
| n/a | n/a | n/a: familia sin ningún script todavía. | n/a | n/a |

### 4x · Rector

¿Hay tendencia y hacia dónde?

| Script | Tipo de cálculo | Qué hace | Crédito y licencia | Guías |
|---|---|---|---|---|
| [GEN41_Rector_CanalRegresionLargoPlazo_ADL](GEN41_Rector_CanalRegresionLargoPlazo_ADL/) | Tendencia + Volatilidad | Canal de regresión lineal de largo plazo, con bandas de dispersión del 90, 95 y 99 %. | okhanLAB · MPL 2.0 · parte del Linear Regression Channel de TradingView. Añade las bandas de dispersión, el inicio fijo, automático o por fecha, una tabla en el gráfico y alertas. | [uso](GEN41_Rector_CanalRegresionLargoPlazo_ADL/GEN41_Rector_CanalRegresionLargoPlazo_ADL_user-guide.md) · [técnica](GEN41_Rector_CanalRegresionLargoPlazo_ADL/GEN41_Rector_CanalRegresionLargoPlazo_ADL_technical-guide.md) |
| [GEN42_Rector_MediasControl_DTR](GEN42_Rector_MediasControl_DTR/) | Tendencia | Tres medias simples del precio (rápida, media y lenta; por defecto 6, 70 y 200) sobre las velas, o fijas en semanal con la opción «Semanal fijo». No emite señales ni alertas. | Código propio (colomet) · MPL 2.0. La agrupación y los periodos por defecto son de David Trullás, citados por cortesía. | [uso](GEN42_Rector_MediasControl_DTR/GEN42_Rector_MediasControl_DTR_user-guide.md) · [técnica](GEN42_Rector_MediasControl_DTR/GEN42_Rector_MediasControl_DTR_technical-guide.md) |
| [GEN43_Rector_EMA50](GEN43_Rector_EMA50/) | Tendencia | Media exponencial (EMA) del precio, de 50 velas por defecto, con un bloque opcional de suavizado. No genera señales ni alertas. | Base: indicador integrado de TradingView «Moving Average Exponential», sin cambios de cálculo. El periodo 50 por defecto es de Alex Ruiz. Licencia: MPL 2.0, según la cabecera del código. | [uso](GEN43_Rector_EMA50/GEN43_Rector_EMA50_user-guide.md) · [técnica](GEN43_Rector_EMA50/GEN43_Rector_EMA50_technical-guide.md) |
| [GEN45_Rector_MACD_DTR](GEN45_Rector_MACD_DTR/) | Tendencia + Oscilador | MACD del cierre en un panel propio, con línea, señal, histograma de cuatro colores y línea cero, a su escala real. Periodos, fuente y tipo de media (EMA o SMA) ajustables (12-26-9 por defecto). Opcionales y apagados por defecto: marcas de cruce MACD/señal y de cruce del cero, avisos de divergencia y seis alertas. Los cruces no son órdenes. | Código propio (colomet) · MPL 2.0. De David Trullás, script «RSI y MACD Completo» (sin licencia declarada), solo vienen los parámetros (MACD 12-26-9) y los colores por defecto. Cruces, cero y divergencias, de Cava (*El arte de especular*, cap. IV). Valores reales (sin factor de zoom) y cuatro decimales. | [uso](GEN45_Rector_MACD_DTR/GEN45_Rector_MACD_DTR_user-guide.md) · [técnica](GEN45_Rector_MACD_DTR/GEN45_Rector_MACD_DTR_technical-guide.md) |
| [GEN46_Rector_MediaPonderada14_PGI](GEN46_Rector_MediaPonderada14_PGI/) | Tendencia | Media móvil ponderada (WMA) del precio, de 14 velas por defecto, sobre el gráfico. No genera señales ni alertas. No se publica en TradingView. | Código propio (colomet) · MPL 2.0. Pablo Gil (canal Pablo Gil Trader) usa esta media de 14 en intradía; el periodo viene de él, sin contrastar con su vídeo. | [uso](GEN46_Rector_MediaPonderada14_PGI/GEN46_Rector_MediaPonderada14_PGI_user-guide.md) · [técnica](GEN46_Rector_MediaPonderada14_PGI/GEN46_Rector_MediaPonderada14_PGI_technical-guide.md) |
| [GEN47_Rector_SMA50_PGI](GEN47_Rector_SMA50_PGI/) | Tendencia | Media simple (SMA) del precio, de 50 velas por defecto, sobre el gráfico. No genera señales ni alertas. No se publica en TradingView. | Código propio (colomet) · MPL 2.0. El periodo 50 es de Pablo Gil (canal Pablo Gil Trader), sin contrastar con su vídeo. | [uso](GEN47_Rector_SMA50_PGI/GEN47_Rector_SMA50_PGI_user-guide.md) · [técnica](GEN47_Rector_SMA50_PGI/GEN47_Rector_SMA50_PGI_technical-guide.md) |
| [GEN48_Rector_DistanciaMedia50Semanas_PGI](GEN48_Rector_DistanciaMedia50Semanas_PGI/) | Oscilador | Distancia del precio a su media simple de 50 semanas, en un panel propio con línea cero. Unidad (porcentaje o precio) y semana (en curso o cerrada) ajustables. No se publica en TradingView. | Código propio (colomet) · MPL 2.0. La idea y el periodo son de Pablo Gil (canal Pablo Gil Trader), sin contrastar con su vídeo. Unidad y signo, propuesta propia. | [uso](GEN48_Rector_DistanciaMedia50Semanas_PGI/GEN48_Rector_DistanciaMedia50Semanas_PGI_user-guide.md) · [técnica](GEN48_Rector_DistanciaMedia50Semanas_PGI/GEN48_Rector_DistanciaMedia50Semanas_PGI_technical-guide.md) |

### 5x · Régimen

¿Qué tipo de sistema aplica hoy?

| Script | Tipo de cálculo | Qué hace | Crédito y licencia | Guías |
|---|---|---|---|---|
| n/a | n/a | n/a: familia sin ningún script todavía. | n/a | n/a |

### 6x · Diagnóstico

¿Cuándo entro?

| Script | Tipo de cálculo | Qué hace | Crédito y licencia | Guías |
|---|---|---|---|---|
| [GEN63_Diagnostico_BandasBollinger](GEN63_Diagnostico_BandasBollinger/) | Volatilidad | Bandas de Bollinger sobre el precio (por defecto, media simple de 20 velas y 2 desviaciones), con marcas cuando el cierre sale de la banda y cuando vuelve a entrar. Pensado para mercados laterales; no es una orden de compra ni de venta. | Código propio (colomet) · MPL 2.0. Bandas de John Bollinger; cálculo con funciones de TradingView. El uso en mercado lateral es de José Luis Cava (El arte de especular, p. 220); el periodo, las desviaciones y el tipo de media por defecto son una propuesta propia. | [uso](GEN63_Diagnostico_BandasBollinger/GEN63_Diagnostico_BandasBollinger_user-guide.md) · [técnica](GEN63_Diagnostico_BandasBollinger/GEN63_Diagnostico_BandasBollinger_technical-guide.md) |
| [GEN64_Diagnostico_RSI_DTR](GEN64_Diagnostico_RSI_DTR/) | Oscilador | RSI de 14 del cierre en un panel propio, de 0 a 100, con nivel clave (40) y, opcionales y apagados por defecto, sobrecompra y sobreventa (70 y 30), media de suavizado (con bandas de Bollinger si se elige) y avisos de divergencia con alertas. No emite señales de compra ni de venta. | Código propio (colomet) · MPL 2.0. De David Trullás, script «RSI y MACD Completo» (sin licencia declarada), solo vienen los parámetros (RSI 14 y nivel clave 40). Suavizado, bandas y divergencias siguen la idea del RSI integrado de TradingView, con código propio. Colores ajustables. | [uso](GEN64_Diagnostico_RSI_DTR/GEN64_Diagnostico_RSI_DTR_user-guide.md) · [técnica](GEN64_Diagnostico_RSI_DTR/GEN64_Diagnostico_RSI_DTR_technical-guide.md) |

### 7x · Gestión

¿Cuándo salgo?

| Script | Tipo de cálculo | Qué hace | Crédito y licencia | Guías |
|---|---|---|---|---|
| [GEN71_Gestion_SMMA150_GOA](GEN71_Gestion_SMMA150_GOA/) | Tendencia | Media suavizada (SMMA, la de Wilder) del precio, de 150 velas por defecto: referencia de la tendencia de fondo y línea de salida de posiciones largas. Solo dibuja la línea. | Código propio (colomet) · MPL 2.0. El criterio de salida viene de un vídeo de Goat Academy (Felix). | [uso](GEN71_Gestion_SMMA150_GOA/GEN71_Gestion_SMMA150_GOA_user-guide.md) · [técnica](GEN71_Gestion_SMMA150_GOA/GEN71_Gestion_SMMA150_GOA_technical-guide.md) |
| [GEN72_Gestion_SeguimientoSMA_GOA](GEN72_Gestion_SeguimientoSMA_GOA/) | Tendencia | Tres medias simples del cierre sobre velas semanales (20, 50 y 150), dibujadas sobre el precio, como tramos de seguimiento de una posición. | Código propio (colomet) · MPL 2.0. Los periodos y su uso son de Felix (Goat Academy). | [uso](GEN72_Gestion_SeguimientoSMA_GOA/GEN72_Gestion_SeguimientoSMA_GOA_user-guide.md) · [técnica](GEN72_Gestion_SeguimientoSMA_GOA/GEN72_Gestion_SeguimientoSMA_GOA_technical-guide.md) |
| [GEN73_Gestion_ATR](GEN73_Gestion_ATR/) | Volatilidad | Rango medio verdadero (ATR) en precio y en porcentaje del cierre, con RMA, SMA, EMA o WMA (por defecto RMA de 14 velas) y línea opcional de k veces el ATR. Para dimensionar márgenes y stops según la volatilidad; no da señales ni alertas. | Código de autor desconocido adaptado al formato del repo · MPL 2.0. El rango verdadero es de J. Welles Wilder, tal como lo explica José Luis Cava (*El arte de especular*, pp. 202-203); el promedio y el porcentaje no son de Cava. | [uso](GEN75_Gestion_ATR/GEN75_Gestion_ATR_user-guide.md) · [técnica](GEN75_Gestion_ATR/GEN75_Gestion_ATR_technical-guide.md) |
| [GEN76_Gestion_SupertrendChandelier](GEN76_Gestion_SupertrendChandelier/) | Volatilidad, Tendencia | Solo largos: detecta correcciones dentro de una subida con el Supertrend y la salida Chandelier, avisa cuándo empiezan, terminan o se rompe la tendencia, y dibuja el ATR en porcentaje en un panel aparte. | Código propio (colomet) · MPL 2.0. Cava no trata el Supertrend ni el Chandelier: ninguna cifra es suya. | [uso](GEN76_Gestion_SupertrendChandelier/GEN76_Gestion_SupertrendChandelier_user-guide.md) · [técnica](GEN76_Gestion_SupertrendChandelier/GEN76_Gestion_SupertrendChandelier_technical-guide.md) |

### 8x · Pack

Varios de los anteriores reunidos en un solo indicador.

| Script | Tipo de cálculo | Qué hace | Crédito y licencia | Guías |
|---|---|---|---|---|
| [GEN82_Pack_EstocasticoRSI_PGI](GEN82_Pack_EstocasticoRSI_PGI/) | Oscilador | Estocástico (con %K suavizado y %D) y RSI en un solo panel. | Pablo Gil, script «Estocástico + RSI Unificados»: de él solo vienen los parámetros (estocástico 18-9-5 y RSI 14). El código es propio (colomet) · MPL 2.0. | [uso](GEN82_Pack_EstocasticoRSI_PGI/GEN82_Pack_EstocasticoRSI_PGI_user-guide.md) · [técnica](GEN82_Pack_EstocasticoRSI_PGI/GEN82_Pack_EstocasticoRSI_PGI_technical-guide.md) |

### 9x · Backtest

¿Habría funcionado?

| Script | Tipo de cálculo | Qué hace | Crédito y licencia | Guías |
|---|---|---|---|---|
| n/a | n/a | n/a: familia sin ningún script todavía. | n/a | n/a |

La versión vigente de cada script está en la cabecera del código y su historial, en el [CHANGELOG](../CHANGELOG.md).

## Qué es el tipo de cálculo

Dice cómo está calculado el script, no para qué sirve: eso lo dice la familia. Valores: Tendencia (media o regresión del precio), Oscilador (valor acotado o centrado en un nivel, leído por niveles o cruces), Volatilidad (desviación típica, rango o ATR) y «—» si no encaja en ninguno. Con dos valores, el primero es el predominante.

## Qué dice la columna «Crédito y licencia»

Si el script es propio, indica el autor y la licencia del código. Si parte de código de otro autor, indica quién es, con qué licencia lo publicó y qué se ha mejorado. La cabecera del código dice lo mismo.

## Qué falta

- Guías: cada guía dice para qué versión del script está escrita; si no coincide con la del código, manda la del código.
