---
layout: page
title: 4.3. Arrays bidimiensionales (matrices)
permalink: /estructuras-almacenamiento/arrays-bidimiensionales-matrices/
nav_order: 3
has_children: true
parent: 4. Estructuras de almacenamiento
grandparent: Programación
---

## 4.3. Arrays bidimiensionales (matrices)
{: .no_toc }

- TOC
{:toc}

Una **matriz, tabla o array bidimiensional**, como un array unidimensional, es una colección de elementos individuales, todos del mismo tipo, agrupados bajo el mismo identificador. La diferencia con el array unidimensional es que, en el momento de declararlo y de acceder a cada elemento individual, debemos utilizar dos índices en lugar de uno. Por ejemplo:

```java
int[][] matriz = new int[4][4];
```

Tenemos aquí una variable compleja llamada matriz que no consta de 4 elementos enteros, sino de 16, es decir, 4x4. Podemos representar gráficamente la matriz como una tabla:

|   | Columnas |   |   |   |
|---|---|---|---|---|
| Filas | 0 | 1 | 2 | 3 |
| 0 |   |   |   |   |
| 1 |   |   |   |   |
| 2 |   |   |   |   |
| 3 |   |   |   |   |

Cada casilla de la tabla o matriz es identificable mediante una pareja de índices. Normalmente, el primero de los índices se refiere a la fila, y el segundo, a la columna. Por ejemplo, si hacemos estas asignaciones:

```java
matriz[0][0] = 5;
matriz[1][0] = 1;
matriz[3][2] = 13;
```

…el estado en el que quedará la matriz será el siguiente:

|   | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| 0 | 5 |   |   |   |
| 1 | 1 |   |   |   |
| 2 |   |   |   |   |
| 3 |   |   | 13 |   |

Por descontado, los dos índices de la matriz pueden ser diferentes, obteniéndose tablas que son más anchas que altas o más altas que anchas.

Una matriz es realmente un array de arrays unidimensionales, así que la salida por pantalla de las siguientes instrucciones será, respectivamente, 4 y 4. El primer 4 se refiere al número de filas de la matriz, y,  el segundo, al número de columnas de la primera fila:

```java
System.out.println(matriz.length);
System.out.println(matriz[0].length);
```

Por lo demás, las matrices se utilizan exactamente igual que los arrays unidimensionales. A modo de ejemplo, este sería el código para inicializar una matriz de 5x10 enteros con todos sus elementos a 0. Observa cómo se usan los dos bucles anidados para acceder a todos los elementos:

```java
int m[][] = new int[5][10];
int i, j;
for (i = 0; i <= 4; i++) {
   for (j = 0; j <= 9; j++) {
       m[i][j] = 0;
   }
}
```

### 4.3.1. Arrays de múltiples dimensiones

Del mismo modo que a los arrays unidimensionales se les puede añadir un segundo índice, obteniendo las matrices, se puede generalizar esta práctica, dando lugar a **arrays multidimensionales**. Por ejemplo, el siguiente es un array de cinco dimensiones compuesto de números enteros:

```java
int ejemplo[][][][] = new int[10][10][4][5][7];
```

Estos arrays no se pueden representar gráficamente (aunque con los de tres dimensiones se puede intentar dibujar un cubo), pero su utilización es idéntica a la de los arrays de una o dos dimensiones.
