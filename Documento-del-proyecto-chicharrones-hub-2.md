# Documento del proyecto de chicharrones-hub-2

### Indicadores del proyecto

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Work Item|
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Blanquero Blanco, Ignacio](https://github.com/ignblabla) | 60 | 28 | 1789++ 613-- | 7 | 1 | Fakenodo, Download all datasets, Rate datasets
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

### Entorno de desarrollo (800 palabras aproximadamente)
Para el desarrollo del proyecto se ha utilizado Python con versiones iguales o superiores 3.12, la cual se puede instalar desde la web oficial de python https://www.python.org/downloads/release/python-3120/. También se ha usado en el proyecto Flask v3.0.3 para el desarrollo de la aplicación, Chrome Web Driver v.4.27.0 para el desarrollo de pruebas de Selenium, para la revisión de la estructura del código se uso flake8 v7.1.0. 
Cada integrante del grupo uso el mismo entorno el cual se encuentra definido en requirements.txt y se puede instalar con el comando -> pip install -r requirements.txt. A continuación se encuentra el contenido de requirements.txt con todas las dependencias:
1. afmparser==1.0.3
1. alembic==1.13.2
1. aniso8601==9.0.1
1. antlr4-python3-runtime==4.13.1
1. astutils==0.0.6
1. attrs==23.2.0
1. beautifulsoup4==4.12.3
1. blinker==1.8.2
1. Brotli==1.1.0
1. bs4==0.0.2
1. certifi==2024.7.4
1. cffi==1.16.0
1. charset-normalizer==3.3.2
1. click==8.1.7
1. ConfigArgParse==1.7
1. coverage==7.6.0
1. cryptography==42.0.8
1. dd==0.6.0
1. discord.py==2.4.0
1. dnspython==2.6.1
1. docker==7.1.0
1. email_validator==2.2.0
1. Faker==26.0.0
1. flake8==7.1.0
1. flamapy==2.0.0.dev1
1. flamapy-bdd==2.0.0.dev1
1. flamapy-fm==2.0.0.dev1
1. flamapy-fw==2.0.0.dev1
1. flamapy-sat==2.0.0.dev1
1. Flask==3.0.3
1. Flask-Cors==4.0.1
1. Flask-Login==0.6.3
1. Flask-Migrate==4.0.7
1. Flask-RESTful==0.3.10
1. Flask-SQLAlchemy==3.1.1
1. Flask-WTF==1.2.1
1. gevent==24.2.1
1. geventhttpclient==2.3.1
1. graphviz==0.20.3
1. greenlet==3.0.3
1. gunicorn==22.0.0
1. h11==0.14.0
1. h2==4.1.0
1. hpack==4.0.0
1. hyperframe==6.0.1
1. idna==3.7
1. iniconfig==2.0.0
1. itsdangerous==2.2.0
1. Jinja2==3.1.4
1. kaitaistruct==0.10
1. locust==2.29.1
1. Mako==1.3.5
1. MarkupSafe==2.1.5
1. mccabe==0.7.0
1. msgpack==1.0.8
1. networkx==3.3
1. outcome==1.3.0.post0
1. packaging==24.1
1. pluggy==1.5.0
1. ply==3.10
1. psutil==6.0.0
1. pyasn1==0.6.0
1. pycodestyle==2.12.0
1. pycparser==2.22
1. pyflakes==3.2.0
1. PyMySQL==1.1.1
1. pyOpenSSL==24.1.0
1. pyparsing==3.1.2
1. PySocks==1.7.1
1. pytest==8.2.2
1. pytest-cov==5.0.0
1. python-dateutil==2.9.0.post0
1. python-dotenv==1.0.1
1. python-sat==1.8.dev13
1. pytz==2024.1
1. pyzmq==26.0.3
1. requests==2.32.3
1. selenium==4.22.0
1. selenium-wire==5.1.0
1. setuptools==70.3.0
1. six==1.16.0
1. sniffio==1.3.1
1. sortedcontainers==2.4.0
1. soupsieve==2.5
1. SQLAlchemy==2.0.31
1. SQLAlchemy-Utils==0.41.2
1. trio==0.26.0
1. trio-websocket==0.11.1
1. typing_extensions==4.12.2
1. Unidecode==1.3.8
1. urllib3==2.2.2
1. uvlparser==2.0.1
1. webdriver-manager==4.0.1
1. websocket-client==1.8.0
1. Werkzeug==3.0.3
1. wheel==0.43.0
1. wsproto==1.2.0
1. WTForms==3.1.2
1. zope.event==5.0
1. zope.interface==6.4.post2
1. zstandard==0.22.0
1. Flask-Mail==0.10.0


### Ejercicio de propuesta de cambio
El grupo propone modificar el archivo `view_dataset.html` para que el botón de descargar datasets diga "Download all datasets" en lugar de "Download all".

### Conclusiones y trabajo futuro
Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega