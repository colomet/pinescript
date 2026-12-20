# [GEN48 Trend] Price distance to 50-week SMA · Guía técnica

Qué es, qué dice la fuente y cómo se lee. La configuración, en la guía operativa.

| Campo | Valor |
|---|---|
| Procedencia | GEN: Pablo Gil, canal Pablo Gil Trader. Código propio (colomet) · MPL 2.0 |
| Tipo de cálculo | Oscilador |
| Script | Versión 0.1.1.0 (ver control de cambios) |

---

## Qué es

Mide cuánto se aleja el cierre de la media simple de 50 semanas, en porcentaje sobre la media o en precio. La media se calcula siempre sobre velas semanales, sea cual sea el marco del gráfico.

## Qué dice la fuente

Pablo Gil (canal Pablo Gil Trader): la diferencia entre la media de 50 semanas y el precio. La idea y el periodo, según se pidió; **no se han contrastado con el vídeo** [Por confirmar]. Unidad, signo y tipo de media son [Propuesta].

Lo que se sabe del vídeo es solo su título y su canal; lo que dice de este indicador (cómo lo lee, en qué marco) no se ha podido consultar y no se recoge aquí.

## Qué se ve en el gráfico

| Elemento | Qué es | Cómo leerlo |
|---|---|---|
| Línea azul | Cierre menos media de 50 semanas | Positiva: el cierre está sobre la media. Negativa: bajo ella |
| Línea cero gris | Cierre igual a la media | El cruce del cero es el cruce del precio con la media semanal |
| Etiqueta naranja | Aviso | El marco es mayor que el semanal y no aplica |

## Cómo funciona, paso a paso

1. Pide a TradingView la SMA de 50 velas **semanales** del mismo símbolo (`request.security`).
2. Con «En curso», usa el valor de la semana abierta; con «Cerrada», el de la última semana cerrada, sin mirar al futuro.
3. Resta esa media al cierre de cada vela del gráfico. Con «Porcentaje», divide entre la media y multiplica por 100 `[Propuesta]`.
4. Dibuja el resultado en un panel aparte, con la línea cero.

Comprobado en el conector con AAPL en diario, 19/12/2026: con una media semanal de 302,55 y un cierre de 337,76, la diferencia es +11,64 % [Verificado: conector, cálculo repetido a mano]. El comportamiento de «En curso» en tiempo real, con la semana abierta, no se ha comprobado [Por confirmar].

## Cómo leerlo en situaciones concretas

1. **Muy por encima de cero:** el precio está lejos por encima de su media de 50 semanas. Dice cuánto, no qué hará después.
2. **Cerca de cero:** el precio está cerca de la media de largo plazo.
3. **Cruce del cero:** el cierre pasa de un lado a otro de la media de 50 semanas.
4. **Muy por debajo de cero:** el precio está lejos por debajo de su media.

El script no fija ningún nivel «de extremo»: qué distancia es mucha depende del activo. Para saberlo, mira en el histórico de cada activo hasta dónde ha llegado la línea antes de girar [Interpretación].

## Cuándo usarlo y cuándo no

- **Sí:** para situar el precio frente a la tendencia de largo plazo sin cambiar de marco.
- **No:** como señal de entrada o salida por sí solo; ni en activos con menos de 50 semanas de histórico.

## Qué NO dice

- No fija niveles de sobrecompra ni de sobreventa.
- No dice si el precio va a volver a la media.
- Una media de 50 semanas es lenta: el cruce llega tarde.

## Solapes con otros scripts

- **GEN72** dibuja la SMA de 50 semanales sobre el precio [Verificado: tabla «Tipo de media» de la guía de GEN42 0.6.0.0]; GEN48 mide la distancia del precio a esa misma media y la muestra aparte.
- **GEN42** con «Semanal fijo» también puede dibujar medias semanales; ninguno de los dos calcula la diferencia.
- **GEN41** (canal de regresión de largo plazo) mide dónde está el precio respecto a un canal, no respecto a una media.

## Marcas de procedencia

Sin marca = dato de la fuente. `[Propuesta]` = decisión propia que la fuente no fija. `[Por confirmar]` = no contrastado con la fuente. `[Verificado]` = comprobado, con su método.

---

## Control de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1.0.0 | 2026-12-19 | Creación. Describe la versión 0.1.0.0 del script |
| 0.2.0.0 | 2026-12-20 | Alineada con el script 0.1.1.0: la etiqueta de aviso pasa al naranja de aviso `#EF6C00` |
