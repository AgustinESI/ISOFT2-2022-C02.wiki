## Introducción

En este apartado se tratará la gestión de la configuración de software encargado de supervisar y controlar los cambios en los metadatos de configuración de los sistemas de software, de acuerdo con el estándar IEEE 828, que establece los requisitos mínimos para los procesos de Gestión de la Configuración (CM) en ingeniería de sistemas y software.

La principal intención es mantener una trazabilidad a nivel global tanto del código como de la documentación de forma simultánea intentando mantener la consistencia del proyecto.

## Herramientas

Las diferentes herramientas utilizadas durante el desarrollo del sistema son:

* `GIT`, para la gestión de versiones utilizamos la versión `2.38.1.windows.1` para Windows
* `Maven`, para la gestión de dependencias y versionado en la versión `apache-maven-3.8.6`.
* `Eclipse IDE`, para la realización de las fases de implementación y pruebas en la versión `2022-09`.
* `Visual Paradigm`, para el desarrollo de la fases de diseño y análisis en la versión `17.0`.
* `Sourcetree`, para una mejor gestión y visualización tanto de las ramas como de los diferentes commits, (a continuación se muestra una captura de la herramienta en cuestión).


![image](https://user-images.githubusercontent.com/73068658/204907719-2161ef20-ef1d-49f9-a0b7-88fe4390c187.png)

## Branching & Versioning

La estructura del proyecto es la siguiente:
* Existe el proyecto maven padre inicial.
* Por cada iteración dentro del proyecto maven global, se crea un submódulo maven también.
* Cada submódulo tiene su propio versionado, análisis, diseño, implementación y pruebas unitarias mediante el uso de JUnit

La gestión del versionado se pretende seguir el siguiente diagrama (de forma idílica sin tener en cuenta los posibles errores que puedan surgir):

![VersionadoPilgrimfy drawio](https://user-images.githubusercontent.com/73068658/204912894-d76273c3-a0df-4cdf-a833-ff1c87012683.svg)


* La numeración de las versiones viene dada por la estructura M.m.p `<Major.minor.patch>`
   * Patch, en los submódulos se aumenta la versión en las fases de implementación y pruebas, mientras que en el proyecto global se aumenta la versión una vez finalizadas todas las [iteraciones](https://github.com/AgustinESI/ISOFT2-2022-C02/wiki/3.-Planificaci%C3%B3n-del-PUD) previo a obtenerse un tag.
   * Minor, la versión aumenta en función de los diferentes versiones a producción generadas.
* Las ramas se crean una por [iteración](https://github.com/AgustinESI/ISOFT2-2022-C02/wiki/3.-Planificaci%C3%B3n-del-PUD) y una vez terminada la iteración se mergea a la rama principal. 
* A la hora de hacer un merge es necesario que los _pull requests_ sean aceptados por `Agustín Sánchez`

:warning: De forma detallada dentro de cada una de las [iteraciones](https://github.com/AgustinESI/ISOFT2-2022-C02/wiki/3.-Planificaci%C3%B3n-del-PUD) queda marcada la versión correspondiente, en verde la versión del producto, en azul la versión del submódulo perteneciente a la iteración en cuestión.

## Gestión de liberaciones/entregas de software

El proceso por el cual el software será entregado al cliente se realizará de la siguiente forma:
* Cuando queda por finalizada la iteración siempre realizando las pertinentes pruebas, se generará un ejecutable que será entregado al cliente, con la funcionalidades previas y la propia al momento actual.
* Una vez finalizada todas las iteraciones, dandose a entender que se han implementado todas las funcionalidades correspondientes se procede a crearse una versión _Alpha_, esta versión tiene como objetivo iniciar las pruebas del producto de software de forma completa.
* Una vez chequeada la versión _Alpha_ se procede a crearse una versión _Beta_ donde se le somete a una serie de pruebas de manera masiva a nivel de usuario.
* Una vez finalizada todas las pruebas se procede a ejecutar la versión al mercado.

## Problemas

### Problema 1
Nos ha surgido un problema que no llegamos a entender:

* Cuando importamos el proyecto clonando la URL que nos proporciona GitHub nos aparece únicamente los submodulos que hemos creado cada uno:
![image](https://user-images.githubusercontent.com/73068658/207657351-6146c7c4-46ad-440b-ad49-0be3d89ab6a6.png)
* Pese a no aparecer los submódulos, aceptamos e importamos, de modo que nos aparecen las carpetas de todos los submódulos.

![image](https://user-images.githubusercontent.com/73068658/207671386-68c06157-2d80-42e5-b2ac-6bdc1c3e70b1.png)

Los submódulos `ISOFT2-C02-IT02` y `ISOFT2-C02-IT05` no aparecen como proyectos, pero si como carpetas (por alguna razón los proyectos no están en el build path). 
Todos han sido creados siguiendo la documentación suministrada a través del campus (creando un nuevo módulo con el arquetipo `maven-archetype-quickstart`). Se ha llegado a la conclusión que únicamente funcionan los módulos que ha creado uno mismo.
* Si tratamos de compilar por línea de comandos obtenemos el siguiente resultado:
![image](https://user-images.githubusercontent.com/73068658/207658619-66b438bc-e23c-4035-a762-48a7df971bb1.png)

### Solución 1
Para resolver este problema se ha hablado con `Fernando Gualo` se procede a crear una rama de [hotfix](https://github.com/AgustinESI/ISOFT2-2022-C02/tree/hotfix) donde se borren los submódulos problemáticos y que sea una única persona la que tenga en funcionamiento todos los apartados para así poder realizar las pruebas de mantenimiento.

Una vez eliminados, el proyecto tiene la capacidad de compilar correctamente:

![image](https://user-images.githubusercontent.com/73068658/207670979-a47edd9e-1989-4312-a1dc-cd0cfa750a52.png)

