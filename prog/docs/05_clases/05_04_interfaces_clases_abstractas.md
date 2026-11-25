---
layout: page
title: 5.4. Interfaces y clases abstractas
permalink: /clases/interfaces-clases-abstractas/
nav_order: 4
has_children: true
parent: 5. Clases
grandparent: Programación
---

## 5.4. Interfaces y clases abstractas
{: .no_toc }

- TOC
{:toc}

Son parecidos pero no son iguales: dos métodos para modelar el mundo con sutiles diferencias. Estamos hablando de herramientas muy específicas para los trabajos más finos y delicados.

### 5.4.1. Interfaces

Un interfaz es una clase sin código, es decir, una clase con sus atributos y las definiciones de sus métodos, pero sin código dentro de estos.

Por ejemplo:

```java
public interface FiguraGeometrica {
   public double area();
   public double perimetro();
}
```

Un interfaz por sí mismo no sirve para nada. Su utilidad es servir de molde para formar otras clases que sí implementarán el código. Por ejemplo, estas dos:

```java
public class Rectangulo implements FiguraGeometrica {
   private double base, altura;
   public Rectangulo (double b, double h) {
      base = b;
      altura = h;
   }
   public double area() {
      return base*altura;
   }
   public double perimetro() {
      return 2*(base+altura);
   }
}

public class Circulo implements FiguraGeometrica
{
   private double radio;
   public Circulo (double r) {
      radio = r;
   }
   public double area() {
      return 3.14 * radio * radio;
   }
   public double perimetro() {
      return 2 * 3.14 * radio;
   }
}
```

Si lo observas un momento, verás que las clases rectángulo y círculo *implementan* los dos métodos del interfaz, area() y perimetro(), y cada una lo hace de un modo distinto. Podríamos añadir muchas otras clases que usarían el mismo interfaz y lo implementarían de diferentes maneras.

Cualquier persona un poco escéptica, y el escepticismo es una cualidad muy necesaria, oiga, se preguntaría en este punto: ¿y esto para qué demonios sirve?

Es una buena pregunta, y tiene una buena respuesta: sirve para forzar que todas las clases similares obedezcan a un interfaz común. Muchas veces hemos dicho que, para que la OOP funcione, las clases deben comportarse como cajas negras cuyo funcionamiento interno sea desconocido para el resto, que solo acceden a ellas a través de su interfaz. Su interfaz. Ahí lo tienes.

El interfaz no debe cambiar una vez establecido, aunque la clase se reforme por dentro de los pies a la cabeza. Es como cuando tiran uno de esos edificios antiguos en el centro de la ciudad y solo dejan en pie la fachada: las tripas del edificio cambian por completo, pero lo que se ve desde la calle permanece invariable. Los interfaces ayudan a ello: obligan a todas las clases rectángulo, círculo y cualesquiera que haya del mismo tipo a estar cortadas por el mismo patrón, y a no cambiarlo caprichosamente.

### 5.4.2. Clases y métodos abstractos y finales

#### Clases y métodos abstractos

Las clases abstractas son clases genéricas. Esto quiere decir que no pueden instanciarse, es decir, no pueden crearse objetos de esa clase. Se usan únicamente para crear clases derivadas a partir de ellas.

Por ejemplo, Vehículo puede ser una clase abstracta en una jerarquía de clases. De ella pueden derivar clases más concretas como Motocicleta, Furgoneta o Camión, y de estas últimas sí que se instanciarán los objetos. Pero no tiene sentido crear objetos de tipo Vehículo, puesto que faltarán detalles importantes en su implementación debido, precisamente, a que es una clase genérica.

Las clases abstractas se usan, por lo tanto, para representar correctamente jerarquías entre objetos del mundo real, y permiten reutilizar gran cantidad de código de forma comprensible.

Las características de una clase abstracta son:

* No puede instanciarse.
* Puede tener métodos abstractos y no abstractos.
  * Los métodos no abstractos son heredados por las clases hijas como en cualquier otra herencia. Estas pueden o no redefinirlos.
  * Los métodos abstractos deben ser implementados forzosamente por las clases hijas, a menos que sean también clases abstractas y los sigan declarando como abstractos.
