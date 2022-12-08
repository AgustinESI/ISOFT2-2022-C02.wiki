
# Introducción

Siguiendo los modelos ISO identificaremos las características del modelo aplicadas para una mejora de la calidad de nuestro producto.

![smq](https://user-images.githubusercontent.com/115093834/206419624-2ce2a36d-2022-4ac6-b906-4f9e605629c5.png)

# Usabilidad

La usabilidad es una de las características importantes en el proyecto, ya que nuestros clientes tienen que poder hacer un buen uso de la aplicación, sin muchas dificultades. Nuestra aplicación deberá tener interfaces accesibles, es decir, un buen desarrollo de interfaces hará que el usuario se sienta más cómodo a la hora de utilizar el sistema usando diferentes tipos de estándares de diseño. Para facilitar el uso del sistema, también construiremos interfaces consistentes, diálogos uniformes, haciendo así que las opciones y la funcionalidad del sistema sea accesible para el usuario.

# Seguridad

Consideramos importante entre las características de calidad del producto software la Seguridad.  La veracidad e integridad de los usuarios debería ser comprobada o autenticada para evitar problemas futuros, así como la privacidad/confidencialidad de la información que se maneja. Algunas posibles características serian:
* `Confidencialidad`: Rasgo de la aplicación en el que debemos proteger una serie de datos personales de nuestros clientes antes posibles amenazas indeseadas.
  *  También debemos tener en cuenta que los usuarios solo puedan acceder a su rol, permitiendo así que no realice acciones fuera de estos. Esto podrá evitarse creando una ventana de login que permita identificarte según el rol en el que hayas sido asignado previamente mediante el registro en la base de datos con un nombre de usuario, un tipo de usuario donde se le es asignado el rol correspondiente, además de una contraseña y un Username para un logeo fácil a la aplicación. También se podrá usar el encriptado o cifrado de datos para evitar algún tipo de ataque malicioso para obtener datos.

# Capacidad de uso

Entre algunas características de la capacidad de uso podemos encontrar la adecuación funcional, es decir, las funciones de esta deben cumplir las necesidades del cliente en cuestión. Debe tener la capacidad de ser usado. 
* `Fiabilidad`: Debemos asegurar que las funciones requeridas por el usuario se van a desarrollar de una forma adecuada en el periodo de tiempo dado/calculado. Se implementará un sistema de tolerancia de fallos haciendo así que el sistema sea capaz de realizar un funcionamiento “normal” a pesar de algunos fallos que se puedan ir dando.
* `Disponibilidad`: Los recursos serán accesibles y estarán operativos en todo momento que se les requiera. Las implementaciones de esto se pueden realizar manteniendo un análisis y revisión continua (semanal/mensual) del sistema, incorporando las características que sean necesarias para aportar la calidad suficiente al proyecto, ir realizando pruebas específicas para comprobar la calidad del sistema y encontrando y detectando posibles fallos en el mismo.


