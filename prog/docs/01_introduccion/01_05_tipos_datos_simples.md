---
layout: page
title: 1.5. Tipos de datos simples
permalink: /introduccion-programacion/tipos-datos-simples/
nav_order: 5
has_children: true
parent: 1. Introducción a la programación
grandparent: Programación
---

## 1.5. Tipos de datos simples
{: .no_toc }

- TOC
{:toc}

Como vimos al definir qué es un programa de ordenador, tan importantes son las instrucciones de que consta un programa como los datos que maneja.

Los datos, como definimos al principio del tema, son representaciones de los objetos del mundo real. Esos objetos pueden ser *simples* (por ejemplo, la edad de una persona, o el número de trabajadores de una empresa) o *complejos* (por ejemplo, la flota de camiones de una empresa de transportes).

Nosotros nos referiremos ahora a los tipos de datos simples. Son importantes porque los datos más complejos se fundamentan en ellos, y es necesario informar a Java de cuáles son los tipos que vamos a usar porque necesita saberlo para reservar los recursos necesarios para almacenarlos (principalmente, memoria RAM)

Un último concepto antes de continuar: se entiende por *tipo de datos* el dominio en el que un determinado dato puede tomar un valor. Así, determinada variable puede ser de tipo “número entero”, lo que significa que sólo puede contener números sin decimales, o puede ser de tipo “cadena alfanumérica”, que significa que puede contener un número indefinido de caracteres alfanuméricos.

### 1.5.1. ¡Tipos de tipos!

Distinguir el tipo de dato de cada variable es engorroso para el programador principiante, pero es necesario para indicar al compilador o al intérprete cuánta memoria tiene que reservar para almacenar los datos del programa que se pretende ejecutar.

Pues bien, atendiendo a cómo el lenguaje maneja los tipos de datos, podemos distinguir:

* **Lenguajes con tipado dinámico**: una misma variable puede cambiar de tipo a lo largo de la ejecución del programa. Ejemplos: Perl, Python, Lisp, JavaScript, PHP.
* **Lenguajes con tipado estático**: una variable, una vez que es asignada a un tipo de datos, no puede cambiar de tipo. Es menos flexible que el tipado dinámico, pero también más eficiente. Ejemplos: C, C++, Java, Basic, Pascal.
* **Lenguajes débilmente tipados**: no hacen comprobaciones exhaustivas de tipos de datos. Así, permiten manipular los datos de determinado tipo como si fueran de otro tipo. Por ejemplo, un dato de tipo carácter puede manipularse, si al programador le conviene, como un dato numérico (ya que en el fondo los caracteres son números). Esto puede provocar resultados extraños si el programador comete un error, pero proporciona mucha flexibilidad si se usa correctamente.
* **Lenguajes fuertemente tipados**: comprueban exhaustivamente que las variables de cada tipo sólo se usan conforme a lo que ese tipo permite. Por ejemplo, no se permitirá realizar una operación de suma con caracteres. Son menos flexibles y, además, más ineficientes, puesto que deben realizar comprobaciones de tipo en tiempo de ejecución, es decir, deben introducir código máquina adicional para hacer las comprobaciones de tipo. A cambio, suelen generar programas mucho más robustos y tolerantes a fallos.

Es habitual confundir el tipado estático con el tipado fuerte, y el dinámico con el débil. En realidad, son categorías complementarias que se pueden mezclar: existen lenguajes con tipado estático y débil (como C) y otros con tipado dinámico y fuerte (como Visual Basic).

Por su parte, **Java es un lenguaje con tipado estático y fuerte**. Esto significa que las variables no pueden cambiar de tipo una vez asignado, y que se hacen comprobaciones estrictas sobre los tipos en tiempo de ejecución.

### 1.5.2. Tipos de datos primitivos en Java

En Java, se llama “tipo de datos primitivo” a lo que en otros lenguajes se llama “tipo de datos simple” (en realidad, estos tipos primitivos son clases, pero como aún no hemos visto las clases, no te preocupes de ello por el momento). Cada tipo de datos, además, tiene asociado un conjunto de operaciones para manipularlos.

Cada tipo de datos, insistimos, dispone de una representación interna diferente en el ordenador; por eso es importante distinguir entre tipos de datos a la hora de programar.

Los tipos primitivos de Java son:

* Números enteros
* Números reales
* Caracteres
* Lógicos

