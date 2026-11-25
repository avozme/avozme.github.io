---
layout: page
title: 4.6. Arrays de objetos
permalink: /estructuras-almacenamiento/arrays-objetos/
nav_order: 6
has_children: true
parent: 4. Estructuras de almacenamiento
grandparent: Programación
---

## 4.6. Arrays de objetos

Una extensión natural de todo lo visto hasta ahora son los arrays de objetos. Se trata de arrays unidimensionales, matrices o arrays de cualquier dimensión cuyos elementos no son tipos primitivos, sino clases. Por ejemplo, Strings.

Es un caso obvio de lo-junto-todo-para-obtener-algo-más-grande que deberías estar preparado/a para utilizar en este momento. Te mostramos a continuación un pequeño ejemplo. Trata de averiguar lo que hace antes de leerlo más abajo.

```java
public class Test
{
   private static String[] lista;
   final static int POS = 10;   // Número de posiciones del array
   public static void muestra()
   {
      for (int i = 0; i < POS; i++)
         System.out.print(lista[i] + " ");
   }
   public static void main(String[] args)
   {
      lista = new String[POS];
      for (int i = 0; i < POS; i++)
      {
         String ln = System.console().readLine();
         lista[i] = ln.toString();
      }
      muestra();
   }
}
```

Solución: esta clase crea un array de 10 strings y pide al usuario que teclee 10 cadenas para rellenar el array. Posteriormente se muestra el contenido de los 10 strings por pantalla.
