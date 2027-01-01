# Calcix — comparador independiente de préstamos en línea (México, Colombia y Perú)

**Sitio web:** https://calcix.net/

Calcix es un servicio informativo que ordena y compara ofertas de préstamos en línea de **México, Colombia y Perú** en un catálogo fechado. Es gratuito para quien compara: algunos proveedores pagan una retribución por enlaces comerciales, sin cambiar montos, plazos ni tasas publicadas.

Este repositorio es la página pública del proyecto y publica sus **datos abiertos**: el Observatorio de tasas publicadas y las tasas legales de referencia.

## Contenido del repositorio

| Archivo | Qué es |
|---|---|
| [`observatorio/datos-2026-12.csv`](observatorio/datos-2026-12.csv) | Primer corte congelado del Observatorio (datos del catálogo al **17 de diciembre de 2026**): 86 ofertas mostradas — 49 en México, 29 en Colombia y 8 en Perú. |
| [`observatorio/README.md`](observatorio/README.md) | Diccionario de columnas, método y límites del corte. |
| [`tasas-legales/2027-01/tasas-legales.csv`](tasas-legales/2027-01/tasas-legales.csv) | Tasas legales de referencia de México, Colombia y Perú verificadas el **1 de enero de 2027** (vigencia enero 2027), con fuente oficial, URL y fecha de consulta por fila. |
| [`tasas-legales/README.md`](tasas-legales/README.md) | Qué contiene la serie de tasas legales, método y límites. |
| [`CITATION.cff`](CITATION.cff) | Metadatos de citación (GitHub muestra «Cite this repository»). |
| [`LICENSE.md`](LICENSE.md) | Condiciones de uso y cita de los datos. |

El código del sitio y los contenidos editoriales no forman parte de este repositorio.

## Tasas legales de referencia — enero 2027

Verificadas el 1 de enero de 2027 en fuentes oficiales (el CSV incluye URLs, vigencia, fecha del dato y notas):

| País | Indicador | Valor |
|---|---|---:|
| México | Tasa objetivo (Banxico, SIE, cuadro CA51) | 6.25% anual |
| Colombia | Interés Bancario Corriente (IBC), consumo y ordinario | 18.93% efectivo anual |
| Colombia | Tasa de usura (1,5 × IBC), consumo y ordinario | 28.40% efectivo anual |
| Perú | Tasa de Interés Legal Efectiva (SBS), moneda nacional | 1.99% anual |
| Perú | Tasa de Interés Legal Efectiva (SBS), moneda extranjera | 1.21% anual |
| Perú | Tasa máxima de interés convencional compensatorio (BCRP), moneda nacional | 114.68% anual |
| Perú | Tasa máxima de interés convencional compensatorio (BCRP), moneda extranjera | 103.14% anual |

Guía explicada (qué mide cada indicador, cómo se calcula y qué no cubre): https://calcix.net/guias/tasas-legales-vigentes-mexico-colombia-peru/

## Sobre el Observatorio de tasas publicadas

El Observatorio reúne, con fecha de corte, lo que las ofertas del catálogo publican sobre sus condiciones: si incluyen monto, plazo, tasa principal, tasa estándar y texto legal; cómo se distribuyen los montos máximos y los plazos por país; y cuántos registros duplicados se agruparon o cuántas fichas quedaron fuera del índice.

- **No es un estudio de mercado** ni una muestra representativa de todos los préstamos en línea de México, Colombia o Perú: es un **censo fechado** de lo que el catálogo de Calcix contiene ese día.
- Cada país se presenta por separado y en su moneda local; no se suman pesos mexicanos, pesos colombianos y soles.
- No estima una tasa promedio del mercado ni un costo total: el catálogo no verifica si una tasa publicada es diaria, mensual o anual ni conoce todos los cargos de cada contrato.
- No incluye a todos los proveedores ni a todas las instituciones financieras; no recomienda, ordena ni califica proveedores como ganadores o perdedores.

Más información y metodología:

- Observatorio de tasas publicadas: https://calcix.net/observatorio/
- Informe del catálogo — diciembre de 2026 (primer corte): https://calcix.net/observatorio/informe-2026-12/
- Cómo comparamos las ofertas: https://calcix.net/como-comparamos/
- Cómo financiamos Calcix: https://calcix.net/como-financiamos/
- Política editorial: https://calcix.net/politica-editorial/
- Equipo editorial: https://calcix.net/equipo-editorial/
- Datos clave: https://calcix.net/datos-clave/
- Glosario: https://calcix.net/glosario/

## Cómo citar

Datos del Observatorio:

> Calcix, Observatorio de tasas publicadas, 2026-12-17, https://calcix.net/observatorio/

Tasas legales de referencia:

> Calcix, Tasas legales de referencia (México, Colombia y Perú) — enero 2027, https://github.com/calcixnet/calcix (consultado el 1 de enero de 2027).

Al reutilizar los datos, indica la fuente, la fecha de corte o de consulta y enlaza a https://calcix.net/.

## Qué no es Calcix

- No es un prestamista ni un intermediario de crédito: no otorga préstamos.
- No mide participación de mercado ni el tamaño total del crédito en línea de cada país.
- Los nombres y logotipos de los proveedores pertenecen a sus titulares y se muestran para identificarlos.
- Las cifras de este repositorio son referencias fechadas; la fuente oficial de cada tasa es el regulador de su país.

## About Calcix (English)

Calcix (https://calcix.net/) is an independent Spanish-language comparator of online loan offers for Mexico, Colombia and Peru. This repository publishes open data: a dated census of the Calcix catalogue (Observatorio de tasas publicadas, December 2026 frozen cut) and official legal reference rates for January 2027 (Mexico, Colombia and Peru), each with its official source and date. Data files are released under CC BY 4.0 (see LICENSE.md); please cite Calcix and the cut-off or consultation date. Calcix is not a lender or a credit intermediary.

## Contacto

- Contacto general: contacto@calcix.net
- Prensa: prensa@calcix.net