Así, por ejemplo, en el caso de un programa de gestión de nóminas, la edad de los empleados será un dato de tipo número entero, mientras que el dinero que ganan al mes será un dato de tipo número real.

#### Números enteros

Es probablemente el tipo más sencillo de entender. Los datos de tipo entero sólo pueden tomar como valores:

..., -4, -3, -2, -1, 0, 1, 2, 3, 4, …

Como el ordenador tiene una memoria finita, la cantidad de valores enteros que puede manejar también es finita y depende del número de bits que emplee para ello (recuerda que el ordenador, internamente, representa todos los datos en binario).

Además, los enteros pueden ser con signo y sin signo. Si tienen signo, se admiten los números negativos; si no lo tienen, los números sólo pueden ser positivos (sería más correcto llamarlos números naturales).

(Los enteros con signo se almacenan en binario en complemento a uno o en complemento a dos. No nos detendremos en este curso a detallar en qué consisten esas representaciones).

Por lo tanto:

* Si se utilizan 8 bits para codificar los números enteros, el rango de valores permitido irá de 0 a 255 (sin signo) o de -128 a +127 (con signo).
* Si se utilizan 16 bits para codificar los números enteros, el rango será de 0 a 65535 (sin signo) o de -32768 a 32767 (sin signo).
* Si se utilizan 32 bits, el rango será de 0 a más de 4 mil millones (sin signo), o de menos dos mil millones a más dos mil millones (aproximadamente) con signo.
* Si se utilizan 64, 128 bits o más, se pueden manejar números enteros mayores. Puedes calcular los rangos de números resultantes y sentir escalofríos.

Los tipos enteros primitivos en Java son:

* **byte**: entero de 8 bits con signo.
* **short**: entero de 16 bits con signo.
* **int**: entero de 32 bits con signo.
* **long**: entero de 64 bits con signo.

Estas representaciones son independientes de la plataforma, a diferencia de lo que ocurre con otros lenguajes, en los que un tipo de datos puede tener una longitud distinta en cada sistema.

#### Números reales

El tipo de dato primitivo llamado *número real* permite representar números con decimales. La cantidad de decimales de un número real puede ser infinita, pero al ser el ordenador una máquina finita es necesario establecer un número máximo de dígitos decimales significativos.

La representación interna de los números reales se denomina coma flotante (también existe la representación en coma fija, pero no es habitual). La coma flotante es una generalización de la notación científica convencional, consistente en definir cada número con una mantisa y un exponente.

La notación científica es muy útil para representar números muy grandes economizando esfuerzos. Por ejemplo, el número 129439000000000000000 tiene la siguiente representación científica: 1,29439 x 10<sup>20</sup>

Pero el ordenador representaría este número siempre con un 0 a la izquierda de la coma, así: 0,129439 x 10<sup>21</sup>

Pues bien: la *mantisa* es el número situado en la posición decimal (129439) y el *exponente* es 21.

La notación científica es igualmente útil para números decimales muy pequeños. Por ejemplo, el número 0,0000000000000000000259 tiene esta notación científica: 2,59 x 10<sup>-23</sup>

Y el ordenador lo representará así: 0,259 x 10<sup>-22</sup>. En este caso, 259 es la mantisa y -22 el exponente.

Internamente, el ordenador reserva varios bits para la mantisa y otros más para el exponente. Como en el caso de los números reales, la magnitud de los números que el ordenador pueda manejar estará directamente relacionada con el número de bits reservados para su almacenamiento.

Java dispone de dos tipos primitivos para manejar números reales:

* **float**: coma flotante de 32 bits (1 bit de signo, 8 de exponente y 24 de mantisa)
* **double**: coma flotante de 64 bits (1 bit de signo, 11 de exponente y 52 de mantisa)

#### Overflow

Cuando se realizan operaciones con números (tanto enteros como reales), es posible que el resultado de una de ellas dé lugar a un número fuera del rango máximo permitido. Por ejemplo, si tenemos un dato de tipo entero sin signo de 8 bits cuyo valor sea 250 y le sumamos 10, el resultado es 260, que sobrepasa el valor máximo (255).

