# Plugin: Contratos Públicos
## Objetivo
La contratación pública es uno de los procedimientos que más abiertos y susceptibles de control por parte de la sociedad civil debería estar y, por el contrario, tradicionalmente, era uno de los más cerrados y oscuros a pesar de ser el centro de las principales [tramas de corrupción y fraude](https://casos-aislados.com/tramas.php). Es cierto que la Ley 9/2017, de 8 de noviembre, de Contratos del Sector Público, o [LCSP](https://www.boe.es/buscar/act.php?id=BOE-A-2017-12902) [[Guía para principiantes](https://civio.es/quien-cobra-la-obra/guia-basica-de-la-ley-de-contratos-del-sector-publico-para-principiantes/)], mejoró algunos aspectos relativos a Transparencia y acceso pero existen algunos aspectos que [aún se puede mejorar bastante](https://civio.es/novedades/2017/10/19/la-huella-de-civio-en-una-contratacion-publica-mas-transparente/#recomendaciones-que-han-sido-ignoradas) [[Recomendaciones del Laboratorio de Innovación en Contratación Pública](https://civio.box.com/s/go25hbkuvn7xvqjmme4gslpxl5ztzzvs)]. 

Este *plugin* está pensado como un plugin de largo recorrido con el objetivo de desarrollar un sistema de extracción y análisis de toda la contratación pública del Estado (tanto a nivel estatal como autonómico como local).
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
Las banderas rojas, o señales de alerta, son señales de que algo es extrañamente inusual (o, igual, no tan inusual) y probablemente constitutivo de fraude en la contratación pública. Como señales de alarma que son, que un contrato público tenga una bandera roja no necesariamente significa que esté cometiendo algún tipo de fraude pero, lo que sí que es cierto es que existe algo inusual que hay que revisar. Dicho esto, si un determinado contrato o sus actores relacionados acumulan un número significativo de banderas rojas, se puede decir con una probabilidad suficientemente alta de que dicho contrato es fraudulento.

¿Y qué son las banderas rojas? La Fundación Civio nos lo cuenta en el siguiente video: 

[![¿Qué son las banderas rojas?](https://img.youtube.com/vi/-GXQVDfQL0E/0.jpg)](https://www.youtube.com/watch?v=-GXQVDfQL0E)

Banderas rojas pueden haber cualitativas o cuantitativas. Evidentemente, nosotros estaremos interesados en las cuantitativas ya que, son a partir de éstas a partir de las cuales se podrán extraer indicadores de riesgo en los contratos públicos.
#### Banderas rojas cualitativas
##### Modificación del contrato no justificada tras adjudicación

Los llamados "sobrecostes"

##### Falta de independencia de los organismos de control "independientes". 
Aquí me gustaría hacer una pequeña aclaración. La LCSP contempla la constitución del [Organismo Independiente de Regulación y Supervisión de la Contratación](https://www.hacienda.gob.es/es-ES/Oirescon/Paginas/HomeOirescon.aspx) (OIRESCON), algo que ya existe en diversos países vecinos y que sería un avance más que significativo respecto a la regulación anterior. No obstante, dicho órgano es un avance a medias ya que su "independencia" deja mucho que desear. OIRESCON depende orgánicamente del Ministerio de Hacienda y sus miembros son nombrados por el Consejo de Ministros por lo que se dice independiente no es. Sólo hace falta echar un ojo de dónde vienen los [técnicos](https://www.eldiario.es/economia/tecnicos-dirigiran-fiscalizara-contratos-publicos_1_1780267.html) de dicho órgano y su [presidenta](https://civio.es/el-boe-nuestro-de-cada-dia/2020/11/07/el-gobierno-nombra-presidenta-del-organismo-de-control-de-la-contratacion-a-una-exconsejera-del-ejecutivo-socialista-de-castilla-la-mancha/). Sí, es una independencia muy a la española.

##### Peso de criterios de evaluación subjetivos

#### Banderas rojas cuantitativas
##### Prácticas colusorias
Las practicas colusorias son los acuerdos entre empresas, decisiones o recomendaciones colectivas y prácticas concertadas o conscientemente paralelas, que tengan por objeto, produzcan, o puedan producir el efecto de impedir, restringir o falsear la competencia en todo o en parte del mercado nacional. Concretamente, nos preocuparan las prácticas que determinadas empresas realizan para repartirse el mercado de la contratación pública. No es nada habitual que un Órgano de Contratación contrate siempre con el mismo conjunto de empresas que, además, pueden estar relacionadas entre ellas. Es extraño y es una bandera roja clarísima. Estas prácticas pueden ser muy diversas, adjuntamos las más habituales:
* Tipo de procedimientos utilizados: Los procedimientos de urgencia, negociados sin publicidad y la aplicación de excepciones para evitar la publicación de las licitaciones en concurso público deberían ser la excepción y estar muy justificados por lo que su uso debería de ser una bandera roja.
* Falta de transparencia sobre competencia: Si en un procedimiento únicamente presenta oferta una empresa es sospechoso, si han sido varias pero están relacionadas entre ellas de algún modo (por medio familiar, mercantil, o cualquier otro tipo de relación) o no existe una justificación razonable de por qué han sido rechazadas es una buena bandera roja.
##### Troceo de contratos
El troceo de contratos en una serie de contratos menores es un claro ejemplo de fraude. Los contratos menores es un tipo de contratación mucho más laxa en cuanto a medidas de control y puede no salir a concurso público por lo que se puede adjudicar por el método del "dedazo" sin las garantías que contempla la ley para los contratos mayores (de competencia, igualdad, etc). Si una empresa o un conjunto de ellas (normalmente relacionadas de algún modo) reciben una cantidad inusualmente elevada de contratos de un determinado Órgano de Contratación por la misma cantidad (o parecida) y mismo concepto es una bandera roja clarísima de troceo de contratos. Es cierto que el objetivo del troceo no siempre es el fraude, a veces es, simplemente, evitar todo el complicado procedimiento que implica un contrato mayor. No obstante, que el objetivo no sea el fraude no exime de ser constitutivo de delito.
##### Duración del periodo para la presentación de ofertas
El periodo para la presentación de ofertas no debería ser muy distinto, en circunstancias normales, de un procedimiento a otro. Una duración anómala a la baja, por ejemplo, dos desviaciones típicas por debajo de la media, debería hacer saltar una bandera roja. ¿Qué interés puede existir para que la duración del periodo de presentación de ofertas sea tan corto respecto a la media?
##### Duración del periodo de decisión
El periodo de decisión no debería ser muy distinto, en circunstancias normales, de un procedimiento a otro. Una duración anómala a la baja, por ejemplo, dos desviaciones típicas por debajo de la media, debería hacer saltar una bandera roja. ¿Qué interés puede existir para que la duración del periodo de decisión sea tan corto respecto a la media?

##### No publicación de licitación previa a adjudicación

##### No publicación de campos obligados por la Ley.

##### Conflictos de intereses

### Enfoque 2: Detección de tramas

## Visualización
Sería interesante:
- Listado de licitadores y cuántas veces han ganado (¿quizás, también, agregado por Órgano?)
## Referencias
* [Gallir, A.F. "Mapping High-Level Corruption Risks in Spanish Public Procurement"](http://primo-europe.eu/wp-content/uploads/2015/04/Gamir_Corruption-in-Spanish-PP_v2_2015Feb.pdf)
* [Ferwerda J., Deleanu I., Unger B. "Corruption in public procurement: finding the right indicators"](https://link.springer.com/content/pdf/10.1007/s10610-016-9312-3.pdf)
* [Fazekas M., Kocsis G. "Uncovering high-level corruption: Cross-national objective corruption risk indicators using public procurement data"](https://www.cambridge.org/core/journals/british-journal-of-political-science/article/abs/uncovering-highlevel-corruption-crossnational-objective-corruption-risk-indicators-using-public-procurement-data/8A1742693965AA92BE4D2BA53EADFDF0)
* [Fazekas M., Tóth I, King P. "An Objective Corruption Risk Index Using Public Procurement Data"](https://link.springer.com/article/10.1007/s10610-016-9308-z)
* [Open Contracting Partnership](https://www.open-contracting.org/es)
* [Open Contracting Data Standard (OCDS)](https://standard.open-contracting.org/latest/es)
* [Red Flags](https://tenders.guru/blog/red-flags-what-they-are-and-how-to-use-them)
* [EU: Red Flags Project](https://ec.europa.eu/antifraud-knowledge-centre/library-good-practices-and-case-studies/good-practices/early-warning-red-flags_es)