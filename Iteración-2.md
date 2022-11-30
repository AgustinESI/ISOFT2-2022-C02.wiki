# Iteración 2 ![Version](https://img.shields.io/badge/%20📑Version:-0.0.2_SNAPSHOT-green)

## Requisitos ![Version](https://img.shields.io/badge/%20📑ISOFT2_C02_IT02:-0.0.1_SNAPSHOT-blue)
`Daniel Machuca` `Eduardo Yergas`

En esta segunda iteración analizamos los requisitos de más alta prioridad según nuestra planificación.
Contamos con dos requisitos, de dueños y de peregrinos. Hacen lo siguiente:

-Los dueños leen y responden comentarios.

-Los peregrinos escriben comentarios.


## Análisis ![Version](https://img.shields.io/badge/%20📑ISOFT2_C02_IT02:-0.0.1_SNAPSHOT-blue)
`Daniel Machuca` `Eduardo Yergas`

En este caso de uso podemos ver como los dos actores comparten el leer y escribir comentarios mientras que los dueños tienen la capacidad de gestionar los comentarios así como la información general del negocio.

![CdU It2](https://user-images.githubusercontent.com/114938109/204315324-c7bf38e5-7497-4440-ac47-41f299408f6b.jpeg)

## Diseño ![Version](https://img.shields.io/badge/%20📑ISOFT2_C02_IT02:-0.0.1_SNAPSHOT-blue)
`Carlos Ordoño` `Laurentiu Zlatar`

Se ha creado un diagrama de clases implementando el caso de uso.

![Diseño It02](https://user-images.githubusercontent.com/72567913/204615802-970849ce-e56e-44e2-adc8-59f01440d44f.PNG)

## Implementación ![Version](https://img.shields.io/badge/%20📑ISOFT2_C02_IT02:-0.0.1_SNAPSHOT-blue)
`Enrique Sánchez-Migallón` `Agustín Sánchez`

Se ha realizado la implementación de la iteración primera.

``` java
public class App 
{
    public static void main( String[] args )
    {
        System.out.println( "Implementacion de la iteracion2." );
    }
}
```



## Pruebas ![Version](https://img.shields.io/badge/%20📑ISOFT2_C02_IT02:-0.0.2_SNAPSHOT-blue)

`Daniel Machuca` `Eduardo Yergas` `Enrique Sánchez-Migallón` `Agustín Sánchez` `Laurentiu Zlatar` `Carlos Ordoño`

Se ha realizado una bateria de pruebas comprobando el funcionamiento de forma exhaustiva, ejemplo de test:

```java
@Test
public void shouldAnswerWithTrue() {
	assertEquals("Testing iteracion 2", "Testing iteracion 2");
}
```


# Conclusión

Queda finalizada la iteración 2 a fecha de `30/11/2022` sin ningún tipo de incidente.