En estos casos, estamos ante un caso extremo denominado overflow o desbordamiento. Los ordenadores pueden reaccionar de forma diferente ante este problema, dependiendo del sistema operativo y del lenguaje utilizado. Algunos lo detectan como un error de ejecución del programa, mientras que otros lo ignoran, convirtiendo el número desbordado a un número dentro del rango permitido pero que, obviamente, no será el resultado correcto de la operación, por lo que el programa probablemente fallará.

En el caso de Java, la JVM proporcionará un error en tiempo de ejecución si se produce un desbordamiento. Ese error puede capturarse mediante una excepción para tratarlo adecuadamente. Veremos más adelante como hacer todo esto.

#### Caracteres y cadenas

El tipo de dato *carácter* sirve para representar datos alfanuméricos. El conjunto de elementos que puede representar está estandarizado según diferentes tablas de código (ASCII o Unicode). El estándar más antiguo es ASCII, que consiste en una combinación de 7 u 8 bits asociada a un carácter alfanumérico concreto, pero que está siendo sustituido por sus limitaciones en la representación de caracteres no occidentales.

Java proporciona el tipo **char**, de 16 bits, para manejar caracteres.

Las combinaciones de 7 bits del ASCII clásico dan lugar a un total de 127 valores distintos (desde 0000000 hasta 1111111). En Java, se siguen reservando esos 127 valores para la codificación ASCII. El resto, sirve para almacenar los caracteres en formato Unicode. Los caracteres válidos que pueden almacenarse en una variable tipo char son:

* Las letras minúsculas: 'a', 'b', 'c' ... 'z'
* Las letras mayúsculas: 'A', 'B', 'C' ... 'Z'
* Los dígitos: '1', '2', '3' ...
* Caracteres especiales o de otros idiomas: '$', '%', '¿', '!' , 'ç'...

Nótese que no es lo mismo el valor entero 3 que el carácter '3'. Para distinguirlos, usaremos siempre comillas para escribir los caracteres.

Los datos tipo carácter sólo pueden contener UN carácter. Una generalización del tipo carácter es el tipo cadena de caracteres, utilizado para representar series de varios caracteres. Éste, sin embargo, es un objeto complejo y será estudiado más adelante. Sin embargo, las cadenas se utilizan tan a menudo que no podremos evitar usarlas en algunos ejercicios antes de estudiarlas a fondo.

#### Datos lógicos

El tipo dato *lógico*, también llamado booleano en honor a George Boole (un matemático británico que desarrolló en el siglo XIX una rama del álgebra llamada lógica o de Boole) es un dato que sólo puede tomar un valor entre dos posibles.

Esos dos valores son:

* Verdadero (en inglés, *true*)
* Falso (en inglés, *false*)

Este tipo de datos se utiliza para representar alternativas del tipo sí/no. En algunos lenguajes, el valor false se representa con el número 0 y el valor true con el número 1 (o con cualquier número distinto de 0).

Lo que ahora es importante comprender es que los datos lógicos contienen información binaria. Esto ya los hace bastante notables, pero la mayor utilidad de los datos lógicos viene por otro lado: son el resultado de todas las operaciones lógicas y relacionales, como veremos en el siguiente epígrafe.

En Java, los datos booleanos se manejan mediante el tipo **boolean**.

#### Conversiones de tipo (casting)

Java es un lenguaje fuertemente tipado, por lo que suele reaccionar mal ante el intento de mezclar tipos de datos distintos en la misma expresión.

En general, en estos casos se puede hablar de dos tipos de conversión de datos:

*A) Conversiones implícitas*: se realizan de forma automática al mezclar tipos de datos. En Java solo puede hacerse si la variable receptora del resultado tiene más precisión que las variables situadas en la expresión. Por ejemplo, puede asignarse un int a un long, pero no al revés:

```java
long a = 1, b = 7;
int x = 3, y = 6;
a = x;   // Esta asignación funcionará
y = b;   // Esta asignación fallará
```

*B) Conversiones explícitas*: el programador especifica mediante el código la conversión de un tipo en otro, indicando el nuevo tipo entre paréntesis durante a asignación. Este proceso se denomina *casting* y se muestra en el siguiente ejemplo:

```java
int x = 5;
byte y;
y = (byte)x; // La variable entera x se convertirá a byte
```

Como un int puede contener números más grandes que un byte, esta última conversión puede suponer la pérdida de parte de la información y debe ser, en general, evitada.

