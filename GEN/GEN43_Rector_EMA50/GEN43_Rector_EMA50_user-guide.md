# [GEN43 Trend] EMA 50 + smoothing · Guía operativa

Cómo se añade y se ajusta. Qué dice la fuente y cómo se lee, en la guía técnica.

| Campo | Valor |
|---|---|
| Título en TradingView | `[GEN43 Trend] EMA 50 + smoothing` |
| Nombre corto | `GEN43 EMA 50` |
| Tipo de cálculo | Tendencia |
| Script | Versión 0.2.1.0, estable (archivo `GEN43_Rector_EMA50.pine`) |
| Probada en TradingView | Sí (Antonio, 22/11/2026) |
| Validada en conector | No (límite de cuota diaria) |

---

## Cómo se añade

1. Abre el gráfico del activo, en el marco con el que operes.
2. En Indicadores, busca el título o el nombre corto y añádelo.
3. Se dibuja sobre el precio: una línea azul con la EMA y, si activas el suavizado, una línea naranja y, si eliges «SMA + Bandas de Bollinger», dos bandas naranjas con relleno.

## Ajustes

Siete ajustes: tres sin grupo, tres en el grupo «Suavizado» y una ficha de solo lectura. Todos los ajustes llevan explicación al pasar el ratón (tooltip), salvo la ficha. El «Desplazamiento» y los tres ajustes de «Suavizado» no aparecen en la línea de estado del indicador, pero se cambian igual desde los ajustes.

### Sin grupo

| Ajuste | Por defecto | Qué hace | Cuándo tocarlo |
|---|---|---|---|
| Longitud | 50 | Velas con las que se calcula la EMA (mínimo 1). Menos velas, más rápida; más velas, más lenta | `[Aportado]`: 50 es de Alex Ruiz. Cambiarlo da otra EMA |
| Fuente | cierre | Precio sobre el que se calcula la EMA | Solo si quieres la EMA sobre otra serie |
| Desplazamiento | 0 | Desplaza la línea de la EMA esas velas, de −500 a 500. No mueve la media de suavizado ni las bandas | Rara vez: viene de la plantilla de TradingView. Dirección (positivo = derecha): sin comprobar en pantalla |

### Suavizado

| Ajuste | Por defecto | Qué hace | Cuándo tocarlo |
|---|---|---|---|
| Tipo | Ninguna | Media que se calcula sobre la propia EMA: Ninguna, SMA, SMA + Bandas de Bollinger, EMA, SMMA (RMA), WMA o VWMA. Con «Ninguna» no se dibuja nada más | Solo si quieres suavizar la EMA o ver bandas a su alrededor |
| Longitud | 14 | Velas de la media de suavizado y, con «SMA + Bandas de Bollinger», de la desviación típica de las bandas. Con Tipo «Ninguna» se atenúa y se ignora | Solo con Tipo distinto de «Ninguna» |
| Multiplicador de bandas | 2,0 | Multiplicador de la desviación típica de la EMA, de 0,001 a 50, de 0,5 en 0,5. Solo con «SMA + Bandas de Bollinger»; con otro tipo se atenúa y se ignora. Más multiplicador, bandas más separadas | Solo con «SMA + Bandas de Bollinger» |

La «Ficha» es un resumen de solo lectura; no se puede cambiar.

## Equivalencia en tiempo

Son velas, no días. Con 5 sesiones por semana:

| Ajuste | Valor | En diario | En semanal |
|---|---|---|---|
| Longitud (EMA) | 50 | 50 sesiones, 10 semanas (algo más de 2 meses) | 50 semanas, casi 1 año |
| Longitud (Suavizado) | 14 | 14 sesiones, casi 3 semanas | 14 semanas, unos 3 meses |

## Colores y marcas

| Elemento | Color o forma | Qué indica |
|---|---|---|
| EMA | Línea azul | La EMA de 50 velas del cierre |
| Media sobre la EMA | Línea naranja discontinua | La media de suavizado calculada sobre la EMA. Solo con Tipo distinto de «Ninguna» |
| Banda superior y Banda inferior | Líneas naranjas | La media de suavizado más y menos la desviación típica de la EMA por el multiplicador. Solo con «SMA + Bandas de Bollinger» |
| Relleno de bandas | Relleno naranja, transparencia 90 % | El espacio entre las dos bandas. Solo con «SMA + Bandas de Bollinger» |

Los colores van fijos en el código: no hay ajustes de color. No hay más marcas.

## Alertas

Este script no define alertas.

## Marcos temporales

El del gráfico: el script no fuerza ninguno, y las medias cuentan velas del marco en que se carga (ver «Equivalencia en tiempo»).

---

## Tipo de media y comparación con otros scripts

Este script dibuja una EMA (50 por defecto) sobre las velas del gráfico. El suavizado opcional es una segunda media (SMA, EMA, SMMA, WMA o VWMA) calculada sobre la EMA, no sobre el precio; la media base es siempre una EMA.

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
| 0.1.0.0 | 2026-11-21 | Creación para el código legado 0.1.0.0 (nombre GEN72, interfaz en inglés). Archivada |
| 0.2.0.0 | 2026-11-22 | Renombrada a GEN43. Describe el código 0.1.1.0: interfaz en castellano, título nuevo, tooltips, ficha |
| 0.3.0.0 | 2026-11-22 | Script declarado estable y probado en TradingView por Antonio; campos «Probada» y «Validada en conector»; pasa a la carpeta del repo en Drive |
| 0.4.0.0 | 2026-11-25 | Nuevo apartado «Tipo de media y comparación con otros scripts». Script 0.1.2.0. |
| 0.5.0.0 | 2026-12-19 | Alineada con el script 0.2.0.0: la media sobre la EMA pasa a discontinua (serie derivada de la EMA) |
| 0.6.0.0 | 2026-12-20 | Alineada con el script 0.2.1.0: la media sobre la EMA pasa de amarillo a naranja, las bandas y el relleno la acompañan (antes verdes) y la EMA al azul `#2962FF` |
