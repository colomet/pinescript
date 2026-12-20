# [GEN64 Diagnostic] RSI · Guía técnica

Qué es el script, qué dice la fuente y cómo se lee lo que dibuja. La configuración, en la guía operativa.

| Campo | Valor |
|---|---|
| Procedencia | GEN. Parte RSI del script «RSI y MACD Completo» de David Trullás: de él vienen el periodo 14 y el nivel clave 40 (`[Aportado]`); el código es propio y ninguna línea coincide con el original `[Verificado: comparación de líneas, 13/12/2026]`. Desde la 0.2.0.0, el suavizado, las bandas de Bollinger y las divergencias siguen la idea del RSI integrado de TradingView (sus parámetros por defecto y sus tipos de media, `[Aportado]`), con código escrito desde cero, sin copiar el de TradingView `[Por confirmar: sin comparación línea a línea]`. Las citas de Cava son de *El arte de especular* (EA). Publicación: bloqueada en la biblioteca pública de TradingView (N87 y N106), y más ahora que el RSI integrado ya trae todo lo que hace este script |
| Script | Versión 0.3.3.0 (ver control de cambios) |

---

## Qué es

El RSI en un panel propio debajo del precio (categoría Diagnostic: «¿cuándo entro?»), con un nivel clave (40 por defecto) y cuatro añadidos opcionales: líneas de sobrecompra y sobreventa (70 y 30) y línea media (50); una media de suavizado del RSI, con bandas de Bollinger si se elige; rellenos de zona; y avisos de divergencia entre el precio y el RSI, apagados por defecto. Las divergencias son avisos: no emite triángulos de compra ni de venta. Es la mitad RSI de `[GEN81 Pack] RSI and MACD`, partido en dos porque el RSI va de 0 a 100 y el MACD tiene valores pequeños.

**Por qué se ha ampliado y por qué así.** Antonio pidió (17/12/2026) añadir todo lo que trae el RSI integrado de TradingView, y quedarse con lo propio: ajustes agrupados y en castellano, tooltips con la equivalencia en tiempo, ficha, lenguaje visual común (● para avisos) y la cabecera con fuente. Por eso no es una copia: las opciones del integrado se han reescrito con nuestro formato y se han ajustado a lo que dice Cava (niveles 70 y 30, eje 50, divergencias en zona extrema). El RSI y el cálculo siguen siendo `ta.rsi` de TradingView; sale el mismo valor que el RSI manual de Wilder `[Verificado: conector, SPY diario, 17/12/2026, diferencia 0 en las últimas barras]`.

## Qué dice la fuente

Según la cabecera del script, el RSI de 14 velas y el nivel 40 son de Trullás y ninguna fuente los fija aquí `[Aportado]`. Lo que sigue son coincidencias con Cava; no hacen de este script una regla suya.

- **RSI (EA VI.2, p. 166):** se suele trabajar con 7, 9 o 14 períodos; con 14, los niveles habituales de sobrecompra y sobreventa son 70 y 30. En una clara tendencia alcista, algunos especuladores usan 80 y 40. Las señales son más fiables en zona de sobrecompra o sobreventa. `[Verificado: texto del libro, 13/12/2026]`
- **El nivel 40 (EA VI.5, p. 168; VI.6, p. 176):** Cava describe un sistema con el RSI diario que cae bajo 40 y lo recupera, con el MACD semanal sobre cero (p. 168), y dice que en tendencias alcistas el RSI diario puede bajar de 50 pero difícilmente pierde el 40 (p. 176). `[Verificado: texto del libro, 13/12/2026]`
- **El eje 50 (EA VI.6, p. 174):** el RSI mensual por encima o por debajo de 50 marca la tendencia. `[Verificado: texto del libro, 13/12/2026]`
- **Divergencias (EA VI.4, pp. 166-167):** son la señal más fiable y frecuente del RSI, por encima de las pautas y de los niveles de sobrecompra y sobreventa; aún más fiables en zona extrema (por encima de 70 o por debajo de 30). Cava describe la divergencia alcista así: con el RSI por debajo de 30, no hace un nuevo mínimo, supera el máximo inmediato anterior y el precio había hecho mínimos decrecientes; es más fiable si el primer suelo está por debajo de 30 y el segundo por encima. La bajista, a la inversa con el 70. `[Verificado: texto del libro, 17/12/2026]`
- **Divergencias en general (EA III.2, pp. 90-92):** son condición necesaria pero no suficiente para el agotamiento de la tendencia; no se puede desencadenar una orden de compra o de venta por ver una divergencia, que solo se desencadena por los movimientos del precio (p. 91). Alcista: mínimos decrecientes del precio y crecientes del indicador. Bajista: máximos crecientes del precio y decrecientes del indicador (pp. 91-92). `[Verificado: texto del libro, 17/12/2026]`
- **Lo que Cava no dice:** nada de un RSI suavizado con una media, ni de bandas de Bollinger sobre el RSI. Sus bandas de Bollinger están en el ratio put/call (pp. 64-65), en el Rydex (p. 72) y sobre el precio en mercado lateral (p. 220). `[Verificado: páginas de Bollinger, 13/12/2026; en el texto del libro no aparece el RSI suavizado con una media, búsqueda del 17/12/2026]` Suavizado y bandas sobre el RSI son `[Aportado]` por el RSI integrado de TradingView.

