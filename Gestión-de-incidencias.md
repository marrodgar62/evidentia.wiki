# Proceso para la gestión de incidencias
Para la gestión de incidencias se irán guardando en un registro de incidencias todas ellas, guardando como datos, su id, tipo (código, organización, técnico) título, descripción, urgencia (alta, media, baja), estado (puede ser pendiente o resuelta) y solución encontrada. Mientras no se encuentre una solución para dicha incidencia, su estado será pendiente, una vez se haya encontrado una solución se añadirá al registro de incidencias y su estado pasará a ser resuelta. 
# Registro de incidencias: 
* **ID:** 001
* **Autor:** Álvaro Úbeda Ruiz
* **Tipo:** Técnico
* **Urgencia:** Alta
* **Título:** Problemas instalación vagrant
* **Descripción:** Siguiendo los pasos de la instalación de la wiki de evidentia aparecen múltiples errores que no podemos solucionar ni nos dejan desplegar la aplicación.
* **Estado:** Resuelta
* **Solución:** Tras horas y días de investigación entre todos juntos a través de internet, hemos encontrado la solución para arreglar los fallos inesperados. Los errores se debían a comandos incorrectos en la wiki del proyecto.

***


* **ID:** 002
* **Autor:** Álvaro Úbeda Ruiz
* **Tipo:** Técnico
* **Urgencia:** Alta
* **Título:** Problemas con la instalación de docker
* **Descripción:** Dada la incidencia anterior, contactamos con el creador de evidentia el cual nos pasó una guía para el despliegue en docker, sin embargo, los comandos nos daban errores.
* **Estado:** Resuelta
* **Solución:** Tras la investigación de docker y los comandos, nos dimos cuenta de que los nombres de los contenedores habían cambiado y los comandos estaban desactualizados.

***

* **ID:** 003
* **Autor:** Álvaro Úbeda Ruiz
* **Tipo:** Código
* **Urgencia:** Alta
* **Título:** Incidencia a la hora de implementar la gestión de finanzas
* **Descripción:** Dada a como está desarrollada la aplicación, no hay forma de hacer que solo el coordinador de finanzas pueda acceder a aceptar estas o no.
* **Estado:** Resuelta
* **Solución:** Hemos decidido que la única persona que puede aceptar o denegar las transacciones económicas son los presidentes, facilitando mucho la implementación.


***

* **ID:** 004
* **Autor:** Álvaro Úbeda Ruiz
* **Tipo:** Organización
* **Urgencia:** Media
* **Título:** Varias soluciones para la gestión de finanzas
* **Descripción:** Dado a que en las jornadas más que dinero se maneja objetos materiales (Ej: bocadillos, bolígrafos, etc.) no sabemos si es mejor implementar las finanzas como dinero, o como objetos. Hemos decidido esperar al m2 para consultarlo con el profesor, lo que supondrá un retraso en esta rama de desarrollo.
* **Estado:** Resuelta
* **Solución:** Una vez debatido con el tutor, hemos llegado a la conclusión de que es mejor hacerlo con dinero, ya que de cara a jornadas futuras, se manejará dinero.

***

* **ID:** 005
* **Autor:** Álvaro Úbeda Ruiz
* **Tipo:** Organización
* **Urgencia:** Baja
* **Título:** Retraso por gran carga lectiva
* **Descripción:** Dado a la gran cantidad de carga lectiva que estamos teniendo todos los miembros de grupo con otras asignaturas, debido a proyectos y exámenes, no está perjudicando el tiempo disponibles para otras asignaturas, como esta, lo cual nos hace ir más lento de lo esperado.
* **Estado:** Resuelta
* **Solución:** Optimizar mejor el tiempo, y dejar algunas tareas para el siguiente milestone.

***