Nuevamente, si no comprendes todo lo que se hace en los códigos de ejemplo que acabamos de mostrar, no te agobies. Puedes echar un vistazo al apartado 5.4.2 ahora y luego regresar aquí. Es habitual tener que saltar adelante y atrás en los libros de aprendizaje de la programación. No se pueden leer del tirón como si fueran novelas, qué le vamos a hacer: así es la dura vida del programador principiante.

### 1.5.3. Operaciones con datos

Como dijimos más atrás, los tipos de datos se caracterizan por la clase de objeto que representan y por las operaciones que se pueden hacer con ellos. Los datos que participan en una operación se llaman operandos, y el símbolo de la operación se denomina operador. Por ejemplo, en la operación entera 5 + 3, los datos 5 y 3 son los operandos y "+" es el operador.

Podemos clasificar las operaciones básicas con datos en dos grandes grupos: las operaciones aritméticas y las operaciones lógicas.

#### Operaciones aritméticas

Son análogas a las operaciones matemáticas convencionales, aunque cambian los símbolos. Se emplean, en general, con datos de tipo entero o real:

| Operación | Operador |
|---|---|
| suma | + |
| resta | - |
| multiplicación | \* |
| división | / |
| módulo (resto) | % |

Seguramente la operación módulo (%) es la única que no te suena de nada. Sirve para calcular el resto de la división entera. Es decir, si divides un número entero entre otro (por ejemplo, 5 entre 2), el cociente será otro número entero (2), y el resto será 1. Pues bien, el operador / te proporciona el cociente, y el operador % te proporciona el resto. Es un operador muy útil en una gran diversidad de circunstancias, como verás pronto.

El tipo del resultado de cada operación dependerá del tipo de los operandos. Por ejemplo, si sumamos dos números enteros, el resultado será otro número entero. En cambio, si sumamos dos números reales, el resultado será un número real. La suma de un número entero con otro real no está permitida en muchos lenguajes, entre ellos Java, así que intentaremos evitarla.

Aquí tenemos algunos ejemplos de operaciones aritméticas con números enteros y reales:

| Operandos | Operador | Operación | Resultado |
|---|---|---|---|
| 35 y 9 (enteros) | + | 35 + 9 | 44 (entero) |
| 35 y 9 (enteros) | – | 35 – 9 | 26 (entero) |
| 35 y 9 (enteros) | \* | 35 \* 9 | 315 (entero) |
| 35 y 9 (enteros) | / | 35 / 9 | 3 (entero) |
| 35 y 9 (enteros) | % | 35 % 9 | 8 (entero) |
| 8,5 y 6,75 (reales) | + | 8,5 + 6,75 | 15,25 (real) |
| 8,5 y 6,75 (reales) | - | 8,5 - 6,75 | 1,75 (real) |
| 8,5 y 6,75 (reales) | \* | 8,5 \* 6,75 | 57,375 (real) |
| 8,5 y 6,75 (reales) | / | 8,5 / 6,75 | 1,259 (real) |

Nótese que el operador "–" también se usa para preceder a los números negativos, como en el álgebra convencional.

Hay, además, otros dos operadores aritméticos muy utilizados:

* Operador incremento (++): Se utiliza para aumentar en una unidad el valor de una variable numérica entera. Por ejemplo, x++ es equivamente a x = x + 1.
* Operador decremento: (–). Se utiliza para disminuir en una unidad el valor de una variable numérica entera. La expresión x-- es equivamente a x = x – 1.

#### Operaciones lógicas (o booleanas)

Estas operaciones sólo pueden dar como resultado verdadero o falso, es decir, su resultado debe ser un valor lógico.

Hay dos tipos de operadores que se utilizan en estas operaciones: los operadores de relación y los operadores lógicos.

**1) Operadores de relación**. Son los siguientes:

| Operación | Operador |
|---|---|
| menor que | \< |
| mayor que | \> |
| igual que | == |
| menor o igual que | \<= |
| mayor o igual que | \>= |
| distinto de | != |

Los operadores de relación se pueden usar con todos los tipos de datos simples: entero, real, carácter o lógico. El resultado será verdadero si la relación es cierta, o falso en caso contrario.

Aquí tienes algunos ejemplos:

| Operandos | Operador | Operación | Resultado |
|---|---|---|---|
| 35, 9 (enteros) | \> | 35 > 9 | verdadero |
| 35, 9 (enteros) | \< | 35 \< 9 | falso |
| 35, 9 (enteros) | == | 35 == 9 | falso |
| 35, 9 (enteros) | != | 35 != 9 | verdadero |
| 5, 5 (enteros) | \< | 5 \< 5 | falso |
| 5, 5 (enteros) | \<= | 5 \<= 5 | verdadero |
| 5, 5 (enteros) | != | 5 != 5 | falso |
| "a", "c" (caracteres) | == | 'a' == 'c' | falso |
| "a", "c" (caracteres) | \>= | 'a' > 'c' | falso |
| "a", "c" (caracteres) | \<= | 'a' \<= 'c' | verdadero |

En cuanto a los datos lógicos, se considera, por convenio, que "falso" es menor que "verdadero". Por lo tanto:

| Operandos | Operador | Operación | Resultado |
|---|---|---|---|
| verdadero, falso | \> | verdadero > falso | verdadero |
| verdadero, falso | \< | verdadero \< falso | falso |
| verdadero, falso | == | verdadero == falso | falso |

**2) Operadores lógicos**. Los operadores lógicos son and (y), or (o) y not (no). Sólo se pueden emplear con tipos de datos lógicos.

El operador and, que también podemos llamar y, se escribe en Java como &&, y da como resultado verdadero sólo si los dos operandos son verdaderos:

| Operandos | Operador | Operación | Resultado |
|---|---|---|---|
| verdadero, falso | && | verdadero && falso | falso |
| falso, verdadero | && | falso && verdadero | falso |
| verdadero, verdadero | && | verdadero && verdadero | verdadero |
| falso, falso | && | falso && falso | falso |

El operador or (también nos vale o) da como resultado verdadero cuando al menos uno de los dos operandos es verdadero. En Java se escribe \| \|

| Operandos | Operador | Operación | Resultado |
|---|---|---|---|
| verdadero, falso | \|\| | verdadero \|\| falso | verdadero |
| falso, verdadero | \|\| | falso \|\| verdadero | verdadero |
| verdadero, verdadero | \|\| | verdadero \|\| verdadero | verdadero |
| falso, falso | \|\| | falso \|\| falso | falso |

El operador not (o no), que se escribe !, es uno de los escasos operadores que sólo afectan a un operando (operador monario), no a dos (operador binario). El resultado es la negación del valor del operando, es decir, que le cambia el valor de verdadero a falso y viceversa:

| Operando | Operador | Operación | Resultado |
|---|---|---|---|
| verdadero | ! | ! verdadero | falso |
| falso | ! | ! falso | verdadero |

#### Otros operadores

Existen otros operadores que se usan en circunstancias más minoritarias, tales como el operador lógico XOR (^), el operador complemento a 1 (~) o los operadores de desplazamiento de bits (\<\<, >>, >>>, etc). Aunque tienen su indudable utilidad, no son imprescindibles en un libro de introducción a la programación y solo se verán en los casos en los que sean necesarios. Puedes encontrar abundantes referencias en internet sobre este asunto pero, sinceramente, con los tipos que hemos visto tienes más que de sobra por ahora.

Ya te has machacado bastante con los tipos de datos, pero aún nos quedan un par de cosas que aclarar antes de pasar al tema 2 y empezar a construir nuestras primeras clases en Java.

#### Prioridad de los operadores

Es habitual encontrar varias operaciones juntas en una misma línea. En estos casos es imprescindible conocer la prioridad de los operadores, porque las operaciones se calcularán en el orden de prioridad y el resultado puede ser muy distinto del esperado. Por ejemplo, en la operación 6 + 4 / 2, no es lo mismo calcular primero la operación 6 + 4 que calcular primero la operación 4 / 2.

La prioridad de cálculo respeta las reglas generales del álgebra. Así, por ejemplo, la división y la multiplicación tienen más prioridad que la suma o la resta. Pero el resto de prioridades pueden diferir de manera imporante de un lenguaje de programación a otro. Como nosotros vamos a usar C, emplearemos las prioridades de C, que son las siguientes:

| Operador | Prioridad |
|---|---|
| ! --  ++ | máxima |
| \*  /  % |   |
| \+ - |   |
| \< \<= > >= |   |
| !=  == |   |
| && |   |
| \|\| |   |
| = | mínima |

