# [GEN82 Pack] Stochastic and RSI · Guía técnica

Qué es el script, qué dice la fuente y cómo se lee lo que dibuja. La configuración, en la guía operativa.

| Campo | Valor |
|---|---|
| Procedencia | GEN. Adaptación del script «Estocástico + RSI Unificados» de Pablo Gil, sin enlace a su publicación `[Por confirmar]`; según la cabecera, el código es propio y de Gil solo vienen los parámetros (ninguna línea de código coincide con el original) `[Verificado: comparación de líneas, 13/12/2026]`. Estocástico 18-9-5 y RSI 14 son `[Aportado]`, atribuidos a Gil. Las citas de Cava son de *El arte de especular* (EA). Publicación: bloqueada en la biblioteca pública de TradingView (N87 y N106) mientras solo reescriba un indicador integrado |
| Script | Versión 0.2.1.0 (ver control de cambios) |

---

## Qué es

Dos indicadores en un solo panel debajo del precio: el estocástico, con %K suavizado y %D, y el RSI, cada uno con sus niveles (categoría Diagnostic: «¿cuándo entro?»). Van juntos para ver el ciclo y el impulso a la vez sin ocupar dos paneles. No emite señales ni alertas.

## Qué dice la fuente

Según la cabecera del script, el estocástico 18-9-5 y el RSI 14 son parámetros atribuidos a Pablo Gil y ninguna fuente los fija aquí `[Aportado]`. No se ha comprobado dónde los publica `[Por confirmar]`. Lo que sigue son coincidencias y diferencias con Cava; no hacen de este script una regla suya.

- **Estocástico (EA V.1.1, pp. 141-143):** mide la posición del cierre dentro del rango de un intervalo; se suele trabajar con 14. %K es la línea rápida; %D es una versión allanada de %K con un período de 3. El script usa 18, suaviza %K con 9 y %D con 5: no es el estocástico de Cava. [Verificado: texto del libro, 13/12/2026]
- **Niveles 80 y 20 (EA V.1.2, pp. 143-145):** cerca de 80, sobrecompra; cerca de 20, sobreventa. En una tendencia fuerte el estocástico puede quedarse mucho tiempo en esas zonas sin que haya giro; la lectura tradicional de techos y suelos sirve sobre todo en laterales o con poca tendencia. [Verificado: texto del libro, 13/12/2026]
- **Línea %D y cruce (EA V.1.3, pp. 145-146):** según Lane, la %D es la que da señales válidas; el cruce de %K sobre %D es más fiable cuando ocurre después de que %D se haya girado. [Verificado: texto del libro, 13/12/2026] El script no marca los cruces.
- **Divergencias (EA V.1.3, p. 146; V.1.4, p. 147; III.2, pp. 90-92):** la principal señal del estocástico es la divergencia con %D; es condición necesaria y no suficiente para el giro, y es menos frecuente que en el RSI. [Verificado: texto del libro, 13/12/2026] El script no las marca.
- **RSI (EA VI.2, p. 166; VI.4, pp. 166-167; VI.6, p. 174):** se suele trabajar con 7, 9 o 14 períodos; con 14, los niveles habituales son 70 y 30; las divergencias son la señal más fiable del RSI; el RSI mensual por encima o por debajo de 50 marca la tendencia. [Verificado: texto del libro, 13/12/2026] El script dibuja el RSI de 14 velas y las líneas 70, 30 y 50.

**Cifras del script y su origen**

| Cifra | Valor | Origen |
|---|---|---|
| Longitud del estocástico | 18 velas | `[Aportado]`: atribuida a Gil. Cava usa 14 (EA V.1.1, p. 141) |
| Suavizado de %K | 9 velas | `[Aportado]`: atribuido a Gil. En Cava, %K es el cálculo básico, sin media aparte (EA V.1.1, p. 142) |
| Suavizado de %D | 5 velas | `[Aportado]`: atribuido a Gil. Cava usa 3 (EA V.1.1, p. 143) |
| Periodo del RSI | 14 velas | `[Aportado]`: atribuido a Gil. Es uno de los tres de Cava: 7, 9 o 14 (EA VI.2, p. 166) |
| Niveles 80 y 20 | Fijos | Coinciden con los de Cava para el estocástico (EA V.1.2, p. 143) |
| Niveles 70 y 30 | Fijos | Coinciden con los de Cava para el RSI de 14 (EA VI.2, p. 166) |
| Nivel 50 | Fijo | Centro del panel. Cava usa el 50 como eje del RSI mensual (EA VI.6, p. 174); para el estocástico no lo fija |
| Límites de los ajustes | Longitudes de 1 a 500; suavizados de 1 a 200 | Del script |

## Qué se ve en el gráfico

