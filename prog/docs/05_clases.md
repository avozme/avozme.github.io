---
layout: page
title: 5. Clases
permalink: /clases/
nav_order: 5
has_children: true
parent: Programación
---
# UD 5. Clases: profundizando en la POO
{: .no_toc }

![Imagen de introducción al tema 5](../assets/images/05_intro.png)

{: .no_toc }
- TOC
{:toc}

¿Sigues con nosotros? Enhorabuena. Aprender a programar es difícil (¿lo habíamos dicho ya?) y requiere constancia y compromiso, así que muchos de los que empezaron este curso nunca llegarán hasta este punto. Por eso te felicito por seguir aquí.

Ya hemos plantado los cimientos: sabemos construir pequeños programas con un par de clases funcionando en modo amo-esclavo (o cliente-servidor) y sabemos escribir el código de los métodos de esas clases para que hagan lo que necesitamos utilizando las viejas herramientas de la programación estructurada (recuerda que la programación orientada a objetos es una evolución de la programación estructurada clásica).

Con esto ya se pueden hacer muchas cosas, pero aún no puedes crear programas realmente grandes y complejos. Para eso, necesitamos algo más que un par de clases en modo cliente-servidor: necesitamos un diseño de clases más complejo e incorporar algunos otros detalles a nuestros objetos para recoger en ellos parte de la complejidad del mundo real que pretendemos modelar en los programas informáticos.

No te voy a engañar: crear un diseño de clases para una aplicación compleja es algo que está, ahora mismo, más allá de tu capacidad, y lo estará durante mucho tiempo. Esa tarea corresponde a unos profesionales llamados analistas, no a los programadores. Muchos analistas fueron programadores antes de convertirse en analistas, pero son necesarios años de experiencia antes de poder dar el salto. Por emplear una analogía que todos entenderemos: el analista es el arquitecto y el programador es el albañil. Un albañil, por bueno que sea en su muy respetable oficio, no puede convertirse de la noche a la mañana en arquitecto. ¡Bastante difícil es ser un buen albañil!

De modo que no podemos crear diseños complejos con cientos de clases interactuando de manera armoniosa entre sí sin estudiar antes arquitectura (es decir, ingeniería del software) y sin acumular muchas horas de vuelo. Pero entre los programas que usan solo dos clases en modo cliente-servidor y los programas que usan cientos de clases interactuando armoniosamente, hay muchos escalones intermedios a los que el programador-albañil sí puede llegar. Digamos que un albañil no puede diseñar un gran rascacielos o un conjunto residencial, pero sí la casa de aperos del pueblo o incluso una vivienda unifamiliar sencillita.

Ese es el propósito de este capítulo: proporcionarte las herramientas para dar ese paso que te permita construir aplicaciones más complejas, que utilicen varias clases interrelacionadas de manera razonable y que empiecen a exprimir la potencia del paradigma de orientación a objetos.

Empezaremos el capítulo aprendiendo a crear nuestros propios paquetes de clases en Java. Después daremos algunas pautas básicas de diseño de clases y hablaremos de los niveles de acceso (*public*, *protected*, *private*), de los objetos *this* y *super* y de la clase *Object*.

Nos detendremos después en las diferencias entre atributos y métodos de clase y de instancia, y cuándo conviene usar uno u otro, y profundizaremos en los constructores y los destructores.

Luego hablaremos de los interfaces y los *wrappers*, así como de las clases y métodos abstractos, y trataremos con bastante profundidad las posibilidades del polimorfismo en Java. Y, por supuesto, no nos olvidaremos de la herencia, una de las peculiaridades más destacadas de los lenguajes orientados a objeto.

Será un capítulo más teórico que el anterior, aunque mostraremos muchos ejemplos y propondremos un montón de ejercicios. Estás a punto de adentrarte en algunos de los vericuetos más arcanos del paradigma de orientación a objetos.

Abróchate el cinturón, que partimos.