* **ID:** 006
* **Autor:** Álvaro Úbeda Ruiz
* **Tipo:** Organización
* **Urgencia:** Alta
* **Título:** Retraso en rama de gestión del tiempo
* **Descripción:** La rama de gestión del tiempo no se ha podido implementar al completo para el m2 por falta de tiempo.
* **Estado:** Resuelta
* **Solución:** Se realizará urgentemente nada más comenzar el m3

***

* **ID:** 007
* **Autor:** Mario Rodríguez García
* **Tipo:** Técnico
* **Urgencia:** Alta
* **Título:** Problemas con Vagrant a la hora de ejecutar la aplicación.
* **Descripción:** A la hora de visualizar un cambio realizado en el código, Vagrant tardaba bastante en ejecutarse.
* **Estado:** Resuelta
* **Solución:** Decidimos utilizar otro entorno, en este caso docker.

***

* **ID:** 008
* **Autor:** Mario Rodríguez García
* **Tipo:** Técnico
* **Urgencia:** Alta
* **Título:** Problemas con la instalación de docker
* **Descripción:** Dado el problema con Vagrant, contactamos con el creador de evidentia el cual nos pasó una guía para el despliegue en docker, sin embargo, los comandos nos daban errores.
* **Estado:** Resuelta
* **Solución:** Tras la investigación de docker y los comandos, nos dimos cuenta de que los nombres de los contenedores habían cambiado y los comandos estaban desactualizados.

***

* **ID:** 009
* **Autor:** Mario Rodríguez García
* **Tipo:** Técnico
* **Urgencia:** Alta
* **Título:** Problema con el portátil.
* **Descripción:** A la hora de empezar a trabajar con el portátil iba bastante lento.
* **Estado:** Resuelta
* **Solución:** Decidí utilizar el ordenador de sobremesa donde funciona mucho mejor.

***

* **ID:** 010
* **Autor:** Mario Rodríguez García
* **Tipo:** Código
* **Urgencia:** Media
* **Título:** Problema con el listMine de incidencias
* **Descripción:** Revisando las nuevas funcionalidades nos dimos cuenta de que el middleware listMineIncidence no funcionaba, ya que cualquiera podía ver todas las incidencias.
* **Estado:** Resuelta
* **Solución:** El controlador estaba mal hecho porque hacía un ”getAll” en vez de una Query con el usuario.

***

* **ID:** 011
* **Autor:** Mario Rodríguez García
* **Tipo:** Código
* **Urgencia:** Media
* **Título:** Problema con los export de las incidencias abiertas.
* **Descripción:** A la hora de realizar los export de las incidencias que estaban abiertas daba problema de que al exportarlo salía la tabla vacía.
* **Estado:** Resuelta
* **Solución:** Se estaba intentando exportar las incidencias cerradas. Se modificó para que se exportaran las abiertas en el CoordinatorIncidenceExport.

***

* **ID:** 012
* **Autor:** Francisco Reyes Madrid
* **Tipo:** Técnico
* **Urgencia:** Alta
* **Título:** Problemas con arranque de Docker
* **Descripción:** Al instalar Docker, tardaba algo de tiempo en arrancar el programa. Después de varios días e intentar arrancarlo de nuevo, se lleva horas iniciando la aplicación
* **Estado:** Resuelta
* **Solución:** Tras buscar por internet e intentar diversas soluciones, probé lo más simple. Desinstalé todo y volví a instalar

***

* **ID:** 013
* **Autor:** Ramón Rodríguez Bejarano
* **Tipo:** Técnico
* **Título:** Problemas instalación vagrant
* **Descripción:** Siguiendo los pasos de la instalación de la wiki de evidentia aparecen múltiples errores que no podemos solucionar ni nos dejan desplegar la aplicación.
* **Estado:** Resuelta
* **Solución:** Tras horas y días de investigación entre todos juntos a través de internet, hemos encontrado la solución para arreglar los fallos inesperados. Los errores se debían a comandos incorrectos en la wiki del proyecto.

***

