---
layout: page
title: 5.8. Polimorfismo, sobreescritura, sobrecarga
permalink: /clases/polimorfismo-sobreescritura-sobrecarga/
nav_order: 8
has_children: true
parent: 5. Clases
grandparent: Programación
---

## 5.8. Polimorfismo, sobreescritura, sobrecarga
{: .no_toc }

- TOC
{:toc}

Polimorfismo, sobreescritura y sobrecarga son tres características de la programación orientada a objetos relacionadas entre sí. Ya hemos hablado de ellas en anteriores ocasiones de manera informal. Ahora las formalizamos y ampliamos en este apartado.

### 5.8.1. Más acerca del polimorfismo

El **polimorfismo** en programación orientada a objetos consiste en que un mismo elemento puede adquirir varias formas.

La manera más habitual en la que encontramos el polimorfismo es en los métodos. Pueden existir varias versiones del mismo método con distinta forma, esto es: el mismo nombre pero distintos parámetros, o distinto tipo devuelto. Por ejemplo, en el constructor de la clase Persona:

```java
public Persona();                         // Constructor sin parámetros
public Persona(String nombre);            // Constructor con 1 parámetro
public Persona(String nombre, int edad);  // Constructor con 2 parámetros
```

Este tipo de polimorfismo es resuelto por el intérprete comparando los parámetros formales con los parámetros actuales que se usan en la llamada al método, y ejecutando la versión del método que se corresponda con la llamada.

Pero hay otra forma de polimorfismo más compleja al tiempo que más potente, y es la que se refiere al polimorfismo de los objetos pertenecientes a una clase base. Veámoslo con un ejemplo.

Supón que tenemos una jerarquía de clases, como el clásico caso de la clase Vehículo de la que deriva la clase Automóvil, Motocicleta, etc. Imaginemos, además, que de la clase Automóvil derivamos la clase Todoterreno. Gráficamente lo podemos representar así:

![Más acerca del polimorfismo](../../assets/images/05_polimorfismo_jerarquia_vehiculos.jpg)

Esto, por cierto, es un **diagrama de clases**, una de esas herramientas que usan los arquitectos o analistas del software para diseñar las aplicaciones orientadas a objetos. No es nuestro propósito detenernos en esos asuntos pues, como ya hemos dicho varias veces, para comenzar a diseñar programas orientados a objetos muy complejos necesitarías aprender ingeniería del software. Pero el diagrama de clases es tan útil y tan fácil de entender que es buena idea que te familiarices con él, y resulta tan simple que no requiere mucha explicación. Cada clase es un rectángulo, y tiene dentro su nombre, sus atributos y sus métodos. Las flechas indican la herencia.

El código en Java que implementa el diagrama anterior es más o menos así:

```java
class Vehiculo {
   protected String marca;
   public void setMarca(String m) { marca = m; }
   public String getMarca() { return marca; }
}

class Automovil extends Vehiculo {
   protected double consumo;   // consumo de combustible cada 100 km
   public void setConsumo(double c) { consumo = c; }
   public double getConsumo() { return consumo; }
}

class Todoterreno extends Automovil {
   public double getConsumo() { return consumo * 1.2; }
}
```

La idea es que los vehículos de tipo Todoterreno tendrán un consumo medio cada 100 km. Cuando se comporten como automóviles convencionales (circulando por calles y carreteras), ese será su consumo. Pero cuando circulen por caminos y pistas forestales, su consumo medio habitual se verá incrementado en un 20% (ver clase Todoterreno)

Por lo tanto, los vehículos de tipo Todoterreno a veces se comportarán como un Automóvil y a veces como un Todoterreno. He aquí el polimorfismo de este ejemplo.

Podemos usar las clases anteriores de este modo:

```java
Vehiculo v1 = new Automovil();
v1.setMarca("Seat");
v1.setConsumo(4.8);   // Dará error al compilar
Automovil v2 = new Todoterreno();
v2.setMarca("Toyota");
v2.setConsumo(7.0);
System.out.println(v2.getConsumo());
```

En este ejemplo vemos varios aspectos clave del polimorfismo:

En la línea 1 asignamos un objeto Automovil a una variable (v1) de tipo Vehiculo. Como Automovil deriva de Vehículo, es posible hacerlo.

En la línea 3, sin embargo, vemos una limitación de este mecanismo: como v1 es de tipo Vehiculo, no puede resolver la llamada a setConsumo(), que es un método de Automovil. Se puede arreglar haciendo una conversión explícita:

```java
((Automovil)v1).setConsumo(4.8);
```

Esta conversión hace que, momentáneamente, v1 se comporte como un Automovil y no como un Vehiculo.

