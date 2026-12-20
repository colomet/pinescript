# Lenguaje visual de los Pine: qué significa lo que ves

Cada color, forma, trazo y grosor de los indicadores de este repositorio dice una sola cosa. Este documento es la tabla de lectura: si ves un color, una marca o una línea y no sabes qué significa, búscalo aquí. También es la regla que se sigue al escribir un script nuevo.

Marcas de certeza, como en el resto del repositorio: `[Verificado]` comprobado en el código o en el validador de TradingView · `[Por confirmar]` sin comprobar · `[Interpretación]` razonamiento propio · `[Propuesta]` regla propia, sin fuente externa.

## 1. Consulta rápida: si ves…

| Si ves… | Significa |
|---|---|
| ▲ verde, debajo de la vela o en la parte baja del panel | Señal de posible compra |
| ▼ rojo, encima de la vela o en la parte alta del panel | Señal de posible venta |
| ✕ aspa, del color de la señal que cancela | Cancelación de la señal o stop tocado |
| ● círculo naranja | Aviso sin dirección (algo a mirar, no una señal) |
| ● círculo verde o rojo | Aviso con dirección: verde, lectura alcista; rojo, lectura bajista |
| ◆ rombo gris | Máximo o mínimo aislado (pivote). Nunca es una señal |
| Línea continua gruesa (grosor 2) | La serie principal del script |
| Línea continua fina (grosor 1), de otro color | Otra serie propia, que no deriva de la principal |
| Línea discontinua fina | Algo calculado a partir de la principal (señal, media, suavizado) y que se lee junto a ella |
| Línea continua atenuada | Referencia de contexto, o pieza de terceros (`[Aportado]`) |
| Línea que se corta y salta | Un nivel que cambia por evento (stop, soporte) |
| Escalón atenuado | Umbral dibujado en otra escala (no es una serie medida) |
| Columnas | Diferencia alrededor de cero (por ejemplo, el histograma del MACD) |
| Línea horizontal gris continua | Cero o centro |
| Línea horizontal gris discontinua | Nivel extremo (sobrecompra, sobreventa, techo, suelo) |
| Línea horizontal gris punteada | Nivel secundario o de régimen |
| Fondo de color muy suave | Estado o régimen de la vela; verde o rojo solo si el estado tiene dirección |
| Cian o magenta en una línea | Color de identidad de esa serie; no tiene lectura de compra ni de venta |
| Verde o rojo en una línea | Lectura direccional (ver las excepciones del apartado 7) |

## 2. Principios

1. **Un canal, un significado.** El color, la forma, el trazo, el grosor, la opacidad y la posición dicen cada uno una sola cosa. Si el trazo significara a veces «derivada» y a veces «porcentaje», no se podría leer sin leyenda.
2. **El color no basta.** Los tonos de la paleta tienen casi la misma luminosidad: en blanco y negro son el mismo gris. El verde `#2E7D32` y el rojo `#C62828` tienen un contraste de 1,10 y, con daltonismo rojo-verde, una diferencia de color (ΔE) de 16 a 19, cuando por debajo de unos 20 cuesta distinguirlos `[Verificado: cálculo propio, simulación de Machado 2009]`. Lo que importa lleva un segundo canal: forma, trazo o posición.
3. **La unidad se rotula, no se dibuja.** El eje y el formato dicen si un valor es un porcentaje; el trazo no se gasta en eso.
4. **El trazo es el papel de la serie; el color es su identidad; la forma es el evento.**

| Canal | Qué dice |
|---|---|
| Color | Identidad de la serie, o lectura direccional (verde compra, rojo venta) |
| Forma y posición de la marca | Tipo de evento |
| Trazo | Papel de la serie (principal, secundaria, derivada, referencia) |
| Grosor | Jerarquía: 2 la principal, 1 las demás |
| Opacidad | Peso visual; lo `[Aportado]` va atenuado |
| Eje y formato | Unidad |
| Fondo y relleno | Zona y régimen |

## 3. Color

### 3.1 Reglas

1. **Verde y rojo se reservan a la lectura direccional**: ▲ de compra, ▼ de venta, fondos y rellenos de estado, y los círculos de aviso con dirección. Las series llevan un color de identidad. Excepción por definición: +DI y −DI (en JLC51, +DI azul y −DI rojo).
2. **Una serie no repite color con otra del mismo script**, aunque estén en paneles distintos, ni usa un tono demasiado parecido (ΔE inferior a unos 40). Motivo: la leyenda muestra cada cifra con el color de su línea; si dos coinciden, no se sabe de cuál es cada cifra.
3. **Un color nuevo debe cumplir** (cálculo propio: contraste WCAG, ΔE CIE76 y simulación de Machado 2009):
   - contraste de al menos 3:1 con el fondo oscuro de TradingView (`#131722`) y con el blanco;
   - ΔE de al menos 40 con las demás series del script, en visión normal, deuteranopía y protanopía;
   - ni verde ni rojo como identidad.

