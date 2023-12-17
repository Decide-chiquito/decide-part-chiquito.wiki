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
| [Baquero Villena, Carlos](https://github.com/carloosbaquero)  | [10] |
| [Campano Galán, Alejandro](https://github.com/Alejandrocg024)   | [10] |
| [Campos Garrido, Juan Jesús](https://github.com/jucamgar2) | [10] |
| [Carretero Díaz, Antonio](https://github.com/antcardia) | [10] |
| [Cortabarra Romero, David](https://github.com/davcorrom) | [10] |
| [Mera Gómez, Pablo](https://github.com/PabloMera6) | [10] |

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
[Baquero Villena, Carlos](https://github.com/carloosbaquero) | HH | XX | YY | ZZ | II | Descripción breve
[Campano Galán, Alejandro](https://github.com/Alejandrocg024) | 71 | 28 | 1160 | 11 | 14 | En mi caso, he realizado 3 incrementos funcionales: En primer lugar, he realizado la importación de censo por csv para los administradores. En segundo lugar, he realizado la definición/administración/interfaz de una votación con una pregunta que exclusiva Sí/No. En tercer lugar, he implementado la funcionalidad de poder ver en directo como van las distintas votaciones que estén abiertas con distintas gráficas que nos muestran información. Después, he realizado 8 tests relacionados con la edición de usuarios, 2 tests relacionados con la exportación del censo y 1 test relacionado con las operaciones de administrador en una votación. También, he realizado todo el despliegue en vagrant y colaborado en docker y, para finalizar, he estado relacionado con la corrección de ciertos bugs.
[Campos Garrido, Juan Jesús](https://github.com/jucamgar2)| 75 | 22 | 550+ | 9 | 11 | Principalmente me he encargado de implementar el recuento votos según el método d'hondt, de la implementación de gráficas para las votaciones cuyos recuentos implequen escaños y un algoritmo para que apartir de una votación con censo y otra sin censo, se copie el censo de la que tiene censo a la que no tiene, en último lugar he investigado y he conseguido crear un certificado digital ficticio pero funcional para las pruebas del inicio de sesión por certificado digital
[Carretero Díaz, Antonio](https://github.com/antcardia) | 66 | 21 | 368 | 15 | 7 | Me he encargado de implementar el inicio de sesión con Google a partir de la API de Google y, posteriormente, he implementado un nuevo método de recuento de votos que no estaba incluido en las recomendaciones (método webster) donde se tienen que introducir los escaños a repartir y, finalmente, te devuelve el número de diputados o asientos que tienen asignados cada opción o partido votado. Además, para realizar las pruebas de envío de correo al añadir un usuario al censo, he intentado implementar un servidor de correo que recibiera los mensajes para poder hacer las pruebas, pero dado que no he sido capaz de hacerlo, he optado por introducir una bandeja de salida que recoja los correos que se envían.
[Cortabarra Romero, David](https://github.com/davcorrom) | HH | XX | YY | ZZ | II | Descripción breve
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
> (800 palabras aproximadamente)
> Se sintetizará de un vistazo lo hecho en el trabajo y los datos fundamentales. Se usarán palabras para resumir el proyecto presentado. Contendrá, al menos la siguiente información: 

### Descripción del sistema 
> (1.500 palabras aproximadamente)
> Se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto. 

### Visión global del proceso de desarrollo 
> (1.500 palabras aproximadamente)
> Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente. 

### Entorno de desarrollo 
> (800 palabras aproximadamente)
> Debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí. 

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
> Se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto. 

### Conclusiones y trabajo futuro
> Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega