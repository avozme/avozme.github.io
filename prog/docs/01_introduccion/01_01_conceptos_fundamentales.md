---
layout: page
title: 1.1. Conceptos fundamentales
permalink: /introduccion-programacion/conceptos-fundamentales/
nav_order: 1
has_children: true
parent: 1. Introducción a la programación
grandparent: Programación
---

## 1.1. Conceptos fundamentales
{: .no_toc }

- TOC
{:toc}

Vamos a hablar muy someramente de algunos **conceptos básicos** (muy pocos, en realidad) que debes tener claros **antes de empezar a programar**. Del mismo modo que nadie se lanzaría a conducir un coche sin conocer al menos lo más importante del código de circulación, ni nadie construiría su propia casa sin saber algo sobre materiales e instalaciones, es demasiado aventurado pensar que podemos programar un ordenador sin saber algunas cosas importantes sobre esos silenciosos compañeros de escritorio.

Sin embargo, si tienes tiene cierta experiencia con ordenadores o ya has programado antes, es posible que prefieras pasar al apartado 3, donde empezaremos a hablar de Java.

### 1.1.1. Programar un ordenador es como hablar con un extraterrestre

Imagínate que un buen día te tropiezas con un extraterrestre (y no es una metáfora: me refiero a un extraterrestre de verdad, o sea, de los de las películas). El extraterrestre se ha perdido de algún modo en nuestro pequeño planeta y no sabe nada sobre costumbres locales. ¿Cómo podrías comunicarte con él?

Parece, en principio, una tarea imposible. Pero existe un lenguaje que sin duda compartimos: el de las matemáticas. Según todos los indicios, los principios matemáticos son universales y, por lo tanto, verdaderos tanto aquí como en la galaxia de Andrómeda. No, no te asustes. No vamos a hablar de cálculo diferencial ni del teorema de Chaucy. Esos son asuntos fascinantes, pero no imprescindibles para aprender a programar. Nos referimos más a matemáticas del tipo dos y dos son cuatro. Así que nuestro extraterrestre debe saber que dos y dos son cuatro, aunque a las ideas de “dos”, “cuatro” y “más” las llame de otra forma.

Supongamos, para simplificar, que el extraterrestre conoce algunos rudimentos de la lengua terrícola (castellano, para más señas), lo suficiente para entender esos términos aritméticos simples (“dos”, “cuatro”, “más”, “por”, “mayor que”, “igual que”, y esas cosas). No sería difícil, por otro lado, enseñárselos. ¿Cómo podríamos, basándonos en esos términos, pedirle al extraterrestre que hiciese una tarea más complicada, como, digamos, averiguar cuál es el valor medio de una serie de diez números?

Primero, le tendríamos que decir que necesita conocer cuáles son esos diez números, ¿no? Eso ya se lo diré yo, que para eso soy el autor del hallazgo del extraterrestre. Cuando tenga los diez números, deberá sumarlos y, el resultado de esa suma, dividirlo entre diez. Así que esto es lo que le diríamos al extraterrestre, gritando mucho como cuando un japonés nos pregunta por dónde se va al Ayuntamiento:

* “Primero, me tienes que pedir los diez números”
* “Luego, cuando te los haya dado, los sumas”
* “Cuando tengas la suma, lo divides entre diez y me dices el resultado”

Formalicemos un poco lo que tendríamos que pedir al extraterrestre que hiciera:

* Paso 1: Pedir diez números (llamémosles N1, N2, N3, … N10) al terrícola.
* Paso 2: Calcular suma = N1 + N2 + N3 + … + N10
* Paso 3: Calcular media = suma / 10
* Paso 4: Comunicar el valor de media al terrícola

Pues bien, esto es un programa. Si nuestro extraterrestre es un ordenador y si los cuatro pasos anteriores los escribimos en un lenguaje un poco más formal que el que hemos empleado, tendremos un programa comprensible por el ordenador (recuerda: él es el extraterrestre, y tú el terrícola)

