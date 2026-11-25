---
layout: page
title: 4.5. Cadenas o strings
permalink: /estructuras-almacenamiento/cadenas-strings/
nav_order: 5
has_children: true
parent: 4. Estructuras de almacenamiento
grandparent: Programación
---

## 4.5. Cadenas o strings
{: .no_toc }

- TOC
{:toc}

Si los arrays unidimensionales son el *number one* de las estructuras de almacenamiento, los arrays unidimensionales de caracteres, más conocidos como cadenas o **strings**, son el no-va-más. Tanto es así que reciben un nombre y un tratamiento diferenciado.

El uso de cadenas de caracteres es universal en cualquier clase de programa. Simplemente, no puedes escribir un programa para uso de seres humanos que no utilice cadenas de caracteres. Por ese motivo las hemos estado usando desde el primer momento. Ahora ha llegado el momento de formalizarlas y profundizar en ellas.

### 4.5.1. Declaración y manipulación de cadenas, estilo clásico

Como hemos dicho, los arrays unidimensionales cuyos elementos son caracteres se denominan cadenas de caracteres o, simplemente, cadenas (strings). Por lo tanto, una cadena de caracteres puede declararse así (aunque, ¡ojo!, no es lo habitual):

```java
char cadena[] = new char[50];    // Cadena de 50 caracteres
```

Como son arrays, todo lo que hemos dicho hasta ahora sobre arrays unidimensionales es aplicable a las cadenas.

Las cadenas pueden manipularse elemento por elemento, como cualquier array. Por ejemplo:

```java
char cadena[] = new char[50];
cadena[0] = 'H';
cadena[1] = 'o';
cadena[2] = 'l';
cadena[3] = 'a';
```

Las cadenas deben tener, después de su último carácter válido, un carácter especial llamado nulo. Este carácter marca el final de la cadena. El carácter nulo se simboliza con el código \\0. Por lo tanto, en el ejemplo anterior habría que agregar la siguiente línea para que la cadena estuviera completa:

```java
cadena[4] = '\0';
```

Todas las cadenas deben terminar en un carácter nulo. De lo contrario, podemos tener problemas al imprimirlas en la pantalla o al realizar con ellas cualquier otro proceso. En consecuencia, en una cadena definida como la anterior, de 50 caracteres, en realidad sólo tienen cabida 49, ya que siempre hay que reservar una posición para el carácter nulo.

Esto del carácter nulo puede llegar a ser un incordio. Además, con las cadenas nos gusta hacer cosas que no hacemos con los arrays unidimensionales. Por ejemplo, poner todas las letras en mayúscula (o en minúscula), eliminar espacios, buscar un texto dentro de otro, y mil cosas más. Cosas que no tienen sentido con un array de enteros o de cualquier otra cosa.

Es en ese momento cuando, nuevamente, los chicos y chicas de Sun Microsystems acuden en nuestra ayuda: os presentamos la clase String.

### 4.5.2. Las cadenas al estilo moderno: la clase String

Aunque es posible manipular cadenas como simples arrays unidimensionales de caracteres, es mucho más cómodo hacerlo mediante la clase String, perteneciente al paquete java.lang

Para empezar, la clase String nos ofrece todos estos cómodos y útiles constructores para cadenas:

```java
String cad1 = "Hola";
String cad2 = new String("Mundo");
String cad3 = new String(cad2);
```

Todos los constructores se ocupan de manejar el carácter nulo sin que nosotros tengamos que saber ni siquiera que existe, faltaría más.

Además, tenemos un mogollón de métodos para trabajar con los Strings. Ahí van unos cuantos:

* **length()**: muestra la longitud de la cadena, sin contar el nulo. Es decir, el número de caracteres útiles reales.
* **concat(String s)**: concatena (une) una cadena con otra.
* **compareTo(String s)**: compara una cadena con otra. Devuelve un número entero con el número de diferencias alfabéticas encontradas. Si este número es 0, significa que las cadenas son idénticas.
* **equals()**: este es un viejo conocido. Devolverá true si las cadenas son iguales y false en caso contrario. ¡Cuidado! Si comparas cadenas con el operador de comparación (==) se compararán las referencias o posiciones de memoria. Es decir, devolverá true solo si ambas cadenas son el mismo objeto, no si su contenido es el mismo. Si quieres comparar contenido, que es lo más habitual, tienes que usar equals().
* **trim():** elimina los espacios en blanco que pudieran existir al principio y al final.
* **toLowerCase()**: convierte a minúscula.
* **toUpperCase()**: convierte a mayúscula.
* **replace(char c, char newc)**: reemplaza cada ocurrencia del carácter c por newc.
* **substring(int i, int f)**: devuelve un nuevo String que será la subcadena que comienza en el carácter número i y termina en el f de la cadena original.
* **charAt(int i)**: devuelve un String con el carácter que ocupa la posición i de la cadena.
* **indexOf(char c)**: devuelve la posición en la que se encuentra el carácter c por primera vez. Si el carácter no está en la cadena, devuelve -1.
* **valueOf(int i)**: convierte el número int en un String. También funciona con long, float y double.

Esto es solo una muestra. Hay muchos más métodos que encontrarás en la documentación oficial de Oracle.

Vemos a continuación un pequeño ejemplo de uso de algunos de estos métodos:

```java
String cad1 = "Hola";
String cad2 = new String("Mundo");
String cad3 = new String(cad2);
System.out.println("¿Son cad2 y cad3 iguales?" + cad2.equals(cad3));
System.out.println("Longitud de cad1 = " + cad1.length());
System.out.println(cad1.concat(cad2));
String cad4 = new String(cad1.concat(", ").concat(cad2));
System.out.println(cad4);
System.out.println(cad4.toUpperCase());
System.out.println(cad4.substring(0,3));
```

En este programa se crean cuatro objetos de tipo String:

* cad1 tiene el contenido “Hola”
* cad2 tiene el contenido “Mundo”
* cad3 tiene el contenido de cad2, es decir, “Mundo”
* cad4 tiene el conenido “Hola, mundo”, porque se construye con el encadenamiento de las cadenas cad1 (“Hola”), seguido de la cadena “, ” y terminado por la cadena cad2 (“mundo”).

Después, se comparan las cadenas cad2 y cad3 con equals(), que devuelve true, ya que su contenido es idéntico (aunque sean diferentes Strings). Observa como se invoca el método equals() a partir de una de las dos cadenas que queremos comparar, y se pasa como parámetro la otra cadena.

Luego se utiliza el método length(), que devuelve el número de caracteres del String, y en la siguiente línea el método concat(), que concatena, es decir, añade a continuación de una cadena (cad1) la otra (cad2). El resultado es “Holamundo”, todo junto y sin espacios.

Luego se construye la cadena cad4 usando de nuevo concat(), pero, en esta ocasión, introducimos una coma y un espacio entre cad1 y cad2, para que el resultado sea “Hola, mundo”.

Finalmente, probamos con cad4 los métodos toUpperCase(), que convierte los caracteres del String a mayúsculas (“HOLA, MUNDO”) y subString(), que extrae un String de dentro de otro. En el ejemplo, se extrae el substring que empieza en la posición 0 de cad4 y termina en la posición 3, es decir, los cuatro primeros caracteres: “Hola”.

Por lo tanto, la salida por pantalla de este programa será la siguiente:

```text
¿Son cad2 y cad3 iguales? true
Longitud de cad1 = 4
HolaMundo
Hola, Mundo
HOLA, MUNDO
Hola
```

### 4.5.3. La clase StringBuffer

Los métodos de la clase String no modifican el String con el que trabajan, sino que devuelven un nuevo String que puede asignarse a otra variable si necesitamos conservarlo para usarlo después. Por ejemplo:

```java
String cad2 = cad1.substring(5,10);
```

Si no asignamos el resultado de substring() a cad2, el valor se perderá. Esto puede llegar a ser un engorro si tenemos que realizar varias operaciones sobre el mismo string, y por eso existe la clase StringBuffer.

Un StringBuffer es un String con la peculiaridad de que los métodos actúan directamente sobre el propio string, modificándolo. Son métodos, por tanto, destructivos, porque alteran el contenido del string.

Los constructores de StringBuffer son similares a los de String. En cuanto a los métodos, aquí tienes una pequeña muestra:

* **length():** devuelve el número de caracteres del string.
* **capacity():** devuelve la capacidad máxima del string (que será 16 como mínimo, aunque hayamos especificado menos)
* **append(argumento)**: añade el argumento al final de la cadena. El argumento puede ser un int, long, float, double, boolean, char, char\[\], String u Object. Da igual. Se lo traga y lo añade como puede.
* **insert(int pos, argumento)**: inserta el argumento en la posición especificada.
* **reverse()**: invierte la cadena.
* **delete(int i, int f)**: elimina los caracteres entre las posiciones i y f.
* **replace(int i, int f, String s)**: reemplaza los caracteres entre las posiciones i y f por el string s.
* **substring(int i, int f):** devuelve el string que empieza en la posición i y termina en la posición f.
* **chatAt(int i)**: devuelve el carácter situado en la posición i.
* **setChar(int i, char c)**: reemplaza el carácter de la posición i.

### 4.5.4. La clase StringTokenizer

Mencionamos por último otra clase relacionada con las cadenas para ilustrar hasta que punto la biblioteca de clases de Java es completa. Se trata de StringTokenizer.

No intentamos se exhaustivos: ya hemos dicho que la biblioteca de clases del JDK es inabarcable. Solo queremos mostrarte el tipo de clases de utilidad muy específica que encontrarás en la misma. Tienes que aprender a bucear en la documentación oficial de Oracle para sacarle el partido.

La clase StringTokenizer permite dividir una cadena en elementos independientes, siempre que éstos estén separados por algún carácter particular. Este carácter puede ser un espacio en blanco, un retorno de carro (\\r), un salto de linea (\\n), un avance de página (\\f) o un tabulador (\\t). También puede servir cualquier otro carácter separador, pero en ese caso hay que indicarlo en el constructor.

La clase StringTokenizer está en el paquete java.util. Aquí puedes ver un pequeño ejemplo:

```java
import java.util.StringTokenizer;
StringTokenizer str;
str = new StringTokenizer("Vamos con afán todos a la vez");
System.out.println("La cadena str tiene "+ str.countTokens() + " elementos, y son:");
while (str.hasMoreTokens())
{
   System.out.println(str.nextToken());
}
```

La salida por pantalla será:

```text
La cadena str tiene 7 elementos, y son:
Vamos
con
afán
todos
a
la
vez
```

Tendrás que usar StringTokenizer en alguno de los ejercicios propuestos.
