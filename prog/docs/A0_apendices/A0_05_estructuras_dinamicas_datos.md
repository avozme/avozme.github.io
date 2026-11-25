---
layout: page
title: A5. Estructuras dinámicas de datos
permalink: /apendices/estructuras-dinamicas-datos/
nav_order: 5
has_children: true
parent: Apéndices
grandparent: Programación
---

## Apéndice 5. Estructuras dinámicas de datos
{: .no_toc }

- TOC
{:toc}

### Estructuras dinámicas de datos

Las estructuras dinámicas de datos son estructuras que cuya dimensión puede crecer o disminuir durante la ejecución del programa. Una estructura dinámica de datos es una colección de elementos llamados nodos. Al contrario que un array estático, que contiene espacio para almacenar un número fijo de elementos, una estructura dinámica de datos se amplía y contrae durante la ejecución del programa.

Las estructuras dinámicas de datos se pueden dividir en dos grandes grupos, estructuras lineales (listas enlazadas, pilas o colas) y estructuras no lineales (árboles o grafos).

Las estructuras dinámicas de datos son de gran utilidad para almacenar datos del mundo real, que están cambiando constantemente.

### Listas

Una lista es una secuencia de elementos dispuesto en un cierto orden, en la que cada elemento tiene como mucho un predecesor y un sucesor. El número de elementos de la lista no suele estar fijado, ni suele estar limitado por anticipado. Representaremos la estructura de datos de forma gráfica con cajas y flechas. Las cajas son los elementos y las flechas simbolizan el orden de los elementos.

En Java contamos con estructuras dinámicas como los `ArrayList` que pueden ayudar a definir los distintos tipos de listas que verás a continuación, vamos a recordar los métodos más habituales (hay muchos otros que puedes consultar en la API de Java):

* `size()`: devuelve el tamaño actual del array.
* `add(X)`: añade el objeto X.
* `add(posicion, X)`: añade el objeto X en la posición indicada.
* `get(posicion)`: devuelve el objeto que hay almacenado en la posición indicada.
* `remove(posicion)`: elimina el objeto que hay almacenado en la posición indicada. ∙ remove(X): busca el objeto X en el array y lo elimina (solo elimina la primera ocurrencia). Devuelve true si tiene éxito o false si el objeto no existe.
* `contains(X)`: devuelve true si el array contiene el objeto X.
* `indexOf(X)`: devuelve la posición del objeto X. Si no existe en el array, devuelve -1. ∙ clear(): borra todos los objetos del array.
* `set(posicion, X)`: sustituye el objeto que haya en la posición indicada por el objeto X.

#### Listas enlazadas

Una lista enlazada es un conjunto de elementos llamados **nodos** en los que cada uno de ellos contiene:

1. Un **puntero** (dirección de memoria) que permita acceder al nodo.
2. Un **dato** de cualquier tipo.
3. Otro puntero **al siguiente nodo** que contendrá su dirección de memoria o `NULL` si no apunta a otro nodo.

El primer elemento de la lista es la **cabecera**, la lista sólo contiene un puntero que señala a este primer elemento.

El último nodo de la lista apunta a `NULL` (nulo) porque no hay más nodos en la lista. Se usará el término `NULL` para designar el final de la lista.

La lista enlazada se muestra en la siguiente figura:

Las operaciones que normalmente se ejecutan con listas incluyen:

1. Recuperar información de un nodo específico.
2. Encontrar el nodo que contiene una información específica.
3. Insertar un nuevo nodo en un lugar específico.
4. Insertar un nuevo nodo en relación a una información particular.
5. Borrar un nodo existente.

#### Listas Doblemente Enlazadas

Hasta ahora se han manejado listas que se recorren en una sola dirección. En algunas aplicaciones es práctico o hasta indispensable poder recorrer una lista en ambas direcciones. Para estos casos se tienen las lista doblemente enlazadas. Esta propiedad implica que cada nodo debe tener dos apuntadores, uno al nodo predecesor y otro al nodo sucesor:

Así, una lista doblemente tendría esta forma:

#### Listas Circulares

Una lista circular es una lista en la cual el último nodo es enlazado al primer elemento de la lista. La ventaja de este tipo de estructura es que siempre se puede llegar a cualquier nodo siguiendo los enlaces. La desventaja es que si no se tiene cuidado una búsqueda puede resultar en un bucle infinito. Esto se puede evitar al determinar a un nodo como nodo-cabeza o nodo inicial.

