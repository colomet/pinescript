# [GEN47 Trend] Simple moving average: 50 · Guía técnica

Qué es, qué dice la fuente y cómo se lee. La configuración, en la guía operativa.

| Campo | Valor |
|---|---|
| Procedencia | GEN: Pablo Gil, canal Pablo Gil Trader. Código propio (colomet) · MPL 2.0 |
| Tipo de cálculo | Tendencia |
| Script | Versión 0.1.0.0 (ver control de cambios) |

---

## Qué es

Dibuja sobre el precio la media móvil simple (SMA) de 50 velas. Todas las velas pesan igual, así que es una media más lenta y estable que una ponderada del mismo periodo.

## Qué dice la fuente

Pablo Gil (canal Pablo Gil Trader): SMA de 50 periodos sobre el precio. Parámetro según se pidió; **no se ha contrastado con el vídeo** [Por confirmar].

Lo que se sabe del vídeo es solo su título y su canal; lo que dice de este indicador (cómo lo lee, en qué marco) no se ha podido consultar y no se recoge aquí.

## Qué se ve en el gráfico

| Elemento | Qué es | Cómo leerlo |
|---|---|---|
| Línea azul | Media simple de 50 velas | Precio sobre la línea: está sobre su media de 50 velas. Pendiente: hacia dónde va esa media |

## Cómo funciona, paso a paso

1. Toma el precio elegido (cierre por defecto) de las últimas 50 velas.
2. Suma y divide entre 50: todas pesan igual.
3. Dibuja el resultado sobre el precio.

## Cómo leerlo en situaciones concretas

1. **Precio sobre la línea y línea subiendo:** el precio está por encima de su media de 50 velas y esta sube. No dice que vaya a seguir.
2. **Precio cruza la línea:** el precio pasa de un lado a otro de su media. Es una media lenta: cruza pocas veces y tarde.
3. **Mercado lateral:** la línea queda plana y el precio la cruza varias veces: señales poco útiles.

## Cómo se compara con otras medias de 50

| Script | Tipo | Velas |
|---|---|---|
| GEN47 SMA 50 | SMA (simple) | Las del gráfico |
| GEN43 EMA 50 | EMA (exponencial) | Las del gráfico |
| GEN72 Follow-up SMAs (SMA 50 entre otras) | SMA (simple) | Siempre semanales |

[Verificado: tabla «Tipo de media» de la guía de GEN42 0.6.0.0]. El retraso medio de una SMA de N velas es (N−1)/2: 24,5 velas con N = 50 [Verificado: cálculo].

## Cuándo usarlo y cuándo no

- **Sí:** para ver la tendencia de fondo del activo en el marco que miras.
- **No:** en lateral; ni para entradas precisas, por su retraso.

## Qué NO dice

- No da señales de compra ni de venta: solo dibuja la línea.
- No dice si hay tendencia: una media sigue al precio, no lo anticipa.
- Con velas de otro marco es otra media: 50 velas diarias no son 50 semanas (para eso, GEN48 o GEN72).

## Solapes con otros scripts

- **GEN42** dibuja SMA de 6, 70 y 200 velas con períodos ajustables: poniendo 50 en una de ellas se obtiene la misma línea que GEN47 [Verificado: guía de GEN42 0.6.0.0, tabla de ajustes]. GEN47 existe por separado para tener una sola línea, con su nombre y sus colores, sin tocar GEN42.
- **GEN43** dibuja la EMA de 50: mismo periodo, otro tipo de media.
- **GEN72** dibuja SMA de 20, 50 y 150 siempre semanales [Verificado: guía de GEN42]; GEN47 usa las velas del gráfico.

## Marcas de procedencia

Sin marca = dato de la fuente. `[Propuesta]` = decisión propia que la fuente no fija. `[Por confirmar]` = no contrastado con la fuente. `[Verificado]` = comprobado, con su método.

---

## Control de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1.0.0 | 2026-12-19 | Creación. Describe la versión 0.1.0.0 del script |
