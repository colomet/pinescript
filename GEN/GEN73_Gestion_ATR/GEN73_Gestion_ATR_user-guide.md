# [GEN73 Management] ATR · Guía operativa

Cómo se añade y se ajusta. Qué dice la fuente y cómo se lee, en la guía técnica.

| Campo | Valor |
|---|---|
| Título en TradingView | `[GEN73 Management] ATR` |
| Nombre corto | `GEN73 ATR` |
| Script | Versión 0.3.0.0 (ver control de cambios) |
| Tipo de cálculo | Volatilidad |

---

## Cómo se añade

1. Abre el gráfico del activo, en el marco con el que operes.
2. En Indicadores, busca el título o el nombre corto y añádelo.
3. Se dibuja en un panel aparte, debajo del precio.

## Ajustes

Cinco grupos: «Modo de visualización», «Línea de múltiplo», «Parámetros ATR», «Estilos y colores» e «Info». Los ajustes que cambian el valor llevan una explicación al pasar el ratón (tooltip).

| Ajuste | Por defecto | Qué hace | Cuándo tocarlo |
|---|---|---|---|
| Mostrar | Ambas | «Ambas»: ATR en precio y ATR en %. «Solo ATR»: solo el de precio. «Solo ATR %»: solo el porcentaje | «Solo ATR» para márgenes y stops en unidades de precio; «Solo ATR %» para comparar activos. Con «Ambas» comparten escala y la de menor valor puede quedar aplastada |
| Mostrar panel informativo | No | Tabla resumen arriba a la derecha con el modo y los valores de la última vela | Actívalo si quieres los valores en una tabla. Solo dibujo |
| Tamaño de texto | Pequeño | Tamaño de la letra de la tabla: Diminuto, Pequeño o Normal | Estándar de los Pine: Pequeño. Solo dibujo |
| Línea de múltiplo | Además de lo elegido | «Además»: se ven las series de «Mostrar» y su línea k. «En lugar»: se ve solo la línea k de las series elegidas. «No mostrar»: sin línea k | «En lugar» para leer el stop sin la serie base; «No mostrar» para volver a la 0.1.1.0 |
| Unidad | Múltiplo del ATR | «Múltiplo del ATR»: k × ATR. «Sigma del ATR»: ATR + k × desviación típica del ATR | Ver «Múltiplo o sigma» más abajo |
| Líneas de múltiplo (1 a 3) | 1 | Cuántas líneas k se dibujan: 1 (k1), 2 (k1 y k2) o 3 (k1, k2 y k3). Solo cuentan si «Línea de múltiplo» no es «No mostrar» | Sube a 2 o 3 para ver varios márgenes a la vez (por ejemplo, un stop corto y uno largo) |
| k1 (veces) | 1,5 | Línea 1: cuántas veces el ATR (o cuántas sigmas), de 0,1 a 50 | `[Aportado]`: 1,5 por defecto (elección de Antonio); Cava da 2, el doble del rango verdadero, para validar un escape (p. 203) y no da múltiplo para stops. Prueba 1,5 a 3 |
| k2 (veces) | 2 | Línea 2 (con 2 o 3 líneas) | `[Aportado]`: 2, el doble del ATR |
| k3 (veces) | 3 | Línea 3 (con 3 líneas) | `[Aportado]`: 3 (elección de Antonio) |
| Sigma: velas | 14 | Velas con las que se mide la desviación típica del ATR (de 2 a 500) | Solo con la unidad «Sigma» |
| Longitud (velas) | 14 | Velas con las que se suaviza el True Range (de 1 a 500) | `[Aportado]`: 14 es el valor habitual del ATR, no de Cava. Más velas, más lento y estable |
| Suavizado | RMA | Media aplicada al True Range: RMA, SMA, EMA o WMA | RMA es la del ATR clásico y la del ATR nativo de TradingView. Las otras reaccionan algo más rápido |
| ATR: color | #0097A7 (cian) | Color de la línea del ATR en precio | A gusto: solo cambia el dibujo |
| ATR %: color | #D500F9 (magenta) | Color de la línea del ATR en % | A gusto: solo cambia el dibujo |

Junto al título, en el gráfico, solo se ven la longitud y los k de las líneas activas (por ejemplo «GEN73 ATR 14 1.5 2 3»); los demás ajustes no se repiten ahí.

El grupo «Info» trae un resumen de solo lectura, que no se puede cambiar.

## Línea de múltiplo: múltiplo o sigma

- **Múltiplo del ATR (por defecto).** k × ATR. Con k1 = 1,5 y ATR 13,66 la línea marca 20,49 (con k2 = 2, 27,32; con k3 = 3, 40,98): es la distancia a la que pondrías el stop respecto al precio de referencia (cierre, máximo de entrada…). La línea no es un precio: se suma o se resta tú al nivel que elijas.
- **Sigma del ATR.** ATR + k × σ, donde σ es la desviación típica del propio ATR en las «Sigma: velas» últimas velas. Mide cuánto debe subir el ATR sobre su nivel normal para considerarlo anormalmente alto (k = 2: unas dos desviaciones). Sirve para detectar volatilidad extrema, **no** para dimensionar un stop.
- La diferencia: el múltiplo escala el ATR; la sigma lo compara con su propia variación. Para ver stops, usa «Múltiplo del ATR».
- Las líneas 2 y 3 usan las mismas unidades y los mismos modos («Además», «En lugar», «No mostrar») que la 1. Las tres son discontinuas y del color de su serie: se distinguen por orden (con los k por defecto, de menor a mayor) y por el panel, que rotula cada una.
- Con «Solo ATR» la línea k va en precio; con «Solo ATR %», en porcentaje; con «Ambas», las dos (comparten escala y la de menor valor puede aplastarse).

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
| Línea k ATR (k2, k3) | Discontinua fina, cian (el mismo color que el ATR) | k veces el ATR en unidades de precio: la distancia del stop. «Línea k ATR» es la 1; «Línea k2 ATR» y «Línea k3 ATR» son la 2 y la 3 |
| Línea k ATR % (k2, k3) | Discontinua fina, magenta (el mismo color que el ATR %) | Esa misma distancia en porcentaje del cierre |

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
| 0.2.0.0 | 2026-12-20 | Nueva línea de k veces el ATR (o ATR + k sigmas), además de las series o en su lugar; nuevo grupo «Línea de múltiplo» y dos filas en el panel. Describe el script 0.2.0.0 |
| 0.2.1.0 | 2026-12-20 | El script vuelve de GEN75 a GEN73 (el otro GEN73, CanalFiboATR, no existe): solo cambian el número, el título y el nombre corto. Describe el script 0.2.1.0 |
| 0.2.2.0 | 2026-12-20 | El valor por defecto de k pasa de 2 a 1,5 (pedido de Antonio). Describe el script 0.2.2.0 |
| 0.2.3.0 | 2026-12-20 | El panel pasa a letra Diminuto (estándar de tablas) con el ajuste «Tamaño de texto». Describe el script 0.2.3.0 |
| 0.2.4.0 | 2026-12-20 | El tamaño de texto por defecto del panel pasa a Pequeño. Describe el script 0.2.4.0 |
| 0.3.0.0 | 2026-12-21 | Panel informativo desactivado por defecto y valores de los ajustes ocultos en la línea de estado del gráfico. Hasta tres líneas de k veces el ATR: ajuste «Líneas de múltiplo (1 a 3)», k1 = 1,5, k2 = 2 y k3 = 3; el panel crece a 9 filas. Describe el script 0.3.0.0 |
