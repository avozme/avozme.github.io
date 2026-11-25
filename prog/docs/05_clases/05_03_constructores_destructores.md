---
layout: page
title: 5.3. Constructores y destructores
permalink: /clases/constructores-destructores/
nav_order: 3
has_children: true
parent: 5. Clases
grandparent: Programación
---

## 5.3. Constructores y destructores
{: .no_toc }

- TOC
{:toc}

### 5.3.1. Constructores

Ya conoces los constructores: esos métodos que se llaman igual que la clase y que se ejecutan automáticamente al crear un objeto de esa clase, y que suelen usarse para asignar un valor inicial al estado de la misma  (es decir, a sus variables miembro)

Ahora vamos a citar en algunas peculiaridades adicionales de los constructores:

* No pueden ser static. No tendría sentido, puesto que los métodos static se ejecutan sin crear objeto alguno, y el constructor se ejecuta precisamente al crear un objeto de la clase. Tampoco pueden ser abstract, final, native o synchronized, que son palabrejas que aún no conoces pero que ya irán llegando. En resumen, el constructor no puede llevar ningún modificador.
* Suelen ser public. Si son private, no se podrán crear objetos desde fuera de la clase, lo cual no tiene mucho sentido. Si son protected, solo se podrán crear objetos de la clase desde otras clases del mismo paquete.
* Si no se define uno, Java ejecutará el constructor por defecto, que está heredado de la clase Object y asigna valores por defecto a las variables miembro. Estos valores son 0 en caso de atributos numéricos, carácter NUL para los caracteres, cadenas vacías para los Strings y valor Null (nulo) para el resto de objetos.
* Pueden sobrecargarse. Esto ya lo hemos experimentado: un constructor puede parametrizarse y otro no. O pueden parametrizarse de distinta manera, inicializando el objeto de modo distinto según cada caso.

### 5.3.2. Asignación de objetos

Cuando se asigna un objeto a otro, lo que Java hace realmente es asignar las direcciones de memoria.

Ten siempre presente que un objeto, como cualquier otra variable, es en realidad una referencia a una cierta dirección de memoria donde se almacena la información de esa variable.

Si una variable x es, digamos, un entero de 32 bits, ocupará 4 bytes en la memoria. El sistema le asigna una posición, por ejemplo la 567c8 (no nos hemos vuelto tarumbas, sino que las direcciones de memoria se expresan con número hexadecimales), y reserva los cuatro bytes siguientes a partir de esa posición para uso y disfrute de esa variable. Así que x ocupará las posiciones 567c8, 567c9, 567ca y 567cb.

En esos 4 bytes caben exactamente los 32 bits de la variable x, por lo que podemos decir que, en realidad, "variable x" es una forma resumida y conveniente de decir "posiciones de memoria  567c8, 567c9, 567ca y 567cb". ¡Para un programador sería un follón tener que referirse de este último modo a las variables!

Cuando asignamos la variable x a otra variable entera, llamémosla y, lo que Java hace es consultar el valor almacenado en las posiciones de memoria 567c8 y siguientes, y lo copia en las posiciones de la variable y, que serán otras diferentes. Lo que ocurre, por lo tanto, es que se asigna el valor de x a la variable y.

Pero con los objetos es distinto. Como sucedía con el paso de parámetros, **cuando se asigna un objeto a otro no se copian sus valores, sino que se asigna la dirección de memoria de un objeto al otro**.

Así, imagina un objeto p de tipo Persona. Este objeto no ocupará solo 32 bits, sino mucho más (tiene que almacenar todas sus variables miembro - atributos - y todo su código - métodos -). Supongamos que ocupa 200 bytes, por decir algo, y que el sistema le asigna la dirección 10037. Esto significa que el objeto p ocupará la dirección 10037 de memoria y las 199 siguientes, es decir, de la 10037 a la 100ff.

Ahora imagina otro objeto de tipo persona llamado p2, y que hacemos lo siguiente:

```java
p2 = p;
```

Lo que ocurre tras esta asignación no es que los atributos de p se copien uno a uno en p2, sino que la dirección de p se copia en p2. Así que no importa cual fuera la dirección de p2 antes de la asignación, ni los valores de sus atributos. Todo eso se pierde en el limbo de la memoria. Ahora p2 apuntará al mismo lugar que p, la dirección 10037, y, por lo tanto, a todos los efectos, será igual que p. Los cambios en p2 se reflejarán en p, y viceversa, porque en realidad son el mismo objeto.

Resumiendo:

* En las asignaciones de tipos simples (primitivos), se copia el valor de una variable en la otra.
* En las asignaciones de objetos, se copia la referencia (dirección de memoria) de un objeto en el otro.

Obsérvalo con este ejemplo:

```java
class Persona {
    private String nombre;

    public String getNombre() {
        return nombre;
    }

    public void setNombre(String nombre) {
        this.nombre = nombre;
    }
}

public class Test {
    public static void main(String[] args) {
        Persona p1 = new Persona();
        Persona p2 = new Persona();

        p1.setNombre("Diego");
        p2.setNombre("Santiago");

        System.out.println("El nombre de p1 es:" + p1.getNombre());
        System.out.println("El nombre de p2 es:" + p2.getNombre());

        p2 = p1;

        System.out.println("Después de hacer p2 = p1:");
        System.out.println("El nombre de p1 es:" + p1.getNombre());
        System.out.println("El nombre de p2 es:" + p2.getNombre());

        p2.setNombre("Ana");
        System.out.println("Después cambiar el nombre de p2:");
        System.out.println("El nombre de p1 es:" + p1.getNombre());
        System.out.println("El nombre de p2 es:" + p2.getNombre());
    }
 }
```

La salida por pantalla de este programa será:

```text
El nombre de p1 es: Diego
El nombre de p2 es: Santiago
Después de hacer p2 = p1:
El nombre de p1 es: Diego
El nombre de p2 es: Diego
Después de cambiar el nombre de p2:
El nombre de p1 es: Ana
El nombre de p2 es: Ana
```

Al asignar p2 = p1 hemos igualado sus posiciones de memoria, y cualquier cambio en uno implica un cambio en el otro. Desde ese momento, en realidad los dos objetos han pasado a ser el mismo.

### 5.3.3. Constructor copia

Pero esta sección iba sobre constructores y destructores, ¿no? ¿Qué tiene que ver la asignación de objetos con los constructores?

Bien, a veces es posible que, al hacer p2 = p1 y cosas por el estilo, quieras que, en realidad, los valores de p1 se copien en p2, y no que los dos objetos pasen a ser el mismo, ¿verdad? Vamos, que se comporten igual que las variables simples.

Para estos casos se utiliza un constructor especial llamado **constructor copia**. Se trata de un constructor que copia los valores de un objeto en otro del mismo tipo. Por lo tanto, el constructor recibirá como parámetro una variable del tipo de su propia clase.

Vamos a añadir un constructor copia a nuestra clase Persona:

```java
class Persona {
    private String nombre;

    public Persona (Persona p) {   // Constructor copia
        this.nombre = p.getNombre();
    }

    public String getNombre() {
        return nombre;
    }

    public void setNombre(String nombre) {
        this.nombre = nombre;
    }
}
```

Mira bien el código el constructor. Recibe como parámetro otra persona, y obtiene el valor de sus atributos (solo uno, porque nuestra clase solo tiene uno, pero podrían ser más) para asignarlos a sus propios atributos.

No es difícil imaginarse cómo podríamos ahora copiar los datos de una persona el otra sin el molesto efecto secundario de que los dos objetos terminaran siendo el mismo:

```java
public class Test {
    public static void main(String[] args) {
        Persona p1 = new Persona();
        Persona p2 = new Persona(p1);  // Aquí usamos el constructor copia

        System.out.println("El nombre de p1 es:" + p1.getNombre());
        System.out.println("El nombre de p2 es:" + p2.getNombre());

        p2.setNombre("Ana");
        System.out.println("Después cambiar el nombre de p2:");
        System.out.println("El nombre de p1 es:" + p1.getNombre());
        System.out.println("El nombre de p2 es:" + p2.getNombre());
    }
 }
```

La salida ahora demuestra que los objetos p1 y p2 siguen siendo independientes a pesar de que al principio compartan los valores de sus atributos:

```text
El nombre de p1 es: Diego
El nombre de p2 es: Diego
Después de cambiar el nombre de p2:
El nombre de p1 es: Diego
El nombre de p2 es: Ana
```

### 5.3.4. Inicializadores static

Para acabar de complicar la cosa, están los **inicializadores**.

Los inicializadores no son constructores. No se ejecutan al crear un objeto de la clase, sino que se ejecutan una y solo una vez, en la primera ocasión en la que se utiliza la clase.

Los inicializadores static tienen varias limitaciones:

* No pueden devolver ningún valor.
* No tienen nombre. No pueden ser invocados.
* Pueden usar bloques try-catch
* Pueden existir varios, pero siempre se ejecutarán en el orden en el que estén escritos.
* Solo pueden inicializar variables static de la clase o invocar métodos static.

¿Y para qué demonios sirve esto? Bueno, es habitual que quieras dar un valor inicial a los atributos static de una clase, ¿no? Con los tipos primitivos eso no es un problema: se le asigna un valor junto a la declaración y listo. Pero con los objetos complejos puede ser más complicado, más que nada porque la asignación puede fallar en tiempo de ejecución. Por eso, es recomendable asignar esos objetos dentro de inicializadores para poder gestionar los errores con bloques try-catch.

Por lo demás, vamos a ser sinceros: no es algo que te vayas a hinchar de usar por ahora. Pero están relacionados con los contructores, y éste era el sitio para hablar de ellos, y eso es lo que hemos hecho.

¿Que aún así quieres ver el aspecto que tiene un inicializador estático? Vale. Aquí lo tienes:

```java
class Ejemplo {

    static int a;
    int b;

    public Ejemplo() {
        b = a * 2;
        System.out.println("Valor de a: " + a + ". Valor de b: " + b);
    }


    // Este es el inicializador static. Se ejecutará antes de cualquier
    // instanciación de la clase Ejemplo y, por tanto, antes que el
    // constructor.
    static {
        a = 1;
    }
}
```

### 5.3.5. Destructores

**En Java no existen los destructores**. Fin de la sección.

Bueno, expliquémoslo un poco. Los destructores son comunes en otros lenguajes orientados a objetos, en particular en C++. Se encargan de liberar los recursos que el objeto está ocupando antes de que éste deje de existir (por ejemplo, cerrar un archivo abierto, o una conexión con una base de datos, un una zona de memoria reservada). Son invocados automáticamente cuando la variable del objeto va a dejar de existir.

Los destructores, en C++, dejan bajo la responsabilidad del programador la liberación de recursos y los programadores, como todas las personas, a veces somos muy irresponsables.

En Java existe un mecanismo automático, el recolector de basura (*garbage collector* o simplemente “gc”) que se encargar de ir liberando los recursos que ocupaban los objetos que ya no existen, así que, en principio, no hay ninguna necesidad de programar métodos destructores.

Existe un "pseudodestructor" en Java. Es el método finalize() que mencionamos más arriba. Si en tu clase colocas un método finalize(), Java lo invocará cuando el recolector de basura se ponga en marcha. El recolector es un proceso automático y, realmente, el programador no tienen ni idea de cuándo va actuar, aunque hay una forma de provocarlo:

```java
// Forzar la ejecución del recolector de basura
System.runFinalization();
System.gc();
```

Esto forzará la ejecución de nuestro destructor finalize(), donde se cerrarán ficheros y todo el rollo. Pero, señoras y señores, seamos serios. ¿Qué clase de programador haría nunca algo así? Un programador medianamente organizado cierra un fichero cuando ha terminado de leer en él, o una conexión a la base de datos cuando ha dejado de usarla, y no coloca tales cosas en un finalizador para invocarlo indirectamente a través del recolector de basura.

Así que rectificamos nuestra afirmación inicial: en Java existen los destructores, pero como si no existieran.
