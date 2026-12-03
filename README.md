# Análisis de Portafolios y Valoración CAPM

Este repositorio contiene el código en Python del proyecto final de **Teoría del Seguro** (Opción 3: Inversión en tres activos inciertos más el mercado). El script implementa el enfoque de elección media-varianza de Hal Varian y el Modelo de Valoración de Activos Financieros (CAPM) sobre una serie histórica de $N = 60$ rendimientos mensuales equiprobables ($\pi_s = 1/60$), de octubre de 2021 a octubre de 2026.

## Activos incluidos

El análisis evalúa tres acciones estadounidenses de sectores distintos frente al índice general del mercado y a un instrumento gubernamental libre de riesgo:

| Clave | Ticker | Instrumento / Emisora | Rol en el modelo |
| :--- | :--- | :--- | :--- |
| **F** | `^IRX` | US Treasury Bill (13 semanas) | Activo libre de riesgo ($r_f$ mensual efectivo) |
| **M** | `^GSPC` | Índice S&P 500 | Portafolio de mercado y volatilidad objetivo ($\sigma_M$) |
| **A** | `MSFT` | Microsoft Corporation | Activo riesgoso — Tecnología y crecimiento |
| **B** | `MO` | Altria Group, Inc. | Activo riesgoso — Consumo defensivo y dividendos |
| **C** | `NEM` | Newmont Corporation | Activo riesgoso — Minería y cobertura en oro |

## Estructura del cálculo

El programa ejecuta los trece requerimientos cuantitativos del informe en secuencia:

1. **Momentos individuales:** Calcula el rendimiento esperado ($r_i$), la varianza ($\sigma_i^2$) y la desviación estándar ($\sigma_i$) de cada activo.
2. **Precio del riesgo:** Obtiene la pendiente $p_i = (r_i - r_f) / \sigma_i$ e identifica el activo con mayor compensación por unidad de riesgo.
3. **Rectas presupuestarias:** Combina cada activo con $F$ para igualar la volatilidad del mercado ($\sigma_x = \sigma_M$) y determina la proporción invertida $x_i$ junto con el rendimiento resultante $r_x$.
4. **Diversificación y cartera $P$:** Calcula covarianzas y correlaciones entre pares de activos riesgosos, asigna pesos en proporción al precio del riesgo ($w_i = p_i / \sum p_j$) y mide la reducción de desviación estándar frente al promedio ponderado sin diversificar.
5. **Riesgo sistemático y CAPM:** Estima la covarianza con el mercado, el coeficiente beta ($\beta_i$), la cantidad de riesgo de mercado ($\beta_i \sigma_M$), el rendimiento ajustado por riesgo, el rendimiento de equilibrio ($r_i^*$) y la posición de cada acción respecto a la Recta del Mercado de Valores.

## Archivos generados

Al correr el script, el programa exporta cinco tablas de respaldo en formato CSV y dos gráficas en alta resolución:

* `tabla_precios_mensuales.csv`: Precios de cierre ajustados por dividendos y *splits* de `M`, `A`, `B` y `C`.
* `tasa_libre_riesgo_IRX.csv`: Serie histórica anualizada del bono del Tesoro a 13 semanas (`^IRX`).
* `tabla_rendimientos_mensuales.csv`: Matriz con la probabilidad $\pi_s$ y los 60 rendimientos simples mensuales.
* `tabla_resultados.csv`: Resumen con todos los indicadores estadísticos, pesos y métricas CAPM.
* `tabla_operaciones_por_estado.csv`: Desglose completo de desviaciones, productos cruzados y sumatorias por mes.
* `grafica_rectas_presupuestarias.png`: Rectas de combinación entre $F$ y cada activo frente a la volatilidad objetivo $\sigma_M$.
* `grafica_recta_de_mercado.png`: Posición de `MSFT`, `MO` y `NEM` frente a la Recta del Mercado de Valores (CAPM).

## Requisitos y ejecución

El código requiere **Python 3.9 o superior** y las siguientes bibliotecas:

```bash
pip install numpy pandas matplotlib yfinance
