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



### Indicadores del proyecto
>La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
>  * Horas: número de horas empleadas en el proyecto
>  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
>  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de >terceros
>  * Test: solo contar los test realizados por el equipo nuevos
>  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
>  * Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Pérez Vázquez, Alejandro](https://github.com/alepervaz) | 75 | 50 | 1045 | 11 | 17 | En primer lugar comencé realizando la configuración del repositorio para conseguir tener un entorno de de integración continua sobre el que trabajar, además realice la conexión de codacy con el nuestro repositorio para poder analizar el código que íbamos subiendo. En segundo lugar pase a hacer los listados del usuario tanto para las cabinas de votación donde te mostraba un listado de las votaciones activas en las que te encuentras en el censo, como de los resultados de las votaciones en las que has participado, todo ello comprobado con sus correspondientes test. Luego proseguí realizando la funcionalidad que proveía al usuario de un botón para iniciar y cerrar sesión, de nuevo realizando los test. Además añadí la traducción de la pagina a ingles o español en base al idioma que tuviera el navegador en uso. Uno de los problemas que conllevo a una subida de las horas de trabajo fue que la traducción provocaba el error de muchos test, los cuales tuve que arreglar. Finalmente mi ultima tarea consistió en realizar los test para la funcionalidad de preguntas múltiples de un compañero.     
[Ramírez López, Juan Carlos](https://github.com/JuanCarlosRL) | 76 | 35 | 1017 | 14 | 11 | Inicié el proyecto desarrollando un script de inicialización que configura todo el entorno desde cero. Este script incluye la creación de un entorno virtual, la gestión de dependencias, la configuración de la base de datos, la implementación de pruebas, la cobertura de código y otras configuraciones fundamentales. Luego, me encargué de la carga de datos para Docker, creando y configurando el archivo de población (populate) para asegurar un despliegue eficiente de la aplicación. Para mejorar la accesibilidad de la aplicación, implementé una interfaz traducible que permite a la aplicación detectar el idioma del usuario y traducir la página en consecuencia al español o al inglés. En el ámbito de las funcionalidades de votación, añadí la entidad de etiquetas para clasificar y facilitar el filtrado en el censo. También implementé la opción de voto único, permitiendo configurar una votación para que solo se pueda votar una vez o permita múltiples intentos, proporcionando flexibilidad en la creación de votaciones. Además, reestructuré la aplicación para admitir la creación de votaciones con un número variable de preguntas, lo que permite una mayor personalización y adaptabilidad en la configuración de votaciones. 
[Ruiz Porcel, Carmen](https://github.com/CarmenRuizPorcel) | 65| 26 | 434 |8| 8 | Empecé con la tarea de mejorar la interfaz de administración por lo que decidí implementar la aplicación de Unfold ya que se trata de una interfaz bonita y sencilla de implementa, después se me asignó la tarea de implementar el backup automático, pero debido a múltiples problemas en el desarrollo de la funcionalidad y después de probar las sugerencias del profesor y que no dieran resultado se decidió cerrar la issue y continuar con otra. Al final, implementé la funcionalidad de reportar una incidencia, para que los usuarios que utilicen decide puedan abrir un ticket por si surge algún problema o tiene alguna sugerencia, estos tickets pueden ser gestionados por el admin.
[Santiago Félix, Alejandro](https://github.com/alesanfe) | 77 | 37 | 715 | 9| 10| Comencé implementando una API Rest para administradores. Al darme cuenta de que parte de esta ya estaba implementada en el propio proyecto, decidí ampliarla para que estuviera disponible el CRUD completo. Posteriormente, me encargué de la funcionalidad para la recuperación de contraseña, la cual no presentó ningún problema y se programó y probó en el mismo día. Después, fui uno de los miembros encargados de los flujos de trabajo para la correcta automatización del proyecto. Luego, modifiqué el script de construcción, realizando cambios en el Dockerfile para que la imagen permitiera el uso de los comandos con los que estamos familiarizados, buscando una mayor optimización de espacio y despliegue. También se realizaron modificaciones en otros archivos, como el NGINX. Posteriormente, me encargué de implementar las variables de entorno y corregir errores en la configuración, como la ubicación incorrecta de los módulos y las aplicaciones instaladas. En el proceso, se encontró un error en los archivos estáticos y se corrigió.
[Santiago Sánchez, Sergio](https://github.com/sersansan2) | 65 | 60 | 971 | 6 | 10 | Desarrollé la lógica para el envío de correo electrónicos, ademas de implementar la auditorias de tablas con el fin de detectar errores de forma más sencilla. A su vez, diseñé una interfaz gráfica que permita la navegación, trate de que la aplicación compartiese el mismo estilo en cada una de sus pantallas. Finalmente realicé el despliegue en el Pass Render, además de la automatización de nuevas versiones al realizar cambios en main. He necesitado muchos commits debido a que cada vez que realizo un cambio en el despliegue necesito hacer un commit para probarlo.
[Vico Martín, María](https://github.com/marvicmar) | 65 | 17 | 803 | 6 | 9 | En primer lugar, mejore la representación de los votos mostrados en visualizer mediante la implementación de un gráfico, para lograr una salida más visualmente atractiva. Posteriormente, desarrolle una nueva interfaz completa con su lógica correspondiente. Esta interfaz muestra al usuario todas las votaciones en las que se encuentra censado a modo de notificación, mostrando detalles como el título de la misma, el estado en que se encuentra (Abierta, Cerrada, Creada), e información sobre si ya ha participado en dicha votación. La interfaz permite al usuario realizar clic en las votaciones, redirigiéndolos a visualizer o booth según el estado de la votación. Además, incorporé un filtro de búsqueda, que facilita la localización de votaciones por fechas o nombres. Esta funcionalidad fue sometida a sus respectivos test de prueba. Finalmente, he realizado dos workflows analyse_with_devsking y analyse_with_qodana, con el objetivo de mejorar la calidad del código. 
**TOTAL** | 423  | 225| 4985 | 54| 61 | Se han implementado bastantes cambios que abarcan funcionalidades y que ayudan a la integración continua, la automatización de proceso y al despliegue  

### Integración con otros equipos
Los equipos decide-part-chiquito-1 y decide-part-chiquito-2 se han integrado y han trabajado juntos para varías tareas como por ejemplo:

- Despliegue, el grupo decide-part-chiquito-1 ha preparado docker y vagrant y el grupo decide-part-chiquito-2 ha preparado el despliegue en Render. Además a lo largo del desarrollo han surgido problemas como la perdida de los estilos del proyecto en docker, para arreglar problemas de este estilo ambos equipos han colaborado.

- Traducción, el grupo decide-part-chiquito-2 se ha encargado de traducir toda la interfaz y hacer que puede ser traducible de ingles a español y de español a ingles

- Automatización de la integración, ambos grupos han trabajado para crear workflows con distintas comprobaciones para que se ejecuten en las pull request

- Interfaces responsive, el grupo decide-part-chiquito-1 se ha encargado de hacer que todas las interfaces se vean bien en dispositivos móviles incluyendo también las interfaces del grupo decide-part-chiquito-2

- Ambos grupos tambien han colaborado en la revisión del codigo, ya que cuando se ha subido alguna pull request en algunos casos los integrantes de un equipo han revisado el código que han subido los integrantes del otro equipo.


## Resumen ejecutivo (800 palabras aproximadamente)
Nos encontramos ante decide-part-chiquito, el proyecto resultado de la colaboración de los grupos decide-part-chiquito1 y decide-part-chiquito2. Teniendo como base la aplicación de voto electrónico Decide, ambos equipos han buscado mejorar las prestaciones y funcionalidades de dicho sistema con nuevas e interesantes propuestas que hacen que la experiencia de los usuarios se vea mejorada notablemente. Hay que remarcar que el desarrollo se encuentra claramente marcado por los procesos y actividades aprendidos en la asignatura de Evaluación y Gestión de la Configuración del grado en Ingeniería Informática - Ingeniería del Software, la cual ha sido el marco fundamental para el desarrollo del proyecto. En este caso, nos vamos a centrar en las aportaciones ha desarrollado el grupo decide-part-chiquito2, así como se van a comentar los procesos que han tenido que seguir para poder realizar todas las implementaciones.

La aplicación Decide ha sido la base de nuestro proyecto. Se trata de un sistema ya implementado por otro grupo de desarrolladores que nos hemos encargado de entender para, posteriormente, poder realizar todos los cambios que el grupo ha visto necesario. Decide cuenta con múltiples subsistemas independientes que funcionan entre sí con el objetivo de hacer funcionar el sistema de voto electrónico. Todos estos subsistemas son parte de un todo, y los cambios en uno de ellos, puede implicar la necesidad de hacer modificaciones en otros, con el objetivo de mantener la máxima coherencia en el producto final. De esta forma, la aplicación cuenta con módulos tales como autenticación, cabina de votación, base, censo, recuento, post-procesado, almacenamiento de votos, votaciones y visualizador, con la incorporación de un nuevos módulos como el de usuarios, ticket o mailer, con el objetivo de hacer que el sistema sea completamente usable para todos los usuarios, habilitándose muchas nuevas funcionalidades, y no solo centrándonos en la vista y tareas que puede ejecutar un administrador, además permitir una mejor comunicación con los usuarios y animar a mejorar Decide con las sugerencias y problemas que estos se pueden encontrar usando el programa.

Atendiendo a todo esto, decide-part-chiquito2 ha realizado múltiples incrementos funcionales, abarcando muchos de estos módulos. Estas nuevas funcionalidades son las que se mencionan a continuación: se ha ampliado la funcionalidad del módulo de votaciones permitiendo crear votaciones con voto único para que un usuario no pueda votar dos veces en la misma votación y se ha dado soporte a votaciones con múltiples preguntas; por otro lado se ha implementado un sistema de envío de correo la cual decide-part-chiquito1 ha hecho uso para implementar sus funcionalidades; se ha ampliado también el modulo de visualizador para que se presenten los resultados de las votaciones con distintas gráficas; además, se ha mejorado el modulo de censo permitiendo poder poner etiquetas en los censos; también se ha incrementado las funcionalidades de los compañeros del otro grupo como añadir la recuperación de contraseña en el registro de autenticación, crear la funcionalidad de logout y se han creado los listados de votaciones activas de un usuario y el de resultados de votaciones en las que ha participado el usuario; se ha implementado una API Rest para administradores y se han mejorado varias interfaces como la de administración, la de navegación y la de home, y se ha creado una interfaz para ver las notificaciones de las votaciones donde está un usuario censado con un filtro de nombre y fecha para las votaciones; se ha creado también el módulo ticket para permitir a los usuario reportar las incidencias encontradas o compartir sus sugerencias mediante un botón accesible en todas la ventanas, además permite al administrador gestionar estos tickets; por último se ha internacionalizado Decide haciendo una interfaz traducible y traduciendo la interfaz al español. Todas estas funcionalidades, acompañadas de sus correspondientes tests que verifican su correcto funcionamiento y manteniendo altos porcentajes de cobertura.

Para poder realizar todos estos cambios, se han definido y seguido diferentes políticas y procesos los cuales han ayudado a que el trabajo se encuentre organizado y que cualquier mínima modificación esté monitorizada de principio a fin. Estamos hablando de múltiples políticas para procesos como la gestión de equipos, la gestión del código, la realización de commits, la integración de cambios o la gestión de incidencias, entre otros. Desde decide-part-chiquito2 se han seguido una serie de procesos bien definidos con los que se han facilitado las labores de gestión, implementación y seguimiento, y con los que se ha evitado el caos en el código, primando el orden y la claridad.

Por último, es importante mencionar el entorno de desarrollo empleado, mencionando que todos los desarrolladores han trabajado desde Visual Studio Code dentro de las maquinas virtuales proporcionadas por la asignatura y algunos compañeros con Linux instalados en sus equipos. El código se encuentra en lenguaje Python fundamentalmente, y se ha hecho uso del framework Django, todos estos elementos de desarrollo, heredado como es evidente, del proyecto inicial de Decide.

Con este proyecto, se han reforzado firmemente los conocimientos de los desarrolladores, ya no solo el conocimiento puramente técnico y relacionado con la implementación, sino fundamentalmente en el ámbito de la gestión en proyectos de desarrollo software.

A continuación, con los siguientes apartados, vamos a tratar en mayor profundidad todos los puntos vistos brevemente en este resumen. Así, vamos a ver los siguientes apartados: descripción del sistema, visión global del proceso de desarrollo, entorno de desarrollo, ejercicio de propuesta de cambio, y conclusiones y trabajo futuro.

### Descripción del sistema (1.500 palabras aproximadamente)
En este apartado, trataremos de comentar de forma detallada una descripción del sistema en el que hemos trabajado. Para ello, trataremos de realizar una descripción de todos los componentes del sistema tanto técnica como funcional y las relaciones que tienen los mismos. Para finalizar, trataremos de enumerar detalladamente todos los cambios que hemos realizado.

Nuestro sistema trata de una plataforma de voto electrónico llamada Decide, un sistema desarrollado para la asignatura Evaluación y Gestión de la Configuración  al que vamos a aplicarle ciertos incrementos funcionales para tratar de adaptarlo a nuestras necesidades.

En este caso, la arquitectura de Decide trata de ciertos subsistemas que funcionan de forma independiente conectados entre sí mediante API. Esto permite que cada parte se encargue de una tarea concreta en el sistema de voto. Por tanto, tendremos que coordinar todo el desarrollo para que se puedan comunicar y el sistema funcione en conjunto correctamente. A continuación, detallamos los subsistemas:

* **Autenticación (Authentication)**:
Este componente garantiza toda la seguridad e integridad del proceso de autenticación de los votantes, evitando fraudes y suplantaciones. Con esto, conseguimos que nuestro sistema sepa exactamente la persona que va a votar y que no pueda votar más de una vez. Utiliza técnicas seguras de autenticación como puede ser el uso de tokens.	
Se integra con _usuarios_ para validar la identidad durante el registro, inicio o edición. También, _Censo y cabina de votación_ para comprobar si el usuario está en el censo y puede votar.

* **Cabina de votación (Booth)**:
Se basa en la interfaz para poder votar, mostrando una votación en concreto y permitiendo al votante ejercer su derecho. Desarrolla una interfaz de usuario intuitiva y segura. Se integra con el módulo de _votaciones_ para obtener la votación sobre la que se va a votar y _recuento_ para mandar el voto que se ha realizado. También, _Censo y autenticación_ para comprobar si el usuario está en el censo y puede votar.

* **Base (Base)**:
Este subsistema se utiliza en forma de librería, ofreciendo distintas funcionalidades comunes para los demás.
Proporciona funciones comunes para todos los subsistemas. Se integra con la mayoría de los subsistemas.

* **Censo (Census)**:
Trata de autorizar a una persona concreta votar en una votación concreta, es decir, gestiona la lista de votantes autorizados para cada votación. Se integra con _autenticación y cabina de votación_ para comprobar si el usuario está en el censo y puede votar.

* **Recuento (Mixnet)**:
Se encarga de toda la parte criptográfica de una votación a la hora de cifrar los votos para, más tarde, descifrarlos y poder realizar el recuento. Diremos que se trata de una red de ordenadores que van a generar una clave compartida para cifrar los votos y de esta manera, solo se podrá descifrar cuando todas las autoridades se pongan de acuerdo. A la hora de contar los votos, se aplica un barajado, cumpliendo el anonimato de cada votante sin saber qué ha votado cada usuario. Implementa algoritmos criptográficos para asegurar la 
 confidencialidad y anonimato de los votos con una red de distintos ordenadores que participan en el proceso. Se integra con _cabina de votación_ de la que recibe un voto y lo manda al subsistema de _almacenamiento de votos_. Tras hacer el correspondiente recuento, envía los votos para el _post-procesado_.

* **Post-procesado (Postproc)**:
Este subsistema es el encargado de procesar los resultados del recuento. Es decir, se encarga de traducir y aplicar las reglas que hayamos definido al recuento. Implementa los algoritmos específicos para cada método de recuento con lógica avanzada como pueden ser la ley d´Hont. Se integra con _votación y visualizador_ al obtener la votación y el tipo de procesamiento que necesita y enviarlo al _Visualizador_. También, con _Autenticación_ al necesitar el token del autenticado para realizar todos los cálculos.

* **Almacenamiento de votos (Store)**:
Se encarga de todo el almacenamiento de votos cifrados. Incluye toda la información en la base de datos de los elementos cifrados para garantizar la confidencialidad. Se integra con el _recuento _ para almacenar los votos cifrados y obtenerlos para, posteriormente, descifrar.

* **Votaciones (Voting)**:
Es la base de todo el proyecto, define una posible votación con una pregunta asociada con distintas opciones y configuraciones. Almacena toda la información detallada sobre las votaciones. Se integra con varios como pueden ser el _Censo, Cabina de votación, Post-procesado, Visualizador_, ya que todos necesitan saber la votación que están tratando.

* **Visualizador (Visualizer)**:
Encargado de obtener el post-procesado y mostrarlo de manera gráfica y entendible para el usuario final. Trata de desarrollar una interfaz gráfica representando todos los resultados.	Se integra con _Votación y post-procesado_ ya que recibe los datos de la votación y el recuento para mostrarlos al usuario.

* **Usuarios (Users)**:
Este módulo está fuertemente relacionado con el módulo de autenticación pero la diferencia está en que este módulo permite al usuario final realizar todos los procesos de registro, inicio y edición de forma autónoma  sin necesidad de que lo realice el administrador. De forma técnica diremos que gestiona toda la información de los usuarios. Se integra con _autenticación_ al validar la identidad de las personas que están haciendo uso de este modulo.

* **Mailer**:
Este modulo se encarga de los envíos de emails a los usuarios para mejorar la comunicación con los usuario.

* **Ticket**:
Este subsistema es el encargado de la creación de ticket, que permite a los usuarios reportar las incidencias encontradas y enviar sugerencias sobre la  plataforma, además permite a el admin administrar estos tickets para estar seguro de cuales de ellos estén por resolver, cuales resueltos y cuales no se van a resolver.

A continuación, se detallará todos los cambios que hemos desarrollado los miembros de decide-part-chiquito2 al proyecto:

* **Internacionalización de Decide**:Esta cambio tenia como finalidad conseguir una interfaz traducible tanto en ingles como en español, dicha traducción esta configurada de forma automática para detectar el idioma del navegador en el que se accede a la plataforma de decide y mostrarte tu idioma de preferencia. 

* **Envío de mails**: Se ha desarrollado un sistema para permitir el envío de emails dentro del sistema de una forma eficiente y rápida.

* **Resultados de las votaciones con gráficas**: Se ha implementado una representación gráfica para mostrar los datos en visualizer, concretamente se ha optado por un gráfico de barras ya que es uno de los más usado para este tipo de resultados.

* **Interfaz para ver las notificaciones de las votaciones**: La interfaz notifica al usuario sobre sus votaciones en las que se encuentra censado, mostrando detalles como título, estado (Abierta, Cerrada, Creada) y su participación previa. Permite clics para redirigir a visualizer o booth según el estado, incorpora un filtro de búsqueda por fechas y nombres, y ha sido sometida a pruebas exhaustivas.

* **Interfaz de navegación**: Dado que originalmente la navegación del sistema se basaba en el rutas y no era cómoda para el usuario final, se ha desarrollado un sistema de navegación dentro del sistema, con sus correspondientes rutas, de tal forma que el usuario no necesite escribir directamente la ruta, sino que mediante una serie de botones llegue a su destino.

* **Auditoria de la base de datos**: Para otorgar el poder de comprobar las transacciones realizadas a nivel de base de datos se ha llevado a cabo un proceso por el cual se realiza una auditoria de las tablas implicadas en el sistema, registrando por ende todos los cambios que se realicen en las mismas.

* **Etiqueta para los censos**: Se introdujo la entidad de etiquetas como una funcionalidad esencial para clasificar y mejorar el filtrado en los censos. Esta característica permite asignar etiquetas a los participantes o elementos del censo, lo que facilita la organización y categorización de la información. La implementación de etiquetas proporciona una herramienta valiosa para los administradores al permitirles realizar búsquedas más específicas y filtrar datos de manera más efectiva dentro de los censos.

* **Voto único**: Se implementó la opción de voto único para ofrecer flexibilidad en la configuración de las votaciones. Esta característica permite a los creadores de votaciones decidir si desean restringir los votos a una única participación por usuario o permitir múltiples intentos, guardándose sólo el último intento efectuado. La capacidad de configurar una votación como de "voto único" o permitir múltiples votos brinda a los administradores un control preciso sobre el proceso electoral, adaptándolo a diferentes contextos y requisitos.

* **Múltiples preguntas por votación**: Se realizó una reestructuración significativa en la aplicación para admitir la creación de votaciones con múltiples preguntas. Esta mejora permite configurar encuestas con un número variable de preguntas, lo que amplía considerablemente las posibilidades de recopilación de información, permitiendo crear desde encuestas simples hasta cuestionarios más complejos con varias preguntas. Esta funcionalidad contribuye a hacer la aplicación más versátil y adaptable a diversas necesidades de recopilación de datos mediante votaciones.

* **Listado de votaciones activas de un usuario**: El objetivo de este cambio era proporcionar al usuario un listado de las votaciones que se encuentran activas y en las que dicho usuario se encuentra en el censo y por tanto puede participar de forma activa

* **Listado de resultados de votaciones**: Con este cambio proporcionamos al usuario un listado de los resultados de las votaciones en las que ha participado 

* **Logout de la aplicación**: Se ha implementado un la funcionalidad que permite al usuario cerrar sesión en la plataforma

* **API Rest**: Se ha implementado una funcionalidad que permite a los administradores poder utilizar una API completa de los usuarios ya que antes el usuario no podía hacer un CRUD completa sobre las entidades de votación.

* **Recuperación de contraseña**: El usuario tendrá la capacidad de recuperar la contraseña mediante su correo teniendo que dar una contraseña que sea válida para asegurarnos que la nueva contraseña sea lo suficientemente fuerte y no pueda ser comprometida.

* **Interfaz de administrador**: Se ha mejorado la estética del panel de administración para que sea más agradable cuando los clientes accedan a ella, esta mejora estética se ha llevado a cabo mediante la app de Unfold

* **Reportar inicidencias**: Se ha creado un nuevo módulo para que esta funcionalidad sea posible, en este modulo se ha implementado un formulario para crear una incidencia indicando el título y la descripción de la incidencia/sugerencia. Este formulario es accesible mediante un botón de  "Report incidence" que se encuentra en la barra de navegación por lo que se puede acceder a el desde todas las pantallas. Por otro lado, el admin puede ver todos lo tickets publicados en la interfaz de admin y puede gestionarlos cambiándole el estado, o a resuelto o no resuelto (el estado por defecto es pendiente), además el admin puede filtrar los tickets según su estado.

* **Tests**: Se han realizado todas las pruebas correspondientes a las funcionalidades que hemos realizado, con el objetivo de mantener la cobertura de pruebas de la aplicación en un 80-90% y que se prueben correctamente todos los incrementos realizados.

* **Despliegue en Render**: Se ha llevado a cabo el despliegue en el País Render, además mediante un workflow se ha conseguido automatizar la actualización del sistema.

Adicionalmente cabe mencionar la creación de un script de inicialización del proyecto "init.sh" el cual se encarga de configurar todo desde cero, incluyendo la creación el entorno virtual, configuración del mensaje de commit, instalación de dependencias, configuración de la base de datos, ejecución de las pruebas y análisis de cobertura entre otras configuraciones fundamentales para inicializar el proyecto.

### Visión global del proceso de desarrollo
La finalidad de este apartado es mostrar le proceso que se ha seguido que se ha seguido para implementar cambios en el proyecto. Enlazando el proceso con las herramientas y se podrán un ejemplo de un cambio para mostrar como abordaríamos el desarrollo de dicho cambio hasta llevarlo a producción. En primer lugar, antes de empezar a pensar en proponer y en hacer cambios, decidimos reunirnos para tomar dos decisiones importantes como serían la política de gestión de equipos y la política de gestión del código donde se definió como se usaría el repositorio de código (el mismo para ambos equipos), la estrategia de ramificación (gitflow) , la política de commits (conventional commits) y como se integrarían los cambios (las pull request a develop necesitan una aprobación y a master necesitan dos).

Posteriormente, tras el primer milestone, los equipos que colaboraríamos decidimos hacer una reunión para repartirnos los subsistemas de la aplicación entre los dos grupos, para que cada grupo propusiese cambios en los subsistemas que le correspondiesen. En esta reunión también se definieron. Una vez repartidos los subsistemas cada equipo propuso un conjunto de posibles cambios como podrían ser el inicio de sesión con certificado digital, la reutilización de censo, la traducción, hacer las interfaces responsive etc. Siempre teniendo en cuenta las dependencias que podrían tener unas tareas con otras.

Tras proponer y repartir las tareas, aun no se podía empezar a desarrollar cambios ya que faltaban algunos aspectos importantes por definir y tratar, por lo que ambos grupos decidimos volver a reunirnos para tratar estos aspectos. En la reunión se acordaron la política de pruebas y automatización de las mismas, la política de integración continua que se utilizaría inicialmente en el proyecto, la política de despliegue y entrega y la política de gestión de las incidencias.

Tras todos esto sucesos, ya podíamos empezar a poner en práctica el proceso para implementar los cambios, por lo tanto, ahora pasaremos a comentarlo. El proceso de desarrollo comienza cuando se identifica un cambio o una incidencia, tras la identificación hay que crear una issue en Git Hub y hay que añadirla al listado de incidencias que tenemos en Google drive, quien la identifica además tiene que rellenar campos como el tipo y la descripción. Posteriormente se suele comunicar por el grupo y una vez todos somos conscientes del nuevo cambio, evaluamos el impacto que puede tener el mismo, ya que puede que el nuevo cambio afecte alguna implementación que se esté llevando a cabo en el momento.

Si el cambio es una nueva funcionalidad, adicionalmente se creará otra issue y se registrará en Google drive, esta issue será para que alguien implemente pruebas sobre la nueva funcionalidad que se va a desarrollar una vez esta está lista.

Tras ver el impacto del cambio se determina cual es la urgencia con la que se debe aplicar el cambio, se asigna al cambio un responsable de desarrollarlo y un supervisor para que ayude al responsable si le surge alguna duda en el proceso de desarrollo.

Cuando el responsable de desarrollar el cambio creará una rama a partir de la rama develop del tipo del que sea el cambio, puede ser feat, fix o test. Tras esto, se puede empezar a trabajar en el cambio y cuando el responsable crea que ya lo tiene completamente implementado realizará los commits necesarios siguiendo la política de conventional commit, para posteriormente subir los cambios al repositorio remoto.

Una vez que los cambios están en el repositorio remoto, se creará una pull request para unir estos cambios a develop, en la pull resquest se ejecutarán automáticamente varias comprobaciones, se ejecutarán los test y se comprobará que todos se ejecutan correctamente por lo que la aplicación se comporta como se espera, además se ejecutarán análisis sobre la cobertura de las pruebas, se ejecutará una comprobación sobre la compatibilidad de las dependencias y varios análisis estáticos sobre la calidad del código como los de codacy, o Qodana. Una pull request no podrá ser aceptada si los test no se ejecutan correctamente. Respecto a la calidad del código no se ha propuesto ninguna restricción para aceptar una pull request, pero en la mayoría de los casos si se añaden más de 20 issues a codacy en una pull request, solemos solicitar que se arreglen esas nuevas issues.

Una vez se han ejecutado todas las comprobaciones automáticas y el revisor determina que se han pasado, el revisor procede a analizar el código para dar su visto bueno. Si da el visto bueno, aprobará el cambio y lo integrará con la rama develop.

Una vez el código ya está en la rama develop, se lanza un workflow que construirá la aplicación y ejecutará los test, si por algún casual no se ejecutan correctamente, es porque el cambio al ser integrado ha sido incompatible con algo, por lo tanto, se crea una nueva issue para corregir el fallo que se halla producido y devolver la aplicación a su correcto funcionamiento.

Si los test se ejecutan correctamente y el cambio no se trataba de una nueva funcionalidad, el proceso de desarrollo del cambio ha terminado. En el caso en el que los test se ejecuten correctamente y de que el cambio se trate de una nueva funcionalidad, se continuará con el proceso, por lo tanto, se asignará un responsable y un supervisor a la issue que se creo anteriormente para hacer pruebas a la nueva funcionalidad. Normalmente se intentará que el responsable de realizar las pruebas no sea la misma persona que ha desarrollado la funcionalidad ya que por experiencia sabemos que detectamos más fallos cuando la funcionalidad que estamos probando no la hemos desarrollado nosotros mismos.

Una vez que ya hay un responsable para realizar las pruebas, comienza el proceso de realización de pruebas, las pruebas se realizan en la mima rama que se implemento la funcionalidad y se suben con un conventional commit que en este caso tendrá el tipo test.

Una vez que están terminadas las pruebas y se han hecho los commits, se suben al repositorio remoto y allí se vuelven a hacer las mismas comprobaciones que se explicaron anteriormente. Y si se pasan y el revisor lo cree oportuno, se integra el código en develop.

De nuevo, se vuelve a esperar a que las comprobaciones sobre la rama develop se ejecuten correctamente y si es el caso, el proceso de desarrollo de un cambio ha acabado.

Cuando se crea conveniente por todos los integrantes de ambos equipos o cuando se acerque un milestone se lanzará una reléase y los cambios pasarán a estar en producción. El proceso para lanzar los cambios es el siguiente:

Se crea una rama de reléase y en ella se comprueba de manera informal que todo funciona correctamente y además se lanzan las pruebas. Si todo funciona correctamente, se crea la Tag del lanzamiento que en nuestro caso sigue las siguientes reglas:

Para cada hito del proyecto se hará un lanzamiento que contendrá una versión, siguiendo el formato X.Y.Z. Solo tendrán versión los lanzamientos.

* La X identificará al lanzamiento, por ejemplo 1 significa que es el primer lanzamiento.
* La Y identificará si tras hacer el lanzamiento se ha añadido alguna pequeña funcionalidad.
* La Z se aumentará si se hace alguna corrección sobre lo ya lanzado en la versión.

Y tras crear la tag, se sube al repositorio remoto y en el se hace una pull request hacia master, esta pull request deberá ser aceptada por dos personas y en ella también se harán las comprobaciones anteriormente mencionadas. Una vez se pasan todas las comprobaciones, se integran los cambios. Tras que los cambios estén integrados en la rama principal, el workflow que comprueba los test se volverá a ejecutar y nos dirá si todo sigue funcionando correctamente, además se ejecutará un workflow adicional que generará un changelog con respecto al anterior lanzamiento.

Posteriormente se mostrará un ejemplo para que el proceso se pueda entender más adecuadamente.

### Entorno de desarrollo

El entorno de desarrollo que ha decidido usar el equipo decide-part-chiquito2 ha sido **Visual Studio Code** dado que todos estamos familiarizados con el mismo tras usarlo durante toda la carrera. Sin embargo, si hablamos de la manera en la que hemos utilizado Ubuntu, difiere un poco. Casi todos los miembros del grupo han instalado una máquina virtual de Ubuntus en VitualBox, a diferencia de Maria Vico y Sergio Santiago que tienes equipos con sistema Linux. Con respecto a la versión de **Python** usada, se ha instalado la recomendada a principio de curso **(Python 3.10)** dentro del entorno virtual que más adelante se explicará cómo instalar.

En cuanto a las dependencias del proyecto, se encuentran registradas dentro del archivo **requirements.txt** que se encuentra en la carpeta raíz del proyecto. Para proteger las claves, hemos utilizado la librería **python-decouple** que garantiza que no se expongan los datos privados. Además, para poder hacer el despliegue mediante **Docker**, hemos utilizado la librería **whitenoise**, necesaria para la gestión de los archivos estáticos del proyecto dado que, usando únicamente Django, hemos tenido problemas para que Docker lo encontrara. Este es el contenido del archivo **requirements.txt**:

* Django==4.1
* pycryptodome==3.15.0
* djangorestframework==3.14.0
* django-cors-headers==3.13.0
* requests==2.28.1
* django-filter==22.1
* psycopg2==2.9.4
* coverage==6.5.0
* jsonnet==0.18.0
* django-nose==1.4.6
* django-rest-swagger==2.2.0
* selenium==4.7.2
* django-unfold==0.16.0
* locust==2.17.0
* webdriver-manager==4.0.1
* dj-database-url==2.1.0
* pynose==1.4.8
* whitenoise==6.5.0
* gunicorn==21.2.0
* django-livereload-server==0.5
* django-admin-autocomplete-filter==0.7.1
* social-auth-app-django==5.4.0
* django-user-agents==0.4.0
* django-extensions==3.2.3
* django-auditlog==2.3.0
* cryptography==41.0.7
* python-decouple==3.8

Para la instalación del sistema, debe seguir los siguientes pasos:
1. Descargar e instalar un entorno de desarrollo **(Visual Studio Code)** y el sistema de control de versiones **Git**.
2. Clonar el repositorio de decide-part-chiquito.
3. Copiar el archivo **local_settings.example.py** que se encuentra en **./decide** y renombrar a **local_settings.py** para configurar el proyecto para que sea posible lanzarlo en local.
4. Crear un archivo **.env** en tres ubicaciones diferentes donde se encuentran las claves que no pueden ser expuestas en el archivo **settings.py**:
  - ./decide
  - ./docker
  - ./vagrant/files
5. Abrir la terminal y ejecutar el comando **./init.sh** en la carpeta raíz del repositorio clonado para realizar el proceso de construcción del sistema mediante un script que realiza las siguientes acciones:
  - Crea y activa un entorno virtual venv.
  - Crea una base de datos postgres.
  - Instala las dependencias del proyecto.
  - Realiza las migraciones necesarias.
  - Comprueba si pasa los test definidos y hace un análisis de cobertura del código.
  -  Popula la base de datos.
  -  Levanta la aplicación.

Si necesita acceso como administrador, puede usar como credenciales de administrador el usuario admin y contraseña admin para entrar al panel del administrador o puede ejecutar el comando **./manage.py createsuperuser** dentro de la carpeta **./decide** para crear un superusuario e iniciar sesión con él en la aplicación.

Tras realizar todos los pasos, ya podrá levantar el proyecto y acceder a la url **localhost:8000** sin ningún problema.

### Ejercicio de propuesta de cambio

Como ejemplo de propuesta de cambio proponemos hacer un tipo nuevo de recuento, por ejemplo Webster. Para implementar esta funcionalidad, los módulos modificados serían: voting, para permitir elegir el tipo de recuento que quieres usar en la votación y añadir el recuento de webster, postproc para realizar la lógica del recuento de webster y visualizer para poder mostrar los resultados con escaños adaptados a este nuevo tipo de recuento.

Para llevar a cabo este incremento, un miembro del grupo debería crear una nueva issue en GitHub en la cuál simplemente añade un título que describa en pocas palabras qué se debe implementar. Tras ello, añadirá en Drive, en el listado de incidencias, el ID de dicha incidencia, una breve descripción y el tipo de incidencia, luego, a través de la plataforma Whatsapp, en la que tenemos un grupo en común con todos los miembros de decide-part-chiquito, enviará un mensaje explicando la nueva incidencia encontrada y a qué módulos puede afectar dicha implementación. Además, al ser el cambio una nueva funcionalidad, debería añadir la issue en GitHub para que otro miembro realice test a la mejora que se implemente.

Los miembros debaten la urgencia de la funcionalidad y acuerdan una persona encargada de solucionar dicha incidencia y un supervisor para que compruebe el correcto funcionamiento de la misma. Estos miembros deben rellenar y actualizar los campos tanto de la incidencia en el Drive como de la issue en GitHub, añadiendo las etiquetas correspondientes.

Una vez hecho esto, el encargado de la issue creará una rama llamada feat/webster a través de develop, para ello, en la consola de comandos hará:

- git checkout develop
- git pull
- git checkout -b feat/webster

En esta rama el usuario hará todos los cambios necesarios para que funcione el nuevo recuento en los módulos acordados. Para poder realizar estos cambios, recomendamos el uso de Visual Studio Code entre todos los miembros, pero no limitamos el uso de cualquier entorno de desarrollo. Una vez hecho esto, a través de la consola hará:

- git add .
- git commit -m “feat webster count done

Recuento webster finalizado completamente”
- git push origin feat/webster

Tras esto, la rama se actualiza en remoto y el encargado de la incidencia realizará una pull request desde esa rama hasta develop, en la descripción de la pull request añadirá una descripción detallada de los cambios realizados, incluyendo fotos si es necesario tanto de la funcionalidad como de los tests revisados que se ejecuten correctamente. Además, asignará la issue inicialmente creada a la pull request.

Por último, el supervisor establecido al inicio del proceso, comprueba que todos los workflows automáticos lanzados al hacer la pull request funcionan adecuadamente, excepto el codacy, el cuál puede tener algún error siempre que no sea crítico, y accede a la rama nueva y comprueba que todo funciona correctamente, para ello, en la consola realiza los pasos siguientes:

- git switch feat/webster
- git pull
- pip install -r requirements.txt
- cd decide
- ./manage.py makemigrations
- ./manage.py migrate
- ./manage.py test

Si todos los tests funcionan correctamente, el supervisor realiza:

- ./manage.py runserver

De esta manera lanza el proyecto en local y comprueba que el nuevo recuento implementado funciona de manera adecuada y por tanto puede ser mergeado a la rama develop sin ningún problema.

Tras estas comprobaciones, el supervisor confirma a través del grupo de Whatsapp que todo funciona correctamente, por lo tanto, un revisor acepta la pull request y adjunta alguna prueba del correcto funcionamiento si lo cree necesario y acepta el merge a la rama develop.

Si seguimos con el flujo normal de una propuesta de cambio, se debe asignar los tests de la nueva funcionalidad a un miembro, preferiblemente que no haya formado parte del proceso, y dicho miembro se encargará de probar, diseñando nuevos tests, que la funcionalidad realizada actúa como esperábamos. Estos test se deben realizar preferiblemente en la misma rama en la cuál se hizo la funcionalidad.

### Incidencias
En cuanto a las incidencias debido a falta de tiempo y a la gran complejidad que conllevaba no se han solucionar. 
En Primer lugar, se originó una incidencias en cuanto a la funcionalidad de creación de preguntas múltiples se refiere. La creación de esta funcionalidad provocó multitud de conflictos de código debido a que los archivos de código que se manipularon, habían sido manipulados previamente por otros colaboradores para desarrollar otras funcionalidades. Asimismo, el otro problema existente era que la adaptación de la funcionalidad de preguntas múltiples a la funcionalidad existente en develop ocasionó a su vez que la lógica con la que los test se habían desarrollado tuvieran que ser cambiadas. 
En segundo lugar, otra incidencia para la cual encontramos multitud de conflictos fue la fix de la internacionalización. Esta segunda versión de la internacionalización se encontró con multitud de conflictos de test una vez había sido desarrollada, los cuales al igual que con la funcionalidad de múltiples preguntas se decidió que no se resolverían debido a la gran cantidad de conflictos existentes.
En definitiva previamente a los errores la aplicación se encontraba con un porcentaje de coverage de test del 91%, sin embargo ambas incidencias que hemos comentado provocaban un cambio en la lógica de multitud de test. Sin embargo tras consultarlo con los profesores, se nos sugirió que subiéramos la funcionalidad a pesar de que los test no fuesen arreglados por falta de tiempo.

### Conclusiones y trabajo futuro

Como conclusiones, podemos afirmar que durante la realización de este proyecto hemos conseguido entender la enorme importancia que tiene una buena gestión del código fuente para mantener un desarrollo agil y con buenas prácticas. También, como se puede ver en nuestra cobertura de código, la realización de pruebas ha sido un factor muy importante, ya que nos ha ahorrado mucho tiempo a la hora de detectar errores. Sin embargo, lo que consideramos más importante ha sido la integración continua y el uso de workflows mediante Github Actions, puesto que nos han ahorrado muchos conflictos y muchos errores a la hora de mergear dos ramas. Un punto que creemos que le deberíamos haber dado más importancia es a la gestión de comunicación, ya que se ha usado mucho WhatsApp como herramienta de comunicación y a veces se enviaban mensajes que no servían de mucha utilidad y esto hacía que se pudiera perder algún mensaje importante.

Como mejoras que se podrían implementar en un futuro, se podrían remodelar y hacer más visuales las interfaces de usuario, además de implementar, fuera de la pantalla de administrador de django, una nueva interfaz de administrador más familiar para que cualquier persona pudiera crear votaciones. Respecto a nuevas funcionalidades se podrían añadir nuevos tipos de preguntas como preguntas con imágenes, videos o audios, o también implementar que se pueda enviar un enlace como invitación a una votación para que, si el usuario acepta, se cree automáticamente un nuevo censo. Además, la creación de ticket podría mejorar añadiendo una variable para que se guarde el usuario si está logueado en el caso de incidencias más específicas. Por otro lado, se podría añadir paginación a los diferentes listados implementados. 