* **ID:** 014
* **Autor:** Ramón Rodríguez Bejarano
* **Tipo:** Técnico
* **Urgencia:** Alta
* **Título:** Problemas con la instalación de docker
* **Descripción:** Dada la incidencia anterior, contactamos con el creador de evidentia el cual nos pasó una guía para el despliegue en docker, sin embargo, los comandos nos daban errores.
* **Estado:** Resuelta
* **Solución:** Tras la investigación de docker y los comandos, nos dimos cuenta de que los nombres de los contenedores habían cambiado y los comandos estaban desactualizados.

***

* **ID:** 015
* **Autor:** Ramón Rodríguez Bejarano
* **Tipo:** Código
* **Urgencia:** Media
* **Título:** Problemas con listado propio de tareas.
* **Descripción:** Tras comprobar el código, encontré un fallo en middleware, que no hacía que no funcionara bien. Esto provocaba que un usuario pudiera ver todas las tareas creadas, tanto las suyas como las de los demás.
* **Estado:** Resuelta
* **Solución:** Tras la investigación en código ya realizado en evidentia, encontré el fallo. Así pues, se solucionó el problema.

***

***

* **ID:** 016
* **Autor:** Ramón Rodríguez Bejarano
* **Tipo:** Código
* **Urgencia:** Media
* **Título:** Problemas con medida de tiempo.
* **Descripción:** Utilizando una función de carbon, devolvía la diferencia de tiempo en segundos, por lo que no era correcto.
* **Estado:** Resuelta
* **Solución:** Tras analizar el problema, se siguió utilizando esta medida de tiempo ya que es mas precisa, pero para representarla se transforma a horas.

***

* **ID:** 017
* **Autor:** Ramón Rodríguez Bejarano
* **Tipo:** Código
* **Urgencia:** Media
* **Título:** Problemas con listado de tareas para asociar a un contador.
* **Descripción:** En el listado de tareas para asociar a un contador cuando se va a crear, salía en blanco sin nombre.
* **Estado:** Resuelta
* **Solución:** Tras comprobar de manera repetida el código, el fallo se encontraba en la llamada a la propiedad de la tarea, que no era correcto. Por ello, no se mostraban los nombres correspondientes a las tareas.

***
* **ID:** 018
* **Autor:** Francisco Reyes Madrid
* **Tipo:** Técnico
* **Urgencia:** Alta
* **Título:** Problemas con Docker
* **Descripción:** Me desaparecieron todos los contenedores de forma inesperada
* **Estado:** Resuelta
* **Solución:** Desinstalé todo y volví a instalar

***
* **ID:** 019
* **Autor:** Francisco Reyes Madrid
* **Tipo:** Técnico
* **Urgencia:** Media
* **Título:** Problemas con Edit Tarea
* **Descripción:** Al intentar editar tarea, no me coge los datos del formulario
* **Estado:** Pendiente
* **Solución:** 

***
* **ID:** 020
* **Autor:** Álvaro Úbeda Ruiz
* **Tipo:** Técnico
* **Urgencia:** Técnico
* **Título:** Implementación de tests
* **Descripción:** El proyecto de Evidentia no tiene soporte para tests de vistas, por lo que no tenemos claro como implementar de vistas.
* **Estado:** Resuelta
* **Solución:** Finalmente hemos instalado Selenium con python en cada uno de nuestros ordenadores, e implementar las pruebas así. Como inconveniente queda, que quien quiera ejecutarlo necesita tener instalado selenium en su ordenador, ya que el proyecto Evidentia no lo tiene como dependencias.


***
* **ID:** 021
* **Autor:** Mario Pérez Coronel
* **Tipo:** Técnico
* **Urgencia:** Medio
* **Título:** Deploy
* **Descripción:** En un primer momento se iba a utilizar “Evidentia Deploy” pero no ha sido posible.
* **Estado:** Resuelta
* **Solución:** Finalmente hemos utilizado una versión de prueba de Google Cloud. Se ha creado una maquina virtual y se ha desplegado de forma manual en esta utilizando la rama main con docker.


