# Documento del proyecto de chicharrones-hub-2

### Indicadores del proyecto

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Work Item|
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Blanquero Blanco, Ignacio](https://github.com/ignblabla) | 60 | 27 | 1772++ 603-- | 7 | 1 | Fakenodo, Download all datasets, Rate datasets
[Cabello Martín, Adrián](https://github.com/adrcabmar) | 60 | 17 | 1606++ 1285-- | 14 | 0 | Search queries, Rate datasets
[Carrera Talaverón, María de la Salud](https://github.com/maryycarrera) | 60 | 32 | 1024++ 365-- | 8 | 14 | Search queries, Register developer, Anonymize dataset
[Montero López, Antonio](https://github.com/antonio-mz) | 60 | 11 | 861++ 117-- | 7 | 4 | AI integration, Register developer, Anonymize dataset
[Olmo Villegas, Natalia](https://github.com/nataliaaolmo) | 60 | 15 | 1507++ 531-- | 9 | 6 | AI integration, Rate datasets
[Vargas Jorba, David](https://github.com/vDavidd) | 60 | 28 | 891++ 371-- | 7 | 5 | Fakenodo, Download all datasets, Register developer, Anonymize dataset
**TOTAL** | 360  | tXX | tYY | tZZ | tII | Descripción breve 

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Horas: número de horas empleadas en el proyecto. Se han atribuido 60 horas a cada miembro debido a que no se utilizó una herramienta de control de tiempo durante el desarrollo del proyecto, por lo que se ha optado por establecer el tiempo como el número de horas requeridas por la asignatura.
  * Commits: sólo contar los commits hechos por miembros del equipo, no lo commits previos.
  * LoC (líneas de código): sólo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros.
  * Test: sólo contar los test nuevos realizados por el equipo.
  * Issues: sólo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo.
  * Work Item: principal WI del que se ha hecho cargo el miembro del proyecto.

### Integración con otros equipos
Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración: 
* [chicharrones-hub-1](https://github.com/EGC-chicharrones/chicharrones-hub-1): nos hemos coordinado con el grupo chicharrones-hub-1, de manera que el WI de fakenodo se ha hecho en colaboración por los dos grupos, se han compartido los workflows y se han desarrollado las políticas de commits, ramas, issues y pull requests en conjunto. Se comparte el repositorio entre los dos grupos.

## Resumen ejecutivo (800 palabras aproximadamente)
Se sintetizará de un vistazo lo hecho en el trabajo y los datos fundamentales. Se usarán palabras para resumir el proyecto presentado. Contendrá, al menos la siguiente información: 

### Descripción del sistema (1.500 palabras aproximadamente)
El sistema desarrollado por el grupo de chicharrones-hub-2 va ser descrito desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. (Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto)
Se han implementado 6 work items para introducir mejoras a la web de uvlhub. El WI de AI Integration ha integrado una llamada a la API de la IA de Google Gemini. Para esto ha sido necesario crear un token de autenticación en la página oficial de Google Gemini. Desde un punto de vista arquitectónico, se ha decidido no realizar funcionalidad en backend para no añadir más complejidad al proyecto. Se ha decidido organizar esta funcionalidad dentro del paquete de dataset por el mismo motivo, no complicar más este proyecto. Solamente se ha añadido una ruta en routes.py para poder llamar al chatbot desde el frontend. Se han creado, por su parte los archivos chatbot.html para la interfaz del chat asi como esta llamada recursiva a la API. Además, en basetemplate.py se ha añadido la llamada al chatbot para que se mostrara en la página principal a la izquierda, junto con las opciones de descargar datasets, iniciar sesión, etc. Con respecto a la funcionalidad cabe destacar que se ha implementado un sistema que penalizará a las personas que utilicen palabras malsonantes en el chatbot. Estas palabras serán recogidas en un diccionario concreto que se encuentra en chatbot.html. Si algún usuario desde la interfaz del chat utiliza una de estas palabras, saltará un modal avisando que si se vuelve a decir alguna palabra malsonante, ese usuario será redirigido a la página principal y se borrará todo el historial del chat. Asimismo, se ha implementado un límite de caracteres al utilizar el chat. Ese límite es de 5000 caracteres. Una vez se llegue a ese límite, al intentar clickar sobre enviar el mensaje se mostrará un aviso indicando que esto no es posible. Además, tiene incorporado un contador de caracteres que te irá indicando los caracteres restantes que puedes utilizar en tu consulta.
Otro WI que se ha llevado a cabo es el valorar datasets. Se estructura esta funcionalidad dentro de la carpeta de datasets. Se ha creado una nueva entidad DatasetRating ya que se consideró necesario guardar en la base de datos en formación acerca de los comentarios de los usuarios asi como sus valoraciones de 1 a 5 puntos. Además, se creo un repositorio para las valoraciones así como un servicio. En esa clases se han implementado métodos para conocer todas las valoraciones de un dataset, lo cual será importante para calcular después la media de loas valoraciones de un dataset para conocer si es un buen dataset o no. Esta valoración media se mostrará en la pantalla principal junto con la información principal de este datset. Esta media se irá cambiando conforme se añaden nuevas valoraciones. Para ofrecer una interfaz más atractiva estas valoraciones serán a través de estrellas y  si se quiee aportar un comentario, obligatoriamente se debe aportar una valoración mínima de una estrella. Los comentarios, por su parte no son obligatorios y un usuario puede dejar varios  valoraciones de un mismo dataset. En el servicio de valoración, por su parte, también se incluye el proceso para crear una valoración, siguiendo todas las restricciones que se han descrito anteriormente. Naturalmente se añadieron las rutas correspondientes y se crearon los siguientes archivos html: create_rating.html y view_ratings.html

### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente. 

### Entorno de desarrollo (800 palabras aproximadamente)
Debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí. 

### Ejercicio de propuesta de cambio
El grupo propone modificar el archivo `view_dataset.html` para que el botón de descargar datasets diga "Download all datasets" en lugar de "Download all".

### Conclusiones y trabajo futuro
Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega