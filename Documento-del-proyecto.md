# Indicadores del proyecto
| Miembros del equipo  | Horas |   Commits   |  LoC    | Tests    | Issues | Incremento |
| ------------- | ------------- | ------------- | ------------- |------------- |------------- |------------- |
|[Garrido Rodríguez, Carlos](https://github.com/cargarrod12)  |  65  | 11 | 1628 | 6 | 1 | Gestión de finanzas | 
| [Mario Pérez Coronel](https://github.com/marpercor8) | 62  | 26 | 2100 | 6 | 1 | Gestión de incidencias | 
| [Reyes Madrid, Francisco](https://github.com/pacoreyes01)  | 60  | 6 | 700 | 0 | 1 | Gestión de tiempo | 
| [Rodríguez Bejarano, Ramón](https://github.com/ramoonrb)  |  63 | 14 | 1831| 6 | 1 | Gestión de tiempo | 
| [Rodríguez García, Mario](https://github.com/marrodgar62)  | 61  | 11 | 815| 5 | 1 | Gestión de incidencias | 
| [Úbeda Ruiz, Álvaro](https://github.com/alvuberui)  | 66 | 17 | 1654 | 9 | 1 | Gestión de finanzas |

# Integración con otros equipos
Al tratarse de un proyecto innosoft, no nos integraremos con ningún otro grupo de proyecto, sin embargo, deberemos integrar nuestros incrementos con el código ya hecho del proyecto heredado.

# Resumen ejecutivo 
Nuestro proyecto consistirá en realizar incrementos sobre la aplicación de la gestión de evidencias “evidentia” de las jornadas de innosoft. Para ello hemos formado un equipo compuesto de 6 integrantes, los cuales hemos abordado diferentes incrementos para realizar junto con el tutor, creyendo que son mejorar considerables para la aplicación y que cumplen con todos los requisitos del proyecto.
En primer lugar, evidentia es una aplicación, cuyo objetivo tiene optimizar la gestión de incidencias de las jornadas de innosoft. Para ello, los usuarios registrados pueden crear evidencias para sus respectivos comités, los coordinadores de los diferentes comités podrás aceptar o denegar las diferentes evidencias, y en el caso de que se acepten, se computarán las diferentes horas a los estudiantes. Además de su funcionalidad principal, también cuenta con otras funcionalidades, como, por ejemplo, poder crear reuniones, con sus respectivas actas, poner anuncios sobre eventos, etc.
Por ello, consideramos que la aplicación puede contar con aún más funcionalidades, como las siguientes: 

Herramienta para la gestión de tiempos de las tareas: este incremento consiste en crear una herramienta integrada en la aplicación actual, la cual, permita a los estudiantes crear una tarea y poder cronometrarla, y una vez terminada la tarea, se sumen todos los tiempos, para posteriormente, poder crear la evidencia más fácilmente o incuso, si hubiera posibilidad, que se creará automáticamente. Para esta tarea, creemos que es conveniente que se encarguen dos integrantes del equipo, que en este caso son, Ramón Rodríguez Bejarano y Francisco Reyes Madrid.
Herramientas para la gestión de incidencias: este incremento consiste en crear una herramienta integrada con la aplicación heredada, la cual consiste en una gestión de incidencias. Los estudiantes podrán crear incidencias, asignándole un comité de los posibles, y el coordinador de cada comité podrá gestionarlas y solucionarlas para que cambien de estado. Además, los diferentes profesores también podrán ver las diferentes incidencias, así como gestionarlas. Para este incremento, creemos que es conveniente que se asigne a dos personas, las cuales serán Mario Pérez Coronel, y Mario Rodríguez García.
Herramientas para la gestión de incidencias: este incremento consiste en crear una herramienta integrada con la aplicación heredada, la cual consiste en una gestión de finanzas. Para ello, cualquier coordinador podrá añadir beneficios o gastos de sus diferentes comités, así como eliminarlos, indicando el motivo, la fecha, el tipo (beneficio o gasto) y la cantidad. Además, se indicará en todo el momento cuál es el fondo económico actual de las jornadas. Para este incremento, creemos que es conveniente que se asigne a dos personas, las cuales serán Álvaro Úbeda Ruiz y Carlos Garrido Rodríguez.

Como se ha explicado en estos puntos anteriores, cada incremento será realizado entre dos integrantes, los cuales se podrán de acuerdo para trabajar por el bien de las tareas. Para el buen desarrollo del proyecto, todas las tareas se dividirán en unidades mínimas de trabajo, y se le asignarán a un miembro. Además, para cada incremento, se creará una rama independiente en la cual se irán subiendo todas las tareas de cada grupo y una vez estén todas se hará una rama a develop, y posteriormente de develop a main.

Además, como grupo tenemos la motivación de que estas tareas sean en un futuro funcionalidades reales de la aplicación para siguientes cursos, creando una pull request al repositorio original, y siendo revisado por el creador de Evidentia y que sirva a futuros compañeros para poder automatizar aún más sus tareas en las jornadas venideras. Además, también tenemos la motivación de poder aprender un nuevo lenguaje de programación, en este caso, php, a través del framework de Laravel, lo cual nos puede ser de utilidad para nuestro futuro e incrementar nuestros conocimientos, así como también ampliar nuestros conocimientos de docker, html, css, etc. Todo esto sumando al aplicar la gestión de la configuración y cambios a un sistema heredado nos servirá para estar motivados a lal realización del proyecto.

En cuanto a la realización del proyecto, todo se ha realizado como lo previsto anteriormente, todos los miembros hemos seguido las metodologías acordadas (commits, líneas de código, división de trabajos, objetivos, gestión de incidencias, gestión de reuniones, etc.). Completando así un trabajo satisfactorio. 
Por otro lado también hemos realizado una gran integración continua, obteniendo un workflow con los siguientes jobs:
* Ejecución de tests automáticamente: cada vez que se realiza un push o pull request a la rama main o rama develop, se ejecutan todos los tests.
* Entrega continua (o despliegue continuo): cada vez que se realiza un push o pull request  a la rama main o rama develop se lanza una imagen docker a docker hub.

En cuanto a test contamos tanto con pruebas unitarias y de API, como de pruebas de interfaz realizadas con Selenium en Python y unittest.
Además, hemos conseguido desplegar la aplicación tanto en Vagrant, como en Docker, como en Google a través del siguiente enlace: [www.enlace.com](http://34.175.179.213/).

En los siguientes apartados se dará más información sobre todo lo comentado anteriormente.


# Descripción del sistema

Los diferentes subsistemas que nuestro equipo de trabajo va a desarrollar como incremento a la herramienta de gestión de evidencias “Evidentia” son los expuestos en el punto anterior: 

* Herramienta para la gestión de incidencias.
* Herramienta para la gestión de tiempos en las tareas.
* Herramienta para la gestión de las finanzas.
 
“Evidentia” está desarrollado en el framework para php “Laravel” que simplifica mucho el código php para este tipo de proyectos, lo que nos va a facilitar el desarrollo de los incrementos ya que el equipo no contaba con experiencia en dicho lenguaje de programación.
![Beneficios laravel](https://kinsta.com/wp-content/uploads/2022/06/Laravel-features.png)

El proyecto sigue el estilo arquitectónico Modelo-Vista-Controlador por lo que los diferentes subsistemas que el equipo de trabajo va a añadir como incremento al proyecto también contarán con dicho estilo arquitectónico.
![Arquitectura laravel](https://www.kiwop.com/wp-content/uploads/2022/02/laravel-mvc.png)

A continuación se detallará el desarrollo de los diferentes incrementos realizados por el equipo:

## **Herramienta para la Gestión de Finanzas**

Este incremento lo han desarrollado Carlos Garrido Rodriguez y Alvaro Ubeda Ruiz. Para este incremento se ha añadido los siguentes cambios:
* Listado de Transacciones de cada Coordinador.
* Listado de todas las Transacciones (Presidentes).
* Creación de una Transacción por parte de los Coordinadores.
* Exportar en formato XSLX, CSV y PDF las Transacciones propias de un Coordinador.
* Exportar en formato XSLX, CSV y PDF todas las Transacciones realizadas en el sistema (Presidentes).
* Aceptar una Transacción (Presidentes).
* Rechazar una Transacción (Presidentes).

### Listado de Transacciones Coordinador

Permite que un Coordinador de los diferentes comités de las jornadas innosoft pueda ver la lista de las transacciones que ha realizado durante las jornadas. Para ello se listan a través de la id del Coordinador a la que está asignada las transacciones.

![Funcion Listado Coordinador](https://hdvirtual.us.es/discovirt/index.php/s/S4aNiP9R6bjayrY/preview)


### Listado de Transacciones Presidente

Permite que los presidentes puedan llevar un control de todas las transacciones realizadas durante las jornadas. Para ello se listan todas las transacciones sin tener en cuenta ningún criterio ya que se necesitan listar todas.

![Funcion Listado Presindete](https://hdvirtual.us.es/discovirt/index.php/s/k9pjyfYXXAgGHTX/preview)

### Exportar listado de Transacciones

En este punto se detallarán los dos referidos a la exportación de las transacciones ya que se realizan en la misma función. Esto permite tanto a Coordinadores como a Presidentes tener un documento donde se encuentren las transacciones realizadas.

![Funcion Exportado Trasaccion](https://hdvirtual.us.es/discovirt/index.php/s/yPk8aRKoDPkcYA5/preview)

Como se puede ver esta función recibe unos parámetros de $type, que hace referencia a si la función es llamada por un Coordinador o un Presidente, y $ext, que hace referencia al formato en el que se debe de exportar la lista de las transacciones. Una vez comprobado que los parámetros han sido bien introducidos se procede a crear un una TransactionExport con el tipo que se ha especificado en el parámetro $type y se descargara en el formato también antes mencionado con el parámetro $ext.

![TransactionExport](https://hdvirtual.us.es/discovirt/index.php/s/ZZmaNrbzb7XPXSe/preview)
![TransactionExport2](https://hdvirtual.us.es/discovirt/index.php/s/JjYtStkcX9jTWYP/preview)

La clase TransaccionExport recibe el tipo y comprueba que el usuario que solicita la exportación tiene los permisos necesarios para cada uno de los tipos. Según el tipo recibido listará todas las transacciones o solo las del coordinador que la solicita y, a partir de las transacciones crea la colección de transacciones con todos los datos que tiene cada transacción.

### Aceptar/Rechazar una Transacción (Presidente)

Este cambio permite a los presidentes de las jornadas decidir qué transacciones aprobar o rechazar. Se realiza desde la lista de todas las transacciones en la que las Transacciones que tengan un estado de ¨Pendiente¨ tendrán un par de botones disponibles ¨Aceptar¨ o ¨Rechazar¨ para poder realizar dichas funciones.

![Rechazar/Aceptar Funciones](https://hdvirtual.us.es/discovirt/index.php/s/zBDNfnQNqsy5Nee/preview)

Cada función recibe la id de la transición a la que se le desea modificar el estado, se le cambia por la acción que se haya realizado y, posteriormente, se guarda, mostrando un mensaje de éxito si todo ha ocurrido correctamente.



## Herramienta para la gestión de incidencias
Este incremento ha sido creado por Mario Pérez Coronel y Mario Rodríguez García.
Para este incremento se ha añadido los siguientes cambios:

- Listado de incidencias para el coordinador correspondiente y el profesor.
- Creación de una incidencia y adjuntar archivos en cada una de ellas. (Alumno)
- Borrar una incidencia. (Alumno)
- Cerrar una incidencia. (Coordinador o Profesor)
- Exportar en formato XSLX, CSV y PDF las incidencias propias de un comité (coordinador), todas (profesor) o propias (alumno).

### Incidencia

Una incidencia será un texto donde se explique la incidencia que se haya tenido, un título que lo resuma y de forma opcional se podrá adjuntar archivos a esta.

#### Estas pueden tener el estado:
- Pendiente: Todavía la persona que lo supervisa no ha tenido en cuenta esta incidencia.
- En Revisión: La persona que lo supervisa ha visto la incidencia y está en proceso de solución.
- Cerrada: La solución o conclusión de esta se escribirá al alumno dado por cerrada la incidencia.


![Image text](https://hdvirtual.us.es/discovirt/index.php/s/MFFaoCQsDtwiDXM/preview)

### Listado de incidencias 

#### Supervisadores

Tenemos los roles que supervisan tanto el profesor como el presidente del comité. Este de manera que de una manera predeterminada el que supervisa la incidencia sea el coordinador, pero si algo pasa a ser más grave podría delegar esta supervisión al profesor.

Estos tendrán un filtrado de estado pendiente, en revisión, y cerrada.

#### Alumnos
Por otro lado, cualquier alumno puede listar todas sus incidencias, donde podrá eliminarla si todavía no está en revisión y podrá acceder también su visualizado.

![Image text](https://hdvirtual.us.es/discovirt/index.php/s/J8z9dra36kw6TKa/preview)

### Exportar el listado

Todas las opciones que nos permite el listado se puede exportar tanto en CSV, PDF, XLSX.


![Image text](https://hdvirtual.us.es/discovirt/index.php/s/sdkKAcesnBN56ji/preview)



# Visión global del proceso de desarrollo
Para organizar el proyecto el equipo de trabajo, antes de empezar con el desarrollo de los diferentes incrementos, también actuó como equipo directivo. El equipo directivo se encargó de realizar diferentes reuniones en las que se definirá cómo se organizará el desarrollo del proyecto, la planificación de las tareas, comunicación del equipo, el estándar de los mensajes de commits, los estándares de código a seguir por el equipo de trabajo,la integración continua, herramienta de conteo de horas, despliegue, etcétera. A continuación se detallaran alguno de los puntos más importantes:

En cuanto a la planificación de las tareas, al estar el equipo de trabajo formado por 6 integrantes y contar con 3 incrementos a desarrollar para el proyecto de “Evidentia”, el equipo directivo decidió que a cada uno de los incrementos que se pretenden desarrollar se le asignaría una pareja de los miembros del equipo de trabajo. De esta manera, cada uno de los incrementos cuenta con los mismos miembros del equipo asignados, ya que los diferentes incrementos cuentan con una complejidad similar.

Como herramienta de control de versiones el equipo hará uso de “Github” ya que el equipo ya está familiarizado con dicha herramienta. Para el desarrollo de los diferentes incrementos el equipo primero creará un fork del repositorio original del proyecto de “Evidentia” y será en dicho fork donde se realizarán los cambios. Además, para cada uno de los incrementos que se pretenden desarrollar el equipo ha creado una rama y sobre esas ramas solo se trabajarán en el incremento para la cual esté asignada. Una vez que el desarrollo de un incremento haya finalizado y haya sido probado se podrá unir con la rama principal.

Para el estándar de los mensajes commits para el repositorio de “GitHub”, el equipo directivo ha definido una plantilla que todos los miembros del equipo de trabajo deben seguir cada vez que deseen añadir nuevo código al repositorio de la tarea que tenga asignado. La plantilla a seguir es la siguiente:
" 
* TITULO (EN MAYUSCULAS)
 Debe estar escrito en ingles, debe ser breve y conciso.

* DESCRIPCION
 Debe estar escrito en ingles y debe empezar por:
  * FIX: si es un commit para arreglar algun fallo.
  * END: si es un commit con el codigo terminado.
  * WIP: (work in progress) si es un commit con codigo por acabar.

* EJEMPLO DE COMMIT
 INCIDENCE LIST DONE
 WIP: The list of incidents is done. "

De este modo quedará de forma clara para todos los miembros del equipo de trabajo el motivo del commit y el código que se ha añadido al repositorio, así como si se debe a arreglar un fallo del proyecto (FIX), si se ha terminado con la tarea que tenía asignada dicho miembro del equipo de trabajo (END), o si todavía sigue trabajando en dicha tarea (WIP). Además la plantilla también cuenta con un ejemplo al final de la misma. 

Para la comunicación entre los diferentes equipos y miembros de los mismos se decidió usar la plataforma “Discord” para las reuniones no presenciales y “Whatsapp” para dudas sobre fechas de reuniones o recordatorios. En la plataforma de “Discord” el equipo ha creado un servidor en el que se encuentran dos canales: 
* Canal para reuniones: en este canal se realizan las reuniones de planificación, incidencias, de seguimiento, etcétera que no puedan realizarse de forma presencial.
* Canal para documentos: canal en el que se encontraran todos los documentos relacionados con el proyecto o links a diferente documentación que nos sea útil para el desarrollo de los diferentes incrementos.

Para la integración continua del proyecto, se ha decidido usar “GitHub Actions” ya que es una herramienta que automatiza, personaliza y ejecuta los flujos de trabajo del desarrollo directamente en el repositorio del equipo de trabajo. Además “Evidentia” ya cuenta con un archivo de integración continua lista para funcionar y dicha herramienta es la que nos recomienda en la Wiki del repositorio del proyecto, además de que se nos explica como hacerlo.

# Entorno de desarrollo 
El entorno de desarrollo utilizado por todos los miembros del equipo ha sido la instalación en Docker. Todos los miembros del equipo han realizado la instalación en el sistema operativo Windows excepto Mario Perez Coronel el cual ha realizado la instalación en Ubuntu. Para ello se ha utilizado Docker Desktop en su versión 4.13.0. Para la instalación, seguimos los pasos expuestos en la wiki del proyecto evidentia. Tras hacer estos pasos no nos llegó a funcionar. Un miembro del equipo, Ramón Rodríguez Bejarano se puso en contacto por correo electrónico con David Romero, creador de Evidentia. Tras su respuesta, David Romero nos envió una serie de pasos a seguir para la instalación tanto en Windows como en Ubuntu.

1º Instalación de Docker Desktop.

2º Tras la instalación de Docker Desktop al iniciarlo nos daba error. Para solucionar este error había que instalar Windows Subsystem for Linux Update, esto permite ejecutar programas nativos Linux directamente desde la línea de comandos de Windows. Para ello nos descargamos un archivo ejecutable y tras la instalación se reinició Windows. Una vez hecho este paso al volver a abrir Docker Desktop ya no daba este error y se pudo seguir con la ejecución de los comandos aportados por David Romero.

3º Hay que ejecutar estos comandos: 
git submodule update --init --recursive
COPY .env.laradock laradock\.env
COPY createdb.sql laradock\mysql\docker-entrypoint-initdb.d\createdb.sql
cd laradock
docker-compose up -d nginx mysql phpmyadmin redis workspace

Tras la realización de este comando, en Docker Desktop debería de aparecer los siguientes contenedores: 
	- nginx-1
	- php-fpm-1
	- workspace-1
	- phpmyadmin-1
	- docker-in-docker-1
	- mysql-1
	- redis-1

Una vez comprobado esto se procedería a aplicar los demás comandos.

docker exec laradock-php-fpm-1 chown -R www-data:www-data /var/www/storage
docker exec laradock-workspace-1 rm -f composer.lock
docker exec laradock-workspace-1 composer install
docker exec laradock-workspace-1 npm install
docker exec laradock-workspace-1 php artisan evidentia:start docker
docker exec laradock-workspace-1 php artisan evidentia:instance
docker exec laradock-workspace-1 php artisan key:generate
docker exec laradock-workspace-1 php artisan config:cache

David Romero también nos proporcionó los comandos para desplegarlo en Ubuntu. Los comandos son similares. Los únicos comandos que cambian son:
cp .env.laradock laradock/.env
cp createdb.sql laradock/mysql/docker-entrypoint-initdb.d/createdb.sql
Ambos cambian debido a la forma de ejecutar el comando copy en Ubuntu.

Una vez realizados estos comandos a un miembro del equipo, Mario Rodríguez García le daba error de base de datos. El problema era que tenía el puerto de mysql abierto y la ejecución de estos comandos los realizó con el contenedor de mysql en Docker Desktop cerrado. La solución a este problema fue cerrar la tarea que ocupaba el puerto, arrancar de nuevo el contenedor mysql-1 y realizar los pasos de docker exec laradock-workspace-1 rm -f composer.lock hasta el último comando. Tras esto todo funcionó esta vez correctamente. Otro miembro del equipo Carlos Garrido Rodríguez le daba error al ejecutar el comando docker-compose up -d nginx mysql phpmyadmin redis workspace. Este problema lo solucionó volviendo a instalar de nuevo Docker Desktop. Una vez realizado esta serie de comandos en la consola del sistema, habría que abrir una pestaña de internet y poner en la url localhost, una vez hecho esto debería de aparecer la pantalla inicial de inicio de sesión de Evidentia. 
Para la hora de crear código, para crear una tabla nueva en la base de datos se debe de volver a instanciar la base de datos, para ello hay que aplicar los siguientes comandos en una terminal dentro de la carpeta de evidentia:
cd laradock
docker exec -it laradock-workspace-1 bash
Tras estos dos comandos la terminal tendrá otra entrada de comandos diferentes, es ahí donde deberemos aplicar los siguientes comandos.
php artisan evidentia:reload docker
php artisan key:generate
php artisan config:cache

Para comprobar que se ha generado la tabla creada se puede comprobar a través de internet, teniendo los contenedores de Docker Desktop ejecutándose de la siguiente forma. En la url del navegador se escribe localhost:8081.
Una vez cargada la página aparecerá un formulario de inicio de sesión de phpMyAdmin.
En el campo Servidor deberemos poner mysql.
En el campo Usuario deberemos poner evidentia.
En el campo Contraseña deberemos poner secret.

Para las pruebas de phpUnit hemos utilizado lo que ya está instalado en el mismo proyecto de evidentia. Aun asi para python no habia ningun estandar par esto por lo que lo hemos creado nostros. Se ha creado un script que se ha añadido al que ya estaba creado de test.sh. Este instalará automáticamente todas las dependencias necesarias de los test de vistas. Estos se encuentra en una carpeta específica y su scripts o tests tendran que terminar en "*_test.py".

# Ejercicio de propuesta de cambio
Los cambios propuestos son 3 en total. A continuación vamos a describir cada uno de ellos:

* Gestión de finanzas:

Para la gestión de finanzas se propone crear un apartado donde se reúnan tanto los gastos como los beneficios. Para ello, cada coordinador podrá crear una finanza, elegirá si es un beneficio o un gasto y también deberá de elegir al comité que lo asocia. Una vez creado, finanzas deberá de aceptarlo. 

Una vez aceptado, habrá un apartado donde se mostrarán todas las finanzas aceptadas, y la suma de todas ellas, para poder visualizar si hay beneficios o gastos.

* Gestión de tiempo:

Para la gestión de tiempo se propone crear un apartado de tareas. Estas     tareas estarán asociadas al usuario que la crea, y cada usuario podrá ver sólo las suyas. Dentro de cada tarea, se podrán crear contadores, y una vez finalicen todos los contadores, se mostrará la suma del tiempo total en dicha tarea.

Así, cada usuario podrá crear diferentes tareas para repartirse todo el trabajo, y dentro de cada tarea podrá crear diferentes contadores para los diferentes momentos en los que se ponga a trabajar. Solamente tendrá que ver la suma total de tiempo para luego ponerla en la evidencia que el usuario vaya a crear

* Gestión de incidencias:

Para la gestión de incidencias se propone crear un apartado de incidencias donde se puedan mostrar todos los problemas que puedan surgir. Cada incidencia tendrá asociado un comité, y estas incidencias serán mostradas para el coordinador y el profesor.

Una vez se hayan gestionado estas incidencias se podrá cambiar su estado para que se cierren


Para el despliegue del proyecto se intentó una herramienta desarrollada exclusivamente para el proyecto “Evidentia Deploy”. Una plataforma de despliegue similar a “Heroku” que nos permite que, a partir de la url del proyecto en “GitHub”, la plataforma se encargue de desplegarlo sin necesidad de configuración para parte del equipo de trabajo. Esto nos ayuda y nos facilita el proceso de despliegue y por eso ha sido la elegida para realizar el despliegue del proyecto una vez finalizado. Pero se ha utilizado una maquina virutal de google console que asi nos proporciona de forma simeple una versión desplegada con las funcionalidades añadidas. Se ha desplegado la rama main del proyecto de forma manual utilizando docker compose al igual que en el desarrollo.

En cuanto a los test de vistas dado que no se proveen de ningun entorno para ello en evidentia se ha utilizado Python, Selenium y unitest. Para estos test se creará un script propio para su ejecución automatica que tendra las dependencias necesarias para el apartado de test por parte de Python.



# Conclusiones y trabajo futuro
Como conclusión, creemos que hemos realizado un trabajo que puede llegar a ser muy beneficioso para futuros usos de la aplicación Evidentia. Hemos implementado módulos muy útiles como la gestión de finanzas ya que este año ha sido complicado gestionar todo el tema de patrocinios y demás. Por otro lado, el temporizador y la gestión de incidencias sirven para realizar un seguimiento más concreto y exacto del trabajo diario de cada persona. El temporizador puede ayudar a que no haya tanto intento de mentira en las horas, pues las horas de trabajo se quedan registradas. La gestión de incidencias en cambio ayuda a solucionar problemas internos de un comité sin necesidad de acudir a la figura del profesor y de los presidentes. 

Con respecto a la integración continua y el despliegue, estamos muy satisfechos con el trabajo realizado y el resultado obtenido. Hemos conseguido automatizar gracias a lo aprendido en clase la ejecución del suite de pruebas y su posterior despliegue. Para la integración continua, hemos usado la herramienta Github Actions que es la recomendada por la asignatura y nos facilita mucho la tarea de automatización. Por otra parte, para el despliegue, Evidentia dispone de una herramienta propia como Evidentia Deploy pero finalmente nos decantamos por hacer uso de Google Console

Como trabajo futuro, dejamos abierta la puerta a posibles mejoras que se nos vayan ocurriendo sobre los módulos ya implementados y a la vez abiertos a futuras propuestas de nuevos módulos a implementar. Tuvimos la oportunidad de hablar con David Romero, creador de Evidentia, y nos agradeció el trabajo para su aplicación y nos dejó abierta la opción de usar nuestro código en su repositorio original.


