---
layout: page
title: 7.8. Ejercicios propuestos
permalink: /programacion-avanzada/ejercicios/
nav_order: 8
has_children: true
parent: 7. Programación avanzada
grandparent: Programación
---

## 7.8. Ejercicios propuestos

### BLOQUE I: Repaso de clases

#### 1. Empleados

Crea una **clase abstracta** Empleado con los atributos *nombre* y *sueldoBase* y los getters y setters correspondientes. Añade un **método abstracto** llamado *getSueldo()*.

Crea luego estas subclases que hereden de Empleado e implementen el método getSueldo():

* Clase Encargado. Los encargados cobran un 150% del sueldoBase.
* Clase Programador. Los programadores cobran un 110% más del sueldoBase.
* Clase Ordenanza. Los ordenanzas cobran exactamente el sueldoBase.
* Clase ProgramadorJunior. Esta hereda de Programador. Un programador junior cobra el 80% del sueldoBase.

Escribe luego un programa de ejemplo que pruebe todas estas clases. Asegúrate de que no puedes instanciar objetos de la clase Empleado.

#### 2. Animales

Escribe tres clases, Perro, Gato y Caballo, que hereden de la clase abstracta llamada Animal.  
La clase Animal tendrá tres atributos: **nombre** (String), **edad** (int) y **vidas** (int), con sus getters y sus setters, además de un constructor. El atributo vidas solo puede valor 0 o 1.

Añadiremos un método *morir()*, que establcerá vidas = 0, y otro *resucitar()*, que pondrá vidas = 1.

* La clase Perro añadirá el método *ladrar()*, que imprimirá en la consola “guau, guau”.
* La clase Caballo añadirá el método *relinchar()*, que imprimirá por la consola “hi-hi-hi”.
* La clase Gato añadirá el método *maullar()*, que imprimirá en la consola “miau, miau” y, además, sobreescribirá el método constructor para que el atributo **vidas** valga 7. También sobreescribirá el método *morir()*, que restará una vida, y *resucitar()*, que solo actuará si vidas = 0, en cuyo caso podrá vidas = 7 otra vez.

Agrega un método *toString()* a cada clase que genere un String con el tipo de animal que es y el número de vidas que le quedan (si es un gato) o si está vivo o muerto (para cualquier otro tipo de animal)

Luego crea un método main() en una clase de prueba que cree un ArrayList de animales. Asigna a cada posición del array unos cuantos animales (perros, gatos y caballos) al azar.  
Después, haz que main() muestre la información de cada animal (nombre, edad, vidas, etc) y que cada animal haga su ruido (ladrar, maullar, etc)

#### 3. Calculadora

Utiliza wrappers para escribir una clase que lea por teclado dos números y muestre la suma, la multiplicación, la división y el módulo. En el caso de que el segundo número sea 0, habrá que manejar la excepción aritmética.

#### 4. Formas

Implementa una jerarquía de clases constituida por una clase Forma (abstracta) de la que hereden Circulo, Cuadrado, Triangulo y Rombo.

La clase Forma tendrá un método abstracto toString() y otro identidad(), que mostrará un identificador interno del objeto. Este identificador será un String que contendrá el tipo de figura de que se trata seguido de un contador de figuras (por ejemplo: “Círculo-1” sería el identificador de un círculo que, además, fue la primera figura en crearse; “Triángulo-2” sería el de un triángulo que haya sido la segunda figura en crearse, etc).

Todas las heredarán de Forma e implementarán el método abstracto toString(). El método identidad() no hace falta sobreescribirlo, sino que puedes implementarlo en la clase Forma.

Después, prueba la jerarquía con este código, pero, cuidado, contiene varios errores. Arréglalo para que funcione.

```java
class TestForma {
    public static void main(String[] args) {
        Forma f = new Circulo();
        f.indentidad();
        Circulo c = new Circulo();
        ((Forma) c).identidad();
        ((Circulo) f).identidad();
        Forma f2 = new Forma();
        f2.identidad();
        (Forma)f.identidad();
    }
}
```

#### 5. Vehículos

Vamos a diseñar un sistema para gestionar distintos tipos de vehículos. Incluirá una clase base general, clases derivadas, una clase abstracta para comportamientos comunes a los vehículos y una interfaz para acciones específicas de los vehículos.

* **Clases abstractas**:
  * Crea una clase abstracta *Vehiculo* que sirva como base para los diferentes tipos de vehículos. Sus atributos serán *marca,* *modelo y cantidadCombustible* con sus getters y setters*.*
  * Añade un atributo *consumo*, pero *getConsumo() y setConsumo()* serán métodos abstractos.
  * Implementa el método *toString()*.
* **Herencia**:
  * Crea tres clases derivadas de Vehiculo: Coche, Camion y Bicicleta.
  * La clase *Camion* tendrá un atributo booleano llamado *carga*.
  * Implementa los métodos *getConsumo()* y *setConsumo()* en todas las clases.
  * Ten en cuenta que, si un camión está cargado (carga = true), *getConsumo()* devolverá un 50% más del valor normal del consumo.
  * La bicicleta siempre devuelve un consumo 0, sea cual sea el valor del atributo. Su *cantidadCombustible* también será siempre 0.
* **Interfaz**:
  * Crear una interfaz *Conducible* con el método *conducir()*, que recibirá un parámetro con el número de kilómetros que un vehículo ha sido conducido.
  * Implementa la interfaz *Conducible* en las clases *Coche y Camión* (no en *Bicicleta*). El método *conducir()* disminuirá la cantidad de combustible disponible en el vehículo.
* **Programa de prueba**:
  * Crea un programa para probar las clases anteriores. El programa creará vehículos de todos los tipos y comprobará que los métodos funcionan como se espera.

### BLOQUE II: Enumerados

#### 6. Meses del año

Crea un enum llamado Mes que contenga todos los meses del año (ENERO, FEBRERO, …, DICIEMBRE).

Programa luego un main que imprima todos los meses usando un bucle de tipo *foreach*. Recuerda que todos los enums tienen un método estático llamado *values()* que devuelve un array con todos los valores del enum.

#### 7. Tipos de café

Crea un enum llamado Cafe con los siguientes valores: EXPRESSO, LATTE, CAPUCCINO, AMERICANO.

Cada café debe tener asociado un atributo *precio* (de tipo *double*), que es el precio de 1 kg de ese tipo de café. Agrega al enum un método *getPrecio()* que devuelva el precio.

Luego, programa un main que pida al usuario que elija un tipo de café y que imprima su precio.

#### 8. Baraja de póker

Crea un enum llamado Palo con los valores CORAZONES, DIAMANTES, TREBOLES, PICAS.

Crea otro enum llamado Valor con valores del UNO, DOS, TRES... hasta DIEZ y las figuras J, Q, K (o JACK, QUEEN y KING).

Crea una clase Carta que tenga dos atributos: uno de tipo Palo y otro de tipo Valor.

Por último, en el main genera una baraja de 40 cartas (con todas las combinaciones de Palo y Valor) y muestra todas las cartas. Mezcla las cartas aleatoriamente (“barajar” las cartas) y luego vuelve a mostrarlas.

### BLOQUE III: Expresiones lambda y Streams

#### 9. Calculadora funcional

Crea una interfaz funcional (@FunctionalInterface) llamada Operacion con un método:  
`double calcular(double a, double b)`

Escribe luego una implementación de las operaciones suma, resta, multiplicación y división usando estos 3 mecanismos:

a) CLASES TRADICIONALES. Necesitarás una clase Suma, otra Resta, otra Multiplicación y otra División, y además un main() que las pruebe todas.

b) CLASES ANÓNIMAS. En este caso, debes implementar las cuatro operaciones como clases anónimas.

c) expresiones lambda. Será como la solución anterior, pero hiperresumida.

#### 10. Formateador de strings

Java tiene muchas interfaces funcionales predefinidas en el paquete *java.util.function*.

Por ejemplo, una de ellas es *Function\<T, R>*, que transforma un objeto de tipo T en un objeto de tipo R y lo devuelve.

Vamos a utilizar ese interfaz funcional en su versión *Function\<String, String>*, es decir, vamos a implementarlo de manera que reciba un String y devuelva otro String.

Utilízalo para crear expresiones lambda que:

* Conviertan un texto a mayúsculas.
* Eliminen los espacios en blanco de un texto.
* Le den la vuelta a la cadena (reversa).
11. **Filtrado de nombres**: Dada una lista de nombres (List\<String>), obtén una nueva lista que solo contenga los nombres que empiecen por "A" y tengan más de 3 letras.

Utiliza expresiones lambda con streams para resolverlo. No dudes en revisar la lista de métodos de streams y los ejemplos que tienes en las diapositivas y en los apuntes.

Piensa también en cómo lo resolverías sin lambdas. ¿Qué solución te parece más simple?