**Cifras del script y su origen**

| Cifra | Valor | Origen |
|---|---|---|
| Periodo del RSI | 14 velas | `[Aportado]`: de Trullás. Es uno de los tres que cita Cava: 7, 9 o 14 (EA VI.2, p. 166) |
| Nivel clave del RSI | 40 | `[Aportado]`: de Trullás. Coincide con la sobreventa de Cava en tendencia alcista (EA VI.2, p. 166) |
| Sobrecompra y sobreventa | 70 y 30 | Cava, con 14 periodos (EA VI.2, p. 166) |
| Línea media | 50 | Cava: eje del RSI mensual (EA VI.6, p. 174) |
| Longitud de la media y de las bandas | 14 velas | `[Aportado]`: valor por defecto del RSI integrado de TradingView |
| Tipo de media al activarla | SMA | `[Aportado]`: el del RSI integrado de TradingView. Por defecto no hay media («Ninguno»), como en el script de Trullás |
| Desviaciones de las bandas | 2,0 | `[Aportado]`: el del RSI integrado de TradingView (Cava usa 2 para el put/call, p. 64, no para el RSI) |
| Pivote | 5 velas a la izquierda y 5 a la derecha | `[Aportado]`: el del RSI integrado de TradingView |
| Distancia entre pivotes | de 5 a 60 velas | `[Aportado]`: el del RSI integrado de TradingView |
| Filtro «solo en zona extrema» | Apagado | `[Elaboración]` a partir de EA VI.4, p. 167 |
| Color naranja de las zonas extremas | `#FFA000` | Convención visual del lote: aviso sin dirección |
| Límites de los ajustes | Periodo de 1 a 500 velas; niveles de 0 a 100; pivotes de 1 a 50 velas | Del script |

## Qué se ve en el gráfico

| Elemento | Qué es | Cómo leerlo |
|---|---|---|
| Línea verde (RSI) | El RSI, de 0 a 100 (14 velas por defecto) | Sube con las subidas recientes y baja con las caídas |
| Línea gris punteada (Nivel clave RSI) | Línea horizontal en el valor del ajuste (40 por defecto) | Referencia fija: cruzarla no da señal en el script |
| Líneas grises discontinuas (opcionales) y línea media continua | Sobrecompra (70), sobreventa (30) y línea media (50), apagadas por defecto | Referencias fijas; en tendencia fuerte el RSI se queda en la zona sin que sea señal de giro |
| Línea azul discontinua (opcional) | Media del RSI (SMA de 14 al activarla) | Muestra la tendencia del RSI con menos ruido; su cruce con el RSI no es una señal de Cava |
| Banda azul | Bandas de Bollinger del RSI (solo con «SMA + Bandas de Bollinger») | Cuánto se separa el RSI de su media en desviaciones típicas |
| ● verde sobre el RSI | Divergencia alcista | El precio hizo un mínimo más bajo y el RSI uno más alto; aviso, no orden |
| ● rojo sobre el RSI | Divergencia bajista | El precio hizo un máximo más alto y el RSI uno más bajo; aviso, no orden |
| Degradado naranja (opcional) | Zonas extremas | Solo adorno |
| Texto «VWMA sin volumen…» | Aviso en la esquina inferior derecha | Elegida la VWMA en un activo sin volumen: se dibuja la SMA |

Los colores son los que trae por defecto; se cambian en el grupo «Aspecto».

## Cómo funciona, paso a paso

