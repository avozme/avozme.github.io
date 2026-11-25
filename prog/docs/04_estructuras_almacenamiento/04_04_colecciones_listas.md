---
layout: page
title: 4.4. Colecciones y listas
permalink: /estructuras-almacenamiento/colecciones-listas/
nav_order: 4
has_children: true
parent: 4. Estructuras de almacenamiento
grandparent: Programación
---

## 4.4. Colecciones y listas
{: .no_toc }

- TOC
{:toc}

### 4.4.1. ArrayList y Vector contra arrays convencionales

Las **listas** son estructuras de datos similares a los arrays, pero más complejas. Los arrays se acceden mediante un índice numérico y las listas pueden accederse así o por otros métodos. Los elementos de los arrays se ordenan consecutivamente en memoria, mientras que los de las listas pueden estar separados para aprovechar mejor la memoria disponible. Algunas listas permiten almacenar diferentes tipos de datos en cada elemento de la lista. Y hay algunas otras diferencias, pero, en general, resultan ser estructuras similares pero montadas a distinta escala: las listas son como arrays con esteroides.

**ArrayList** y **Vector** son dos implementaciones del **intefaz List** en la API de Java. Son dos clases, por tanto, muy similares. Vector es ligeramente más lenta pero también más segura (lanza más tipos de excepción), así que la mayoría de los programadores prefiere usar ArrayList. Pero que quede claro: cualquiera de las dos es más lenta para operar con los datos que un array convencional de los que hemos visto en las secciones anteriores.

De ahora en adelante nos referiremos a ArrayList, pero casi todo lo que digamos es aplicable también a Vector (Vector está considerada obsoleta, así que mejor no usarla).

Estas clases tienen sobre los arrays convencionales dos grandes ventajas:

* Proporcionan un elevado número de métodos para simplificar las tareas habituales con estas estructuras: construcción, ordenación, búsqueda, etc.
* Permiten que el array crezca dinámicamente, es decir, en tiempo de ejecución. Pero cuidado: la operación de crecimiento dinámico es bastante costosa en términos de tiempo de ejecución. Esto se debe a que los ArrayList se implementan, en realidad, a partir de arrays a los que, como sabemos, hay que asignar un tamaño determinado. Lo que hace ArrayList es crear de forma transparente un array de 10 elementos y, en caso de que sea necesario más espacio, crea un nuevo array más grande, copiando los elementos que ya existan. Esto se repite cada vez que se rebasa el tamaño actual del ArrayList.

### 4.4.2. Cómo crear un ArrayList

El ArrayList hecha por tierra gran parte de la teoría clásica sobre estructuras de datos, ya que no es ni un array ni una lista, sino algo aún más grande y complejo.

Para empezar, un ArrayList puede contener datos de diferente tipo, como en este ejemplo:

```java
ArrayList array = new ArrayList();
array.add("Buenos días");
array.add(13);
array.add(0.5);
array.add('a');
```

Como puede verse, este ArrayList se crea vacío y luego se añaden cuatro elementos diferentes: un String, un integer, un double y un char (por cierto: los tipos primitivos se convierten automáticamente a sus wrappers Integer, Double o Char al insertarlos en el ArrayList. Para más información sobre wrappers, mira el tema 5).

Pero también puede crearse un ArrayList para almacenar datos del mismo tipo. En ese caso, se declara así:

```java
ArrayList<Integer> listaNumeros = new ArrayList<Integer>();
```

La variable listaNumeros contendrá números enteros. Observa que hemos usado el tipo Integer en lugar de int. Un ArrayList puede contener cualquier cosa… ¡excepto tipos primitivos!

### 4.4.3. Algunos métodos útiles de ArrayList

Una vez que tenemos el ArrayList creado, es muy fácil usarlo gracias a sus métodos. Es una estructura de datos que aúna potencia y facilidad de uso, y por eso se explica su enorme éxito entre los programadores de Java. Pero, recuerda: es más lenta que los arrays convencionales. Sin embargo, para la mayor parte de los usos cotidianos, el ArrayList tendrá velocidad de sobra.

Los que hay a continuación son los métodos más habituales, pero hay muchos otros que puedes consultar en la API de Java:

* size(): devuelve el tamaño actual del array.
* add(X): añade el objeto X.
* add(posicion, X): añade el objeto X en la posición indicada.
* get(posicion): devuelve el objeto que hay almacenado en la posición indicada.
* remove(posicion): elimina el objeto que hay almacenado en la posición indicada.
* remove(X): busca el objeto X en el array y lo elimina (solo elimina la primera ocurrencia). Devuelve true si tiene éxito o false si el objeto no existe.
* contains(X): devuelve true si el array contiene el objeto X.
* indexOf(X): devuelve la posición del objeto X. Si no existe en el array, devuelve -1.
* clear(): borra todos los objetos del array.
* set(posicion, X): sustituye el objeto que haya en la posición indicada por el objeto X.

Por ejemplo, conociendo los métodos anteriores es muy fácil hacer un recorrido por un ArrayList:

```java
ArrayList<Integer> miArray = new ArrayList<Integer>();
// Este bucle inicializa el array
for(int i = 0; i < 1000; i++) {
            miArray.add((int)(Math.random()*500));
}
// Este bucle muestra el contenido del array en consola
for(int i = 0; i<array.size(); i++){
            System.out.println(miArray.get(i));
}
```

### 4.4.4. Iteradores

En muchos lenguajes orientados a objeto existen unos objetos especiales llamados **iteradores**. Son objetos pensados para recorrer una colección de datos (del tipo que sean) de forma sencilla y, sobre todo, independiente de la estructura y del tipo de objetos que almacene.

Puedes usar un iterador para recorrer un ArrayList en lugar de un bucle for convencional. Basta con crear dicho iterador con el método iterator() del ArrayList. Una vez creado, el iterador nos proporcionará al menos dos métodos:

* hasNext(): devuelve true si aún quedan objetos por recorrer en la estructura.
* next(): devuelve el siguiente objeto.

Esta es la forma de recorrer un ArrayList mediante un iterador:

```java
ArrayList<Integer> miArray = new ArrayList<Integer>();
...
// Aquí rellenamos el ArrayList con objetos Integer
...
Iterator it = miArray.iterator();
while(it.hasNext()) {
        System.out.println(it.next());
}
```

Los iteradores pueden usarse con muchas clases de Java (genéricamente, con clases "contenedoras" de objetos). En concreto, con todas las que implementen el interfaz Iterable. Eso incluye clases conocidas para nosotros (como ArrayList o Vector) y otras desconocidas que exceden de los propósitos de este libro (como TreeSet o HashSet, de las que diremos algo en el siguiente apartado).

### 4.4.5. HashMaps

**Qué es un HashMap**

Un HashMap es una colección parecida al ArrayList, pero que no guarda elementos en posiciones numeradas, sino como pares clave-valor.

En la vida real hay muchos ejemplos de colecciones de datos que se guardan como pares clave-valor. Son casos en los que tanto la “clave” como el “valor” proporcionan información sobre los datos almacenados. Por ejemplo:

* DNI → Nombre (la clave es DNI, el valor es Nombre)
* Usuario → Contraseña (clave Usuario, valor Contraseña)
* Código de producto → Precio

Un HashMap, por tanto, puede ser una colección de pares (DNI, Nombre) o de pares (Usuario, Contraseña). Almacenar eso en un ArrayList es posible, pero más complicado.

**Declaración de un HashMap**

En Java, un HashMap se declara así (los tipos String e Integer pueden ser otros, claro):

```java
HashMap<String, Integer> edades = new HashMap<>();
```

En esta declaración:

* String es el tipo de la clave
* Integer es el tipo del valor

**Métodos más útiles para usar un HashMap**

Igual que un ArrayList tiene varios métodos muy útiles, como get(), add() o sort(), los HashMap tienen métodos propios relacionados con la forma en la que almacenan y procesan los datos. Estos son los más habitualmente utilizados:

**1) put(clave, valor)** – Para añadir elementos

En ArrayList se usa add(), pero en HashMap se usa put(). Por ejemplo:

```java
edades.put("Ana", 20);
edades.put("Luis", 25);
edades.put("Marta", 22);
```

Importante:

• No puede haber claves repetidas

• Si usas una clave que ya existe, se reemplaza el valor que contuviera

```java
edades.put("Ana", 21); // cambia el valor anterior (20)
```

**2) get(clave)** – Para obtener el valor de un elemento

En ArrayList se hace con get(posición). Con HashMap es igual, pero se usa la clave en lugar de la posición:

```java
int edadAna = edades.get("Ana");
System.out.println(edadAna); // 21
```

Si la clave no existe, devuelve null.

**3) containsKey(clave)** – Para comprobar si existe una clave

