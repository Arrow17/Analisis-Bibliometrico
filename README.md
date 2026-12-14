# Análisis bibliométrico con Scopus y bibliometrix

![R](https://img.shields.io/badge/R-4.x-276DC3?logo=r&logoColor=white)
![bibliometrix](https://img.shields.io/badge/bibliometrix-R%20package-2E7D32)

Flujo de análisis bibliométrico a partir de una exportación BibTeX de Scopus: indicadores de producción científica, redes de colaboración entre autores y países, y coocurrencia de palabras clave para identificar los temas de un campo de investigación.

## Qué produce

- Resumen de producción: documentos por año, autores y fuentes más productivas, citas.
- Red de colaboración entre autores.
- Red de colaboración entre países (afiliación de los autores).
- Red de coocurrencia de palabras clave con detección de comunidades (walktrap).

## Qué demuestra

- Uso de `bibliometrix` para revisiones de literatura sistemáticas.
- Análisis de redes y detección de clusters temáticos.
- Un insumo reproducible para el estado del arte de una investigación.

## Uso

1. En Scopus, exporta los resultados de la búsqueda en formato BibTeX con todos los campos.
2. Guarda el archivo como `data/scopus.bib`.
3. Ejecuta:

```r
install.packages("bibliometrix")
source("Analisis_biblio.R")
```

Para una exploración interactiva también puedes usar `bibliometrix::biblioshiny()`.

## Referencias

- Aria, M. y Cuccurullo, C. (2017). bibliometrix: An R-tool for comprehensive science mapping analysis. *Journal of Informetrics*, 11(4), 959-975.
