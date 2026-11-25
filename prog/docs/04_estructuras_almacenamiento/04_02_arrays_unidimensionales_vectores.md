---
layout: page
title: 4.2. Arrays unidimensionales (vectores)
permalink: /estructuras-almacenamiento/arrays-unidimensionales-vectores/
nav_order: 2
has_children: true
parent: 4. Estructuras de almacenamiento
grandparent: Programación
---

## 4.2. Arrays unidimensionales (vectores)
{: .no_toc }

- TOC
{:toc}

Un **array** es una agrupación de muchos datos individuales del mismo tipo bajo el mismo nombre. Cada dato individual de un array es accesible mediante un índice.

El array a veces se denomina vector, tabla, matriz o arreglo. Todas esas cosas suelen referirse a lo mismo, aunque el término **vector** se prefiere para arrays de una dimensión y **tabla**, **matriz** o **arreglo** suele emplearse para arrays de más de una dimensión, pero puedes encontrar diferencias según los autores.

Para acabar de complicarlo, Java proporciona una serie de clases llamadas **colecciones** cuyos nombres son Vector, ArrayList y cosas por el estilo, cuando, en realidad, ni Vector es exactamente un vector clásico y ArrayList es un simple array. De las colecciones hablaremos al final de este tema.

Con el fin de aclararnos, cuando nosotros empleemos el término genérico array, nos estaremos refiriendo a un array convencional, no a las colecciones de Java.

Pues bien, el caso más simple de array es el **array unidimensional**, también llamado vector (insisto, no confundir con la clase Vector de Java). Por ejemplo, un array de números enteros es una colección de muchos números enteros a los que les adjudicamos un único identificador.

### 4.2.1. Declaración

La declaración de un array en Java se puede hacer de dos modos:

```java
tipo_base nombre_array[];
tipo_base[] nombre_array;
```

Por ejemplo:

```java
int serie[];
int[] serie;
```

La variable serie será un array que contendrá números enteros. Todos los números recibirán el mismo nombre, es decir, serie. Observa que aún no hemos especificado cuántos elementos contendrá el array.

Java trata a los arrays unidimensionales como objetos. Por lo tanto, para crear el array se usará esta expresión:

```java
serie = new int[5];
```

A partir de ahora, serie será un array de 5 números enteros. Se puede acceder a cada uno de los números que forman el array escribiendo a continuación del nombre un número entre corchetes. Ese número se denomina índice. Observa el siguiente ejemplo:

```java
int serie[];
serie = new int[5];
serie[2] = 20;
serie[3] = 15;
serie[4] = serie[2] + serie[3];
System.out.println(serie[4]);
```

El array serie puede almacenar hasta 5 números enteros. En su posición 2 se almacena el número 20, y en su posición 3, el 15. Luego se suman ambos valores, y el resultado se almacena en la posición 4. Finalmente, se imprime en la pantalla el resultado de la suma, es decir, 35.

Es muy útil representar los arrays unidimensionales de forma gráfica para entenderlos mejor. El array serie del ejemplo anterior se puede representar así:

| 0 | 1 | 2 | 3 | 4 | Posiciones |
|---|---|---|---|---|---|
| ? | ? | 20 | 15 | 35 | Valores |

Observa algo muy importante: el primer elemento del array tiene el índice 0, es decir, el primer elemento es serie\[0\]. Como este array tiene 5 elementos, el último será serie\[4\], no serie\[5\]. Observa también que los elementos 0 y 1 no han sido utilizados y, por lo tanto, tienen un valor desconocido, exactamente lo mismo que ocurre con cualquier variable de tipo simple que no se inicialice.

Java realiza una comprobación en tiempo de ejecución de los índices de los arrays, por lo que, si intentas usar un índice fuera del rango válido (por ejemplo, serie\[7\]), se producirá un error de ejecución.

