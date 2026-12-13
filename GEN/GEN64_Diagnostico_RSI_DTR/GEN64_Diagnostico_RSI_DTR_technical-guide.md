# [GEN64 Diagnostic] RSI · Guía técnica

Qué es el script, qué dice la fuente y cómo se lee lo que dibuja. La configuración, en la guía operativa.

| Campo | Valor |
|---|---|
| Procedencia | GEN. Parte RSI del script «RSI y MACD Completo» de David Trullás; según la cabecera, el código es propio y de Trullás solo vienen los parámetros; el cálculo es el integrado de TradingView, igual que en el original (ninguna línea de código coincide con el original) `[Verificado: comparación de líneas, 13/12/2026]`. RSI 14 y nivel clave 40 son `[Aportado]`, de Trullás. Las citas de Cava son de *El arte de especular* (EA). Publicación: bloqueada en la biblioteca pública de TradingView (N87 y N106) mientras solo reescriba un indicador integrado |
| Script | Versión 0.1.0.2 (ver control de cambios) |

---

## Qué es

El RSI del cierre en un panel propio debajo del precio (categoría Diagnostic: «¿cuándo entro?»), con una línea de referencia en el nivel clave (40 por defecto). No emite señales ni alertas. Es la mitad RSI de `[GEN81 Pack] RSI and MACD`, partido en dos porque el RSI va de 0 a 100 y el MACD tiene valores pequeños: en un solo panel el MACD había que multiplicarlo por un factor para verlo.

## Qué dice la fuente

Según la cabecera del script, el RSI de 14 velas y el nivel 40 son de Trullás y ninguna fuente los fija aquí `[Aportado]`. Lo que sigue son coincidencias con Cava; no hacen de este script una regla suya.

- **RSI (EA VI.2, p. 166):** se suele trabajar con 7, 9 o 14 períodos; con 14, los niveles habituales de sobrecompra y sobreventa son 70 y 30. En una clara tendencia alcista, algunos especuladores usan 80 y 40. Las señales son más fiables en zona de sobrecompra o sobreventa. [Verificado: texto del libro, 13/12/2026] El script dibuja el RSI de 14 velas y no esos niveles.
- **El nivel 40 (EA VI.5, p. 168; VI.6, p. 176):** Cava describe un sistema con el RSI diario que cae bajo 40 y lo recupera, con el MACD semanal sobre cero (p. 168), y dice que en tendencias alcistas el RSI diario puede bajar de 50 pero difícilmente pierde el 40 (p. 176). [Verificado: texto del libro, 13/12/2026]. Matiz: la sección VI.5 habla del RSI «por debajo de la línea de sobreventa» y la sitúa en 40 cuando la tendencia alcista es muy acusada
- **Divergencias (EA VI.4, pp. 166-167):** en el RSI son la señal más fiable y frecuente, y más aún en zona extrema. El script no las marca: se ven a ojo. [Verificado: texto del libro, 13/12/2026]

**Cifras del script y su origen**

| Cifra | Valor | Origen |
|---|---|---|
| Periodo del RSI | 14 velas | `[Aportado]`: de Trullás. Es uno de los tres que cita Cava: 7, 9 o 14 (EA VI.2, p. 166) |
| Nivel clave del RSI | 40 | `[Aportado]`: de Trullás. Coincide con la sobreventa de Cava en tendencia alcista (EA VI.2, p. 166) |
| Límites de los ajustes | Periodo de 1 a 500 velas; nivel clave de 0 a 100 | Del script |

## Qué se ve en el gráfico

| Elemento | Qué es | Cómo leerlo |
|---|---|---|
| Línea verde (RSI) | El RSI del cierre, de 0 a 100 (14 velas por defecto) | Sube con las subidas recientes y baja con las caídas |
| Línea gris discontinua (Nivel clave RSI) | Línea horizontal en el valor del ajuste (40 por defecto) | Referencia fija: cruzarla no da señal en el script |

Los colores son los que trae por defecto; se cambia el de la línea del RSI en el grupo «Aspecto».

## Cómo funciona, paso a paso

1. Calcula el RSI del cierre con el periodo del ajuste «Periodo RSI (velas)» (el RSI estándar de Pine, `ta.rsi`).
2. Dibuja la línea del RSI y la línea horizontal del nivel clave.
3. No compara el RSI con el nivel clave y no emite señales ni alertas.

## Cómo leerlo en situaciones concretas

| Lectura | Significa | Qué no significa |
|---|---|---|
| El RSI cruza el nivel clave | El RSI pasa de un lado a otro de la línea (40 por defecto) | Una señal del script: solo dibuja la línea |
| El RSI llega a una zona extrema (70 o 30 con 14 velas) | Sobrecompra o sobreventa; las señales del RSI son más fiables en esas zonas (EA VI.2, p. 166) | Una orden de salida: en una tendencia fuerte el RSI llega rápido a un extremo. El script no dibuja esos niveles |
| Precio y RSI no se acompañan en dos máximos o dos mínimos seguidos | Divergencia: el movimiento pierde fuerza | Un cambio de tendencia: es condición necesaria y no suficiente. El script no la marca |

## Cuándo usarlo y cuándo no

- **Sí:** para ver el RSI del activo y marco con una línea de referencia fija, y mirar a ojo cruces del nivel y divergencias.
- **No:** para decidir una entrada con un solo cruce del nivel 40, porque el script no lo señala; para recibir alertas.
- **Mal uso frecuente** `[Elaboración]`: tomar el nivel 40 por una señal del script; tomar los parámetros 14 y 40 por reglas de Cava, cuando son de Trullás aunque coincidan con valores habituales de Cava.

## Qué NO dice

- No da entradas ni salidas, y no define alertas.
- No marca los cruces del nivel ni las divergencias.
- Solo dibuja una línea de referencia, el nivel clave. Los niveles 70 y 30 del RSI de 14 velas y el eje 50 (EA VI.6, p. 174) solo se ven si se pone uno de ellos como nivel clave, de uno en uno.
- No aplica el sistema de Cava del nivel 40 (EA VI.5, p. 168), que usa también el MACD semanal.
- No mide la tendencia ni la volatilidad.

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