12. **Lista de cuadrados**: A partir de una lista de números enteros, genera con streams y expresiones lambda una nueva lista que contenga el cuadrado de cada número, pero solo de aquellos que sean impares.

Intenta resolverlo también de la forma tradicional (creando un ArrayList, recorriéndolo con un for, usando un if dentro del bucle, etc.).

13. **Buscador de palabras**: Escribe un programa que pida al usuario una frase, la convierta en una lista de palabras y cuente cuántas palabras tienen una longitud superior a 5 caracteres. Hazlo todo empleando streams y expresiones lambda.
14. **Optimización de Persona**. Tenemos el siguiente código de la clase Persona:

```java
import java.time.LocalDate;

public class Persona {
    private String nombre;
    private String dni;
    private String email;
    private LocalDate fechaNacimiento;
    private boolean casada;
    private Direccion direccionPostal;

    class Direccion {
        String localidad;
        String provincia;
        String codigoPostal;
        String direccion;

        public Direccion(String localidad,
                String provincia,
                String codigoPostal,
                String direccion) {

            this.localidad = localidad;
            this.provincia = provincia;
            this.codigoPostal = codigoPostal;
            this.direccion = direccion;
        }

        public String getLocalidad() {
            return localidad;
        }

        public String getProvincia() {
            return provincia;
        }

        public String getCodigoPostal() {
            return codigoPostal;
        }

        public String getDireccion() {
            return direccion;
        }

        @Override
        public String toString() {
            return direccion
                    + " (" + codigoPostal + "), "
                    + localidad
                    + " [" + provincia + "]";
        }
    }

    public Persona(String nombre,
                   String dni,
                   String email,
                   LocalDate fechaNacimiento,
                   boolean casada,
                   String localidad,
                   String provincia,
                   String cp,
                   String dir) {
        this.nombre = nombre;
        this.dni = dni;
        this.email = email;
        this.fechaNacimiento = fechaNacimiento;
        this.casada = casada;
        this.direccionPostal = new Direccion(localidad, provincia, cp, dir);
    }

    public Persona(String nombre,
                String dni,
                String email,
                LocalDate fechaNacimiento) {

        this(nombre, dni, email, fechaNacimiento, false,
             null, null, null, null);
    }

    public String getNombre() {
        return nombre;
    }

    public String getDni() {
        return dni;
    }

    public String getEmail() {
        return email;
    }

    public LocalDate getFechaNacimiento() {
        return fechaNacimiento;
    }

    public boolean isCasada() {
        return casada;
    }

    public String getLocalidad() {
        return (direccionPostal != null)
                ? direccionPostal.localidad
                : "";
    }

    public String getProvincia() {
        return (direccionPostal != null)
                ? direccionPostal.provincia
                : "";
    }

    public String getCodigoPostal() {
        return (direccionPostal != null)
                ? direccionPostal.codigoPostal
                : "";
    }

    public String getDireccion() {
        return (direccionPostal != null)
                ? direccionPostal.direccion
                : "";
    }
}
```

El caso es que, si te fijas, hay varios getters que son casi idénticos... los que devuelven datos de la dirección. En todos los casos se valida que `direccionPostal` no sea nula y, salvo por el dato que deben devolver, el resto es completamente idéntico. Ya sabemos que repetir código no es buena idea…

¿Cómo podríamos optimizar estos getters usando interfaces funcionales y expresiones lambda?

15. **Análisis de carrito**: Crea una clase Producto (nombre y precio) y una lista de productos ficticios (al menos 3 o 4). Luego recorre la lista con un stream y usa expresiones lambda para:
    * Calcular el precio total usando sum().
    * Encontrar el producto más caro usando max().
    * Obtener la media de precios con average().
15. **Agrupación por categoría**: Mejora la clase Producto del ejercicio anterior añadiendo un campo categoria. Usa Collectors.groupingBy para obtener un Map donde la clave sea la categoría y el valor sea la lista de productos de esa categoría.

Tendrás que investigar un poco cómo se usa Collectors.groupingBy y cómo se usa un Map. Es una buena ocasión para que empieces a **usar la IA como profesor particular**. ¡Que no te resuelva el problema, sino que te enseñe a hacerlo! Utiliza para ello un prompt de este estilo:

*«Tengo una clase Producto con campos nombre y precio, y ahora quiero añadir un campo categoria. Quiero usar Collectors.groupingBy para agrupar una lista de productos por categoría en un Map. No sé cómo usar Collectors.groupingBy y tampoco sé usar Maps. ¿Me puedes explicar paso a paso cómo hacerlo con un ejemplo concreto y sencillo?»*