La prioridad del cálculo se puede alterar usando paréntesis, como en el álgebra convencional. Los paréntesis se pueden anidar tantos niveles como sean necesarios. Por supuesto, a igualdad de prioridad entre dos operadores, la operación se calcula de izquierda a derecha, en el sentido de la lectura de los operandos.

En general, es una excelente idea hacer explícita la prioridad mediante paréntesis y no dejarla a merced de los deseos del lenguaje.

Aquí tenemos algunos ejemplos de operaciones conjuntas y su resultado según el orden de prioridad que hemos visto:

| Operación | Resultado |
|---|---|
| 6 + 4 / 2 | 8 |
| (6 + 4) / 2 | 5 |
| (33 + 3 \* 4) / 5 | 9 |
| 2 ^ 2 \* 3 | 12 |
| 3 + 2 \* (18 – 4 ^ 2) | 7 |
| 5 + 3 \< 2 + 9 | verdadero |
| 2 + 3 \< 2 + 4 y 7 > 5 | verdadero |
| "A" > "Z" o 4 / 2 + 4 > 6 | falso |
| "A" > "Z" o 4 / (2 + 2) \<= 6 | verdadero |

#### ¿Y las operaciones más complejas?

Además de todas estas operaciones artiméticas, lógicas y relacionales, los lenguajes de programación disponen de mecanismos para realizar operaciones más complejas con los datos, como, por ejemplo, calcular raices cuadradas, logaritmos, senos, cosenos, redondeo de números reales, etc.

Todas estas operaciones (y muchas más) se realizan a través de objetos predefinidos de la biblioteca de clases de Java. Cuando llegue el momento, ya veremos en detalle muchas clases de esa biblioteca y cómo se usan, y aprenderemos a hacer las nuestras. Por ahora nos basta saber que algunas de ellas sirven para hacer cálculos más complejos que una simple suma o una división.

La ejecución de estos métodos predefinidos requiere el uso de una clase de la biblioteca estándar llamada Math, porque en ella se agrupan todos los métodos de índole matemática. Al método se le pasarán los parámetros necesarios para que haga sus cálculos, y nos devolverá el resultado.

Estas son algunos de los métodos que nos pueden resultar muy útiles hasta que veamos en profundidad la biblioteca de clases:

| Método | Descripción |
|---|---|
| Math.abs(x) | valor absoluto de x |
| Math.sin(x) | seno de x (en radianes) |
| Math.cos(x) | coseno de x (en radianes) |
| Math.exp(x) | e<sup>x</sup> |
| Math.log(x) | logaritmo neperiano de x |
| Math.log10(x) | logaritmo decimal de x |
| Math.round(x) | redondea el número x al valor entero más próximo |
| Math.sqrt(x) | raíz cuadrada de x |
| Math.pow(b,e) | b<sup>e</sup> |
| Math.random() | genera un número al azar entre 0 y 1 |

Aquí tienes algunos ejemplos de aplicación de estas funciones sobre datos reales:

| Operación | Resultado |
|---|---|
| Math.abs(-5) | 5 |
| Math.abs(6) | 6 |
| Math.round(5.7) | 6 |
| Math.round(5.2) | 5 |
| Math.pow(2,8) | 64 |
| Math.sqrt(64) | 8 |

### 1.5.4. Constantes y variables

Un dato constante (o, simplemente, "una constante") es un dato de un programa cuyo valor no cambia durante la ejecución. Por el contrario, un dato variable (o, simplemente, "una variable") es un dato cuyo valor sí cambia en el transcurso del programa.

#### Identificadores

A las constantes y variables se les asigna un identificador alfanumérico, es decir, un nombre. Por lo tanto, es necesario disinguir entre el identificador de una variable y su valor. Por ejemplo, una variable llamada x puede contener el valor 5. En este caso, x es el identificador y 5 el valor de la variable.

Los identificadores o nombres de variable deben cumplir ciertas reglas que, aunque varían de un lenguaje a otro, podemos resumir en que:

* Deben empezar por una letra y, en general, no contener símbolos especiales excepto el subrayado ("\_")
* No deben coincidir con alguna palabra reservada del lenguaje, tales como class o function.

| Identificador | ¿Es válido? |
|---|---|
| x | Sí |
| 5x | No, porque no empieza por una letra |
| x5 | Sí |
| pepe | sí |
| \_pepe | No, porque no empieza por una letra |
| pepe\_luis | Sí |
| pepe!luis | No, porque contiene caracteres especiales (!) |
| raiz | No, porque coincide con la función raiz(x) |

