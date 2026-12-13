# [GEN64 Diagnostic] RSI · Guía operativa

Cómo se añade y se ajusta. Qué dice la fuente y cómo se lee, en la guía técnica.

| Campo | Valor |
|---|---|
| Título en TradingView | `[GEN64 Diagnostic] RSI` |
| Nombre corto | `GEN64 RSI` |
| Script | Versión 0.1.0.2 (ver control de cambios) |

---

## Cómo se añade

1. Abre el gráfico del activo, en el marco con el que operes.
2. En Indicadores, busca el título o el nombre corto y añádelo.
3. Se dibuja en un panel propio debajo del precio, solo con el RSI y su nivel clave.

## Ajustes

Tres grupos: «RSI», «Aspecto» e «Info». Los ajustes del RSI llevan una explicación al pasar el ratón (tooltip).

| Ajuste | Por defecto | Qué hace | Cuándo tocarlo |
|---|---|---|---|
| Periodo RSI (velas) | 14 | Velas con las que se calcula el RSI (de 1 a 500). Menos velas, más nervioso; más velas, más suave | `[Aportado]`: 14 es el periodo de Trullás. Cambiarlo da otro RSI, no el suyo |
| Nivel clave RSI | 40 | Dibuja una línea horizontal en ese valor del RSI (de 0 a 100). Solo se dibuja: el script no da señal al cruzarla | `[Aportado]`: 40 es el nivel de Trullás. Cambiarlo solo mueve la línea de referencia |
| Color línea RSI | verde | Color de la línea del RSI | A gusto: solo cambia el dibujo |

El grupo «Info» trae un resumen de solo lectura. El color de la línea del nivel clave (gris, discontinua) va fijo: no es un ajuste.

## Equivalencia en tiempo

Son velas, no días. Con 5 sesiones por semana:

| Ajuste | Valor | En diario | En semanal |
|---|---|---|---|
| Periodo RSI (velas) | 14 | 14 sesiones, casi 3 semanas | 14 semanas, unos 3 meses |

## Colores y marcas

| Elemento | Color o forma | Qué indica |
|---|---|---|
| RSI | Línea verde, grosor 2 | El RSI del cierre, de 0 a 100 |
| Nivel clave RSI | Línea gris discontinua | El valor del ajuste (40 por defecto) |

No dibuja triángulos, círculos ni otras marcas sobre el gráfico.

## Alertas

Este script no define alertas.

## Marcos temporales

El del gráfico: el script no fuerza ninguno.

## Si lo usabas dentro de «[GEN81 Pack] RSI and MACD»

Este script sustituye a la parte RSI de GEN81. El MACD está en `[GEN45 Trend] MACD`. Si quieres verlos juntos, añade los dos al gráfico: cada uno va en su panel y a su escala. Los ajustes del RSI y sus valores por defecto son los mismos que en GEN81.

---

## Control de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1.0.0 | 2026-12-13 | Creación. Sale de partir `[GEN81 Pack] RSI and MACD` (0.1.2.0): queda solo el RSI. Ajustes y cálculo iguales a los de GEN81 |
| 0.1.0.1 | 2026-12-13 | Alineada con el script 0.1.0.1: solo cambia la versión de la tabla inicial; los ajustes y el dibujo no cambian |
| 0.1.0.2 | 2026-12-13 | Alineada con el script 0.1.0.2: la cabecera unifica la procedencia (parámetros de Trullás, código propio); solo cambia la versión de la tabla inicial |
