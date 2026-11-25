---
layout: page
title: 5.5. Herencia
permalink: /clases/herencia/
nav_order: 5
has_children: true
parent: 5. Clases
grandparent: Programación
---

## 5.5. Herencia

La **herencia** es un poderosísimo modo de reutilizar código. Cuando una clase deriva de otra ("es hija de otra", suele decirse), hereda todos sus atributos y métodos. Es decir, hereda datos y código, como en la vida real heredamos los ojos marrones o la tendencia a la calvicie.

Una clase derivada (o clase hija) puede sobreescribir (*override*, que queda más técnico) algunos atributos o métodos, y también puede sobrecargarlos, es decir, hacer nuevas versiones de un método heredado pero conservando el original. Todo ello para adaptar los métodos de su madre a sus necesidades, o para ampliarlos de algún modo.

En Java, cada clase solo puede heredar de otra. Es lo que se denomina **herencia simple**. Otros lenguajes, como C++, permiten a cada clase heredar de varias, es decir, **herencia múltiple**. La herencia múltiple es más flexible pero presenta algunos problemas serios en los que ahora no vamos a entrar.

Veamos el mecanismo de herencia con un simple ejemplo:

```java
public class FiguraGeometrica {
   String color;
   public void setColor(String s) { color = s; }
   public String getColor() { return color; }
}
```

La clase FiguraGeometrica (que ahora no es un interfaz, sino una clase cien por cien) será la base de nuestras otras clases, como estas:

```java
public class Rectangulo extends FiguraGeometrica {
   private double base, altura;
   public Rectangulo (double b, double h){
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

public class Circulo extends FiguraGeometrica {
   private double radio;
   public rectangulo (double r) {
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

Las clases rectángulo y círculo son idénticas a las del ejemplo del interfaz, salvo que ahora usan *extends* para indicar que derivan de FiguraGeometrica, en lugar de *implements*.

Esto significa que heredan todos los datos y métodos de FiguraGeometrica. En concreto, tanto rectángulo como círculo dispondrán de un atributo llamado color y de dos métodos getColor() y setColor(), tal y como están definidos en FiguraGeometrica. Por lo tanto, podemos hacer algo como esto y funcionará perfectamente:

```java
Circulo c = new Circulo(2);
Re1ctangulo r = new Rectangulo(4,7);
c.setColor("Rojo");
r.setColor("Verde");
System.out.println("El círculo es de color " + c.getColor());
System.out.println("Área del círculo " + c.area());
System.out.println("El rectángulo es de color " + r.getColor());
System.out.println("Área del rectángulo " + r.area());
```

Aunque los métodos setColor() y getColor() no están definidos en las clases círculo ni rectángulo, han sido heredados de su clase madre y pueden utilizarse como propios. Así se reutiliza el código de forma simple y elegante, sin necesidad de hacer copy-paste.

A propósito: cuando un programador se descubre a sí mismo haciendo copy-paste, debería encendérsele la luz de alarma dentro de la cabeza, porque eso significa que no está aprovechando el mecanismo de herencia de la programación orientada a objetos y que, por lo tanto, su estructura de clases está probablemente mal planteada.