1. Calcula el RSI de la fuente elegida (el cierre) con el periodo del ajuste, con el RSI estándar de Pine (`ta.rsi`).
2. Dibuja la línea del RSI y el nivel clave y, si se activan, las líneas de 70, 30 y 50.
3. Si se elige una media, la calcula sobre el RSI (SMA, EMA, SMMA o RMA, WMA o VWMA) y, con «SMA + Bandas de Bollinger», las bandas: la SMA más y menos las desviaciones típicas del RSI multiplicadas por el ajuste. Si se elige VWMA y el activo no tiene volumen, la VWMA no existe y se usa la SMA con un aviso.
4. Con las divergencias activadas, busca pivotes del RSI (un mínimo o máximo que supera a las velas de su izquierda y de su derecha). Como hay que esperar las velas de la derecha, el pivote se conoce con ese retraso. En cada pivote compara con el pivote anterior del mismo tipo: **alcista** si el RSI hace un mínimo más alto y el precio (el mínimo de esa vela) uno más bajo; **bajista** si el RSI hace un máximo más bajo y el precio (el máximo de esa vela) uno más alto. Solo cuenta si la distancia entre pivotes está entre el mínimo y el máximo de velas. Con «solo en zona extrema», además el primer pivote debe estar en sobreventa (alcista) o sobrecompra (bajista).
5. Dibuja el círculo en el pivote, varias velas atrás, y lanza la alerta en la vela de confirmación.

## Cómo leerlo en situaciones concretas

| Lectura | Significa | Qué no significa |
|---|---|---|
| El RSI cruza el nivel clave | El RSI pasa de un lado a otro de la línea (40 por defecto) | Una señal del script: solo dibuja la línea |
| El RSI llega a 70 o a 30 | Sobrecompra o sobreventa; las señales del RSI son más fiables en esas zonas (EA VI.2, p. 166) | Una orden de salida: en una tendencia fuerte el RSI llega rápido a un extremo y se queda (EA VI.4, p. 167) |
| Círculo verde o rojo | Divergencia: el movimiento pierde fuerza (EA III.2, p. 91) | Un cambio de tendencia ni una orden: es condición necesaria y no suficiente; el precio manda (EA III.2, p. 91). Y el aviso llega con retraso |
| El RSI se separa de la media o toca una banda | El RSI está lejos de su media de las últimas velas | Una señal de Cava: ni la media ni las bandas sobre el RSI están en su obra |
| El RSI cruza su media | Cambio de dirección del RSI respecto a su media | Una señal de Cava; con la media más rápida (EMA o WMA) cruza antes y con más ruido |

## Cuándo usarlo y cuándo no (recomendaciones)

Las recomendaciones de esta guía son `[Interpretación]` salvo donde cita a Cava.

- **Divergencias, mejor en diario y semanal.** En marcos cortos salen muchas y con 5 velas de retraso el movimiento ya se ha hecho. Con «solo en zona extrema» salen menos y se acercan a lo que Cava llama más fiable (EA VI.4, p. 167).
- **Divergencia como aviso, no como entrada.** Cava lo dice dos veces: la divergencia es necesaria pero no suficiente, y las órdenes se desencadenan por los movimientos del precio (EA III.2, p. 91). Combínala con lo que diga el régimen y la tendencia (otros scripts del lote), no con otro oscilador del mismo tipo.
- **Media del RSI:** la SMA es la que trae el integrado; la EMA y la WMA reaccionan antes y con más ruido; la SMMA (RMA) es la más lenta, la que usa Wilder dentro del RSI. Sirve para ver si el RSI lleva rumbo ascendente o descendente.
- **Bandas de Bollinger sobre el RSI: úsalas solo como contexto** de cuánto se aleja el RSI de su media. No están en Cava ni en Trullás. Para Bollinger sobre el precio, está `[GEN63 Diagnostic] Bollinger bands`: es otro script y otra lectura (Cava, VIII, p. 220).
- **VWMA:** solo en activos con volumen real. En índices y en el VIX no existe y el script dibuja la SMA con un aviso: no es un fallo.
- **Rellenos y degradado: solo adorno.** No añaden información.
- **No usar** el cruce del nivel 40, el de la media o la entrada en zona extrema como entrada o salida: el script no los marca y Cava advierte contra cancelar posiciones por llegar a un extremo en una tendencia fuerte (EA VI.4, p. 167). Para alertas de esas cosas haría falta definir una señal: pendiente (M1).
- **Mal uso frecuente** `[Elaboración]`: tomar las líneas de 70 y 30 por señales del script; tomar el 14, el 40, la media de 14 o las bandas de 2,0 por reglas de Cava; fiarse del círculo sin contar las velas de retraso.

## Qué NO dice

