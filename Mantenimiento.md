Página relacionada con el mantenimiento del sistema.

## Código

Añadidas las dependencias
* **Pmd**, escanea el código fuente Java y localiza posibles problemas potenciales.
* **Findbugs**, busca bugs en programas java, basado en el concepto de anti patrones que normalmente conducen a errores.
* **Checkstyle**, plugin encargado de generar un informe sobre la adherencia a un estilo de codificación preestablecido al que se deben adherir todos los desarrolladores.
* **JXR**, es un plugin que genera referencias cursadas entre las fuentes de un proyecto. Es usado por otros plugins como PMD para enlazar la detección de bugs y línea de código.
* **JavaDoc**, Genera la documentación html del código basado en la herramienta Javadoc de Java.

## Plan de mantenimiento

### Mantenimiento Perfectivo
`Enrique Sánchez-Migallón` `Agustín Sánchez`

El objetivo principal que tendremos en relación al mantenimiento es la de dar un lavado de cara a la aplicación y aumento de trazabilidad del sistema.
También se pretende mejorar la seguridad poniendo desbloqueo con huella dactilar para así poder limitar el acceso de personas ajenas al sistema.

<p align="center">
<img src="https://user-images.githubusercontent.com/73068658/207736840-e8b78ceb-bdeb-4e0b-bd28-86cb9c8201ee.png" width="746" height="480"/>
</p>

En relación al tiempo es reducido ya que los cambios son prácticamente visuales y para la detección de huella dactilar se utilizará una librería proporcionada directamente por `Google`, en cuanto al coste será acorde al sueldo de los trabajadores y las horas empleadas para la realización de los cambios.

Estos cambios tendrán un nivel de prioridad 3 (Media) acorde a como se definieron en los [casos de uso](https://github.com/AgustinESI/ISOFT2-2022-C02/wiki/4.-Casos-de-uso), ya que no es estrictamente necesario pero si que se agradece un cambio visual y una accesibilidad más rápida y segura al sistema.

Mejora de estadísticas de la aplicación a nivel interno, tras una conversación con todo el grupo de trabajo, se ha decidido aumentar la trazabilidad del sistema, para facilitar la detección de errores, controlando las funciones del sistema con excepciones y almacenarlas en nuestro sistema.
El nivel de prioridad de esta nueva funcionalidad es de 1 (Muy Alta) acorde a como se definieron en los [casos de uso](https://github.com/AgustinESI/ISOFT2-2022-C02/wiki/4.-Casos-de-uso), 


``` java
public static void main(String[] args) {
		
	try {
		System.out.println("iteración 5.");
	} catch (RuntimeException e) {
		ErrorService.save(e);
	}
}
```
### Mantenimiento Correctivo

`Daniel Machuca` `Eduardo Yergas`

Por otro lado nos hemos dado cuenta que se puede corregir algunos de los métodos unificando algunos ya que hay código duplicado y otros tienen un funcionamiento errónea, la prioridad asignada es de 1 (Muy alta), el precio estará definido en función de las horas necesarias para el desarrollo e implementación.

Por otro lado se procede a incrementar la versión de `JUnit` ya que desde la versión `4.13` hacía abajo existe una [vulnerabilidad](https://nvd.nist.gov/vuln/detail/cve-2020-15250)

``` xml
<!-- https://mvnrepository.com/artifact/junit/junit -->
<dependency>
    <groupId>junit</groupId>
    <artifactId>junit</artifactId>
    <version>4.13.2</version>
    <scope>test</scope>
</dependency>
```

### Mantenimiento adaptativo

`Daniel Machuca` `Eduardo Yergas`


<p align="center">
<img src="https://upload.wikimedia.org/wikipedia/commons/9/9a/Flag_of_Spain.svg" width="50" height="25"/>
<img src="https://upload.wikimedia.org/wikipedia/commons/a/ae/Flag_of_the_United_Kingdom.svg" width="50" height="25"/>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/c/ce/Flag_of_Catalonia.svg/1920px-Flag_of_Catalonia.svg.png" width="50" height="25"/>
<img src="https://raw.githubusercontent.com/csmoore/country-flag-icons/8f7c50904bb7080b8aef99c3fa836305117bcbc1/country-flags-4x3-svg/fr.svg" width="50" height="25"/>
<img src="https://upload.wikimedia.org/wikipedia/commons/b/ba/Flag_of_Germany.svg" width="50" height="25"/>
<img src="https://upload.wikimedia.org/wikipedia/commons/2/2d/Flag_of_the_Basque_Country.svg" width="50" height="25"/>
</p>


En el apartado adaptativo se ha decidido que la interfaz se adaptará los idiomas:
* Español.
* Inglés. 
* Catalán.
* Francés.
* Alemán.
* Euskera.

El motivo de este cambio es para aumentar el alcance de los clientes a los que podemos llegar facilitando el uso del sistema a personas del extranjero.
El coste es alto, ya que dependeremos de expertos para la ayuda en la traducción de todos los textos pero pronto se reflejarán beneficios ya que habrá más personas utilizando la aplicación. El nivel de prioridad designado es de 1 (Muy alta).



### Mantenimiento preventivo

`Laurentiu Zlatar` `Carlos Ordoño`

Con respecto al mantenimiento preventivo se harán cambios relativos a la trazabilidad del código, haciendo que sea más legible añadiendo comentarios para explicar métodos y clases 

``` java
/**
 * Clase de autenticación
 * @author Carlos Ordoño
 * @version 1.0.1
 *
 */
public class App {

	@Autowired
	AutenticationService service.
	
	/**
	 * Nombre 
	 * @param name
	 * @param password
	 * @return
	 */
	public boolean autentication(String name, String password) {
		
		try {
			//  Metodo de autenticación, devuelve booleano si el login es correcto
			return service.autenticate(name, password)
		} catch (RuntimeException e) {
			ErrorService.save(e);
		}
	}
}
```

La prioridad asignada a este desarrollo es de 4 (Baja).