***
* **ID:** 022
* **Autor:** Mario Pérez Coronel
* **Tipo:** Técnico
* **Urgencia:** Alta
* **Título:** Automatización de test y un llevar estandar.
* **Descripción:** Hemos tenido que instalar cada uno selenium por lo que no es nada automatico y ninguno lleva exactamente el mismo estanadar al hacer los test de vista. Esto provoca que cada uno lo ejecute de una manera y cada uno utilice dependias diferentes.
* **Estado:** Resuelta
* **Solución:** Se ha creado un script que a su vez se ha añadido en test.sh. Este descarga las dependencias en un entorno virtual temporal y ejecuta los test propios. Estos estan en la carpeta específica de los test de vista y cada archivo deber terminar en "*_test.py".


***
* **ID:** 023
* **Autor:** Carlos Garrido Rodriguez
* **Tipo:** Técnico
* **Urgencia:** Alta
* **Título:** Problemas instalación vagrant
* **Descripción:** Siguiendo los pasos de la instalación de la wiki de evidentia aparecen múltiples errores que no podemos solucionar ni nos dejan desplegar la aplicación.
* **Estado:** Resuelta
* **Solución:** Tras horas y días de investigación entre todos juntos a través de internet, hemos encontrado la solución para arreglar los fallos inesperados. Los errores se debían a comandos incorrectos en la wiki del proyecto.


***
* **ID:** 024
* **Autor:** Carlos Garrido Rodriguez
* **Tipo:** Técnico
* **Urgencia:** Alta
* **Título:** Problemas con la instalación de docker
* **Descripción:** Dada la incidencia anterior, contactamos con el creador de evidentia el cual nos pasó una guía para el despliegue en docker, sin embargo, los comandos nos daban errores.
* **Estado:** Resuelta
* **Solución:** Tras la investigación de docker y los comandos, nos dimos cuenta de que los nombres de los contenedores habían cambiado y los comandos estaban desactualizados.


***
* **ID:** 025
* **Autor:** Carlos Garrido Rodriguez
* **Tipo:** Técnico
* **Urgencia:** Alta
* **Título:** Problema con el portátil.
* **Descripción:** A la hora de empezar a trabajar con el portátil no iniciaba e iba demasiado lento.
* **Estado:** Resuelta
* **Solución:** Decidí utilizar el ordenador de sobremesa donde funciona mucho mejor y para las defensa en las que se necesite cambio de codigo usare TeamViwer para realizar los cambios en el ordenador de casa.

***
* **ID:** 026
* **Autor:** Mario Pérez Coronel
* **Tipo:** Técnico
* **Urgencia:** Media
* **Título:** Problemas a la hora de utilizar Xampp.
* **Descripción:** A la hora de iniciar el proyecto con Xampp no conseguimos que este funcionara.
* **Estado:** Resuelta
* **Solución:** Decidimos utilizar otro entorno, en este caso Docker.

***
* **ID:** 027
* **Autor:** Mario Pérez Coronel
* **Tipo:** Técnico
* **Urgencia:** Media
* **Título:** Problema con las pruebas de una incidencia.
* **Descripción:** Creíamos que evidentia tenía una gestión formalizada para los archivos, pero es solo para los archivos de una evidencia.
* **Estado:** Resuelta
* **Solución:** Se ha creado un controlador exclusivamente para los archivos de una incidencia con su respectiva carpeta.

***
* **ID:** 028
* **Autor:** Álvaro Úbeda Ruiz
* **Tipo:** Técnico
* **Urgencia:** Media
* **Título:** Problema al incluir pruebas de vistas en github actions
* **Descripción:** Está dando bastantes problemas el incluir la ejecucion de los tests de selenium con GitHub actions.
* **Estado:** Resuelta
* **Solución:** Finalmente, por falta de tiempo, hemos decidido no incluirlas.