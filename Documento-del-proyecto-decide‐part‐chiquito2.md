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
Se sintetizará de un vistazo lo hecho en el trabajo y los datos fundamentales. Se usarán palabras para resumir el proyecto presentado. Contendrá, al menos la siguiente información: 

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