---
layout: page
title: 5.9. Acceso a la superclase
permalink: /clases/acceso-superclase/
nav_order: 9
has_children: true
parent: 5. Clases
grandparent: Programación
---

## 5.9. Acceso a la superclase

Para acceder a los métodos de una superclase se utiliza la palabra reservada super. Esta palabra está disponible en cualquier método, excepto en los estáticos.

super, como this, es una referencia al objeto actual. Lo que diferencia a super de this es que ejecutará las versiones de los métodos de la superclase en lugar de los de la clase actual.

Con super, además, se puede acceder a los miembros protected de la superclase, pero no a los private.

Veámoslo con un ejemplo:

```java
class Vehiculo {
   protected String marca;
   public void setMarca(String m) { marca = m; }
   public String getMarca() { return marca; }
   public void info() {
      System.out.println("Soy un vehículo de la marca " + marca);
   }
}

class Bicicleta extends Vehiculo {
   private int tamRueda;   // Tamaño de rueda
   protected String marca;
   public setMarca(String m1, String m2) {
      super.marca = m1;
      this.marca = m2;
   }
   public void setTamRueda(double t) { tamRueda = c; }
   public int getTamRueda() { return tamRueda; }
   public void info() {
      super.info();
      System.out.println("Soy una bicicleta de marca " + marca +
                         "y tamaño de rueda " + tamRueda + " pulgadas");
   }

}
```

En este código, la clase Bicicleta deriva de Vehículo, pero hemos redefinido el atributo marca y el método setMarca(). Observa como este método accede al atributo de la clase madre y de la clase actual.

Ahora invoquemos unos cuantos métodos, a ver qué pasa:

```java
Bicicleta b = new Bicicleta();
b.setMarca("BH", "Easymotion");
b.setTamRueda(28);
b.info();
```

Lo que obtendremos por la pantalla será:

```text
Soy un vehículo de marca BH.
Soy una bicicleta de marca Easymotion y de tamaño de rueda 28 pulgadas.
```

Los motivos por los que hemos obtenido esta salida por consola son estos:

* Primero, el método setMarca() estableció el valor de la marca de la superclase en "BH" y el de la clase actual en "Easymotion"
* Después, el método info() invocó en primer lugar al método info() de su superclase, que dio lugar a la primera línea ("Soy un vehículo de marca BH"), y después el método imprimió la segunda línea.

Esta misma forma de proceder puede aplicarse a los constructores. Así, si creamos un constructor para Vehículo capaz de recibir la marca, y otro para Bicicleta que reciba los nombres de las marcas de la clase madre y la suya propia, podríamos hacer esto:

```java
class Vehiculo {
   protected String marca;
   Vehiculo(String m) { marca = m; }
   ...
}

class Bicicleta {
   Bicicleta(String m1, String m2) {
      super(m1);
      this.marca = m2;
   }
   ...
}
```

Observa como el constructor de Bicicleta invoca al constructor de su clase madre con la expresión super(). En este caso, super() es un método (el constructor de la clase madre)