Como es lógico, se pueden construir arrays unidimensionales cuyos elementos sean de cualquier otro tipo primitivo, como byte o double, con la única restricción de que todos los elementos sean del mismo tipo. Los arrays unidimensionales de caracteres se denominan cadenas (strings), y por sus especiales características los estudiaremos en un epígrafe posterior.

Y, por supuesto, pueden construirse arrays unidimensionales cuyos elementos sean objetos complejos, o incluso otros arrays unidimensionales. De todo esto iremos hablando en las siguientes secciones.

### 4.2.2. Operaciones con arrays unidimensionales

#### Manipulación de elementos individuales

Los arrays unidimensionales en Java pueden manipularse elemento a elemento. No se pueden modificar todos los elementos a la vez.

Para asignar valores a los elementos de un array, por lo tanto, el mecanismo es este:

```java
int[] serie = new int[5];
serie[0] = 5;
serie[1] = 3;
serie[2] = 7;
...etc...
```

La inicialización de los valores de un array también puede hacerse conjuntamente en el momento de declararlo, así:

```java
int serie[] = {5, 3, 7, 9, 14};
```

El resultado de esta declaración será un array de 5 elementos de tipo entero a los que se les asigna estos valores:

| 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 5 | 3 | 7 | 9 | 14 |

Cada elemento del array es, a todos los efectos, una variable que puede usarse independientemente de los demás elementos. Así, por ejemplo, un elemento del array serie puede usarse en una instrucción de salida igual que cualquier variable simple de tipo int:

```java
int[] serie = new int[5];
serie[0] = 21;
System.out.println(serie[0]);
```

Del mismo modo, pueden usarse elementos de array en una instrucción de entrada. Por ejemplo:

```java
int[] serie = new int[5];
serie[0] = Integer.parseInt(System.console().readLine());
serie[1] = serie[0] + 15;
System.out.println(serie[1]);
```

#### Recorrido de un array

Una forma muy habitual de manipular un array es accediendo secuencialmente a todos sus elementos, uno tras otro. Para ello, se utiliza un bucle con contador, de modo que la variable contador nos sirve como índice para acceder a cada uno de los elementos del array.

Supongamos, por ejemplo, que tenemos un array de 10 números enteros declarado llamado v, y una variable entera llamada i. Por medio de un bucle, con ligeras modificaciones, podemos realizar todas estas operaciones:

1) Inicializar todos los elementos a un valor cualquiera (por ejemplo, 0):

```java
for (i = 0; i <= 9; i++)
{
   v[i] = 0;
}
```

2) Inicializar todos los elementos con valores introducidos por teclado:

```java
for (i = 0; i <= 9; i++)
{
   printf("Escriba el valor del elemento nº %i: ", i);
   v[i] = Integer.parseInt(System.console().readLine());
}
```

3) Mostrar todos los elementos en la pantalla:

```java
for (i = 0; i <= 9; i++)
{
   System.out.println("El elemento nº " + i + " vale " + v[i]);
}
```

4) Realizar alguna operación que implique a todos los elementos. Por ejemplo, sumarlos:

```java
suma = 0;
for (i = 0; i <= 9; i++)
{
   suma = suma + v[i];
}
```

#### Los bucles for-each

Quizá te sorprenda, a estas alturas, saber que hay una variedad de bucles for que suele conocerse como bucles for-each. Son tremendamente útiles para hacer recorridos por arrays, porque te permiten prescindir de la variable índice.

Te los presento con un ejemplo. A continuación, vas a ver dos fragmentos de código completamente equivalentes: el primero, recorre un array con un bucle for convencional; el segundo hace lo mismo, pero con un bucle for-each. Presta atención a las diferencias y enseguida comprenderás cómo funcionan este tipo de bucles.

**1) Recorrido del vector con un bucle for convencional:**

```java
int numeros[] = {2, 4, 6, 8, 10, 12, 14, 16, 18, 20};
for (int i = 0; i < numeros.length; n++) {
   int n = numeros[i];
   System.out.println(n);
}
```