16. **Ranking de notas**: Define una clase Alumno (nombre y nota) y crea una lista de varios alumnos.  
    Usa streams y lambdas para generar un solo String que contenga los nombres de los alumnos aprobados, separados por comas y ordenados de mayor a menor nota.

#### 17. Estadísticas de ventas

Vamos a terminar esta introducción a las expresiones lambda y los streams de Java escribiendo un programa un poco más grande.

Supondremos que existe un programa que gestiona las **ventas de una tienda de ropa**. Los datos de las ventas se escriben y leen de un archivo de texto.

El archivo, llamado *ventas.txt*, contiene una venta en cada línea de texto con el formato siguiente:

```java
producto;unidades-vendidas;precio-por-unidad
```

Por ejemplo:

```java
Sombrero;3;24,90
Gorra;2;9,40
Camisa;5;28.10
Calcetines;1;5,50
Gorra;1;9,40
```

El programa tiene que leer el archivo *ventas.txt* y almacenar los datos en un array de objetos de una clase Venta.

Una vez creada esa lista, intenta usar lambdas y streams para realizar los siguientes cálculos:

* Total de ventas: Calcular la cantidad total de dinero generado por las ventas.
* Producto más vendido: Encontrar el producto con la mayor cantidad total de unidades vendidas.
* Mejor venta: Encontrar la venta con la que se ha conseguido más dinero. Ten en cuenta que el precio que aparece en el archivo es el precio por unidad.
* Cantidad de productos vendidos por tipo: Generar un resumen de cuántas unidades de cada tipo de producto fueron vendidas. Ten en cuenta que un mismo producto puede aparecer varias veces en el archivo, en ventas diferentes (como la gorra en el ejemplo anterior).

### BLOQUE IV: Comparator/Comparable

#### 18. Comparar productos con Comparable

Imagina que tenemos la siguiente clase Producto:

```java
public class Producto {
    private String nombre;
    private double precio;
    private int stock;

    public Producto(String nombre, double precio, int stock) {
        this.nombre = nombre;
        this.precio = precio;
        this.stock = stock;
    }

    public String getNombre() { return nombre; }
    public double getPrecio() { return precio; }
    public int getStock() { return stock; }

    @Override
    public String toString() {
        return nombre + " - Precio: " + precio + " - Stock: " + stock;
    }
}
```

Define un *orden natural* usando el interface **Comparable** y el método **compareTo()** dentro de la propia clase Producto. El orden natural será por **precio**.

Elabora también un pequeño programa de prueba para comprobar que el comparador funciona, algo como esto:

```java
List<Producto> lista = new ArrayList<>();
lista.add(new Producto("Teclado", 30, 10));
lista.add(new Producto("Ratón", 15, 25));
lista.add(new Producto("Monitor", 200, 5));

Collections.sort(lista);

for (Producto p : lista) {
    System.out.println(p);
}
```

#### 19. Comparar productos con Comparator

Usa de nuevo la clase Producto del ejercicio anterior para crear dos comparadores adicionales con Comparator, uno para ordenar por **nombre** (alfabéticamente) y otro para ordenar por **stock descendente**.

Crea estos comparadores como clases con nombres convencionales.

Igual que antes, haz un pequeño programa de prueba que muestre que los comparadores funcionan bien.

#### 20. Comparar productos con Comparator (avanzado)

Modifica los comparadores del ejercicio anterior para que:

1. Funcionen mediante expresiones lambda
2. Funcionen con Comparator.comparing()

### BLOQUE V: Reflections

#### 21. Inspeccionar objetos

Crea un programa en Java que, dado un objeto cualquiera, sea capaz de:

1. Mostrar el nombre de su clase
2. Mostrar la lista de sus atributos y métodos
3. Modificar el valor de sus campos privados

Puedes usar la siguiente clase de ejemplo, para probar con un objeto de tipo Persona, pero, ojo: el programa debe funcionar con cualquier objeto de cualquier clase, sin cambiar nada.

```java
public class Persona {
    private String nombre;
    private int edad;

    public Persona() {
        this.nombre = "Desconocido";
        this.edad = 0;
    }

    public Persona(String nombre, int edad) {
        this.nombre = nombre;
        this.edad = edad;
    }

    public void saludar() {
        System.out.println("Hola, soy " + nombre);
    }

    private void metodoPrivado() {
        System.out.println("Método privado ejecutado");
    }
}
```
