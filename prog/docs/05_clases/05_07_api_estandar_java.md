---
layout: page
title: 5.7. El API estándar de Java
permalink: /clases/api-estandar-java/
nav_order: 7
has_children: true
parent: 5. Clases
grandparent: Programación
---

## 5.7. El API estándar de Java
{: .no_toc }

- TOC
{:toc}

El término API (Application Program Interface) se refiere a cualquier biblioteca de clases (o de funciones, en programación estructurada clásica) que ejerza de intermediario entre nuestros programas y algún otro sistema. Este otro sistema puede ser cualquier cosa: el sistema operativo, un gestor de bases de datos, otra aplicación o la máquina virtual de Java. Por eso un API puede ser casi cualquier cosa.

Cuando hablamos del **API estándar de Java** nos referimos a la **biblioteca de clases que constituyen el JDK** de Java y que tenemos a nuestra disposición para usarlas en todas nuestras aplicaciones.

El API de Java es extensísimo. **Ningún programador lo conoce en su totalidad, ni le hace falta**. Tampoco es nuestra intención hacer aquí ni siquiera un resumen del mismo. Para eso ya están los manuales de referencia y el sitio web de Oracle.

Entonces, ¿cómo podemos usar el API de Java, si no conocemos su alcance ni cómo funcionan sus clases? Muy sencillo: usando nuestras dotes detectivescas. Te lo muestro con un ejemplo.

### 5.7.1. Un ejemplo de uso del API de Java: fechas y horas

Supón que estás desarrollando una aplicación en la que necesitas trabajar con fechas y horas (algo bastante habitual, por otra parte). Parece lógico imaginar que el API de Java debe incluir alguna clase para trabajar con estos elementos tan frecuentes.

Una breve búsqueda por Internet (o un prompt pertinente para una IA) nos revelará que existen varias clases en el paquete java.time como LocalDate o LocalDateTime, además de algunas clases más antiguas y difíciles de usar que solo se conservan por compatibilidad hacia atrás (como Date, Calendar, etc.).

Lo siguiente debería ser ir a la web de Oracle y revisar la referencia de las clases de java.time. O, de nuevo, utilizar **un prompt pertinente para una IA**, es decir, un prompt que nos ayude a aprender, no que resuelva nuestros problemas. Por ejemplo, este prompt:

*“Quiero aprender a manejar fechas y horas en Java moderno, pero soy principiante. Explícame los conceptos paso a paso, empezando desde lo básico. Hazme pequeñas preguntas o ejercicios para comprobar que he entendido cada concepto antes de continuar. Usa ejemplos de código sencillos y claros, y explícame cada línea importante. Si cometo errores, corrígeme y explícame en qué he fallado de forma comprensible”.*

Si hacemos esto, pronto aprenderemos que existen varias clases muy útiles, como:

* **LocalDate**: representa una fecha sin hora (año, mes y día).
* **LocalTime**: representa una hora sin fecha (hora, minuto, segundo, nanosegundo).
* **LocalDateTime**: combina fecha y hora, pero sin zona horaria.
* **ZonedDateTime**: representa fecha y hora con zona horaria.
* **Instant**: representa un instante concreto en el tiempo.

Por lo tanto, parece claro que LocalDateTime o ZonedDateTime serán normalmente las clases que nos resultarán más útiles para trabajar con fechas y horas completas.

Por ejemplo, podemos obtener la fecha y hora actual del sistema de esta forma tan sencilla:

```java
import java.time.LocalDateTime;

public class Ejemplo {
    public static void main(String[] args) {
        LocalDateTime ahora = LocalDateTime.now();

        int dia = ahora.getDayOfMonth();
        int mes = ahora.getMonthValue();
        int ano = ahora.getYear();
        int hora = ahora.getHour();
        int minuto = ahora.getMinute();
        int segundo = ahora.getSecond();

        System.out.println("Fecha y hora actual: "
            + dia + "/" + mes + "/" + ano + " - "
            + hora + ":" + minuto + ":" + segundo);
    }
}
```

Si necesitamos trabajar con zonas horarias (por ejemplo, para aplicaciones internacionales), podemos usar ZonedDateTime:

```java
import java.time.ZonedDateTime;
ZonedDateTime ahora = ZonedDateTime.now();
```

En conclusión, con solo unos minutos de investigación estaremos haciendo uso de una API moderna y útil que un poco antes no conocíamos en absoluto.

Por eso hemos empezado esta sección afirmando que **ningún programador necesita conocer toda la biblioteca de Java** (suponiendo que ello fuera posible), ni de ningún otro lenguaje de programación. Lo que todos los programadores deben poseer es la habilidad de buscar información pertinente cuando la necesiten, algo que se ha vuelto mucho más sencillo desde que tenemos a la IA para que ejerza de profesor particular.