### 3.2 Paleta

| Color | Hex | Uso | Contraste con oscuro / blanco |
|---|---|---|---|
| Verde | `#2E7D32` | Lectura alcista: ▲ de compra, fondos y círculos de aviso alcistas | — |
| Rojo | `#C62828` | Lectura bajista: ▼ de venta, aspas de stop, fondos y círculos de aviso bajistas | — |
| Naranja | `#EF6C00` (aviso) · `#FF6D00` (identidad, %D) | Aviso sin dirección (●); también color de identidad de una serie | 5,8 / 3,1 (`#EF6C00`) |
| Cian | `#0097A7` | Identidad: MACD y ADX, RSI de GEN82 | 5,1 / 3,5 |
| Magenta | `#D500F9` | Identidad: línea de señal del MACD (JLC31) | 4,4 / 4,0 |
| Azul | `#2962FF` | Identidad: Put/Call y su suavizado (JLC12); SMA de JLC31 | 3,7 / 4,9 |
| Azul medio y verde azulado | `#1565C0`, `#00838F` | Identidad: EMA 20 (JLC61, JLC81, JLC91) y EMA 55 (JLC81, JLC91) | — |
| Gris | — | Niveles horizontales, rellenos entre niveles, ◆ de pivote | — |

Descartados como color de identidad: el amarillo `#FFC107` (contraste de 1,6:1 sobre blanco) y el morado `#7B1FA2` (2,2:1 sobre fondo oscuro). Cian y magenta pasan los tres criterios del apartado 3.1; frente al cian, el magenta tiene un ΔE de 44 en deuteranopía.

Las marcas y las líneas usan los hex de la paleta, no los nombres de color de Pine (`color.red` es `#F23645`, `color.green` es `#4CAF50`, `color.blue` es `#2196F3`, `color.orange` es `#FF9800` según la documentación de TradingView). Quedan nombres en GEN41, GEN72 y un fondo de JLC51 `[Verificado en el código, 20/12/2026]`.

## 4. Marcas (▲ ▼ ✕ ● ◆)

Las marcas dicen el evento. La línea no: un cruce, un aviso o un pivote es una marca, no una línea.

| Marca | Significa | Posición | Color | Opacidad por defecto |
|---|---|---|---|---|
| ▲ triángulo | Señal de posible compra | Abajo (`belowbar` / `bottom`) | Verde | 60 % |
| ▼ triángulo | Señal de posible venta | Arriba (`abovebar` / `top`) | Rojo | 60 % |
| ✕ aspa | Cancelación o stop tocado | La de la señal que cancela | Del color de esa señal | 40 % (stop tocado, 60 %) |
| ● círculo | Aviso o divergencia | Según el script | Naranja si no tiene dirección; verde o rojo por lectura si la tiene | 40 % |
| ◆ rombo | Máximo o mínimo aislado (pivote) | Según el pivote | Gris | 60 % |

- El color de la marca sigue la **lectura**, no el lado de la banda: en JLC12, el regreso tras el miedo y el regreso tras la complacencia llevan colores distintos por lo que dicen, no por la banda que tocó el valor.
- Tamaño: `tiny` para avisos y pivotes; `small` para las señales de ADX, MACD y VIX. No está unificado.
- Cada marca significa una sola cosa. Por eso los pivotes son rombos grises y no triángulos: así no se confunden con las señales.
- «Sin marca = regla de la fuente»: lo que no lleva marca de procedencia en el código es la regla tal como la da la fuente citada en la cabecera.

## 5. Trazo y grosor de las series

### 5.1 Qué papel tiene cada serie

