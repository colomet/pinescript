# [GEN71 Management] SMMA 150 exit line · Guía operativa

Cómo se añade y se ajusta. Qué dice la fuente y cómo se lee, en la guía técnica.

| Campo | Valor |
|---|---|
| Título en TradingView | `[GEN71 Management] SMMA 150 exit line` |
| Nombre corto | `GEN71 SMMA 150` |
| Tipo de cálculo | Tendencia |
| Script | Versión 0.1.2.0 (ver control de cambios) |

---

## Cómo se añade

1. Abre el gráfico del activo, en el marco con el que operes.
2. En Indicadores, busca el título o el nombre corto y añádelo.
3. Se dibuja sobre el precio, con una sola línea morada.

## Ajustes

Tres ajustes, sin grupos: dos con explicación al pasar el ratón (tooltip) y una ficha de solo lectura.

| Ajuste | Por defecto | Qué hace | Cuándo tocarlo |
|---|---|---|---|
| Longitud | 150 | Velas con las que se calcula la media (mínimo 1). Menos velas, más rápida; más velas, más lenta | `[Aportado]`: 150 es el periodo de la regla que cita el script. Cambiarlo da otra media, no la de esa regla |
| Fuente | cierre | Serie de precios sobre la que se calcula la media | Solo si quieres la media sobre otra serie. La regla que cita el script habla del precio; el script usa el cierre |
| Ficha | — | Resumen de solo lectura | No se puede cambiar |

## Equivalencia en tiempo

Son velas, no días. Con 5 sesiones por semana:

| Ajuste | Valor | En diario | En semanal |
|---|---|---|---|
| Longitud | 150 | 150 sesiones, unas 30 semanas (casi 7 meses) | 150 semanas, casi 3 años |

## Colores y marcas

| Elemento | Color o forma | Qué indica |
|---|---|---|
| SMMA | Línea morada (#673AB7), grosor 1 | La media móvil suavizada de 150 velas del cierre |

El color va fijo en el código: no hay ajuste de color. No hay más marcas.

## Alertas

Este script no define alertas.

## Marcos temporales

El del gráfico: el script no fuerza ninguno, y la media cuenta velas del marco en que se carga (ver «Equivalencia en tiempo»).

---

## Tipo de media y comparación con otros scripts

Este script dibuja una SMMA de 150 velas sobre las velas del gráfico. Es la media más lenta de las tres: cada vela nueva pesa 1/150, y su valor arranca con la SMA de las primeras velas y depende del histórico cargado. Por eso, al pasar de semanal a diario, el dato cambia mucho: son otras 150 velas.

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
- **Si necesitas la misma media en cualquier marco**, usa GEN72 o JLC31, o ajusta a mano la longitud (una semana son 5 sesiones) sabiendo que será una aproximación, sobre todo en la SMMA, cuyo valor depende del histórico cargado [Interpretación].
- **Medias de Cava:** EMA 20 en JLC61 y, en JLC81, EMA 20/55 y SMMA 150 junto a las SMA 3, 7 y 25 desplazadas.

## Control de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1.0.0 | 2026-11-21 | Creación para el código legado 0.1.0.0 («[Aportado] Smoothed Moving Average 150d», interfaz en inglés). Archivada |
| 0.2.0.0 | 2026-11-22 | Describe el código 0.1.1.0: título `[GEN71 Management] SMMA 150 exit line`, ajustes en castellano con tooltip, ficha de solo lectura |
| 0.3.0.0 | 2026-11-25 | Nuevo apartado «Tipo de media y comparación con otros scripts». Script 0.1.2.0. |