**2) Recorrido del mismo vector con un bucle for-each:**

```java
int numeros[] = {2, 4, 6, 8, 10, 12, 14, 16, 18, 20};
for (int n : numeros) {
   System.out.println(n);
}
```

Es más sencillo esto último, ¿verdad? Observa que, con el bucle for-each, no necesitamos la variable i (índice) para recorrer el vector. En el propio for indicamos qué variable simple va a ir obteniendo el valor de cada elemento del array en cada iteración.

El bucle for-each no solo permite recorrer los arrays de forma más sencilla, sino que es imprescindible cuando trabajar con estructuras de datos que no tienen índices. Estas estructuras, que mencionaremos más adelante, son imposibles de recorrer con un bucle for convencional.

#### Ordenación de arrays unidimensionales

Otra operación típica que se realiza con arays unidimensionales es ordenar sus elementos mediante algún criterio. Por ejemplo, un array de números enteros puede ordenarse de menor a mayor. Si el array original es este:

| 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 5 | 3 | 14 | 9 | 8 |

...después de la ordenación nos quedará este otro array:

| 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 3 | 5 | 8 | 9 | 14 |

Del mismo modo, se pueden ordenar los elementos con cualquier otro criterio: de mayor a menor, primero los pares y luego los impares, o cualquier otro que nos resulte útil para resolver un problema.

Métodos de ordenación de arrays hay muchos, desde los más simples (e ineficientes) hasta los más elaborados, y constituyen un área de estudio muy interesante dentro de la algorítmica.

En la sección de actividades volveremos sobre este asunto, pero ahora mostraremos tres métodos de ordenación muy populares:

* El método de la **burbuja** (o de intercambio directo), un método sencillo de entender pero bastante lento
* El método de **selección directa**, otro método simple e ineficiente.
* El método rápido o **quicksort**, un algoritmo elegante y recursivo que ordena arrays con asombrosa rapidez.

Podríamos explicar ahora cómo funciona cada método mediante una larga parrafada, pero probablemente no se entendería gran cosa y los algoritmos son mucho más informativos por sí mismos. De modo que estudia los tres algoritmos detenidamente para intentar comprenderlos (o, al menos, los dos primeros). Dibuja en un papel un array desordenado de pocos elementos y haz un traceo (o ejecución “a dedo”) de cada método de ordenación para comprender cómo actúa. A estas alturas del libro, deberías ser capaz de entender el funcionamiento del método de la burbuja y el de selección directa. Es posible que el método rápido no puedas comprenderlo hasta el final del libro, ya que utiliza conceptos más avanzados, como la recursividad, y además se trata de un algoritmo que no es trivial en absoluto.

(Nota: LONGITUD\_array es una constante que se supone definida en alguna otra parte del programa)

```java
// Ordenación por INTERCAMBIO DIRECTO (burbuja)
void ordenaArray(int v[])
{
  int i, j, elem;
  for (i = 1; i < LONGITUD_array; i++)
  {
     for (j = LONGITUD_array - 1; j >=i; j--)
     {
        if (v[j-1] > v[j])
        {
          elem = v[j-1];
          v[j-1] = v[j];
          v[j] = elem;
        }
     }
  }
}

// Ordenación por SELECCIÓN DIRECTA
void ordenaArray(int v[])
{
  int i, j, minimo, posicion_minimo;
  for (i = 0; i < LONGITUD_array; i++)
  {
      minimo = v[i];
      posicion_minimo = i;
      for (j=i; j < LONGITUD_array; j++)
      {
         if (v[j] < minimo)
         {
             minimo = v[j];
             posicion_minimo = j;
         }
      }
      v[posicion_minimo] = v[i];
      v[i] = minimo;
   }
}

// Ordenación rápida (QUICKSORT)
// NOTA: en esta implementación, por simplicidad, suponemos que
// el array v es un atributo de objeto.
void ordenaArray(int iz, int de)
{
  int i, j, x, w;

  i = iz;
  j = de;
  x = v[(iz+de) / 2];
  do
  {
     while (v[i] < x) i++;
     while (x < v[j]) j--;

     if (i <= j)
     {
        w = v[i];
        v[i] = v[j];
        v[j] = w;
        i++;
        j--;
     }
   }
   while (i <= j);

   w = v[i];
   v[i] = v[de];
   v[de] = w;

   if (iz < j) ordenaArray(iz, j);
   if (i < de) ordenaArray(i, de);
}
```

