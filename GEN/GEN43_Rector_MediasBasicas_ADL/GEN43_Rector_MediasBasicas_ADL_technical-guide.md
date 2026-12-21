# [GEN43 Trend] Basic moving averages: SMA and EMA · Guía técnica

Qué es el script, qué dice la fuente y cómo se lee lo que dibuja. La configuración, en la guía operativa.

| Campo | Valor |
|---|---|
| Procedencia | GEN. Fusión (21/12/2026) de GEN43 EMA 50 (periodo 50 de Alex Ruiz; base: indicador integrado «Moving Average Exponential» de TradingView) y GEN47 SMA 50 (periodo 50 de Pablo Gil, canal Pablo Gil Trader; `[Por confirmar]` contra el vídeo) |
| Script | Versión 0.3.1.0 (archivo `GEN43_Rector_MediasBasicas_ADL.pine`) |
| Probada en TradingView | Sí (Antonio, 21/12/2026: «funciona») |
| Validada en conector | No (cuota); auditor local sin errores |

---

## Qué es

Dos medias móviles del precio en un solo indicador, cada una con su tipo, periodo, fuente y desplazamiento. De serie, SMA 50 y EMA 50. Opcionalmente, un suavizado sobre la Media 2 con bandas de Bollinger. Sin señales ni alertas.

## Cifras y origen

| Cifra | Valor | Origen |
|---|---|---|
| Media 1 | SMA, 50 | `[Aportado]` Pablo Gil `[Por confirmar]` |
| Media 2 | EMA, 50 | `[Aportado]` Alex Ruiz |
| Suavizado | 14 | Plantilla de TradingView |
| Multiplicador de bandas | 2,0 | Plantilla de TradingView |
| Tipos WMA, SMMA, VWMA, HMA; reunir las dos medias; colores | — | `[Propuesta]` |

## Tipos de media

| Tipo | Cómo pesa cada vela | Función de Pine |
|---|---|---|
| SMA | Las N últimas, igual; retraso medio (N−1)/2 | `ta.sma` |
| EMA | Peso 2/(N+1) a la última; olvida poco a poco | `ta.ema` |
| WMA | Pesos lineales decrecientes | `ta.wma` |
| SMMA (RMA) | Peso 1/N; equivale a una EMA de 2N−1 | `ta.rma` |
| VWMA | Pondera por volumen; sin volumen no se dibuja | `ta.vwma` |
| HMA | Hull: combina WMA para reducir retraso | `ta.hma` |

## Cómo funciona

1. Calcula la Media 1 y la Media 2 con su tipo, periodo y fuente.
2. Todas las medias se calculan en todas las velas; el selector solo elige cuál se devuelve.
3. Con suavizado, calcula una media del tipo elegido sobre la Media 2 y, con «SMA + Bandas de Bollinger», la desviación típica de la Media 2 por el multiplicador (no la del precio).
4. El desplazamiento mueve solo la línea de su media.

## Lectura

| Lectura | Significa | No significa |
|---|---|---|
| Precio sobre la media | La media hace de soporte dinámico de fondo `[Elaboración]` | Señal de compra |
| EMA y SMA separadas | La EMA reacciona antes; hay un giro reciente `[Elaboración]` | Cambio de tendencia seguro |
| Bandas abiertas | La Media 2 ha variado mucho | Mucha dispersión del precio |

## Fusión

Sustituye a GEN43_Rector_EMA50 (0.2.1.0) y GEN47_Rector_SMA50_PGI (0.1.0.0). GEN46 (WMA 14) y GEN72/GEN42 no se tocan.
