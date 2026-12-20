# [GEN76 Management] Supertrend and Chandelier pullbacks · Guía técnica

Qué es, de dónde sale y cómo se lee. Cómo se ajusta, en la guía operativa.

| Campo | Valor |
|---|---|
| Código y familia | GEN76 · Gestión («¿cuándo salgo?») |
| Procedencia | GEN: Cava no trata el Supertrend ni el Chandelier; todo el cálculo es `[Aportado]` |
| Script | Versión 0.2.4.0 |
| Pine | v6 · indicador en panel aparte; niveles, fondo y marcas sobre el precio con `force_overlay` |
| Tipo de cálculo | Volatilidad, Seguidor de tendencia |

---

## Qué es

Un detector de correcciones dentro de una subida, solo para largos. Combina dos niveles de salida basados en el ATR y muestra, en el panel de abajo, el ATR como porcentaje del cierre:

- **Supertrend**: línea que sigue la tendencia alcista a una distancia de varios ATR. Si el cierre la pierde, la subida se da por rota.
- **Chandelier Exit** de largos: máximo reciente menos un múltiplo del ATR. Es un nivel más ceñido a los máximos: si el cierre cae por debajo mientras el Supertrend sigue alcista, hay una corrección dentro de la subida.
- **ATR en %**: cuánto se mueve una vela, en porcentaje del cierre; sirve para dimensionar el margen y comparar activos.

Los dos niveles son stops del mismo tipo, basados en el ATR: cuentan como un solo indicador (N105) `[Interpretación]`.

## Qué dice la fuente

Cava, *El arte de especular*, no trata el Supertrend ni el Chandelier [Verificado: búsqueda en el texto del libro, 20/12/2026]. Su retroceso dentro de una tendencia alcista se mide contra la media exponencial de 20 sesiones (VIII.6.6, p. 217; ver GEN43 y JLC61); aquí se mide con niveles de ATR. Supertrend y Chandelier Exit son indicadores de uso general; autoría no confirmada `[Por confirmar]`. Por eso es GEN y todas las cifras son `[Aportado]`.

## Qué se ve en el gráfico

| Elemento | Qué es | Cómo leerlo |
|---|---|---|
| Supertrend (azul, fina, sobre el precio) | Nivel de la tendencia alcista | Mientras el precio esté encima, la subida sigue |
| Chandelier (marrón claro, fina, sobre el precio) | Máximo reciente menos k × ATR | Cierre por debajo = corrección dentro de la subida |
| Fondo naranja tenue | Estado de corrección | Cierre bajo el Chandelier con el Supertrend alcista |
| ATR en % (magenta, panel de abajo) | ATR / cierre × 100 | Sube con la volatilidad |
| ● naranja | Empieza una corrección | Aviso, no señal |
| ▲ verde | Termina la corrección | Posible punto de reentrada `[Aportado]`; no es regla de Cava |
| ✕ verde tenue | Supertrend roto | La subida ha terminado según este criterio |

## Cómo funciona, paso a paso

1. Calcula el ATR de 14 velas, el mismo para los tres usos (como GEN73, JLC71 y JLC91), y el Supertrend (`ta.supertrend` ×3); dirección negativa = tendencia alcista.
2. Calcula el Chandelier: máximo de 22 velas menos 3 × ATR.
3. Corrección = Supertrend alcista y cierre por debajo del Chandelier.
4. Avisos por cambio de estado, con la vela cerrada: empieza la corrección, termina (el cierre recupera el Chandelier con el Supertrend alcista), o se rompe el Supertrend.
5. ATR en % = ATR / cierre × 100, con guarda de cierre cero. Mismo valor que GEN73 (ATR %).
6. ATR % × múltiplo = ATR % × el múltiplo del Supertrend (`stFactorInput` y `stFactorWideInput`, sin duplicar inputs). Discontinuas, grosor 1 (derivadas, N107). Si el Chandelier usa otro múltiplo, sus líneas no coinciden.

## Cómo leerlo en situaciones concretas

1. **Círculo naranja con el Supertrend lejos:** corrección dentro de la subida; el criterio sigue alcista.
2. **Círculo y poco después aspa:** la corrección acabó en ruptura de la tendencia.
3. **Triángulo tras el fondo naranja:** el precio recupera el Chandelier; la corrección se da por terminada.
4. **Supertrend roto sin círculo previo:** el Supertrend estaba por encima del Chandelier o la caída fue brusca; no hubo corrección aparte.
5. **ATR % alto:** más volatilidad: los niveles se alejan del precio.

## Cuándo usarlo y cuándo no

- **Sí:** en activos con subidas sostenidas, para ver correcciones y roturas sin mirar el precio vela a vela.
- **No:** en rangos laterales (el Supertrend se rompe y se recupera una y otra vez) ni como aviso de venta en cortos: es solo para largos.

## Qué NO dice

No es una señal de compra ni de venta de Cava. No sabe si tienes posición ni a qué precio entraste. No distingue una corrección sana de una ruptura hasta que se rompe el Supertrend. Los parámetros (ATR de 14 velas, Supertrend ×3, Chandelier de 22 velas ×3) son de uso general, no cifras de Cava ni optimizadas para tu activo.

## Detalles de cálculo

- `ta.supertrend(factor, atrPeriod)`; `isUp = dirección < 0`.
- Los `ta.*` se calculan fuera de condiciones.
- Los avisos usan `barstate.isconfirmed`; las líneas de la vela en curso se mueven con el cierre.
- Escala: el ATR en % está en su panel; los niveles, en la escala del precio.

---

## Marcas de procedencia

`[Aportado]` = de uso general, no de Cava · `[Interpretación]` = razonamiento propio · `[Por confirmar]` = sin comprobar.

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
