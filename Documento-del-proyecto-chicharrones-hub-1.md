### Indicadores del proyecto

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Work Item|
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Avilés Carrera, Francisco](https://github.com/franavi) | 60 | [22](https://github.com/EGC-chicharrones/chicharrones-hub-1/graphs/contributors) | [1435](https://github.com/EGC-chicharrones/chicharrones-hub-1/graphs/contributors) | [3](https://github.com/EGC-chicharrones/chicharrones-hub-1/commit/098d809401946c132480b29c30fce72431ed9c00), [1](https://github.com/EGC-chicharrones/chicharrones-hub-1/commit/04812ff83bde16fe6db88b48c5640df6b6e61abd) | [8](https://github.com/EGC-chicharrones/chicharrones-hub-1/issues/created_by/franavi) | Sign up validation (Low) y Advanced filtering (High)
[Pérez Manzano, Francisco](https://github.com/franciscoperezus) | HH | XX | YY | ZZ | II | Descripción breve
[Pérez Vargas, Diego José](https://github.com/dxd-tech) | 60 | XX | YY | ZZ | [7](https://github.com/EGC-chicharrones/chicharrones-hub-1/issues/created_by/DXD-Tech) | Bot integration (telegram, discord..) (High) y Upload from GitHub / Zip (Medium)
[Molins López, Alexis](https://github.com/alemollop) | HH | XX | YY | ZZ | II | Descripción breve 
[Pizzano Cerrillos, Andrés](https://github.com/andpizcer) | HH | XX | YY | ZZ | II | Descripción breve 
[Torralba Lanzas, Lorenzo](https://github.com/lorenx16) | HH | XX | YY | ZZ | II | Descripción breve 
**TOTAL** | tHH  | tXX | tYY | tZZ | tII |

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Horas: número de horas empleadas en el proyecto
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Work Item: principal WI del que se ha hecho cargo el miembro del proyecto

### Integración con otros equipos

Este proyecto está integrado con el trabajo de [chicharrones-hub-2](https://github.com/EGC-chicharrones/chicharrones-hub-1/wiki/Portada-chicharrones-hub-2). La integración se puede resumir en el uso común de los siguientes elementos del proyecto:
  * Repositorio: para los dos grupos, el repositorio sobre el cual trabajan es [chicharrones-hub-1](https://github.com/EGC-chicharrones/chicharrones-hub-1).
  * Políticas: al igual que se ha compartido el repositorio, para mejorar la organización, se ha llegado a un acuerdo para utilizar el mismo formato de commits, issues, pull requests y ramas.
  * Workflows: los cambios de ambos equipos han estado sometidos a integración continua, despliegue continuo, análisis estático de código y medición del _test coverage_.
  * Sistema desplegado: la aplicación desarrollada por ambos equipos está disponible en [Render.](https://chicharrones-hub.onrender.com/)
La integración de chicharrones-hub-1 con chicharrones-hub-2 tuvo lugar no solo por la experiencia previa de trabajo con miembros de ambos, sino también para permitir una evaluación y aprobación de cambios más colaborativa, además de ofrecer la posibilidad de compartir el WI de Fakenodo.

## Resumen ejecutivo (800 palabras aproximadamente)
Se sintetizará de un vistazo lo hecho en el trabajo y los datos fundamentales. Se usarán palabras para resumir el proyecto presentado. Contendrá, al menos la siguiente información: 

### Descripción del sistema (1.500 palabras aproximadamente)
Se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto. 

Los cambios realizados en el proyecto por parte del equipo chicharrones-hub-1 son los siguientes:

**Work Items:**

_Bot integration (telegram, discord..) (High):_

Este WI consiste en la creación de un bot que lleve funcionalidad de UVLHub a una aplicación de mensajería. En nuestro caso, la opción escogida fue Discord, debido a la familiaridad del equipo con la plataforma. Para crear el bot, se instaló la biblioteca discord.py y fue incluida en el archivo requirements.txt para así asegurar que estaría incorporada en los entornos virtuales del equipo y que sería instalada automáticamente a la hora de desplegar sistemas mediante workflows. Tanto este equipo como chicharrones-hub-2 recibió una clave de acceso al bot (_token_) por un canal de comunicación interno, debido a que esta es información confidencial que no se debe incluir en el repositorio. Esta clave se debe añadir al archivo de entorno de desarrollo (.env) para poder ejecutar el bot.

En cuanto a cambios en la arquitectura del proyecto, se añadió un nuevo directorio dentro de `app`, llamado `discord`, que contiene todos los ficheros de código relacionados con el mismo. Para enlazar el bot con el resto de la aplicación y que estos corran en paralelo, se llama a un método que inicia el bot a la hora de iniciar la aplicación de Flask. Esto se debe a que la implementación realizada requiere de una reutilización de los métodos ya desarrollados y utilizados en UVLHub y, para ello, la aplicación Flask debe estar operativa.

Desde el punto de vista del usuario, el bot sirve como una interfaz alternativa a la ofrecida en la aplicación web, solo que lo puede usar desde un servidor de Discord en el que esté instalado o, alternativamente, desde sus mensajes directos. Las funcionalidades de UVLHub ofrecidas son listar los 5 últimos datasets subidos (como en la página principal), buscar datasets por distintos criterios como nombre, autor, ORCID o tags (como en la página Explore) y descargar los modelos UVL de un dataset en formato Zip al introducir su ID. En las búsquedas de datasets, se muestran páginas de resultados, en las cuales se pueden ver información de cada dataset, incluyendo título, descripción, autor, DOI y calificación.

_Advanced filtering (High):_

_Download in different formats (Medium):_

_Upload from GitHub / Zip (Medium):_

_Sign up validation (Low):_

_View user profile (Low):_

### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente. 

### Entorno de desarrollo (800 palabras aproximadamente)
Debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí. 

### Ejercicio de propuesta de cambio
Se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto. 

### Conclusiones y trabajo futuro
Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega