# Plugin: Contratos Públicos
## Objetivo
## Flujo de datos
### Obtención de los datos
#### Contratación del Estado
#### Contratación autonómica
##### C.A. de Andalucía
##### C.A. de Aragón
##### C.A. del Principado de Asturias
##### C.A. de les Illes Balears
##### C.A. de Canarias
##### C.A. de Cantabria
##### C.A. de Castilla y León
##### C.A. de Castilla-La Mancha
##### C.A. de Catalunya
##### C.A. de la Comunitat Valenciana
##### C.A. de Extremadura
##### C.A. de Galicia
##### C.A. de Madrid
El enfoque utilizado para obtener los datos de contratación de la Comunidad Autónoma de Madrid es el [web scraping](https://es.wikipedia.org/wiki/Web_scraping) ya que no publican la totalidad de los datos de contratación de forma sencilla en un formato fácilmente descargable.
* Punto de partida: El punto de partida es el [Buscador Avanzado de Contratos](http://www.madrid.org/cs/Satellite?cid=1224915242285&pagename=PortalContratacion%2FPage%2FPCON_buscadorAvanzado) a partir del cual se realiza una búsqueda sin filtros para obtener la totalidad de los contratos disponibles en las bases de datos de la Administración autonómica.
* Enfoque: Por cada resultado en la tabla de resultados de la búsqueda, se extraen todos los campos disponibles en cada página de contrato.
* Parser: [Madrid Parser](https://github.com/hacklab-madrid-sur-hms/la_cienaga/blob/main/la_cienaga/plugins/la_cienaga_contratos_publicos/parsers/madrid/madrid_parser.py)
##### C.A. de la Región de Murcia
##### C.A. de la Comunidad Foral de Navarra
##### C.A. del País Vasco
##### C.A. de La Rioja
##### Ciudad Autónoma de Ceuta
##### Ciudad Autónoma de Melilla
#### Contratación local
### Transformación de los datos
### Persistencia de los datos
## Análisis
### Enfoque 1: Banderas rojas en la contratación
### Enfoque 2: Detección de tramas
## Visualización
## Referencias
* [Open Contracting Partnership](https://www.open-contracting.org/es)
* [Open Contracting Data Standard (OCDS)](https://standard.open-contracting.org/latest/es)