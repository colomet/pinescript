# [GEN45 Trend] MACD · Guía operativa

Cómo se añade y se ajusta. Qué dice la fuente y cómo se lee, en la guía técnica.

| Campo | Valor |
|---|---|
| Título en TradingView | `[GEN45 Trend] MACD` |
| Nombre corto | `GEN45 MACD` |
| Script | Versión 0.1.0.2 (ver control de cambios) |

---

## Cómo se añade

1. Abre el gráfico del activo, en el marco con el que operes.
2. En Indicadores, busca el título o el nombre corto y añádelo.
3. Se dibuja en un panel propio debajo del precio, con línea, señal, histograma y línea cero, a su escala real.

## Ajustes

Dos grupos: «Aspecto» e «Info». No hay ajustes de cálculo: los periodos 12, 26 y 9 van fijos, como en el original.

| Ajuste | Por defecto | Qué hace | Cuándo tocarlo |
|---|---|---|---|
| Color línea MACD | azul | Color de la línea del MACD | A gusto: solo cambia el dibujo |
| Color línea de señal | rojo | Color de la línea de señal | A gusto: solo cambia el dibujo |
| Color histograma sobre cero | verde azulado | Color de las columnas positivas | A gusto: solo cambia el dibujo |
| Color histograma bajo cero | granate | Color de las columnas negativas | A gusto: solo cambia el dibujo |
| Color línea cero | gris | Color de la línea cero. Gris para que se vea en tema claro y oscuro | A gusto: solo cambia el dibujo |

El grupo «Info» trae un resumen de solo lectura.

## Equivalencia en tiempo

Los periodos fijos son velas, no días: 12 y 26 para las dos medias exponenciales y 9 para la señal. En diario, 12 y 26 sesiones son unas 2,5 y 5 semanas; en semanal, 12 y 26 semanas.

## Colores y marcas

| Elemento | Color o forma | Qué indica |
|---|---|---|
| Línea MACD | Línea azul, grosor 2 | Media exponencial de 12 menos la de 26, del cierre. Valor real |
| Línea de señal | Línea roja, grosor 1 | Media exponencial de 9 del MACD |
| Histograma MACD | Columnas verde azulado (sobre cero) y granate (bajo cero) | MACD menos señal |
| Línea cero | Línea gris continua | El cero del MACD |

No dibuja triángulos, círculos ni otras marcas sobre el gráfico. Muestra cuatro decimales en la leyenda, para que se lea el valor en activos de precio bajo.

## Alertas

Este script no define alertas.

## Marcos temporales

El del gráfico: el script no fuerza ninguno.

## Si lo usabas dentro de «[GEN81 Pack] RSI and MACD»

Este script sustituye a la parte MACD de GEN81. Dos diferencias: ya **no hay zoom** (los valores que ves son los reales del MACD) y el panel es solo del MACD. El RSI está en `[GEN64 Diagnostic] RSI`. Los cruces, el signo y las divergencias son los mismos que veías con el zoom.

---

## Control de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1.0.0 | 2026-12-13 | Creación. Sale de partir `[GEN81 Pack] RSI and MACD` (0.1.2.0): queda solo el MACD, sin el factor de zoom y con cuatro decimales. Cálculo igual al de GEN81 |
| 0.1.0.1 | 2026-12-13 | Alineada con el script 0.1.0.1: solo cambia la versión de la tabla inicial; los ajustes y el dibujo no cambian |
| 0.1.0.2 | 2026-12-13 | Alineada con el script 0.1.0.2: la cabecera unifica la procedencia (parámetros de Trullás, código propio); solo cambia la versión de la tabla inicial |
