# [GEN63 Diagnostic] Bollinger bands · Guía técnica

Qué dice la fuente, qué se ha añadido y cómo se lee. Cómo se ajusta, en la guía operativa.

| Campo | Valor |
|---|---|
| Código y familia | GEN63 · Diagnóstico («¿cuándo entro?») |
| Script | Versión 0.2.1.0 |
| Pine | v6 · indicador sobre el precio (`overlay`) |

---

## Qué dice la fuente

José Luis Cava, *El arte de especular*, cap. VIII «El movimiento direccional», p. 220 (paráfrasis): con el ADX girado a la baja y por debajo de ambos DI, el mercado corrige o es lateral, y dan mejor resultado las bandas de Bollinger y los niveles de sobrecompra y sobreventa del RSI, el estocástico o el CCI. **Cava no da parámetros ni regla de señal** para las bandas sobre el precio.

## Qué hace el script

Media del precio más y menos *n* desviaciones típicas (bandas de Bollinger), con marcas en dos momentos:

- **Salida:** primera vela cuyo cierre queda fuera de la banda.
- **Regreso:** primera vela en que el cierre vuelve a entrar tras haber estado fuera.

## Qué es de la fuente y qué no

| Elemento | Marca | Detalle |
|---|---|---|
| Usarlo en mercado lateral | Fuente | p. 220 |
| Período 20 y desviación 2 | [Propuesta] | Cava da 20 y 2 para el ratio put/call (p. 64) y EMA 20 y 2 para el Rydex (p. 72); aquí se trasladan al precio |
| Tipo de media (SMA por defecto) | [Propuesta] | Cava no aclara el tipo en el put/call; usa EMA en el Rydex |
| Marcas de salida y regreso | [Elaboración] | Lectura que Cava aplica al put/call (p. 64), no al precio |
| Filtro ADX por debajo de ambos DI | [Hueco declarado] | Lo calcula JLC51; este script no, para no ser un pack (N105) |

## Cómo se lee

- Salida por arriba: el precio está caro respecto a su media reciente. Por abajo: barato.
- Regreso: el precio vuelve al interior de la banda. [Elaboración]: es la lectura que Cava aplica al put/call (p. 64).
- En tendencia el precio puede seguir pegado a la banda y las marcas dan falsas lecturas. Por eso la fuente lo pide con ADX a la baja y por debajo de ambos DI: leer junto a JLC51.

## Qué no dice

No da dirección, ni fuerza, ni orden de compra o venta. No se ha medido qué período o desviación rinde mejor: 20 y 2 son los valores de la fuente para otros indicadores.

## Solapamientos

JLC12 (mismas bandas sobre el put/call), GEN43 (opción de bandas sobre una media) y las bandas nativas de TradingView. Aporta sobre las nativas: marcas de salida y regreso, y alertas.

## Detalles de cálculo

- SMA, EMA y desviación se calculan siempre; después se elige la media.
- Las marcas son cambios de estado (no una por vela fuera): evitan ráfagas.
- Forma «Contorno»: carácter de texto (○ △ ▽); Pine no dibuja formas huecas.

---

## Control de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1.0.0 | 2026-12-13 | Creación. Describe la versión 0.2.0.0 del script |
| 0.2.0.0 | 2026-12-20 | Alineada con el script 0.2.1.0: las bandas y su relleno pasan al azul `#2962FF` |
