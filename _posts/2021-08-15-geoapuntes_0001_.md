---
title:  "#GEOApuntes 1: presentación, mapa solar, fotogramas, geospatial data science, simbología y api key"
excerpt_separator: "<!--more-->"
comments: true
related: true
header:
  teaser: 
categories: 
  - 2021
tags:
  - GEOApuntes
---

**GEOApuntes** pretende ser un conjunto de entradas con periodicidad semanal en las que se iré dejando mis comentarios y notas sobre determinados recursos, entradas y enlaces relacionados con el campo de las geotecnologías.

<!--more-->

El objetivo principal de estas notas no es otro de **localizar, filtrar, modificar y distribuir, de forma segmentada, aquella información del ámbito de las tecnologías de información geográfica** procedentes de mis redes sociales ([Linkedin](https://www.linkedin.com/in/patriciosorianocastro/) y [Twitter](https://twitter.com/sigdeletras)) que me ha resultado de interés.

Personalmente, veo interesante poder disponer de una especie de bloc de notas al que poder recurrir de forma rápida. Suelo hacerlo en [GitHub](https://github.com/sigdeletras) cuando preparo documentación para nuevos proyectos o recopilo enlaces para futuros curso, charlas o artículos.

La idea principal es compartir 4 o 5 apuntes relacionados con ámbitos a los que me dedico profesionalmente:

- **SIG**: Novedades sobre Sistemas de Información Geográfica.
- **PROGRAMACIÓN**. Recursos, entradas, código sobre programación en el campo geo (Python y JavaScript).
- **GESTIÓN DE PROYECTOS**: Experiencias, metodologías y bases para la gestión de proyectos relacionados con las geotecnologías y el análisis territorial.
- **CASOS DE USO**. Cada día se conoce una nueva aplicación de las tecnologías de información geográfica en multitud de nuevos campos.
- **RECURSOS**. Fuentes de datos y recursos geográficos que merecen la pena tener a mano.

Para estar verdaderamente informado de forma semanal sobre las novedades del sector de las geotecnologías recomiendo mucho la suscripción a los [Boletines de NosoloSIG](https://www.nosolosig.com/47-boletines-nosolosig)  o la recopilación de enlaces casi diarios de las [Ráfagas](https://geoinquiets.github.io/rafagas/) de [Raf Roset](https://www.linkedin.com/in/rafael-roset-910b947/?originalSubdomain=es) que recopila Jorge Sanz [@xurxosanz](https://twitter.com/xurxosanz)  (...la idea del título de GEOApuntes la he copiado de aquí)

Si creéis que tenéis un caso de uso o experiencia sobre algunos de estos temas que pueda encajar en alguna de estas temáticas, solo tenéis que comentarlo. Me comprometo al menos en darle una vuelta, y si cuadra con la filosofía de GEOApuntes añadirlo.

## CASOS DE USO: Mapa solar para análisis del autoconsumo de la ciudad de Murcia

- Enlace: [https://www.eseficiencia.es/2021/07/19/mapa-solar-herramientas-gis-analizara-potencial-autoconsumo-ciudad-murcia](https://www.eseficiencia.es/2021/07/19/mapa-solar-herramientas-gis-analizara-potencial-autoconsumo-ciudad-murcia)
- Fuente: Linkedin

Guardé esta noticia como ejemplo de un caso de uso de aplicación de los **GIS como herramienta para analizar el potencial de autoconsumo y producción de energía fotovoltaica** y térmica del municipio de Murcia.

Me pareció interesante el uso de datos abiertos como Catastro, la exposición de funciones básicas de un SIG como el "solapamiento de capas", todo pensado para la estimación del potencial de producción eléctrica mensual y anual.

Al final del artículo se habla sobre la localización de edificios públicos donde poder instalar sistemas fotovoltaicos. Leyendo esto me acordé de magnífico trabajo del equipo del **SIG de Cáceres** y como hace unos años habían presentado un [visor web](https://sig.caceres.es/potencial_solar_fotovoltaico/) como resultado de un  trabajo junto a la Universidad de Extremadura sobre el Potencial Solar Fotovoltaico de las Cubiertas en la Ciudad de Cáceres.

Al mover a entrada por Linkedin, [José Crespo](https://www.linkedin.com/in/josecrespocadorniga/ ) CTO en DOTGIS compartió el enlace de SolarMap, una aplicación SasS para calcular el potencial solar en azoteas que utiliza de nuevo datos abiertos, información LiDAR, análisis Big Data y tecnologías de Machine Learning.

## RECURSOS. Fechas y certificaciones de fotogramas del CNIG

- Enlace: [https://fototeca.cnig.es/fototeca/](https://fototeca.cnig.es/fototeca/)
- Fuente: Grupo Telegram de Geoinquietos Córdoba

En el grupo de [Geoinquietos Córdoba](https://wiki.osgeo.org/wiki/Category:Geoinquietos_C%C3%B3rdoba), se lanzó una consulta sobre cómo conocer de forma exacta la fecha de un fotograma del [Vuelo de 1973-1986 Interministerial](https://datos.gob.es/es/catalogo/e00125901-spaignvuelointerministerial).  La cuestión era de interés por el uso de este tipo de recursos para tema de legalización de edificaciones en suelo no urbanizable.

La solución la compartió al final [José Carlos Rico](https://twitter.com/jcricocordoba?lang=es) de CityLab360, comentado en el nuevo [visor de la Fototeca Digital](https://fototeca.cnig.es/fototeca/) permite acceder a este dato.  y además, que el propio CNIG tiene un servicio de certificación y digitalización de fotogramas de la Fototeca.

Comparto de paso un [artículo reciente del Blog de la IDEE](https://blog-idee.blogspot.com/2021/08/nueva-fototeca-digital.html) hablando sobre La Fototeca Digital del Centro Nacional de Información Geográfica. 

## GESTIÓN DE PROYECTOS. Geospatial Data Science vs GIS

- Enlace: [http://millermountain.com/geospatialblog/2021/07/29/geospatial-data-science-vs-gis/](http://millermountain.com/geospatialblog/2021/07/29/geospatial-data-science-vs-gis/) 
- Fuente: Linkedin

El perfil de Data Scientist o Científico de Datos es uno los puestos que más auge está teniendo actualmente. Este tipo de profesionales son igualmente solicitados por empresa que trabajan con la componente espacial de la información.

En este artículo en inglés del consultor GIS Mike Miller ([@millermountainl](https://twitter.com/millermountainl)) se hace una interesante reflexión sobre las **diferencias entre un analista GIS y un científico de datos geoespaciales** haciendo referencia al peso de los conocimientos sobre estadística y matemáticas en este último.

Me quedo también con la última parte del artículo en la que se hace una relación de la pila de recursos y conocimientos de base para poder dedicarse a este campo como Bases de Datos Geo o Python con librerías como GeoPandas o Matplotlib. 

Por cierto, llego un tiempo haciendo scripts con librerías Geo de Python como [GeoPandas](https://geopandas.org/) y el tema de la ciencia de datos no es mi especialidad, solo comentar que estoy realmente encantado.

## RECURSOS: Recopilación de simbología para mapas temáticos de QGIS

- Enlace: [https://github.com/qgispe/Symbology-Hub](https://github.com/qgispe/Symbology-Hub)
- Fuente: Twitter

Repositorio en GitHub del [Grupo Oficial de usuarios QGIS Perú](https://www.facebook.com/groups/555283231765808/) con conjunto de simbologías puntuales por temáticas (agricultura, arqueología, ecología…).

Suelo compartir con mis alumnos la página de [QGIS Hub]( http://qgis-hub.fast-page.org/?i=1 ) de Klas Karlsson https://twitter.com/klaskarlsson que además de simbología contiene plantillas para composiciones.

## SIG: Cómo crear una cuenta y una API key con ArcGIS Platform

- Enlace: [https://www.youtube.com/watch?v=C69d1ao5xK4](https://www.youtube.com/watch?v=C69d1ao5xK4)
- Fuente: Canal Discord de GeoDevelopers

En este vídeo de [Libertad Chapinal](https://www.linkedin.com/in/libertadchapinalcervantes/?originalSubdomain=es) ([@LibertadChC](https://twitter.com/LibertadChC)) cuenta como cómo crear una cuenta y una API key con ArcGIS Platform.

Se agradecen este tipo de vídeos ya que la información y recursos sobre estos temas en muy amplia en la documentación oficial y la ingente cantidad de aplicaciones que tiene ESRI. Estas guías son por tanto muy interesantes para neófitos en la materia.

Hago de paso referencia al [grupo de GeoDevelopers](https://www.geodevelopers.org/), en cuyo canal está subido este vídeo. Desde que trabajo en remoto, y con todo esto de la pandemia, suelo pasarme cuando puedo por el coworking virtual que se ha montado y que te permite estar en contacto profesionales del ámbito geo.


Mercator mediante, la semana que viene más...🌍