Este método es muy útil para evitar errores de ejecución:

```java
if (edades.containsKey("Luis")) {
    System.out.println("Luis está en el HashMap");
}
```

Esto es parecido a comprobar si una posición existe en un ArrayList antes de intentar acceder a ella, pero en un HashMap se hace con la clave.

**4) remove(clave)** – Para eliminar un elemento

En ArrayList se elimina por índice o por objeto. En un HashMap se elimina, como no, por la clave:

```java
edades.remove("Marta");
```

Esto borrará el par completo, clave y valor (Marta → 22, en este caso).

**5) size()** – Para saber cuántos elementos hay

Funciona igual que en un ArrayList, así que no requiere más explicación:

```java
System.out.println(edades.size()); // número de parejas clave–valor
```

**6) isEmpty()** – Para saber si un HashMap está vacío

También es igual que en un ArrayList:

```java
if (edades.isEmpty()) {
    System.out.println("El HashMap está vacío");
}
```

**7) keySet()** – Para obtener todas las claves

Suele utilizarse para recorrer el HashMap. Ten en cuenta que, al no tener índice numérico, no podemos hacer un bucle for clásico que vaya desde 0 hasta el número de elementos. Hay que plantear siempre bucles tipo for-each, como en este ejemplo:

```java
for (String nombre : edades.keySet()) {
    System.out.println(nombre);
}
```

Si lo que quieres es recorrer el HashMap completo, extrayendo en cada elemento su clave y su valor, el bucle es parecido pero con una pequeña variante: en cada iteración, haremos get() para obtener el valor de esa clave:

```java
for (String nombre : edades.keySet()) {
    int edad = edades.get(nombre);
    System.out.println(nombre + " tiene " + edad + " años");
}
```

### 4.4.6. Otras colecciones en Java

Pues sí: hay vida más allá del ArrayList. Es una estructura muy útil, pero no la única.

El término ***colecciones*** en Java hace referencia a aquellas clases pensadas para almacenar muchos objetos estructurados de algún modo. Es similar a lo que en programación clásica se llamaba “estructuras de datos”, solo que aplicado a objetos.

Así pues, los arrays convencionales son colecciones, y también lo son los ArrayList o los objetos de la clase Vector. Pero Java dispone de un gran número (enorme, en realidad) de otras clases que pueden calificarse como colecciones. No vamos a verlas todas, como es lógico, pero sí a mencionarlas para que te suenen y puedas utilizarlas, recurriendo a la API, si llega el momento.

Ten en cuenta que muchas de estas colecciones tienen un propósito muy específico. Es decir, su aplicabilidad es más baja que la de una clase tan genérica como ArrayList, porque se ajustan a cierto tipo de problemas muy concretos. Pero, cuando surge un problema de esos, contar con la colección que le sienta como un guante es una gran ventaja.

En Java, las colecciones se clasifican según su tipo:

* **Listas**: son colecciones ordenadas (lo que en otros lenguajes se llama genéricamente array). Los objetos pueden estar repetidos en la secuencia y pueden accederse de forma aleatoria o secuencial. Aquí entrarían los arrays clásicos, y también ArrayList y Vector.
* **Sets o conjuntos**: son colecciones en las que los objetos no pueden repetirse (solo puede haber una instancia de cada uno). Algunas clases de este tipo son HashSet (colección no ordenada pero campeona del mundo en velocidad), LinkedHashSet (como la anterior, pero ordenada y más lenta) o TreeSet (árbol binario equilibrado, una estructura con superpoderes mágicos en la búsqueda de información; puedes encontrar más información sobre ella en el Anexo I de este tema).
* **Maps**: son colecciones ordenadas según una clave. Asocian cada posición a una clave. Se parecen a los arrays asociativos de otros lenguajes como PHP, solo que más genéricas. Algunas clases de este tipo son HashMap (que ya hemos visto), LinkedHashMap y TreeMap.
* **Colas y pilas**: son colecciones sin acceso aleatorio, sino que la entrada y salida de objetos debe hacerse en orden FIFO o LIFO. Tampoco tenemos espacio para hablar de ellas en este capítulo, pero las tratamos brevemente en el Anexo I.

Muchas de estas estructuras no están ordenadas y, por tanto, no pueden recorrerse usando un bucle for convencional. En esos casos, para recorrer los datos contenidos en una estructura no ordenada es imprescindible usar iteradores.
