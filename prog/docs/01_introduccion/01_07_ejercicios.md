---
layout: page
title: 1.7. Ejercicios propuestos
permalink: /introduccion-programacion/ejercicios/
nav_order: 7
has_children: true
parent: 1. Introducción a la programación
grandparent: Programación
---

## 1.7. Ejercicios propuestos

#### Ejercicio 1.1: Instalación del JDK

Comprueba que Java está correctamente instalado en tu ordenador consultando la versión de Java que has descargado. Puedes hacerlo tecleando en la consola:

```bash
$ java -version
```

Debería devolverte algo como:

```text
Version “X.X.X”
```

...donde "X.X.X" es el número de versión de tu compilador.

En cambio, si aparece algún error, es que no tienes instalado el JDK o no has configurado la variable de entorno PATH. Tendrás que resolverlo antes de poder continuar. Descarga el JDK de la web de Oracle ([https://www.oracle.com/es/java/technologies/downloads/](https://www.oracle.com/es/java/technologies/downloads/)) y vuelve a hacer la comprobación.

#### Ejercicio 1.2: Hola, mundo

Teclea en un editor de texto (p.ej: Visual Studio Code) el típico programa “Hola, mundo” que es costumbre usar para comprobar el funcionamiento de los entornos de desarrollo:

```java
public class Holamundo {
   /* Programa holamundo */
   public static void main(String[] args) {
      // Este programa muestra un saludo por la pantalla
      System.out.println("Hola, mundo!");
   }
}
```

Guárdalo con el nombre Holamundo.java y compílalo con el comando:

```bash
$ javac Holamundo.java
```

Si el compilador te informa de algún error, corrígelo editando el código de nuevo. Tendrás que desentrañar el mensaje de error para saber qué es lo que ocurre. Luego, vuelve a compilarlo.

Si no hay ningún mensaje de error, significa que el programa se ha compilado (holamundo.class). Ya puedes ejecutarlo con:

```bash
$ java Holamundo
```

#### Ejercicio 1.3: Tipos de datos

¿A qué tipo pertenecen los siguientes datos?

| a) 0 | b) -90.234 | c) -90 |
|---|---|---|
| d) -90.0 | e) ‘A’ | f) “Casablanca” |
| g) false | h) “false” | i) “-90” |

#### Ejercicio 1.4: Identificadores de variable

¿Cuáles de los siguientes identificadores de variable no son correctos y por qué?

| a) XYZ | b) 56vertice | c) año&actual |
|---|---|---|
| d) \_xyz | e) indice28 | f) año\_actual |
| g) ‘valor’ | h) año | i) zzz |

#### Ejercicio 1.5: Calcular expresiones

Calcula el valor de estas expresiones, sabiendo que a = 2, b = 5 y c = 8:

| a) 4 / 2 \* 3 / 6 + 6 / 2 / 1 / 4 \* 2 | b) (7 \* (10 – 5) % 3) \* 4 + 9 |
|---|---|
| c) 3 \* a – 4 \* b / Math.pow(c, 2) | d) 7 % 5 % 3 |
| e) b \* a – Math.pow(b, 2 \* 4 / c) | f) Math.sqrt(Math.pow(b,2)) |
| g) (((b + c) / 2 \* a + 10) \* 3 \* b) - 6 | h) Math.sqrt(b\*b) |
| i) 7 / 2 | j) Math.round(81.4) + Math.round(81.6) |
| k) 7 % 2 | l) Math.round(Math.sqrt(c)) > Math.abs(-(a^2)) |
| m) 0 % 5 | n) 7 \* 10 – 50 % 3 \* 4 + 9 |

#### Ejercicio 1.6: Convertir expresiones

Convierte estas expresiones algebraicas a su notación informática en lenguaje Java:

| a) | c) | e) |
|---|---|---|
| b) | d) | f) |

#### Ejercicio 1.7: Asignaciones sospechosas

Se tienen las siguientes variables: a y b de tipo entero; c y d de tipo real; e y f de tipo carácter; y g de tipo lógico. Señala cuáles de las siguientes asignaciones no son válidas y por qué:

| a) a = 20; | b) b = 5500; | c) e = ‘f’; |
|---|---|---|
| d) g = true; | f) b = 12; | g) c = 0; |
| h) e = f; | i) g = “false”; | j) f = ‘0’; |
| k) d = c | l) a = 12.56; | m) f = g; |

#### Ejercicio 1.8: Asignaciones liosas

¿Cuál es la salida por pantalla de cada una de estas secuencias de asignaciones?

A)

```java
int a, b, c;
a = 3;
b = 4;
c = a + 2 * b;
c = c + b;
b = c – a;
a = b * c;
System.out.println(a + b + c);
```

B)

```java
double x;
x = 2.0;
x = Math.pow((x + x), 2);
x = Math.sqrt(x + Math.sqrt(x) + 5);
System.out.println(x);
```

C)

```java
int x, y;
boolean z;
x = 5;
y = x – 2;
x = y * y + 1;
z = (x > (y + 5));
System.out.println("x vale " + x + ", y vale " + y + " y z vale " + z);
```

D)

