# [GEN42 Trend] Control SMAs: 6/70/200 · Guía técnica

Qué es el script, qué dice la fuente y cómo se lee lo que dibuja. La configuración, en la guía operativa.

| Campo | Valor |
|---|---|
| Procedencia | GEN. Agrupación y períodos de David Trullás, citados por cortesía; el código es propio. Los períodos 6, 70 y 200 son `[Aportado]`. Publicación: bloqueada en la biblioteca pública de TradingView (N87 y N106) mientras solo reescriba un indicador integrado |
| Script | Versión 0.2.1.0 (ver control de cambios) |

---

## Qué es

Tres medias móviles simples del precio elegido en el ajuste «Fuente» (por defecto, el cierre), dibujadas sobre las velas: rápida (6), intermedia (70) y lenta (200). Es una agrupación: reúne en un solo indicador tres medias estándar para no cargar tres. Por su título es de la categoría Rector, la de la tendencia. No emite señales ni alertas. Opcionalmente (ajuste «Marco de cálculo») las calcula siempre sobre velas semanales, en cualquier marco igual o menor que el semanal.

## Qué dice la fuente

La fuente es el indicador de David Trullás «Medias Móviles de Control (SMA 6, 70, 200)». El código de ese indicador trae un comentario con el propósito y los componentes `[Aportado]`:

- **SMA 6, rápida:** captura la inercia y los giros de muy corto plazo.
- **SMA 70, media:** sirve de referencia para la tendencia intermedia de la sesión.
- **SMA 200, lenta:** delimita la tendencia estructural o de largo plazo.

El cálculo es la media aritmética de las últimas N velas, el estándar de Pine. Según la cabecera del script, ninguna fuente fija los períodos 6, 70 y 200: son los del autor `[Aportado]`.

**Cifras del script y su origen**

| Cifra | Valor | Origen |
|---|---|---|
| Períodos | 6, 70 y 200 velas | `[Aportado]`: los del autor; ninguna fuente los fija |
| Cálculo | Media aritmética simple de N velas | Estándar de Pine |
| Precio | El cierre por defecto, elegible en «Fuente» | Del script |
| Límite de los períodos | De 1 a 1000 velas | Del script |
| Marco de cálculo | «Del gráfico» (por defecto) o «Semanal fijo» | `[Propuesta]`: opción propia, no de la fuente |
| Semana abierta | «En curso» (por defecto) o «Cerrada» | `[Propuesta]`: «En curso» como GEN72; «Cerrada» es el patrón sin repintado |

## Qué se ve en el gráfico

| Elemento | Qué es | Cómo leerlo |
|---|---|---|
| Línea azul (SMA rápida) | Media simple de 6 velas | Inercia y giros de muy corto plazo `[Aportado]` |
| Línea naranja (SMA intermedia) | Media simple de 70 velas | Referencia de la tendencia intermedia `[Aportado]` |
| Línea roja (SMA lenta) | Media simple de 200 velas | Tendencia estructural, de largo plazo `[Aportado]` |

## Cómo funciona, paso a paso

1. Toma el precio elegido en «Fuente» (por defecto, el cierre).
2. Calcula con cada período la media simple de ese precio: la suma de las últimas N velas dividida entre N.
3. Dibuja las tres líneas, cada una con su color y su grosor.
4. No compara las líneas entre sí ni el precio con ellas, y no emite señales ni alertas.

Cada media aparece cuando hay N velas cargadas: antes de eso no tiene valor.

**Modo «Semanal fijo»** `[Propuesta]`

1. Pide al mismo símbolo, con `request.security` en marco `W`, las tres `ta.sma` sobre la fuente elegida.
2. «En curso»: llamada sin desplazamiento ni `lookahead`, la de GEN72. «Cerrada»: la `ta.sma` de la barra semanal anterior (`[1]`) con `lookahead = barmerge.lookahead_on`; es el patrón que no repinta.
3. Si el marco del gráfico es mayor que el semanal, no dibuja y pone un aviso naranja en la última vela.
4. El modo por defecto no cambia: las medias del marco.

