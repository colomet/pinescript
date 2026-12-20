# [GEN63 Diagnostic] Bollinger bands · Guía operativa

Cómo se añade y se ajusta. Qué dice la fuente y cómo se lee, en la guía técnica.

| Campo | Valor |
|---|---|
| Título en TradingView | `[GEN63 Diagnostic] Bollinger bands` |
| Nombre corto | `GEN63 Bollinger` |
| Tipo de cálculo | Volatilidad |
| Script | Versión 0.2.1.0 del script; esta guía describe esa versión |

---

## Cómo se añade

1. Pine Editor › script nuevo › pegar el archivo `.pine` completo › Guardar.
2. Añadir al gráfico: queda sobre el precio (no en panel).
3. Crear las alertas desde la lista del indicador (ver más abajo).

## Ajustes

| Ajuste | Por defecto | Qué hace | Cuándo tocarlo |
|---|---|---|---|
| Fuente | Cierre | Precio con el que se calculan las bandas | Casi nunca |
| Período (velas) | 20 | Velas de la media y de la desviación | Menos velas: más salidas y más ruido. Más velas: menos salidas |
| Desviaciones | 2,0 | Anchura de las bandas | Más desviaciones: bandas más anchas y menos salidas |
| Tipo de media | SMA | SMA (habitual) o EMA | Solo si se quiere una media que reaccione antes |
| Mostrar salidas de banda | Sí | Marca la primera vela con el cierre fuera de la banda | Para quitar ruido |
| Mostrar regresos a la banda | Sí | Marca la vela en que el cierre vuelve a entrar | Para quitar ruido |
| Forma de las marcas | Rellena | Rellena: círculo y triángulo sólidos. Contorno: ○ y △ / ▽ como texto | Si las marcas tapan la vela. El aspecto del contorno depende de la fuente de TradingView |
| Color de cada marca (4) | Rojo y verde, opacidad 40 % (salida) y 60 % (regreso) | Color y opacidad de salida y regreso, arriba y abajo | Para subir o bajar la visibilidad (selector de color › opacidad) |

## Equivalencia en tiempo

| Ajuste | Valor | En diario | En semanal |
|---|---|---|---|
| Período | 20 velas | Unas 4 semanas | 20 semanas |

## Colores y marcas

| Elemento | Color o forma | Qué indica |
|---|---|---|
| Círculo rojo sobre la vela | Rojo suave | El cierre sale por la banda superior (sobrecompra) |
| Círculo verde bajo la vela | Verde suave | El cierre sale por la banda inferior (sobreventa) |
| Triángulo rojo hacia abajo | Rojo | El cierre vuelve a entrar bajo la banda superior |
| Triángulo verde hacia arriba | Verde | El cierre vuelve a entrar sobre la banda inferior |
| Banda azul y relleno | Azul | Banda superior, inferior y media |

Una marca no es orden de compra ni de venta: en tendencia el precio puede seguir pegado a la banda.

## Alertas

Se alerta el cambio, no el estado. Cuatro, con el nombre que sale en la lista del indicador:

1. `GEN63 Bollinger · salida sobre la banda superior`
2. `GEN63 Bollinger · salida bajo la banda inferior`
3. `GEN63 Bollinger · regreso bajo la banda superior`
4. `GEN63 Bollinger · regreso sobre la banda inferior`

Si se cambia de versión del script, las alertas ya creadas hay que recrearlas.

## Marcos temporales

Se calcula sobre el símbolo y el marco del gráfico. El período son velas, no tiempo: al cambiar de marco, las bandas cambian de duración.

---

## Control de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1.0.0 | 2026-12-13 | Creación. Describe la versión 0.2.0.0 del script |
| 0.2.0.0 | 2026-12-20 | Alineada con el script 0.2.1.0: las bandas y su relleno pasan al azul `#2962FF` |