#### Búsqueda en arrays unidimensionales

En los arrays, como en todas las estructuras de datos que contienen muchos datos en su interior, también es habitual encontrarse con la operación de búsqueda.

La operación de búsqueda consiste en, dado un array y dado un dato cualquiera, determinar si el dato está en alguna posición del array y, si es necesario, averiguar cuál es esa posición.

La operación de búsqueda puede llegar a ser muy lenta (con el método de búsqueda secuencial, que enseguida veremos), por lo que si en un programa tenemos que realizar búsquedas en arrays grandes repetidas veces, debemos pensar el modo de lograr que las búsquedas sean más rápidas. Por fortuna, existe una forma muy simple de hacer una búsqueda en un array de manera tremendamente rápida (con el método llamado de búsqueda binaria, que también veremos). Pero esta forma tiene un problema: para que funcione, el array debe estar previamente ordenado. El proceso de ordenación, como acabamos de ver, es lento y costoso, pero, a cambio, obtendremos unos tiempos de búsqueda notablemente mejores.

Resumiendo, si necesitamos hacer búsquedas de datos en arrays unidimensionales en algún programa:

* Si las búsquedas se realizan pocas veces, o bien los arrays son pequeños, optaremos por la búsqueda secuencial, que no necesita ordenar previamente el array.
* Si las busquedas se realizan muchas veces y los arrays son de gran tamaño, optaremos por la búsqueda binaria, pero antes debemos ordenar el array con alguno de los métodos que hemos estudiado en la sección anterior.

***Búsqueda secuencial***

Consiste, simplemente, en recorrer el array desde el primer elemento hasta el último. Si encontramos el dato buscado, podemos interrumpir la búsqueda. Si no, continuaremos hasta el final del array.

Esta es una posible implementación en Java:

```java
// Búsqueda secuencial
// Buscamos el elemento “dato” en el array “v”
// Devolvemos la posición donde está “dato” o, si no lo encontramos, -1
int buscar(int v[], int dato)
{
  int i = 0;
  int x = -1;

  while ((i < LONGITUD_ARRAY) && (x == -1))
  {
     if (v[i] == dato)  // ¡Lo hemos encontrado!
          x = i;        // Anotamos en x la posición
     i++;
  }
  return x;
}
```

***Búsqueda binaria***

Para que esta búsqueda funcione, el array debe estar previamente ordenado, como ya hemos aclarado.

El método consiste en lo siguiente:

* Supongamos que v es el array y que contiene N elementos. Llamaremos iz a la posición del elemento izquierdo del array (inicialmente, iz = 0). Llamaremos de a la posición del elemento derecho del array (inicialmente, de = N-1)
* Tomamos un x igual al punto medio entre iz y de, es decir, x = (iz/de) / 2
* Miramos el elemento v\[x\]. Si es el dato que buscábamos, ya hemos terminado. Si no, pueden ocurrir dos cosas:

1) Que v\[x\] sea mayor que el dato que buscábamos. En ese caso, y dado que el array está ordenado, continuamos la búsqueda a la izquierda de x, haciendo que de = x.

2) Que v\[x\] sea menor que el dato que buscábamos. En ese caso, continuamos la busqueda a la derecha de x, haciendo iz = x.

