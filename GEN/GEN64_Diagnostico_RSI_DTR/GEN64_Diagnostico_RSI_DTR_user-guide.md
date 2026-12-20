# [GEN64 Diagnostic] RSI · Guía operativa

Cómo se añade y se ajusta. Qué dice la fuente y cómo se lee, en la guía técnica.

| Campo | Valor |
|---|---|
| Título en TradingView | `[GEN64 Diagnostic] RSI` |
| Nombre corto | `GEN64 RSI` |
| Tipo de cálculo | Oscilador |
| Script | Versión 0.3.3.0 (ver control de cambios) |

---

## Cómo se añade

1. Abre el gráfico del activo, en el marco con el que operes.
2. En Indicadores, busca el título o el nombre corto y añádelo.
3. Se dibuja en un panel propio debajo del precio, con el aspecto del script de Trullás: el RSI (verde, 14 velas) y su nivel clave (40, gris punteado). Todo lo demás (niveles de 70 y 30, media de suavizado, bandas, rellenos y divergencias) viene apagado y se activa en los ajustes.

## Ajustes

Seis grupos: «RSI», «Niveles», «Suavizado», «Divergencias», «Aspecto» e «Info». Los ajustes llevan una explicación al pasar el ratón (tooltip).

### Grupo «RSI»

| Ajuste | Por defecto | Qué hace | Cuándo tocarlo |
|---|---|---|---|
| Periodo RSI (velas) | 14 | Velas con las que se calcula el RSI (de 1 a 500). Menos velas, más nervioso; más velas, más suave | `[Aportado]`: 14 es el periodo de Trullás y uno de los tres de Cava (7, 9 o 14). Con 7 o 9 los extremos llegan antes: revisa los niveles de sobrecompra y sobreventa |
| Fuente RSI | Cierre | Precio con el que se calcula el RSI | Casi nunca. Las divergencias comparan siempre con el mínimo y el máximo de la vela |
| Nivel clave RSI | 40 | Dibuja una línea horizontal en ese valor (de 0 a 100). Solo se dibuja: el script no da señal al cruzarla | `[Aportado]`: 40 es el nivel de Trullás. Cambiarlo solo mueve la línea |

### Grupo «Niveles»

| Ajuste | Por defecto | Qué hace | Cuándo tocarlo |
|---|---|---|---|
| Dibujar sobrecompra y sobreventa | No | Muestra las líneas discontinuas de los dos niveles | Actívalo para ver las zonas. Aunque estén ocultas, los niveles fijan los degradados y el filtro de divergencias |
| Nivel de sobrecompra | 70 | Valor de la línea de arriba | Con 14 velas Cava usa 70. En tendencia alcista clara algunos usan 80 para arriba y 40 para abajo |
| Nivel de sobreventa | 30 | Valor de la línea de abajo | Debe quedar por debajo del de sobrecompra |
| Dibujar línea media (50) | No | Línea en el 50 | Para el RSI mensual: por encima del 50, tendencia alcista; por debajo, bajista (Cava) |

### Grupo «Suavizado»

| Ajuste | Por defecto | Qué hace | Cuándo tocarlo |
|---|---|---|---|
| Tipo de media | Ninguno | Media del RSI: Ninguno, SMA, SMA + Bandas de Bollinger, EMA, SMMA (RMA), WMA o VWMA | Por defecto, «Ninguno»: solo el RSI. Al elegir una, la longitud por defecto es 14. VWMA solo en activos con volumen: sin volumen se dibuja la SMA y sale un aviso en la esquina inferior derecha del panel |
| Longitud de la media (velas) | 14 | Velas de la media. 14 velas: casi 3 semanas en diario, unos 3 meses en semanal | Más velas, media más lenta y menos cruces con el RSI |
| Desviaciones de las bandas | 2,0 | Solo con «SMA + Bandas de Bollinger»: anchura de las bandas alrededor de la media | Más desviaciones, bandas más anchas |

### Grupo «Divergencias» (apagadas por defecto)

| Ajuste | Por defecto | Qué hace | Cuándo tocarlo |
|---|---|---|---|
| Avisar de divergencias | No | Activa el cálculo, los círculos y las alertas | Actívalo en diario o semanal. En marcos cortos salen muchas |
| Velas a la izquierda del pivote | 5 | Velas anteriores que debe superar un mínimo o máximo del RSI para ser pivote | Más velas, menos pivotes y más fiables |
| Velas a la derecha del pivote | 5 | Velas posteriores que confirman el pivote. **El aviso llega con ese retraso**: con 5, cinco velas después del pivote (cinco sesiones en diario) | Menos velas, aviso más rápido pero con más pivotes falsos |
| Velas mínimas entre pivotes | 5 | Distancia mínima entre el pivote nuevo y el anterior | Evita comparar pivotes pegados |
| Velas máximas entre pivotes | 60 | Distancia máxima entre pivotes. 60 velas: unos 3 meses en diario | Pivotes muy separados dejan de ser una divergencia útil |
| Solo en zona extrema | No | Exige que el primer pivote esté en sobreventa (alcista) o sobrecompra (bajista) | Actívalo para tener menos avisos y más cerca de lo que Cava considera más fiable |

### Grupo «Aspecto»

| Ajuste | Por defecto | Qué hace |
|---|---|---|
| Color línea RSI | Verde | Color de la línea del RSI |
| Color media y bandas | Azul | Color de la media de suavizado y de las bandas |
| Rellenar entre sobrecompra y sobreventa | No | Sombrea la zona intermedia. Solo adorno |
| Rellenar zonas extremas con degradado | No | Colorea el RSI cuando entra en las zonas extremas. Solo adorno |
| Color zonas extremas | Naranja | Naranja = aviso sin dirección: una zona extrema no es compra ni venta |
| Color divergencia alcista / bajista | Verde / rojo suaves | Color y opacidad de los círculos. Sube la opacidad en el selector si quieres verlos más marcados |