- No da entradas ni salidas. Solo avisa de divergencias, y solo si se activa.
- No marca los cruces del nivel clave, ni los de la media, ni la entrada en zonas extremas.
- **Detecta divergencias por pivotes, no con la definición estricta de Cava.** Cava exige, para la alcista, que el RSI esté por debajo de 30, no haga nuevo mínimo y supere el máximo inmediato anterior (EA VI.4, p. 167). El script solo compara dos mínimos consecutivos del RSI con dos del precio. Por eso salen más avisos que con la definición de Cava; «solo en zona extrema» los acerca, sin igualarla `[Interpretación]`.
- **Solo divergencias regulares**, sin las ocultas, y entre el precio y el RSI.
- **Retraso inherente.** El pivote se conoce las velas de «Velas a la derecha del pivote» después, así que el círculo aparece tarde y cae atrás. En tiempo real una divergencia puede aparecer en una vela sin cerrar y desaparecer si la vela cambia: por eso la alerta, «una vez por cierre de vela».
- No aplica el sistema de Cava del nivel 40 (EA VI.5, p. 168), que usa también el MACD semanal.
- No mide la tendencia ni la volatilidad del precio.

## Por qué no se publica en TradingView

TradingView no admite publicar en su biblioteca pública un script que solo reescribe uno de sus indicadores integrados sin mejoras claras (N87 y N106 de las normas del proyecto; fuente leída en extracto, `[Por confirmar]`; sin comprobar si aplica a scripts privados). El RSI integrado ya trae el suavizado, las bandas de Bollinger y las divergencias, así que lo que añade este script (castellano, grupos, niveles de Cava, filtro de zona extrema, color de aviso y alertas) es de formato y no de función. Decide Antonio (P-26). El repositorio de GitHub y el uso privado no cambian. Según Antonio, TradingView tampoco deja copiar y pegar sus indicadores `[Por confirmar]`: por eso el código está escrito desde cero y no se ha pegado el integrado.

---

## Marcas de procedencia

Sin marca = regla de Cava con capítulo y página · `[Propuesta]` = cuantificación propia · `[Aportado]` = de terceros · `[Elaboración]` = extensión editorial · `[Hueco declarado]` = la fuente lo tiene y el código no.

## Control de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1.0.0 | 2026-12-13 | Creación. Sale de partir la guía técnica de GEN81 (0.3.0.0). Citas contrastadas con el libro el 13/12/2026: EA VI.2 (p. 166), VI.4 (pp. 166-167), VI.5 (p. 168) y VI.6 (p. 176). No contrastada: EA VI.6, p. 174 (eje 50) |
| 0.1.0.1 | 2026-12-13 | Contrasta con el libro EA VI.6, p. 174: el RSI mensual por encima o por debajo de 50 marca la tendencia (el eje 50, no el 70 ni el 30). Quita la marca «No contrastada» |
| 0.1.0.2 | 2026-12-13 | Alineada con el script 0.1.0.1: la cabecera dice que el código es propio y de Trullás solo vienen los parámetros; ajusta la fila Procedencia y la versión del script de la tabla inicial |
| 0.1.0.3 | 2026-12-13 | Alineada con el script 0.1.0.2: la cabecera unifica la procedencia (parámetros de Trullás, código propio); ajusta la fila Procedencia |
| 0.1.0.4 | 2026-12-13 | Procedencia: añade el aviso de publicación (N87 y N106) |
| 0.2.0.0 | 2026-12-17 | Reescrita para el script 0.2.0.0 (todo lo nuevo apagado por defecto): suavizado, bandas, niveles, divergencias y alertas; porqués, recomendaciones y límites de la detección; contraste con el libro de EA III.2 (pp. 90-92) y VI.4 (pp. 166-167) para las divergencias |
| 0.3.0.0 | 2026-12-19 | Alineada con el script 0.3.0.0: líneas de nivel según la norma de trazo (clave punteada, sobrecompra y sobreventa discontinuas, media continua); la media del RSI pasa a discontinua |
| 0.4.0.0 | 2026-12-20 | Alineada con el script 0.3.1.0: el degradado de las zonas extremas pasa al naranja de aviso `#EF6C00`; el RSI mantiene su verde (`#4CAF50`, el de `color.green`) escrito en hex |
| 0.5.0.0 | 2026-12-20 | Alineada con el script 0.3.2.0: el texto de la tabla pasa a Diminuto (estándar de tablas; antes Pequeño). |
| 0.6.0.0 | 2026-12-20 | Alineada con el script 0.3.3.0: el texto de la tabla queda en Pequeño (estándar de tablas). |
