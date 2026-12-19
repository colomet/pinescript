# [GEN45 Trend] MACD · Guía técnica

Qué es el script, qué dice la fuente y cómo se lee lo que dibuja. La configuración, en la guía operativa.

| Campo | Valor |
|---|---|
| Procedencia | GEN. Parte MACD del script «RSI y MACD Completo» de David Trullás; MACD 12-26-9 y colores por defecto son `[Aportado]` de Trullás, y coinciden con los habituales de Cava. Código propio, escrito desde cero. Las citas de Cava son de *El arte de especular* (EA) |
| Script | Versión 0.3.0.0 (ver control de cambios) |

---

## Qué es

El MACD de la fuente elegida (cierre por defecto) en un panel propio, con línea, señal, histograma de cuatro colores y línea cero, a su escala real. Periodos, fuente y tipo de media (EMA o SMA) son ajustables. Añade, apagados por defecto, marcas de cruce de las dos líneas, marcas de cruce del cero y avisos de divergencia, con seis alertas. La categoría Trend la asignó Claude por delegación de Antonio `[Interpretación]`.

## Qué dice la fuente

- **MACD (EA IV.1, p. 101):** la línea rápida es la diferencia entre dos medias exponenciales del cierre, generalmente de 12 y 26 periodos; la lenta, una media exponencial de 9 de la rápida; el histograma, su diferencia; «según las preferencias de cada persona» pueden usarse otros periodos. [Verificado: texto del libro del proyecto, 17/12/2026]
- **Cero (EA IV.2.1, p. 102):** el cero es el equilibrio; que la línea rápida lo supere es señal de inicio de tendencia alcista y que lo pierda, de bajista; muy significativo en gráficos semanales o mensuales. [Verificado: texto del libro, 17/12/2026]
- **Cruces (EA IV.2.2, p. 103):** que la rápida supere a la lenta desencadena señal de compra y que la corte a la baja, de venta; Cava no recomienda operar solo por los cruces: hay que situarlos en la tendencia dominante y su fortaleza. Con tendencia fuerte al alza (MACD > 0), el cruce a la baja suele marcar un lateral; con tendencia a la baja (MACD < 0), el cruce al alza. El cruce vale más en mensual que en semanal y más en diario que en horario (IV.2.2.1, p. 104). [Verificado: texto del libro, 17/12/2026]
- **Distancia al cero (EA IV.2.2.2, p. 105):** la señal es más fiable cuanto más cerca de cero se produce el cruce; con el MACD bajo cero, los cruces a la baja son más fiables y los cruces al alza anticipan rebotes o laterales. [Verificado: texto del libro, 17/12/2026]
- **Divergencias (EA III.2, pp. 90-92; IV.2.3, p. 109):** hay divergencia cuando el indicador no confirma el movimiento del precio; es condición necesaria y no suficiente, y no desencadena por sí sola una orden. Para el MACD, Cava considera más fiables las señales de cruce si van precedidas de una divergencia, y pide confirmar el giro con otra cosa: cruce de medias, perforación de la línea «2-4» de Elliott o ruptura de un soporte o resistencia significativos. [Verificado: texto del libro, 19/12/2026]
- **MACD y RSI (EA IV.4.1, pp. 132-134):** Cava los solapa sin modificar sus escalas y advierte de que, al ser distinta la del MACD, hace falta cuidado y paciencia. Este script y `[GEN64 Diagnostic] RSI` los separan en dos paneles. [Verificado: texto del libro, 19/12/2026]

**Cifras del script y su origen**

| Cifra | Valor | Origen |
|---|---|---|
| MACD | Medias de 12 y 26 velas del cierre; señal de 9 | Cava, EA IV.1, p. 101 (también de Trullás) |
| Tipo de media | EMA por defecto, SMA opcional | EMA: Cava; SMA: opción del MACD integrado de TradingView `[Aportado]` |
| Colores del histograma y de las líneas | #26A69A, #B2DFDB, #FFCDD2, #EF5350; azul #0094FF y naranja #FF6A00 | `[Aportado]`: script de Trullás |
| Pivotes de divergencia | 5 velas a cada lado; 5 a 60 entre pivotes | `[Aportado]`: valores del RSI integrado de TradingView, como GEN64 |
| Filtro «solo cruces a favor del cero» | Compra con MACD > 0, venta con MACD < 0 | `[Elaboración]`: Cava pide situar el cruce en la tendencia, no da esta regla |

## Qué se ve en el gráfico

