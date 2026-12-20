# [GEN48 Trend] Price distance to 50-week SMA · Guía operativa

Cómo se añade y se ajusta. Qué dice la fuente y cómo se lee, en la guía técnica.

| Campo | Valor |
|---|---|
| Título en TradingView | `[GEN48 Trend] Price distance to 50-week SMA` |
| Nombre corto | `GEN48 Dist SMA 50W` |
| Script | Versión 0.1.1.0 (ver control de cambios) |
| Publicación en TradingView | No se publica en la biblioteca pública: reescribe un indicador integrado de TradingView, que sus normas no permiten sin mejoras claras. Solo está en este repositorio |

---

## Cómo se añade

1. Abre el gráfico del activo, en el marco con el que operes.
2. En Indicadores, busca el título o el nombre corto y añádelo.
3. Se dibuja en un panel aparte, con una línea cero continua.

## Ajustes

Tres grupos: «Cálculo», «Aspecto» e «Info». Los ajustes de «Cálculo» llevan una explicación al pasar el ratón (tooltip).

| Ajuste | Por defecto | Qué hace | Cuándo tocarlo |
|---|---|---|---|
| Media (semanas) | 50 | Semanas de la media simple (de 1 a 500) | Para medir la distancia a otra media semanal. 50 es el periodo de la fuente [Por confirmar] |
| Unidad | Porcentaje | «Porcentaje»: diferencia dividida por la media, por 100. «Precio»: diferencia en unidades de precio | «Porcentaje» para comparar entre activos y épocas; «Precio» para ver cuántos puntos o dólares hay hasta la media. `[Propuesta]` |
| Semana | En curso | «En curso»: la media incluye la semana abierta. «Cerrada»: usa la última semana ya cerrada | «Cerrada» si no quieres que la línea se mueva durante la semana; va una semana por detrás. Solo afecta en marcos menores que el semanal |
| Color / grosor | #2962FF (azul) y grosor 2 | Color y grosor de la línea (grosor de 1 a 4) | A gusto: solo cambia el dibujo |

El grupo «Info» trae un resumen de solo lectura.

## Equivalencia en tiempo

La media son semanas, no velas del gráfico: con 50 semanas hacen falta unos 11 meses de histórico cargado (con menos no se dibuja). La distancia se calcula en cada vela del gráfico con el cierre de esa vela.

| Marco del gráfico | Qué se ve |
|---|---|
| Intradía | La distancia del cierre de cada vela a la media de las últimas 50 semanas. Cambia vela a vela |
| Diario | La distancia del cierre del día a la media semanal |
| Semanal | La distancia del cierre semanal a la media de 50 semanas |
| Mensual o mayor | No aplica: no dibuja y muestra un aviso naranja en la última vela |

## Colores y marcas

| Elemento | Color o forma | Qué indica |
|---|---|---|
| Diferencia | Línea azul, grosor 2 | Cierre menos media de 50 semanas, en % o en precio |
| Cero | Línea gris continua | Cierre igual a la media. Por encima: cierre sobre la media; por debajo: bajo ella |
| Aviso | Etiqueta naranja en la última vela | El marco es mayor que el semanal: el script no aplica |

## Alertas

Este script no define alertas.

## Marcos temporales

Cualquier marco igual o menor que el semanal. En uno mayor no dibuja.

---

## Control de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1.0.0 | 2026-12-19 | Creación. Describe la versión 0.1.0.0 del script |
| 0.2.0.0 | 2026-12-20 | Alineada con el script 0.1.1.0: la etiqueta de aviso pasa al naranja de aviso `#EF6C00` |