```java
int a, b;
a = 10;
b = 5;
a = b;
b = a;
System.out.println(a + b);
```

#### Ejercicio 1.9: Intercambio de valores

Se tienen dos variables, a y b. Escribe las asignaciones necesarias para intercambiar sus valores, sean cuales sean.

#### Ejercicio 1.10: Intercambio de valores a tres bandas

Se tienen tres variables, a, b y c. Escribe las asignaciones necesarias para intercambiar sus valores, sean cuales sean, de manera que:

* b tome el valor de a
* c tome el valor de b
* a tome el valor de c

#### Ejercicio 1.11: Generador de letras

Teclea y ejecuta este programa. ¿Qué es lo que ocurre? ¿Qué son esos caracteres que aparecen en la consola al ejecutarlo?

No olvides que el nombre del archivo debe coincidir con el de la clase, pero en minúsculas. Es decir, el archivo con el código debe llamarse generaletras.java

```java
class GeneraLetras {
   public static char getLetra() {
      return (char) (Math.random()*26 + 'a');
   }
   public static void main(String[] args) {
      System.out.println(getLetra());
      System.out.println(getLetra());
      System.out.println(getLetra());
      System.out.println(getLetra());
   }
}
```

#### Ejercicio 1.12: ¿Funciona o no funciona?

A continuación te presentamos varios fragmentos de código. Se trata de que, para cada uno de ellos, intentes averiguar (antes de probarlo) si ese código funcionaría o no funcionaría una vez tecleado. En caso de que no funcione, intenta averiguar por qué. Y, en caso de que funcione, intenta predecir cuál será la salida por consola. Luego puedes probarlo en el compilador de java para ver si estabas en lo cierto o no.

A)

```java
int a = 'a';
System.out.println(a);
```

B)

```java
int pi = 3.14;
System.out.println(pi);
```

C)

```java
double pi = 3,14;
System.out.println(pi);
```

D)

```java
boolean adivina = (1 == 4);
System.out.println(adivina);
```

E)

```java
boolean adivina = (1 == 'a' == 1);
System.out.println(adivina);
```

F)

```java
boolean adivina = (97 == 'a' == 97);
System.out.println(adivina);
```

G)

```java
boolean adivina = ((97 == 'a') && true);
System.out.println(adivina);
```

H)

```java
int a = 1;
int b == a > 1;
System.out.println(b);
```

I)

```java
byte a = 200;
System.out.println(a);
```

#### Ejercicio 1.13: Programa misterioso

¿Qué mostrará el siguiente programa por pantalla, y por qué? (Pista: necesitarás averiguar qué significa el prefijo 0x escrito delante de un número, y para qué sirve el operador >>>)

```java
public class Incognita {
   public static void main(String[] args) {
      int i = 0x100;
      i = i >>> 1;
      System.out.println(i);
   }
}
```

#### Ejercicio 1.14: Corrige los errores

Los siguientes programas contienen uno o varios errores que hacen que no compilen. Modíficalos hasta que funcionen correctamente.

A)

```java
class Suma {
   static int n1 = 50;
   public static void main (String[] args) {
      int n2 = 30, suma = 0, n3;
      suma = n1 + n2;
      System.out.println("La suma es: " + suma);
      suma = suma + n3;
      System.out.println(suma);
   }
}
```

B)

```java
class Suma {
   public static void main (String[] args) {
      int n1 = 5, n2 = 6;
      boolean suma = 0;
      suma = n1 + n2;
      System.out.println(La suma es = suma);
   }
}
```

C)

```java
class Cuadrado {
   public static void main (String[] args) {
      int n = 8;
      cuad = n * n;
      System.out.println("El cuadrado de " + N + " es: " + cuad);
   }
}
```

#### Ejercicio 1.15: Ejecuta de cabeza

¿Puedes adivinar qué salida por pantalla produce este programa antes de ejecutarlo? Necesitarás buscar primero qué significan los operadores += y %=

```java
class Adivinanza {
   public static void main (String[] args) {
      int num = 5;
      num += num – 1 * 4 + 1;
      System.out.println(num);
      num = 4; num %= 7 * num % 3 * 7;
      System.out.println(num);
   }
}
```

#### Ejercicio 1.16: Mi primer programa (de verdad)

Escribe un programa que calcule el área y la circunferencia de un círculo cuyo radio estará almacenado en una variable entera llamada r. Tal vez necesites buscar las fórmulas para calcular ambas magnitudes. Comprueba que el programa funciona correctamente para cualquier valor de r. La salida del programa, para r = 5, debería ser algo parecido a esto:

```text
Radio: 5.
Longitud de circunferencia: 31,42
Área de círculo:  78,54
```

#### Ejercicio 1.17: Mi segundo programa (ejercicio de dificultad elevada)

(Nota: Este ejercicio es complicado a estas alturas del curso, de modo que no te preocupes si no sabes resolverlo. Puedes volver a él más adelante y comprobarás que puedes hacerlo sin dificultad: será la prueba palpable de que estás aprendiendo).

Escribe un programa en Java que genere cinco caracteres al azar. Cuando lo hayas conseguido, modifícalo para que genere únicamente vocales al azar.
