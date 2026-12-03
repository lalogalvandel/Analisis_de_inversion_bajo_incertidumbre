# Análisis de Portafolios y Valoración CAPM

Código en Python para el proyecto final de **Teoría del Seguro** (Opción 3: Inversión en tres activos inciertos más el mercado). El script aplica el modelo de elección media-varianza de Hal Varian y el CAPM sobre una ventana de **60 rendimientos mensuales** equiprobables ($\pi_s = 1/60$), que va de **diciembre de 2021 a noviembre de 2026** (tomando los precios de cierre de noviembre de 2021 como base).

## Activos del portafolio

Trabajamos con tres acciones de distintos sectores en Estados Unidos, el S&P 500 como referencia del mercado y los bonos del Tesoro a 13 semanas como tasa libre de riesgo:

| Clave | Ticker | Instrumento / Emisora | Papel en el análisis |
| :--- | :--- | :--- | :--- |
| **F** | `^IRX` | US Treasury Bill (13 semanas) | Activo libre de riesgo ($r_f$ mensual efectivo) |
| **M** | `^GSPC` | Índice S&P 500 | Mercado y volatilidad objetivo ($\sigma_M$) |
| **A** | `MSFT` | Microsoft Corporation | Activo riesgoso (tecnología) |
| **B** | `MO` | Altria Group, Inc. | Activo riesgoso (consumo defensivo) |
| **C** | `NEM` | Newmont Corporation | Activo riesgoso (minería / oro) |

## Qué hace el código

El script descarga los precios ajustados de Yahoo Finance y resuelve paso a paso todos los puntos del reporte:

1. **Estadística básica:** Rendimiento esperado ($r_i$), varianza ($\sigma_i^2$) y desviación estándar ($\sigma_i$) de cada serie.
2. **Precio del riesgo:** Pendiente $p_i = (r_i - r_f) / \sigma_i$ para ver qué activo paga mejor por unidad de volatilidad.
3. **Combinaciones con $F$:** Rectas presupuestarias mezclando cada activo con el bono libre de riesgo para igualar la volatilidad del mercado ($\sigma_x = \sigma_M$), calculando tanto el peso $x_i$ como el rendimiento esperado $r_x$.
4. **Diversificación (cartera $P$):** Covarianzas y correlaciones entre `MSFT`, `MO` y `NEM`, construcción de la cartera $P$ ponderando por precio del riesgo ($w_i = p_i / \sum p_j$) y comparación de su volatilidad frente al promedio ponderado sin diversificar.
5. **Riesgo de mercado y CAPM:** Covarianza con el S&P 500, betas ($\beta_i$), riesgo sistemático ($\beta_i \sigma_M$), rendimiento ajustado por riesgo, rendimiento teórico de equilibrio ($r_i^*$) y ubicación respecto a la recta de mercado.

## Archivos que genera

Al ejecutar el script se guardan cinco archivos CSV con los datos y desgloses numéricos, además de dos gráficas:

- `tabla_precios_mensuales.csv`: Precios de cierre ajustados (noviembre 2021 – noviembre 2026).
- `tasa_libre_riesgo_IRX.csv`: Serie mensual anualizada de `^IRX`.
- `tabla_rendimientos_mensuales.csv`: Probabilidad $\pi_s$ y los 60 rendimientos mensuales de cada activo.
- `tabla_resultados.csv`: Tabla resumen con todas las métricas estadísticas, pesos y resultados del CAPM.
- `tabla_operaciones_por_estado.csv`: Desglose mes por mes de desviaciones, productos cruzados y sumatorias para los anexos.
- `grafica_rectas_presupuestarias.png`: Rectas de combinación entre $F$ y cada activo frente a $\sigma_M$.
- `grafica_recta_de_mercado.png`: Posición de `MSFT`, `MO` y `NEM` respecto a la recta del CAPM.

## Cómo ejecutarlo

Necesitas **Python 3.9 o superior** con las siguientes librerías instaladas:

```bash
pip install numpy pandas matplotlib yfinance
