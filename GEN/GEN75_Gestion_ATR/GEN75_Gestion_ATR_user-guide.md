# [GEN75 Management] ATR · Guía operativa

Cómo se añade y se ajusta. Qué dice la fuente y cómo se lee, en la guía técnica.

| Campo | Valor |
|---|---|
| Título en TradingView | `[GEN75 Management] ATR` |
| Nombre corto | `GEN75 ATR` |
| Script | Versión 0.1.1.0 (ver control de cambios) |
| Tipo de cálculo | Volatilidad |

---

## Cómo se añade

1. Abre el gráfico del activo, en el marco con el que operes.
2. En Indicadores, busca el título o el nombre corto y añádelo.
3. Se dibuja en un panel aparte, debajo del precio.

## Ajustes

Cuatro grupos: «Modo de visualización», «Parámetros ATR», «Estilos y colores» e «Info». Los ajustes que cambian el valor llevan una explicación al pasar el ratón (tooltip).

| Ajuste | Por defecto | Qué hace | Cuándo tocarlo |
|---|---|---|---|
| Mostrar | Ambas | «Ambas»: ATR en precio y ATR en %. «Solo ATR»: solo el de precio. «Solo ATR %»: solo el porcentaje | «Solo ATR» para márgenes y stops en unidades de precio; «Solo ATR %» para comparar activos. Con «Ambas» comparten escala y la de menor valor puede quedar aplastada |
| Mostrar panel informativo | Sí | Tabla resumen arriba a la derecha con el modo y los valores de la última vela | Quítalo si estorba. Solo dibujo |
| Longitud (velas) | 14 | Velas con las que se suaviza el True Range (de 1 a 500) | `[Aportado]`: 14 es el valor habitual del ATR, no de Cava. Más velas, más lento y estable |
| Suavizado | RMA | Media aplicada al True Range: RMA, SMA, EMA o WMA | RMA es la del ATR clásico y la del ATR nativo de TradingView. Las otras reaccionan algo más rápido |
| ATR: color | #0097A7 (cian) | Color de la línea del ATR en precio | A gusto: solo cambia el dibujo |
| ATR %: color | #D500F9 (magenta) | Color de la línea del ATR en % | A gusto: solo cambia el dibujo |

El grupo «Info» trae un resumen de solo lectura, que no se puede cambiar.

## Equivalencia en tiempo

Son velas, no días. Con 5 sesiones por semana:

| Ajuste | Valor | En diario | En semanal |
|---|---|---|---|
| Longitud (velas) | 14 | 14 sesiones, unas 3 semanas | 14 semanas, unos 3 meses |

El ATR no tiene valor hasta que hay velas suficientes cargadas: con menos de la longitud elegida, la línea no se dibuja o es poco fiable.

## Colores y marcas

| Elemento | Color o forma | Qué indica |
|---|---|---|
| ATR | Línea continua gruesa, cian | Volatilidad media en unidades de precio |
| ATR % | Línea continua fina, magenta, con el símbolo % | Volatilidad media en porcentaje del cierre |

No hay marcas. Los colores se cambian en «Estilos y colores». Ni el rojo ni el verde se usan: están reservados a lecturas de compra y venta.

## Alertas

Este script no define alertas.

## Marcos temporales

El del gráfico. Cambiar de marco cambia el ATR: es la volatilidad de las velas de ese marco, no una cifra única del activo.

---

## Control de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1.0.0 | 2026-12-19 | Creación. Describe el script 0.1.0.0 |
| 0.1.1.0 | 2026-12-19 | El script pasa de GEN73 a GEN75 (el número 73 lo ocupa otro script). Describe el script 0.1.1.0 |