Podemos complicar el conjunto de órdenes que le transmitimos para pedirle al extraterrestre que haga cosas mucho más complicadas, como resolver una integral indefinida o calcular el tiempo previsto para mañana, pero, en esencia, esta es la idea.

Ahora tratemos de pedirle que haga algo un poco más complicado: que, primero, me pregunte cuántos números le voy a dar, y que luego me vaya pidiendo los números, para después calcular el valor medio de todos ellos. Tendríamos así un programa básicamente igual al anterior, pero más general, ya que no tiene por qué funcionar siempre con 10 números, sino que lo hará con cualquier cantidad de ellos.

Piénsalo un momento antes de mirar la solución. Aquí está el meollo de todo lo que vendrá luego. Ponte en el lugar del extraterrestre que, al fin y al cabo, es quien recibirá las instrucciones:

* Paso 1: Preguntar al terrícola cuántos números piensa decirme (llamar a esta cantidad A)
* Paso 2: Usar la letra S para referirme a la suma de los números que voy a empezar a pedir al terrícola enseguida. S valdrá cero inicialmente.
* Repetir A veces los pasos 3 y 4:
* Paso 3: Pedir al terrícola un número (lo llamaré N)
* Paso 4: Sumar N a los números que ya había sumado antes (S = S + N).
* Paso 5: Calcular media = S / A
* Paso 6: Comunicar al terrícola el resultado de mis cálculos (es decir, el valor de media)

Pasémosle al extraterrestre este conjunto ordenado de instrucciones y pidámosle que las siga: estaremos ejecutando el programa. ¿Que no te lo crees? Pues mira, más abajo hemos puesto ese programa escrito en un lenguaje de programación que tal vez te suene: lo llaman Java. Cuando mires el código, no dejes que los árboles te impidan ver el bosque. No es necesario que entiendas hasta el último detalle, solo intenta descubrir la espina dorsal del programa y verás que es la misma que escribíamos en castellano un poco más arriba:

```java
System.out.println("¿Cuántos números piensas decirme?");
int a = Integer.parseInt(System.console().readLine());
int i = 0, s = 0;
while (i < a) {
   System.out.println("Dime un número");
   int n = Integer.parseInt(System.console().readLine());
   s = s + n;
   i = i + 1;
}
float media = s / a;
System.out.println("La media vale: " + media);
```

### 1.1.2. Algoritmos

Técnicamente, la lista de instrucciones para nuestro extraterrestre que hemos escrito más arriba es un *algoritmo*. Para realizar cualquier programa es necesario idear previamente un algoritmo. Puede hacerse con papel y lápiz, con un programa de diseño superavanzado o en la oscuridad hermética del interior de nuestro cerebro: el cómo no importa. Lo importante es idear el algoritmo. Sin algoritmo, no existiría el programa.

Un algoritmo, por ser un poco más formales, es *una secuencia ordenada de pasos que conducen a la solución de un problema*. Los algoritmos tienen tres características fundamentales:

1) Son precisos, es decir, deben indicar el orden de realización de los pasos.

2) Están bien definidos, es decir, si se sigue el algoritmo dos veces usando los mismos datos, debe proporcionar la misma solución.

3) Son  finitos, esto es, deben completarse en un número determinado de pasos.

Por ejemplo, vamos a diseñar un algoritmo simple que determine si un número N es par o impar:

1) Inicio

2) Si N es divisible entre 2, entonces ES PAR

3) Si N no es divisible entre 2, entonces NO ES PAR

4) Fin

Si te fijas bien, este algoritmo cumple las tres condiciones enumeradas anteriormente (precisión, definición y finitud) y resuelve el problema planteado. Lógicamente, al ordenador no le podemos dar estas instrucciones tal y como las hemos escrito, sino que habrá que expresarlo en un lenguaje de programación. Al hacerlo así, habremos convertido un algoritmo en un programa. ¿Fácil, no?
