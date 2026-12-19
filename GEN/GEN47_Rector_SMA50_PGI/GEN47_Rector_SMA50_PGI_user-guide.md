# [GEN47 Trend] Simple moving average: 50 · Guía operativa

Cómo se añade y se ajusta. Qué dice la fuente y cómo se lee, en la guía técnica.

| Campo | Valor |
|---|---|
| Título en TradingView | `[GEN47 Trend] Simple moving average: 50` |
| Nombre corto | `GEN47 SMA 50` |
| Script | Versión 0.1.0.0 (ver control de cambios) |
| Publicación en TradingView | No se publica en la biblioteca pública: reescribe un indicador integrado de TradingView, que sus normas no permiten sin mejoras claras. Solo está en este repositorio |

---

## Cómo se añade

1. Abre el gráfico del activo, en el marco con el que operes.
2. En Indicadores, busca el título o el nombre corto y añádelo.
3. Se dibuja sobre el precio, no en un panel aparte.

## Ajustes

Tres grupos: «Cálculo», «Aspecto» e «Info». Los ajustes de «Cálculo» llevan una explicación al pasar el ratón (tooltip).

| Ajuste | Por defecto | Qué hace | Cuándo tocarlo |
|---|---|---|---|
| Fuente | close (cierre) | Precio con el que se calcula la media | Para calcularla con otro precio (por ejemplo máximo o mínimo) |
| Longitud (velas) | 50 | Velas de la media simple (de 1 a 1000) | Menos velas: la línea sigue más de cerca al precio y da más cruces falsos. Más velas: más lenta y más suave. El periodo 50 es el de la fuente [Por confirmar]. |
| Color / grosor | #2962FF (azul) y grosor 2 | Color y grosor de la línea (grosor de 1 a 4) | A gusto: solo cambia el dibujo |

El grupo «Info» trae un resumen de solo lectura.

## Equivalencia en tiempo

Son velas, no días. Una media de N velas no tiene valor hasta que hay N velas cargadas.

| Marco | 50 velas son |
|---|---|
| 5 minutos | 250 minutos, algo más de 4 horas |
| 1 hora | 50 horas de mercado |
| Diario | 50 sesiones, 10 semanas |
| Semanal | 50 semanas, algo menos de 1 año |

## Colores y marcas

| Elemento | Color o forma | Qué indica |
|---|---|---|
| Línea | Azul, grosor 2 | Media simple de 50 velas |

No hay más marcas.

## Alertas

Este script no define alertas.

## Marcos temporales

Cualquier marco: la media cuenta velas del marco en que se carga, así que al cambiar de marco es otra media.

---

## Control de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1.0.0 | 2026-12-19 | Creación. Describe la versión 0.1.0.0 del script |
