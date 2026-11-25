---
layout: page
title: 9. Ficheros
permalink: /ficheros/
nav_order: 9
has_children: true
parent: Programación
---
# UD 9. Ficheros
{: .no_toc }

![Imagen de introducción al tema 9](../assets/images/09_intro.png)

{: .no_toc }
- TOC
{:toc}

Normalmente, las operaciones de entrada y salida de datos de nuestros programas se hacen a través del teclado o ratón (dispositivos típicos de entrada) y la pantalla (dispositivo típico de salida). Pero los programas pueden enviar y recibir datos desde otros dispositivos, como la memoria secundaria; es decir, pueden **enviar datos hacia un archivo o recibirlos de él**.

Además, todos los datos que hemos manejado, ya sea mediante tipos de datos simples o estructuras complejas, han estado alojados en la **memoria principal** del ordenador, de manera que al apagar éste, o antes, al terminar el programa, toda esa información se perdía. Como es natural, también es posible almacenar datos en **memoria secundaria**, es decir, en dispositivos tales como discos duros, discos flexibles, discos ópticos, memorias USB, etc. Estas memorias se caracterizan por ser **más lentas** que la memoria principal del ordenador, pero también disponen de **más espacio** de almacenamiento, y **no son volátiles**, es decir, no pierden su contenido al desconectar el ordenador.

Para **almacenar datos en estas memorias secundarias** tenemos dos opciones: o usar un sistema gestor de bases de datos (algo que trabajamos en otro capítulo de este curso) o una estructura de ficheros.

Los **archivos** o **ficheros** (en inglés, files) no son más que agrupaciones de datos en memoria secundaria. En este tema vamos a aprender a manipular archivos desde Java tanto con el enfoque clásico (**java.io**) como con el enfoque moderno (**NIO2**). Empezaremos con los conceptos básicos sobre archivos y progresaremos hacia el uso de ficheros secuenciales y de acceso aleatorio con java.io (librería clásica de Java) y con NIO2 (la librería actual de Java). Terminaremos el tema con una colección de buenas prácticas recomendables para trabajar con ficheros desde Java.