| Elemento | Qué es | Cómo leerlo |
|---|---|---|
| Línea azul | Media rápida menos lenta | Sobre cero, la rápida está sobre la lenta (EA IV.2.1, p. 102) |
| Línea naranja discontinua | Media de la línea MACD | Su cruce con la azul es el cruce clásico (EA IV.2.2, p. 103) |
| Columnas | MACD menos señal, en cuatro colores | Verde oscuro: positivo y creciendo; verde claro: positivo y cayendo; rosa: negativo y subiendo; rojo: negativo y cayendo. Que se acorte la columna avisa de pérdida de ímpetu antes del cruce `[Elaboración]` |
| Línea gris | El cero | Equilibrio |
| ▲ verde abajo / ▼ rojo arriba (opcional) | Cruce al alza / a la baja | Señal de compra / venta según Cava, dentro de la tendencia dominante |
| ● mediano en la línea cero (opcional) | Cero superado (verde) o perdido (rojo) | Inicio de tendencia alcista o bajista (EA IV.2.1, p. 102) |
| ● pequeño sobre el MACD (opcional) | Divergencia alcista (verde) o bajista (rojo) | Aviso de pérdida de ímpetu; aparece unas velas después del pivote |

Lenguaje visual común: ▲ verde abajo = posible compra; ▼ rojo arriba = posible venta; ● = aviso con dirección, verde o rojo por lectura; opacidad suave. Diferencia entre los dos círculos: el del cero es mediano y va sobre la línea cero; el de divergencia es pequeño y va sobre el MACD `[Propuesta]`.

## Cómo funciona, paso a paso

1. Calcula la media rápida y la lenta de la fuente (EMA o SMA) y su diferencia: la línea MACD. Con 12-26 y EMA es idéntica a `ta.macd`.
2. Calcula la señal (EMA o SMA de la línea MACD) y el histograma.
3. Detecta cruces con `ta.crossover` y `ta.crossunder`, de las dos líneas y del cero.
4. Con las divergencias activadas, busca pivotes de la línea MACD (`ta.pivotlow` y `ta.pivothigh`, confirmados tras las velas de la derecha) y los compara con el pivote anterior dentro de la distancia permitida: divergencia alcista si el MACD hace un mínimo más alto y el precio uno más bajo; bajista al revés.
5. Dibuja y define las alertas. Las de cruce y cero no dependen de las marcas; las de divergencia, de «Avisar de divergencias».

**Retraso de la divergencia:** el círculo se dibuja en el pivote, pero se conoce tras las velas de la derecha del pivote; la alerta salta entonces.

## Cómo leerlo en situaciones concretas

| Lectura | Significa | Qué no significa |
|---|---|---|
| ▲ con el MACD sobre cero | Cruce al alza a favor de la tendencia (EA IV.2.2, p. 103) | Una orden: Cava no opera solo por cruces |
| ▲ con el MACD bajo cero | Según Cava, rebote o lateral dentro de una tendencia bajista | Inicio de tendencia alcista |
| Cruce muy lejos del cero | Señal menos fiable (EA IV.2.2.2, p. 105) | — |
| Círculo en el cero | El MACD supera o pierde el equilibrio (EA IV.2.1, p. 102) | Una orden; pesa más en semanal y mensual |
| Divergencia | Pérdida de ímpetu del movimiento; Cava la quiere antes de un cruce para fiarse más de él (EA IV.2.3, p. 109) | Cambio de tendencia: es condición necesaria y no suficiente (EA III.2) |

## Cuándo usarlo y cuándo no

- **Sí:** ver el MACD a su escala real, con el cero y los cruces marcados o avisados, en semanal o mensual sobre todo.
- **No:** decidir una entrada con un solo cruce; comparar la cifra del MACD entre activos.
- **Mal uso frecuente** `[Elaboración]`: activar todas las marcas en diario y leerlas como señales: salen muchas y Cava pide situarlas en la tendencia.

## Qué NO dice

- No da órdenes de entrada o salida.
- No calcula el MACD en otro marco (el semanal o el mensual de Cava): es el del gráfico.
- No incluye el RSI: está en `[GEN64 Diagnostic] RSI`.
- El tamaño y la forma de las marcas no se ajustan: límite de `plotshape`.

---

## Marcas de procedencia

Sin marca = regla de Cava con capítulo y página · `[Propuesta]` = cuantificación propia · `[Aportado]` = de terceros · `[Elaboración]` = extensión editorial · `[Hueco declarado]` = la fuente lo tiene y el código no.

## Control de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1.0.0 | 2026-12-13 | Creación. Contrastada con el libro solo la cita EA IV.1, p. 101 |
| 0.2.0.0 | 2026-12-17 | Reescrita para la ampliación: cruces, cero, divergencias, alertas y ajustes. Citas EA IV.1, IV.2.1, IV.2.2, IV.2.2.1, IV.2.2.2, IV.2.3 y IV.4.1 (pp. 101-109 y 132-134) contrastadas con el libro |
| 0.3.0.0 | 2026-12-19 | Alineada con el script 0.3.0.0: la línea de señal pasa a discontinua (serie derivada del MACD) |
