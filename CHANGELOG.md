= Control de Cambios =
Todos los cambios NOTABLES de los scripts publicados quedan documentados en este archivo.

Cada versión de un script es una sección con el código del script, su versión (`W.X.Y.Z`) y la fecha en formato ISO 8601 (`YYYY-MM-DD`). La más nueva va arriba. Qué significa cada cifra: [README](README.md#versiones).

Formato: Explicit Changelog.

## Cómo se escribe

```text
== PRENN W.X.Y.Z - YYYY-MM-DD ==

 * KEYWORD
 * Verbo + cambio, en una línea

= Archivos revisados =
-----------------------
archivo.pine
user-guide.md
```

| Palabra clave | Cuándo se usa |
|---|---|
| `ADDITIONS` | Algo nuevo con entidad propia: una señal, un ajuste, una alerta, un apartado de guía |
| `ENHANCEMENTS` | Más sobre algo que ya existía |
| `CORRECTIONS` | Un error corregido |
| `UPDATE` | Un dato, una cifra o una referencia actualizados |
| `REMOVED` | Algo eliminado; se marca `BREAKING CHANGE` si quien usaba el script lo va a notar |
| `DEPRECATED` | Se mantiene por ahora, pero se eliminará |
| `RESTRUCTURED` | Reorganizado sin cambiar lo que hace |

Cada cambio va en una línea y bajo una sola palabra clave.

== PENDIENTE ==

 * Sin cambios pendientes de publicar.

== GEN43 0.3.1.0 - 2026-12-21 ==

 * ENHANCEMENTS
 * El grosor por defecto de la Media 1 y de la Media 2 pasa de 2 a 1 (petición de Antonio tras probar el script)

 * UPDATE
 * Cálculo y ajustes no cambian; solo el dibujo

= Archivos revisados =
-----------------------
GEN43_Rector_MediasBasicas_ADL.pine
GEN43_Rector_MediasBasicas_ADL_user-guide.md
GEN43_Rector_MediasBasicas_ADL_technical-guide.md

== GEN43 0.3.0.0 - 2026-12-21 ==

 * NEW FEATURES
 * Fusiona GEN43 (EMA 50 con suavizado) y GEN47 (SMA 50) en un solo indicador de dos medias: Media 1 (SMA 50) y Media 2 (EMA 50), las dos visibles por defecto, cada una con su casilla «Mostrar», tipo, periodo, fuente, desplazamiento, color y grosor
 * Tipos disponibles: SMA, EMA, WMA, SMMA (RMA), VWMA y HMA
 * El suavizado y las bandas de Bollinger se conservan y actúan sobre la Media 2

 * UPDATE
 * La carpeta pasa a `GEN43_Rector_MediasBasicas_ADL`; GEN47 desaparece del repositorio (sustituido por esta fusión)
 * Colores: Media 1 azul `#2962FF`, Media 2 morado `#7B1FA2`, suavizado naranja discontinuo `#EF6C00`

= Archivos revisados =
-----------------------
GEN43_Rector_MediasBasicas_ADL.pine
GEN43_Rector_MediasBasicas_ADL_user-guide.md
GEN43_Rector_MediasBasicas_ADL_technical-guide.md

== GEN73 0.3.0.0 - 2026-12-21 ==

 * ADDITIONS
 * Añadir hasta tres líneas de k veces el ATR, con el ajuste «Líneas de múltiplo (1 a 3)» y k1 = 1,5, k2 = 2 y k3 = 3 por defecto
 * Desactivar por defecto el panel informativo y ocultar los valores de los ajustes junto al título del gráfico
 * Mostrar junto al título solo la longitud y los k de las líneas activas
 * Ampliar el panel informativo a 9 filas (una pareja por línea activa)
 * Cálculo del ATR, señales y alertas no cambian; con una sola línea se ve igual que la 0.2.4.0

= Archivos revisados =
-----------------------
GEN73_Gestion_ATR.pine
GEN73_Gestion_ATR_user-guide.md
GEN73_Gestion_ATR_technical-guide.md

== JLC42 0.3.2.0 - 2026-12-20 ==

 * UPDATE
 * «Tamaño de texto» queda en Pequeño por defecto (estándar de tablas)
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
JLC42_Rector_Tablero.pine
JLC42_Rector_Tablero_user-guide.md
JLC42_Rector_Tablero_technical-guide.md

== JLC41 0.3.2.0 - 2026-12-20 ==

 * UPDATE
 * Texto de la tabla en Pequeño (estándar de tablas; Diminuto era demasiado pequeño)
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
JLC41_Rector_Semaforo.pine
JLC41_Rector_Semaforo_user-guide.md
JLC41_Rector_Semaforo_technical-guide.md

== GEN41 1.14.2.0 - 2026-12-20 ==

 * UPDATE
 * Texto de la tabla en Pequeño (estándar de tablas; Diminuto era demasiado pequeño)
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
GEN41_Rector_CanalRegresionLargoPlazo_ADL.pine
GEN41_Rector_CanalRegresionLargoPlazo_ADL_user-guide.md
GEN41_Rector_CanalRegresionLargoPlazo_ADL_technical-guide.md

== GEN64 0.3.3.0 - 2026-12-20 ==

 * UPDATE
 * Texto de la tabla en Pequeño (estándar de tablas; Diminuto era demasiado pequeño)
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
GEN64_Diagnostico_RSI_DTR.pine
GEN64_Diagnostico_RSI_DTR_user-guide.md
GEN64_Diagnostico_RSI_DTR_technical-guide.md

== GEN73 0.2.4.0 - 2026-12-20 ==

 * UPDATE
 * Texto de la tabla en Pequeño (estándar de tablas; Diminuto era demasiado pequeño)
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
GEN73_Gestion_ATR.pine
GEN73_Gestion_ATR_user-guide.md
GEN73_Gestion_ATR_technical-guide.md

== GEN76 0.2.4.0 - 2026-12-20 ==

 * UPDATE
 * Texto de la tabla en Pequeño (estándar de tablas; Diminuto era demasiado pequeño)
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
GEN76_Gestion_SupertrendChandelier.pine
GEN76_Gestion_SupertrendChandelier_user-guide.md
GEN76_Gestion_SupertrendChandelier_technical-guide.md

== JLC42 0.3.1.0 - 2026-12-20 ==

 * UPDATE
 * «Tamaño de texto» pasa de Pequeño a Diminuto por defecto (estándar de tablas)
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
JLC42_Rector_Tablero.pine
JLC42_Rector_Tablero_user-guide.md
JLC42_Rector_Tablero_technical-guide.md

== JLC41 0.3.1.0 - 2026-12-20 ==

 * UPDATE
 * El texto de la tabla pasa de Pequeño a Diminuto (estándar de tablas)
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
JLC41_Rector_Semaforo.pine
JLC41_Rector_Semaforo_user-guide.md
JLC41_Rector_Semaforo_technical-guide.md

== GEN41 1.14.1.0 - 2026-12-20 ==

 * UPDATE
 * El texto de la tabla pasa de Pequeño a Diminuto (estándar de tablas)
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
GEN41_Rector_CanalRegresionLargoPlazo_ADL.pine
GEN41_Rector_CanalRegresionLargoPlazo_ADL_user-guide.md
GEN41_Rector_CanalRegresionLargoPlazo_ADL_technical-guide.md

== GEN64 0.3.2.0 - 2026-12-20 ==

 * UPDATE
 * El texto de la tabla pasa de Pequeño a Diminuto (estándar de tablas)
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
GEN64_Diagnostico_RSI_DTR.pine
GEN64_Diagnostico_RSI_DTR_user-guide.md
GEN64_Diagnostico_RSI_DTR_technical-guide.md

== GEN73 0.2.3.0 - 2026-12-20 ==

 * UPDATE
 * Panel con letra Diminuto (ajuste «Tamaño de texto»: Diminuto, Pequeño, Normal)
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
GEN73_Gestion_ATR.pine
GEN73_Gestion_ATR_user-guide.md
GEN73_Gestion_ATR_technical-guide.md

== GEN76 0.2.3.0 - 2026-12-20 ==

 * UPDATE
 * Panel con letra Diminuto (ajuste «Tamaño de texto»: Diminuto, Pequeño, Normal)
 * Dos filas nuevas en el panel: ATR % ×1,5 y ATR % ×3
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
GEN76_Gestion_SupertrendChandelier.pine
GEN76_Gestion_SupertrendChandelier_user-guide.md
GEN76_Gestion_SupertrendChandelier_technical-guide.md

== GEN73 0.2.2.0 - 2026-12-20 ==

 * UPDATE
 * Cambia el valor por defecto de k de la línea de k veces el ATR de 2 a 1,5 (constante, tooltip y comentario del About)
 * Sin cambios en el cálculo, los colores ni el trazo; quien ya tenga guardado un valor de k lo conserva

= Archivos revisados =
-----------------------
GEN73_Gestion_ATR.pine
GEN73_Gestion_ATR_user-guide.md
GEN73_Gestion_ATR_technical-guide.md

== GEN73 0.2.1.0 - 2026-12-20 ==

 * UPDATE
 * Cambia el código del ATR de GEN75 a GEN73 (título «[GEN73 Management] ATR», nombre corto «GEN73 ATR», carpeta y archivos): el GEN73 anterior (Canal Fibo + ATR) no existe
 * Sin cambios en el cálculo, los ajustes, los colores ni el trazo

= Archivos revisados =
-----------------------
GEN73_Gestion_ATR.pine
GEN73_Gestion_ATR_user-guide.md
GEN73_Gestion_ATR_technical-guide.md

== GEN76 0.2.2.0 - 2026-12-20 ==

 * UPDATE
 * Panel de abajo: dos líneas discontinuas con el ATR % por los múltiplos del Supertrend (×1,5 y ×3, los mismos inputs), para ver en % la distancia de los niveles
 * Casilla para ocultar la de ×3
 * Cálculo y avisos no cambian; solo el dibujo

= Archivos revisados =
-----------------------
GEN76_Gestion_SupertrendChandelier.pine
GEN76_Gestion_SupertrendChandelier_user-guide.md
GEN76_Gestion_SupertrendChandelier_technical-guide.md

== GEN76 0.2.1.0 - 2026-12-20 ==

 * UPDATE
 * Cambia a GEN73 las menciones al ATR (antes GEN75) en comentarios, tooltip de «ATR · Longitud» y guías
 * Sin cambios en el cálculo, los avisos ni los colores

= Archivos revisados =
-----------------------
GEN76_Gestion_SupertrendChandelier.pine
GEN76_Gestion_SupertrendChandelier_user-guide.md
GEN76_Gestion_SupertrendChandelier_technical-guide.md

== GEN43 0.2.1.0 - 2026-12-20 ==

 * ENHANCEMENTS
 * Pasa la media sobre la EMA de amarillo a naranja `#EF6C00` y sus bandas de verde a naranja atenuado, como en GEN64 (norma: el amarillo está descartado y el verde se reserva a lectura direccional)
 * Usa el azul `#2962FF` en la EMA, sin nombre de color de Pine

 * UPDATE
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
GEN43_Rector_EMA50.pine
GEN43_Rector_EMA50_user-guide.md
GEN43_Rector_EMA50_technical-guide.md

== GEN63 0.2.1.0 - 2026-12-20 ==

 * ENHANCEMENTS
 * Usa el azul `#2962FF` en las bandas y el relleno, sin nombre de color de Pine

 * UPDATE
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
GEN63_Diagnostico_BandasBollinger.pine
GEN63_Diagnostico_BandasBollinger_user-guide.md
GEN63_Diagnostico_BandasBollinger_technical-guide.md

== GEN64 0.3.1.0 - 2026-12-20 ==

 * ENHANCEMENTS
 * Unifica el naranja de aviso de las zonas extremas en `#EF6C00` y escribe el verde del RSI en hex; el aspecto del RSI no cambia

 * UPDATE
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
GEN64_Diagnostico_RSI_DTR.pine
GEN64_Diagnostico_RSI_DTR_user-guide.md
GEN64_Diagnostico_RSI_DTR_technical-guide.md

== JLC31 0.5.1.0 - 2026-12-20 ==

 * ENHANCEMENTS
 * Usa el verde de la paleta (`#2E7D32`) en el fondo de la zona recomendada

 * UPDATE
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
JLC31_Comparativa_MurphySMAMACD.pine
JLC31_Comparativa_MurphySMAMACD_user-guide.md
JLC31_Comparativa_MurphySMAMACD_technical-guide.md

== JLC32 0.6.1.0 - 2026-12-20 ==

 * ENHANCEMENTS
 * Usa el rojo de la paleta (`#C62828`) en la etiqueta «sin volumen utilizable»

 * UPDATE
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
JLC32_Comparativa_OBVLiderazgo.pine
JLC32_Comparativa_OBVLiderazgo_user-guide.md
JLC32_Comparativa_OBVLiderazgo_technical-guide.md

== JLC11 0.5.1.0 - 2026-12-20 ==

 * ENHANCEMENTS
 * Escribe en hex las bandas del VIX (mismo aspecto que con `color.green` y `color.red`) y unifica el naranja del fondo de backwardation en `#EF6C00`

 * UPDATE
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
JLC11_Sentimiento_VIX.pine
JLC11_Sentimiento_VIX_user-guide.md
JLC11_Sentimiento_VIX_technical-guide.md

== JLC61 0.4.1.0 - 2026-12-20 ==

 * ENHANCEMENTS
 * Pasa la EMA 20 al azul `#1565C0`, el mismo que JLC81 y JLC91
 * Usa los hex de la paleta (`#C62828`, `#2E7D32`) en las líneas de último máximo y mínimo

 * UPDATE
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
JLC61_Diagnostico_PrecioEMA20.pine
JLC61_Diagnostico_PrecioEMA20_user-guide.md
JLC61_Diagnostico_PrecioEMA20_technical-guide.md

== JLC81 0.4.1.0 - 2026-12-20 ==

 * ENHANCEMENTS
 * Usa los hex de la paleta (`#C62828`, `#2E7D32`) en las líneas de último máximo y mínimo; sin nombres de color de Pine

 * UPDATE
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
JLC81_Pack_Precio.pine
JLC81_Pack_Precio_user-guide.md
JLC81_Pack_Precio_technical-guide.md

== JLC91 0.4.1.0 - 2026-12-20 ==

 * ENHANCEMENTS
 * Pasa la EMA 55 a verde azulado `#00838F` y la EMA 20 a azul `#1565C0`, los mismos colores que en JLC81
 * Usa los hex de la paleta en el stop y el semáforo

 * UPDATE
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
JLC91_Backtest_Sistemas.pine
JLC91_Backtest_Sistemas_user-guide.md
JLC91_Backtest_Sistemas_technical-guide.md

== JLC71 0.4.1.0 - 2026-12-20 ==

 * ENHANCEMENTS
 * Usa los hex de la paleta en los stops y en los fondos de invalidación; sin nombres de color de Pine

 * UPDATE
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
JLC71_Gestion_Stops.pine
JLC71_Gestion_Stops_user-guide.md
JLC71_Gestion_Stops_technical-guide.md

== GEN82 0.2.1.0 - 2026-12-20 ==

 * ENHANCEMENTS
 * Pasa %K al azul `#2962FF`, el mismo que usa el estocástico en JLC62 y JLC82
 * Dibuja los niveles 80 y 20 del estocástico en gris, como el resto del lote (norma de trazo: el verde y el rojo se reservan a lectura direccional)

 * UPDATE
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
GEN82_Pack_EstocasticoRSI_PGI.pine
GEN82_Pack_EstocasticoRSI_PGI_user-guide.md
GEN82_Pack_EstocasticoRSI_PGI_technical-guide.md

== JLC82 0.5.1.0 - 2026-12-20 ==

 * ENHANCEMENTS
 * Dibuja los niveles 80 y 20 discontinuos y 60 y 40 punteados, como JLC62 (norma de trazo)
 * Unifica el naranja de aviso del círculo de Elder en `#EF6C00`

 * UPDATE
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
JLC82_Pack_Momento.pine
JLC82_Pack_Momento_user-guide.md
JLC82_Pack_Momento_technical-guide.md

== JLC51 0.5.1.0 - 2026-12-20 ==

 * ENHANCEMENTS
 * Unifica el naranja de aviso del círculo de Elder en `#EF6C00`

 * UPDATE
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
JLC51_Regimen_ADXDI.pine
JLC51_Regimen_ADXDI_user-guide.md
JLC51_Regimen_ADXDI_technical-guide.md

== GEN48 0.1.1.0 - 2026-12-20 ==

 * ENHANCEMENTS
 * Unifica el naranja del aviso en `#EF6C00` (sin nombre de color de Pine)

 * UPDATE
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
GEN48_Rector_DistanciaMedia50Semanas_PGI.pine
GEN48_Rector_DistanciaMedia50Semanas_PGI_user-guide.md
GEN48_Rector_DistanciaMedia50Semanas_PGI_technical-guide.md

== GEN42 0.2.1.0 - 2026-12-20 ==

 * ENHANCEMENTS
 * Unifica el naranja del aviso de marco en `#EF6C00`; las tres SMAs no cambian

 * UPDATE
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
GEN42_Rector_MediasControl_DTR.pine
GEN42_Rector_MediasControl_DTR_user-guide.md
GEN42_Rector_MediasControl_DTR_technical-guide.md

== GEN75 0.2.0.0 - 2026-12-20 ==

 * ADDITIONS
 * Añade a GEN75 la línea de k veces el ATR (k = 2 por defecto, de 0,1 a 50), discontinua y del mismo color que su serie, con selector para verla además de las series o en su lugar, o no verla
 * Añade la unidad «Sigma del ATR» (ATR + k desviaciones típicas del ATR) y dos filas en el panel informativo
 * El múltiplo y la sigma no son de Cava; Cava da el doble del rango verdadero para validar un escape (p. 203)
 * Sin cambios en el cálculo del ATR ni en sus colores; con «No mostrar» el script se comporta como la 0.1.1.0

= Archivos revisados =
-----------------------
GEN75_Gestion_ATR.pine
GEN75_Gestion_ATR_user-guide.md
GEN75_Gestion_ATR_technical-guide.md

== GEN76 0.2.0.0 - 2026-12-20 ==

 * ADDITIONS
 * Añade GEN76 [GEN76 Management] Supertrend and Chandelier pullbacks: solo para largos, detecta correcciones dentro de una subida con el Supertrend y la salida Chandelier (ATR de 14 velas, dos múltiplos en cada uno, x1,5 que manda y x3 suave, y máximo de 22 velas), marca cuándo empieza y termina la corrección y cuándo se rompe el Supertrend, y dibuja en el panel de abajo el ATR en porcentaje del cierre
 * Añade fondo en corrección, círculo, triángulo y aspa de aviso y tres alertas con la vela cerrada

 * UPDATE
 * Ninguna cifra es de Cava: Cava no trata el Supertrend ni el Chandelier; los parámetros son de uso general

= Archivos revisados =
-----------------------
GEN76_Gestion_SupertrendChandelier.pine
GEN76_Gestion_SupertrendChandelier_user-guide.md
GEN76_Gestion_SupertrendChandelier_technical-guide.md

== DOCUMENTACION - 2026-12-20 ==

 * ADDITIONS
 * Añade LENGUAJE-VISUAL.md: qué significan los colores, las marcas (▲ ▼ ✕ ● ◆), los trazos, los grosores y los porcentajes de los indicadores, con las excepciones por script y una lista de comprobación para scripts nuevos
 * Enlaza LENGUAJE-VISUAL.md desde el README

= Archivos revisados =
-----------------------
LENGUAJE-VISUAL.md
README.md

== GEN21 0.1.4.0 - 2026-12-20 ==

 * ENHANCEMENTS
 * Muestra S5FI y S5TH con el signo % en la escala, la leyenda y la ventana de datos (format.percent)

 * UPDATE
 * El valor no cambia: format.percent solo añade el signo, no multiplica por 100; los niveles 30 / 50 / 70, el cálculo y las alertas siguen igual

= Archivos revisados =
-----------------------
GEN21_Amplitud_SPXAmplitud.pine
GEN21_Amplitud_SPXAmplitud_user-guide.md

== GEN75 0.1.1.0 - 2026-12-19 ==

 * ADDITIONS
 * Añade GEN75 [GEN75 Management] ATR: rango medio verdadero en precio y en porcentaje del cierre, con RMA, SMA, EMA o WMA, longitud 14 por defecto, panel informativo y sin alertas
 * El True Range es el de Cava (VIII.3, p. 202); el promedio y el porcentaje no son de Cava

= Archivos revisados =
-----------------------
GEN75_Gestion_ATR.pine
GEN75_Gestion_ATR_user-guide.md
GEN75_Gestion_ATR_technical-guide.md

== JLC31 0.5.0.0 - 2026-12-19 ==

 * ENHANCEMENTS
 * Pasa el MACD de verde a cian y la señal de roja a magenta discontinua (norma de trazo: la serie derivada va discontinua; verde y rojo, solo para lectura direccional)

 * UPDATE
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
JLC31_Comparativa_MurphySMAMACD.pine
JLC31_Comparativa_MurphySMAMACD_user-guide.md
JLC31_Comparativa_MurphySMAMACD_technical-guide.md

== GEN45 0.3.0.0 - 2026-12-19 ==

 * ENHANCEMENTS
 * Dibuja la línea de señal discontinua (norma de trazo: la serie derivada va discontinua); el color no cambia

 * UPDATE
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
GEN45_Rector_MACD_DTR.pine
GEN45_Rector_MACD_DTR_user-guide.md
GEN45_Rector_MACD_DTR_technical-guide.md

== GEN43 0.2.0.0 - 2026-12-19 ==

 * ENHANCEMENTS
 * Dibuja la media sobre la EMA discontinua (norma de trazo: la serie derivada va discontinua); el color no cambia

 * UPDATE
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
GEN43_Rector_EMA50.pine
GEN43_Rector_EMA50_user-guide.md
GEN43_Rector_EMA50_technical-guide.md

== JLC11 0.5.0.0 - 2026-12-19 ==

 * ENHANCEMENTS
 * Dibuja la SMA10 del VIX discontinua (norma de trazo: la serie derivada va discontinua); el color no cambia

 * UPDATE
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
JLC11_Sentimiento_VIX.pine
JLC11_Sentimiento_VIX_user-guide.md
JLC11_Sentimiento_VIX_technical-guide.md

== JLC12 0.6.0.0 - 2026-12-19 ==

 * ENHANCEMENTS
 * Pasa la línea del Put/Call y su suavizado de verde a azul: el verde de la línea se confundía con el de las señales de compra
 * Dibuja el suavizado discontinuo (norma de trazo: la serie derivada va discontinua)

 * UPDATE
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
JLC12_Sentimiento_PutCall.pine
JLC12_Sentimiento_PutCall_user-guide.md
JLC12_Sentimiento_PutCall_technical-guide.md

== JLC32 0.6.0.0 - 2026-12-19 ==

 * ENHANCEMENTS
 * Dibuja el OBV suavizado discontinuo (norma de trazo: la serie derivada va discontinua); el color no cambia

 * UPDATE
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
JLC32_Comparativa_OBVLiderazgo.pine
JLC32_Comparativa_OBVLiderazgo_user-guide.md
JLC32_Comparativa_OBVLiderazgo_technical-guide.md

== JLC51 0.5.0.0 - 2026-12-19 ==

 * ENHANCEMENTS
 * Pasa la línea del ADX de verde a cian (norma de trazo: el verde y el rojo se reservan a la lectura direccional; ADX y −DI no se distinguían con daltonismo)

 * UPDATE
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
JLC51_Regimen_ADXDI.pine
JLC51_Regimen_ADXDI_user-guide.md
JLC51_Regimen_ADXDI_technical-guide.md

== JLC82 0.5.0.0 - 2026-12-19 ==

 * ENHANCEMENTS
 * Dibuja %D discontinua, como en la fuente (EA V.1.1, p. 141), y pasa la línea del ADX de verde a cian (norma de trazo)

 * UPDATE
 * Cálculo, señales y alertas no cambian; solo el dibujo

= Archivos revisados =
-----------------------
JLC82_Pack_Momento.pine
JLC82_Pack_Momento_user-guide.md
JLC82_Pack_Momento_technical-guide.md

== GEN82 0.2.0.0 - 2026-12-19 ==

 * ENHANCEMENTS
 * Pasa los niveles 70 y 30 del RSI de punteados a discontinuos, según la norma de trazo (extremo = discontinuo)
 * Dibuja %D discontinua y pasa el RSI y sus niveles de morado a cian: %K azul y RSI morado se confundían con daltonismo (norma de trazo)

 * UPDATE
 * Cálculo, colores, señales y alertas no cambian

= Archivos revisados =
-----------------------
GEN82_Pack_EstocasticoRSI_PGI.pine
GEN82_Pack_EstocasticoRSI_PGI_user-guide.md
GEN82_Pack_EstocasticoRSI_PGI_technical-guide.md

== GEN64 0.3.0.0 - 2026-12-19 ==

 * ENHANCEMENTS
 * Unifica el estilo de las líneas de nivel con la norma de trazo: nivel clave punteado, sobrecompra y sobreventa discontinuas, línea media continua
 * Dibuja la media del RSI discontinua (norma de trazo: la serie derivada va discontinua)

 * UPDATE
 * El aspecto por defecto solo cambia en el nivel clave (de discontinuo a punteado); sobrecompra, sobreventa y media vienen apagadas
 * Cálculo, colores, divergencias y alertas no cambian

= Archivos revisados =
-----------------------
GEN64_Diagnostico_RSI_DTR.pine
GEN64_Diagnostico_RSI_DTR_user-guide.md
GEN64_Diagnostico_RSI_DTR_technical-guide.md

== JLC62 0.4.0.0 - 2026-12-19 ==

 * ENHANCEMENTS
 * Unifica el estilo de los niveles con la norma de trazo: 80 y 20 (extremos) discontinuos, 60 y 40 (filtro de tendencia) punteados
 * Dibuja %D discontinua, como en la fuente (EA V.1.1, p. 141)

 * UPDATE
 * Cálculo, colores y rellenos no cambian

= Archivos revisados =
-----------------------
JLC62_Diagnostico_Estocastico.pine
JLC62_Diagnostico_Estocastico_user-guide.md
JLC62_Diagnostico_Estocastico_technical-guide.md

== GEN48 0.1.0.0 - 2026-12-19 ==

 * ADDITIONS
 * Añade la distancia del cierre a la media simple de 50 semanas, en un panel propio con línea cero, con unidad (porcentaje o precio) y semana (en curso o cerrada) ajustables

= Archivos revisados =
-----------------------
GEN48_Rector_DistanciaMedia50Semanas_PGI.pine
GEN48_Rector_DistanciaMedia50Semanas_PGI_user-guide.md
GEN48_Rector_DistanciaMedia50Semanas_PGI_technical-guide.md

== GEN47 0.1.0.0 - 2026-12-19 ==

 * ADDITIONS
 * Añade la media móvil simple de 50 velas sobre el precio

= Archivos revisados =
-----------------------
GEN47_Rector_SMA50_PGI.pine
GEN47_Rector_SMA50_PGI_user-guide.md
GEN47_Rector_SMA50_PGI_technical-guide.md

== GEN46 0.1.0.0 - 2026-12-19 ==

 * ADDITIONS
 * Añade la media móvil ponderada de 14 velas sobre el precio

= Archivos revisados =
-----------------------
GEN46_Rector_MediaPonderada14_PGI.pine
GEN46_Rector_MediaPonderada14_PGI_user-guide.md
GEN46_Rector_MediaPonderada14_PGI_technical-guide.md

== GEN45 0.2.0.0 - 2026-12-17 ==

 * ADDITIONS
 * Añade la fuente, la media rápida, la lenta y la señal como ajustes (12-26-9 sobre el cierre por defecto) y el tipo de media (EMA o SMA) del MACD y de la señal
 * Añade un histograma de cuatro colores (positivo o negativo, creciendo o cayendo) y colores ajustables para líneas, histograma y marcas
 * Añade marcas opcionales, apagadas por defecto, de cruce MACD / señal (▲▼), de cruce del cero y de divergencias regulares, con filtro «solo cruces a favor del cero» y seis alertas en castellano

 * UPDATE
 * El aspecto por defecto cambia: líneas azul y naranja e histograma de cuatro colores, los de Trullás; las marcas y las divergencias vienen apagadas
 * La cabecera, la ficha y las guías dejan de decir «sin señales ni alertas»; citas de Cava IV.1 a IV.2.2.2 (pp. 101-105) contrastadas

= Archivos revisados =
-----------------------
GEN45_Rector_MACD_DTR.pine
GEN45_Rector_MACD_DTR_user-guide.md
GEN45_Rector_MACD_DTR_technical-guide.md

== GEN42 0.2.0.0 - 2026-12-18 ==

 * ADDITIONS
 * Añade el ajuste «Marco de cálculo»: «Del gráfico» (por defecto) o «Semanal fijo», que calcula las tres medias sobre velas semanales y las dibuja en cualquier marco igual o menor que el semanal
 * Añade el ajuste «Semana»: «En curso» (por defecto) o «Cerrada», que usa la última semana cerrada y no repinta
 * Añade un aviso en la última vela si «Semanal fijo» se usa en un marco mayor que el semanal
 * Añade a la guía de uso el apartado «Modo Semanal fijo» y a la guía técnica su funcionamiento

 * UPDATE
 * El modo por defecto no cambia: las tres medias siguen contando velas del marco del gráfico

= Archivos revisados =
-----------------------
GEN42_Rector_MediasControl_DTR.pine
GEN42_Rector_MediasControl_DTR_user-guide.md
GEN42_Rector_MediasControl_DTR_technical-guide.md

== GEN64 0.2.0.0 - 2026-12-17 ==

 * ADDITIONS
 * Añade líneas de sobrecompra y sobreventa (70 y 30) y línea media (50), con relleno opcional de la zona intermedia y degradado opcional en las zonas extremas
 * Añade una media de suavizado del RSI (Ninguno, SMA, SMA + Bandas de Bollinger, EMA, SMMA, WMA o VWMA; SMA de 14 velas por defecto); la VWMA sin volumen dibuja la SMA y avisa en el panel
 * Añade avisos de divergencia regular alcista y bajista (círculos sobre el RSI, apagados por defecto) con filtro opcional de zona extrema y sus dos alertas en castellano
 * Añade la fuente del RSI como ajuste y los grupos «Niveles», «Suavizado» y «Divergencias»

 * UPDATE
 * El aspecto por defecto no cambia: el suavizado, los niveles, los rellenos y las divergencias vienen apagados
 * La cabecera, la ficha y las guías dejan de decir «sin señales ni alertas» y explican el retraso de las divergencias y por qué el script no se publica en TradingView

= Archivos revisados =
-----------------------
GEN64_Diagnostico_RSI_DTR.pine
GEN64_Diagnostico_RSI_DTR_user-guide.md
GEN64_Diagnostico_RSI_DTR_technical-guide.md

== GEN64 0.1.0.2 - 2026-12-13 ==

 * UPDATE
 * Unifica en la cabecera la procedencia: los parámetros son de Trullás y el código es propio; quita «adaptación»; sin cambios de cálculo ni de dibujo

= Archivos revisados =
-----------------------
GEN64_Diagnostico_RSI_DTR.pine
GEN64_Diagnostico_RSI_DTR_user-guide.md
GEN64_Diagnostico_RSI_DTR_technical-guide.md

== GEN45 0.1.0.2 - 2026-12-13 ==

 * UPDATE
 * Unifica en la cabecera la procedencia: los parámetros son de Trullás y el código es propio; quita «adaptación»; sin cambios de cálculo ni de dibujo

= Archivos revisados =
-----------------------
GEN45_Rector_MACD_DTR.pine
GEN45_Rector_MACD_DTR_user-guide.md
GEN45_Rector_MACD_DTR_technical-guide.md

== GEN64 0.1.0.1 - 2026-12-13 ==

 * UPDATE
 * Aclara en la cabecera los créditos: el código es propio y de Trullás solo vienen los parámetros; sin cambios de cálculo ni de dibujo

= Archivos revisados =
-----------------------
GEN64_Diagnostico_RSI_DTR.pine
GEN64_Diagnostico_RSI_DTR_user-guide.md
GEN64_Diagnostico_RSI_DTR_technical-guide.md

== GEN64 0.1.0.0 - 2026-12-13 ==

 * ADDITIONS
 * Nuevo script: RSI del cierre en un panel propio, con línea en el nivel clave (40 por defecto). Sale de partir GEN81, cuyo RSI queda aquí sin cambios de cálculo

= Archivos revisados =
-----------------------
GEN64_Diagnostico_RSI_DTR.pine
GEN64_Diagnostico_RSI_DTR_user-guide.md
GEN64_Diagnostico_RSI_DTR_technical-guide.md

== GEN45 0.1.0.1 - 2026-12-13 ==

 * UPDATE
 * Aclara en la cabecera los créditos: el código es propio y de Trullás solo vienen los parámetros; sin cambios de cálculo ni de dibujo

= Archivos revisados =
-----------------------
GEN45_Rector_MACD_DTR.pine
GEN45_Rector_MACD_DTR_user-guide.md
GEN45_Rector_MACD_DTR_technical-guide.md

== GEN45 0.1.0.0 - 2026-12-13 ==

 * ADDITIONS
 * Nuevo script: MACD 12-26-9 del cierre en un panel propio, con línea, señal, histograma y cero. Sale de partir GEN81, cuyo MACD queda aquí sin cambios de cálculo
 * Muestra los valores reales del MACD, sin el factor de zoom de GEN81, y cuatro decimales en la leyenda

= Archivos revisados =
-----------------------
GEN45_Rector_MACD_DTR.pine
GEN45_Rector_MACD_DTR_user-guide.md
GEN45_Rector_MACD_DTR_technical-guide.md

== GEN81 0.1.2.0 - 2026-12-13 ==

 * REMOVED
 * BREAKING CHANGE: se retira el script combinado «[GEN81 Pack] RSI and MACD»: se sustituye por GEN64 (RSI) y GEN45 (MACD), cada uno con su escala. El número 81 no se reutiliza

= Archivos revisados =
-----------------------
GEN81_Pack_RSIMACD_DTR.pine
GEN81_Pack_RSIMACD_DTR_user-guide.md
GEN81_Pack_RSIMACD_DTR_technical-guide.md

== JLC32 0.5.0.0 - 2026-12-13 ==

 * CORRECTIONS
 * Corrige el cálculo del OBV, que quedaba vacío desde la primera barra: la 0.4.0.0 no dibujaba la línea del OBV, su suavizado ni las marcas

= Archivos revisados =
-----------------------
JLC32_Comparativa_OBVLiderazgo.pine
JLC32_Comparativa_OBVLiderazgo_user-guide.md
JLC32_Comparativa_OBVLiderazgo_technical-guide.md

== JLC12 0.5.0.0 - 2026-12-13 ==

 * ADDITIONS
 * Marca el regreso del ratio a la banda tras el extremo (triángulo) y añade sus dos alertas: es la señal significativa de Cava (p. 64); el lado de la confianza queda como [Elaboración]
 * Cuatro colores editables, con opacidad, para avisos y señales
 * Los avisos (círculos) cambian de color según la lectura por opinión contraria: verde en el extremo de miedo, rojo en el de confianza (antes al revés)

= Archivos revisados =
-----------------------
JLC12_Sentimiento_PutCall.pine
JLC12_Sentimiento_PutCall_user-guide.md
JLC12_Sentimiento_PutCall_technical-guide.md

== GEN63 0.2.0.0 - 2026-12-13 ==

 * ADDITIONS
 * Nuevo script: bandas de Bollinger sobre el precio con marcas de salida y regreso a la banda y cuatro alertas
 * Color y opacidad editables por marca y forma opcional de contorno

= Archivos revisados =
-----------------------
GEN63_Diagnostico_BandasBollinger.pine
GEN63_Diagnostico_BandasBollinger_user-guide.md
GEN63_Diagnostico_BandasBollinger_technical-guide.md

== GEN21 0.1.3.0 - 2026-12-13 ==

 * ENHANCEMENTS
 * Pasa las marcas a opacidad suave: señales al 60 %, avisos y cancelaciones al 40 %, con los colores de la paleta (convención visual común del lote)

= Archivos revisados =
-----------------------
GEN21_Amplitud_SPXAmplitud.pine
GEN21_Amplitud_SPXAmplitud_user-guide.md
GEN21_Amplitud_SPXAmplitud_technical-guide.md

== JLC11 0.4.0.0 - 2026-12-13 ==

 * ENHANCEMENTS
 * Pasa las marcas a opacidad suave: señales al 60 %, avisos y cancelaciones al 40 %, con los colores de la paleta (convención visual común del lote)

= Archivos revisados =
-----------------------
JLC11_Sentimiento_VIX.pine
JLC11_Sentimiento_VIX_user-guide.md

== JLC31 0.4.0.0 - 2026-12-13 ==

 * ENHANCEMENTS
 * Pasa las marcas a opacidad suave: señales al 60 %, avisos y cancelaciones al 40 %, con los colores de la paleta (convención visual común del lote)

= Archivos revisados =
-----------------------
JLC31_Comparativa_MurphySMAMACD.pine
JLC31_Comparativa_MurphySMAMACD_user-guide.md

== JLC32 0.4.0.0 - 2026-12-13 ==

 * ENHANCEMENTS
 * Pasa las marcas a opacidad suave: señales al 60 %, avisos y cancelaciones al 40 %, con los colores de la paleta (convención visual común del lote)
 * Los círculos de divergencia pasan a rojo (precio arriba sin volumen) y verde (precio abajo)

= Archivos revisados =
-----------------------
JLC32_Comparativa_OBVLiderazgo.pine
JLC32_Comparativa_OBVLiderazgo_user-guide.md
JLC32_Comparativa_OBVLiderazgo_technical-guide.md

== JLC51 0.4.0.0 - 2026-12-13 ==

 * ENHANCEMENTS
 * Pasa las marcas a opacidad suave: señales al 60 %, avisos y cancelaciones al 40 %, con los colores de la paleta (convención visual común del lote)

= Archivos revisados =
-----------------------
JLC51_Regimen_ADXDI.pine
JLC51_Regimen_ADXDI_user-guide.md

== JLC61 0.4.0.0 - 2026-12-13 ==

 * ENHANCEMENTS
 * Pasa las marcas a opacidad suave: señales al 60 %, avisos y cancelaciones al 40 %, con los colores de la paleta (convención visual común del lote)
 * Máximo y mínimo aislado pasan de triángulos a rombos grises, para que un triángulo sea siempre una señal

= Archivos revisados =
-----------------------
JLC61_Diagnostico_PrecioEMA20.pine
JLC61_Diagnostico_PrecioEMA20_user-guide.md
JLC61_Diagnostico_PrecioEMA20_technical-guide.md

== JLC63 0.4.0.0 - 2026-12-13 ==

 * ENHANCEMENTS
 * Pasa las marcas a opacidad suave: señales al 60 %, avisos y cancelaciones al 40 %, con los colores de la paleta (convención visual común del lote)

= Archivos revisados =
-----------------------
JLC63_Diagnostico_CCI.pine
JLC63_Diagnostico_CCI_user-guide.md

== JLC71 0.4.0.0 - 2026-12-13 ==

 * ENHANCEMENTS
 * Pasa las marcas a opacidad suave: señales al 60 %, avisos y cancelaciones al 40 %, con los colores de la paleta (convención visual común del lote)
 * Los pivotes de soporte y resistencia pasan de triángulos a rombos grises

= Archivos revisados =
-----------------------
JLC71_Gestion_Stops.pine
JLC71_Gestion_Stops_user-guide.md
JLC71_Gestion_Stops_technical-guide.md

== JLC81 0.4.0.0 - 2026-12-13 ==

 * ENHANCEMENTS
 * Pasa las marcas a opacidad suave: señales al 60 %, avisos y cancelaciones al 40 %, con los colores de la paleta (convención visual común del lote)
 * Máximo y mínimo aislado pasan de triángulos a rombos grises

= Archivos revisados =
-----------------------
JLC81_Pack_Precio.pine
JLC81_Pack_Precio_user-guide.md
JLC81_Pack_Precio_technical-guide.md

== JLC82 0.4.0.0 - 2026-12-13 ==

 * ENHANCEMENTS
 * Pasa las marcas a opacidad suave: señales al 60 %, avisos y cancelaciones al 40 %, con los colores de la paleta (convención visual común del lote)

= Archivos revisados =
-----------------------
JLC82_Pack_Momento.pine
JLC82_Pack_Momento_user-guide.md

== JLC91 0.4.0.0 - 2026-12-13 ==

 * ENHANCEMENTS
 * Pasa las marcas a opacidad suave: señales al 60 %, avisos y cancelaciones al 40 %, con los colores de la paleta (convención visual común del lote)
 * Máximo y mínimo aislado pasan de triángulos a rombos grises

= Archivos revisados =
-----------------------
JLC91_Backtest_Sistemas.pine
JLC91_Backtest_Sistemas_user-guide.md
JLC91_Backtest_Sistemas_technical-guide.md

== GEN41 1.14.0.0 - 2026-12-07 ==

 * ADDITIONS
 * Añade el ajuste «Escala del cálculo» (Lineal o Logarítmica): con Logarítmica, la recta y la sigma se calculan sobre el logaritmo del precio y las bandas se dibujan de vuelta en precio
 * Añade el aviso de precios que no son mayores que cero con escala logarítmica
 * ENHANCEMENTS
 * La leyenda del gráfico muestra también la escala elegida

= Archivos revisados =
-----------------------
GEN41_Rector_CanalRegresionLargoPlazo_ADL.pine
user-guide.md
technical-guide.md

== GEN41 1.12.2.0 - 2026-12-07 ==

 * ENHANCEMENTS
 * La leyenda del gráfico muestra solo Inicio, Final y Nivel de la banda, que valen en todos los modos

= Archivos revisados =
-----------------------
GEN41_Rector_CanalRegresionLargoPlazo_ADL.pine
user-guide.md
technical-guide.md

== GEN41 1.12.1.0 - 2026-12-07 ==

 * CORRECTIONS
 * Oculta de la leyenda los valores de las entradas que no cambian con el modo
 * Con M2 global, la fila «Búsqueda» y el aviso de inicio anterior al primer dato dicen lo que corresponde a M2

= Archivos revisados =
-----------------------
GEN41_Rector_CanalRegresionLargoPlazo_ADL.pine

== GEN41 1.12.0.0 - 2026-12-07 ==

 * UPDATE
 * Longitud mínima de serie 1597 y ventana de volumen de serie 2584 (serie de Fibonacci), hasta 4900 barras; la serie de referencia va en sus ayudas

= Archivos revisados =
-----------------------
GEN41_Rector_CanalRegresionLargoPlazo_ADL.pine
user-guide.md
technical-guide.md

== GEN41 1.10.0.0 - 2026-12-07 ==

 * ADDITIONS
 * Inicio «M2 global (desde mar-2020)»: fecha fija del giro de la M2 global, sin alertas
 * UPDATE
 * La fecha de inicio de serie pasa a 2020-03-01

= Archivos revisados =
-----------------------
GEN41_Rector_CanalRegresionLargoPlazo_ADL.pine
user-guide.md
technical-guide.md

== GEN41 1.9.5.0 - 2026-12-06 ==

 * ENHANCEMENTS
 * Etiquetas de inicio y final más cortas (la fecha va en su ayuda) y marca de volumen sin texto

= Archivos revisados =
-----------------------
GEN41_Rector_CanalRegresionLargoPlazo_ADL.pine

== GEN41 1.9.4.0 - 2026-12-06 ==

 * UPDATE
 * Quita «(300 bars)» del título, porque el largo se configura

= Archivos revisados =
-----------------------
GEN41_Rector_CanalRegresionLargoPlazo_ADL.pine

== GEN41 1.9.3.0 - 2026-12-06 ==

 * ENHANCEMENTS
 * El nivel de la banda exterior muestra su equivalencia en sigma

= Archivos revisados =
-----------------------
GEN41_Rector_CanalRegresionLargoPlazo_ADL.pine

== GEN41 1.9.2.0 - 2026-12-06 ==

 * ADDITIONS
 * Rayas con fecha en los extremos de la zona de búsqueda

= Archivos revisados =
-----------------------
GEN41_Rector_CanalRegresionLargoPlazo_ADL.pine

== GEN41 1.9.1.0 - 2026-12-06 ==

 * ENHANCEMENTS
 * Marcas de inicio y final ancladas por fecha
 * Los ajustes sin uso en el modo elegido se atenúan

= Archivos revisados =
-----------------------
GEN41_Rector_CanalRegresionLargoPlazo_ADL.pine

== GEN41 1.9.0.0 - 2026-12-06 ==

 * ENHANCEMENTS
 * Inicio, final y tramo usado siempre dibujados, en todos los modos

= Archivos revisados =
-----------------------
GEN41_Rector_CanalRegresionLargoPlazo_ADL.pine

== GEN41 1.8.0.0 - 2026-11-25 ==

 * UPDATE
 * Cambia el título a «[GEN41 Trend] Long-term linear regression channel (300 bars) {1 sigma / 90-95-99 % dispersion}», sin autor
 * Pone el prefijo del script a las alertas
 * Estandariza la cabecera (© colomet 2026, bloque About); okhanLAB queda como base en Créditos, con su licencia MPL 2.0

= Archivos revisados =
-----------------------
GEN41_Rector_CanalRegresionLargoPlazo_ADL.pine

== GEN43 0.1.2.1 - 2026-11-25 ==

 * UPDATE
 * Cita a Alex Ruiz como origen del periodo 50 en cabecera, ficha y guías

= Archivos revisados =
-----------------------
GEN43_Rector_EMA50.pine
user-guide.md
technical-guide.md
BIBLIOGRAFIA.md

== GEN72 0.1.2.1 - 2026-11-25 ==

 * UPDATE
 * Cita a Felix (Goat Academy) solo como fuente de información; sin enlace ni adaptación, código propio

= Archivos revisados =
-----------------------
GEN72_Gestion_SeguimientoSMA_GOA.pine
user-guide.md
technical-guide.md
BIBLIOGRAFIA.md

== GEN42 0.1.1.0 - 2026-11-25 ==

 * UPDATE
 * Cambia el título a «[GEN42 Trend] Control SMAs: 6/70/200», sin «Rector» ni autor

= Archivos revisados =
-----------------------
GEN42_Rector_MediasControl_DTR.pine
user-guide.md
technical-guide.md

== GEN21 0.1.2.0 - 2026-11-25 ==

 * CORRECTIONS
 * Calcula ta.highest y ta.lowest fuera de la condición, en todas las velas (aviso del validador de TradingView)

= Archivos revisados =
-----------------------
GEN21_Amplitud_SPXAmplitud.pine

== GEN43 0.1.2.0 - 2026-11-25 ==

 * CORRECTIONS
 * Calcula las medias y la desviación típica en todas las velas, sin llamarlas dentro de switch ni de condiciones (6 avisos del validador de TradingView)

 * RESTRUCTURED
 * Renumera el script de GEN44 a GEN43; cambian el título, el título corto, la carpeta y los archivos

= Archivos revisados =
-----------------------
GEN43_Rector_EMA50.pine
user-guide.md
technical-guide.md

== GEN72 0.1.2.0 - 2026-11-25 ==

 * RESTRUCTURED
 * Renumera el script de GEN74 a GEN72; cambian el título, el título corto, la carpeta y los archivos

= Archivos revisados =
-----------------------
GEN72_Gestion_SeguimientoSMA_GOA.pine
user-guide.md
technical-guide.md

== GEN71 0.1.2.0 - 2026-11-25 ==

 * CORRECTIONS
 * Calcula la SMA de arranque de la SMMA fuera del ternario (aviso del validador de TradingView)

= Archivos revisados =
-----------------------
GEN71_Gestion_SMMA150_GOA.pine

== JLC91 0.3.0.0 - 2026-11-22 ==

 * ADDITIONS
 * Adds primera publicación del script en el repositorio, probado en TradingView sin errores de código
 * Adds guía de uso y guía técnica

= Archivos revisados =
-----------------------
JLC91_Backtest_Sistemas.pine
JLC91_Backtest_Sistemas_user-guide.md
JLC91_Backtest_Sistemas_technical-guide.md

== JLC82 0.3.0.0 - 2026-11-22 ==

 * ADDITIONS
 * Adds primera publicación del script en el repositorio, probado en TradingView sin errores de código
 * Adds guía de uso y guía técnica

= Archivos revisados =
-----------------------
JLC82_Pack_Momento.pine
JLC82_Pack_Momento_user-guide.md
JLC82_Pack_Momento_technical-guide.md

== JLC81 0.3.0.0 - 2026-11-22 ==

 * ADDITIONS
 * Adds primera publicación del script en el repositorio, probado en TradingView sin errores de código
 * Adds guía de uso y guía técnica

= Archivos revisados =
-----------------------
JLC81_Pack_Precio.pine
JLC81_Pack_Precio_user-guide.md
JLC81_Pack_Precio_technical-guide.md

== JLC71 0.3.0.0 - 2026-11-22 ==

 * ADDITIONS
 * Adds primera publicación del script en el repositorio, probado en TradingView sin errores de código
 * Adds guía de uso y guía técnica

= Archivos revisados =
-----------------------
JLC71_Gestion_Stops.pine
JLC71_Gestion_Stops_user-guide.md
JLC71_Gestion_Stops_technical-guide.md

== JLC63 0.3.0.0 - 2026-11-22 ==

 * ADDITIONS
 * Adds primera publicación del script en el repositorio, probado en TradingView sin errores de código
 * Adds guía de uso y guía técnica

= Archivos revisados =
-----------------------
JLC63_Diagnostico_CCI.pine
JLC63_Diagnostico_CCI_user-guide.md
JLC63_Diagnostico_CCI_technical-guide.md

== JLC62 0.3.0.0 - 2026-11-22 ==

 * ADDITIONS
 * Adds primera publicación del script en el repositorio, probado en TradingView sin errores de código
 * Adds guía de uso y guía técnica

= Archivos revisados =
-----------------------
JLC62_Diagnostico_Estocastico.pine
JLC62_Diagnostico_Estocastico_user-guide.md
JLC62_Diagnostico_Estocastico_technical-guide.md

== JLC61 0.3.0.0 - 2026-11-22 ==

 * ADDITIONS
 * Adds primera publicación del script en el repositorio, probado en TradingView sin errores de código
 * Adds guía de uso y guía técnica

= Archivos revisados =
-----------------------
JLC61_Diagnostico_PrecioEMA20.pine
JLC61_Diagnostico_PrecioEMA20_user-guide.md
JLC61_Diagnostico_PrecioEMA20_technical-guide.md

== JLC51 0.3.0.0 - 2026-11-22 ==

 * ADDITIONS
 * Adds primera publicación del script en el repositorio, probado en TradingView sin errores de código
 * Adds guía de uso y guía técnica

= Archivos revisados =
-----------------------
JLC51_Regimen_ADXDI.pine
JLC51_Regimen_ADXDI_user-guide.md
JLC51_Regimen_ADXDI_technical-guide.md

== JLC42 0.3.0.0 - 2026-11-22 ==

 * ADDITIONS
 * Adds primera publicación del script en el repositorio, probado en TradingView sin errores de código
 * Adds guía de uso y guía técnica

= Archivos revisados =
-----------------------
JLC42_Rector_Tablero.pine
JLC42_Rector_Tablero_user-guide.md
JLC42_Rector_Tablero_technical-guide.md

== JLC41 0.3.0.0 - 2026-11-22 ==

 * ADDITIONS
 * Adds primera publicación del script en el repositorio, probado en TradingView sin errores de código
 * Adds guía de uso y guía técnica

= Archivos revisados =
-----------------------
JLC41_Rector_Semaforo.pine
JLC41_Rector_Semaforo_user-guide.md
JLC41_Rector_Semaforo_technical-guide.md

== JLC32 0.3.0.0 - 2026-11-22 ==

 * ADDITIONS
 * Adds primera publicación del script en el repositorio, probado en TradingView sin errores de código
 * Adds guía de uso y guía técnica

= Archivos revisados =
-----------------------
JLC32_Comparativa_OBVLiderazgo.pine
JLC32_Comparativa_OBVLiderazgo_user-guide.md
JLC32_Comparativa_OBVLiderazgo_technical-guide.md

== JLC31 0.3.0.0 - 2026-11-22 ==

 * ADDITIONS
 * Adds primera publicación del script en el repositorio, probado en TradingView sin errores de código
 * Adds guía de uso y guía técnica

= Archivos revisados =
-----------------------
JLC31_Comparativa_MurphySMAMACD.pine
JLC31_Comparativa_MurphySMAMACD_user-guide.md
JLC31_Comparativa_MurphySMAMACD_technical-guide.md

== JLC12 0.4.0.0 - 2026-12-07 ==

 * ENHANCEMENTS
 * Declara que la media de las bandas de Bollinger es simple por decisión propia, porque la fuente no fija el tipo de media
 * Corrige las guías: la media exponencial de Cava es la del Rydex, no la del put/call

= Archivos revisados =
-----------------------
JLC12_Sentimiento_PutCall.pine
JLC12_Sentimiento_PutCall_user-guide.md
JLC12_Sentimiento_PutCall_technical-guide.md

== JLC12 0.3.0.0 - 2026-11-22 ==

 * ADDITIONS
 * Adds primera publicación del script en el repositorio, probado en TradingView sin errores de código
 * Adds guía de uso y guía técnica

= Archivos revisados =
-----------------------
JLC12_Sentimiento_PutCall.pine
JLC12_Sentimiento_PutCall_user-guide.md
JLC12_Sentimiento_PutCall_technical-guide.md

== JLC11 0.3.0.0 - 2026-11-22 ==

 * ADDITIONS
 * Adds primera publicación del script en el repositorio, probado en TradingView sin errores de código
 * Adds guía de uso y guía técnica

= Archivos revisados =
-----------------------
JLC11_Sentimiento_VIX.pine
JLC11_Sentimiento_VIX_user-guide.md
JLC11_Sentimiento_VIX_technical-guide.md

== GEN82 0.1.1.0 - 2026-11-22 ==

 * ADDITIONS
 * Adds primera publicación del script en el repositorio
 * Adds guía de uso y guía técnica

= Archivos revisados =
-----------------------
GEN82_Pack_EstocasticoRSI_PGI.pine
GEN82_Pack_EstocasticoRSI_PGI_user-guide.md
GEN82_Pack_EstocasticoRSI_PGI_technical-guide.md

== GEN81 0.1.2.0 - 2026-11-22 ==

 * ADDITIONS
 * Adds primera publicación del script en el repositorio
 * Adds guía de uso y guía técnica

= Archivos revisados =
-----------------------
GEN81_Pack_RSIMACD_DTR.pine
GEN81_Pack_RSIMACD_DTR_user-guide.md
GEN81_Pack_RSIMACD_DTR_technical-guide.md

== GEN71 0.1.1.0 - 2026-11-22 ==

 * ADDITIONS
 * Adds primera publicación del script en el repositorio
 * Adds guía de uso y guía técnica

= Archivos revisados =
-----------------------
GEN71_Gestion_SMMA150_GOA.pine
GEN71_Gestion_SMMA150_GOA_user-guide.md
GEN71_Gestion_SMMA150_GOA_technical-guide.md

== GEN42 0.1.0.0 - 2026-11-22 ==

 * ADDITIONS
 * Adds primera publicación del script en el repositorio
 * Adds guía de uso y guía técnica

= Archivos revisados =
-----------------------
GEN42_Rector_MediasControl_DTR.pine
GEN42_Rector_MediasControl_DTR_user-guide.md
GEN42_Rector_MediasControl_DTR_technical-guide.md

== GEN21 0.1.1.0 - 2026-11-22 ==

 * ADDITIONS
 * Adds primera publicación del script en el repositorio
 * Adds guía de uso y guía técnica

= Archivos revisados =
-----------------------
GEN21_Amplitud_SPXAmplitud.pine
GEN21_Amplitud_SPXAmplitud_user-guide.md
GEN21_Amplitud_SPXAmplitud_technical-guide.md

== GEN41 1.6.2.0 - 2026-11-17 ==

 * ADDITIONS
 * Adds primera publicación del script

= Archivos revisados =
-----------------------
GEN41_Rector_CanalRegresionLargoPlazo_ADL.pine