En las siguientes líneas repetimos la idea, pero asignando un Todoterreno a una variable Automovil (v2). La pregunta sería: ¿qué obtendremos en la última línea? ¿El consumo de un Automovil (7.0) o el de un Todoterreno (8.4, es decir, un 20% más que el consumo medio)?

La respuesta es 8.4. Y el motivo es que, aunque v2 es una variable de tipo Automovil, está referenciando a un objeto de tipo Todoterreno, y el método getConsumo() está sobreescrito en esta clase. Por ello, el intérprete de Java preferirá ejecutar el getConsumo() de Todoterreno.

Sin embargo, sería posible obtener el consumo de v2 comportándose como un Automóvil haciendo una conversión explícita:

```java
((Automovil)v2).getConsumo();
```

Por lo tanto, el objeto v1 puede comportarse como un Vehículo o como un Automóvil, según nos interese. Y el objeto v2 puede hacerlo como un Automóvil o como un Todoterreno. Ambos objetos están adquiriendo diferentes formas (polimorfismo) a lo largo de la aplicación.

#### Vinculación temprana y vinculación tardía

Puede que el polimorfismo de objetos te parezca un follón, y tienes razón: lo es. Pero, al mismo tiempo, resulta un mecanismo muy potente. Como todos los mecanismos potentes, es fácil que te estalle en las manos si no lo manejas con cautela.

Para tratar de clarificar la forma en la que el intérprete Java decide qué versión de cada método ejecuta en cada caso, hay que tener en cuenta los mecanismos de vinculación que utiliza y cuándo utiliza cada uno. Vincular, en este contexto, se refiere a la forma en la que Java enlaza la llamada a un método con el código concreto de dicho método.

En Java hay dos mecanismos de vinculación:

* **Vinculación temprana**. Se realiza en tiempo de compilación. Es la utilizada con los métodos "normales" y con los sobrecargados.
* **Vinculación tardía**. Se realiza en tiempo de ejecución. Es la utilizada con los métodos sobreescritos, excepto los finales.

La vinculación tardía es más lenta y puede producir efectos sorprendentes, pero también es más potente. Es la que ha funcionado en el ejemplo anterior, cuando la variable v2 de tipo Automóvil ha ejecutado un método de la subclase Todoterreno. Esto ha ocurrido porque el método en cuestión, getConsumo(), estaba sobreescrito en la subclase, y la vinculación tardía ha resuelto, en tiempo de ejecución, que la versión de getConsumo() de Todoterreno era la que correspondía al objeto.

### 5.8.2. Más acerca de la sobreescritura de métodos

La **sobreescritura** u **overriding** de métodos es fundamental en proramación orientada a objetos y, de hecho, la hemos venido practicando desde que trabajamos con herencia.

La sobreescritura nos permite modificar el comportamiento de la clase madre reescribiendo el código de uno o varios métodos de la misma en las clases derivadas. Las únicas condiciones que deben cumplir los métodos sobreescritos son:

* Conservar el mismo nombre.
* Devolver un dato del mismo tipo.
* Mantener los mismos parámetros formales.

Todo ello por pura lógica: si no, no estaríamos redefiniendo un método, sino declarando otro método diferente.

En el apartado anterior sobre sobre polimorfismo puedes ver un ejemplo complejo de sobreescritura (método getConsumo() en la clase Todoterreno)

### 5.8.3. Más acerca de la sobrecarga

La **sobrecarga** u **overloading** es, en realidad, una de las formas básicas del polimorfismo. Cuando definimos varias versiones del mismo método, con distintos parámetros y/o valores devueltos, se dice que estamos sobrecargando ese método.

Las reglas para hacer correctamente la sobrecarga de métodos son obvias:

* El método sobrecargado debe conservar el nombre pero variar la lista de parámetros formales.
* Los métodos pueden sobrecargarse en la superclase y en las subclases.
* En la sobrecarga pueden utilizarse las mismas excepciones que en el método original o añadir otras.
* En la sobrecarga también puede cambiarse el tipo de retorno o el modificador de acceso.

### 5.8.4. Conversiones entre objetos

Conversiones explícitas: he aquí otra cosa que hemos utilizado muchas veces de manera informal e intuitiva y que ha llegado el momento de formalizar. Las conversiones, seguro que lo recuerdas, pueden ser de dos tipos: implícitas o explícitas.

Las **implícitas** eran aquellas que se realizaban automáticamente. En general, en Java están prohibidas, y solo hay algunos casos en los que pueden funcionar sin provocar un error de compilación o de ejecución.

