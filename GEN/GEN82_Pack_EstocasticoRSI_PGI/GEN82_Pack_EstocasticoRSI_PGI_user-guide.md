# [GEN82 Pack] Stochastic and RSI · Guía operativa

Cómo se añade y se ajusta. Qué dice la fuente y cómo se lee, en la guía técnica.

| Campo | Valor |
|---|---|
| Título en TradingView | `[GEN82 Pack] Stochastic and RSI` |
| Nombre corto | `GEN82 Stoch+RSI` |
| Tipo de cálculo | Oscilador |
| Script | Versión 0.2.1.0 (ver control de cambios) |

---

## Cómo se añade

1. Abre el gráfico del activo, en el marco con el que operes.
2. Pega el código del `.pine` en el editor de Pine de TradingView y pulsa «Añadir al gráfico».
3. Se dibuja en un panel propio debajo del precio, con el nombre «GEN82 Stoch+RSI». Lleva dos indicadores juntos: el estocástico (líneas %K y %D) y el RSI.

## Ajustes

Cuatro grupos: «Estocástico», «RSI», «Aspecto» e «Info». Los ajustes de cálculo llevan una explicación al pasar el ratón (tooltip).

| Ajuste | Por defecto | Qué hace | Cuándo tocarlo |
|---|---|---|---|
| %K longitud (velas) | 18 | Velas del rango (máximo y mínimo) sobre el que se mide el cierre; de 1 a 500. Menos velas, más nervioso; más velas, más suave | `[Aportado]`: 18 es el valor atribuido a Pablo Gil. Cava trabaja con 14 (EA V.1.1, p. 141) |
| %K suavizado (velas) | 9 | Media simple que suaviza la línea %K; de 1 a 200. Con 1 no se suaviza | `[Aportado]`: 9 es el valor atribuido a Gil |
| %D suavizado (velas) | 5 | Media simple de %K que da la línea %D; de 1 a 200 | `[Aportado]`: 5 es el valor atribuido a Gil. Cava usa 3 (EA V.1.1, p. 143) |
| Periodo RSI (velas) | 14 | Velas con las que se calcula el RSI; de 1 a 500. Menos velas, más nervioso; más velas, más suave | 14 es uno de los tres que cita Cava: 7, 9 o 14 (EA VI.2, p. 166) |
| Fuente RSI | close | Serie sobre la que se calcula el RSI | Casi nunca: lo habitual es el cierre |
| Color línea %K / %D / RSI | azul / naranja / cian | Color de cada línea | A gusto: solo cambia el dibujo |

El grupo «Info» trae un resumen de solo lectura. Los niveles horizontales (80, 20, 70, 30 y 50) van fijos: no son ajustes.

## Equivalencia en tiempo

Son velas, no días. Con 5 sesiones por semana:

| Ajuste | Valor | En diario | En semanal |
|---|---|---|---|
| %K longitud (velas) | 18 | 18 sesiones, casi 4 semanas | 18 semanas, unos 4 meses |
| %K suavizado (velas) | 9 | 9 sesiones, casi 2 semanas | 9 semanas, unos 2 meses |
| %D suavizado (velas) | 5 | 5 sesiones, una semana | 5 semanas, más de un mes |
| Periodo RSI (velas) | 14 | 14 sesiones, casi 3 semanas | 14 semanas, unos 3 meses |

## Colores y marcas

| Elemento | Color o forma | Qué indica |
|---|---|---|
| %K | Línea azul, grosor 1 | El estocástico rápido, suavizado con la media del ajuste: dónde cierra el precio dentro del rango de las últimas velas, de 0 a 100 |
| %D | Línea naranja discontinua, grosor 1 | La media de %K: la línea lenta |
| RSI | Línea cian, grosor 1 | El RSI de la fuente elegida (el cierre por defecto), de 0 a 100 |
| Nivel 80 | Línea gris discontinua | Nivel alto del estocástico |
| Nivel 20 | Línea gris discontinua | Nivel bajo del estocástico |
| Nivel 70 | Línea cian discontinua | Nivel alto del RSI |
| Nivel 30 | Línea cian discontinua | Nivel bajo del RSI |
| Nivel 50 | Línea gris continua | Centro del panel |

No dibuja triángulos, círculos ni otras marcas sobre el gráfico.

## Alertas

Este script no define alertas.

## Marcos temporales

El del gráfico: el script no fuerza ninguno y no pide símbolos externos.

---

## Control de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.2.0.0 | 2026-11-22 | Versión anterior, en el formato antiguo (la versión iba en el cuerpo del documento y no había control de cambios). Describía el script 0.1.1.0 |
| 0.3.0.0 | 2026-12-13 | Pasa al formato de las plantillas 0.4.0.0: secciones de cómo se añade, ajustes con «cuándo tocarlo», equivalencia en tiempo, colores y marcas, alertas y marcos. Quita las referencias internas (hoja G4, tareas pendientes) y la lectura de señales, que pasa a la guía técnica. Añade los límites de los ajustes, las atribuciones `[Aportado]` y la comparación con Cava (EA V.1.1, p. 141 y p. 143; VI.2, p. 166). Describe el script 0.1.1.0 |
| 0.4.0.0 | 2026-12-19 | Alineada con el script 0.2.0.0: los niveles 70 y 30 del RSI pasan a discontinuos (norma de trazo); %D pasa a discontinua y el RSI de morado a cian (el morado se confundía con el azul de %K con daltonismo) |
| 0.5.0.0 | 2026-12-20 | Alineada con el script 0.2.1.0: %K pasa al azul de JLC62 y JLC82 (`#2962FF`) y los niveles 80 y 20 del estocástico, de rojo y verde a gris |
