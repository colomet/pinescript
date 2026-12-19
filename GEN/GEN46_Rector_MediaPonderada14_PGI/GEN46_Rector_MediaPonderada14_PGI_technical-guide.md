# [GEN46 Trend] Weighted moving average: 14 · Guía técnica

Qué es, qué dice la fuente y cómo se lee. La configuración, en la guía operativa.

| Campo | Valor |
|---|---|
| Procedencia | GEN: Pablo Gil, canal Pablo Gil Trader. Código propio (colomet) · MPL 2.0 |
| Tipo de cálculo | Tendencia |
| Script | Versión 0.1.0.0 (ver control de cambios) |

---

## Qué es

Dibuja sobre el precio la media móvil ponderada (WMA) de 14 velas. Pesa más las velas recientes que las antiguas, así que reacciona antes que una media simple del mismo periodo.

## Qué dice la fuente

Pablo Gil (canal Pablo Gil Trader): media móvil ponderada de 14 periodos sobre el precio, que usa en intradía. Parámetro e uso, según se pidió; **no se han contrastado con el vídeo** [Por confirmar].

Lo que se sabe del vídeo es solo su título y su canal; lo que dice de este indicador (cómo lo lee, en qué marco) no se ha podido consultar y no se recoge aquí.

## Qué se ve en el gráfico

| Elemento | Qué es | Cómo leerlo |
|---|---|---|
| Línea azul | Media ponderada de 14 velas | Precio sobre la línea: está sobre su media reciente. Pendiente: hacia dónde va esa media |

## Cómo funciona, paso a paso

1. Toma el precio elegido (cierre por defecto) de las últimas 14 velas.
2. Multiplica la vela más reciente por 14, la anterior por 13, y así hasta la más antigua por 1.
3. Suma y divide entre 105 (la suma de los pesos 14 + 13 + … + 1).
4. Dibuja el resultado sobre el precio.

Comprobado en el conector con AAPL en diario, 19/12/2026: el valor del script coincide con esta fórmula escrita a mano (diferencia 0) [Verificado: conector].

## Cómo leerlo en situaciones concretas

1. **Precio sobre la línea y línea subiendo:** el precio está por encima de su media reciente y esta sube. No dice que vaya a seguir.
2. **Precio cruza la línea:** el precio pasa de un lado a otro de su media reciente. Con 14 velas es una media rápida: cruza a menudo.
3. **Mercado lateral:** la línea serpentea y el precio la cruza varias veces sin que haya tendencia: son cruces falsos.

## Cómo se compara con la SMA de 14

Con el mismo periodo, la WMA reacciona antes. El retraso medio de una media simple de N velas es (N−1)/2: 6,5 velas con N = 14. El de la ponderada lineal es (N−1)/3: unas 4,3 velas [Verificado: cálculo con los pesos 14 a 1]. A cambio, es algo más sensible al ruido de las últimas velas [Interpretación].

## Cuándo usarlo y cuándo no

- **Sí:** cuando se quiere una media que siga de cerca al precio, por ejemplo en intradía, que es como la usa la fuente [Por confirmar].
- **No:** en lateral, por los cruces falsos; ni como única razón para entrar o salir.

## Qué NO dice

- No da señales de compra ni de venta: solo dibuja la línea.
- No dice si hay tendencia: una media sigue al precio, no lo anticipa.
- No dice nada del volumen ni del marco superior.

## Solapes con otros scripts

- **Con otras medias del lote:** ninguno de los demás scripts de medias dibuja una media ponderada: GEN42, GEN43, GEN71, GEN72, JLC31, JLC61 y JLC81 usan SMA, EMA o SMMA [Verificado: tabla «Tipo de media» de la guía de GEN42 0.6.0.0]. Este es el único con WMA.
- **Misma longitud, otro tipo:** para ver la SMA de 14 o la EMA de 14, GEN42 y GEN43 permiten poner 14 en una de sus medias.

## Marcas de procedencia

Sin marca = dato de la fuente. `[Propuesta]` = decisión propia que la fuente no fija. `[Por confirmar]` = no contrastado con la fuente. `[Verificado]` = comprobado, con su método.

---

## Control de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1.0.0 | 2026-12-19 | Creación. Describe la versión 0.1.0.0 del script |
