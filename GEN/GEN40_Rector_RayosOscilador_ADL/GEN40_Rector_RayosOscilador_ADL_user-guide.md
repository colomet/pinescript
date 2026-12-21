# [GEN40 Trend] Oscillator Trendlines · Guía operativa

Cómo se añade y se ajusta. Qué mide y cómo se lee, en la guía técnica.

| Campo | Valor |
|---|---|
| Título en TradingView | `[GEN40 Trend] Oscillator Trendlines` |
| Nombre corto | `GEN40 Osc Lines` |
| Tipo de cálculo | Oscilador, Seguidor de tendencia |
| Script | Versión 0.1.0.0 (ver control de cambios) |

---

## Cómo se añade

1. Abre el gráfico del activo.
2. En Indicadores, busca el título o el nombre corto y añádelo.
3. Queda en un panel debajo del precio, con su propia escala. Si aparece sobre el precio, quítalo y vuelve a añadirlo.
4. Va en pareja con GEN49, que dibuja las rectas sobre el precio.

## Ajustes

Grupos: oscilador, rectas, rango y aspecto. Ninguna cifra de las rectas es de Cava `[Propuesta]`.

| Ajuste | Por defecto | Qué hace | Cuándo tocarlo |
|---|---|---|---|
| Oscilador | RSI | RSI o CCI | Cambia a CCI si lo prefieres |
| Longitud (velas) | 14 | Velas del oscilador | Mismo valor que GEN64 y JLC63 |
| Fuente del RSI / del CCI | close / hlc3 | Dato de entrada | Casi nunca |
| Niveles alto, medio y bajo | 70, 50, 30 | Líneas grises de referencia | Con CCI usa 100, 0 y -100 |
| Fuerza del pivote | 5 | Velas a cada lado que confirman un pivote | Más: menos pivotes |
| Elegir la recta | La más larga | Más distancia entre toques, o más toques | «Más toques» si la larga te parece forzada |
| Pivotes que se consideran | 40 | Pivotes recientes en la búsqueda | Más: más cálculo |
| Toques mínimos | 3 | Para aceptar una recta | Menos: más rectas, menos fiables |
| Tolerancia de toque (puntos) | 5 | Distancia máxima al pivote | Más con el CCI, que se mueve más |
| Perforaciones leves | 2 | Velas que pueden traspasar sin invalidar | 0 para rectas estrictas |
| Velas mínimas entre marcas | 10 | Separación de ▲▼ de la misma recta | Más: menos marcas |
| Limitar por fecha de inicio | No | Ignora velas anteriores | Para un tramo |
| Colores | Ver abajo | Oscilador, soporte, resistencia | Solo dibujo |
| Marcar toques (◆) | Sí | Rombo en los pivotes que tocan | Quítalo si estorba |
| Vértice: velas máximas | 300 | Oculta el vértice si queda más lejos | Más: ves vértices lejanos |
| Etiqueta de estado | Sí | Estado y vértice | Quítala si estorba |

## Equivalencia en tiempo

Son velas. En diario: oscilador de 14 = unas tres semanas; pivote de 5 = una semana a cada lado.

## Colores y marcas

| Elemento | Color, forma y trazo | Qué indica |
|---|---|---|
| Oscilador | Línea azul continua gruesa | RSI o CCI |
| Soporte | Línea discontinua fina | Recta creciente por los mínimos del oscilador |
| Resistencia | Línea discontinua fina | Recta decreciente por los máximos |
| Niveles | Grises, el medio punteado | Referencia |
| ◆ gris | En el pivote | Toque de una recta |
| ▲ verde | Parte baja del panel | El oscilador rompe la resistencia |
| ▼ rojo | Parte alta del panel | El oscilador pierde el soporte |

## Alertas

1. `GEN40 Oscilador · rompe la resistencia`
2. `GEN40 Oscilador · pierde el soporte`

Para crearlas: botón de alerta, condición «[GEN40 Trend] Oscillator Trendlines», elige una y «Solo una vez por cierre de vela».

## Marcos temporales

Se calcula con las velas del marco del gráfico. Cambiar de marco cambia las rectas.

---

## Control de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1.0.0 | 2026-12-20 | Creación. Describe el script 0.1.0.0 |
