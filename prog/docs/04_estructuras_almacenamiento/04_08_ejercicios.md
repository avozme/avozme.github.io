---
layout: page
title: 4.8. Ejercicios propuestos
permalink: /estructuras-almacenamiento/ejercicios/
nav_order: 8
has_children: true
parent: 4. Estructuras de almacenamiento
grandparent: Programación
---

## 4.8. Ejercicios propuestos

Aquí va la batería de ejercicios propuestos. Como en anteriores temas, te recomendamos que primero trates de hacerlos tú antes de recurrir al profesor (o a una IA) para ver una solución. ¡Esto es importantísimo!

No es necesario que los hagas todos, solo los que te parezcan más interesantes. También puedes construir otros programas parecidos que surjan de tus intereses. Recuerda que mantenerse motivado es fundamental.

En algunos problemas se indica qué tipo de colección debes usar, pero en muchos otros, no, así que puedes utilizar indistintamente arrays estáticos o colecciones de tipo `ArrayList`, `HashMap` o `Vector`. Te aconsejamos que empieces por arrays estáticos, pues son más fáciles de manipular, y que solo des el salto a las colecciones cuando te sientas preparado y te apetezca probar algo más elaborado.

### BLOQUE I: Ejercicios de arrays unidimensionales

#### Ejercicio 4.1: Inicializar array

Escribe un programa en Java que defina dos arrays unidimensionales de 100 números enteros, uno llamado `pares` y otro `impares`.

* Inicializa el array pares con los 100 primeros números pares positivos (es decir, `pares[0] = 2`, `pares[1] = 4`, `pares[2] = 6`, etc).
* Inicializa el array impares con los 100 primeros números impares positivos (es decir, `impares[0] = 1`, `impares[1] = 3`, `impares[2] = 5`, etc).

Imprímelo todo por la consola para comprobar que lo has hecho correctamente.

#### Ejercicio 4.2: Contador de letras

Crea una clase `ContadorLetras` que contenga un array de 100 caracteres (`char[] letras`) y cuatro métodos:

* `rellenar()`: Rellena el array con letras aleatorias (A-Z).
* `mostrar()`: Muestra por la consola el contenido del array.
* `contarVocales()`: devuelve el número de vocales que hay en el array.
* `contarConsonantes()`: devuelve el número de consonantes que hay en el array.

Crea otra clase, que llamaremos `ContadorLetrasMain`, que debe instanciar un objeto de tipo `ContadorLetras`, mostrar el array generado y mostrar además el número total de vocales y consonantes.

#### Ejercicio 4.3: Lotería primitiva

La lotería primitiva es un juego en el que se eligen de un bombo 6 números al azar entre 1 y 49. Los jugadores apuestan por una combinación de 6 números y, si alguien acierta la combinación ganadora, se lleva el premio gordo.

Vamos a escribir una clase `Loteria` con dos métodos que pueda generar combinaciones para jugar a la lotería primitiva y de comprobar si hemos ganado algún premio, y otra clase `LoteriaMain` que pida al usuario una apuesta de 6 números y luego use la clase Loteria para comprobar cuántos números ha acertado.

Por lo tanto, la clase `Loteria` necesitará:

* Un atributo `int[6] loteria` para almacenar la combinación ganadora.
* Un método void `generarCombinacion()` que genere al azar una combinación para jugar a la lotería primitiva asegurándose de que ningún número se repite. La guardará en el array loteria.
* Un método `int comprobarCombinacion(int[] combinacion)` que reciba la combinación por la que apuesta el usuario y la compare con la ganadora. Devolverá el número de aciertos.

#### Ejercicio 4.4: Estadística

Escribe un programa que pida al usuario 10 números enteros y calcule el valor medio de todos ellos, mostrando luego en la pantalla los números que están por encima de la media y los que están por debajo de ella. Utiliza arrays y trata de pensar en cómo lo resolverías sin arrays. ¿Y si fueran 100 números, o 1000, en lugar de 10?

#### Ejercicio 4.5: Ordenar array gigante

Escribe una clase `ArrayGigante` que tenga como atributo un array de un millón de números enteros. Añade estos dos métodos:

* `rellenarArray()`: inicializará el array con valores aleatorios entre 0 y 2.000.000.
* `ordenarArray()`: ordenará los elementos del array de menor a mayor, de manera que el que ocupe la posición 0 sea el menor de todos, el de la posición 1 sea el siguiente, y así sucesivamente. No utilices los métodos de ordenación de la biblioteca de Java, sino que debes idear un método de ordenación tú mismo/a.

