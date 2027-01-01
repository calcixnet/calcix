# Observatorio de tasas publicadas — datos

Corte congelado de diciembre de 2026 (primer corte del informe). Datos del catálogo de Calcix al **17 de diciembre de 2026**.

- Publicación web: https://calcix.net/observatorio/
- Informe: https://calcix.net/observatorio/informe-2026-12/

## Archivos

| Archivo | Fecha de corte | Filas | Notas |
|---|---|---:|---|
| `datos-2026-12.csv` | 2026-12-17 | 81 | Corte congelado (82 líneas con cabecera): no se recalcula cuando cambia el catálogo. |

El sitio publica además una descarga «actual» que se recalcula con el catálogo: https://calcix.net/observatorio/datos.csv (no forma parte de este corte congelado).

## Diccionario de columnas

| Columna | Significado |
|---|---|
| `bloque` | Grupo de indicadores: `corte`, `cobertura`, `divulgacion`, `montos`, `plazos`, `tasas`, `higiene`. |
| `pais` | País al que aplica la fila (México, Colombia, Perú) o vacío en filas globales. |
| `moneda` | Moneda local del país: MXN, COP o PEN. |
| `metrica` | Nombre del indicador dentro del bloque. |
| `valor` | Valor del indicador (texto, entero o decimal según la fila). |
| `porcentaje` | Porcentaje sobre el `total` cuando la fila es una proporción. |
| `conteo` | Numerador de la proporción. |
| `total` | Denominador de la proporción (por ejemplo, opciones de marca). |

## Método en dos líneas

- La unidad de los bloques de divulgación, plazos y tasas es la **opción de marca**: los registros duplicados de un mismo proveedor se agrupan en una sola opción antes de calcular porcentajes; se muestran siempre `conteo` y `total` para reconstruir la proporción.
- En `montos` se usa el monto máximo que declara cada oferta (mínimo, cuartiles y máximo por interpolación lineal sobre los valores publicados); en `plazos`, tramos en días; en `tasas`, solo patrones de publicación (no se calculan promedios ni se comparan tasas como si fueran de mercado).
- Los bloques `higiene` resumen duplicados agrupados, valores fuera de rango descartados y fichas fuera del índice (noindex).

## Límites

No es un estudio de mercado ni una muestra representativa de todos los préstamos en línea de México, Colombia o Perú: es un censo fechado de lo que el catálogo de Calcix contiene el día del corte. Cada país se presenta en su moneda local; no se suman pesos mexicanos, pesos colombianos y soles. Los datos pueden cambiar sin aviso cuando los proveedores actualicen sus condiciones; la fecha de corte indica el momento exacto de esta publicación.

## Cita

> Calcix, Observatorio de tasas publicadas, 2026-12-17, https://calcix.net/observatorio/
