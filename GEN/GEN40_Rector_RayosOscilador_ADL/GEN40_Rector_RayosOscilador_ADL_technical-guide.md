# [GEN40 Trend] Oscillator Trendlines · Guía técnica

Qué es, de dónde sale y cómo se lee. Cómo se ajusta, en la guía operativa.

| Campo | Valor |
|---|---|
| Código y familia | GEN40 · Rector («¿hay tendencia y hacia dónde?») |
| Procedencia | GEN: las fórmulas del RSI y del CCI son de uso general; la búsqueda de rectas sobre ellos es `[Propuesta]` |
| Script | Versión 0.1.0.0 |
| Pine | v6 · indicador en panel propio |
| Tipo de cálculo | Oscilador, Seguidor de tendencia |

---

## Qué es

Un RSI (o CCI) con rectas de tendencia trazadas automáticamente sobre sus pivotes: un soporte creciente y una resistencia decreciente. Sirve para ver el momento en que el oscilador sale de ese estrechamiento, que suele adelantarse a la ruptura en el precio `[Interpretación]`.

## Qué dice la fuente

Cava, *El arte de especular*, describe el CCI en el capítulo VII (pp. 185-187) y traza rectas directrices sobre el precio con apoyo del RSI. No traza rectas sobre el propio oscilador [Verificado: búsqueda en el texto del proyecto, 20/12/2026]. Las rectas sobre el oscilador y todas las cifras son `[Propuesta]`. La página de Cava sobre directrices con RSI `[Por confirmar]`.

## Qué se ve en el gráfico

| Elemento | Qué es | Cómo leerlo |
|---|---|---|
| Línea azul | RSI o CCI | Posición respecto a los niveles |
| Soporte y resistencia | Rectas sobre los pivotes del oscilador | Estrechamiento = triángulo del oscilador |
| ◆ | Toques | Más toques, más peso |
| ▲ / ▼ | Rotura de la resistencia / pérdida del soporte | Aviso, no señal |
| Etiqueta | Estado y vértice | Resumen de la última vela |

## Cómo funciona, paso a paso

1. Calcula el RSI (`ta.rsi`) o el CCI (`ta.cci`, hlc3) con la longitud elegida.
2. Detecta pivotes del oscilador.
3. Busca, entre combinaciones de pivotes, la recta más larga (o con más toques) dentro de la tolerancia en puntos, con perforaciones leves permitidas.
4. Marca ▲ si el oscilador cruza por encima de la resistencia y ▼ si cruza por debajo del soporte, con la recta conocida en esa vela, separación mínima y un aviso por recta.
5. Calcula el vértice con el cruce de las dos rectas y lo oculta si queda lejos.

## Cómo leerlo en situaciones concretas

1. **▲ con el precio aún bajo su directriz:** el oscilador se adelanta; confirma con GEN49.
2. **▼ con el precio sobre su soporte:** debilidad del impulso; no es rotura de precio.
3. **Vértice cercano:** el estrechamiento se resuelve pronto, sin decir hacia dónde.
4. **Sin rectas:** no hay pivotes que cumplan los mínimos.

## Cuándo usarlo y cuándo no

- **Sí:** diario o semanal, junto a GEN49, en activos con tendencias definidas.
- **No:** como señal única, ni con poco histórico.

## Qué NO dice

No predice la dirección de la ruptura. Una recta sobre un oscilador es una ayuda visual con parámetros propios, no una regla de Cava. Las rectas cambian al llegar pivotes nuevos.

## Detalles de cálculo

- Los `ta.*` se calculan fuera de condiciones.
- Tolerancia en puntos del oscilador, no en porcentaje.
- Máximo 10 líneas y 200 etiquetas.
- Sin validar en TradingView a fecha 2026-12-20 `[Por confirmar]`.

---

## Marcas de procedencia

`[Propuesta]` = cuantificación propia · `[Interpretación]` = razonamiento propio · `[Por confirmar]` = sin comprobar.

## Control de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1.0.0 | 2026-12-20 | Creación. Describe el script 0.1.0.0 |