* Repetimos desde el paso 2 hasta que encontremos el elemento buscado o hasta que iz = de (lo que significará que el elemento no está en el array)

He aquí una implementación en Java:

```java
// Búsqueda binaria
// Buscamos el elemento “busc” en el array “v”, que debe estar ordenado
// Devolvemos la posición donde está “busc” o, si no lo encontramos, -1
void buscar_binario(int v[], int busc)
{
   int izq, der, mitad, encontrado;

   // Iniciamos una búsqueda binaria
   encontrado = 0;
   izq = 0;
   der = LONGITUD_array – 1;

   while ((izq < der-1) && (encontrado == 0))
   {
    mitad = izq + ((der - izq) / 2);   // Calculamos la posición “mitad”

    if (v[mitad] == busc)   // ¡Lo hemos encontrado!
       encontrado = 1;
    if (v[mitad] > busc)    // Seguimos buscando en la mitad izquierda
       der = mitad;
    if (v[mitad] < busc)    // Seguimos buscando en la mitad derecha
       izq = mitad;
   }

   if (encontrado == 1)
     return mitad;
   else
     return -1;
}
```

El algoritmo de búsqueda es más complejo, como puede verse, pero los tiempos de búsqueda con el método binario son mucho más pequeños. Para un array de N elementos, el método secuencial necesita un promedio de N/2 pasos para localizar el elemento buscado, mientras que el método binario tarda una media de log2 N pasos. ¿Qué no parece muy impresionante? Fíjate en estos datos:

* Si el array es pequeño (por ejemplo, N = 10): la búsqueda secuencial necesita una media de 5 pasos y la búsqueda binaria necesita una media de 3 pasos.
* Si el array es mediano (por ejemplo, N = 100): la búsqueda secuencial necesita una media de 50 pasos y la búsqueda binaria necesita una media de 6 ó 7 pasos.
* Si el array es grande (por ejemplo, N = 1000), la mejora de tiempo empieza a ser notable: la búsqueda secuencial necesita una media de 500 pasos y la búsqueda binaria necesita una media de… ¡10 pasos!
* Si el array es muy grande (por ejemplo, N = 100.000), la mejora de tiempo es aún mayor: la búsqueda secuencial necesita una media de 50.000 pasos y la búsqueda binaria necesita una media de sólo 16 pasos.

La mejora en el tiempo de búsqueda es, por lo tanto, mayor cuanto mayor es el array. Por eso dijimos que la búsqueda binaria se emplea cuando los arrays son muy grandes.

### 4.2.3. Arrays como parámetros

Para pasar un array como parámetro a un método, en la llamada a la función se escribe simplemente el nombre del array. Recuerda que los arrays son objetos, y que los objetos, en Java, se pasan como direcciones de memoria.

El hecho de que a la función se le pase la dirección del array y no sus valores provoca un efecto importante: que los arrays siempre pueden modificarse en el interior del método y esa modificación afecta al exterior. Esta discusión la mantuvimos en el tema 2, así que revísala si no lo tienes claro, porque es un asunto importante. Esto mismo también sucede con los arrays multidimensionales que veremos más adelante.

Repetimos: si algún elemento del array se modifica en un método, también será modificado en el métdo desde el que fue pasado.

Por ejemplo, supongamos que serie es un array de 15 números enteros. Para pasarlo como parámetro a un método llamado metodo1() escribiríamos simplemente esto:

```java
int serie[] = new int[15];
metodo1(serie);
```

En cuanto a la definición del método, la declaración de un parámetro que en realidad es un array se hace así:

```java
void metodo1 (int serie[]);
```

**Ejemplo:** Un programa que sirve para leer 50 números por teclado, y calcular la suma, la media y la desviación típica de todos los valores. La desviación es una magnitud estadística que se calcula restando cada valor del valor medio, y calculando la media de todas esas diferencias.

