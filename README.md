# Análisis de Portafolios y Valoración CAPM

Código en Python para el proyecto final de **Teoría del Seguro** (Opción 3: Inversión en tres activos inciertos más el mercado). El script aplica el modelo de elección media-varianza de Hal Varian y el CAPM sobre una ventana de 60 rendimientos mensuales equiprobables (π<sub>s</sub> = 1/60), que va de diciembre de 2021 a noviembre de 2026 (tomando los precios de cierre de noviembre de 2021 como base).

## Activos del portafolio

Trabajamos con tres acciones de distintos sectores en Estados Unidos, el S&P 500 como referencia del mercado y los bonos del Tesoro a 13 semanas como tasa libre de riesgo:

| Clave | Ticker | Instrumento | Papel en el análisis |
| :--- | :--- | :--- | :--- |
| **F** | `^IRX` | US Treasury Bill (13 sem.) | Activo libre de riesgo (r<sub>f</sub> mensual efectivo) |
| **M** | `^GSPC` | Índice S&P 500 | Mercado y volatilidad objetivo (σ<sub>M</sub>) |
| **A** | `MSFT` | Microsoft Corp. | Activo riesgoso (tecnología) |
| **B** | `MO` | Altria Group, Inc. | Activo riesgoso (consumo defensivo) |
| **C** | `NEM` | Newmont Corp. | Activo riesgoso (minería / oro) |

## Qué hace el código

El script descarga los precios ajustados de Yahoo Finance y resuelve paso a paso todos los puntos del reporte:

1. **Estadística básica:** Rendimiento esperado (r<sub>i</sub>), varianza (σ<sub>i</sub><sup>2</sup>) y desviación estándar (σ<sub>i</sub>) de cada serie.
2. **Precio del riesgo:** Pendiente p<sub>i</sub> = (r<sub>i</sub> − r<sub>f</sub>) / σ<sub>i</sub> para ver qué activo paga mejor por unidad de volatilidad.
3. **Combinaciones con F:** Rectas presupuestarias mezclando cada activo con el bono libre de riesgo para igualar la volatilidad del mercado (σ<sub>x</sub> = σ<sub>M</sub>), calculando tanto el peso x<sub>i</sub> como el rendimiento esperado r<sub>x</sub>.
4. **Diversificación (cartera P):** Covarianzas y correlaciones entre `MSFT`, `MO` y `NEM`, construcción de la cartera **P** ponderando por precio del riesgo (w<sub>i</sub> = p<sub>i</sub> / ∑ p<sub>j</sub>) y comparación de su volatilidad frente al promedio ponderado sin diversificar.
5. **Riesgo de mercado y CAPM:** Covarianza con el S&P 500, betas (β<sub>i</sub>), riesgo sistemático (β<sub>i</sub> · σ<sub>M</sub>), rendimiento ajustado por riesgo, rendimiento teórico de equilibrio (r<sub>i</sub><sup>*</sup>) y ubicación respecto a la recta de mercado.

## Archivos que genera

Al ejecutar el script se guardan cinco archivos CSV con los datos y desgloses numéricos, además de dos gráficas:

- `tabla_precios_mensuales.csv` — Precios de cierre ajustados (noviembre 2021 – noviembre 2026).
- `tasa_libre_riesgo_IRX.csv` — Serie mensual anualizada de `^IRX`.
- `tabla_rendimientos_mensuales.csv` — Probabilidad π<sub>s</sub> y los 60 rendimientos mensuales de cada activo.
- `tabla_resultados.csv` — Tabla resumen con todas las métricas estadísticas, pesos y resultados del CAPM.
- `tabla_operaciones_por_estado.csv` — Desglose mes por mes de desviaciones, productos cruzados y sumatorias para los anexos.
- `grafica_rectas_presupuestarias.png` — Rectas de combinación entre **F** y cada activo frente a σ<sub>M</sub>.
- `grafica_recta_de_mercado.png` — Posición de `MSFT`, `MO` y `NEM` respecto a la recta del CAPM.

## Cómo ejecutarlo

Necesitas **Python 3.9 o superior** con las siguientes librerías instaladas:

```bash
pip install numpy pandas matplotlib yfinance
```