El grupo «Info» trae un resumen de solo lectura. El color y el estilo de las líneas de nivel (gris; punteada la clave, discontinuas la sobrecompra y la sobreventa, continua la media) van fijos: no son un ajuste.

## Equivalencia en tiempo

Son velas, no días. Con 5 sesiones por semana:

| Ajuste | Valor | En diario | En semanal |
|---|---|---|---|
| Periodo RSI (velas) | 14 | 14 sesiones, casi 3 semanas | 14 semanas, unos 3 meses |
| Longitud de la media (velas) | 14 | 14 sesiones, casi 3 semanas | 14 semanas, unos 3 meses |
| Velas a la derecha del pivote | 5 | El aviso llega 5 sesiones (una semana) después del pivote | 5 semanas después |
| Velas máximas entre pivotes | 60 | 60 sesiones, unos 3 meses | 60 semanas, algo más de un año |

## Colores y marcas

| Elemento | Color o forma | Qué indica |
|---|---|---|
| RSI | Línea verde, grosor 2 | El RSI, de 0 a 100 |
| Nivel clave RSI | Línea gris punteada | El valor del ajuste (40 por defecto) |
| Sobrecompra y sobreventa | Líneas grises discontinuas | Referencias fijas; no dan señal |
| Línea media (50) | Línea gris continua | Referencia fija; no da señal |
| Media del RSI | Línea azul discontinua | La media elegida (solo si eliges una) |
| Bandas de Bollinger del RSI | Líneas y banda azules | Solo con «SMA + Bandas de Bollinger» |
| ● verde, sobre el RSI | Círculo suave | Divergencia alcista: aviso, no orden de compra |
| ● rojo, sobre el RSI | Círculo suave | Divergencia bajista: aviso, no orden de venta |

El círculo se dibuja en el pivote donde empieza la divergencia, que queda varias velas a la izquierda de la última vela (tantas como «Velas a la derecha del pivote»). No dibuja triángulos: no emite señales de compra ni de venta.

## Alertas

Dos alertas, que solo saltan con «Avisar de divergencias» activado:

| Alerta | Cuándo salta |
|---|---|
| `GEN64 RSI · divergencia alcista` | En la vela en que se confirma la divergencia alcista, no en la del pivote |
| `GEN64 RSI · divergencia bajista` | En la vela en que se confirma la divergencia bajista, no en la del pivote |

Para crearlas: botón de alertas, condición «[GEN64 Diagnostic] RSI» y una de las dos alertas. Recomendación `[Interpretación]`: «una vez por cierre de vela», para que no salte con una vela a medias que luego cambia. Si cambias algún ajuste del script, la alerta se recrea. No hay alerta de cruce del nivel clave ni de entrada en zonas extremas.

## Marcos temporales

El del gráfico: el script no fuerza ninguno.

## Si lo usabas dentro de «[GEN81 Pack] RSI and MACD»

Este script sustituye a la parte RSI de GEN81. El MACD está en `[GEN45 Trend] MACD`. Si quieres verlos juntos, añade los dos al gráfico: cada uno va en su panel y a su escala. Desde la 0.2.0.0 el aspecto por defecto es el mismo que el de la 0.1.x y el del script de Trullás; lo nuevo se activa a mano.

## Si lo comparas con el RSI integrado de TradingView

El RSI integrado ya trae el suavizado, las bandas de Bollinger y las divergencias. Este script hace lo mismo con los ajustes y textos en castellano, agrupados, con los niveles de Cava, el color de zonas extremas como aviso, el filtro «solo en zona extrema» y las alertas en castellano. Las alertas y los círculos son de nuestro lenguaje visual (● para avisos, sin triángulos). Para el uso diario da igual cuál uses: elige el que te resulte más cómodo. La explicación de por qué este script no se publica en TradingView está en la guía técnica.

---

## Control de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1.0.0 | 2026-12-13 | Creación. Sale de partir `[GEN81 Pack] RSI and MACD` (0.1.2.0): queda solo el RSI. Ajustes y cálculo iguales a los de GEN81 |
| 0.1.0.1 | 2026-12-13 | Alineada con el script 0.1.0.1: solo cambia la versión de la tabla inicial; los ajustes y el dibujo no cambian |
| 0.1.0.2 | 2026-12-13 | Alineada con el script 0.1.0.2: la cabecera unifica la procedencia (parámetros de Trullás, código propio); solo cambia la versión de la tabla inicial |
| 0.2.0.0 | 2026-12-17 | Reescrita para el script 0.2.0.0: añade los grupos «Niveles», «Suavizado» y «Divergencias», los rellenos, las dos alertas y la fuente del RSI; todo lo nuevo apagado por defecto (aspecto igual al de la 0.1.x) |
| 0.3.0.0 | 2026-12-19 | Alineada con el script 0.3.0.0: el estilo de las líneas de nivel pasa a la norma de trazo (clave punteada, sobrecompra y sobreventa discontinuas, media continua); la media del RSI pasa a discontinua |
| 0.4.0.0 | 2026-12-20 | Alineada con el script 0.3.1.0: el degradado de las zonas extremas pasa al naranja de aviso `#EF6C00`; el RSI mantiene su verde (`#4CAF50`, el de `color.green`) escrito en hex |
| 0.5.0.0 | 2026-12-20 | Alineada con el script 0.3.2.0: el texto de la tabla pasa a Diminuto (estándar de tablas; antes Pequeño). |
| 0.6.0.0 | 2026-12-20 | Alineada con el script 0.3.3.0: el texto de la tabla queda en Pequeño (estándar de tablas). |