Observa el siguiente programa de ejemplo detenidamente, prestando sobre todo atención al uso de los arrays unidimensionales y a cómo se pasan como parámetros.

Los números de la serie se almacenarán en un array float de 50 posiciones llamado valores. La introducción de datos en el array se hace en el método introducirValores(). Recuerda que, al modificar el array dentro del método, también se modificará en el método que lo llamó.

Después, se invoca a 3 métodos que calculan las tres magnitudes.

```java
class Estadisticas
{
   public static void main(String[] args)
   {
     float valores[] = new float[50];
     float suma, media, desviacion;

     introducirValores(valores);
     suma = calcularSuma(valores);
     media = calcularMedia(valores, suma);
     desviacion = calcularDesviacion(valores, media);
     System.out.println("La suma es " + suma);
     System.out.println("La media es " + media);
     System.out.println("La desviación es " + desviacion);
   }

   /* Lee 50 números y los almacena en el array N pasado por variable */
   private void introducir_valores(float n[])
   {
     int i;
     for (i=1; i<=49; i++)
     {
        printf("Introduzca el valor nº %d: ", i);
        n = Integer.parseInt(System.console().readLine());
     }
   }

   /* Devuelve la suma todos los elementos del array N */
   private float calcularSuma(float n[50])
   {
     int i;
     float suma;
     suma = 0;
     for (i=1; i<=49; i++)
        suma = suma + n[i];
     return suma;
   }

   /* Devuelve el valor medio de los elementos del array N.
      Necesita conocer la suma de los elementos para calcular la media */
   private float calcularMedia(float N[50], float suma)
   {
     int i;
     float media;
     media = suma / 50;
     return media;
   }

   /* Calcula la desviación típica de los elementos del array N.
      Necesita conocer la media para hacer los cálculos */
   private float calcularDesviacion(float n[50], float media)
   {
     int i;
     float diferencias;
     diferencias = 0;
     for (i=1; i<=49; i++)
         diferencias = diferencias + abs(N[i] – media) ;
     diferencias = diferencias / 50;
     return diferencias;
   }
}
```

### 4.2.4. Métodos para arrays unidimensionales

Los arrays unidimensionales, como objetos que son, disponen de varios métodos muy útiles que facilitan el trabajo con ellos. Por ejemplo, los heredados de la clase Object (véase tema 5):

* equals(): permite discernir si dos referencias son el mismo objeto.
* clone(): permite duplicar el array en profundidad.

En el tema 5 hablaremos de las peculiaridades y limitaciones de estos dos métodos, y de cómo a veces es conveniente sobreescribirlos. Pues bien, el método clone() para arrays unidimensionales está sobreescrito, y produce una copia en profundidad del array original. Por lo tanto, el array clonado tiene un contenido idéntico al original, pero está alojado en otra zona de la memoria y tienen vidas separadas. Son arrays unidimensionales de igual contenido pero distinta referencia.

Eso significa que, en el ejemplo siguiente, aunque los 3 arrays unidimensionales v1, v2 y v3 contienen los mismos valores, v1.equals(v2) devolverá false y v1.equals(v3) devolverá true:

```java
byte[] v1 ={1,2,3};
byte[] v2 = (byte[]) v1.clone();
byte[] v3 = v1;
```

Además, los arrays unidimensionales en Java tiene otros métodos propios. Citamos a continuación los más usuales:

* length: devuelve el número de elementos del array. ¡Cuidado! No es un método, sino un atributo (no lleva paréntesis)
* sort(): permite ordenar el array por casi cualquier criterio. Se puede seleccionar el rango de ordenación (para no ordenar todo el array, solo una parte) y el método.
* fill(): para rellenar de valores el array.
* binarySearch(): realiza una búsqueda binaria.

Como ves, los chicos de Sun Microsystems pensaron en todo para hacer la vida del programador más sencilla. Puedes encontrar más información detallada de estos métodos y otros en el sitio oficial de Oracle.
