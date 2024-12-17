# Documento del proyecto de chicharrones-hub-2

### Indicadores del proyecto

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Work Item|
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Blanquero Blanco, Ignacio](https://github.com/ignblabla) | 60 | 28 | 1789++ 613-- | 7 | 6 | Fakenodo, Download all datasets, Rate datasets
[Cabello Martín, Adrián](https://github.com/adrcabmar) | 60 | 18 | 1619++ 1299-- | 14 | 1 | Search queries, Rate datasets
[Carrera Talaverón, María de la Salud](https://github.com/maryycarrera) | 60 | 33 | 1071++ 368-- | 8 | 14 | Search queries, Register developer, Anonymize dataset
[Montero López, Antonio](https://github.com/antonio-mz) | 60 | 11 | 861++ 117-- | 7 | 5 | AI integration, Register developer, Anonymize dataset
[Olmo Villegas, Natalia](https://github.com/nataliaaolmo) | 60 | 15 | 1507++ 531-- | 9 | 6 | AI integration, Rate datasets
[Vargas Jorba, David](https://github.com/vDavidd) | 60 | 32 | 931++ 436-- | 7 | 5 | Fakenodo, Download all datasets, Register developer, Anonymize dataset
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

### Descripción del sistema
El sistema desarrollado por el grupo de chicharrones-hub-2 va a ser descrito desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas.

Se han implementado 6 work items para introducir mejoras a la web de uvlhub. El WI de **AI Integration** ha integrado una llamada a la API de la IA de Google Gemini. Para esto ha sido necesario crear un token de autenticación en la página oficial de Google Gemini. Desde un punto de vista arquitectónico, se ha decidido no realizar la funcionalidad en backend para no añadir más complejidad al proyecto. Se ha decidido organizar esta funcionalidad dentro del paquete de dataset por el mismo motivo: no complicar más este proyecto. Solamente se ha añadido una ruta en `routes.py` para poder llamar al chatbot desde el frontend. Se han creado, por su parte los archivos `chatbot.html` para la interfaz del chat así como esta llamada recursiva a la API. Además, en `basetemplate.py` se ha añadido la llamada al chatbot para que se mostrara en la página principal a la izquierda, junto con las opciones de descargar datasets, iniciar sesión, etc. Con respecto a la funcionalidad, cabe destacar que se ha implementado un sistema que penalizará a las personas que utilicen palabras malsonantes en el chatbot. Estas palabras serán recogidas en un diccionario concreto que se encuentra en `chatbot.html`. Si algún usuario desde la interfaz del chat utiliza una de estas palabras, saltará un modal avisando que si se vuelve a decir alguna palabra malsonante, ese usuario será redirigido a la página principal y se borrará todo el historial del chat. Asimismo, se ha implementado un límite de caracteres al utilizar el chat. Ese límite es de 5000 caracteres. Una vez se llegue a ese límite, al intentar clickar sobre enviar el mensaje se mostrará un aviso indicando que esto no es posible. Además, tiene incorporado un contador de caracteres que te irá indicando los caracteres restantes que puedes utilizar en tu consulta.

Otro WI que se ha llevado a cabo es el de **rate datasets**. Se estructura esta funcionalidad dentro de la carpeta de datasets. Se ha creado una nueva entidad `DatasetRating` ya que se consideró necesario guardar en la base de datos información acerca de los comentarios de los usuarios así como sus valoraciones de 1 a 5 puntos. Además, se creó un repositorio para las valoraciones además de un servicio. En esas clases se han implementado métodos para conocer todas las valoraciones de un dataset, lo cual será importante para calcular después la media de las valoraciones de un dataset para conocer si es un buen dataset o no. Esta valoración media se mostrará en la pantalla principal junto con la información principal de este datset. Esta media se irá actualizando conforme se añadan nuevas valoraciones. Para ofrecer una interfaz más atractiva estas valoraciones se harán a través de estrellas y si se quiere aportar un comentario, obligatoriamente se debe aportar una valoración mínima de una estrella. Los comentarios, por su parte no son obligatorios y un usuario puede dejar varias valoraciones de un mismo dataset. En el servicio de valoración, por su parte, también se incluye el proceso para crear una valoración, siguiendo todas las restricciones que se han descrito anteriormente. Naturalmente se añadieron las rutas correspondientes y se crearon los siguientes archivos html: `create_rating.html` y `view_ratings.html`.

**Fakenodo** es un módulo que hemos desarrollado para simular la funcionalidad de Zenodo en el contexto del proyecto. Su propósito principal es proporcionar las respuestas esperadas que Zenodo generaría, permitiendo así la sincronización de los datasets como si se estuvieran enviando a la plataforma real.

Se trata de un comportamiento puramente emulado, es decir, no interactúa con Zenodo ni realiza operaciones reales sobre la plataforma, sino que imita su API y respuestas esperadas.

**Anonymize dataset** permite a los usuarios subir sus datasets en anónimo o no. Esto hará que no se muestre la información de autor y persona que ha subido el dataset no se muestre a quien visite uvlhub. Los usuarios también podrán anonimizar o no los datasets que ya estén subidos.

**Register developer** consiste en incluir una checkbox en el formulario de registro de uvlhub que hará que el nuevo usuario creado sea un developer o no. Si un usuario es developer, deberá indicar su nombre de usuario de GitHub. Esta información podrá editarse en el formulario de editar perfil. Podrá verse también en el resumen del perfil de usuario.

**Search queries** introduce la posibilidad de realizar búsquedas de datasets más precisas. Emplea filtros para que el usuario los utilice en la query según considere. Algunos ejemplos son "description", "anonymized" o "rating".

La funcionalidad **Download dataset** se activa al hacer clic en el botón "Download All", ubicado en el menú de inicio. Al presionarlo, se descargan todos los archivos cargados hasta ese momento, abarcando todos los formatos disponibles en uvlhub.

### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente. 

### Entorno de desarrollo
Para el desarrollo del proyecto, se utilizó Python en versiones 3.12 o superiores, las cuales pueden ser instaladas desde la página oficial de Python [aquí](https://www.python.org/downloads/release/python-3120/). En cuanto al desarrollo de la aplicación, se empleó Flask v3.0.3. Para las pruebas con Selenium, se utilizó Chrome Web Driver v4.27.0, y para la revisión de la estructura del código, se hizo uso de flake8 v7.1.0. Todos los integrantes del grupo trabajaron en un entorno común, el cual está definido en el archivo requirements.txt. Este entorno puede ser instalado fácilmente ejecutando el siguiente comando -> pip install -r requirements.txt. 

### Ejercicio de propuesta de cambio
El grupo propone modificar el archivo `view_dataset.html` para que el botón de descargar datasets diga "Download all datasets" en lugar de "Download all".

### Conclusiones y trabajo futuro
En resumen, se ha conseguido elaborar con éxito todos los WI propuestos desde la asignatura, conforme se avanzo en el tiempo se mejoró la ejecución de las políticas establecidas, ya que debido a la inexperiencia del grupo en un entorno como el establecido hubo diversas dudas las cuales se solucionaron con éxito alcanzando al final un mayor conocimiento de estas competencias.

En cuanto al entorno social de trabajo, se quiere destacar el buen ambiente en el grupo y la capacidad de cada uno de los integrantes para colaborar con los otros integrantes, también es consecuente con la labor de Project Manager la cual fue asignada y desarrollada efectivamente, y contribuyo a el bien estar del grupo.

También se quiere enfatizar en las lecciones aprendidas tales: Capacidad de trabajo en grupos más grandes, distribución y gestión de trabajo en conjunto, seguimiento de políticas para facilitar la comunicación y entendimiento del trabajo hecho, la creación de test de interfaz como Selenium, y por último y más importante el uso y beneficios de la integración continua en proyectos.

A la hora de proyectos futuros de la asignatura se propone que se trabaje con más herramientas de seguimiento, como las vistas en Procesos Software y Gestión II