```java
byte a = 1;
int b = 2;
int x = a;   // Conversión implícita que funciona
byte y = b;   // Conversión implícita que falla (un int no “cabe” en un byte)
```

Las **explícitas** son las conversiones que el programador fuerza utilizando un *casting* o molde. En tal caso, el compilador mirará para otro lado y supondrá que sabemos lo que hacemos. Forzar una conversión puede dar lugar a efectos indeseados. Como estas conversiones dan mucho más juego, nos vamos a centrar en ellas.

#### Casting entre tipos primitivos

A lo largo del libro hemos visto muchos ejemplo de conversión de tipos explícita (casting) entre tipos primitivos, es decir, de conversión de tipos descrita por el programador. Por ejemplo:

```java
int a = (int)(Math.random()*100);
```

La única regla es: si conviertes de un tipo de más precisión a otro de menos precisión, perderás información por el camino. En el ejemplo anterior, se convierte de double a int. ¿Qué información se ha perdido? Los decimales de double, por supuesto. En este caso, era justo lo que pretendíamos.

#### Casting entre objetos

En este capítulo hemos visto (aunque quizá no te hayas percatado) otra aplicación del casting: la que se realiza entre objetos cuando tienen entre si una relación de herencia. Por ejemplo:

```java
((Automovil)v1).setConsumo(4.8);
```

En este ejemplo, v1 era un objeto de una clase llamada Vehículo, que no disponía del método setConsumo(), mientras que la clase hija Automovil sí que lo tenía. Haciendo la conversión (Automovil)v1, conseguíamos acceder al método setConsumo() desde un objeto de tipo Vehículo.

![Casting entre objetos](../../assets/images/05_casting_jerarquia_vehiculos.jpg)

El casting entre objetos sigue un par de sencillas reglas:

* Si estás usando una clase más específica (más abajo en la jerarquía) para acceder a métodos de clases superiores, no hace falta casting. A esto se le denomina **upcasting** (casting “hacia arriba”)
* Si estás usando una clase más general (más arriba en la jerarquía) para acceder a métodos de clases inferiores, sí debes hacer casting. A esto se le denomina **downcasting** (casting “hacia abajo”)

Un caso habitual de conversión de tipos entre objetos se produce en las llamadas a métodos que aceptan un objeto como parámetro. Supongamos que tenemos un método que acepta un vehículo como parámetro para hacer ciertas operaciones con él. Ese método puede declararse así:

```java
public void miMetodo(Vehiculo v)
```

En tal caso, la variable v será un Vehículo genérico (parte superior de la jerarquía), y cualquier intento de usar los métodos de Automóvil, Todoterreno o cualquier otra clase, requerirá un casting.

En cambio, el método también puede declararse así:

```java
public void miMetodo(Automovil a)
```

En este caso, podrán usarse a través del objeto a todos los métodos de Automovil y de Vehiculo sin necesidad de casting, pero los de Todoterreno sí necesitarán conversión explícita, y los de Bicicleta, simplemente, no podrán usarse.

¿Qué es mejor, entonces? ¿Usar un parámetro lo más genérico posible, como Vehículo, o uno más específico, como Automóvil? La respuesta, obviamente, depende de lo que estemos programando, pero utilizar una clase muy genérica como Vehículo proporciona al método mucha más flexibilidad, porque puede acceder a cualquier método de cualquier subclase (mediante casting), mientras que utilizar una clase más específica limita los métodos accesibles a los de la rama de la jerarquía en la que se encuentre la clase.

#### Más sobre upcasting y downcasting

Upcasting y downcasting son una parte importante de Java. Son mecanismos que nos permiten exprimir al máximo el polimorfismo. Como hemos visto, el upcasting es automático, mientras que el downcasting debe hacerse explícito.

Upcasting y downcasting NO funcionan como las conversiones entre tipos primitivos, y esto es motivo de confusión habitual entre programadores principiantes. Por ello, vamos a insistir en este importante punto planteando otro ejemplo clásico de jerarquía de clases con el que juguetearemos en las siguientes páginas:

![Más sobre upcasting y downcasting](../../assets/images/05_upcasting_downcasting.jpg)

Primero de todo, observa que, en la raíz de la jerarquía, está Object. Esta clase no suele dibujarse en los diagramas de clase, pero siempre está presente. Simplemente, si creas una clase en Java que no deriva de ninguna otra, Java supondrá que deriva de Object. Así que un Object es el bisabuelo de un gato.

Consideremos ahora este ejemplo:

```java
class Animal {
   int vida = 100;
}

class Mamifero extends Animal { }

class Gato extends Mamifero { }

class Perro extends Mammal { }

public class Prueba {
   public static void main(String[] args) {
      Gato g = new Gato();
      System.out.println(g.vida);
      Perro p = new Perro();
      System.out.println(p.vida);
   }
}
```