| Papel | Trazo | Grosor | Ejemplos |
|---|---|---|---|
| Principal | Continua | 2 | MACD (JLC31), ADX (JLC51), RSI (GEN82), Put/Call (JLC12) |
| Secundaria propia (no deriva de la principal) | Continua, otro color | 1 o 2 | SMA10 y SMA40 (JLC31); +DI y −DI (JLC51) |
| **Derivada de la principal** (señal, media de la serie, suavizado) | **Discontinua** | 1 | Señal del MACD, %D, SMA10 del VIX, OBV suavizado, media del RSI |
| Referencia o `[Aportado]` | Continua atenuada (transparencia 60 a 70) | 1 | Base de Bollinger |
| Nivel que salta o se corta (stop, soporte) | `linebr` | 1 | Stops de JLC71 y JLC91 |
| Umbral reescalado de otra escala | `stepline`, transparencia 75 a 85 | 1 | Umbrales del CCI en JLC82 |
| Diferencia alrededor de cero | Columnas | — | Histograma del MACD |
| Dato solo de consulta | Solo en la ventana de datos (`display.data_window`) | — | GEN41 |

### 5.2 Por qué la derivada va discontinua

1. Se lee «esto se calcula de aquello»: va pegada a su principal y se interpreta con ella (cruce, distancia).
2. Funciona sin color: en blanco y negro y con daltonismo se distingue de la continua. En la prueba de JLC31, la señal discontinua se vio claramente distinta del MACD y no parecía un fallo de datos `[Verificado en captura; blanco y negro y daltonismo sin probar]`.
3. Es la convención del libro: Cava dibuja %K continua y %D discontinua (*El arte de especular*, V.1.1, p. 141; citada en las guías técnicas de JLC62 y JLC82) `[Por confirmar la página con el libro]`.

### 5.3 Casos que se resuelven así

- **Una media del precio no es derivada**: es una serie propia y va continua (SMA, EMA, bandas de Bollinger).
- **Varias derivadas en un script**: todas discontinuas, distinguidas por color. La derivada de una derivada también es discontinua; dos niveles de derivación no se distinguen a simple vista.
- **Dos series del mismo papel** (SMA10 y SMA40): ambas continuas, de color distinto.
- **Derivada y además `[Aportado]`**: discontinua y atenuada (el suavizado del Put/Call en JLC12).
- **Estilos que no se usan para series**: `circles`, `cross` y `stepline_diamond` (chocan con ●, ✕ y ◆); `area` e `histogram`, solo con motivo escrito. La prohibición es de lectura, no técnica: todos los estilos compilan en Pine v6 `[Verificado: validador de TradingView, 19/12/2026]`.
- **Punteada para derivadas**: descartada. A grosor 1 se pierde en pantallas pequeñas y se confunde con una línea horizontal punteada.
- **Grosor 3 o más**: descartado; tapa las marcas y la vela.
- Si quien usa el script cambia el estilo en Ajustes > Estilo, se respeta: este documento fija el valor por defecto.

## 6. Líneas horizontales, fondos y rellenos

| Nivel | Estilo | Color | Ejemplos |
|---|---|---|---|
| Cero o centro | Continua | Gris | Cero del MACD, centro de GEN82, neutro de GEN21 |
| Extremo (sobrecompra, sobreventa, techo, suelo) | Discontinua | Gris | 80/20 del estocástico, 70/30 del RSI, techo y suelo del Put/Call |
| Secundario o de régimen | Punteada | Gris | 60/40 del estocástico, nivel clave del RSI (GEN64) |

La lógica: el cero es el eje de simetría (lo más firme), el extremo es una zona de aviso (se cruza) y el régimen es contexto (lo más discreto). Siempre gris; la función va en el título de la línea. Excepción: en GEN82 los niveles del RSI llevan el color del RSI (cian, atenuado, discontinuos) porque comparten panel con el estocástico y hay que saber a cuál pertenece cada uno `[Interpretación]`.

| Elemento | Regla |
|---|---|
| Fondo de régimen o estado | Transparencia 88 a 93; verde o rojo solo si el estado tiene dirección; gris o naranja si no. En la práctica varía entre 85 y 94 según el script |
| Relleno entre niveles o bandas | Gris, transparencia 92 a 95 |
| Degradado | Solo en GEN64 |

### 6.1 Tablas (cajitas)
Texto en `size.small` («Pequeño») en todas las tablas de todos los scripts (Diminuto resultó demasiado pequeño). Las tablas de datos llevan el ajuste «Tamaño de texto» (Diminuto, Pequeño, Normal; por defecto Pequeño). Los avisos de una sola celda van en `size.small` fijo.

## 7. Excepciones que se mantienen

