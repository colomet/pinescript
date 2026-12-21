# [GEN73 Management] ATR · Guía técnica

Qué dice la fuente, qué se ha añadido y cómo se lee. Cómo se ajusta, en la guía operativa.

| Campo | Valor |
|---|---|
| Código y familia | GEN73 · Gestión («¿cuándo salgo?») |
| Script | Versión 0.3.0.0 |
| Pine | v6 · indicador en panel aparte |
| Tipo de cálculo | Volatilidad |

---

## Qué dice la fuente

José Luis Cava, *El arte de especular*, cap. VIII «El movimiento direccional», VIII.3 y VIII.3.1, pp. 202-203 (paráfrasis): el rango verdadero, de Wilder, es el mayor de tres distancias (máximo menos mínimo de hoy; máximo de hoy menos cierre de ayer; cierre de ayer menos mínimo de hoy). Se expande y se contrae con la volatilidad, y Cava lo propone para medir márgenes en lugar de una cantidad fija, por ejemplo exigir que un escape recorra el doble del rango verdadero. En VIII.6.12.1 (pp. 226-227) lo usa en un sistema con el ADX: movimiento superior a 1,5 veces el rango verdadero del día anterior. **Cava no promedia el rango verdadero ni lo expresa en porcentaje.**

## Qué hace el script

Calcula el True Range con el cierre anterior y lo suaviza con la media elegida (RMA por defecto). Dibuja el resultado en unidades de precio (ATR) y dividido entre el cierre, en porcentaje (ATR %). Opcionalmente dibuja la línea de k veces el ATR (o ATR + k sigmas), además de esas series o en su lugar, para ver el margen del stop sin calcularlo a mano.

## Qué es de la fuente y qué no

| Elemento | Marca | Detalle |
|---|---|---|
| True Range (máximo-mínimo, máximo-cierre previo, cierre previo-mínimo) | Fuente | VIII.3, p. 202 |
| Usar el rango como margen que se adapta a la volatilidad | Fuente | VIII.3.1, p. 203 |
| Promediarlo (ATR), longitud 14 y suavizado RMA | [Aportado] | Cálculo habitual del ATR; Cava no lo promedia |
| ATR en % del cierre | [Aportado] | Para comparar activos o épocas; no está en Cava |
| Líneas de k veces el ATR (hasta tres; k = 1,5, 2 y 3 por defecto) | [Aportado] | Cava da el doble del rango verdadero para validar un escape (p. 203); como stop no da múltiplo [Hueco declarado]. El número de líneas y el 3 son elección de Antonio |
| Unidad «Sigma del ATR» (ATR + k × desviación típica del ATR) | [Aportado] | Medida estadística habitual; no está en Cava |

## Cómo se lee

- Línea más alta: más volatilidad; más baja: menos. Es un tamaño, no una dirección.
- Como margen de un stop o de un escape: un múltiplo del ATR en unidades de precio (serie «ATR»). Cava da el doble del rango verdadero para validar un escape (p. 203); para stops no da múltiplo [Hueco declarado]. JLC71 propone 0,3 y 0,5 × ATR [Propuesta] como margen bajo soporte o media.
- Para comparar activos o épocas, el ATR % (el ATR de precio no es comparable entre activos de distinto precio).
- Líneas k (discontinuas, mismo color que su serie): la distancia del stop. Con k1 = 1,5 es una vez y media el ATR; el nivel del stop es esa distancia restada (largos) o sumada (cortos) al precio de referencia que elijas. La línea no es un precio.
- Con la unidad «Sigma»: ATR + k × σ(ATR). Compara el ATR con su propia variación (volatilidad anormalmente alta); no es un stop.

## Qué no dice

No da dirección, ni señal de compra o venta, ni el nivel del stop: da la volatilidad con la que dimensionarlo. El múltiplo lo decides tú.

## Solapamientos

JLC71 (calcula su propio ATR para los márgenes de sus reglas) y JLC91 (idem, en el backtest); ATR nativo de TradingView. Aporta sobre el nativo: modo dual (precio y %), cuatro suavizados y el panel con el valor de la última vela.

## Detalles de cálculo

- `ta.tr(true)`: True Range con cierre anterior; en la primera vela no hay cierre previo y se queda con máximo menos mínimo.
- Las cuatro medias (RMA, SMA, EMA y WMA) se calculan siempre y después se elige una; el valor es el mismo que calcular solo la elegida.
- ATR % = ATR / cierre × 100, con guarda de cierre cero.
- Líneas k (1 a 3, cada una con su k): `k × ATR` (unidad Múltiplo) o `ATR + k × ta.stdev(ATR, sigma velas)` (unidad Sigma); en % = línea / cierre × 100, con guarda de cierre cero. La desviación típica se calcula siempre, aunque no se use.
- Modo de la línea: «Además» dibuja la serie base y la línea k; «En lugar» oculta la serie base (pero el panel muestra «Oculto») y deja la línea k; «No mostrar» deja el script como la 0.1.1.0.
- Número de líneas: «Líneas de múltiplo» (1, 2 o 3) solo decide cuáles de los seis `plot` k se dibujan (los `plot` de las líneas 2 y 3 valen `na` si no están activas); el cálculo de las tres se hace siempre. La línea 1 conserva los títulos de `plot` de la 0.2.x.
- Línea de estado (junto al título): los ajustes llevan `display.none`, salvo la longitud; los k activos salen de tres `plot` sin dibujo («k1», «k2», «k3», `display.status_line`) que valen `na` si su línea no está activa o con «No mostrar». Resultado: «GEN73 ATR 14 1.5 2 3» (con las tres líneas).
- Trazo: las líneas k son derivadas de su serie, así que va discontinua de grosor 1 y del mismo color (N107 §1).
- Escala: ATR y ATR % comparten panel y escala (Pine no permite dos ejes). En un activo de precio alto, el ATR % queda cerca de cero: usa «Solo ATR %».

---

## Control de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1.0.0 | 2026-12-19 | Creación. Describe el script 0.1.0.0 |
| 0.1.1.0 | 2026-12-19 | El script pasa de GEN73 a GEN75 (el número 73 lo ocupa otro script). Describe el script 0.1.1.0 |
| 0.2.0.0 | 2026-12-20 | Línea de k veces el ATR y unidad Sigma. Describe el script 0.2.0.0 |
| 0.2.1.0 | 2026-12-20 | El script vuelve de GEN75 a GEN73 (el otro GEN73, CanalFiboATR, no existe): solo cambian el número, el título y el nombre corto. Describe el script 0.2.1.0 |
| 0.2.2.0 | 2026-12-20 | El valor por defecto de k pasa de 2 a 1,5 (pedido de Antonio). Describe el script 0.2.2.0 |
| 0.2.3.0 | 2026-12-20 | El panel pasa a letra Diminuto (estándar de tablas) con el ajuste «Tamaño de texto». Describe el script 0.2.3.0 |
| 0.2.4.0 | 2026-12-20 | El tamaño de texto por defecto del panel pasa a Pequeño. Describe el script 0.2.4.0 |
| 0.3.0.0 | 2026-12-21 | Hasta tres líneas de k veces el ATR (k1 = 1,5, k2 = 2, k3 = 3). Describe el script 0.3.0.0 |
