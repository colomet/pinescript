# [GEN45 Trend] MACD · Guía técnica

Qué es el script, qué dice la fuente y cómo se lee lo que dibuja. La configuración, en la guía operativa.

| Campo | Valor |
|---|---|
| Procedencia | GEN. Parte MACD del script «RSI y MACD Completo» de David Trullás; según la cabecera, el código es propio y de Trullás solo vienen los parámetros; el cálculo es el integrado de TradingView, igual que en el original (ninguna línea de código coincide con el original) `[Verificado: comparación de líneas, 13/12/2026]`. MACD 12-26-9 es `[Aportado]`, de Trullás. Las citas de Cava son de *El arte de especular* (EA). Publicación: bloqueada en la biblioteca pública de TradingView (N87 y N106) mientras solo reescriba un indicador integrado |
| Script | Versión 0.1.0.2 (ver control de cambios) |

---

## Qué es

El MACD del cierre en un panel propio debajo del precio, con línea, señal, histograma y línea cero, a su escala real. La categoría Trend («¿hay tendencia y hacia dónde?») la asignó Claude por delegación de Antonio `[Interpretación]`: en Cava el MACD mensual y semanal define la tendencia (EA I.5.3, p. 37). No emite señales ni alertas. Es la mitad MACD de `[GEN81 Pack] RSI and MACD`; allí se multiplicaba por un factor de 30 para verlo junto al RSI, y al partir el script ese factor deja de hacer falta.

## Qué dice la fuente

Según la cabecera del script, el MACD 12-26-9 es de Trullás y ninguna fuente lo fija aquí `[Aportado]`. Coincide con Cava; eso no hace de este script una regla suya.

- **MACD (EA IV.1, p. 101):** la línea rápida es la diferencia entre dos medias exponenciales del cierre, generalmente de 12 y 26 períodos; la lenta, una media exponencial de 9 períodos de la rápida; el histograma, la diferencia entre las dos. [Verificado: texto del libro, 13/12/2026]
- **Cero y cruces (EA IV.2.1, p. 102; IV.2.2, p. 103; IV.2.2.2, p. 105):** el cero es el equilibrio; que la rápida lo supere es señal de inicio de tendencia alcista, y que lo pierda, de bajista, muy significativo en semanal o mensual. El cruce de la rápida sobre la lenta es señal de compra, y a la baja, de venta; Cava no recomienda operar solo por los cruces, sino dentro de la tendencia dominante. La señal es más fiable cuanto más cerca de cero se produce el cruce. [Verificado: texto del libro, 13/12/2026]
- **Divergencias (EA III.2.1-III.2.2, pp. 90-92; IV.2.3, p. 109):** hay divergencia cuando el indicador no confirma el movimiento del precio; es condición necesaria y no suficiente para el cambio de tendencia. El script no las marca. [Verificado: III.2.1-III.2.2, pp. 90-92, e IV.2.3, p. 109, texto del libro, 13/12/2026]
- **MACD y RSI en un mismo panel (EA IV.4.1, pp. 132-134):** Cava los solapa sin modificar sus escalas y advierte de que, al ser distinta la del MACD, hace falta cuidado (p. 134). Este script y `[GEN64 Diagnostic] RSI` los separan en dos paneles. [Verificado: IV.4.1, pp. 132 y 134, texto del libro, 13/12/2026]

**Cifras del script y su origen**

| Cifra | Valor | Origen |
|---|---|---|
| MACD | Medias exponenciales de 12 y 26 velas del cierre; señal de 9 | `[Aportado]`: de Trullás. Son los habituales de Cava (EA IV.1, p. 101) |
| Cero del MACD | 0 | Equilibrio del MACD (EA IV.2.1, p. 102) |
| Decimales de la leyenda | 4 | Del script: solo cambia cómo se muestra el valor, no el cálculo |

## Qué se ve en el gráfico

| Elemento | Qué es | Cómo leerlo |
|---|---|---|
| Línea azul (Línea MACD) | Media exponencial de 12 menos media exponencial de 26 del cierre | Sobre cero, la media rápida está sobre la lenta; bajo cero, al revés |
| Línea roja (Línea de señal) | Media exponencial de 9 de la línea MACD | Su cruce con la azul es el cruce clásico del MACD (EA IV.2.2, p. 103) |
| Columnas (Histograma MACD) | Línea MACD menos señal; verde azulado sobre cero y granate bajo cero | Cambia de signo en el cruce de las dos líneas (EA IV.1, p. 101) |
| Línea gris continua (Línea cero) | El cero del MACD | Equilibrio (EA IV.2.1, p. 102) |

