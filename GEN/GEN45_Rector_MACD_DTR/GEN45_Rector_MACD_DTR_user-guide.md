# [GEN45 Trend] MACD · Guía operativa

Cómo se añade y se ajusta. Qué dice la fuente y cómo se lee, en la guía técnica.

| Campo | Valor |
|---|---|
| Título en TradingView | `[GEN45 Trend] MACD` |
| Nombre corto | `GEN45 MACD` |
| Tipo de cálculo | Tendencia + Oscilador |
| Script | Versión 0.3.0.0 (ver control de cambios) |

---

## Cómo se añade

1. Abre el gráfico del activo, en el marco con el que operes.
2. En Indicadores, busca el título o el nombre corto y añádelo.
3. Se dibuja en un panel propio debajo del precio: línea, señal, histograma de cuatro colores y línea cero, a su escala real. Las marcas y los avisos vienen apagados.

## Ajustes

Seis grupos: «MACD», «Cruces y cero», «Divergencias», «Aspecto» e «Info».

| Ajuste | Por defecto | Qué hace | Cuándo tocarlo |
|---|---|---|---|
| Fuente | Cierre | Precio con el que se calcula | Rara vez |
| Media rápida (velas) | 12 | Velas de la media rápida | Para otros marcos o activos; debe ser menor que la lenta |
| Media lenta (velas) | 26 | Velas de la media lenta | Igual que la anterior |
| Señal (velas) | 9 | Velas de la media del MACD | Menos velas, más cruces |
| Tipo de media del MACD | EMA | EMA o SMA para rápida y lenta | Con SMA reacciona más despacio |
| Tipo de media de la señal | EMA | EMA o SMA para la señal | Igual |
| Marcar cruces MACD / señal | Apagado | ▲ verde abajo y ▼ rojo arriba en los cruces | Para ver los cruces sin mirar a ojo |
| Solo cruces a favor del cero | Apagado | Solo marca el cruce al alza sobre cero y el cruce a la baja bajo cero | Para quitar ruido; afecta también a las alertas de cruce |
| Marcar cruce del cero | Apagado | Círculo verde o rojo en la línea cero cuando el MACD la supera o la pierde | Útil en semanal y mensual |
| Avisar de divergencias | Apagado | Calcula divergencias regulares y activa sus alertas | Para buscar giros |
| Dibujar los círculos de divergencia | Activo | Muestra u oculta los círculos (con el aviso activado) | Desmárcalo si solo quieres la alerta |
| Velas a izquierda y derecha del pivote | 5 y 5 | Qué cuenta como pivote; las de la derecha retrasan el aviso | Menos velas, aviso más rápido y más falsos pivotes |
| Velas mínimas y máximas entre pivotes | 5 y 60 | Distancia entre los dos pivotes comparados | Pivotes más separados dejan de ser útiles |

**Grupo «Aspecto» (solo cambia el dibujo):** color de la línea MACD, de la señal y de la línea cero; los cuatro colores del histograma; color y opacidad del cruce al alza, del cruce a la baja, de los círculos verdes (cero superado y divergencia alcista) y de los rojos (cero perdido y divergencia bajista). Los mismos elementos se ajustan también en Ajustes > Estilo.

**Qué no se puede ajustar (límite de Pine):** el tamaño de las marcas (▲▼ y círculos) está fijo en el código, porque `plotshape` no admite el tamaño como ajuste; la forma tampoco. Sí se ajustan color, opacidad y si se dibujan. La opacidad se cambia en el selector de color del propio ajuste.

El grupo «Info» trae un resumen de solo lectura.

## Equivalencia en tiempo

Los periodos son velas, no días: con 12 y 26, en diario unas 2,5 y 5 semanas; en semanal, 12 y 26 semanas.

## Colores y marcas

| Elemento | Color o forma | Qué indica |
|---|---|---|
| Línea MACD | Línea azul, grosor 2 | Media rápida menos lenta. Valor real |
| Línea de señal | Línea naranja discontinua, grosor 1 | Media del MACD |
| Histograma | Verde oscuro / verde claro / rosa / rojo | Positivo y creciendo / positivo y cayendo / negativo y subiendo / negativo y cayendo |
| Línea cero | Gris continua | Equilibrio del MACD |
| ▲ verde (abajo) | Triángulo, opacidad suave | Cruce al alza MACD sobre señal (opcional) |
| ▼ rojo (arriba) | Triángulo, opacidad suave | Cruce a la baja (opcional) |
| ● verde o rojo en la línea cero | Círculo mediano | MACD supera o pierde el cero (opcional) |
| ● verde o rojo sobre el MACD | Círculo pequeño | Divergencia alcista o bajista, dibujada en el pivote (opcional) |

Los cruces y el cero no son órdenes: Cava pide situarlos en la tendencia dominante. La divergencia es condición necesaria y no suficiente.

## Alertas

Seis alertas, que se eligen al crear la alerta sobre el indicador (condición «GEN45 MACD · …»): cruce al alza, cruce a la baja, cero superado, cero perdido, divergencia alcista y divergencia bajista.

- Las de cruce y cero saltan aunque las marcas estén apagadas. El filtro «Solo cruces a favor del cero» afecta a las de cruce.
- Las de divergencia solo saltan con «Avisar de divergencias» activado, y con el retraso de las velas de la derecha del pivote.

## Marcos temporales

El del gráfico: el script no fuerza ninguno. Cava da más peso a cruces y cero en semanal y mensual.

## Si lo usabas dentro de «[GEN81 Pack] RSI and MACD»

Este script sustituye a la parte MACD de GEN81, sin zoom y con los valores reales. El RSI está en `[GEN64 Diagnostic] RSI`. El aspecto por defecto cambia respecto a la 0.1.0.x: el histograma es de cuatro colores y las líneas son azul y naranja.

---

## Control de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1.0.0 | 2026-12-13 | Creación al partir `[GEN81 Pack] RSI and MACD`: solo MACD, sin zoom, cuatro decimales |
| 0.2.0.0 | 2026-12-17 | Fuente, periodos y tipo de media ajustables; histograma de cuatro colores; marcas opcionales de cruce y de cero; divergencias opcionales; seis alertas; colores y opacidad ajustables en «Aspecto» |
| 0.3.0.0 | 2026-12-19 | Alineada con el script 0.3.0.0: la línea de señal pasa a discontinua (serie derivada del MACD) |
