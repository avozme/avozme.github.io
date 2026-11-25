---
layout: page
title: 7.3. Enumeraciones (enum)
permalink: /programacion-avanzada/enumeraciones-enum/
nav_order: 3
has_children: true
parent: 7. Programación avanzada
grandparent: Programación
---

## 7.3. Enumeraciones (enum)
{: .no_toc }

- TOC
{:toc}

### 7.3.1. Qué es un enum

Un enum es un tipo especial de clase de Java que permite definir una serie de valores predeterminados. Esos serán los únicos valores que podrá tomar un objeto declarado como de tipo enum.

Veámoslo con un ejemplo, que siempre se entiende mejor:

```java
public enum Dia {
   LUNES, MARTES, MIERCOLES, JUEVES, VIERNES, SABADO, DOMINGO
}
```

Si declaramos una variable de tipo Dia, esta solo podrá tomar uno de los siete valores definidos en el enum Dia:

```java
Dia hoy = Dia.LUNES;   // O cualquier otro valor
System.out.println(hoy); // Imprime LUNES
switch (hoy) {    // Se puede usar en condicionales
   case LUNES:  ...;
   case MARTES: ...;
   etc.
}
```

### 7.3.2. Asociar datos de otro tipo al enum

Los valores de enum pueden asociarse a un o varios datos de otro tipo. Por ejemplo, aquí vamos a asociar a cada día de la semana un número entero. En este caso, es obligatorio crear un atributo de tipo int y proporcionar un constructor al enum para asignar ese valor entero:

```java
public enum Dia {
    LUNES(1), MARTES(2), MIERCOLES(3), JUEVES(4),
    VIERNES(5), SABADO(6), DOMINGO(7);

    private int numero;

    Dia(int numero) {
        this.numero = numero;
    }

    public int getNumero() {
        return numero;
    }
}
```

De este modo, si asignamos a una variable Dia hoy = Dia.LUNES, en realidad estaremos llamando al constructor del enum con el valor 1, que es el que se ha asociado a LUNES.

### 7.3.3. Métodos estáticos predefinidos

Los enum tienen varios métodos estáticos predefinidos que pueden resultar muy útiles. Estos son algunos de ellos:

* values(): devuelve un array con todos los valores del enum. Este array puede recorrerse con un foreach.
* ordinal(): devuelve la posición de un valor del enum (la primera posición es 0).
* toString(): devuelve el valor de un enum convertido en un String de caracteres.
* valueOf(): devuelve el valor asociado a un elemento cuyo nombre se facilita como un String.

En el siguiente código puedes ver un ejemplo de uso de cada uno de estos métodos a partir del enum Dia del ejemplo anterior:

```java
public class Main {
    public static void main(String[] args) {

        // Usaremos values() para recorrer todos los valores del enum
        for (Dia d : Dia.values()) {
            System.out.println(d + " -> número: " + d.getNumero());
        }

        // Usaremos ordinal() para obtener una posición del enum
        Dia hoy = Dia.MIERCOLES;
        System.out.println(hoy + " está en la posición: " + hoy.ordinal());

        // Usaremos toString() para obtener la representación en String
        // de uno de los días
        System.out.println("El día como String: " + hoy.toString());

        // Usaremos valueOf() para obtener el valor de uno de los días
        // pasado como un String
        Dia diaConvertido = Dia.valueOf("VIERNES");
        System.out.println("String 'VIERNES' convertido a enum: " + diaConvertido);
        }
    }
}
```

### 7.3.4. Ventajas de los enum

Definir un enum en lugar de usar un tipo de datos más genérico en situaciones donde una variable solo puede tomar un conjunto limitado de valores nunca es obligatorio, pero sí que tiene ciertas ventajas:

* Es más seguro que usar valores abiertos. La posibilidad de un error del programador se reduce, y los errores se detectan en tiempo de compilación, que siempre es menos costoso de resolver que en tiempo de ejecución.
* El código resultante suele ser más limpio y fácil de leer, sobre todo en condicionales de tipo if o switch