Crea otra clase `PruebaArrayGigante` que, en el método `main()`, instancie un objeto de tipo `ArrayGigante`, lo rellene y lo ordene. Busca la manera de medir cuántos milisegundos tarda la operación de ordenación para que el propio programa te lo diga.

#### Ejercicio 4.6: Buscar en array gigante

Añade al método `main()` del programa anterior el código necesario para preguntar al usuario un número entre 0 y 2.000.000.

El programa debe localizar ese número en el array, comunicando al usuario la posición que ocupa (si lo encuentra) o un mensaje de error (si no lo encuentra). 

De nuevo, trata de medir el tiempo de ejecución de la operación de búsqueda.

Por último, te animo a que construyas una versión alternativa de la clase ArrayGigante que utilice ArrayList en lugar de arrays estáticos y a que compares los tiempos de ejecución. ¿Será cierto que el ArrayList es más lento que el array estático? ¡Es tu ocasión para comprobarlo por ti mismo!

#### Ejercicio 4.7: Gestión de temperaturas

Supongamos que somos unos aficionados a la meteorología y que llevamos varios años registrando en una estación meteorológica casera las temperaturas máxima y mínima de cada día, y ahora queremos hacer una pequeña aplicación informática que haga algunas estadísticas sencillas con ese enorme volumen de datos recogidos a lo largo del tiempo.

Crea una clase `Medicion` que tenga estos atributos privados:

* `double temperaturaMaxima`
* `double temperaturaMinima`
* `int dia`
* `int mes`
* `int anyo`

Añade getters y setters para todos esos atributos.

Escribe después otra clase `GestorTemperaturas` que defina un array de 10.000 elementos de tipo Medicion (Serán las mediciones de los últimos 10.000 días).

En la clase `GestorTemperaturas`, crea los siguientes métodos:

* `crearMediciones()`: creará al azar las 10.000 mediciones y las guardará en el array. Las temperaturas pueden ser aleatorias, pero la temperatura máxima siempre debe ser mayor que la mínima, y ambas deben estar entre -10 y 40 grados. Los días, meses y años deben tener sentido, es decir, ser consecutivos desde la fecha de hoy hacia atrás.
* `mostrarMediciones()`: mostrará por la consola las 10.000 mediciones de forma organizada y ordenada por años y meses.
* `calcularMediaMaxima():` este método devolverá el valor medio de todas las temperaturas máximas.
* `calcularMediaMinima()`: este método devolverá el valor medio de todas las temperaturas mínimas.
* `calcularMedia()`: este método devolverá el valor medio de la temperatura en todo el periodo.
* `calcularAnyoMasCalido()`: este método devolverá el año más cálido, en promedio, de todo el periodo registrado.
* `main()`: llamará a `crearMediciones()`, luego imprimirá todas las mediciones en la consola con `mostrarMediciones()` y por último mostrará las tres medias (máxima, mínima y total) y el año más cálido de todo el periodo de medidas.

Como las mediciones son números aleatorios, cada vez que ejecutes este programa deberías obtener unos resultados ligeramente distintos. ¿O no?

#### Ejercicio 4.8: Juego del código secreto (Mastermind)

En este juego, el ordenador generará un código secreto formado por 5 números aleatorios entre 0 y 9 y los guardará en un array.

El jugador debe intentar adivinar el código introduciendo 5 números. Por cada intento, el programa indica:

* cuántos números son correctos y están en la posición correcta
* cuántos números son correctos pero están en otra posición

El juego continúa hasta que el jugador acierta el código completo o agota un número máximo de 10 intentos.

Para implemetar este juego necesitaremos estas dos clases:

**1) Clase CodigoSecreto**

Atributos:

* `int[] codigo`
* `int longitud`

Métodos:

* `void generarCodigo()` → genera los números aleatorios y los almacena en codigo.
* `int[] comprobarIntento(int[] intento)` → devuelve un array de dos posiciones: [aciertosPosicionCorrecta, aciertosFueraDeLugar].
* `String toString()` → devuelve el código como un String imprimible.

**2) Clase JuegoCodigoSecreto**

Método `main()`:

* Crea un objeto de tipo `CodigoSecreto`.
* Genera el código.
* Pide al usuario que introduzca 5 números por intento.
* Llama a `comprobarIntento()` y muestra los resultados.
* Termina cuando acierte o se queden sin intentos.

#### Ejercicio 4.9: Parejas de baile (ejercicio de dificultad elevada)

Cada año, en la Cumbre de la Federación Galáctica, representantes de distintas civilizaciones deben formar alianzas diplomáticas. Hay tres razas principales:

* Humanos (de la Tierra)
* Andorianos (de Alfa Centauri)
* Vulcanianos (de Vulcano)

Cada raza envía 10 representantes, de los cuales 5 son miembros del cuerpo diplomático y otros 5 son miembros de cuerpo científica.

10 representantes por raza --> 5 diplomáticos + 5 científicos

El objetivo es formar parejas de dos personas con las siguientes condiciones:

1. Cada alianza debe estar formada por miembros de dos razas distintas.
2. Cada alianza debe estar formada por miembros con cargos diferentes (no puede haber dos diplomáticos/as juntos ni dos científicos/as juntos).
3. Nadie puede quedar sin emparejar.
4. La asignación debe hacerse de forma aleatoria, pero cumpliendo las 3 reglas anteriores.

El programa mostrará por pantalla algo como esto:

```text
Alianzas intergalácticas de la federación:
1. T’Var (Vulcaniano, Cuerpo científico) <--> John Carter (Humano, Cuerpo diplomático)
2. Zara (Andoriana, Cuerpo científico) <--> Sarek (Vulcaniano, Cuerpo diplomático)
3. Nyla (Humana, Cuerpo diplomático) <--> Thar (Andoriano, Cuerpo científico)
etc.
```

### BLOQUE II: Ejercicios de arrays bidimensionales, ArrayList y HashMap

#### Ejercicio 4.10: Inicializar matriz

Escribe un programa que defina una matriz de NxN (el valor de N se introduce por teclado) y asigne el valor 1 a las filas impares y 2 a las filas pares.

Muestra luego la matriz por la consola para comprobar que se ha inicializado correctamente.

#### Ejercicio 4.11: Encuentra el tesoro

Escribe un programa en el que se defina una matriz de 10x10 números enteros. Inicializa todos los elementos al valor –1. El valor –1 significa "agua".

Luego selecciona una posición al azar de la matriz y asígnale el valor 0. El 0 significa "tesoro".

Por último, haz que el usuario intente localizar el tesoro preguntándole una fila y una columna. El programa le dirá si ha acertado la fila, la columna o ambas. El juego terminará cuando el usuario encuentre el tesoro. Entonces se le indicará cuántos intentos necesitó para encontrarlo.

#### Ejercicio 4.12: Bordes del tablero

Escribe un programa que genere una matriz de alto x ancho números enteros (alto y ancho se piden por teclado) y la rellene con ceros.

Luego, colocará un 1 alrededor de los bordes de la matriz, es decir, en las filas superior e inferior y en las columnas izquierda y derecha.

Por último, mostrará la matriz por la consola para asegurarnos de que todo ha funcionado bien.

#### Ejercicio 4.13: Clase MiMatriz

Define una **clase MiMatriz** que tenga como atributo un array de dos dimensiones de números enteros.

* `private int[][] matriz`;
* `int tam`;

Esta clase tendrá, además, estos métodos:

* Constructor: recibirá como parametro la dimensión de la matriz (n) y creará un array bidimensional de n x n en la variable matriz.
* `inicializarAleatorio()`: rellena la matriz con números aleatorios entre 0 y 99.
* `resetear()`: rellena la matriz con ceros.
* `toString()`: devuelve un String con el contenido de la matriz listo para imprimir por la consola.
* `permutar()`: cambia las filas por columnas y viceversa.
* `sumar(MiMatriz otraMatriz)`: recibe como parámetro una segunda matriz y la suma con la matriz actual, elemento por elemento. Ojo, que las dos matrices deben ser exactamente del mismo tamaño. Si no, la suma no es posible. Devuelve un objeto de tipo MiMatriz con la suma de las dos matrices.
* `getTam()`: devuelve el tamaño de la matriz (tam).

Escribe luego una **clase MiMatrizPrueba** que haga uso, en `main()`, de la clase anterior:

* Crea dos matrices del mismo tamaño e inicialízalas con valores aleatorios.
* Muéstralas por la consola.
* Súmalas entre sí y muestra cómo han quedado las dos matrices.
* Permuta una de ellas y mira a ver cómo ha quedado.
* Resetea una de ellas y muestra el resultado de nuevo.

#### Ejercicio 4.14: Escape del laberinto

Vamos a escribir un juego en el que el jugador está **dentro de un laberinto** y tiene que moverse por él hasta **encontrar a la salida**. Por el camino puede recoger unos tesoros y así ganar más puntos.
 
El laberinto será un **array bidimensional estático de caracteres**, es decir, un `char[][]`. Cada casilla contiene uno de estos símbolos:
 
- `' '` = hueco libre
- `'O'` = muro
- `'-'` = entrada
- `'='` = salida
- `'*'` = tesoro
 
El mapa del laberinto estará definido en el propio código del programa. Aquí tienes un mapa de ejemplo de 10x10 casillas que puedes usar directamente en tu programa, pero también puedes diseñar el tuyo propio de cualquier otro tamaño, y el programa debería funcionar también:
 
```java
char[][] laberinto = {
    {'O', '-', 'O', 'O', 'O', 'O', 'O', 'O', 'O', 'O'},
    {'O', ' ', ' ', ' ', 'O', ' ', ' ', ' ', ' ', 'O'},
    {'O', 'O', 'O', ' ', 'O', ' ', 'O', 'O', ' ', 'O'},
    {'O', ' ', ' ', ' ', ' ', ' ', 'O', ' ', ' ', 'O'},
    {'O', ' ', 'O', 'O', 'O', 'O', 'O', ' ', 'O', 'O'},
    {'O', ' ', ' ', ' ', 'O', ' ', ' ', ' ', ' ', 'O'},
    {'O', 'O', 'O', ' ', 'O', ' ', 'O', 'O', ' ', 'O'},
    {'O', '*', 'O', ' ', ' ', ' ', 'O', ' ', ' ', 'O'},
    {'O', ' ', ' ', ' ', 'O', 'O', 'O', ' ', 'O', 'O'},
    {'O', 'O', 'O', 'O', 'O', 'O', 'O', '=', 'O', 'O'}
};
```
 
El jugador se dibuja con el símbolo `X` y empieza en la casilla de la entrada. En cada turno, el jugador decide hacia dónde moverse escribiendo una letra:
 
- W para ir arriba
- S para ir abajo
- A para ir a la izquierda
- D para ir a la derecha
 
Así se ve el laberinto anterior al empezar la partida:
 
```text
O  X  O  O  O  O  O  O  O  O
O           O              O
O  O  O     O     O  O     O
O                 O        O
O     O  O  O  O  O     O  O
O           O              O
O  O  O     O     O  O     O
O  *  O           O        O
O           O  O  O     O  O
O  O  O  O  O  O  O  =  O  O
¿Dónde te mueves? (w, a, s, d):
```
 
El **bucle principal** de juego constará de la menos estos tres pasos:

1. Dibujar el laberinto. No olvides colocar al jugador (`X`) en la posición que le corresponda.
2. Pregunar al jugador qué movimiento quiere hacer. 
3. Comprobar la casilla de destino. Habrá movimientos imposibles, dependiendo de la posición que ocupe el jugador. No se puede salir del tablero ni atravesar muros. Y, si el movimiento es válido, hay que comprobar si ha encontrado un tesoro (`*`) o si ha llegado a la salida (`=`).

La partida termina cuando el jugador llega a la salida. En ese momento, muestra un resumen del resultado: cuántos pasos ha necesitado el jugador para salir del laberinto y cuántos tesoros ha logrado recoger.

**Clases**

Usa al menos dos clases, una para implementar los métodos del laberinto y otra para implementar el bucle principal del juego. Aquí te dejo una idea general
 
```java
public class Laberinto {
    // Atributos: el array, la posición del jugador, el contador de pasos, el contador de tesoros...
 
    // Posibles Métodos:
    // dibujar() --> Para dibujar el laberinto en la pantalla
    // mover(char letra) --> Para mover al jugador de posición
    // salida() --> Para comprobar si el jugador ha llegado a la salida
    // Etc.
}
```
 
```java
public class Juego {
    public static void main(String[] args) {
        // 1. Crear el laberinto --> Laberinto laberinto = new Laberinto();
        // 2. Bucle principal: dibujar, preguntar movimiento, hacer movimiento
        // 3. Mostrar el mensaje final
    }
}
```
 
