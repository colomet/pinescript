# [GEN42 Trend] Control SMAs: 6/70/200 · Guía operativa

Cómo se añade y se ajusta. Qué dice la fuente y cómo se lee, en la guía técnica.

| Campo | Valor |
|---|---|
| Título en TradingView | `[GEN42 Trend] Control SMAs: 6/70/200` |
| Nombre corto | `GEN42 Control SMAs` |
| Tipo de cálculo | Tendencia |
| Script | Versión 0.2.1.0 (ver control de cambios) |

---

## Cómo se añade

1. Abre el gráfico del activo, en el marco con el que operes.
2. En Indicadores, busca el título o el nombre corto y añádelo.
3. Se dibuja sobre el precio, no en un panel aparte.

## Ajustes

Tres grupos: «Cálculo», «Aspecto» e «Info». Los ajustes de «Cálculo» llevan una explicación al pasar el ratón (tooltip).

| Ajuste | Por defecto | Qué hace | Cuándo tocarlo |
|---|---|---|---|
| Marco de cálculo | Del gráfico | «Del gráfico»: las tres medias cuentan velas del marco en que se carga el script. «Semanal fijo»: las tres se calculan siempre sobre velas semanales del mismo símbolo y se dibujan en cualquier marco igual o menor que el semanal | `[Propuesta]`: para ver 6, 70 y 200 semanas sin cambiar de marco o para compararlas con las del marco |
| Semana (solo «Semanal fijo») | En curso | «En curso»: incluye la semana abierta. «Cerrada»: usa la última semana ya cerrada | «Cerrada» si no quieres que las líneas se muevan durante la semana ni difieran entre histórico y tiempo real; va una semana por detrás |
| Fuente | close (cierre) | Precio con el que se calculan las tres medias | Para calcularlas con un precio distinto del cierre |
| Media rápida (velas) | 6 | Velas de la media rápida (de 1 a 1000) | `[Aportado]`: 6 es el período de Trullás. Cambiarlo da otra media, no la suya |
| Media intermedia (velas) | 70 | Velas de la media intermedia (de 1 a 1000) | `[Aportado]`: 70 es el período de Trullás |
| Media lenta (velas) | 200 | Velas de la media lenta (de 1 a 1000) | `[Aportado]`: 200 es el período de Trullás |
| Rápida: color / grosor | #2962FF (azul) y grosor 1 | Color y grosor de la línea de la media rápida (grosor de 1 a 4) | A gusto: solo cambia el dibujo |
| Intermedia: color / grosor | #FF9800 (naranja) y grosor 1 | Color y grosor de la línea de la media intermedia (grosor de 1 a 4) | A gusto: solo cambia el dibujo |
| Lenta: color / grosor | #F23645 (rojo) y grosor 1 | Color y grosor de la línea de la media lenta (grosor de 1 a 4) | A gusto: solo cambia el dibujo |

El grupo «Info» trae un resumen de solo lectura, que no se puede cambiar.

## Equivalencia en tiempo

Son velas, no días. Con 5 sesiones por semana:

| Ajuste | Valor | En diario | En semanal |
|---|---|---|---|
| Media rápida (velas) | 6 | 6 sesiones, algo más de 1 semana | 6 semanas |
| Media intermedia (velas) | 70 | 70 sesiones, 14 semanas | 70 semanas, algo más de 1 año |
| Media lenta (velas) | 200 | 200 sesiones, 40 semanas | 200 semanas, unos 3,8 años |

Una media de N velas no tiene valor hasta que hay N velas cargadas: con menos, esa línea no se dibuja. En «Semanal fijo» hacen falta N semanas de histórico: con 200 semanas, unos 3,8 años cargados.

## Modo «Semanal fijo»

Por defecto el script no cambia: «Del gráfico». Con «Semanal fijo», las tres medias son siempre de 6, 70 y 200 semanas (o los períodos que pongas) y se ven iguales en diario, en semanal o en intradía.

| Marco del gráfico | «Del gráfico» | «Semanal fijo» |
|---|---|---|
| Intradía o diario | Medias de N velas del marco: otras medias | Medias de N semanas, las mismas en todos los marcos |
| Semanal | Medias de N semanas | Igual que «Del gráfico» con «En curso» `[Interpretación]`; con «Cerrada», una semana por detrás |
| Mensual o mayor | Medias de N velas del marco | No aplica: no dibuja y muestra un aviso naranja en la última vela |

Comparar los dos modos: añade el script dos veces al gráfico, una con cada opción, y cambia el color de una de ellas.

Semana abierta (marcos menores que el semanal):

- «En curso»: la línea de la semana abierta puede cambiar hasta que la semana cierra, y el histórico puede no coincidir con lo que se vio en tiempo real. El mismo criterio que GEN72.
- «Cerrada»: la línea no cambia durante la semana y se actualiza al abrir la siguiente. No repinta.

Comprobado en el conector con AAPL en diario, 18/12/2026: con «Cerrada» las cinco velas de una semana comparten el valor de la última semana cerrada; con «En curso» el valor de una semana aparece en el viernes, no antes. El comportamiento en tiempo real, con la semana abierta, no se ha comprobado `[Por confirmar]`.

## Colores y marcas

