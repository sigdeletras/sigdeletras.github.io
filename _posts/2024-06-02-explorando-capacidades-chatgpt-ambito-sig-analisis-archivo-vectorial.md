---
title: "Explorando las capacidades de ChatGPT en el ámbito SIG (2): Análisis de archivo vectorial."
excerpt_separator: "<!--more-->"
comments: true
related: true
categories:
  - SIG
tags:
  - ChatGPT
  - Inteligencia artificial
  - SIG
  - GeoJSON
  - Catastro
  - Python
  - Análisis espacial
  - DBSCAN
header:
  image: https://media.licdn.com/dms/image/v2/D4D12AQGdHg1zaqUrxg/article-cover_image-shrink_720_1280/article-cover_image-shrink_720_1280/0/1721201014517?e=2147483647&v=beta&t=5AGsOzq4OGbC6YW_eMyLfpUtMxJJ7lLWDcleapkeDc4
  caption: "Vuelvo a no complicarme la vida y le pido a ChatGPT que me haga la imagen de cabecera 😎"
source_url: "https://es.linkedin.com/pulse/explorando-las-capacidades-de-chatgpt-en-el-%C3%A1mbito-2-soriano-castro-ngw9f"
---

En este nuevo artículo, vamos a seguir probando las capacidades de ChatGPT-4 de OpenAI en el ámbito de los Sistemas de Información Geográfica (SIG).