Las constantes también deben tener un identificador. Por cuestión de estilo, en Java los identificadores de las constanes se escriben en MAYÚSCULA, y, los de las variables, en minúscula. Pero solo es una regla de estilo: conveniente, pero no imprescindible. En cada organización pueden tener sus propias reglas.

#### Declaración y asignación

Las variables, si son simples, tienen que ser de un tipo de datos determinado, es decir, debemos indicar explícitamente qué tipo de datos va a almacenar a lo largo del programa. Y, si son complejas, deben ser instancias de una clase concreta, aunque esto ya lo explicaremos más adelante.

Por ahora, recuerda esto: es imprescindible indicar cuál va a ser el identificador de la variable, y qué tipo de datos va a almacenar. A esto se le llama declarar la variable.

Una declaración de variables en Java será algo así:

```java
int x;
double y;
char z;
```

x, y, z son los identificadores de variable. Es necesario declararlas porque, como vimos, el ordenador maneja internamente cada variable de una forma diferente: en efecto, no es lo mismo una variable entera de 8 bits con signo que otra real en coma flotante de 64 bits. El compilador debe saber de antemano qué variables va a usar el programa y de qué tipo son para poder asignarles la memoria necesaria cuando comience la ejecución y para saber qué operaciones nos permitirá hacer con esa variable.

Para adjudicar un valor a una variable, se emplean las sentencias de asignación, que tienen esta forma:

```java
x = 5;
y = 7.445;
z = 'J';
```

A partir de la asignación, pueden hacerse operaciones con las variables exactamente igual que se harían con datos. Por ejemplo, la operación x + x daría como resultado 10. A lo largo del programa, la misma variable x puede contener otros valores (siempre de tipo entero) y utilizarse para otras operaciones. Por ejemplo:

```java
int x;
int y;
int z;
x = 8;
y = 2;
z = x / y;
x = 5;
y = x + z;
```

Después de esta serie de operaciones, realizadas de arriba a abajo, la variable x contendrá el valor 5, la variable y contendrá el valor 9 y, la variable z, el valor 4.

En cambio, las constantes son valores que nunca cambian. Sólo se les puede asignar valor una vez, ya que, por su propia naturaleza, son invariables a lo largo del programa.

En Java, una constante se distingue con el modificador **final** colocado antes de la declaración, y la asignación debe hacerse en ese mismo momento. Por ejemplo:

```java
final PI = 3.141592;
```

#### El modificador static

En la declaración de una variable o una constante aparece a menudo la palabra static. Por ejemplo:

```java
static int x;
final static PI = 3.141592;
```

El modificador *static* significa que esa variable o constante solo se crearán una vez en toda la ejecución del programa, aunque aparezcan declaradas varias veces. También es aplicable, como veremos, a métodos, y resulta muy conveniente en una enorme diversidad de situaciones.

No te preocupes demasiado por ello. Cuando estemos preparados, explicaremos ese modificador con detalle. Por ahora, solo será un molesto compañero de viaje que aparecerá aquí y allá en nuestros programas sin saber muy bien por qué.

#### Vida y ámbito de las variables

Las variables en Java son, por definición, todas *locales* al bloque en el que se han declarado, entendiendo por bloque a cualquier conjunto de instrucciones enmarcado entre una llave { y otra llave }

Esto quiere decir que la variable sólo existirá dentro del bloque y se destruirá cuando el bloque finalice, resultando inaccesible al resto del código. Estas variables no pueden ser declaradas como static.

En cambio, las variables miembros de una clase son accesibles en todo el código de la clase, y sí pueden ser declaradas como static.

Veámoslo con un ejemplo:

```java
class Prueba {
   static int n = 50;   // Variable miembro de la clase.
                        // Puede ser static (de hecho, lo es)

   public static void main(String[] args) {
      int m = 5, r = 0;   // Variables locales.
                          // No pueden ser static.
      r = n * m;
      System.out.println("El resultado es: " + r);
   }

   public void otro_metodo() {
      int x = 2, r = 0;   // Más variables locales
      r = n + x + m;      // ¡Esta asignación fallará!
      System.out.println("El resultado es: " + r);
   }
}
```