| Elemento | Qué es | Cómo leerlo |
|---|---|---|
| Línea azul (%K) | El cierre dentro del rango de las últimas 18 velas, suavizado con una media de 9; de 0 a 100 | La línea rápida: se adelanta a %D |
| Línea naranja discontinua (%D) | Media de 5 velas de %K | La línea lenta |
| Línea cian (RSI) | El RSI de 14 velas del cierre; de 0 a 100 | Sube con las subidas recientes y baja con las caídas |
| Niveles 80 y 20 | Líneas discontinuas grises | Zonas alta y baja del estocástico |
| Niveles 70 y 30 | Líneas discontinuas cian | Zonas alta y baja del RSI |
| Nivel 50 | Línea gris continua | Centro del panel |

Los colores son los que trae por defecto; se cambian en el grupo «Aspecto».

## Cómo funciona, paso a paso

1. Calcula el estocástico básico del cierre con el máximo y el mínimo de las últimas velas (`ta.stoch`, longitud del ajuste «%K longitud»).
2. Suaviza ese valor con una media simple (`ta.sma`, ajuste «%K suavizado»): es la línea %K.
3. Calcula %D como media simple de %K (`ta.sma`, ajuste «%D suavizado»).
4. Calcula el RSI de la fuente elegida, el cierre por defecto (`ta.rsi`, ajuste «Periodo RSI»).
5. Dibuja %K, %D y el RSI, y las cinco líneas horizontales. No compara nada con los niveles y no emite señales ni alertas.

## Cómo leerlo en situaciones concretas

Las tres primeras lecturas vienen del script original, sin fuente que las fije aquí `[Interpretación]`; no son de Cava.

| Lectura | Significa | Qué no significa |
|---|---|---|
| RSI sobre 50 y %K cruza a %D hacia arriba, fuera de la zona baja | Fuerza compradora `[Interpretación]` | Una señal del script: solo dibuja. Cava da más peso al cruce que ocurre después de que %D se haya girado (EA V.1.3, p. 146) |
| RSI bajo 50 y %K cruza a %D hacia abajo | Debilidad o inicio de corrección `[Interpretación]` | Una orden de salida |
| Estocástico y RSI a la vez en zona alta | Posible agotamiento del movimiento alcista `[Interpretación]` | Un techo seguro: en una tendencia fuerte el estocástico puede seguir por encima de 80 durante meses (EA V.1.2, pp. 143-145) |
| El precio hace nuevos máximos y ni el RSI ni el estocástico los acompañan | Divergencia bajista: el movimiento pierde fuerza | Un cambio de tendencia: es condición necesaria y no suficiente (EA III.2, pp. 90-92; V.1.3, p. 146). El script no la marca |

## Cuándo usarlo y cuándo no

- **Sí:** para ver estocástico y RSI en un mismo panel, con sus niveles, y mirar a ojo cruces y divergencias.
- **No:** para decidir una entrada con un solo cruce o con un solo nivel, porque el script no los señala; para recibir alertas; si quieres el estocástico de Cava (14 velas, %D de 3): con 14, 1 y 3 en los ajustes se acerca, aunque el %D de Cava se calcula con sumas y no con la media simple de %K (EA V.1.1, p. 143) `[Interpretación]`.
- **Mal uso frecuente** `[Elaboración]`: tomar 80 y 20 por órdenes de venta y compra; tomar 18-9-5 por los parámetros de Cava.

## Qué NO dice

- No da entradas ni salidas, y no define alertas.
- No marca los cruces de %K y %D ni las divergencias.
- Los niveles 80, 20, 70, 30 y 50 van fijos: no se pueden cambiar desde los ajustes.
- No es el estocástico de Cava (14 velas, %D de 3).
- No mide la tendencia ni la volatilidad.

---

## Marcas de procedencia

Sin marca = regla de Cava con capítulo y página · `[Propuesta]` = cuantificación propia · `[Aportado]` = de terceros · `[Elaboración]` = extensión editorial · `[Hueco declarado]` = la fuente lo tiene y el código no.

## Control de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.2.0.0 | 2026-11-22 | Versión anterior, en el formato antiguo (la versión iba en el cuerpo del documento y no había control de cambios). Describía el script 0.1.1.0 |
| 0.3.0.0 | 2026-12-13 | Pasa al formato de las plantillas 0.4.0.0. Contrasta con el libro el estocástico (EA V.1.1 a V.1.4, pp. 141-147), el RSI (EA VI.2, VI.4, VI.6) y la divergencia (EA III.2, pp. 90-92), y cierra así la comparación con Cava que quedaba abierta. Pasa a la guía técnica la lectura de señales que estaba en la guía operativa. Quita las referencias internas (pendientes, «no he vuelto a abrir JLC62»). Describe el script 0.1.1.0 |
| 0.3.0.1 | 2026-12-13 | Procedencia: añade el aviso de publicación (N87 y N106) |
| 0.4.0.0 | 2026-12-19 | Alineada con el script 0.2.0.0: los niveles 70 y 30 del RSI pasan a discontinuos (norma de trazo); %D pasa a discontinua y el RSI de morado a cian (el morado se confundía con el azul de %K con daltonismo) |
| 0.5.0.0 | 2026-12-20 | Alineada con el script 0.2.1.0: %K pasa al azul de JLC62 y JLC82 (`#2962FF`) y los niveles 80 y 20 del estocástico, de rojo y verde a gris |