Comportamiento observado con el conector (AAPL, diario, 18/12/2026): «Cerrada» da el mismo valor a las velas de una semana y cambia al empezar la siguiente; «En curso» da el valor de la semana al llegar el viernes. Con la semana abierta en tiempo real, «En curso» se mueve y puede no coincidir con el histórico `[Por confirmar]`. En un gráfico semanal, «En curso» debería dar los mismos valores que el modo del gráfico, porque pide la misma serie `[Interpretación]`; no se ha ejecutado esa comparación.

## Cómo leerlo en situaciones concretas

| Lectura | Significa | Qué no significa |
|---|---|---|
| El precio cruza la línea azul | Un giro de muy corto plazo, según el autor `[Aportado]` | Un cambio de tendencia: la media de 6 velas sigue de cerca al precio `[Elaboración]` |
| El precio frente a la línea naranja | La referencia de la tendencia intermedia, según el autor `[Aportado]` | Una señal de compra o de venta: el script no las emite |
| El precio frente a la línea roja | La referencia de la tendencia estructural, de largo plazo, según el autor `[Aportado]` | Una señal: el script no compara el precio con la media ni avisa |
| Una línea no aparece | Hay menos velas cargadas que el período de esa media | Un fallo del script: la media de N velas no tiene valor hasta reunir N velas |
| Se cambia el ajuste «Fuente» | Las tres líneas se recalculan con ese precio | Un cambio de períodos |
| «Semanal fijo» en diario | Las líneas son de 6, 70 y 200 semanas y avanzan a escalones | Un fallo: son valores semanales |
| «Semanal fijo» y «En curso» en marco menor que el semanal | La línea de la semana abierta se mueve hasta que cierra | Un valor definitivo hasta el cierre `[Interpretación]` |
| Aviso naranja en la última vela | «Semanal fijo» elegido en un marco mayor que el semanal | Un error: ese modo no aplica ahí |

## Cuándo usarlo y cuándo no

- **Sí:** para tener en un solo indicador las tres medias de Trullás, con sus períodos, sus colores y su grosor ajustables, sin cargar tres indicadores.
- **No:** como fuente de entradas y salidas, porque no las da; tampoco para medir la fuerza de la tendencia.
- **Mal uso frecuente** `[Elaboración]`: tomar los períodos 6, 70 y 200 por cifras de Cava, cuando son de Trullás; leer el cruce de dos de las medias como una señal del script, que no las compara.

## Qué NO dice

- No da entradas ni salidas.
- No mide la fuerza de la tendencia.
- No compara las líneas entre sí ni el precio con ellas.
- No define alertas.

---

## Marcas de procedencia

Sin marca = regla de Cava con capítulo y página · `[Propuesta]` = cuantificación propia · `[Aportado]` = de terceros · `[Elaboración]` = extensión editorial · `[Hueco declarado]` = la fuente lo tiene y el código no.

## Tipo de media

Las tres medias son `ta.sma` de TradingView: suma de las últimas N velas dividida entre N. Pesos iguales; retraso medio de (N−1)/2 velas. En «Semanal fijo» las velas son siempre semanales: el retraso medio es de (N−1)/2 semanas en cualquier marco. Comparación con las demás medias del lote: ver la guía operativa, apartado «Tipo de media y comparación con otros scripts».

## Control de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1.0.0 | 2026-11-14 | Primer borrador |
| 0.2.0.0 | 2026-11-14 | Renombrada a GEN42 |
| 0.3.0.0 | 2026-11-14 | Descrita como agrupación de tres SMA |
| 0.3.1.0 | 2026-11-15 | «Del cierre» pasa a «de la fuente elegida (por defecto, el cierre)», según el código |
| 0.4.0.0 | 2026-11-21 | Adaptada a la plantilla estándar y al código 0.1.0.0. Cifras y descripción de las líneas contrastadas con el código original de Trullás |
| 0.5.0.0 | 2026-11-25 | Nuevo apartado «Tipo de media». Título sin «Rector» ni autor: script 0.1.1.0. |
| 0.5.0.1 | 2026-12-13 | Procedencia: añade el aviso de publicación (N87 y N106) |
| 0.6.0.0 | 2026-12-18 | Modo «Semanal fijo» y ajuste «Semana»: cifras, cómo funciona, lecturas. Script 0.2.0.0. |
| 0.7.0.0 | 2026-12-20 | Alineada con el script 0.2.1.0: la etiqueta de aviso de marco pasa al naranja de aviso `#EF6C00`; la SMA intermedia mantiene el color del autor original |
