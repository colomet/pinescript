# [GEN49 Trend] Price Trendlines · Guía operativa

Cómo se añade y se ajusta. Qué mide y cómo se lee, en la guía técnica.

| Campo | Valor |
|---|---|
| Título en TradingView | `[GEN49 Trend] Price Trendlines` |
| Nombre corto | `GEN49 Price Lines` |
| Tipo de cálculo | Seguidor de tendencia |
| Script | Versión 0.2.0.0 (ver control de cambios) |

---

## Cómo se añade

1. Abre el gráfico del activo, en el marco con el que operes (pensado para diario).
2. En Indicadores, busca el título o el nombre corto y añádelo.
3. Se dibuja sobre las velas, en el mismo panel del precio.
4. Si el eje del precio está en escala logarítmica, activa «Escala logarítmica» en los ajustes: el script no puede detectar la escala del eje.
5. Para ver el cruce del RSI o del CCI, añade aparte GEN40 (otro script).

## Ajustes

Cada una de las cinco rectas tiene su propio grupo de ajustes; el resto son generales. El número de rectas es fijo: no se crean más solas. Para tener otro soporte con otros parámetros, añade el indicador por segunda vez y ajústalo aparte. Los ajustes que cambian el cálculo llevan explicación al pasar el ratón (tooltip). Ninguna cifra es de Cava `[Propuesta]`.

### Modo de rectas

| Ajuste | Por defecto | Qué hace | Cuándo tocarlo |
|---|---|---|---|
| Rectas a calcular | Todas | «Solo las largas» oculta el soporte y la resistencia actuales; los avisos ▼ y el triángulo se miden con el soporte desde el origen | Si quieres una sola recta larga que marque todo. El soporte largo solo se calcula en la última vela: las marcas ▼ aparecen desde ahora, no en el histórico |

### Por recta: soporte actual, resistencia actual, soporte desde el origen, resistencia desde el origen y directriz bajista

| Ajuste | Por defecto | Qué hace | Cuándo tocarlo |
|---|---|---|---|
| Mostrar | Sí | Dibuja la recta; oculta, no se calcula | Quita las que no uses |
| Color, Grosor, Trazo | Ver «Colores y marcas»; 1; discontinua | Aspecto de la recta | A gusto: solo cambia el dibujo |
| Elegir la recta (actuales y directriz) | La más larga | La más larga o la de más toques | «Más toques» si la larga te parece forzada |
| Pendiente de la resistencia (solo la resistencia actual) | Cualquiera | Creciente, decreciente o cualquiera | «Decreciente» para triángulos descendentes |
| Toques mínimos | 3 | Pivotes que debe tocar la recta | Menos: más rectas, menos fiables |
| Tolerancia de toque (%) | 1,5 (2,0 en las largas) | Distancia máxima del pivote a la recta | Más en valores muy volátiles |
| Perforaciones leves permitidas | 2 | Pivotes que pueden pasar la recta sin invalidarla | 0 para rectas estrictas |
| Ventana del máximo (solo la directriz) | 250 velas | Dónde se busca el máximo más alto | Un año en diario |

### Generales

| Ajuste | Por defecto | Qué hace | Cuándo tocarlo |
|---|---|---|---|
| Pivotes de las rectas actuales | Precio | Pivotes del precio o del CCI | Déjalo en Precio salvo que quieras las rectas del CCI sobre el precio |
| Longitud y fuente del CCI | 14 y hlc3 | Solo si el detector es CCI | Mismo valor que JLC63 |
| Fuerza del pivote | 5 velas a cada lado | Velas que confirman un pivote | Más: menos pivotes y más fiables, tardan más |
| Pivotes que se consideran | 40 | Pivotes recientes en la búsqueda | Más: más cálculo, rectas más antiguas |
| Velas mínimas entre marcas | 10 | Separación entre dos marcas ▲▼ de la misma recta | Más: menos marcas |
| Validar cierres, cierres que pueden traspasar, velas máximas | Sí, 0, 1000 | Ninguna recta puede ser traspasada por cierres | Quitar la validación acelera el cálculo |
| Escala logarítmica | No | Calcula las rectas en escala log | Actívala si el eje de tu gráfico está en log |
| Rectas largas: fuerza del pivote, pivotes guardados, pivotes de origen, velas al validar | 20, 300, 5, 5000 | Cómo se buscan las rectas desde el origen | Más fuerza: solo máximos y mínimos grandes. Menos velas si va lento |
| Limitar por fecha de inicio | No | Ignora las velas anteriores a esa fecha | Para mirar solo un tramo |
| Marcar toques (◆) | Sí | Rombo en cada pivote que toca una recta | Quítalo si hay demasiados |
| Vértice: velas máximas | 300 | Oculta el vértice si queda más lejos | Más: ves vértices lejanos |
| Tabla de estado, posición y tamaño del texto | Sí, abajo izquierda, pequeño | Tabla con el precio de cada recta, el estado del triángulo y el vértice | Elige uno de ocho lados; la posición se aplica al volver a cargar el indicador |

## Equivalencia en tiempo

Son velas, no días. En diario con 5 sesiones por semana: pivote de 5 velas = una semana a cada lado; pivote largo de 20 = un mes a cada lado; ventana del máximo de 250 = un año aproximadamente.

## Colores y marcas

| Elemento | Color, forma y trazo | Qué indica |
|---|---|---|
| Soporte actual | Línea cian | Recta creciente por los mínimos, la más larga |
| Soporte desde el origen | Línea azul | Recta creciente que arranca en los primeros mínimos grandes |
| Resistencia actual | Línea magenta | Recta por los máximos |
| Resistencia desde el origen | Línea marrón claro | Recta por los máximos desde el origen |
| Directriz bajista | Línea naranja | Del máximo más alto de la ventana hasta ahora |
| ◆ gris | Rombo en el pivote | Toque de una recta |
| ▲ verde | Bajo la vela | El cierre cruza por encima de la directriz |
| ▼ rojo | Sobre la vela | El cierre cae bajo el soporte actual (el largo, en el modo «Solo las largas») |
| Tabla de estado | Tabla en el lado que elijas | Precio de cada recta, estado del triángulo y vértice |

## Alertas

Dos alertas, una vez por cambio y con la vela cerrada:

1. `GEN49 Precio · rompe la directriz`
2. `GEN49 Precio · pierde el soporte`

Para crearlas: botón de alerta, condición «[GEN49 Trend] Price Trendlines», elige una y, en «Disparador», «Solo una vez por cierre de vela».

## Marcos temporales

Se calcula con las velas del marco del gráfico. Cambiar de marco cambia las rectas. Las rectas largas usan hasta 5000 velas: en marcos con poco histórico serán más cortas.

---

## Control de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1.0.0 | 2026-12-20 | Creación. Describe el script 0.1.0.0 |
| 0.2.0.0 | 2026-12-21 | Ajustes propios por recta (mostrar, color, grosor, trazo, toques, tolerancia, perforaciones, criterio); modo «Solo las largas»; tabla de estado con posición y tamaño elegibles en lugar de la etiqueta. Describe el script 0.2.0.0 |