Los colores son los que trae por defecto; se cambian en el grupo «Aspecto».

## Cómo funciona, paso a paso

1. Calcula el MACD del cierre con 12, 26 y 9: línea, señal e histograma (el MACD estándar de Pine, `ta.macd`).
2. Dibuja el histograma en columnas, la línea MACD, la línea de señal y la línea cero, sin multiplicar por ningún factor.
3. No compara las líneas entre sí y no emite señales ni alertas.

**Sin zoom, el valor es el real.** Como el MACD crece con el precio del activo, su cifra no sirve para comparar entre activos de precio distinto; los cruces, el signo y las divergencias sí son comparables `[Elaboración]`.

## Cómo leerlo en situaciones concretas

| Lectura | Significa | Qué no significa |
|---|---|---|
| La línea azul cruza la roja | El cruce clásico del MACD: la rápida supera a la lenta (compra) o la pierde (venta) (EA IV.2.2, p. 103). Más fiable cuanto más cerca del cero | Una entrada: Cava no recomienda operar solo por los cruces, y el script no marca el cruce |
| Las columnas cambian de color | El histograma cambió de signo: la azul acaba de cruzar la roja | Un aviso aparte: es el mismo cruce |
| La línea azul cruza la gris continua (el cero) | La rápida supera o pierde el equilibrio: señal de inicio de tendencia alcista o bajista (EA IV.2.1, p. 102) | Una señal del script: no la marca |
| Precio y MACD no se acompañan en dos máximos o dos mínimos seguidos | Divergencia: el movimiento pierde fuerza (EA IV.2.3, p. 109) | Un cambio de tendencia: es condición necesaria y no suficiente. El script no la marca |

## Cuándo usarlo y cuándo no

- **Sí:** para ver el MACD del activo y marco a su escala real, con el cero, y mirar a ojo cruces y divergencias.
- **No:** para decidir una entrada con un solo cruce; para comparar la cifra del MACD entre activos; para recibir alertas.
- **Mal uso frecuente** `[Elaboración]`: tomar los parámetros 12-26-9 por reglas exclusivas de Cava, cuando aquí son de Trullás aunque coincidan con los habituales de Cava.

## Qué NO dice

- No da entradas ni salidas, y no define alertas.
- No marca los cruces del MACD ni las divergencias.
- No calcula el MACD en otro marco (el semanal o el mensual de Cava): es el del gráfico.
- No mide la volatilidad.

---

## Marcas de procedencia

Sin marca = regla de Cava con capítulo y página · `[Propuesta]` = cuantificación propia · `[Aportado]` = de terceros · `[Elaboración]` = extensión editorial · `[Hueco declarado]` = la fuente lo tiene y el código no.

## Control de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1.0.0 | 2026-12-13 | Creación. Sale de partir la guía técnica de GEN81 (0.3.0.0). Citas contrastadas con el libro el 13/12/2026: EA IV.1 (p. 101), IV.2.1 (p. 102), IV.2.2 (p. 103), IV.2.2.2 (p. 105), IV.2.3 (p. 109) y IV.4.1 (pp. 132-134). No contrastadas: EA III.2, pp. 90-92, y la página de EA 1.5.3 |
| 0.1.0.1 | 2026-12-13 | Contrasta con el libro las dos citas que quedaban: EA I.5.3 (p. 37, definición de tendencia con el MACD mensual y semanal) y EA III.2.1-III.2.2 (pp. 90-92, divergencia como condición necesaria y no suficiente). Quita las dos marcas de «sin contrastar» |
| 0.1.0.2 | 2026-12-13 | Alineada con el script 0.1.0.1: la cabecera dice que el código es propio y de Trullás solo vienen los parámetros; ajusta la fila Procedencia y la versión del script de la tabla inicial |
| 0.1.0.3 | 2026-12-13 | Alineada con el script 0.1.0.2: la cabecera unifica la procedencia (parámetros de Trullás, código propio); ajusta la fila Procedencia |
| 0.1.0.4 | 2026-12-13 | Procedencia: añade el aviso de publicación (N87 y N106) |
