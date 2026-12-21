# [GEN49 Trend] Price Trendlines · Guía técnica

Qué es, de dónde sale y cómo se lee. Cómo se ajusta, en la guía operativa.

| Campo | Valor |
|---|---|
| Código y familia | GEN49 · Rector («¿hay tendencia y hacia dónde?») |
| Procedencia | GEN: Cava traza rectas directrices a mano; la búsqueda automática y todas las cifras son `[Propuesta]` |
| Script | Versión 0.2.0.0 |
| Pine | v6 · indicador sobre el precio (`overlay=true`) |
| Tipo de cálculo | Seguidor de tendencia |

---

## Qué es

Un trazador automático de rectas de tendencia sobre el precio. Dibuja cinco:

- **Soporte actual**: recta creciente que une mínimos, la más larga que cumple las condiciones.
- **Resistencia actual**: recta por máximos, con la pendiente que elijas.
- **Soporte y resistencia desde el origen**: las mismas, pero obligadas a nacer en los primeros pivotes grandes del histórico, como las que se trazan a mano desde el principio.
- **Directriz bajista**: del máximo más alto de la ventana hasta ahora.

Soporte y directriz cierran un triángulo; la etiqueta dice si el precio está dentro y dónde se cruzan (vértice).

## Qué dice la fuente

Cava, *El arte de especular*, usa rectas directrices y su ruptura como señal de cambio de tendencia. La búsqueda automática de la recta más larga con tolerancia y perforaciones permitidas no es de Cava `[Propuesta]`. La página exacta del libro sobre directrices con RSI `[Por confirmar]`. El script que sirvió de idea cita Trend Lines v2 de LonesomeTheBlue (TradingView, código abierto según su página; texto de la licencia no visto) `[Por confirmar]`.

## Qué se ve en el gráfico

| Elemento | Qué es | Cómo leerlo |
|---|---|---|
| Soporte actual (cian) | Mínimos crecientes recientes | Perderlo avisa con ▼ |
| Soporte desde el origen (azul) | Mínimos crecientes desde el principio | Suele estar más abajo; es el suelo de la tendencia larga |
| Resistencia actual (magenta) y desde el origen (marrón) | Máximos | Techo del movimiento |
| Directriz (naranja) | Bajista, desde el máximo más alto | Cruzarla al alza avisa con ▲ |
| ◆ | Toque | Cuantos más toques, más peso tiene la recta |
| Tabla de estado | Precios, triángulo, vértice | Resumen de la última vela, en el lado elegido |

## Cómo funciona, paso a paso

1. Detecta pivotes de máximos y mínimos con la fuerza elegida.
2. Prueba combinaciones de pivotes (de tres en tres) y se queda con la recta que cumple: toques mínimos, tolerancia, perforaciones leves y, si se pide, que ningún cierre la traspase.
3. Entre las válidas elige la más larga (primer a último toque) o la de más toques.
4. Las rectas largas usan pivotes de fuerza 20 y obligan a que el primer toque sea uno de los primeros N pivotes; se recalculan una vez por vela en la última barra.
5. La directriz parte del pivote de máximo más alto de la ventana y busca la recta bajista que más toques tiene.
6. Las marcas ▲▼ son cambio de estado con la recta conocida en esa vela (sin mirar al futuro), con una vela mínima de separación y un único aviso por recta.
7. El vértice es el cruce del soporte de referencia y la directriz; se oculta si queda a más velas de las indicadas.
8. Cada recta usa sus propios toques mínimos, tolerancia, perforaciones y criterio. En el modo «Solo las largas» no se calculan las rectas actuales y el soporte de referencia pasa a ser el largo, que solo se calcula en la última vela: sus marcas ▼ no se dibujan en el histórico.

## Cómo leerlo en situaciones concretas

1. **Precio entre soporte y directriz, vértice cerca:** triángulo a punto de resolverse; no dice hacia dónde.
2. **▲ tras un triángulo:** el cierre supera la directriz bajista.
3. **▼:** el cierre pierde el soporte actual; en el modo «Solo las largas», el de origen.
4. **Dos soportes cercanos:** la tendencia larga y la reciente coinciden.
5. **Recta que cambia entre velas:** es normal; al llegar un pivote nuevo la mejor recta puede ser otra.

## Cuándo usarlo y cuándo no

- **Sí:** en diario o semanal, en activos con tendencias claras y buen histórico.
- **No:** en marcos de minutos, con poco histórico, ni como sustituto de trazar y juzgar la recta tú.

## Qué NO dice

No predice la dirección de la ruptura. Una recta no tiene por qué sostener el precio. Los parámetros (tolerancias, pivotes, ventanas) son propios y no están optimizados para tu activo. Las rectas pueden cambiar al llegar velas nuevas (repintan por diseño, hasta que el pivote se confirma).

## Detalles de cálculo

- Escala log manual: Pine no detecta la escala del eje.
- Cada recta lleva su estado; un aviso por recta hasta que cambie.
- Máximo 30 líneas y 450 etiquetas en pantalla; hasta 5000 velas hacia atrás.
- Sin validar en TradingView a fecha 2026-12-20 `[Por confirmar]`.

---

## Marcas de procedencia

`[Propuesta]` = cuantificación propia · `[Por confirmar]` = sin comprobar.

## Control de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1.0.0 | 2026-12-20 | Creación. Describe el script 0.1.0.0 |
| 0.2.0.0 | 2026-12-21 | Ajustes por recta, modo «Solo las largas», tabla de estado. Describe el script 0.2.0.0 |
