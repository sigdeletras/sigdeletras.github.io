---
title: "Explorando las capacidades de ChatGPT en el ámbito SIG: Análisis de una ortoimagen."
excerpt_separator: "<!--more-->"
comments: true
related: true
categories:
  - SIG
tags:
  - ChatGPT
  - Inteligencia artificial
  - SIG
  - PNOA
  - Python
header:
  image: https://media.licdn.com/dms/image/v2/D4E12AQFtdbp9if9XKg/article-cover_image-shrink_720_1280/article-cover_image-shrink_720_1280/0/1721170221376?e=2147483647&t=WpxTxdtZwqElKnSnEII9Rt6vxP05LShKuIAiOUxhvAQ&v=beta
  caption: "Imagen creada, como no, con DALL-E"
source_url: "https://es.linkedin.com/pulse/explorando-las-capacidades-de-chatgpt-en-el-%C3%A1mbito-soriano-castro-ydnwe"
---

Los chatbots basados en LLMs (ChatGPT, Gemini, Copilot...) forman ya parte, sin ninguna duda, de nuestro día a día profesional. Calmado ya algo el hype que conllevó la aparición de #ChatGPT y, tras el lanzamiento del modelo ChatGPT-4o, he querido realizar algunas pruebas de cómo estas herramientas pueden acceder y analizar datos propiamente SIG.

Estos ejemplos no pretenden ser unos análisis de lo que se viene denominando #GeoIA. Dentro de este concepto se engloban las técnicas y metodologías encaminadas a la automatización, clasificación y detección de información georreferenciada (Machine Learning) y la generación y usos de modelos predictivos (Deep Learning).

Tampoco quiero valorar, ya que esta capacidad la tengo más que comprobada, las posibilidades que estos chatbots, sobre todo ChatGPT y Copilot, ofrecen en el ámbito de la programación y el desarrollo dentro de aplicaciones o procesos que trabajan con información geográfica.

El objetivo simplemente es poner a prueba las capacidades de estas herramientas mediante peticiones o conversaciones y ver hasta dónde pueden llegar, o mejor dicho, hasta dónde yo puedo llegar, en labores propias de un SIG.

### Análisis de una ortoimagen del PNOA

