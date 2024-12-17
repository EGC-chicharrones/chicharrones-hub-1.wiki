### Indicadores del proyecto

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Work Item|
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Avilés Carrera, Francisco](https://github.com/franavi) | 60 | [24](https://github.com/EGC-chicharrones/chicharrones-hub-1/graphs/contributors) | [1619](https://github.com/EGC-chicharrones/chicharrones-hub-1/graphs/contributors) | [3](https://github.com/EGC-chicharrones/chicharrones-hub-1/commit/098d809401946c132480b29c30fce72431ed9c00), [1](https://github.com/EGC-chicharrones/chicharrones-hub-1/commit/04812ff83bde16fe6db88b48c5640df6b6e61abd), [3](https://github.com/EGC-chicharrones/chicharrones-hub-1/commit/8e8952df27274c5753de7ac2555b1fb7a9c6aad6#diff-62ab8638804004a93a9d53d5e3cbbade1d8ba5867d111720146b6d84482dddd0), [3](https://github.com/EGC-chicharrones/chicharrones-hub-1/commit/4ecce51dfbb024d58a0040f68fba83c239b3b159) | [8](https://github.com/EGC-chicharrones/chicharrones-hub-1/issues/created_by/franavi) | Sign up validation (Low) y Advanced filtering (High)
[Pérez Manzano, Francisco](https://github.com/franciscoperezus) | 60 | [14](https://github.com/EGC-chicharrones/chicharrones-hub-1/graphs/contributors) | [1006](https://github.com/EGC-chicharrones/chicharrones-hub-1/graphs/contributors) | ZZ | [3](https://github.com/EGC-chicharrones/chicharrones-hub-1/issues?q=is%3Aissue+author%3AFranciscoPerezUS) | Descripción breve
[Pérez Vargas, Diego José](https://github.com/dxd-tech) | 60 | [25](https://github.com/EGC-chicharrones/chicharrones-hub-1/commits?author=DXD-Tech) | [1394](https://github.com/EGC-chicharrones/chicharrones-hub-1/graphs/contributors) | [2](https://github.com/EGC-chicharrones/chicharrones-hub-1/commit/99274e37ca9566eed6c51f2fc25f56230e24ee0f), [5](https://github.com/EGC-chicharrones/chicharrones-hub-1/commit/9eca313669c4da331e7017789ac020627885fc56), [4](https://github.com/EGC-chicharrones/chicharrones-hub-1/commit/59a2a89c57898129947b19cef51a98dd087cce7a) | [7](https://github.com/EGC-chicharrones/chicharrones-hub-1/issues/created_by/DXD-Tech) | Bot integration (telegram, discord..) (High) y Upload from GitHub / Zip (Medium)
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
El proyecto desarrollado por chicharrones-hub-1 en conjunto con chicharrones-hub-2 ha tenido, como objetivo principal, el desarrollo de nuevas funcionalidades para el sistema de UVLHub y la aplicación y el aprendizaje de técnicas de gestión de la configuración y trabajo en grupo para optimizar los procesos de desarrollo, pruebas y entrega de software.

El equipo chicharrones-hub-1 se ha encargado del desarrollo de los siguientes work items, que enriquecen la experiencia del usuario de UVLHub:
  * Bot integration (telegram, discord..) (High): creación de un bot para una app de mensajería instantánea que lleva funcionalidades de ULVHub a las mismas.
  * Advanced filtering (High): filtrado de datasets por el número de características, restricciones y otras propiedades específicas de sus modelos UVL.
  * Download in different formats (Medium): descargar modelos o datasets enteros en otros formatos (como dimacs).
  * Upload from GitHub / Zip (Medium): en el proceso de creación de un dataset, permitir al usuario subir modelos UVL desde un archivo .zip o desde un repositorio de GitHub público.
  * Sign up validation (Low): en el registro de usuario, requerir confirmación por email antes de permitir el inicio de sesión del nuevo usuario.
  * View user profile (Low): el usuario puede hacer clic en el perfil de otro usuario para ver únicamente los datasets que ha subido.

Uno de los puntos principales que destaca en la integración de los dos grupos es el acuerdo para seguir políticas y convenciones de commits, pull requests, issues y ramas. Esto hizo que fueran más legibles y comprensibles y establecieron unos requisitos mínimos para asegurar que cada una de ellas tuviera sentido y aportara algo al proyecto. Destacamos los mecanismos que se han usado para esta gestión:
* **Ramas:** la rama main se usa como principal, pero para realizar cambios sobre ella, se debe aprobar una pull request previamente (es decir, es una rama protegida). Las ramas se nombran según si representan una característica, una solución a un bug o una respuesta a una solicitud de cambio. Así, era más fácil identificar los objetivos de los commits realizados y enlazarlas a pull requests.
* **Commits:** el uso de Conventional Commits, con la obligación de incluir el identificador de la issue a la que pertenece, se hizo para aprovechar los mecanismos que tiene GitHub para enlazar commits e issues.
* **Issues:** para asegurar que no faltaba información para el desarrollo, se utilizaron plantillas predefinidas para WIs, bugs y cambios.
* **Pull Requests:** estas debían tener un nombre que coincidiera con el de la issue que le dio origen.

Todo esto permitió una mejor gestión, identificación y respuesta a los cambios y las nuevas funcionalidades que se añadían a la aplicación.

A lo largo del desarrollo, ha sido fundamental el diseño y la implementación de distintos tipos de pruebas, para garantizar el funcionamiento esperado de la aplicación. Indentificamos las siguientes clasificaciones:
* **Unitarias:** se centran en probar funcionalidad aislada del proyecto, como la lógica de métodos, servicios o repositorios específicos. Se ejecutan con pytest.
* **Interfaz:** simulan la interacción de un usuario con la aplicación web, simulando búsqueda de elementos, clics y pulsaciones de teclas. Se ejecutan con pytest.
* **Rendimiento:** ponen a pruebas las capacidades de acceso concurrente y simultáneo de numerosos usuarios a la vez. Se ejecutan con Locust. 

El uso de workflows como parte de las tareas automáticas demostró que no solo es posible automatizar muchas tareas en el desarrollo, como la ejecución de tests, el análisis del código fuente y el despliegue, sino que esto permite aumentar la garantía que tiene el equipo del correcto funcionamiento de su software.

Las tareas que fueron automatizadas mediante workflows de GitHub son las siguientes:
* **Ejecución de tests:** se ejecuta el conjunto de los tests detectados por pytest. Se devuelve el resultado: si todo está en orden, el sistema ha pasado las pruebas. En caso contrario, se muestra un aviso y la salida del programa.
* **Análisis de código:** el proyecto de chicharrones-hub ha hecho uso de herramientas de _linting_ para detectar malos olores y no conformidad con los estándares de estilo de Python. Esta tarea es importante ya que, si los errores menores son frecuentes, puede indicar la presencia de un fallo mucho mayor.
* **Evaluación de sintaxis:** todos los commits debían seguir el formato de Conventional Commits. Esto facilita su comprensión.
* **Integración continua:** el equipo ha hecho uso de Codacy, una herramienta de CI, para permitir la detección temprana de errores y la evaluación de métricas relacionadas con el código fuente.
    * **Test coverage:** como alternativa a esta herramienta, Coveralls ofrece una manera más directa de conocer el porcentaje de líneas de código que están cubiertas por tests. Conocer esto permite ver en qué ficheros del código fuente es más probable encontrar bugs. 
* **Despliegue continuo en Render:** un proceso más eficaz que empaquetar los cambios y desplegarlos manualmente en otro sistema.

Los resultados de la ejecución de estas tareas automáticas han permitido acelerar el proceso de revisión e integración de cambios considerablemente, además de apoyar la toma de decisiones. Por ejemplo, si en una pull request fallaba un test, se le pedía al creador de la misma que revisara su contribución y realizara las correcciones necesarias para eliminar las causas de este error.

Cabe destacar que el despliegue de la aplicación, además de realizarse en Render, está disponible en contenedores Docker. Las imágenes se encuentran publicadas en Docker Hub e incluyen sus dependencias y puertos expuestos. Esto permite un despliegue sencillo, sin necesidad de realizar una configuración adicional extensiva.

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