| Script | Qué es distinto | Por qué |
|---|---|---|
| GEN64 y GEN42 | RSI en verde y colores del autor original; en GEN42 el ΔE en deuteranopía es 36, por debajo de 40 | Reproducen el gráfico de la fuente; el trazo y el grosor ayudan a distinguir `[Interpretación]` |
| GEN72 | Semáforo verde, amarillo y rojo | Es lectura direccional: el semáforo es su función |
| JLC71 y JLC91 | Stop en rojo frente a naranja | El stop es un evento de salida (lectura), no una identidad |
| JLC81 | Naranjas de la misma familia | Familia a propósito: misma magnitud |
| JLC82 | CCI en morado; ▲ del CCI arriba y ▼ abajo (al revés que el resto) | El morado se distingue del +DI por el grosor; las marcas invertidas evitan solaparse con el ADX en el mismo panel `[Por confirmar al probar]` |
| JLC11 | Bandas sin cambio de color | Son niveles, no series |
| GEN41 | Marcas con `label` en vez de formas | Sin unificar |
| JLC51 y JLC82 | +DI en azul `#1565C0` y −DI en rojo `#C62828` | Son direccionales por definición; el rojo del −DI no es una identidad libre |
| GEN45 | MACD azul `#0094FF` y señal naranja `#FF6A00`; histograma verde azulado, rosa y rojo | El cian de JLC31 queda a ΔE 17,5 del verde azulado del histograma `[Verificado: cálculo]`; el histograma es lectura de impulso |
| JLC63 y JLC82 | CCI morado `#7B1FA2`; las marcas del CCI de JLC82 también | Identidad del CCI, el mismo en los dos scripts; en el pack distingue sus marcas de las del ADX |
| JLC71 y JLC91 | ✕ de stop tocado rojo en largo y en corto; JLC11, ✕ gris | Salir es una lectura, no el color de la señal que se cancela |
| JLC61 y JLC81 | Línea del último máximo roja y del último mínimo verde | Resistencia y soporte son una lectura direccional |
| GEN43 y GEN71 | EMA 50 y SMMA 150 sin atenuar | Todo el script es aportado: el atenuado vale cuando se mezcla con elementos de Cava (JLC81) |
| JLC11, JLC81 y GEN76 | VIX3M `#8E24AA`, SMMA 150 `#673AB7`, SMA 7x5 `#F9A825`; Supertrend azul y Chandelier marrón | Identidad de una serie sola; no son el morado ni el amarillo descartados |

## 8. Porcentajes

Un porcentaje se dibuja como una línea continua, con el trazo que le toque por su papel, y se rotula con el formato de porcentaje de Pine (`format.percent`) solo donde la unidad es realmente un porcentaje. No hay un trazo propio para «porcentaje». Se descartaron los puntos (chocan con ● de aviso) y la línea punteada (se confunde con un nivel secundario).

- `format.percent` solo añade el signo %: no multiplica el valor por 100.
- GEN21 muestra así S5FI y S5TH: en la escala, la leyenda y la ventana de datos.
- RSI, estocástico y ADX son índices de 0 a 100, no porcentajes: no llevan `format.percent`.

## 9. Comprobación para un script nuevo o modificado

1. ¿Cada serie tiene un papel de la tabla 5.1? Si no cabe, se decide antes de dibujar; no se inventa un estilo.
2. ¿Dos series se distinguen solo por el color? Añade grosor o trazo.
3. ¿Verde o rojo como identidad de una serie no direccional? Cambiarlo, o anotar la excepción en el apartado 7.
4. ¿La unidad es un porcentaje? `format.percent` y revisar la precisión.
5. ¿Las líneas horizontales siguen el apartado 6 y son grises?
6. ¿Se evitaron `circles`, `cross` y `stepline_diamond` en las series?
7. ¿Los títulos de los `plot` siguen igual? Las alertas dependen de ellos.
8. ¿Se ve igual en blanco y negro?
9. ¿Alguna serie repite color con otra del mismo script, también de otro panel?
10. ¿El color nuevo pasa los criterios del apartado 3.1?
11. ¿Cabecera «Cómo se lee», guías y CHANGELOG al día? La versión sube X.
12. ¿Ninguna línea nueva supera los 120 caracteres?

## 10. Qué está comprobado y qué no

- `[Verificado]`: los hex y los contrastes se calcularon; los nueve estilos de `plot` compilan en Pine v6; el trazo discontinuo se distingue en la captura de la prueba de JLC31; las marcas se leyeron en el código del repositorio.
- `[Por confirmar]`: el aspecto real de los scripts cambiados en TradingView (opacidad, rombos, solapes con otros indicadores), en blanco y negro y en tema claro; la página del libro citada; los archivos `.pine` modificados se revisaron por diferencia y no se han pasado enteros por el validador de TradingView.
- Es una convención propia del repositorio. Salvo la pareja %K continua y %D discontinua de Cava, no tiene equivalente en la documentación de TradingView ni en la fuente.
