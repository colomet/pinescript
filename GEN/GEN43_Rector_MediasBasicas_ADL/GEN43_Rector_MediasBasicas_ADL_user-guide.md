# [GEN43 Trend] Basic moving averages: SMA and EMA · Guía operativa

Cómo se añade y se ajusta. Qué dice la fuente y cómo se lee, en la guía técnica.

| Campo | Valor |
|---|---|
| Título en TradingView | `[GEN43 Trend] Basic moving averages: SMA and EMA` |
| Nombre corto | `GEN43 Basic MAs` |
| Tipo de cálculo | Tendencia |
| Script | Versión 0.3.1.0 (archivo `GEN43_Rector_MediasBasicas_ADL.pine`) |
| Probada en TradingView | Sí (Antonio, 21/12/2026: «funciona») |
| Validada en conector | No (límite de cuota diaria); auditor local: 0 errores, 0 avisos |

---

## Configuración por defecto (la de GEN43)

De serie salen **dos medias, las dos visibles y las dos a 50 velas**: Media 1 = SMA 50 (azul) y Media 2 = EMA 50 (morada). Suavizado apagado. Es la configuración recomendada para empezar: la SMA 50 viene de Pablo Gil y la EMA 50, de Alex Ruiz; las dos juntas muestran cuánto se separan en los giros.

## Cómo configurarlo bien

1. **Una sola media:** apaga la otra con su casilla «Mostrar». No hace falta quitar el indicador.
2. **Dos periodos distintos del mismo tipo** (p. ej. SMA 50 y SMA 200): pon tipo SMA en las dos y cambia el periodo de cada una.
3. **Otro tipo:** cambia «Tipo» de la media que quieras (SMA, EMA, WMA, SMMA (RMA), VWMA o HMA).
4. **Suavizado o bandas:** solo actúan sobre la Media 2. Elige un tipo distinto de «Ninguna» en el grupo «Suavizado de la Media 2».
5. **Marco:** el del gráfico. Los periodos son velas, no días: 50 velas = 10 semanas en diario y casi 1 año en semanal.
6. **VWMA** necesita volumen; sin volumen no se dibuja.

## Cómo se añade

1. Abre el gráfico del activo, en el marco con el que operes.
2. En Indicadores, busca el título o el nombre corto y añádelo.
3. Se dibuja sobre el precio: línea azul (Media 1), línea morada (Media 2) y, con suavizado, una línea naranja discontinua y, con «SMA + Bandas de Bollinger», dos bandas naranjas con relleno.

## Ajustes

Cada media tiene su grupo con los mismos siete ajustes. Todos llevan tooltip.

| Ajuste | Media 1 | Media 2 | Qué hace |
|---|---|---|---|
| Mostrar | Sí | Sí | Muestra u oculta la línea |
| Tipo | SMA | EMA | SMA, EMA, WMA, SMMA (RMA), VWMA o HMA |
| Longitud (velas) | 50 | 50 | De 1 a 1000. Menos velas: más rápida y más cruces falsos |
| Fuente | cierre | cierre | Serie sobre la que se calcula |
| Desplazamiento | 0 | 0 | De −500 a 500 velas; positivo = derecha (según la convención de Pine, sin comprobar en pantalla) |
| Color / grosor | #2962FF · 1 | #7B1FA2 · 1 | Solo dibujo |

### Suavizado de la Media 2

| Ajuste | Por defecto | Qué hace |
|---|---|---|
| Tipo | Ninguna | Media sobre la Media 2: Ninguna, SMA, SMA + Bandas de Bollinger, EMA, SMMA, WMA, VWMA o HMA |
| Longitud | 14 | Velas del suavizado y de la desviación típica de las bandas |
| Multiplicador de bandas | 2,0 | De 0,001 a 50; solo con «SMA + Bandas de Bollinger» |

## Colores y marcas

| Elemento | Color o forma | Qué indica |
|---|---|---|
| Media 1 | Línea azul | SMA 50 por defecto |
| Media 2 | Línea morada | EMA 50 por defecto |
| Media sobre la Media 2 | Línea naranja discontinua | Suavizado; solo si se elige |
| Bandas y relleno | Naranja atenuado | Solo con «SMA + Bandas de Bollinger» |

Sin marcas. No define alertas.

## Control de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.2.0.0 | 2026-12-21 | Alineada con el script 0.3.1.0: grosor 1 por defecto; probada por Antonio |
| 0.1.0.0 | 2026-12-21 | Creación: fusión de la guía de GEN43 (EMA 50) y de GEN47 (SMA 50). Script 0.3.0.0 |