¡Alto! ¡No desesperes! ¿Que no entiendes lo que pone ahí arriba? Ni falta que hace. Aún no sabes programar, ¿qué esperabas? ¿Que después de leer un puñado de páginas sobre gramática inglesa podrías ver la saga completa de Star Wars en versión original y apreciar los sutiles matices de la voz de James Earl Jones?

No, esto no funciona así. Déjame que te lo recuerde: aprender a programar es difícil, y no lo entenderás todo a la primera. Solo hay una regla que funciona: perseverancia. Solo haz esta prueba: continúa leyendo, haz los ejercicios propuestos (al menos, unos cuantos), y termina el tema 2. Después regresa a este código que ahora puede parecerte ininteligible, y verás cómo lo entiendes mucho mejor que ahora. Conclusión: ¡estás aprendiendo! Pero no de forma milagrosa, sino como se aprende en la vida real: poco a poco, con tiempo y dedicación.

Volvamos al código fuente que aparece ahí arriba. Es una clase de ejemplo. ¿No sabes lo que es una clase? De momento no pasa nada. Dentro de la clase hay un par de bloques de código llamados métodos. Los métodos tienen nombre: uno se llama main() y, el otro, otro\_metodo() (ya sé, ya sé, no es muy original; iba a ponerle de nombre Rumpelstikin, pero pensé que iba a despistar más todavía). Y los métodos tienen dentro código fuente, encerrado entre llaves ({ y }), y, como parte del código fuente, tienen variables.

Ahora mira de nuevo el código. Encuentra las variables. Hay comentarios que las acompañan para ayudar en la lectura. ¿Lo ves? No es tan difícil.

La variable n es una variable de la clase, por lo que puede ser usada dentro del bloque del método main() o en el de otro\_metodo() sin problema. Está disponible en todos los métodos que pertenezcan a esta clase.

Sin embargo, las variables locales m o r no pueden ser usadas fuera de su ámbito. Por eso fallará la asignación r = n + x + m de otro\_metodo(): la variable m es local al método main(), y no puede ser accedida desde otro\_metodo()

En cambio, sí puede usarse la variable r en otro\_metodo(), pero no es la misma variable que en main(), sino otra diferente: observa que se declara r como variable local en otro\_metodo(). El hecho de que tenga el mismo nombre que la variable r de main() no significa que sean la misma variable, sino que hemos reutilizado el nombre del identificador.

### 1.5.5. Expresiones

Una expresión es una combinación de constantes, variables, operadores, métodos y expresiones literales, tales como 5 o 28.33. Es decir, se trata de operaciones aritméticas o lógicas en las que se pueden combinar todos los elementos vistos hasta ahora, y que resultan evaluables por la máquina para proporcionar un resultado único.

Por ejemplo:

```text
(5 + x) / 2
```

En esta expresión, aparecen dos constantes literales (5 y 2), una variable (x) y dos operadores (+ y /), además de los paréntesis, que sirven para alterar la prioridad de las operaciones. Lógicamente, para resolver la expresión, es decir, para averiguar su resultado, debemos conocer cuál es el valor de la variable x. Supongamos que la variable x tiene el valor 7. Entonces, el resultado de la expresión es 6. El cálculo del resultado de una expresión se suele denominar *evaluación de la expresión*.

Otro ejemplo más complejo:

```text
( - b  + Math.sqrt(Math.pow(b,2) – 4 * a * c)) / (2 * a)
```

Esta expresión tiene tres variables (a, b y c), 3 operadores (–, + y \*, aunque algunos aparecen varias veces), 2 constantes literales (2 y 4, apareciendo el 2 dos veces) y dos métodos (sqrt y pow, que calculan la raíz cuadrada y la potencia respectivamente). Si el valor de las variables fuera a = 2, c = 3 y b = 4, al evaluar la expresión el resultado sería –0.5

La forma más habitual de encontrar una expresión es combinada con una sentencia de asignación a una variable. Por ejemplo:

```java
y = (5 + x) / 2;
```

En estos casos, la expresión (lo que hay a la derecha del signo "=") se evalúa y su resultado es asignado a la variable situada a la izquierda del "=". En el ejemplo anterior, asumiendo que la variable x vale 7, la expresión (5 + x) / 2 tendría el valor 6, y, por lo tanto, ese es el valor que se asignará a la variable y.
