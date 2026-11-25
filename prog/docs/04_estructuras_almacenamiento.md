---
layout: page
title: 4. Estructuras de almacenamiento
permalink: /estructuras-almacenamiento/
nav_order: 4
has_children: true
parent: Programación
---
# UD 4. Estructuras de almacenamiento
{: .no_toc }

![Imagen de introducción al tema 4](../assets/images/04_intro.png)

{: .no_toc }
- TOC
{:toc}

Hasta ahora hemos trabajado con los tipos primitivos de Java (enteros, reales, caracteres y lógicos) y con clases más o menos complejas creadas por nosotros o utilizadas a partir de la librería de clases del JDK, tales como String o Math.

Sin embargo, en los programas reales esto no suele ser suficiente, sino que, para tratar de modelar el mundo real, es frecuente recurrir a clases capaces de manejar en su interior varios objetos que, a su vez, pueden ser tipos primitivos u otras clases, y así sucesivamente.

En OOP existen ciertas clases predefinidas que se adaptan muy bien a muchos problemas reales. Son las versiones orientadas a objetos de las estructuras de datos clásicas, de modo que podemos llamarlas **clases para almacenamiento y manipulación de datos**. En efecto, todas las viejas estructuras de datos de la programación clásica se han reconvertido en clases de la jerarquía de clases de las que podemos instanciar los objetos que necesitemos para luego pedir al propio dato que opere consigo mismo. Por ejemplo, podemos crear un array y pedirle al array que se ordene, en lugar de tener que encargarnos nosotros de hacerlo (o tener que pedírselo a otro fragmento de código ajeno al array).

En este tema vamos a hacer un repaso por las principales clases para almacenamiento y manipulación de datos que existen en Java. Empezaremos por los arrays convencionales (también llamados vectores, matrices o arreglos), pero no nos olvidaremos de las poderosas colecciones (Vector, ArrayList y otros sucedáneos) ni, por supuesto, de los omnipresentes Strings, que ya hemos manejado de forma intuitiva y que ahora formalizaremos.

Terminaremos el tema con un apéndice donde explicaremos cómo empaquetar nuestros cada vez más complejos programas en archivos JAR para su distribución.