* Si una clase tiene algún método abstracto, entonces la clase también tiene que ser abstracta.
* Los métodos abstractos no pueden ser static.

La declaración de una clase o un método abstractos se hace anteponiendo el modificador abstract a la misma. Por ejemplo:

```java
public abstract class Vehiculo {
   private int peso;
   public void setPeso(int p) { peso = p; }      // Método convencional
   public abstract int getVelocidadMaxima();     // Método abstracto.
                                                 // No se implementa aquí.
}
```

#### Objetos, clases y métodos finales

Un objeto final hace que sea imposible que otro objeto tenga la misma referencia. Por ejemplo, si compilamos este código obtendremos un error en la tercera línea:

```java
final Persona p1 = new Persona();
Persona p2;
p2 = p1;
```

Recuerda que hemos usado la palabra final aplicada a variables de tipos primitivos para declararlas como constantes. Más o menos así:

```java
final int PI = 3.141592;
```

Esto hace que la variable PI no pueda volver a asignarse a lo largo de su vida en el programa.

Pues bien, con los objetos finales ocurre algo parecido pero de forma aún más estricta, puesto que ni siquiera pueden ser asignados a otros objetos. Esto ocurre para impedir que el objeto original (p1 en el ejemplo anterior) pueda ser modificado mediante el segundo objeto (p2)

Los objetos finales se usan con propósitos de seguridad (para prevenir modificaciones accidentales en el estado de un objeto) y por eficiencia (al existir una sola instancia de ese objeto, el optimizador de la JVM lo colocará en la memoria RAM y el acceso al mismo será ḿuy rápido)

Los métodos finales son aquellos que no van a modificarse nunca. Es decir, si otra clase los hereda, no podrá modificarlos. Esto se utiliza en aquellos métodos cuyo comportamiento no debería ser alterado por ninguna de las clases desdendientes, normalmente por motivos de seguridad y/o de eficiencia. Así prevenimos que una mala práctica de programación pueda hacer que nuestro código deje de funcionar correctamente.

Por último, las clases finales son aquellas que no pueden tener descendencia. Esto tiene importancia en la eficiencia y en la seguridad de nuestra estructura de clases. Por ejemplo, java.lang.System es una clase final.

### 5.4.3. Diferencia entre interfaces y clases abstractas

Decíamos al principio de este apartado que los interfaces y las clases abstractas son similares pero no completamente iguales. Ambos sirven para forzar un interfaz común a todas las clases que heredan de ella (en el caso de las clases abstractas) o que lo implementan (en el caso de los interfaces). ¿Cuándo debemos usar uno u otro?

Las clases abstractas son clases, aunque no puedan instanciarse. Pueden contener código en varios de sus métodos, y los interfaces no (y ahí está la primera gran diferencia). Cualquiera que herede de ellas debe implementar los métodos forzosamente, pero no solo eso, sino que cualquiera que herede de ellas debe ser un hijo natural. Es decir, si Vehiculo es una clase abstracta, todas las clases que deriven de ella *tienen* que ser vehículos.

Esto con los interfaces no ocurre, y es la gran (y sutil) diferencia entre unos y otros. Un interfaz solo define un conjunto de métodos comunes que luego pueden ser implementados por una gran variedad de clases, que pueden tener mucho o poco que ver entre sí. Un ejemplo clásico es el interfaz Drawable (“dibujable”). Proporciona un método draw() que hace que el objeto se represente gráficamente en la pantalla. Un interfaz como Drawable puede aplicarse a muchas familias de clases: figuras geométricas, vehículos, vegetales, personas, etc. Una figura geométrica y un vehículo no tienen nada que ver: difícilmente podríamos imaginar una estructura de clases en las que unas acaben derivando de otras. Y, sin embargo, todas ellas pueden implementar el interfaz Drawable.

Existen otras diferencias aún más sutiles, desde luego. Por ejemplo, como una clase puede implementar varios interfaces a la vez, supone una especie de herencia múltiple camuflada (ya que, recuerda, en Java no está permitida la herencia múltiple). Pero estas cuestiones son demasiado sutiles para un libro que se titula como este. Todo llegará a su debido tiempo, y con lo que hemos hablado aquí ya puedes hacer muchas, muchísimas cosas.
