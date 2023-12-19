>El documento del proyecto debe ser un documento que sintetice los aspectos del proyecto elegido para su desarrollo con respecto a los temas vistos en >clases. 

>Debe tener claramente identificados los nombres y apellidos de cada componente, grupo al que pertenecen (1, 2, o 3 mañana o tarde), curso académico, >nombre del proyecto (seguir la política de nombres). Use este [[modelo de portada]] para el documento del proyecto y alójelo en su repositorio o en >una página del [wiki](https://1984.lsi.us.es/wiki-egc/) de la asignatura.  

>Debe ser un documento elaborado en formato [wiki]. 

>Debe ser un documento presentado de manera profesional guardando la forma en los estilos y contenidos y con el máximo nivel de rigor académico y >profesional.

>Este curso se recomienda que el documento se aloje o bien en el [wiki de la asignatura](https://1984.lsi.us.es/wiki-egc/) o bien en el repositorio del >proyecto usando para ello el lenguaje de [markdown](https://guides.github.com/features/mastering-markdown/) que ofrece github. 

>Tenga en cuenta los siguientes comentarios generales: 

>* Siempre diferencie claramente las secciones y subsecciones y para ello use etiquetas de encabezado como las que se disponen en los lenguajes tipo >_markdown_

# decide-part-chiquito2
* Grupo 2
* Curso escolar: 2023/2024
* Asignatura: Evolución y gestión de la configuración
## Miembros del equipo

| Miembro | Implicación |
| ------------- | ------------- |
| [Pérez Vázquez, Alejandro](https://github.com/alepervaz)  | 10 |
| [Ramírez López, Juan Carlos](https://github.com/JuanCarlosRL)    | 10 |
| [Ruiz Porcel, Carmen](https://github.com/CarmenRuizPorcel) | 10 |
| [Santiago Félix, Alejandro](https://github.com/alesanfe) | 10 |
| [Santiago Sánchez, Sergio](https://github.com/sersansan2) | 10 |
| [Vico Martín, María](https://github.com/marvicmar) | 10 |

## Enlaces de interés:
* [repositorio de código](https://github.com/Decide-chiquito/decide-part-chiquito.git) 
* [sistema desplegado](https://decide-part-chiquito.onrender.com/) 
* [documentación generada con los distintos procesos](https://github.com/Decide-chiquito/decide-part-chiquito/tree/master/doc)

# Apartados del documento 

>El documento del proyecto tendrá (al menos) que sintetizar los siguientes apartados:

### Indicadores del proyecto

>(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)

>Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
>------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
>[Apellidos, nombre](https://github.com/nombredeusuariodegithub) | HH | XX | YY | ZZ | II | Descripción breve 
>[Apellidos, nombre](https://github.com/nombredeusuariodegithub) | HH | XX | YY | ZZ | II | Descripción breve 
>[Apellidos, nombre](https://github.com/nombredeusuariodegithub) | HH | XX | YY | ZZ | II | Descripción breve 
>**TOTAL** | tHH  | tXX | tYY | tZZ | tII | Descripción breve 

>La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
>  * Horas: número de horas empleadas en el proyecto
>  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
>  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de >terceros
>  * Test: solo contar los test realizados por el equipo nuevos
>  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
>  * Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Pérez Vázquez, Alejandro](https://github.com/alepervaz) | HH | XX | YY | ZZ | II | Descripción breve 
[Ramírez López, Juan Carlos](https://github.com/JuanCarlosRL) | HH | XX | YY | ZZ | II | Descripción breve 
[Ruiz Porcel, Carmen](https://github.com/CarmenRuizPorcel) | 50| XX | YY |8| 4 | Empecé con la tarea de mejorar la interfaz de administración por lo que decidí implementar la aplicación de Unfold ya que se trata de una interfaz bonita y sencilla de implementa, después se me asignó la tarea de implementar el backup automático, pero debido a múltiples problemas en el desarrollo de la funcionalidad y después de probar las sugerencias del profesor y que no dieran resultado se decidió cerrar la issue y continuar con otra. Al final, implementé la funcionalidad de reportar una incidencia, para que los usuarios que utilicen decide puedan abrir un ticket por si surge algún problema o tiene alguna sugerencia, estos tickets pueden ser gestionados por el admin.
[Santiago Félix, Alejandro](https://github.com/alesanfe) | HH | 19| 619 | 9| 5| Comencé implementando una API Rest para administradores. Al darme cuenta de que parte de esta ya estaba implementada en el propio proyecto, decidí ampliarla para que estuviera disponible el CRUD completo. Posteriormente, me encargué de la funcionalidad para la recuperación de contraseña, la cual no presentó ningún problema y se programó y probó en el mismo día. Después, fui uno de los miembros encargados de los flujos de trabajo para la correcta automatización del proyecto. Luego, modifiqué el script de construcción, realizando cambios en el Dockerfile para que la imagen permitiera el uso de los comandos con los que estamos familiarizados, buscando una mayor optimización de espacio y despliegue. También se realizaron modificaciones en otros archivos, como el NGINX. Posteriormente, me encargué de implementar las variables de entorno y corregir errores en la configuración, como la ubicación incorrecta de los módulos y las aplicaciones instaladas. En el proceso, se encontró un error en los archivos estáticos y se corrigió.
[Santiago Sánchez, Sergio](https://github.com/sersansan2) | HH | XX | YY | ZZ | II | Descripción breve 
[Vico Martín, María](https://github.com/marvicmar) | HH | XX | YY | ZZ | II | Descripción breve 
**TOTAL** | tHH  | tXX | tYY | tZZ | tII | Descripción breve 

### Integración con otros equipos
Los equipos decide-part-chiquito-1 y decide-part-chiquito-2 se han integrado y han trabajado juntos para varías tareas como por ejemplo:

- Despliegue, el grupo decide-part-chiquito-1 ha preparado docker y vagrant y el grupo decide-part-chiquito-2 ha preparado el despliegue en Render. Además a lo largo del desarrollo han surgido problemas como la perdida de los estilos del proyecto en docker, para arreglar problemas de este estilo ambos equipos han colaborado.

- Traducción, el grupo decide-part-chiquito-2 se ha encargado de traducir toda la interfaz y hacer que puede ser traducible de ingles a español y de español a ingles

- Automatización de la integración, ambos grupos han trabajado para crear workflows con distintas comprobaciones para que se ejecuten en las pull request

- Interfaces responsive, el grupo decide-part-chiquito-1 se ha encargado de hacer que todas las interfaces se vena bien en dispositivos móviles incluyendo también las interfaces del grupo decide-part-chiquito-2

- Ambos grupos tambien han colaborado en la revisión del codigo, ya que cuando se ha subido alguna pull request en algunos casos los integrantes de un equipo han revisado el código que han subido los integrantes del otro equipo.


## Resumen ejecutivo (800 palabras aproximadamente)
Nos encontramos ante decide-part-chiquito, el proyecto resultado de la colaboración de los grupos decide-part-chiquito1 y decide-part-chiquito2. Teniendo como base la aplicación de voto electrónico Decide, ambos equipos han buscado mejorar las prestaciones y funcionalidades de dicho sistema con nuevas e interesantes propuestas que hacen que la experiencia de los usuarios se vea mejorada notablemente. Hay que remarcar que el desarrollo se encuentra claramente marcado por los procesos y actividades aprendidos en la asignatura de Evaluación y Gestión de la Configuración del grado en Ingeniería Informática - Ingeniería del Software, la cual ha sido el marco fundamental para el desarrollo del proyecto. En este caso, nos vamos a centrar en las aportaciones ha desarrollado el grupo decide-part-chiquito2, así como se van a comentar los procesos que han tenido que seguir para poder realizar todas las implementaciones.

La aplicación Decide ha sido la base de nuestro proyecto. Se trata de un sistema ya implementado por otro grupo de desarrolladores que nos hemos encargado de entender para, posteriormente, poder realizar todos los cambios que el grupo ha visto necesario. Decide cuenta con múltiples subsistemas independientes que funcionan entre sí con el objetivo de hacer funcionar el sistema de voto electrónico. Todos estos subsistemas son parte de un todo, y los cambios en uno de ellos, puede implicar la necesidad de hacer modificaciones en otros, con el objetivo de mantener la máxima coherencia en el producto final. De esta forma, la aplicación cuenta con módulos tales como autenticación, cabina de votación, base, censo, recuento, post-procesado, almacenamiento de votos, votaciones y visualizador, con la incorporación de un nuevos módulos como el de usuarios, ticket o mailer, con el objetivo de hacer que el sistema sea completamente usable para todos los usuarios, habilitándose muchas nuevas funcionalidades, y no solo centrándonos en la vista y tareas que puede ejecutar un administrador, además permitir una mejor comunicación con los usuarios y animar a mejorar Decide con las sugerencias y problemas que estos se pueden encontrar usando el programa.

Atendiendo a todo esto, decide-part-chiquito2 ha realizado múltiples incrementos funcionales, abarcando muchos de estos módulos. Estas nuevas funcionalidades son las que se mencionan a continuación: se ha ampliado la funcionalidad del módulo de votaciones permitiendo crear votaciones con voto único para que un usuario no pueda votar dos veces en la misma votación y se ha dado soporte a votaciones con múltiples preguntas; por otro lado se ha implementado un sistema de envío de correo la cual decide-part-chiquito1 ha hecho uso para implementar sus funcionalidades; se ha ampliado también el modulo de visualizador para que se presenten los resultados de las votaciones con distintas gráficas; además, se ha mejorado el modulo de censo permitiendo poder poner etiquetas en los censos; también se ha incrementado las funcionalidades de los compañeros del otro grupo como añadir la recuperación de contraseña en el registro de autenticación, crear la funcionalidad de logout y se han creado los listados de votaciones activas de un usuario y el de resultados de votaciones en las que ha participado el usuario; se ha implementado una API Rest para administradores y se han mejorado varias interfaces como la de administración, la de navegación y la de home, y se ha creado una interfaz para ver las notificaciones de las votaciones donde está un usuario censado con un filtro de nombre y fecha para las votaciones; se ha creado también el módulo ticket para permitir a los usuario reportar las incidencias encontradas o compartir sus sugerencias mediante un botón accesible en todas la ventanas, además permite al administrador gestionar estos tickets; por último se ha internacionalizado Decide haciendo una interfaz traducible y traduciendo la interfaz al español. Todas estas funcionalidades, acompañadas de sus correspondientes tests que verifican su correcto funcionamiento y manteniendo altos porcentajes de cobertura.

Para poder realizar todos estos cambios, se han definido y seguido diferentes políticas y procesos los cuales han ayudado a que el trabajo se encuentre organizado y que cualquier mínima modificación esté monitorizada de principio a fin. Estamos hablando de múltiples políticas para procesos como la gestión de equipos, la gestión del código, la realización de commits, la integración de cambios o la gestión de incidencias, entre otros. Desde decide-part-chiquito2 se han seguido una serie de procesos bien definidos con los que se han facilitado las labores de gestión, implementación y seguimiento, y con los que se ha evitado el caos en el código, primando el orden y la claridad.

Por último, es importante mencionar el entorno de desarrollo empleado, mencionando que todos los desarrolladores han trabajado desde Visual Studio Code dentro de instalaciones de Ubuntu 22.03 LTS. El código se encuentra en lenguaje Python fundamentalmente, y se ha hecho uso del framework Django, todos estos elementos de desarrollo, heredado como es evidente, del proyecto inicial de Decide.

Con este proyecto, se han reforzado firmemente los conocimientos de los desarrolladores, ya no solo el conocimiento puramente técnico y relacionado con la implementación, sino fundamentalmente en el ámbito de la gestión en proyectos de desarrollo software.

A continuación, con los siguientes apartados, vamos a tratar en mayor profundidad todos los puntos vistos brevemente en este resumen. Así, vamos a ver los siguientes apartados: descripción del sistema, visión global del proceso de desarrollo, entorno de desarrollo, ejercicio de propuesta de cambio, y conclusiones y trabajo futuro.

### Descripción del sistema (1.500 palabras aproximadamente)
Se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto. 

### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente. 

### Entorno de desarrollo (800 palabras aproximadamente)
Debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí. 

### Ejercicio de propuesta de cambio
Se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto. 

### Conclusiones y trabajo futuro
Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega