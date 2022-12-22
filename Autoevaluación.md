En este apartado se comentará la experiencia a nivel de grupo y a nivel individual.

# Grupo

## Nota (Justificación)

Tras una conversación con todo los participantes del grupo se ha llegado a la conclusión que la nota que deberíamos obtener es de `9`, porque pensamos que el nivel y calidad de trabajo es muy alto, y esto se demuestra con la gran trazabilidad que tenemos, la cantidad de documentación clara y bien estructurada.

## Trazabilidad

### Requisitos
En primer lugar se identificaron de forma inicial los [requisitos](https://github.com/AgustinESI/ISOFT2-2022-C02/wiki/3.-Planificaci%C3%B3n-del-PUD), partiendo de aquí para explicar la trazabilidad tomaremos los siguientes requisitos:
* Peregrinos: Mostrar información de los distintos caminos
* Peregrinos: Buscar un recurso específico cercano a su posición actual, o bien en un punto específico del destino
* Peregrinos: Mostrar información sobre la etapa en curso y sobre las etapas restantes

### Casos de uso
Estos requisitos vienen están agrupados en [casos de uso](https://github.com/AgustinESI/ISOFT2-2022-C02/wiki/4.-Casos-de-uso), en la segunda tabla se puede observar que requisito a que caso de uso corresponden, en este caso **5º CdU: Peregrinos, planificacion y documentacion de la ruta**, que a su vez en la primera tabla se puede observar la prioridad que tiene dicho caso de uso.

### Planificación (PUD)
La planificación de horas viene dada por las diferentes fases RADI (Requisitos, Análisis, Diseño, Implementación y Pruebas) y la distribución de trabajo en personal se puede observar en la siguiente [tabla](https://pruebasaluuclm.sharepoint.com/sites/TrabajoISO2/Documentos%20compartidos/Forms/AllItems.aspx?id=%2Fsites%2FTrabajoISO2%2FDocumentos%20compartidos%2FArchivos%20Enlazados%20al%20GitHub%2FPUD%2Ftabla1%2Epdf&parent=%2Fsites%2FTrabajoISO2%2FDocumentos%20compartidos%2FArchivos%20Enlazados%20al%20GitHub%2FPUD&p=true&ga=1).

### Iteración
Por cada una de las iteraciones se crea una página donde viene explicada de forma detallada cada uno de los cambios/desarrollos que se han realizado, tanto de diseño como de código. En la parte superior se índica la _versión del sistema_<sub>1</sub>, también por cada una de las fases se muestra la _versión del módulo_<sub>2</sub> creada en esa iteración.

1. ![Version](https://img.shields.io/badge/%20📑Version:-0.0.4_SNAPSHOT-green)
1. ![Version](https://img.shields.io/badge/%20📑ISOFT2_C02_IT04:-0.0.2_SNAPSHOT-blue)

### Issues
A la vez que se crea una página por iteración para documentar, se crea las necesarias para cada una de las fases:
1. Fase de [requisitos](https://github.com/AgustinESI/ISOFT2-2022-C02/issues/20)
1. Fase de [análisis](https://github.com/AgustinESI/ISOFT2-2022-C02/issues/21)
1. Fase de [diseño](https://github.com/AgustinESI/ISOFT2-2022-C02/issues/22)
1. Fase de [implementación](https://github.com/AgustinESI/ISOFT2-2022-C02/issues/23)
1. Fase de [pruebas](https://github.com/AgustinESI/ISOFT2-2022-C02/issues/24)

Estas issues son ejecutadas y cerradas el día correspondiente según la planificación obtenida en el [PUD](https://github.com/AgustinESI/ISOFT2-2022-C02/wiki/3.-Planificaci%C3%B3n-del-PUD), a su vez cuando se realiza un commit donde se referencia a la issue de forma que se puede saber que se ha cambiado en cada issue y en cada momento:
<p align="center">
<img src="https://user-images.githubusercontent.com/73068658/208182340-c5954255-e486-4d1f-b5fa-f2ab8bd2e2be.png" width="640" height="364"/>
</p>

En el comentario de la issue se enlaza a la fase que corresponde, que a su vez se encuentra en la página de la iteración, en este caso en la [iteración 4](https://github.com/AgustinESI/ISOFT2-2022-C02/wiki/Iteraci%C3%B3n-4). 

### Código
Para la implementación y pruebas es necesario la generación de código, para ello se crea una rama por iteración en este caso tiene el nombre de [IT-04](https://github.com/AgustinESI/ISOFT2-2022-C02/tree/IT-04). La forma en la que se implementan las versiones y se gestionan las ramas viene definida en el siguiente [enlace](https://github.com/AgustinESI/ISOFT2-2022-C02/wiki/Gesti%C3%B3n-de-configuraci%C3%B3n#branching--versioning).

Tras haber terminado el desarrollo del módulo y haber creado la batería de pruebas, se procede a `mergear` con la rama `main` para ello uno de los integrantes del grupo crea un `Pull request` ([Pull request para la iteracion 4](https://github.com/AgustinESI/ISOFT2-2022-C02/pull/25)), donde se puede visualizar todos los respectivos `commits` de la iteración en cuestión. Estos `Pull request` siempre son aceptados por Agustín Sánchez (coordinador del grupo)

## Experiencia
En general, la experiencia entre todos ha sido muy buena. Desde el primer momento hubo muy buen feeling por parte de todos, y nos ha sido muy fácil trabajar en equipo, y nadie se ha sentido desplazado en ningún momento. 

Todos hemos respondido con las tareas que nos asignamos, realizando cada fase de la iteración por parejas, excepto la de pruebas, donde hemos participado todos. Podemos afirmar que nadie se quedaba atrás nunca, pues sí algo no entendía algún compañero le explicaba como debía hacerse,
y si alguien se atascaba, rápido otro le echaba una mano. 

Resumiendo, todos, en general, hemos sido muy participativos y no ha habido ningún problema interno, debido probablemente, al buen ambiente que se ha respirado desde un primer momento. 

# Individual
Opinión personal del laboratorio.
## Nota personal

### Agustín Sánchez Martín

El laboratorio se hace un poco tedioso, no resulta difícil si se tiene conocimiento de lo que se hace y si hay interés. Las horas necesarias para el desarrollo en comparación con otras asignaturas es muy muy alto pero a diferencia de otros, éste es uno de los más útiles, porque muestra como se debería de trabajar en el día a día de una empresa. 

Lo que me ha dado entender este laboratorio es como se deberían realizar las cosas, pero entiendo que esto es más aplicable para un proyecto que se acaba de iniciar, para proyectos que llevan años creados en los que probablemente trabajemos apagando fuegos, me cuesta ver como se puede aplicar esta metodología de trabajo. Pese a todo en cómputo global la opinión del laboratorio es positiva, aunque solo he aprendido el procedimiento, al llevar 5 años trabajando en el sector se como se debe documentar en la wiki, se como se debe realizar la gestión de ramas, como se debe hacer uso de git y maven.

Por lo tanto conforme a lo comentado anteriormente la nota que creo que merezco es entorno a `9,25`
***

### Enrique Sánchez-Migallón Ochoa
Mi opinión con respecto al laboratorio es que, a pesar de ser tedioso, laborioso y exigir una gran implicación en el proyecto en comparación a otras asignaturas, creo que en computo es una de las mejores experiencias de entre todos los laboratorios cursados. Esto es debido a que constantemente estas aprendiendo cosas que de una u otra manera, me servirán en el futuro. Cosas como: Colaborar con mis compañeros, apoyarnos donde flaqueamos y asegurarnos de que todos entendemos todo, como administrar, documentar y compartir los proyectos correctamente mediante GitHub (El cual utilizaré a partir de ahora para mis proyectos), pero sobre todo, la experiencia de haber "trabajado" en un proyecto "de la vida real" con sus pros y contras.

Destacar sobre todas las cosas, lo aprendido en cuanto al uso de Git, Maven, Jacobo y otros programas adicionales como Visual Paradigm.
En cuanto a la nota que creo que merezco, al a ver sido el Secretario del Grupo, pareja de trabajo de nuestro responsable, Agustín y haberme implicado en casi todos los procesos que ha requerido el proyecto, estando ahí en todo momento para mis compañeros, creo merecer un `8,75`.
***
### Carlos Ordoño Moraleda

Para mi, el laboratorio de la asignatura no es, en absoluto, difícil. Sin embargo, si que creo que es largo, un poco lioso y, laborioso, podría decir que uno de los mejores laboratorios cursados, quizá, reduciendo un poco más las horas de trabajo. Como todo en esta vida, se sacan las cosas con esfuerzo y con trabajo, y este laboratorio es un muy buen ejemplo, con esfuerzo todo se puede.

Tengo que destacar que yo, personalmente, he aprendido bastante con este laboratorio, y he descubierto una gran herramienta como es Git Hub, más bien, he aprendido a usarla relativamente bien, que espero que me sirva en mi día a día, de cara a mi futuro laboral. Siguiendo con los profesores de la asignatura, mi valoración es muy positiva, gran calidad humana, y en todo momento muy pendientes de todo, facilitando el trabajo y el aprendizaje. 

La nota en cuestión que creo que merezco, debe rondar el '8', principalmente porque, a pesar de haber trabajado bastante, y haber realizado todo en el margen de tiempo correspondiente, otros compañeros han llevado más la voz cantante, y han realizado un gran trabajo, más allá de las entregas, como es enseñarnos todo lo que no llegásemos a comprender.
Mencionar también el buen ambiente del grupo, y especialmente el trabajo realizado por todos, como un gran grupo que, a mi modo de ver, hemos sido; así como el trabajo del coordinador y del secretario.
***
### Daniel Machuca Archidona

Este laboratorio es un poco largo y tedioso en mi opinión, no me ha parecido nada difícil si lo llevas al día y los compañeros nos coordinamos para hacer las cosas que tocan cuando toca hacerlas. Lo malo, a mi parecer, es que se dedican demasiadas horas en hacer una simulación de como se trabajaría.

Pero gracias a este laboratorio ahora se como se deben realizar las cosas en un proyecto, como es su planificación y el orden que se deben llevar de las cosas, aunque no creo que sea tan realista como nos lo presentan. He aprendido a usar gitHub correctamente y a usarlo de manera mas eficiente. El puntuaje del laboratorio es buena, los profesores pienso que son buenos y nos han facilitado el aprendizaje en todo momento. 
En cuanto a la nota que considero que debo tener debe rondar el `8` ya que pienso que he trabajado bien, he realizado las cosas a tiempo y me he implicado en el correcto trabajo del grupo. Si es cierto que al principio no sabía muy bien qué hacer ni como hacer las cosas, pero en cuanto aprendí fue todo sobre ruedas. 
***
### Eduardo Yergas Amelkin
Personalmente he sentido que el trabajo ha llevado más tiempo de lo que pienso que un laboratorio deberia llevar,
quitándome tiempo de otras asignaturas. Ha habido ocasiones en las que estaba perdido pero gracias a mis compañeros 
he sabido como proceder y después de enterarme, el resto de iteraciones han ido mejor.

Pienso que he aportado al grupo pero que han habido otros que han aportado más. Aun así me he esforzado y he seguido el
proyecto al día como todos los del grupo.

En conclusión, creo que es una buena forma de mostrarnos cómo se organizan los equipos de proyectos e intentaré quedarme con las cosas 
que hemos aprendido como grupo además de las partes prácticas. Mi única notación es el tiempo que hay que emplear en el laboratorio
en general. Dicho todo esto creo que me debería sacar un 8.
### Laurentiu Gheorghe Zlatar

Para mí, el trabajo que hemos tenido que desarrollar a lo largo de la asignatura, no lo consideraría especialmente difícil sino, mas bien largo y laborioso. El trabajo que he tenido que ir realizando para terminar nuestro supuesto proyecto eran tareas que podían haberlas hecho cualquier persona, lo complicado ha sido la organización del equipo y el estar pendiente de cuándo subir las partes que le correspondía a cada uno.

Además al ser 6 personas y cada uno de nosotros con sus asignaturas, trabajos, etc. Nos ha resultado bastante complicado coincidir para las reuniones aún así, creo que hemos sido capaces de gestionarnos bastante bien y sacar el proyecto en adelante. Dentro del equipo nos hemos ayudado bastante, ya que había gente más acostumbrada al software utilizado y han estado pendientes del resto para que todos pudiéramos participar por igual. Cabe mencionar el trabajo realizado por las personas a las que designamos como coordinador y secretario. Con todo esto, la nota que creo que me merezco es un `8`