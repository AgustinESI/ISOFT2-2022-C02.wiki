# Iteración 1 ![Version](https://img.shields.io/badge/%20📑Version:-0.0.1_SNAPSHOT-green)

## Requisitos ![Version](https://img.shields.io/badge/%20📑ISOFT2_C02_IT01:-0.0.1_SNAPSHOT-blue)

`Laurentiu Zlatar` `Carlos Ordoño`

En la primera iteración comenzaremos analizando nuestros requisitos de más alta prioridad.
 
Todos ellos son requisitos que pertenecen a los **dueños del negocio**, estos deben:

- Añadir negocios
- Editar negocios
- Borrar negocios
- Mostrar información sobre sus negocios

##  Análisis ![Version](https://img.shields.io/badge/%20📑ISOFT2_C02_IT01:-0.0.1_SNAPSHOT-blue)

`Laurentiu Zlatar` `Carlos Ordoño`

Todos los requisitos obtenidos en la fase anterior hemos considerado que formaran parte de un único caso de uso, _GestionarInfoNegocio_

### Diagrama de casos de uso
![image](https://user-images.githubusercontent.com/114733463/202502774-97a42822-b141-4c8f-b21d-2723bee0092f.png)

##  Diseño ![Version](https://img.shields.io/badge/%20📑ISOFT2_C02_IT01:-0.0.1_SNAPSHOT-blue)

`Enrique Sánchez-Migallón` `Agustín Sánchez`

Se ha creado un diagrama de clases implementando el caso de uso.

### Diagrama de clases 
![Diagrama diseño it1](https://user-images.githubusercontent.com/72565772/204143730-7dd7a91c-b816-4ac2-a223-b191997217db.PNG)

##  Implementación ![Version](https://img.shields.io/badge/%20📑ISOFT2_C02_IT01:-0.0.1_SNAPSHOT-blue)

`Daniel Machuca` `Eduardo Yergas`

Se ha realizado la implementación de la iteración primera.

```java
package ISOFT2.ISOFT2_C02;

public class Iteracion1 
{
    public static void main( String[] args )
    {
        System.out.println( "Iteracion 1" );
    }
}
```


## Pruebas ![Version](https://img.shields.io/badge/%20📑ISOFT2_C02_IT01:-0.0.1_SNAPSHOT-blue)

`Daniel Machuca` `Eduardo Yergas` `Enrique Sánchez-Migallón` `Agustín Sánchez` `Laurentiu Zlatar` `Carlos Ordoño`

Se ha realizado una bateria de pruebas comprobando el funcionamiento de forma exhaustiva, ejemplo de test:

```java
@Test
public void shouldAnswerWithTrue() {
	assertEquals("Testing iteracion 1", "Testing iteracion 1");
}
```


## Conclusión

Durante el desarrollo nos ha surgido un [incidente](https://github.com/AgustinESI/ISOFT2-2022-C02/wiki/3.-Planificaci%C3%B3n-del-PUD#1%C2%BA-incidente).
Queda finalizada la iteración 1 a fecha de `27/11/2022`.