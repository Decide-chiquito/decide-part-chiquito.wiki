> El documento del proyecto debe ser un documento que sintetice los aspectos del proyecto elegido para su desarrollo con respecto a los temas vistos en clases. 

> Debe tener claramente identificados los nombres y apellidos de cada componente, grupo al que pertenecen (1, 2, o 3 mañana o tarde), curso académico, nombre del proyecto (seguir la política de nombres). Use este [[modelo de portada]] para el documento del proyecto y alójelo en su repositorio o en una página del [wiki](https://1984.lsi.us.es/wiki-egc/) de la asignatura.  

> Debe ser un documento elaborado en formato [wiki]. 

> Debe ser un documento presentado de manera profesional guardando la forma en los estilos y contenidos y con el máximo nivel de rigor académico y profesional.

> Este curso se recomienda que el documento se aloje o bien en el [wiki de la asignatura](https://1984.lsi.us.es/wiki-egc/) o bien en el repositorio del proyecto usando para ello el lenguaje de [markdown](https://guides.github.com/features/mastering-markdown/) que ofrece github. 

> Tenga en cuenta los siguientes comentarios generales: 

> * Siempre diferencie claramente las secciones y subsecciones y para ello use etiquetas de encabezado como las que se disponen en los lenguajes tipo _markdown_

# decide-part-chiquito1
* Grupo 2
* Curso escolar: 2023/2024
* Asignatura: Evolución y gestión de la configuración
## Miembros del equipo

| Miembro | Implicación |
| ------------- | ------------- |
| [Baquero Villena, Carlos](https://github.com/carloosbaquero)  | 10 |
| [Campano Galán, Alejandro](https://github.com/Alejandrocg024)   | 10 |
| [Campos Garrido, Juan Jesús](https://github.com/jucamgar2) | 10 |
| [Carretero Díaz, Antonio](https://github.com/antcardia) | 10 |
| [Cortabarra Romero, David](https://github.com/davcorrom) | 10 |
| [Mera Gómez, Pablo](https://github.com/PabloMera6) | 10 |

## Enlaces de interés:
* [repositorio de código](https://github.com/Decide-chiquito/decide-part-chiquito.git) 
* [sistema desplegado](https://decide-part-chiquito.onrender.com/) 
* [documentación generada con los distintos procesos](https://github.com/Decide-chiquito/decide-part-chiquito/tree/master/doc)


# Apartados del documento 

> El documento del proyecto tendrá (al menos) que sintetizar los siguientes apartados:

### Indicadores del proyecto
> (_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)

> Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
> ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
> [Apellidos, nombre](https://github.com/nombredeusuariodegithub) | HH | XX | YY | ZZ | II | Descripción breve 
> [Apellidos, nombre](https://github.com/nombredeusuariodegithub) | HH | XX | YY | ZZ | II | Descripción breve 
> [Apellidos, nombre](https://github.com/nombredeusuariodegithub) | HH | XX | YY | ZZ | II | Descripción breve 
> **TOTAL** | tHH  | tXX | tYY | tZZ | tII | Descripción breve 

> La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
>   * Horas: número de horas empleadas en el proyecto
>   * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
>   * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
>   * Test: solo contar los test realizados por el equipo nuevos
>   * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
>   * Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

Miembro del equipo | Horas | Commits | LoC | Test | Issues | Incremento
 -- | -- | -- | -- | -- | -- | -- 
[Baquero Villena, Carlos](https://github.com/carloosbaquero) | 62 | 15 | 830 | 6 | 10 | Primeramente, me he encargado de realizar la función de exportar los censos de una o varias votaciones mediante un csv. También, he implementado una función que hace que se envíen correos a los usuarios que son añadidos a un censo. Además, arreglé las funciones tanto de exportar como de importar censo mediante csv cuando se añadieron nuevos atributos al censo. Respecto a los tests, he realizado 4 tests, tanto con unitarios como de vista, relacionados con la funcionalidad de ver estadísticas en vivo. También realicé un test para comprobar que funcionaba bien la importación de censo con csv, y otro para testear que se envíen correctamente los emails a un usuario cuando una votación, en la cual están en el censo, empiece. Además de arreglar un test sobre la actualización de votaciones que no funcionaba correctamente.
[Campano Galán, Alejandro](https://github.com/Alejandrocg024) | 71 | 28 | 1160 | 11 | 14 | En mi caso, he realizado 3 incrementos funcionales: En primer lugar, he realizado la importación de censo por csv para los administradores. En segundo lugar, he realizado la definición/administración/interfaz de una votación con una pregunta que exclusiva Sí/No. En tercer lugar, he implementado la funcionalidad de poder ver en directo como van las distintas votaciones que estén abiertas con distintas gráficas que nos muestran información. Después, he realizado 8 tests relacionados con la edición de usuarios, 2 tests relacionados con la exportación del censo y 1 test relacionado con las operaciones de administrador en una votación. También, he realizado todo el despliegue en vagrant y colaborado en docker y, para finalizar, he estado relacionado con la corrección de ciertos bugs.
[Campos Garrido, Juan Jesús](https://github.com/jucamgar2)| 75 | 22 | 550+ | 9 | 11 | Principalmente me he encargado de implementar el recuento votos según el método d'hondt, de la implementación de gráficas para las votaciones cuyos recuentos implequen escaños y un algoritmo para que apartir de una votación con censo y otra sin censo, se copie el censo de la que tiene censo a la que no tiene, en último lugar he investigado y he conseguido crear un certificado digital ficticio pero funcional para las pruebas del inicio de sesión por certificado digital
[Carretero Díaz, Antonio](https://github.com/antcardia) | 66 | 21 | 368 | 15 | 7 | Me he encargado de implementar el inicio de sesión con Google a partir de la API de Google y, posteriormente, he implementado un nuevo método de recuento de votos que no estaba incluido en las recomendaciones (método webster) donde se tienen que introducir los escaños a repartir y, finalmente, te devuelve el número de diputados o asientos que tienen asignados cada opción o partido votado. Además, para realizar las pruebas de envío de correo al añadir un usuario al censo, he intentado implementar un servidor de correo que recibiera los mensajes para poder hacer las pruebas, pero dado que no he sido capaz de hacerlo, he optado por introducir una bandeja de salida que recoja los correos que se envían.
[Cortabarra Romero, David](https://github.com/davcorrom) | 72 | 20 | 2259 | 8 | 11 | En mi caso, me he encargado fundamentalmente de la funcionalidad de hacer responsive toda la aplicación de Decide. Se han creado bastantes funcionalidades que han necesitado de nuevas pantallas para que los usuarios pudieran trabajar cómodamente en la aplicación. He tenido que entender todas estas funcionalidades y, de esta forma, el sistema final va a poder contar con una adaptación a cualquier tipo de pantalla con el nuevo diseño responsive de la interfaz. Por otro lado, también me he encargado de la funcionalidad de edición de perfil de usuario para usuarios registrados y autenticados en la aplicación. Por último, me he encargado de probar diferentes funcionalidades. La primera de ellas ha sido la reutilización de censo entre diferentes votaciones, probando todos los casos posibles que se podrían dar, y también la funcionalidad de inicio de sesión mediante certificado digital desde la interfaz responsive en dispositivos móviles, también probando todos los casos posibles.
[Mera Gómez, Pablo](https://github.com/PabloMera6) | 70 | 26 | 760+ | 9 | 12 | Me he encargado principalmente del módulo de usuarios, ya que al inicio del proyecto solo el administrador podía añadir nuevos usuarios al sistema, por lo que añadí un nuevo módulo en el cuál los usuarios pudieran registrarse de manera autónoma y pudieran logearse en el sistema sin usar el login que venía por defecto en la pestaña de booth. Para mejorar este inicio de sesión también adapté el sistema para que permitiera el inicio a través de un certificado digital, ya que es una característica interesante para un sistema que busca tanto la seguridad como es el de las votaciones. También implementé el envío de correos a los usuarios que forman parte del censo de una votación cuando dicha votación comienza y cuando se hace el recuento, para que los usuarios sepan cuándo pueden ejercer el voto y cuándo pueden visualizar los resultados de esa votación. Por último he realizado tests sobre el registro y el login de usuarios, que he tenido que cambiar varias veces debido a los cambios en el módulo y a la traducción y también pruebas para las votaciones si/no
TOTAL | tHH | tXX | tYY | tZZ | tII | Descripción breve

Evidencias de lo comentado en la tabla:

[Se pueden ver las LoC y los commits en el siguiente enlace filtrando por fecha inicial superior al 22/10/2023 ya que el commit inicial se cuenta si no se hace filtrado por fecha](https://github.com/Decide-chiquito/decide-part-chiquito/graphs/contributors)

[Las issues de cada integrante se pueden ver en el apartado de issues](https://github.com/Decide-chiquito/decide-part-chiquito/issues)

### Integración con otros equipos
> Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración:
> * [Nombre-del-equipo](https://github.com/nombredeusuariodegithub): breve descripción de la integración
> * [Nombre-del-equipo](https://github.com/nombredeusuariodegithub): breve descripción de la integración
> * [Nombre-del-equipo](https://github.com/nombredeusuariodegithub): breve descripción de la integración

Los equipos decide-part-chiquito-1 y decide-part-chiquito-2 se han integrado y han trabajado juntos para varías tareas como por ejemplo:

- Despliegue, el grupo decide-part-chiquito-1 ha preparado docker y vagrant y el grupo decide-part-chiquito-2 ha preparado el despliegue en Render. Además a lo largo del desarrollo han surgido problemas como la perdida de los estilos del proyecto en docker, para arreglar problemas de este estilo ambos equipos han colaborado.

- Traducción, el grupo decide-part-chiquito-2 se ha encargado de traducir toda la interfaz y hacer que puede ser traducible de ingles a español y de español a ingles

- Automatización de la integración, ambos grupos han trabajado para crear workflows con distintas comprobaciones para que se ejecuten en las pull request

- Interfaces responsive, el grupo decide-part-chiquito-1 se ha encargado de hacer que todas las interfaces se vena bien en dispositivos móviles incluyendo también las interfaces del grupo decide-part-chiquito-2

- Ambos grupos tambien han colaborado en la revisión del codigo, ya que cuando se ha subido alguna pull request en algunos casos los integrantes de un equipo han revisado el código que han subido los integrantes del otro equipo.

## Resumen ejecutivo 
Nos encontramos ante decide-part-chiquito, el proyecto resultado de la colaboración de los grupos decide-part-chiquito1 y decide-part-chiquito2. Teniendo como base la aplicación de voto electrónico Decide, ambos equipos han buscado mejorar las prestaciones y funcionalidades de dicho sistema con nuevas e interesantes propuestas que hacen que la experiencia de los usuarios se vea mejorada notablemente. Hay que remarcar que el desarrollo se encuentra claramente marcado por los procesos y actividades aprendidos en la asignatura de Evaluación y Gestión de la Configuración del grado en Ingeniería Informática - Ingeniería del Software, la cual ha sido el marco fundamental para el desarrollo del proyecto. En este caso, nos vamos a centrar en las aportaciones ha desarrollado el grupo decide-part-chiquito1, así como se van a comentar los procesos que han tenido que seguir para poder realizar todas las implementaciones.

La aplicación Decide ha sido la base de nuestro proyecto. Se trata de un sistema ya implementado por otro grupo de desarrolladores que nos hemos encargado de entender para, posteriormente, poder realizar todos los cambios que el grupo ha visto necesario. Decide cuenta con múltiples subsistemas independientes que funcionan entre sí con el objetivo de hacer funcionar el sistema de voto electrónico. Todos estos subsistemas son parte de un todo, y los cambios en uno de ellos, puede implicar la necesidad de hacer modificaciones en otros, con el objetivo de mantener la máxima coherencia en el producto final. De esta forma, la aplicación cuenta con módulos tales como autenticación, cabina de votación, base, censo, recuento, post-procesado, almacenamiento de votos, votaciones y visualizador, con la incorporación de un nuevo módulo de usuarios, con el objetivo de hacer que el sistema sea completamente usable para todos los usuarios, habilitándose muchas nuevas funcionalidades, y no solo centrándonos en la vista y tareas que puede ejecutar un administrador.

Atendiendo a todo esto, decide-part-chiquito1 ha realizado múltiples incrementos funcionales, abarcando muchos de estos módulos. Estas nuevas funcionalidades son las que se mencionan a continuación: se ha ampliado la funcionalidad del módulo de autenticación y se ha creado el módulo de usuarios para reforzar el sistema de gestión de usuarios, de forma que se ha incluido el registro e inicio de sesión de usuarios, la autenticación por Google, la autenticación por certificado digital, así como la edición de perfiles de usuarios, todo esto para facilitar el uso de la aplicación a usuarios no administradores; también se han creado funcionalidades para el censo que permiten su reutilización en distintas votaciones, su importación y exportación en formato CSV, lo que facilita el uso de censos y acaba con la necesidad de inicializar desde el comienzo cada uno cada vez que se quiera realizar una votación; por otro lado, existen funciones para enviar correos de aviso para los usuarios; nuevos recuentos para las votaciones siguiendo leyes como D'Hont y Webster; soporte para un nuevo tipo de votación, en este caso, las votaciones SÍ/NO; gráficas y estadísticas en vivo para mejorar la visualización de los resultados de las votaciones durante y al final de su desarrollo; y, por último, interfaz responsive con el objetivo de que la aplicación sea completamente usable por cualquier usuario desde dispositivos móviles. Todas estas funcionalidades, acompañadas de sus correspondientes tests que verifican su correcto funcionamiento y manteniendo altos porcentajes de cobertura.

Para poder realizar todos estos cambios, se han definido y seguido diferentes políticas y procesos los cuales han ayudado a que el trabajo se encuentre organizado y que cualquier mínima modificación esté monitorizada de principio a fin. Estamos hablando de múltiples políticas para procesos como la gestión de equipos, la gestión del código, la realización de commits, la integración de cambios o la gestión de incidencias, entre otros. Desde decide-part-chiquito1 se han seguido una serie de procesos bien definidos con los que se han facilitado las labores de gestión, implementación y seguimiento, y con los que se ha evitado el caos en el código, primando el orden y la claridad.

Por último, es importante mencionar el entorno de desarrollo empleado, mencionando que todos los desarrolladores han trabajado desde Visual Studio Code dentro de instalaciones de Ubuntu 22.03 LTS, o bien, wsl2 (Windows Subsystem for Linux). El código se encuentra en lenguaje Python fundamentalmente, y se ha hecho uso del framework Django, todos estos elementos de desarrollo, heredado como es evidente, del proyecto inicial de Decide.

Con este proyecto, se han reforzado firmemente los conocimientos de los desarrolladores, ya no solo el conocimiento puramente técnico y relacionado con la implementación, sino fundamentalmente en el ámbito de la gestión en proyectos de desarrollo software.

A continuación, con los siguientes apartados, vamos a tratar en mayor profundidad todos los puntos vistos brevemente en este resumen. Así, vamos a ver los siguientes apartados: descripción del sistema, visión global del proceso de desarrollo, entorno de desarrollo, ejercicio de propuesta de cambio, y conclusiones y trabajo futuro.

### Descripción del sistema 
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

A continuación, se detallará todos los cambios que hemos desarrollado los miembros de decide-part-chiquito1 al proyecto:
* **Registro de usuarios**: esta funcionalidad del módulo _usuarios_ permitirá a los usuarios que no estén registrados en el sistema, introducir sus datos para que estos queden registrados.

* **Inicio sesión y cerrar sesión**: hemos creado una funcionalidad de inicio de sesión a través del nombre de usuario para que los usuarios puedan iniciar sesión en cualquier momento y no solo desde la pantalla de votar. Y como pueden iniciar sesión en cualquier momento, también podrán cerrar su sesión.

* **Autenticación por google**: esta funcionalidad del módulo _autenticación y usuarios _les permitirá a los usuarios iniciar sesión o crear una cuenta a través de google. Si los usuarios no tienen cuenta, y deciden iniciar sesión con google, se les creará una cuenta y se tomarán sus datos de la cuenta de google con la que decidan iniciar sesión. En el caso de que ya estén registrados con su cuenta de google, simplemente iniciarán sesión.

* **Autenticación por certificado digital**:, esta funcionalidad del módulo de_ autenticación y usuarios _les permitirá a los usuarios iniciar sesión o registrarse a través de su certificado digital. Si los usuarios no tienen cuenta a partir de su certificado digital se les creará una cuenta tomando los datos del certificado. En el caso de que ya estén registrados con su certificado digital simplemente iniciarán sesión.

* **Editar usuario**: esta funcionalidad del módulo de _usuarios_ permitirá a los usuarios modificar datos como su nombre de usuario, su nombre o su correo electrónico. Esta funcionalidad es muy útil ya que si un usuario inicia sesión con su certificado digital, la aplicación no tendrá datos de su correo, pero en la aplicación hay funcionalidades muy interesantes que necesitan los correos de los usuarios o estos se perderían dichas funcionalidades. Entonces, es completamente necesario realizarlo a través de la edición de perfil para que este tipo de usuarios no podrían disfrutar de algunas funciones de Decide.

* **Reutilizar censo**: esta funcionalidad permitirá a los administradores aumentar el censo de una votación fácilmente ya que solo tendrán que seleccionar dos votaciones para que el censo de una votación se copie al de la otra, no solo se pasarán los votantes, sino que también las tags y el centro de adscripción. Las reglas para que esta funcionalidad funcione es que una votación debe tener censo y la otra no deberá tenerlo. Si se usan dos votaciones con el censo vacío o con el censo lleno, no se hará ningún cambio en ninguno de los censos sino que se avisará al administrador de que las dos votaciones seleccionadas no tenían censos válidos para la reutilización.

* **Importar censo a través de un csv**: esta funcionalidad permitirá a los administradores ampliar el censo de una votación de forma rápida ya que solo tendrá que tener la votación creada y un archivo csv con un formato concreto que se le indica y se añadirán todos los usuarios al censo de la votación especificada en el csv. Si se usan formatos distintos al especificado en la pantalla de importación del censo o se usan archivos que no sean csv, el censo no se importará y se le indicará.

* **Exportar censo**: a partir de esta funcionalidad del voting, se podrá exportar el censo de una o varias votaciones a un archivo csv, esto permitirá a los administradores poder hacer estudios con los datos de las votaciones que exporten. Además, si solo exportan el censo de una votación podrán editar solo el número de la votación para utilizar el archivo csv en la funcionalidad de importar censo.

* **Envío de correo al añadir al censo**: Se ha añadido una funcionalidad para que se les envíe un correo a los usuarios que tengan correo en sus datos. Con esto se consigue avisar al usuario de que ha sido añadidos al censo de una votación y que, en un futuro, podrá votar en dicha votación.

* **Envío de correo al comenzar y finalizar votación**: Se ha añadido una funcionalidad para que se les envíe un correo a los usuarios que tengan correo en sus datos. Con esto se consigue avisar al usuario de que una votación ha comenzado y que puede votar o, por el contrario, que ha terminado y puede revisar los resultados.

* **Recuento según la ley D’hondt**: se ha añadido un tipo de recuento a las votaciones, ahora se podrá elegir la forma en la que se quiere que se recuenten los resultados de la votación. El recuento D’hondt sigue la ley con su mismo nombre que es la que se utiliza en las elecciones en España y requiere que la votación tenga un número de escaños a repartir. En el caso de que el usuario no especifique el número de escaños a repartir se fijarán por defecto a 100 escaños.

* **Recuento según Webster**: otro método para el recuento de los votos, este sigue la ley de webster/sainte-laguë y también requiere que el administrador al crear la votación especifique el número de escaños a repartir, si no se establecen, se usarán 100 por defecto.

* **Gráficas para los escaños**: Como se han implementado dos modos de recuento de votos que conllevan el reparto de escaños, también se han añadido gráficas al módulo de visualización que representen de mejor forma el reparto de escaños. En concreto se han utilizado gráficas de rosquilla como las que se usan en España en las votaciones nacionales para representar el reparto de escaños.

* **Estadísticas en vivo**: esta funcionalidad permitirá a los administradores ver estadísticas de las votaciones que ya hayan empezado para ver como avanza la votación. Adicionalmente, se podrán observar gráficas con el número de personas que han votado frente a las que no, gráficas con los resultados provisionales y gráficas con la proporción de centros de adscripción.

* **Votación SI/NO**: se ha realizado toda la definición de un nuevo tipo de preguntas para nuevas votaciones que solo tengan las opciones SI/NO. Por ello, al realizar la pregunta de una votación, no se le permite al usuario elegir opciones, ya que vienen impuestas directamente las dos opciones. Además, se ha tenido que realizar toda la administración para estas votaciones, interfaz para la votación e interfaz para la visualización con una gráfica distinta.

* **Aplicación Responsive**: Se ha hecho que todas las interfaces de la aplicación sean responsive para que los usuarios puedan acceder desde cualquier tipo de dispositivo. Con esto, conseguimos que la aplicación funcione correctamente en todo tipo de dispositivos.

* **Tests**: Se han realizado todas las pruebas correspondientes a las funcionalidades que hemos realizado, con el objetivo de mantener la cobertura de pruebas de la aplicación en un 80-90% y que se prueben correctamente todos los incrementos realizados.

### Visión global del proceso de desarrollo 
La finalidad de este apartado es mostrar le proceso que se ha seguido que se ha seguido para implementar cambios en el proyecto. Enlazando el proceso con las herramientas y se podrán un ejemplo de un cambio para mostrar como abordaríamos el desarrollo de dicho cambio hasta llevarlo a producción. 
En primer lugar, antes de empezar a pensar en proponer y en hacer cambios, decidimos reunirnos para tomar dos decisiones importantes como serían la política de gestión de equipos y la política de gestión del código donde se definió como se usaría el repositorio de código (el mismo para ambos equipos), la estrategia de ramificación (gitflow) , la política de commits (conventional commits) y como se integrarían los cambios (las pull request a develop necesitan una aprobación y a master necesitan dos). 

Posteriormente, tras el primer milestone, los equipos que colaboraríamos decidimos hacer una reunión para repartirnos los subsistemas de la aplicación entre los dos grupos, para que cada grupo propusiese cambios en los subsistemas que le correspondiesen. En esta reunión también se definieron.
Una vez repartidos los subsistemas cada equipo propuso un conjunto de posibles cambios como podrían ser el inicio de sesión con certificado digital, la reutilización de censo, la traducción, hacer las interfaces responsive etc. Siempre teniendo en cuenta las dependencias que podrían tener unas tareas con otras. 

Tras proponer y repartir las tareas, aun no se podía empezar a desarrollar cambios ya que faltaban algunos aspectos importantes por definir y tratar, por lo que ambos grupos decidimos volver a reunirnos para tratar estos aspectos. En la reunión se acordaron la política de pruebas y automatización de las mismas, la política de integración continua que se utilizaría inicialmente en el proyecto, la política de despliegue y entrega y la política de gestión de las incidencias.

Tras todos esto sucesos, ya podíamos empezar a poner en práctica el proceso para implementar los cambios, por lo tanto, ahora pasaremos a comentarlo.
El proceso de desarrollo comienza cuando se identifica un cambio o una incidencia, tras la identificación hay que crear una issue en Git Hub y hay que añadirla al listado de incidencias que tenemos en Google drive, quien la identifica además tiene que rellenar campos como el tipo y la descripción. Posteriormente se suele comunicar por el grupo y una vez todos somos conscientes del nuevo cambio, evaluamos el impacto que puede tener el mismo, ya que puede que el nuevo cambio afecte alguna implementación que se esté llevando a cabo en el momento.

Si el cambio es una nueva funcionalidad, adicionalmente se creará otra issue y se registrará en Google drive, esta issue será para que alguien implemente pruebas sobre la nueva funcionalidad que se va a desarrollar una vez esta está lista.

Tras ver el impacto del cambio se determina cual es la urgencia con la que se debe aplicar el cambio, se asigna al cambio un responsable de desarrollarlo y un supervisor para que ayude al responsable si le surge alguna duda en el proceso de desarrollo.

Cuando el responsable de desarrollar el cambio creará una rama a partir de la rama develop del tipo del que sea el cambio, puede ser feat, fix o test. Tras esto, se puede empezar a trabajar en el cambio y cuando el responsable crea que ya lo tiene completamente implementado realizará los commits necesarios siguiendo la política de conventional commit, para posteriormente subir los cambios al repositorio remoto.

Una vez que los cambios están en el repositorio remoto, se creará una pull request para unir estos cambios a develop, en la pull resquest se ejecutarán automáticamente varias comprobaciones, se ejecutarán los test y se comprobará que todos se ejecutan correctamente por lo que la aplicación se comporta como se espera, además se ejecutarán análisis sobre la cobertura de las pruebas, se ejecutará una comprobación sobre la compatibilidad de las dependencias y varios análisis estáticos sobre la calidad del código como los de codacy, o Qodana. Una pull request no podrá ser aceptada si los test no se ejecutan correctamente. Respecto a la calidad del código no se ha propuesto ninguna restricción para aceptar una pull request, pero en la mayoría de los casos si se añaden más de 20 issues a codacy en una pull request, solemos solicitar que se arreglen esas nuevas issues.

Una vez se han ejecutado todas las comprobaciones automáticas y el revisor determina que se han pasado, el revisor procede a analizar el código para dar su visto bueno. Si da el visto bueno, aprobará el cambio y lo integrará con la rama develop.

Una vez el código ya está en la rama develop, se lanza un workflow que construirá la aplicación y ejecutará los test, si por algún casual no se ejecutan correctamente, es porque el cambio al ser integrado ha sido incompatible con algo, por lo tanto, se crea una nueva issue para corregir el fallo que se halla producido y devolver la aplicación a su correcto funcionamiento.

Si los test se ejecutan correctamente y el cambio no se trataba de una nueva funcionalidad, el proceso de desarrollo del cambio ha terminado.
En el caso en el que los test se ejecuten correctamente y de que el cambio se trate de una nueva funcionalidad, se continuará con el proceso, por lo tanto, se asignará un responsable y un supervisor a la issue que se creo anteriormente para hacer pruebas a la nueva funcionalidad. Normalmente se intentará que el responsable de realizar las pruebas no sea la misma persona que ha desarrollado la funcionalidad ya que por experiencia sabemos que detectamos más fallos cuando la funcionalidad que estamos probando no la hemos desarrollado nosotros mismos.

Una vez que ya hay un responsable para realizar las pruebas, comienza el proceso de realización de pruebas, las pruebas se realizan en la mima rama que se implemento la funcionalidad y se suben con un conventional commit que en este caso tendrá el tipo test.

Una vez que están terminadas las pruebas y se han hecho los commits, se suben al repositorio remoto y allí se vuelven a hacer las mismas comprobaciones que se explicaron anteriormente. Y si se pasan y el revisor lo cree oportuno, se integra el código en develop.

De nuevo, se vuelve a esperar a que las comprobaciones sobre la rama develop se ejecuten correctamente y si es el caso, el proceso de desarrollo de un cambio ha acabado.

Cuando se crea conveniente por todos los integrantes de ambos equipos o cuando se acerque un milestone se lanzará una reléase y los cambios pasarán a estar en producción. El proceso para lanzar los cambios es el siguiente:

Se crea una rama de reléase y en ella se comprueba de manera informal que todo funciona correctamente y además se lanzan las pruebas. Si todo funciona correctamente, se crea la Tag del lanzamiento que en nuestro caso sigue las siguientes reglas:

Para cada hito del proyecto se hará un lanzamiento que contendrá una versión, siguiendo el formato X.Y.Z.
Solo tendrán versión los lanzamientos.

•	La X identificará al lanzamiento, por ejemplo 1 significa que es el primer lanzamiento.
•	La Y identificará si tras hacer el lanzamiento se ha añadido alguna pequeña funcionalidad.
•	La Z se aumentará si se hace alguna corrección sobre lo ya lanzado en la versión.

Y tras crear la tag, se sube al repositorio remoto y en el se hace una pull request hacia master, esta pull request deberá ser aceptada por dos personas y en ella también se harán las comprobaciones anteriormente mencionadas. Una vez se pasan todas las comprobaciones, se integran los cambios. Tras que los cambios estén integrados en la rama principal, el workflow que comprueba los test se volverá a ejecutar y nos dirá si todo sigue funcionando correctamente, además se ejecutará un workflow adicional que generará un changelog con respecto al anterior lanzamiento.

Posteriormente se mostrará un ejemplo para que el proceso se pueda entender más adecuadamente.



### Entorno de desarrollo 
El entorno de desarrollo que ha decidido usar el equipo decide-part-chiquito1 ha sido **Visual Studio Code** dado que todos estamos familiarizados con el mismo tras usarlo durante toda la carrera. Sin embargo, si hablamos de la manera en la que hemos utilizado Ubuntu, difiere un poco. Casi todos los miembros del grupo han instalado una partición con **Ubuntu 22.03 LTS**, pero el miembro Carlos Baquero Villena ha preferido utilizar **wsl2** (Windows Subsystem for Linux) dado que su ordenador no le permitía crear una partición con Ubuntu. Con respecto a la versión de **Python** usada, se ha instalado la recomendada a principio de curso **(Python 3.10)** dentro del entorno virtual que más adelante se explicará cómo instalar.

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
 

### Conclusiones y trabajo futuro
Como conclusiones, podemos afirmar que durante la realización de este proyecto hemos conseguido entender la enorme importancia que tiene una buena gestión del código fuente para mantener un desarrollo agil y con buenas prácticas. También, como se puede ver en nuestra cobertura de código, la realización de pruebas ha sido un factor muy importante, ya que nos ha ahorrado mucho tiempo a la hora de detectar errores. Sin embargo, lo que consideramos más importante ha sido la integración continua y el uso de workflows mediante Github Actions, puesto que nos han ahorrado muchos conflictos y muchos errores a la hora de mergear dos ramas. Un punto que creemos que le deberíamos haber dado más importancia es a la gestión de comunicación, ya que se ha usado mucho WhatsApp como herramienta de comunicación y a veces se enviaban mensajes que no servían de mucha utilidad y esto hacía que se pudiera perder algún mensaje importante.

Como mejoras que se podrían implementar en un futuro, se podrían remodelar y hacer más visuales las interfaces de usuario, además de implementar, fuera de la pantalla de administrador de django, una nueva interfaz de administrador más familiar para que cualquier persona pudiera crear votaciones. Respecto a nuevas funcionalidades se podrían añadir nuevos tipos de preguntas como preguntas con imágenes, videos o audios, o también implementar que se pueda enviar un enlace como invitación a una votación para que, si el usuario acepta, se cree automáticamente un nuevo censo 