Anteriormente, [escribí una entrada trabajando con un archivo ráster](https://www.linkedin.com/pulse/explorando-las-capacidades-de-chatgpt-en-el-%C3%A1mbito-soriano-castro-ydnwe), concretamente una ortoimagen georreferenciada del PNOA. Ahora, toca ver hasta dónde puedo llegar con un archivo de tipo vectorial.

En esta ocasión, los datos corresponden a un **archivo vectorial poligonal de edificios**. Estos datos proceden del servicio ATOM de Catastro Inspire. Para la descarga, he usado mi complemento para QGIS, [Spanish Inspire Catastral Downloader](https://sigdeletras.com/2017/blog/plugin-de-qgis-para-descarga-de-datos-catastrales-inspire/).

### Tipos de archivos SIG vectoriales

Antes de subir el archivo a ChatGPT, vamos a realizar una típica pregunta "gisera":

¿Cuáles son los principales formatos SIG de tipo vectorial y cuál me recomendarías para trabajar con ChatGPT?

![Consulta sobre los principales formatos de archivos GIS vectoriales](https://media.licdn.com/dms/image/v2/D4D12AQHJtc7iG2Sv9w/article-inline_image-shrink_1000_1488/article-inline_image-shrink_1000_1488/0/1721189477715?e=2147483647&v=beta&t=ozG7j3Aw6g-1Vt0skbzqRvQZVXhB6i0pa3FmM302wOE)

*Consulta sobre los principales formatos de archivos GIS vectoriales*

La respuesta me parece acertada (Shapefile, GeoJSON, GDB, GeoPackage...).

Siguiendo las indicaciones de la IA, vamos a trabajar con un archivo GeoJSON, ya que "su estructura basada en JSON lo hace fácilmente procesable por las máquinas, lo que facilita la integración con sistemas de procesamiento de lenguaje natural como ChatGPT."

### Información y descripción

Frente a mi petición "Me gustaría que analizaras la información de este fichero y me ofrecieras todos los datos que puedas sobre él", la IA nos indica que el archivo contiene información sobre edificaciones, que los datos están en el sistema de referencia de coordenadas ETRS89 UTM30 y proporciona una muestra inicial de sus atributos.

Curiosamente, indica que no ha podido hacer una vista previa basada en la geometría.

![Descripción del GeoJSON](https://media.licdn.com/dms/image/v2/D4D12AQE-cA_KUS_gGQ/article-inline_image-shrink_1000_1488/article-inline_image-shrink_1000_1488/0/1721187468966?e=2147483647&v=beta&t=8aO9xPgIHq3YvbcFVnLC2b3ir2YrZK2kFftOAZybDXU)

*Descripción del GeoJSON*

Atendiendo a mi consulta inicial, ChatGPT me informa que va a realizar una aciones concretas.

![Lo que ChatGPT va a hacer por mí.](https://media.licdn.com/dms/image/v2/D4D12AQFKmxs7lXtaQg/article-inline_image-shrink_400_744/article-inline_image-shrink_400_744/0/1721203153214?e=2147483647&v=beta&t=PLxLlR0o9b_hnovqE5crMsXLqObPY_GG_6fu8OguBNs)

*Lo que ChatGPT va a hacer por mí.*

Me parecen bastante correctas para obtener más información sobre el tipo de datos espaciales con los que voy a trabajar:

De forma paralela, descubrí que puedes configurar ChatGPT para que te muestre siempre los detalles del código que va ejecutando.

![Activar modo mostrar siempre los detalles para ver el código Python](https://media.licdn.com/dms/image/v2/D4D12AQG0qTDwSaY1Kw/article-inline_image-shrink_1000_1488/article-inline_image-shrink_1000_1488/0/1721189830303?e=2147483647&v=beta&t=47T1_bRVHF0aWjOqb0xoUwam_uU-Ro6bKQcFONgWh8k)

*Activar modo mostrar siempre los detalles para ver el código Python*

Si no te interesa la programación, puede ser molesto, pero si programas es una manera estupenda de revisar lo que hace tras bambalinas el chat o incluso de iniciarte en la programación aplicada a los datos geográficos.

Las propiedades o atributos alfanuméricos se presentan en formato tabular con la opción de verlas maximizadas.

![Atributos del GeoJSON](https://media.licdn.com/dms/image/v2/D4D12AQFKRGfKrVC7wQ/article-inline_image-shrink_400_744/article-inline_image-shrink_400_744/0/1721205318743?e=2147483647&v=beta&t=6wYAdVq78eYouiVZtVi-CLh1hHTqzxWnLhTdoBGOZ68)

*Atributos del GeoJSON*

Nos indica que estamos trabajando con 5139 entidades de tipo polygon/multipolygon y hace una descripción de los campos bastante acertada. Me atrevo a decir que la información es casi más comprensible que la del documento facilitado por la web Catastro INSPIRE de la SEC.

### Visualización

Vamos a dejarnos aconsejar de nuevo y le pedimos que nos proponga un tipo de visualización según el tipo de dato y sus características geográficas.

![Propuestas de visualización](https://media.licdn.com/dms/image/v2/D4D12AQGrcwQwLU9xCw/article-inline_image-shrink_1000_1488/article-inline_image-shrink_1000_1488/0/1721197658751?e=2147483647&v=beta&t=Jmj0vXG2nbd0QjIpiqgaWW_bHYQEFLSq4PrCL6ZkUzQ)

*Propuestas de visualización*

Parece que la IA tiene dificultades para generar una visualización sencilla usando matplotlib debido al tipo de geometría (poligonal). Tras varios intentos, genera un HTML con Folium que no es de utilidad porque es de Madrid (los datos son del municipio valenciano de Alginet) y no dibuja los polígonos de las construcciones.

![Errores para generar la visualización](https://media.licdn.com/dms/image/v2/D4D12AQH-Gx7lXXLSGA/article-inline_image-shrink_1000_1488/article-inline_image-shrink_1000_1488/0/1721204867145?e=2147483647&v=beta&t=pZwB1Vr-tAUJZNHycKgJFXFIz23kGgQ9_TSw4mUoXBA)

*Errores para generar la visualización*

Centramos más la petición y, siendo algo "picaros" o mejor dicho, ya que somos especialistas en SIG, ajustamos la consulta y de paso le pedimos que nos haga un mapa categorizado según el uso preferente del edificio tal y como indica Catastro.

¿Puedes probar mejor a usar el centroide de cada elemento poligonal y hacer una visualización de la localización? Me interesa que añadas los ejes con las coordenadas, un título representativo y que el color de cada elemento, que debes representar con un punto, sea distinto según el valor de la propiedad del atributo ‘currentUse’.

Creo que ha superado la prueba con creces. Nos muestra en primer lugar la versión interactiva. Vale, los colores son mejorables.

![Visualización dinámica](https://media.licdn.com/dms/image/v2/D4D12AQF2gYkl2X2AAg/article-inline_image-shrink_400_744/article-inline_image-shrink_400_744/0/1721205697238?e=2147483647&v=beta&t=n1tFtTnUfTvc6u3HhZDF6p1Dht7mVSzGU3UyFTXJwNE)

*Visualización dinámica*

Pero también vemos la versión estática generada por la función plot de matplotlib.

![Visualización estática](https://media.licdn.com/dms/image/v2/D4D12AQETvpvB_U1LMQ/article-inline_image-shrink_400_744/article-inline_image-shrink_400_744/0/1721186828548?e=2147483647&v=beta&t=hVO3Zu-wlBBpJszcjqSmtVaLs07RK7st4BZoUReQIXM)

*Visualización estática*

### Consulta sobre atributos

Contando con el apoyo de librerías Python, una vez que hemos accedido a los atributos, las opciones de análisis son amplísimas.

Vamos a analizar, por ejemplo, la relación entre las construcciones cuyo uso principal sea residencial y la superficie contruida de la totalidad de los inmuebles de cada edificio.

"Quisiera que hagas un análisis estadístico y relacional sobre las construcciones de uso residencial, es decir, que el campo ‘currentUse’ sea igual a '1_residential', y la superficie en metros cuadrados de estas construcciones que se almacena en el campo ‘value’.

Haz primero un Análisis Exploratorio de Datos (EDA) de estas dos variables, busca posibles correlaciones entre ellas y muestra algunas gráficas de interés.

Para finalizar, hazme un resumen sobre el análisis realizado."

Comienza mostrándonos un histograma y otro de tipo caja.

![Gráficas estadísticas](https://media.licdn.com/dms/image/v2/D4D12AQFkEdsXq_ZbKw/article-inline_image-shrink_1000_1488/article-inline_image-shrink_1000_1488/0/1721205646707?e=2147483647&v=beta&t=SIpgxGhyVx5Ayt25ULxIlHJwVcdzkzKjitKgkJ7a7N4)

*Gráficas estadísticas*

Sigue mostrándonos las estadísticas descriptivas del campo superficie de los 4451 edificios filtrados por su uso.

![Estadísticas descriptivas de los datos geográficos](https://media.licdn.com/dms/image/v2/D4D12AQG-tR4DyNEACg/article-inline_image-shrink_400_744/article-inline_image-shrink_400_744/0/1721190032320?e=2147483647&v=beta&t=FiLnSHjNHrFGmCKKGWfQnE7J4UQWgFBTFxbdhQNlweI)

*Estadísticas descriptivas de los datos geográficos*

Los siguientes resultados sobre las gráficas generadas.

![Gráficas del análisis estadístico](https://media.licdn.com/dms/image/v2/D4D12AQHOlK8weayojw/article-inline_image-shrink_400_744/article-inline_image-shrink_400_744/0/1721205973829?e=2147483647&v=beta&t=tpvm-LF2abohd1aXWuf7PxtGEfhnXM0z2I78gPHx9Qg)

![Resultados del análisis estadístico](https://media.licdn.com/dms/image/v2/D4D12AQGpA9xd6pmrAA/article-inline_image-shrink_1000_1488/article-inline_image-shrink_1000_1488/0/1721206812657?e=2147483647&v=beta&t=dT-n_j4V5v9oMHPfhHhHww9RdTR3FdUnhDLyfUv57Ko)

Y para terminar, el resumen del análisis solicitado.

Es muy interesante que ChatGPT destaque que un análisis geográfico de los datos, o que incluso nos sugiera un análisis de tendencias por fechas de nuestros datos. Vamos a ver que nos dice en este sentido.

![Análisis de tendencias](https://media.licdn.com/dms/image/v2/D4D12AQFhxyG1Kj6NmQ/article-inline_image-shrink_1000_1488/article-inline_image-shrink_1000_1488/0/1721185232817?e=2147483647&v=beta&t=QEk5i31GcTYtpmQlU9FBPPIyXgUobt5cGuRItpMwwek)

*Análisis de tendencias*

![Gráficas de tendencias por años](https://media.licdn.com/dms/image/v2/D4D12AQGnJXJysjReEQ/article-inline_image-shrink_1000_1488/article-inline_image-shrink_1000_1488/0/1721188332452?e=2147483647&v=beta&t=2PNcgEQMAflFPPyrJ8GE11muRP9-jLp4DbPiqxKhX4Y)

*Gráficas de tendencias por años*

### Análisis geográfico

Nos queda por comprobar las opciones que nos ofrece la aplicación para realizar un estudio espacial avanzado.

En esta ocasión, vamos a ser muy finos en la consulta e intentaremos ser lo más concisos en lo que queremos hacer. Ahí va nuestra carta a las Reyes Magos.

"A partir de los datos del siguiente archivo, quisiera identificar posibles agrupaciones de construcciones de usos industrial.

- Para el análisis, usa las localizaciones de los centroides de los polígonos.

- Solo se debe usar para el análisis aquellas construcciones cuyo atributo 'currentUse’ es igual a '3_industrial' usando el algoritmo de densidad DBSCAN.

- Usa el algoritmo DBSCAN, una densidad de 10 construcciones y una distancia máxima de 100 metros. Tratar los puntos del borde como ruido.

- Presentame un visualizción con las localizaciones diferenciando en color cada agrupamiento, eliminando los puntos de ruído.

- Para finalizar haz resumen de los resultados; total de cluster, nº medio de agrupaciones, agrupación con el mayor número de construcciones..."

Los resultados son bastante acertados, presentándonos una visualización con las agrupaciones detectadas. La barra lateral sobre ¿verdad?

![Visualización de análisis espacial de clúster basados en densidad y distancia.](https://media.licdn.com/dms/image/v2/D4D12AQH3zOScXYrYEg/article-inline_image-shrink_400_744/article-inline_image-shrink_400_744/0/1721186252087?e=2147483647&v=beta&t=o_jzJmmDguOpqHOOJOsOHQJ3uD17Eu69uq0W25b-Z4Q)

*Visualización de análisis espacial de clúster basados en densidad y distancia.*

![Resultados del análisis de clustering](https://media.licdn.com/dms/image/v2/D4D12AQG3os8Q33nRyQ/article-inline_image-shrink_400_744/article-inline_image-shrink_400_744/0/1721188473251?e=2147483647&v=beta&t=pbQfSzAhU2ILiJyc8FksrE4BYeDd5YGbR6sS0VZI1z0)

*Resultados del análisis de clustering*

Y para terminar el resumen del análisis solicitado.

### Conclusiones

Después de unas horas de domingo "conversando" con ChatGPT, he llegado a varias conclusiones que en mi opnión son bastate básicas:

* Quizás, tras este segundo artículo, ya no me sorprende tanto lo que estas LLMs pueden llegar a hacer en el ámbito de los SIG. Al conocer y usar casi a diario Python como lenguaje de scripting geográfico, sabía que ChatGPT podría leer archivos geográficos, acceder a sus atributos, hacer visualizaciones sencillas de los datos y apoyarnos en estudios espaciales.
* De todas estas funciones, quizás la menos potente sea la visualización, aspecto por otro lado fundamental en el campo de los SIG. No soy usuario de R, pero muchos especialistas comentan que este aspecto se trata mejor con dicho lenguaje. Quizás podríamos probar a usarlo y ver los resultados.
* Un aspecto muy potente es el análisis de atributos, gracias de nuevo a Python. Como dijimos, aquí lo que interesa es saber qué preguntar.

Personalmente, me quedo con estos dos apuntes 💡:

* Lo que estas interfaces aportan de nuevo al mundo de los SIG es la capacidad de conversar con la máquina. El modelo es capaz de comprender lo que le pedimos, y eso que ha sido por escrito. Habría que probar el modo voz, por ejemplo, conectado a una gran pantalla de visualización. Si pensara en montar una start-up centrada en buscar valor en el campo de la GeoIA con estas interfaces, me centraría mucho en el aspecto de la representación espacial. Mejorando este aspecto y combinándolo con las funcionalidades existentes, simplemente estaríamos ya trabanado en el futuro de estas tecnologías.
* Como expertos, tendremos que valorar los insights que la interfaz nos ofrece, pero el simple hecho de que nos los ofrezca y que, además, sugiera otros posibles análisis, añade otro gran valor a la herramienta.