Cuando ejecutemos la clase Test, obtendremos 100 100 en la consola, porque tanto el perro como el gato heredan la vida de la clase Animal (su abuela).

Cuando hacemos un casting no estamos cambiando el objeto, sino solo etiquetándolo de un modo diferente. Por ejemplo, si hacemos un upcast de Gato a Animal, el objeto no deja de ser un gato. Todavía es un gato, pero será tratado temporalmente como un Animal cualquiera para acceder a los atributos y propiedades de Animal.

Aquí tenemos un ejemplo de upcasting:

```java
Gato g = new Gato();
System.out.println(g);
Mamifero m = g;              // upcasting
System.out.println(m);
```

En la pantalla obtendremos algo como esto:

```text
Gato@a90653
Gato@a90653
```

Esto demuestra que el objeto nunca ha dejado de ser un gato. Gato nació y gato morirá, aunque por el camino lo hayamos convertido temporalmente en mamífero (en realidad, nunca ha dejado de serlo). Sin embargo, un gato no puede convertirse en un perro. Ese intento de casting fallará porque no tiene sentido en el mundo real ni tampoco en nuestra jerarquía de objetos (porque consigue representar el mundo real con una aproximación bastante razonable)

El upcasting es automático en Java. No es necesario hacerlo explícito, pero puede hacerse si lo deseamos. Así:

```java
Mamifero m = (Mamifero)new Gato();
```

Esto es equivalente a:

```java
Mamifero m = new Gato();
```

Pero el downcasting sí debe hacerse explícitamente:

```java
Gato g1 = new Gato();
Animal a = g1;    //upcasting automático
Gato g2 = (Gato) a; //downcasting manual
```

¿Por qué uno es automático y el otro no? Bueno, el upcasting no puede fallar: un gato siempre es un animal, y puede ser tratado como tal. Pero el downcasting es otra historia. Los perros, como los gatos, son animales, pero un gato no puede ser convertido en perro, ni tampoco al revés. Con el downcasting hay que tener más cuidado, o Java nos tirará a la cara una excepción de conversión de objetos.

#### instanceof y getClass()

Y aquí llega nuestro aliado definitivo para ayudarnos en todo este lío: un operador llamado instanceof.

Este operador nos dice si un objeto es una instancia de una determinada clase. Devuelve true o false. Aquí lo vemos en acción:

```java
Gato g1 = new Gato();
Animal a = g1;        // upcasting a Animal
if(a instanceof Gato){ // testeamos si a es un gato
   System.out.println("¡a es un gato!");
   System.out.println("Podemos hacer downcasting con tranquilidad");
   Gato g2 = (Gato)a;
}
```

Otra cosa que debes tener en cuenta es que el downcasting no siempre es posible. Por ejemplo, si creas un objeto Mamifero no puedes hacer downcasting a Perro o Gato, porque ambos derivan de Mamifero y podría ser cualquiera de las dos cosas:

```java
Mamifero m = new Mamifero();
Gato c = (Gato)m;   // *** Error ***
```

Este código compila, pero lanzará un error de ejecución del tipo de: "java.lang.ClassCastException: Mammal cannot be cast to Cat"

La idea principal que subyace al casting es sencilla: cada cosa es lo que es. Por ejemplo, puedes preguntarte: ¿un gato es un mamífero? La respuesta es sí, así que puedes convertir un gato en un mamífero. Y si te preguntas: ¿un mamífero es un gato? La respuesta es que no, no siempre lo es. Así que no puedes convertirlo. Visto así, no es tan difícil, ¿no?

Una alternativa interesante a *instanceof* es **el método *getClass()***. Todos los objetos de java, sean del tipo que sean, poseen este método, que te devuelve un String con este formato: “class nombre.del.paquete.nombre-clase”.

Si solo quieres obtener el nombre de la clase, puedes usar ***getClass().getSimpleName()***. Por ejemplo:

```java
Mamifero m = new Mamifero();
System.out.println(m.getClass());  // Imprime “class Mamifero”
System.out.println(m.getClass().getSimpleName());   // Imprime “Mamifero”
```

Esto puede ser muy útil para escribir código condicional según el tipo concreto. de un objeto. Por ejemplo, si la variable a es un Animal pero no sabemos exactamente de qué subtipo:

```java
switch(a.getClass().getSimpleName())  {
    case "Mamifero": // Acciones para el mamífero
    case "Gato": // Acciones para el gato
    case "Perro": // Acciones para el perro
    etc.
}
```