**Posibles mejoras**

Si terminas y te quedas con ganas de más, puedes hacer varias mejoras relativamente sencillas:
- Contar no solo el número de pasos que un jugador necesita para llegar a la salida, sino el tiempo que emplea. Puedes mirar el reloj interno del ordenador justo al empezar la partida y volver a mirarlo al terminar para comparar los tiempos. Ya hicimos algo parecido al ordenar los arrays gigantes.
- Crear varios mapas de laberintos de complejidad creciente para que el juego tenga varios niveles de dificultad y el jugador vaya pasando del más sencillo al más complejo.
 
#### Ejercicio 4.15: Generador de laberintos aleatorios (ejercicio de dificultad elevada)

Escribe una **clase LaberintoAleatorio** en Java capaz de generar un laberinto de tamaño AxB (donde A y B son números facilitados al constructor de la clase) completamente aleatorio.

El laberinto debe ser una matriz de A filas y B columnas donde exista:

* Una única entrada y una única salida. Ambas casillas deben estar situadas en alguno de los cuatro bordes del laberinto.
* Casillas vacías ("pasillos").
* Casillas ocupadas ("muros").

Puedes codificar la entrada, la salida, los pasillos y los muros como mejor te parezca. Por ejemplo, puedes usar caracteres, como en el ejercicio anterior, de manera que ' ' = pasillo, 'O' = muro, '-' = entrada y '=' = salida. O cualquier otra codificación que te parezca adecuada.

Necesitarás también una **clase GeneradorLaberintos** con el método main(), que podría ser algo así:

```java
import java.utils.Scanner;
public class GeneradorLaberintos {
  public static void main(String[] args) {
    Scanner sc = new Scanner(System.in);
    // Pedimos al usuario el tamaño del laberinto
    System.out.print("Dime la ALTURA del laberinto (nº de filas): ");
    int filas = sc.nextInt();
    System.out.print("Dime la ANCHURA del laberinto (nº de columnas): ");
    int cols = sc.nextInt();
    // Creamos el laberinto del tamaño indicado
    LaberintoAleatorio lab = new LaberintoAleatorio(filas, cols);
    // Generamos el laberinto aleatoriamente
    lab.generarLaberinto();
    // Mostramos el laberinto por pantalla
    lab.mostrarLaberinto();
  }
}
```

Por lo tanto, tu trabajo es programar la **clase LaberintoAleatorio**, que tendrá un aspecto parecido a este (se muestra solo un esqueleto, queda por hacer todo lo divertido):

```java
public class LaberintoAleatorio {
  char[][] laberinto; // Array para almacenar el laberinto
  // (OJO: puedes usar otra cosa en lugar de caracteres)

  /**
  * Constructor. Crea un laberinto vacío de filas x columnas
  */
  public LaberintoAleatorio(int filas, int columnas) {
    // Escribe tu código aquí
  }
  /**
  * Genera el laberinto con una entrada, una salida, muros y pasillos
  */
  public void generarLaberinto() {
    // Escribe tu código aquí
  }
  /**
  * Muestra el laberinto por la consola de texto
  */
  public void mostrarLaberinto() {
    // Escribe tu código aquí
  }
}
```

#### Ejercicio 4.16: Batalla de magos

Vas a programar un juego de **batalla entre magos** usando hechizos.

Para ello necesitaremos:

1) Una clase **Hechizo** que tenga:

* Atributos (privados):
  * String nombre → nombre del hechizo
  * int ataque → potencia de ataque del hechizo
  * int defensa → potencia defensiva del hechizo
  * int tipo → Hay hechizos de agua (0), fuego (1), tierra (2) y aire (3).
* Métodos getters y setters para los atributos.
* Un constructor al que se le puedan pasar los 4 datos del hechizo.

2) Una clase **BatallaHechizos** donde crearemos el juego propiamente dicho. Esta clase tendrá:

* Un atributo Hechizo[4][5] hechizos: se trata de una matriz (array bidimensional) de hechizos, donde cada fila representa un tipo de hechizo (0 = agua, fila 1 = fuego, fila 2 = tierra, 3 = aire) y cada columna contiene un hechizo diferente dentro de ese tipo. Es decir, habrá 5 hechizos de cada tipo, aunque puedes inventarte más si quieres.
* Un método inicializarHechizos() que rellenará la matriz de hechizos con datos para el juego. Los nombres de los hechizos los asignará el programa, pero los valores de defensa y ataque de cada hechizo se elegirán aleatoriamente y serán distintos en cada partida. El código de este método podría ser algo así:

```java
// Nombres de los hechizos
String[][] nombresHechizos = {
    {"Tsunami", "Burbuja", "Lluvia Ácida", "Ola infernal", "Tormenta de granizo"},
    {"Fireball", "Llama Infernal", "Explosión Ígnea", "Whitefire", "Brasas ardientes"},
    {"Terremoto", "Roca Afilada", "Avalancha", "Desprendimiento", "Tormenta de arena"},
    {"Tornado", "Ráfaga", "Viento Cortante", "Ventisca", "Soplo del infierno"}
};
// Creamos los hechizos con valores de ataque y defensa aleatorios
for (int f = 0; f < 4; i++) {
  for (int c = 0; c < 5; j++) {
    int ataque = 1 + (int)(Math.random() * 10); // ataque 1-10
    int defensa = 1 + (int)(Math.random() * 10); // defensa 1-10
    hechizos[f][c] = new Hechizo(nombresHechizos[f][c], ataque, defensa);
  }
}
```

Un método **main()** que implementará el juego en sí. La dinámica del juego será la siguiente:

* Se creará la matriz de hechizos.
* En el juego se enfrentarán dos magos. Ambos empiezan con 50 puntos de vida.
* El programa mostrará la lista de hechizos disponibles organizada por tipo (solo los nombres de los hechizos, no sus puntos de ataque y defensa). Los hechizos que ya se hayan usado en el juego no se pueden volver a usar.
* El mago 1 elegirá un hechizo de la lista y el mago 2 elegirá otro distinto. En el primer turno, el mago 1 ataca y el mago 2 se defiende. Luego se alternarán los papeles.
* El programa determinará quién vence en el duelo según los puntos de ataque y defensa de cada hechizo. Si hay empate, los hechizos de agua vencerán a los de fuego, los de fuego a los de tierra y los de tierra a los de aire. Si aún así hay empate, vencerá el mago que se esté defendiendo en ese turno.
* El vencedor sumará un punto de vida. El perdedor restará tantos puntos de vida como sea la diferencia entre el ataque y la defensa en el duelo que acaban de librar.
* El juego termina cuando uno de los dos magos pierde todos sus puntos de vida.

#### Ejercicio 4.17: Batalla de magos con HashMap

Modifica el programa de la batalla de magos para que utilice un HashMap en lugar de un array bidimensional como estructura de almacenamiento de los hechizos.

Fíjate que es un caso perfecto para usar un HashMap, porque puedes usar el nombre del hechizo como clave y el objeto completo de tipo Hechizo como valor.

### BLOQUE III: Ejercicios de cadenas

#### Ejercicio 4.18: Asteriscos

Escribe un programa que lea una cadena por teclado y la escriba en la pantalla sustituyendo las vocales por asteriscos. Por ejemplo, si la cadena es "Hola, mundo", en la pantalla debe aparecer "H\*l\*, m\*nd\*".

#### Ejercicio 4.19: Invertir

Escribe un programa que lea una cadena por teclado y la escriba en la pantalla al revés. Por ejemplo, si la cadena es "Hola, mundo", en la pantalla debe aparecer "odnum, aloH".

#### Ejercicio 4.20: ¿Está ordenada?

Escribe un programa que lea una cadena por teclado y averigüe si los caracteres están dispuestos en orden alfabético. Por ejemplo, en la cadena "ABEGLT", los caracteres están en orden alfabético, pero en "XABCD" no, porque la "X" aparece delante de la "A", cuando alfabéticamente es posterior.

#### Ejercicio 4.21: Contar vocales

Escribe un programa que lea una cadena por teclado y cuente el número de vocales de cada tipo. Por ejemplo, si la cadena es "Hola, mundo", el resultado del programa debe ser: "A = 1, E = 0, I = 0, O = 2, U = 1"

#### Ejercicio 4.22: Palíndromos

Un palíndromo es una frase que se lee igual de izquierda a derecha que de derecha a izquierda. El ejemplo más conocido de palíndromo en lengua castellana es "dábale arroz a la zorra el abad". Escribe un programa que lea una cadena por teclado y determine si es o no un palíndromo.

