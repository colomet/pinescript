# [GEN76 Management] Supertrend and Chandelier pullbacks · Guía operativa

Cómo se añade y se ajusta. Qué mide y cómo se lee, en la guía técnica.

| Campo | Valor |
|---|---|
| Título en TradingView | `[GEN76 Management] Supertrend and Chandelier pullbacks` |
| Nombre corto | `GEN76 Pullback` |
| Tipo de cálculo | Volatilidad, Seguidor de tendencia |
| Script | Versión 0.2.4.0 (ver control de cambios) |

---

## Cómo se añade

1. Abre el gráfico del activo, en el marco con el que operes.
2. En Indicadores, busca el título o el nombre corto y añádelo.
3. Queda en un panel debajo del precio, donde se dibuja el ATR en porcentaje. El Supertrend, el Chandelier, el fondo y las marcas se dibujan sobre las velas.
4. Es solo para largos: en tendencia bajista no se dibuja ninguna línea.

## Ajustes

Cinco grupos: «ATR», «Supertrend», «Chandelier», «Estilos y colores» e «Info». Los ajustes que cambian el valor llevan una explicación al pasar el ratón (tooltip). Ninguna cifra es de Cava `[Aportado]`.

| Ajuste | Por defecto | Qué hace | Cuándo tocarlo |
|---|---|---|---|
| ATR · Longitud (velas) | 14 | Velas del ATR que usan a la vez el Supertrend, el Chandelier y el ATR en % del panel (1 a 500) | Mismo valor por defecto que GEN73, JLC71 y JLC91: no lo cambies si quieres comparar. Menos velas: niveles más pegados al precio |
| Supertrend · Múltiplo del ATR | 3,0 | Distancia entre el precio y la línea, en veces el ATR | Más múltiplo: más aire, menos roturas falsas, salida más tardía |
| Chandelier · Máximo de (velas) | 22 | Velas del máximo reciente del que cuelga el Chandelier | 22 velas son un mes en diario |
| Chandelier · Múltiplo del ATR | 3,0 | Chandelier = máximo reciente menos este múltiplo del ATR | Menos múltiplo: saltan más correcciones pequeñas; más múltiplo: solo las profundas |
| Mostrar panel informativo | Sí | Tabla en el panel de abajo con el estado y los valores de la última vela | Quítalo si estorba. Solo dibujo |
| Mostrar la línea ATR % × múltiplo suave | Sí | Segunda línea discontinua del panel de abajo (ATR % × el múltiplo suave del Supertrend, ×3) | Quítala si solo quieres la de ×1,5. Solo dibujo |
| Tamaño de texto | Pequeño | Tamaño de la letra de la tabla: Diminuto, Pequeño o Normal | Estándar de los Pine: Pequeño. Solo dibujo |
| Fondo en corrección | Sí | Fondo naranja tenue en las velas en corrección | Quítalo si estorba. Solo dibujo |
| Colores | Azul, marrón claro, magenta | Color del Supertrend, del Chandelier y del ATR % | A gusto: solo cambia el dibujo |

El grupo «Info» trae un resumen de solo lectura.

## Equivalencia en tiempo

Son velas, no días. Con 5 sesiones por semana:

| Ajuste | Valor | En diario | En semanal |
|---|---|---|---|
| ATR (los tres usos) | 14 | Unas 3 semanas | 14 semanas |
| Máximo del Chandelier | 22 | Un mes | Unos 5 meses |

Sin velas suficientes cargadas, los niveles no tienen valor.

## Colores y marcas

| Elemento | Color, forma y trazo | Qué indica |
|---|---|---|
| Supertrend | Línea azul fina, cortada donde no hay subida, sobre el precio | Nivel de la tendencia alcista; si el cierre lo pierde, la subida se rompe |
| Chandelier | Línea marrón clara fina, cortada, sobre el precio | Máximo reciente menos el múltiplo del ATR; si el cierre cae por debajo, hay corrección |
| ATR % × múltiplo | Dos líneas magenta discontinuas finas (la de ×3, suave) en el panel de abajo, con el signo % | ATR % por los múltiplos del Supertrend (×1,5 y ×3): a cuántos % del cierre caen los niveles |
| ATR en % | Línea magenta continua gruesa (la serie principal de su panel), con el signo %, en el panel de abajo | Volatilidad media como porcentaje del cierre |
| Fondo naranja tenue | Sobre el precio | Corrección en curso |
| Círculo naranja | Marca de aviso, sobre la vela | Empieza una corrección |
| Triángulo verde | Marca, bajo la vela | La corrección termina: el cierre recupera el Chandelier |
| Aspa verde tenue | Marca, bajo la vela | Se rompió el Supertrend: fin de la subida |

## Alertas

Tres alertas, una vez por cambio y con la vela cerrada:

1. `GEN76 Pullback · empieza corrección`
2. `GEN76 Pullback · termina corrección`
3. `GEN76 Pullback · Supertrend roto`

Para crearlas: botón de alerta, condición «[GEN76 Management] Supertrend and Chandelier pullbacks», elige una de las tres y, en «Disparador», «Solo una vez por cierre de vela».

## Marcos temporales

Se calcula con las velas del marco del gráfico. Cambiar de marco cambia los niveles y el ATR. Los mismos parámetros en todos los marcos.

---

## Control de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1.0.0 | 2026-12-20 | Creación. Describe el script 0.1.0.0 |
| 0.2.0.0 | 2026-12-20 | Dos niveles por línea (×1,5 manda, ×3 suave); Chandelier marrón y ATR % magenta (como GEN73). Cambian las señales |
| 0.2.1.0 | 2026-12-20 | Las menciones al ATR pasan de GEN75 a GEN73 (comentarios, tooltip de «ATR · Longitud» y guías). Cálculo, avisos y colores intactos. Describe el script 0.2.1.0 |
| 0.2.2.0 | 2026-12-20 | Panel de abajo: dos líneas discontinuas con el ATR % ×1,5 y ×3 (los múltiplos del Supertrend); casilla para ocultar la de ×3. Solo dibujo. Describe el script 0.2.2.0 |
| 0.2.3.0 | 2026-12-20 | Panel con letra Diminuto (estándar de tablas; ajuste «Tamaño de texto») y dos filas nuevas: ATR % ×1,5 y ×3. Solo dibujo. Describe el script 0.2.3.0 |
| 0.2.4.0 | 2026-12-20 | El tamaño de texto por defecto del panel pasa a Pequeño (Diminuto era demasiado pequeño). Describe el script 0.2.4.0 |

**Dos niveles por línea (0.2.0.0).** Supertrend y Chandelier se dibujan con dos múltiplos del ATR: ×1,5 (por defecto, el que manda: da la corrección, el fondo y los avisos) y ×3 (mismo color con transparencia, solo contexto; ajustable en «Transparencia del segundo nivel»). Colores: Supertrend azul, Chandelier marrón claro, ATR % magenta (el mismo magenta que el ATR % de GEN73).