| Elemento | Color o forma | Qué indica |
|---|---|---|
| SMA rápida | Línea azul, grosor 1 | Media simple de 6 velas |
| SMA intermedia | Línea naranja, grosor 1 | Media simple de 70 velas |
| SMA lenta | Línea roja, grosor 1 | Media simple de 200 velas |

Los colores y el grosor se cambian en el grupo «Aspecto». No hay más marcas.

## Alertas

Este script no define alertas.

## Marcos temporales

Por defecto, el del gráfico: las tres medias cuentan velas del marco en que se carga (ver «Equivalencia en tiempo»). Con «Semanal fijo», semanal en cualquier marco igual o menor que el semanal; en uno mayor no aplica. El código original de Trullás no indica un marco.

---

## Tipo de media y comparación con otros scripts

Este script usa tres SMA (6, 70 y 200 por defecto) sobre las velas del gráfico y el precio que elijas en «Fuente». Es la media más neutra: todas las velas pesan igual. Al cambiar de marco, las tres se recalculan con las velas del nuevo marco.

**Los tres tipos**

| Tipo | Cómo pesa cada vela | Cómo se comporta con la misma longitud N |
|---|---|---|
| SMA (simple) | Las últimas N velas pesan igual; la vela que sale de la ventana deja de contar de golpe | Retraso medio de (N−1)/2 velas |
| EMA (exponencial) | Cada vela nueva pesa 2/(N+1) y las antiguas se olvidan poco a poco | Mismo retraso medio que la SMA, pero da más peso a lo último |
| SMMA (suavizada) | Cada vela nueva pesa 1/N; se olvida más despacio que la EMA | La más lenta: equivale a una EMA de 2N−1 velas |

**Cada script, de un vistazo**

| Script | Tipo de media | Períodos por defecto | Velas que usa |
|---|---|---|---|
| GEN42 Control SMAs | SMA (simple) | 6, 70 y 200 | Las del gráfico |
| GEN43 EMA 50 | EMA (exponencial); suavizado opcional encima | 50 | Las del gráfico |
| GEN71 SMMA 150 | SMMA (suavizada, la RMA de TradingView) | 150 | Las del gráfico |
| GEN72 Follow-up SMAs | SMA (simple) | 20, 50 y 150 | Siempre semanales, con el gráfico en el marco que sea |
| JLC31 SMA + MACD | SMA (simple) | 10 y 40 | Siempre semanales |
| JLC61 Price EMA20 | EMA (exponencial) | 20 | Las del gráfico |
| JLC81 Price | EMA 20, 55 y 50; SMMA 150; SMA 3, 7 y 25 desplazadas | los citados | Las del gráfico |

**Qué puedes hacer con los otros scripts**

- **Misma longitud, otro tipo.** Para una media de 150 velas: SMA en GEN42 (poniendo 150 en la media lenta), EMA en GEN43 (longitud 150), SMMA en GEN71, o SMA semanal fija en GEN72.
- **Imitar una SMMA con una EMA.** Una SMMA de N velas pesa lo mismo que una EMA de 2N−1 [Verificado: 1/N = 2/((2N−1)+1)]. Por ejemplo, la SMMA 150 de GEN71 se parece a una EMA 299 de GEN43; difiere solo en el arranque.
- **Ver medias semanales sin cambiar de marco.** GEN72 (SMA 20/50/150) y JLC31 (SMA 10/40) calculan siempre en semanal. GEN42, GEN43, GEN71, JLC61 y JLC81 usan las velas del gráfico: al pasar de semanal a diario son otras medias, porque 150 velas semanales son casi 3 años y 150 diarias, unos 7 meses.
- **Si necesitas la misma media en cualquier marco**, usa «Semanal fijo» en este script, GEN72 o JLC31, o ajusta a mano la longitud (una semana son 5 sesiones) sabiendo que será una aproximación, sobre todo en la SMMA, cuyo valor depende del histórico cargado [Interpretación].
- **Medias de Cava:** EMA 20 en JLC61 y, en JLC81, EMA 20/55 y SMMA 150 junto a las SMA 3, 7 y 25 desplazadas.

## Control de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1.0.0 | 2026-11-14 | Creación |
| 0.2.0.0 | 2026-11-14 | Renombrada a GEN42; sin el «Qué es», que va en la guía técnica |
| 0.3.0.0 | 2026-11-14 | Ajustes del script 0.1.0.0: fuente, períodos, color y grosor |
| 0.3.1.0 | 2026-11-15 | Añadidos el rango de períodos (1 a 1000), el rango de grosor (1 a 4) y el grupo «Info», según el código 0.1.0.0 |
| 0.4.0.0 | 2026-11-21 | Rehecha con la plantilla estándar. Describe el código 0.1.0.0: ajustes con su valor por defecto, equivalencia en tiempo, colores y marcas, alertas y marcos temporales |
| 0.5.0.0 | 2026-11-25 | Nuevo apartado «Tipo de media y comparación con otros scripts». Título sin «Rector» ni autor: script 0.1.1.0. |
| 0.6.0.0 | 2026-12-18 | Nuevo modo «Semanal fijo» y ajuste «Semana»: tabla de ajustes, apartado del modo, marcos temporales. Script 0.2.0.0. |
| 0.7.0.0 | 2026-12-20 | Alineada con el script 0.2.1.0: la etiqueta de aviso de marco pasa al naranja de aviso `#EF6C00`; la SMA intermedia mantiene el color del autor original |