#### Ejercicio 4.23: Subcadena

Escribe un programa que lea dos cadenas, cad1 y cad2. Luego, debe buscar una ocurrencia de cad2 dentro de cad1. Si la encuentra, sustituirá esa ocurrencia por asteriscos. Por ejemplo, si cad1 es "El perro de San Roque" y cad2 es "perro", el resultado del programa debe ser "El \*\*\*\*\* de San Roque"

#### Ejercicio 4.24: Palabras en un texto

Escribe un programa en Java que lea una cadena de texto (por ejemplo, una oración o párrafo completo) y cuente cuántas veces aparece cada palabra.

El programa debe mostrar el resultado en formato: palabra -> cantidad

Por ejemplo, si el texto fuera "Hola mundo, hola Java! Mundo de Java", la salida del programa debería ser:

de -> 1

hola -> 2

java -> 2

mundo -> 2

PISTA: Para resolver este ejercicio debes manejar no solo Strings, sino también arrays. O, mejor todavía, HashMaps, porque un HashMap se adapta como un guante a este problema.

#### Ejercicio 4.25: Sopa de letras

**A) SOPA DE LETRAS VERSIÓN SIMPLE**

Escribe un programa que pida al usuario que introduzca una palabra por teclado de un máximo de 8 caracteres, y luego la oculte en una sopa de letras de 8x8 caracteres generada al azar. La palabra debe aparecer en la sopa escrita de izquierda a derecha, a una altura seleccionada aleatoriamente.

La sopa de letras generada debe almacenarse en una matriz de caracteres y mostrarse por la pantalla.

Por ejemplo, si el usuario escribe la palabra "SIERRA", la sopa de letras generada podría ser esta:

```text
X R V W E W H K
T Y E D G Z V G
S I E R R A K J
W U X S D J W H
W E I V S D K S
K L S J K D G T
W R J I O F R K
```

#### B) SOPA DE LETRAS VERSIÓN COMPLEJA

Como propuesta final, te invitamos a escribir un programa que genere sopas de letras aleatorias y con formas complejas.

Tendrás que disponer de un diccionario de palabras almacenado en una o varias variables, pero no hacen falta muchas (diez o veinte bastarán para empezar, de diferentes longitudes)

Las palabras podrán estar dispuestas en vertical, en horizontal o en diagonal. Podrán aparecer escritas al derecho o al revés. Como en las sopas de letras normales, vamos.

El programa preguntará al usuario tres cosas antes de generar la sopa:

* El tamaño de la sopa de letra que tiene que generar.
* El número de palabras que la sopa tiene que contener.
* La forma de la sopa de letras que se va a generar.

Y después mostrará la sopa generada en la consola. Al lado de la sopa tienen que verse las palabras que hay que buscar.

El programa debería ofrecer al menos la posibilidad de elegir entre crear una sopa cuadrada o una rectangular, pero puedes rizar el rizo ofreciéndole al usuario otras formas más fantasiosas, como la forma en cruz o la forma en diagonal.

| `      EIDSIGO`<br>`      IGOWKCL`<br>`      DIVUEID`<br>`      KEYQBXS`<br>`      VODIDES`<br>`      SCOOIDD`<br>`      AAOIWOI` | `      EIDSIGO`<br>`      IGOWKCL`<br>`      DIVUEID`<br>`      KEYQBXS` | `        DSI`<br>`        OWK`<br>`      DIVUEID`<br>`      KEYQBXS`<br>`      VODIDES`<br>`        OOI`<br>`        OIW` | `  EID`<br>`    GOW`<br>`      VUE`<br>`        QBX`<br>`          DES` |
|---|---|---|---|
| Forma cuadrada (en este ejemplo, de 8x8 caracteres) | Forma rectangular (de 8x4 caracteres) | Forma en cruz | Forma diagonal |

El problema debería resolverse de modo que:

* Más adelante podamos escribir el diccionario de palabras en otro lugar más fácil de ampliar, como un fichero o una base de datos, sin tener modificar de forma importante el código fuente.
* Más adelante, si lo deseamos, podamos añadir nuevas formas de sopa de letras sin tener que modificar de forma importante el código ya existente.
* El código se reutilice lo máximo que sea posible utilizando los instrumentos de la programación modular y de la programación orientada a objetos.
