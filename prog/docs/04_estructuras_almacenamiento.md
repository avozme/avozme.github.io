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

Hasta ahora hemos trabajado con los **tipos primitivos** de Java (enteros, reales, caracteres y lógicos) y con clases más o menos complejas creadas por nosotros o utilizadas a partir de la librería de clases del JDK, tales como `String`, `Scanner` o `Math`.

Sin embargo, en los programas reales esto no suele ser suficiente, sino que, para tratar de modelar el mundo real, es frecuente recurrir a clases capaces de **almacenar en su interior muchos objetos** que, a su vez, pueden ser de tipos primitivos u otros objetos.

Estas clases que almacenan dentro muchos objetos se llaman a menudo **colecciones** o **estructuras de almacenamiento**. Este último nombre viene de la anticuada denominación "estructuras de datos" que se usaba en programación estructurada.

En este tema vamos a hacer un repaso por las principales clases para almacenamiento y manipulación de datos que existen en Java. Empezaremos por los **arrays estáticos** convencionales (también llamados vectores, matrices o arreglos), seguiremos con las poderosas **colecciones** de Java (`Vector`, `ArrayList`, `HashMap` y otros) y, por supuesto, hablaremos por fin de los omnipresentes `Strings`, que ya hemos manejado de forma intuitiva y que ahora formalizaremos.
