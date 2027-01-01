# Tasas legales de referencia — serie mensual

Tasas legales de referencia de México, Colombia y Perú verificadas en fuentes oficiales. Cada carpeta `AAAA-MM/` contiene el archivo `tasas-legales.csv` del mes correspondiente.

| Carpeta | Verificado | Archivo |
|---|---|---|
| `2027-01/` | 2027-01-01 | [`2027-01/tasas-legales.csv`](2027-01/tasas-legales.csv) |

## Diccionario de columnas

| Columna | Significado |
|---|---|
| `pais` | México, Colombia o Perú. |
| `indicador` | Nombre del indicador y, cuando aplica, modalidad. |
| `valor` | Cifra publicada (número, sin separador de miles). |
| `unidad` | `% anual` o `% efectivo anual`. |
| `vigencia_inicio`, `vigencia_fin` | Periodo de vigencia certificado (vacío si la fuente no fija un periodo mensual). |
| `fecha_dato` | Fecha del dato en la fuente (última observación, fecha del certificado o fecha que muestra la página). |
| `fuente` | Autoridad y documento. |
| `url_fuente` | Enlace oficial. |
| `consultado` | Fecha en que Calcix verificó el dato. |
| `nota` | Aclaraciones de vigencia o cálculo. |

## Límites

- Son **referencias legales**, no la tasa de un préstamo concreto ni un costo total: la tasa de una oferta se confirma en su contrato o cotización (tasa con periodo, cargos y CAT/TCEA).
- La tasa de usura de Colombia es un límite derivado: 1,5 veces el IBC certificado.
- En Perú, la Tasa de Interés Legal Efectiva y la tasa máxima de interés convencional compensatorio son referencias distintas y no equivalentes.
- Los valores pueden cambiar cuando la autoridad publica una nueva certificación: revisa siempre la fecha de consulta y la fuente oficial.

## Fuentes oficiales

- México: Banco de México, SIE, cuadro CA51 — https://www.banxico.org.mx/SieInternet/consultarDirectorioInternetAction.do?sector=18&accion=consultarCuadroAnalitico&idCuadro=CA51
- Colombia: Superintendencia Financiera de Colombia (certificación del IBC), publicada en el sitio de la DIAN — https://www.dian.gov.co/normatividad/TIM/Tasa-de-usura-Resolucion-002148-29-12-2026.pdf
- Perú: SBS (Tasa de Interés Legal Efectiva) — https://www.sbs.gob.pe/app/pp/EstadisticasSAEEPortal/Paginas/TILegalEfectiva.aspx
- Perú: BCRP (tasas máximas de interés compensatorio) — https://www.bcrp.gob.pe/sistema-financiero/tasas-maximas-de-interes-compensatorio.html

Guía con la explicación completa de cada indicador: https://calcix.net/guias/tasas-legales-vigentes-mexico-colombia-peru/

## Cita

> Calcix, Tasas legales de referencia (México, Colombia y Perú) — enero 2027, https://github.com/calcixnet/calcix (consultado el 1 de enero de 2027).