En esta ocasión, y aprovechando las nuevas capacidades del ChatGPT-4, he querido trabajar con una captura georreferenciada procedente del [Plan Nacional de Ortofotografía Aérea (PNOA)](https://pnoa.ign.es/) del IGN. El archivo no pesa demasiado, unos 4,5 MB. No sé el límite máximo que permite ChatGPT, pero para el cometido propuesto creo que es más que suficiente.

### Visualización

Siempre siendo educado, y con respeto y cariño (¡hola Skynet !), tras un segundo intento he conseguido que me muestre la imagen que he adjuntado.

![Visualización de ortoimagen con ChatGPT](https://media.licdn.com/dms/image/v2/D4E12AQE9A9R7kSH_sg/article-inline_image-shrink_1000_1488/article-inline_image-shrink_1000_1488/0/1721190845638?e=2147483647&t=yc-sU0Upo7O9vGMxDQlIXEajeAqpsyZ-ea2qb-6EE-A&v=beta)

*Visualización de ortoimagen con ChatGPT*

Sin duda, una de las cosas que más gustan de ChatGPT es que usa Python y te permite acceder al código que ha usado para cumplir con la consulta. En esta ocasión, ha usado la librería [Matplotlib](https://matplotlib.org/).

![Código Python usando matplotlib para visualizar la imagen](https://media.licdn.com/dms/image/v2/D4E12AQFwwOtt7u_RKA/article-inline_image-shrink_1000_1488/article-inline_image-shrink_1000_1488/0/1721194121523?e=2147483647&t=oC_zHjnXgvcQdHP1f0RHyEgMmmmYxPMyC3sOrjCn5QA&v=beta)

*Código Python usando matplotlib para visualizar la imagen*

### Descripción

Vamos a forzar un poco la situación. Quiero comprobar que resultados obtendría si le pido que me describa la imagen. Este es el resultado.

![Resultado de la descripción de la imagen](https://media.licdn.com/dms/image/v2/D4E12AQGrl4rWfsENYg/article-inline_image-shrink_1000_1488/article-inline_image-shrink_1000_1488/0/1721194789731?e=2147483647&t=cSjN8XV4okkGk77dm1PEwCS276rrbGcP8EsGOLeCSRo&v=beta)

Ok, ok... Quizás nos hemos pasado un poco. Lo que sí sacamos en claro es que para realizar un análisis visual o procesamiento avanzado (clasificación, detección de bordes, segmentación...) de la misma, necesitamos usar herramientas SIG (QGIS o ArcGIS) o librerías como scikit-image.

Lo dejamos aquí, y si esta entrada gusta, ampliaremos en esta línea probando para que nos devuelva código Python.

### Localización

¿Podría al menos ChatGPT indicarnos de dónde es esta imagen? Sabemos que tenemos coordenadas porque es una imagen georreferenciada. Podemos intentarlo al menos.

![Intento de gecolocalización inversa](https://media.licdn.com/dms/image/v2/D4E12AQGx-9klzsamuw/article-inline_image-shrink_1000_1488/article-inline_image-shrink_1000_1488/0/1721177891537?e=2147483647&t=jM5WQUlrEiXfWgD4DbNFr5QJFuDtxBJKDmaFt3tH_ao&v=beta)

*Intento de gecolocalización inversa*

ChatGPT nos da las coordenadas, intenta usar un sistema de geocodificación inversa usando Python y Nominatim. Dice que algo falla, pero al final me indica que la imagen se sitúa cerca de la ciudad de Málaga, en la región de Andalucía, España.

Podemos apurar más la consulta y pedir que nos devuelva una URL para usarla en Google Maps.

![Resultado de la URL de acceso a GoogleMaps creado por ChatGPT a partir de las coordendas](https://media.licdn.com/dms/image/v2/D4E12AQEXxIbLtub3dA/article-inline_image-shrink_1000_1488/article-inline_image-shrink_1000_1488/0/1721198462191?e=2147483647&t=KyN3GUWHoWvRG6t2oH71BP3VEm_H21opYZbPPvvDsWQ&v=beta)

*Resultado de la URL de acceso a GoogleMaps creado por ChatGPT a partir de las coordendas.*

### Metadatos

Seguimos. Hemos visto que no puede analizar la imagen, pero seguro que podemos obtener sus metadatos.

![Metadatos de la ortofoto](https://media.licdn.com/dms/image/v2/D4E12AQF01-657pWhqQ/article-inline_image-shrink_1000_1488/article-inline_image-shrink_1000_1488/0/1721197366601?e=2147483647&t=96esSQaml01t47Ou2P9UiYCCxczOPIaFFSTBdhVfqQs&v=beta)

*Metadatos de la ortofoto*

Nos devuelve, entre otros datos, el driver, los píxeles de altura y ancho, el número de bandas, el SRC y la transformación. Añade también una relación de etiquetas.

### Generando datos vectoriales y mapa web

Hasta el momento no hemos creado ninguna información derivada de nuestra ortofoto. Quiero descargarme un GeoJSON con el bounding box y una página web sencilla sobre OpenStreetMap con algunos eventos.

![Generando GeJON y mapa web con Leaflet](https://media.licdn.com/dms/image/v2/D4E12AQE9A9R7kSH_sg/article-inline_image-shrink_1000_1488/article-inline_image-shrink_1000_1488/0/1721190845638?e=2147483647&t=yc-sU0Upo7O9vGMxDQlIXEajeAqpsyZ-ea2qb-6EE-A&v=beta)

*Generando GeJON y mapa web con Leaflet*

Puedo ver el GeoJSON en [geojson.io](https://geojson.io/).

![Carha de la delimitación en geojson.io](https://media.licdn.com/dms/image/v2/D4E12AQGZjD7c1ix7vw/article-inline_image-shrink_400_744/article-inline_image-shrink_400_744/0/1721195222561?e=2147483647&t=IfXzJl5pJFMxnAr3dD3VPnU2JbAAAWBlQZdZkbmvTrI&v=beta)

*Carha de la delimitación en geojson.io*

Y abrir la página web descargada en mi navegador.

![Código HTML generado con la ubicación de la ortoimgen y atributos asociados](https://media.licdn.com/dms/image/v2/D4E12AQEpVSUun__W5g/article-inline_image-shrink_1000_1488/article-inline_image-shrink_1000_1488/0/1721188349007?e=2147483647&t=15bcvrQF5dCHxlXrNlGKuEWNeRTDKFzyQAoQSA5QUd8&v=beta)

*Código HTML generado con la ubicación de la ortoimgen y atributos asociados*

### Conclusión y pequeña reflexión

Estoy realmente satisfecho de los resultados. Me he llevado una grata sorpresa de cómo ChatGPT ha solucionado las distintas "consultas GIS" que le he realizado.

Si mientras leéis este artículo se os ocurre alguna que otra consulta que podamos hacerle a ChatGPT, no dudéis en indicarlo en los comentarios.

A pesar de todo, y no creo esta última reflexión sea innovadora, lo realmente potente es la combinación de estas u otras tecnologías basadas en Inteligencia Artificial con el conocimiento profesional del ámbito donde quiera ser aplicado. Tan importante la ayuda que estos chat inteligentes nos puedan ofrecer, como saber qué preguntar.

Como se suele decir

> ...no se cobra por apretar un tornillo, sino por saber que tornillo apretar.

PD.

El título, la imagen de cabecera, la revisión del texto y la puntuación también está hecho con ChatGPT...ahí lo dejo
