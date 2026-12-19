# [GEN75 Management] ATR · Guía técnica

Qué dice la fuente, qué se ha añadido y cómo se lee. Cómo se ajusta, en la guía operativa.

| Campo | Valor |
|---|---|
| Código y familia | GEN75 · Gestión («¿cuándo salgo?») |
| Script | Versión 0.1.1.0 |
| Pine | v6 · indicador en panel aparte |
| Tipo de cálculo | Volatilidad |

---

## Qué dice la fuente

José Luis Cava, *El arte de especular*, cap. VIII «El movimiento direccional», VIII.3 y VIII.3.1, pp. 202-203 (paráfrasis): el rango verdadero, de Wilder, es el mayor de tres distancias (máximo menos mínimo de hoy; máximo de hoy menos cierre de ayer; cierre de ayer menos mínimo de hoy). Se expande y se contrae con la volatilidad, y Cava lo propone para medir márgenes en lugar de una cantidad fija, por ejemplo exigir que un escape recorra el doble del rango verdadero. En VIII.6.12.1 (pp. 226-227) lo usa en un sistema con el ADX: movimiento superior a 1,5 veces el rango verdadero del día anterior. **Cava no promedia el rango verdadero ni lo expresa en porcentaje.**

## Qué hace el script

Calcula el True Range con el cierre anterior y lo suaviza con la media elegida (RMA por defecto). Dibuja el resultado en unidades de precio (ATR) y dividido entre el cierre, en porcentaje (ATR %).

## Qué es de la fuente y qué no

| Elemento | Marca | Detalle |
|---|---|---|
| True Range (máximo-mínimo, máximo-cierre previo, cierre previo-mínimo) | Fuente | VIII.3, p. 202 |
| Usar el rango como margen que se adapta a la volatilidad | Fuente | VIII.3.1, p. 203 |
| Promediarlo (ATR), longitud 14 y suavizado RMA | [Aportado] | Cálculo habitual del ATR; Cava no lo promedia |
| ATR en % del cierre | [Aportado] | Para comparar activos o épocas; no está en Cava |

## Cómo se lee

- Línea más alta: más volatilidad; más baja: menos. Es un tamaño, no una dirección.
- Como margen de un stop o de un escape: un múltiplo del ATR en unidades de precio (serie «ATR»). Cava da el doble del rango verdadero para validar un escape (p. 203); para stops no da múltiplo [Hueco declarado]. JLC71 propone 0,3 y 0,5 × ATR [Propuesta] como margen bajo soporte o media.
- Para comparar activos o épocas, el ATR % (el ATR de precio no es comparable entre activos de distinto precio).

## Qué no dice

No da dirección, ni señal de compra o venta, ni el nivel del stop: da la volatilidad con la que dimensionarlo. El múltiplo lo decides tú.

## Solapamientos

JLC71 (calcula su propio ATR para los márgenes de sus reglas) y JLC91 (idem, en el backtest); ATR nativo de TradingView. Aporta sobre el nativo: modo dual (precio y %), cuatro suavizados y el panel con el valor de la última vela.

## Detalles de cálculo

- `ta.tr(true)`: True Range con cierre anterior; en la primera vela no hay cierre previo y se queda con máximo menos mínimo.
- Las cuatro medias (RMA, SMA, EMA y WMA) se calculan siempre y después se elige una; el valor es el mismo que calcular solo la elegida.
- ATR % = ATR / cierre × 100, con guarda de cierre cero.
- Escala: ATR y ATR % comparten panel y escala (Pine no permite dos ejes). En un activo de precio alto, el ATR % queda cerca de cero: usa «Solo ATR %».

---

## Control de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1.0.0 | 2026-12-19 | Creación. Describe el script 0.1.0.0 |
| 0.1.1.0 | 2026-12-19 | El script pasa de GEN73 a GEN75 (el número 73 lo ocupa otro script). Describe el script 0.1.1.0 |