#### Pilas (LIFO)

Una pila es un tipo especial de lista enlazada en la cual un elemento sólo puede ser añadido o eliminado por un extremo llamado cima. Es una estructura de tipo **LIFO** (*Last In, First Out*), es decir, el **último** elemento en entrar en la pila será el **primero** en salir.

O dicho de otro modo, los elementos de una pila **saldrán en el orden inverso** en el que han entrado.

ℹ️ Para no olvidarlo se puede entender el término **pila** como el usado en la vida cotidiana. Por ejemplo, si vamos poniendo plato sobre plato hasta hacer una pila, cuando vamos a coger uno de esos platos cogemos el de arriba (el último que hemos puesto).

Por tanto se puede deducir que la pila admite dos operaciones básicas:

* `push`: añade un elemento a la pila.
* `pop`: extrae un elemento de la pila.

La representación consiste en un vector con espacio para un máximo de elementos y un **contador** que indica el número de elementos válidos almacenados en el vector.

##### La clásica Stack

En Java disponemos de la clase [`Stack`](https://docs.oracle.com/javase/8/docs/api/java/util/Stack.html), para manejar pilas de manera sencilla con los siguientes métodos:

* `empty()`: comprueba si la pila está vacía.
* `peek()`: devuelve el objeto del tope de la pila **sin eliminarlo**.
* `pop()`: extrae el objeto de la cima de la pila y lo devuelve. Es decir, se elimina de la pila.
* `push(X)`: añade el objeto X al tope de la pila.
* `search(X)`: busca un determinado elemento dentro de la pila y **devuelve su posición** desde el tope.

```java
import java.util.Stack;

public class PruebaPilas {
  public static void main(String arg[]) {
    Stack<Integer> pila = new Stack<Integer>();
    System.out.println(pila.empty());

    for (int i=0;i<10;i++)
      pila.push(i);

    System.out.println(pila.empty());
    System.out.println(pila.peek());
    System.out.println(pila.pop());
    System.out.println(pila.peek());
    pila.push(55);
    System.out.println(pila.search(8));
  }
}
```

Implementación en Java usando ArrayList:

```java
import java.util.ArrayList;
import java.util.Arrays;

public class PilaA {
  private ArrayList<Object> array;

  public PilaA() {
    array = new ArrayList<Object>();
  }

  public int getLongitud() {
    return array.size();
  }

  public boolean esVacia() {
    return (array.size()==0);
  }

  public void push(Object o){
    array.add(o);
  }

  public Object pop() {
    Object aux=null;
    if (!esVacia()) {
      aux = array.get(array.size() - 1);
      array.remove(array.size()-1);
    }

    return aux;
  }

  public Object getElemento(int pos) {
    Object aux=null;
    if (!esVacia())
      aux=array.get(pos);

    return aux;
  }

  public int primero() {
    int aux = -1;
    if (!esVacia())
      aux=array.size()-1;

    return aux;
  }
}
```

Un modo más general, aplicable a cualquier lenguaje de programación sería creando una clase `Nodo` y la clase `Pila` basada en nodos de la clase `Nodo`:

```java
// NODO
public class Nodo {
  private Object elemento;    // Datos
  private Nodo siguiente;    // Puntero al nodo siguiente

  public Nodo(Object e, Nodo s) {
    elemento = e;
    siguiente = s;
  }

  public void cambiarElemento(Object e) {
    elemento = e;
  }

  public void cambiarSiguiente(Nodo s) {
    siguiente = s;
  }

  public Object getElemento() {
    return elemento;
  }

  public Nodo getSiguiente() {
    return siguiente;
  }
}

// PILA
public class Pila {
  private Nodo top;
  private int longitud;

  public Pila() {
    top = null;
    longitud = 0;
  }

  public int getLongitud() {
    return longitud;
  }

  public boolean esVacia() {
    return (top == null);
  }

  public void push(Object o) {
    Nodo n = new Nodo(o, top);
    top = n;
    longitud++;
  }

  public Object pop() {
    Object aux = null;
    if (!esVacia()) {
      aux = top.getElemento();
      top = top.getSiguiente();
      longitud--;
    }

    return aux;
  }

  public Nodo primero() {
    if (esVacia())
      return null;
    else
      return top;
  }
}
```

##### La implementación de Deque

Aunque `Stack` ha cumplido con su labor, hay otras implementaciones más rápidas. El problema de la velocidad en `Stack` se debe a que es *thread-safe* (es sincronizada), pero si no vamos a usarla con hilos, tenemos otras implementaciones más rápidas.

Estas clases implementan la interfaz [`Deque`](https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html), como es el caso de [`ArrayDeque`](https://docs.oracle.com/javase/8/docs/api/java/util/ArrayDeque.html):

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class EjemploPila {
    public static void main(String[] args) {
        // Deque es la pila recomendada en la actualidad
        Deque<String> pilaRecetas = new ArrayDeque<>();

        pilaRecetas.push("Receta 1"); // Apilar
        pilaRecetas.push("Receta 2");

        System.out.println(pilaRecetas.pop()); // Desapilar "Receta 2"
    }
}
```

#### Colas (FIFO)

Una cola es una lista en las que las supresiones se realizan solamente al principio de la lista y las  inserciones al final de la misma. Al igual que en el caso de las pilas, hay un vector para almacenar los elementos que puedan presentarse en el programa. A diferencia de las pilas, no basta con añadir un simple  contador, que indique el número de elementos válidos, sino que hay que tener dos índices que indiquen la  posición del comienzo y del final de la cola. Si la cola no está vacía, en CABECERA está el primer elemento,  y COLA es el lugar donde se copia el siguiente elemento que se incorpora a la misma.

Las colas se usan para almacenar datos que necesitan ser procesados según el orden de llegada. En la vida real se tienen ejemplos numerosos de colas: la cola de un cine, la cola de un banco, etc; en todas ellas el primer  elemento que llega es el primero que sale.

La implementación de la clase Cola puede realizarse en base a la clase Pila, teniendo en cuenta que el método pop se lleva a cabo por la cabecera y push por la cola.

En Java disponemos de la interfaz [`Queue`](https://docs.oracle.com/javase/8/docs/api/java/util/Queue.html), para manejar colas de manera sencilla con los siguientes métodos:

* `isEmpty()`: comprueba si la pila está vacía.
* `add(X)`: añade el objeto X a la cola si es posible devolviendo true en caso de éxito.
* `element()`: devuelve el objeto de la cabeza de la cola sin eliminarlo.
* `offer(X)`: añade el objeto X a la cola si es posible devolviendo true en caso de éxito.
* `peek()`: devuelve el objeto de la cabeza de la cola sin eliminarlo (devuelve null si está vacía).
* `poll()`: devuelve y elimina el objeto de la cabeza de la cola (devuelve null si está vacía).
* `remove()`: devuelve y elimina el objeto de la cabeza de la cola.

Algunas de las clases que implementan esta interfaz son [`LinkedList`](https://docs.oracle.com/javase/8/docs/api/java/util/LinkedList.html) y [`ArrayDeque`](https://docs.oracle.com/javase/8/docs/api/java/util/ArrayDeque.html).

```java
import java.util.Queue;
import java.util.LinkedList;

public class Pruebacolas {
  public static void main(String[] args) {
    Queue<Integer> cola = new LinkedList<Integer>();

    System.out.println(cola.isEmpty());

    for (int i=0;i<10;i++)
      cola.add(i);

    System.out.println(cola.isEmpty());
    System.out.println(cola.offer(99));
    System.out.println(cola.add(100));
    System.out.println(cola.peek());
    System.out.println(cola.element());
    System.out.println(cola.remove());
    System.out.println(cola.poll());
  }
}
```

### Árboles

La estructura de datos árbol al contrario que las listas es una estructura de datos no lineal. Las listas tienen un orden impuesto en sus elementos teniendo como mucho un predecesor y un sucesor. Los árboles pueden tener dos o más sucesores.

Un árbol consiste en un conjunto de nodos o vértices y un conjunto de aristas o arcos que satisface unos requisitos:

* Existe una jerarquía de nodos, de forma que a cada nodo hijo le llega una arista de otro nodo padre. De esta forma se establece la relación padre-hijo: p es padre de h, h es un hijo de p.
* El nodo donde comienza la jerarquía se llama **nodo raíz**. A este nodo no llegan arcos de ningún otro nodo, en otras palabras, no es hijo de ningún nodo padre.
* Existe un **único camino** entre la raíz y cualquiera de los nodos del árbol.

![Árboles](../../assets/images/A5_arbol_raiz_padre_hijo.png)

Veremos ahora un poco de terminología relacionada con los árboles. En primer lugar estudiaremos qué tipos de nodos nos podremos encontrar en un árbol. Hemos visto que existe un nodo especial, el **nodo raíz** que **no tiene padres**. El caso de los nodos que no tienen hijos es el de los **nodos externos** o nodos **hoja**. El resto de nodos son **internos**, cuando tienen descendientes. Diremos que un nodo es descendiente de otro si es hijo de él o descendiente de sus hijos. Los descendientes determinan un subárbol con raíz en el nodo descendiente.

La topología o estructura del árbol determina las siguientes características:

* **Camino**: el camino existente entre dos nodos, es la **secuencia de aristas** o enlaces que llevan de forma consecutiva de uno a otro.
* **Longitud**: es el número de aristas que contiene.
* **Profundidad**: la profundidad de un nodo es la longitud del camino de la raíz a ese nodo.
* **Altura** de un árbol: es la **profundidad máxima** entre todos los nodos extremos del árbol. Es decir, es la máxima profundidad encontrada en el árbol o, lo que es lo mismo, "*la profundidad del nodo más profundo*".

#### Árboles binarios

Aunque hay una amplia variedad de tipos de árboles, vamos a centrarnos en el estudio de los más sencillos: los **árboles binarios**. Un árbol binario es aquel en el que cada nodo tiene **0 ó 2 hijos** (el izquierdo y el derecho). Este árbol podrá ser ordenado si para cada nodo existe un orden lineal para todos su hijos, es decir, si tenemos el orden "menor que", un árbol será ordenado si para cada nodo sus hijos son menores que el padre.

Al igual que las listas la forma de definir los árboles es de manera recursiva. Definiremos inicialmente una clase `Nodo` que represente cada uno de los nodos del árbol.

Cada uno de los objetos de tipo `NodoBinario` representa una estructura de datos compuesta por el elemento que se almacena en cada nodo y dos nodos que llamaremos `nodoizq` y `nododcha`. Puesto que los nodos binarios pueden tener 0 ó 2 hijos, se han definido dos tipos de constructores para cubrir los dos casos. El resto de métodos son para manipular la clase nodo de forma transparente. A partir de esta clase `NodoBinario` se define la clase `ArbolBinario` como sigue:

```java
public class NodoBinario {

    private Object elemento;
    private NodoBinario nodoizq;
    private NodoBinario nododcha;

    public NodoBinario(Object e, NodoBinario izq, NodoBinario dcha) {
        elemento = e;
        nodoizq = izq;
        nododcha = dcha;
    }

    public NodoBinario(Object e) {
        this(e, null, null);
    }

    public void CambiarElemento(Object e) {
        elemento = e;
    }

    public void CambiarNodolzquierda(NodoBinario nodo) {
        nodoizq = nodo;
    }

    public void CambarNodoDerecha(NodoBinario nodo) {
        nododcha = nodo;
    }

    public Object Elemento() {
        return elemento;
    }

    public NodoBinario Nodolzquierdo() {
        return nodoizq;
    }

    public NodoBinario NodoDerecho() {
        return nododcha;
    }
}

public class ArbolBinario {

    private NodoBinario raiz;

    public ArbolBinario(Object o) {
        raiz = new NodoBinario(o);
    }

    public ArbolBinario() {
        raiz = null;
    }


    public boolean EsVacio() {
        return raiz == null;
    }

    private int tam_aux(NodoBinario Nodo) {
        int tam = 0;
        if (Nodo != null) {
            tam = 1 + tam_aux(Nodo.Nodolzquierdo())
                    + tam_aux(Nodo.NodoDerecho());
        }
        return tam;
    }

    public int tamanio() {
        return tam_aux(raiz);
    }

    public NodoBinario raiz() {
        return raiz;
    }
}
```

Nótese que un `ArbolBinario` no es más que un `NodoBinario` con dos constructores y una serie de métodos que devuelven su tamaño, el nodo raíz o si está vacío. Gráficamente la estructura del árbol sería:

#### Exploración de Árboles

Los árboles se concibieron para manejar gran cantidad de datos de forma rápida. Por tanto, para operar sobre los nodos del árbol hay que recorrerlo de alguna forma. Los más habituales son los recorridos:

* En **anchura**, que seguirá la estructura de niveles del árbol.
* En **profundidad**, que se harán de forma recursiva. Hay tres formas de recorrido en profundidad:
  * **Preorden**.  
    Primero se visita la raíz y luego los hijos, siendo el orden de recorrido:

raíz - hijo izquierdo - hijo derecho

* **Inorden**.  
  El orden de visitas deja a la raíz entre el subárbol izquierdo y el derecho:

hijo izquierdo - raíz - hijo derecho

* **Postorden**.  
  Se realiza el tratamiento de los hijos y se deja para el final el de la raíz:

hijo izquierdo - hijo derecho - raíz

##### Recorrido en profundidad

Los recorridos en profundidad son muy sencillos de implementar ya que siguen la estructura recursiva del árbol. Veamos cada uno en código para este árbol:

Empezaremos por el **preorden**, que seguirá el orden indicado imprimiendo por pantalla:

1. El nodo raíz.
2. Hará una llamada recursiva al método con el hijo izquierdo para recorrer el subárbol siguiendo el mismo criterio preorden (raiz, izquierdo y por último derecho).
3. Hará otra llamada recursiva para hacer lo mismo con el hijo derecho.

```java
public void ImprimirEnPreorden(NodoBinario a) {
    System.out.println(a.Elemento());  // raíz

    if (a.Nodolzquierdo() != null) {  // subárbol izquierdo
        ImprimirEnPreorden(a.Nodolzquierdo());
    }

    if (a.NodoDerecho() != null) {  // subárbol derecho
        ImprimirEnPreorden(a.NodoDerecho());
    }
}
```

Este método imprime por pantalla:

```text
a
b
d
e
c
```

El algoritmo de recorrido **inorden** es similar salvo que la raíz se imprime después del subárbol del hijo izquierdo. Por tanto la primera llamada recursiva será a `ImprimirEnInorden` con el hijo izquierdo. Después se imprimirá la raíz y por último la llamada a `ImprimirEnInorden` con el hijo derecho:

```java
public void ImprimirEnInorden(NodoBinario a) {
    if (a.Nodolzquierdo() != null) {
        ImprimirEnInorden(a.Nodolzquierdo());
    }

    System.out.println(a.Elemento());

    if (a.NodoDerecho() != null) {
        ImprimirEnInorden(a.NodoDerecho());
    }
}
```

El resultado es:

```text
d
b
e
a
c
```

La implementación del algoritmo de recorrido en postorden es muy parecida, cambiando el orden de impresión:

```java
public void ImprimirEnPostorden(NodoBinario a) {
    if (a.Nodolzquierdo() != null) {
        ImprimirEnPostorden(a.Nodolzquierdo());
    }

    if (a.NodoDerecho() != null) {
        ImprimirEnPostorden(a.NodoDerecho());
    }

    System.out.println(a.Elemento());
}
```

El resultado es:

```text
d
e
b
c
a
```

##### Recorrido en anchura

Existen distintas formas de recorrer un árbol en anchura. La más habitual es de izquierda a derecha y descendente. Para esta implementación se utilizará una cola donde se almacenarán los nodos que deben ser visitados.

El primer elemento que se insertará en la cola será la raíz del árbol. El algoritmo irá extrayendo de la cabeza de la cola el árbol correspondiente. Cuando se extrae la cabeza obtendremos un subárbol. Realizaremos el tratamiento correspondiente con el nodo raíz y los hijos los insertamos en la cola de la cola.

Este proceso se realizará de forma iterativa hasta que la cola se quede vacía. Lo último que nos quedaría por concretar es qué sucede cuando llegamos a un árbol que está compuesto por un único nodo hoja. En este caso no insertamos ningún subárbol en la cola ya que no tiene.

La implementación en Java de un procedimiento que imprime el contenido de los nodos recorriendo el árbol en anchura quedaría:

```java
public void amplitud(NodoBinario a) {
    Cola cola;
    Cola colaAux;
    NodoBinario aux;
    if (a != null) {
        cola = new Cola();
        colaAux = new Cola();
        cola.push(a);

        while (!cola.colavacia()) {
            aux = cola.pop()
            colaAux.push(aux);
            if (aux.izq != null) {
                cola.push(aux.izq);
            }
            if (aux.der != null) {
                cola.push(aux.der);
            }
        }
        colaAux.print();
    }
}
```

La impresión mostraría lo siguiente:

```text
a
b
c
d
e
```

### Grafos

Desde un punto de vista intuitivo un grafo es un conjunto de nodos unidos por un conjunto de arcos. Un ejemplo de grafo que podemos encontrar en la vida real es el de un plano de trenes. El plano de trenes está compuesto por varias estaciones (nodos) y los recorridos entre las estaciones (arcos) constituyen las líneas del trazado.

Veremos a continuación una definición más formal de grafos. Un grafo `G = (V, E)` consiste en un conjunto V de nodos (vértices) y un conjunto E de aristas (arcos). Cada arista es un par (v,w), siendo v y w un par de nodos pertenecientes al conjunto V de nodos. Podemos distinguir entre grafos dirigidos y no dirigidos. En un grafo dirigido los pares (v, w) están ordenados, traduciendo la arista en una flecha que va desde el nodo v al nodo w.

En el caso de un grafo no dirigido, los nodos están unidos mediante líneas sin indicación de dirección.

![Grafos](../../assets/images/A5_grafo_ejemplo.png)

Por último se puede definir una función que asocie a cada arco un coste: **coste(arco)**

Estudiaremos a continuación algo de terminología común en los grafos.

Hablaremos de dos vértices adyacentes cuando estén unidos por un arco. El número de vértices adyacentes de un nodo constituye el grado del mismo. En el ejemplo los vértices adyacentes al nodo c son el a, e y d, siendo éste por tanto un nodo de grado tres por tener tres vértices adyacentes.

Un camino entre dos vértices, es una secuencia de vértices tal que dos vértices consecutivos son adyacentes. En el siguiente ejemplo un camino entre el vértice a y el vértice e será la secuencia de vértices `abe`.

![Grafos](../../assets/images/A5_grafo_ejemplo.png)

Cuando este camino no tiene vértices repetidos se dice que es simple. Salvo en el caso de que el primer y último vértice del camino sean el mismo, en cuyo caso hablaremos de un ciclo (`abeda`).

La representación más extendida de los grafos es mediante lo que se llaman Matrices de adyacencia. Si el número de vértices del grafo es N, la matriz de adyacencia es un una matriz NxN, la matriz de adyacencia del ejemplo sería:

|   | **a** | **b** | **c** | **d** | **e** |
|---|---|---|---|---|---|
| **a** | 0 | 1 | 1 | 1 | 0 |
| **b** | 1 | 0 | 0 | 0 | 1 |
| **c** | 1 | 0 | 0 | 1 | 1 |
| **d** | 1 | 0 | 1 | 0 | 1 |
| **e** | 0 | 1 | 1 | 1 | 0 |

La implementación en java de un grafo representado mediante una matriz de adyacencia sería:

```java
public class Grafo {

    private int[][] Adyacentes;
    private int nodos;
    private boolean vacio = true;

    public Grafo(int numeroNodos) {
        Adyacentes = new int[numeroNodos][numeroNodos];
        for (int i = 0; i < numeroNodos; i++) {
            for (int j = 0; j < numeroNodos; j++) {
                Adyacentes[i][j] = 0;
            }
        }
        nodos = numeroNodos;
    }

    public boolean EsVacio() {
        return vacio;
    }
}
```

La clase grafo está compuesta de los miembros:

* `Adyacentes`: Representa la matriz de adyacencia donde cada celda Adyacentes\[i\]\[j\] representará el valor del arco que va desde el nodo i al nodo j. Si el valor es 0, consideraremos que no existe arco alguno.
* `nodos`: que indica el número de nodos.
* `vacío`: con valor true si el grafo está vacío.

El constructor creará un grafo con un número de nodos igual a `numeroNodos`. Inicializará la matriz de adyacencia a cero.

En el caso anterior se trataba de un grafo no dirigido por lo que la matriz de adyacencia es simétrica respecto a su diagonal principal , en el caso de que el problema necesite de un grafo dirigido dicha matriz ya no sería simétrica.

|   | **a** | **b** | **c** | **d** | **e** |
|---|---|---|---|---|---|
| **a** | 0 | 1 | 0 | 1 | 0 |
| **b** | 1 | 0 | 0 | 0 | 1 |
| **c** | 1 | 0 | 0 | 0 | 0 |
| **d** | 0 | 0 | 1 | 0 | 0 |
| **e** | 0 | 0 | 1 | 1 | 0 |

### Algoritmos voraces

Tal y como indica su nombre estos algoritmos intentan buscar la solución desde el primer momento. El enfoque que utilizan es ir construyendo la solución en cada paso.

Este tipo de algoritmos es muy empleado en los llamados problemas de optimización. Son problemas que a partir de una colección de elementos tratan de obtener un subconjunto de los mismo que optimice la consecución del objetivo. En algunos casos se trata de obtener un orden entre los elementos de entrada con el fin de optimizar una medida.

El esquema que va a seguir la técnica voraz es ir construyendo una solución parcial y evaluando qué elemento de entre el conjunto de candidatos añadir en el siguiente paso. Para ello se ayudará de una función de selección que en el caso del ascensor podría ser tan sencilla como "escoger el más ligero". Esta función ha de diseñarse de forma que garantice la obtención de la solución óptima, sin perjuicio de que existan más de una.

Los algoritmos voraces nunca rectifican: una vez que un elemento de la entrada ha pasado a formar parte de la solución, permanece como integrante de ésta hasta que el algoritmo termina.

El problema de la mochila es el ejemplo típico de problemas de optimización, que puede resolverse eficientemente mediante la técnica voraz. Tenemos una mochila y una serie de objetos que queremos meter en la mochila. El número de objetos que podemos meter en la mochila está limitado por la capacidad (C) de la mochila y el peso de cada uno de los objetos (Pi). Sin embargo existen 2 alternativas, una en la que daremos más importancia a unos objetos sobre otros, otorgándoles a cada objeto i = 1, .., n un peso Wi = W1, ..., Wn y otra en la que todos los objetos tienen el mismo valor.

* En el primer caso tendremos por tanto dos vectores:

Vector de pesos: \[P1, ..., Pn\]

Vector de precios: \[B1, ..., Bn\]

Para encontrar la solución óptima es importante elegir adecuadamente la función de selección. Plantearemos a continuación tres criterios para ir construyendo la solución:

* Escoger en cada momento el objeto más caro, con mayor precio Bi.
* Escoger el objeto menos pesado para que me quede espacio para mas cosas.
* Elegir el objeto que ofrece mayor relación precio/peso
* En el segundo caso tendremos un vector con los pesos:

Vector de pesos: \[P1, ..., Pn\]

Para encontrar la solución óptima plantearemos dos criterios para ir construyendo la solución:

* Escoger en cada momento el objeto pesado.
* Escoger el objeto menos pesado para que me quede espacio para más cosas.

La solución más óptima en este caso será aquella que desperdicia menos espacio en la mochila.

#### Heurística y algoritmo heurístico

Se denomina heurística a la capacidad de un sistema para realizar de forma inmediata innovaciones positivas para sus fines. La capacidad heurística es un rasgo característico de los humanos, desde cuyo punto de vista puede describirse como el arte y la ciencia del descubrimiento y de la invención o de resolver problemas mediante la creatividad y el pensamiento lateral o pensamiento divergente.

Una heurística desde el punto de vista computacional es un algoritmo que abandona uno o ambos objetivos; por ejemplo, normalmente encuentran buenas soluciones, aunque no hay pruebas de que la solución no pueda ser arbitrariamente errónea en algunos casos; o se ejecuta razonablemente rápido, aunque no existe tampoco prueba de que siempre será así. Las heurísticas generalmente son usadas cuando no existe una solución óptima bajo las restricciones dadas (tiempo, espacio, etc.), o cuando no existe del todo.

#### Uso de heurísticas voraces

Por ser, en general, simples, a veces se utilizan los algoritmos voraces como heurísticas para obtener soluciones no óptimas cuando es suficiente.

##### El problema del viajante de comercio

Se conocen las distancias entre un cierto número de ciudades. Un viajante de comercio debe partir de una de ellas, visitar cada ciudad exactamente una vez, y regresar al punto de partida habiendo recorrido en total la menor distancia posible. Supondremos que la distancia entre dos ciudades nunca es negativa. Todos los algoritmos exactos conocidos necesitan un tiempo exponencial. Son inviables para ejemplares grandes del problema.

Se puede representar este problema mediante un grafo completo no dirigido con n vértices (el grafo sería dirigido si la matriz de distancias no fuese simétrica). Un posible algoritmo voraz escogería en cada iteración la arista más corta aún no considerada que cumpliera las dos condiciones siguientes:

* no formar un ciclo con las aristas ya seleccionadas (excepto en la última iteración, que completa el viaje).
* no es la tercera arista que incide en el mismo vértice de entre los escogidos.

Por ejemplo, consideremos el problema con seis ciudades y con la siguiente matriz de distancias:

| **Nodos** | **2** | **3** | **4** | **5** | **6** |
|---|---|---|---|---|---|
| **1** | 3 | 10 | 11 | 7 | 25 |
| **2** |   | 6 | 12 | 8 | 26 |
| **3** |   |   | 9 | 4 | 20 |
| **4** |   |   |   | 5 | 15 |
| **5** |   |   |   |   | 18 |

Se escogerían las aristas en el orden {1,2}, {3,5}, {4,5}, {2,3}, {4,6}, {1,6} para formar el ciclo (1,2,3,5,4,6,1) de longitud 58. La arista {1,5} sería rechazada porque formaría el ciclo incompleto (1,2,3,5,1) y además porque sería la tercera arista que incide en el vértice 5.

En este caso, el algoritmo voraz no encuentra el ciclo óptimo ya que, por ejemplo, el ciclo (1,2,3,6,4,5,1) tiene una longitud de 56.

### Aplicación práctica de pilas: Las torres de Hanói

```java
import java.util.Stack;

public class Hanoi {

    private int piezas;
    private Stack<Integer>[] p = new Stack[3];

    public Hanoi(int num) {
        p[0] = new Stack<Integer>();
        p[1] = new Stack<Integer>();
        p[2] = new Stack<Integer>();
        piezas = num;
        for (int i = piezas; i > 0; i--) {
            p[0].push((Integer) i);
        }

    }

    public void muestra(Stack<Integer> p, int n) {
        Stack<Integer> aux = new Stack<Integer>();
        System.out.println("Pila " + n + ":");
        while (!p.empty()) {
            int num = (int) p.pop();
            System.out.println(disco(num));
            aux.push(num);
        }
        while (!aux.empty()) {
            p.push(aux.pop());
        }

        System.out.println();
    }

    public void mostrar() {
        muestra(p[0], 1);
        System.out.println();
        muestra(p[1], 2);
        System.out.println();
        muestra(p[2], 3);
        System.out.println();
    }

    public boolean intercambiar(int p1, int p2) {
        boolean seguir = true;
        if (!p[p1].empty() && p[p2].empty()) {
            p[p2].push(p[p1].pop());
        } else if (!p[p1].empty() && !p[p2].empty() && ((p[p2].peek()
                > (p[p1].peek())))) {
            p[p2].push(p[p1].pop());
        } else {
            System.out.println("¡ Movimiento no valido !");
        }
        if (p[1].size() == piezas || p[2].size() == piezas) {
            seguir = false;
        }
        return seguir;
    }

    private String disco(int n) {
        String s = "";
        switch (n) {
            case 1:
                s = " X";
                break;
            case 2:
                s = " XXX";
                break;
            case 3:
                s = " XXXXX";
                break;
            case 4:
                s = " XXXXXXX";
                break;
            case 5:
                s = " XXXXXXXXX";
                break;
            case 6:
                s = "XXXXXXXXXXX";
                break;
        }
        return s;
    }
}

import java.util.Scanner;

public class HanoiApp {

    private static Scanner sc = new Scanner(System.in);

    public static void main(String[] args) {
        int pilaA;
        int pilaB;
        System.out.println("Torres de Han\u00F3i");
        System.out.print("Número de piezas (2-6): ");

        Hanoi h = new Hanoi(seleccion(2, 6));
        do {
            h.mostrar();
            System.out.print("Pila origen (1-3): ");
            pilaA = seleccion(1, 3);
            System.out.print("Pila destino(1-3): ");
            pilaB = seleccion(1, 3);
        } while (h.intercambiar(pilaA - 1, pilaB - 1));
        h.mostrar();
        System.out.println("¡JUEGO SUPERADO!");
        sc.close();
    }

    private static int seleccion(int min, int max) {
        int valor;
        do {
            try {
                valor = sc.nextInt();
            } catch (Exception ex) {
                valor = 0;
                sc.nextLine();
            }
            if (valor < min || valor > max) {
                System.out.println("Debe introducir un número entre " + min + " y " + max);
            }
        } while (valor < min || valor > max);

        return valor;
    }
}
```

### Referencias

* Roldán, A. (s. f.). 🥇🥇 ***Programación Orientada a Objetos***. Ciberaula. [https://www.ciberaula.com/cursos/java/programacion\_orientada\_objetos.php](https://www.ciberaula.com/cursos/java/programacion_orientada_objetos.php)
* Castañeda, T. (s. f.). ***HEURÍSTICAS y EL PROBLEMA DEL AGENTE VIAJERO***. [https://tomassacast.blogspot.com/2014/03/heuristicas-y-el-problema-del-agente.html](https://tomassacast.blogspot.com/2014/03/heuristicas-y-el-problema-del-agente.html)
