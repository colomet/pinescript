# [GEN72 Management] Follow-up SMAs 20/50/150 · Guía operativa

Cómo se añade y se ajusta. Qué dice la fuente y cómo se lee, en la guía técnica.

| Campo | Valor |
|---|---|
| Título en TradingView | `[GEN72 Management] Follow-up SMAs 20/50/150` |
| Nombre corto | `GEN72 Follow-up SMAs` |
| Tipo de cálculo | Tendencia |
| Script | Versión 0.1.2.1, estable |
| Probada en TradingView | Sí (Antonio, 22/11/2026: «funciona»; símbolo y marco sin anotar) |
| Validada en conector | No (no intentada) |

---

## Cómo se añade

1. Abre el gráfico del activo, en el marco con el que operes.
2. En Indicadores, busca el título o el nombre corto y añádelo.
3. Se dibujan sobre el precio tres líneas: verde (corta), amarilla (media) y roja (larga). Valen para cualquier marco: se calculan siempre sobre velas semanales.

## Ajustes

Siete ajustes: tres en el grupo «Medias», tres en «Aspecto» y una ficha de solo lectura en «Info». Todos llevan explicación al pasar el ratón (tooltip), salvo los colores y la ficha.

### Medias

| Ajuste | Por defecto | Qué hace | Cuándo tocarlo |
|---|---|---|---|
| SMA corta (velas semanales) | 20 | Velas semanales de la SMA corta (1 a 500). Según la fuente, el precio por debajo marca salida | `[Aportado]`: Goat Academy. Cambiarlo da otra media |
| SMA media (velas semanales) | 50 | Velas semanales de la SMA media (1 a 500). Según la fuente, el cruce al alza del precio confirma entrada | `[Aportado]`: Goat Academy |
| SMA larga (velas semanales) | 150 | Velas semanales de la SMA larga (1 a 1000). Según la fuente, con el precio por debajo no se compra | `[Aportado]`: Goat Academy |

### Aspecto

| Ajuste | Por defecto | Qué hace |
|---|---|---|
| Color SMA corta | Verde | Color de la línea corta |
| Color SMA media | Amarillo | Color de la línea media |
| Color SMA larga | Rojo | Color de la línea larga |

La «Ficha» (grupo Info) es un resumen de solo lectura; no se puede cambiar.

## Equivalencia en tiempo

Son velas semanales, con independencia del marco del gráfico. Con 52 semanas al año:

| Ajuste | Valor | Equivale a |
|---|---|---|
| SMA corta | 20 | 20 semanas, unos 4 meses y medio |
| SMA media | 50 | 50 semanas, casi 1 año |
| SMA larga | 150 | 150 semanas, casi 3 años |

## Colores y marcas

| Elemento | Color | Qué indica |
|---|---|---|
| SMA corta (salida) | Verde | La SMA de 20 velas semanales del cierre |
| SMA media (entrada) | Amarillo | La SMA de 50 velas semanales del cierre |
| SMA larga (filtro de fondo) | Rojo | La SMA de 150 velas semanales del cierre |

No hay más marcas.

## Alertas

Este script no define alertas.

## Marcos temporales

Cualquiera: el marco semanal está fijo en el código. Con el gráfico en un marco menor que el semanal, la media de la semana en curso puede cambiar hasta el cierre de la semana.

---

## Tipo de media y comparación con otros scripts

Este script dibuja tres SMA (20, 50 y 150) calculadas siempre sobre velas semanales, con el gráfico en diario o en semanal: se ven igual. Con el gráfico en un marco menor que el semanal, el valor de la semana en curso puede cambiar hasta que cierre.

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
| 0.1.0.0 | 2026-11-22 | Creación para el código 0.1.1.0 |
| 0.2.0.0 | 2026-11-22 | Script probado por Antonio y declarado estable; sin cambios de contenido |
| 0.3.0.0 | 2026-11-25 | Nuevo apartado «Tipo de media y comparación con otros scripts». Script 0.1.2.0. |
