---
layout: page
title: 1.2. Los lenguajes de programación
permalink: /introduccion-programacion/lenguajes-programacion/
nav_order: 2
has_children: true
parent: 1. Introducción a la programación
grandparent: Programación
---

## 1.2. Los lenguajes de programación
{: .no_toc }

- TOC
{:toc}

Podemos definir un lenguaje de programación como **un conjunto de símbolos que se combinan utilizando una sintaxis estricta para transmitir instrucciones a un ordenador**.

Dicho de otro modo: el lenguaje de programación es el código con el que podemos pasarle al ordenador las órdenes de un programa. Hasta ahora hemos usado el lenguaje natural para escribir esas órdenes. Ahora llega el momento de traducir ese lenguaje natural en un código real, el lenguaje de programación, comprensible por la máquina.

Lenguajes de programación hay muchos, cada uno con sus ventajas e inconvenientes. Conviene, por tanto, clasificarlos en categorías. Encontrarás habitualmente estas tres clasificaciones:

* La primera, según la época del lenguaje y el paradigma (o estilo) de programación que permite.
* La segunda, atendiendo al nivel de abstracción del lenguaje, distinguirá entre lenguajes de bajo nivel y de alto nivel.
* La tercera, según el proceso de traducción a código máquina, distinguirá entre lenguajes interpretados, compilados y ensamblados.

Hay otras formas de clasificar los lenguajes, desde luego, pero por ahora nos servirá para orientarnos.

### 1.2.1. Brevísima evolución histórica de los lenguajes de programación

Desde los gloriosos tiempos del ENIAC y el UNIVAC, que se programaban accionando interruptores y palancas, han cambiado mucho las cosas. Los estilos de programación han evolucionado mediante un proceso continuo de investigación, ensayo y error, y podemos distinguir estos periodos:

* El periodo de programación desestructurada de las primeras décadas de la informática (más o menos, entre 1950 y 1970).
* El periodo de la programación estructurada clásica (entre 1970 y 1990)
* El periodo de la programación modular, que coexiste con la anterior (entre 1970 y 1990)
* El periodo de la programación orientada a objetos (desde la década de 1990 hasta la actualidad)
* El periodo de la programación dirigida por eventos, que coexiste con el anterior (desde 2000, aproximadamente, hasta la actualidad)

#### Programación desestructurada

Un programa de ordenador, como hemos dicho, es un conjunto de instrucciones que el ordenador puede entender y que ejecuta en un determinado orden. Generalmente, el orden de ejecución de las instrucciones es el mismo que el orden en el que el programador las escribió, pero en ocasiones, como veremos, es imprescindible repetir un conjunto de instrucciones varias veces (a esto se le llama técnicamente *bucle*), o saltar hacia delante o hacia atrás en la lista de instrucciones.

La programación desestructurada clásica utiliza indistintamente bucles y saltos entremezclados hasta conseguir el correcto funcionamiento del programa. Debido a ésto, este tipo de programación es farragosa, confusa, e implica una alta probabilidad de errores. Estos defectos se hacen más patentes cuanto más grande es el programa, llegando a un punto en que el código se hace inmanejable (es lo que se suele denominar, muy gráficamente, *código spaghetti*)

Este tipo de programación cayó en desuso tras la crisis del software de los años 70. Hoy se considera una mala práctica y debe ser evitada siempre.

Los lenguajes de programación más antiguos pertenecen a esta época: Fortran, Cobol, Simula, Basic… Muchos de ellos han evolucionado y cambiado con el tiempo para adaptarse a los nuevos paradigmas, y por eso aún siguen usándose, aunque de forma mucho más marginal que en sus buenos tiempos.

#### Programación estructurada

E. W. Dijkstra, de la Universidad de Eindhoven, introdujo este concepto en los años 70 del siglo XX con el fin de eliminar las limitaciones de la programación convencional.

La programación estructurada es una técnica de programación que utiliza una serie de estructuras específicas que optimizan los recursos lógicos y físicos del ordenador. Estas estructuras (de ahí viene el nombre de programación estructurada) y las reglas de uso que implican las veremos en más adelante y las pondremos en práctica a lo largo de todo el curso, ya que Java las ha heredado directamente de los lenguajes de aquella época.

A este tipo de lenguajes también se les llama a veces *imperativos* o *de tercera generación.*

Ejemplos de lenguajes estructurados son C, Pascal o Modula-2. Los lenguajes más antiguos, como Fortran o Cobol, evolucionaron para adaptarse a este paradigma, aunque seguían permitiendo hacer programación desestructurada si el programador así lo deseaba.

#### Programación modular

Esta otra técnica de programación no es excluyente de la anterior, sino que se pueden utilizar conjuntamente. Es decir, un programa puede ser a la vez modular y estructurado. Y, de hecho, suele serlo.

La programación modular consiste en dividir un programa complejo en varios programas sencillos que interaccionan de algún modo. Cada programa sencillo se llama módulo y deben ser independientes entre sí, es decir, no deben interferir con otros módulos, aunque sí cooperar con ellos en la resolución del problema global.

#### Programación orientada a objetos

La programación orientada a objetos (OOP, por sus siglas en inglés, Object-Oriented Programming) es una evolución de las anteriores. Básicamente, se trata de programación estructurada y modular en la que las instrucciones y los datos se encierran en entidades llamadas clases, de las que luego se crean los objetos. Tanquilidad: por ahora no te preocupes de esos detalles. Pronto llegaremos.

En la actualidad, todos los lenguajes imperativos modernos permiten algún tipo de orientación a objetos, y es el estilo de programación predominante en la industria desde finales del siglo XX. Incluso los lenguajes más clásicos (como C), han evolucionado para permitir la orientación a objetos (C++).

Casi todos los lenguajes de los que hayas oído hablar recientemente son orientados a objetos en mayor o menor medida: C++, C#, Java, Python, Ruby, PHP (en sus primeras versiones, no lo era), Javascript (no confundir con Java), Visual Basic, Dephi, Rust, Go y un largo etcétera.

Java, el lenguaje que aprenderemos a usar en este curso, está orientado a objetos y fue creado y diseñado con ese propósito. En Java no se puede desarrollar solo programación estructurada y modular: por narices hay que desarrollar los programas usando la orientación a objetos.

#### Programación dirigida por eventos

La popularidad de las aplicaciones con interfaz gráfico a finales del siglo XX y, algo más tarde, la explosión de las aplicaciones web, hizo que los lenguajes orientados a objetos se enriquecieran con este nuevo paradigma.

Básicamente, la programación dirigida por eventos es igual que la orientada a objetos, solo que los programas no se ejecutan de principio a fin como antiguamente, sino que pequeños fragmentos del programa se lanzan cada vez que ocurre alguna cosa. Por ejemplo, si el usuario pulsa un botón, se ejecuta un fragmento del programa; si llega un paquete de datos por la red, se ejecuta otro fragmento distinto. "Pulsar un botón" o "llegar un paquete por la red" son los eventos. Por eso este paradigma se denomina "dirigido por eventos".

Java, como muchos otros lenguajes actuales, incorpora características de este paradigma para, por ejemplo, la implementación de interfaces gráficos de usuario.

#### Otros paradigmas de programación

Existen otros estilos de programación muy diferentes de los mencionados, tales como la programación concurrente, la declarativa o la funcional, pero se utilizan en ámbitos muy específicos y minoritarios (por ejemplo, en las investigaciones con inteligencias artificiales) y no es nuestro propósito describirlos aquí.

### 1.2.2. Lenguajes de alto y bajo nivel

El ordenador, como es sabido, solo puede manejar ceros y unos, es decir, código o lenguaje binario. Los seres humanos, por el contrario, utilizamos un lenguaje mucho más complejo, con montones de símbolos y reglas sintácticas y semánticas, que denominaremos lenguaje natural.

Entre estos dos extremos (lenguaje binario y lenguaje natural) se encuentran los lenguajes de programación. Tienen cierto parecido con el lenguaje natural, pero son mucho más reducidos y estrictos en su sintaxis y semántica, para acercarse a las limitaciones del lenguaje binario.

Hay lenguajes de programación muy próximos al lenguaje binario: a éstos los llamamos lenguajes de bajo nivel de abstracción. Y los hay más próximos al lenguaje natural: son los lenguajes de alto nivel de abstracción.

#### Lenguajes de bajo nivel

Son los lenguajes más cercanos a la máquina. Los programas directamente escritos en código binario se dice que están en lenguaje máquina que, por lo tanto, es el lenguaje de más bajo nivel que existe.

Las instrucciones del lenguaje máquina realizan tareas muy sencillas, como, por ejemplo, sumar dos números, detectar qué tecla se ha pulsado en el teclado o escribir algo en la pantalla del ordenador. Cuando se combinan adecuadamente muchas de estas instrucciones sencillas se obtiene un programa de ordenador que puede realizar tareas muy complejas.

A pesar de la simplicidad de las instrucciones del lenguaje máquina, la forma de escribirlas es muy complicada, ya que hay que hacerlo en binario. En los primeros años de la informática los ordenadores se programaban directamente en lenguaje máquina, lo cual convertía la tarea de programar en una verdadera pesadilla. Por ejemplo, una instrucción para sumar dos números en lenguaje máquina puede tener este aspecto:

```text
110100100101110010100010001001111010010110110
```

Cuando los ordenadores fueron haciéndose más potentes, pronto se vio que con el lenguaje máquina no se podrían crear programas que aprovechasen esa potencia por la sencilla razón de que era demasiado difícil programar así: no se podía hacer nada demasiado complicado porque el cerebro humano no está “diseñado” para pensar en binario.

Surgió entonces la idea de utilizar el propio ordenador como traductor: ¿por qué no escribir una instrucción como la anterior, que suma dos números, de una forma más parecida al lenguaje humano y que luego un pequeño programa de ordenador se encargue de traducir esa instrucción a su correspondiente ristra de ceros y unos? Así apareció el lenguaje ensamblador, cuyas instrucciones son equivalentes a las del lenguaje máquina, pero se escriben con palabras similares a las del lenguaje humano. Por ejemplo, para sumar dos números, la instrucción en ensamblador puede ser algo como:

```text
ADD  D1, D2
```

Los lenguajes de bajo nivel se caracterizan por ser dependientes del hardware de la máquina. Es decir: un programa escrito en lenguaje máquina o en ensamblador para un procesador con arquitectura x86 no funcionará, por ejemplo, en un smartphone con arquitectura ARM, a menos que sea modificado sustancialmente. Incluso puede tener serios problemas para funcionar en máquinas de la misma familia pero con el resto del hardware diferente, o con un sistema operativo distinto.

#### Lenguajes de alto nivel

Siguiendo el razonamiento anterior (utilizar el propio ordenador como traductor), en los años sesenta se empezaron a desarrollar lenguajes cada vez más complejos, en los que cada instrucción ya no se correspondía exactamente con una instrucción del lenguaje máquina, sino con varias. Estos son los lenguajes de alto nivel o, simplemente, L.A.N. (no confundir con "red de área local")

Lógicamente, la traducción desde un lenguaje de alto nivel a lenguaje máquina es mucho más compleja que desde lenguaje ensamblador, por lo que los traductores se han hecho cada vez más complicados.

Una característica muy importante de los lenguajes de alto nivel es que son independientes del hardware, lo que implica que los programas desarrollados con estos lenguajes pueden ser ejecutados en ordenadores con hardware totalmente distinto. A esto se le llama portabilidad.

Los programas encargados de traducir el código de alto nivel a código máquina se llaman compiladores e intérpretes. Son programas muy complejos que generan el código binario equivalente al código de alto nivel para una máquina concreta. Por lo tanto, el programa de alto nivel, que es portable de un hardware a otro, debe ser traducido a código máquina en cada tipo de máquina en la que se pretenda ejecutar.

Los ejemplos de lenguajes de alto nivel son innumerables, y la lista incluye casi todos de los que has oído hablar alguna vez: Basic, Cobol, Fortran, Ada, C, PHP, Python, Java, Perl, etc.

#### Comparación entre los lenguajes de alto y bajo nivel

| LENGUAJES DE BAJO NIVEL | LENGUAJES DE ALTO NIVEL |
|---|---|
| Ventajas | Inconvenientes |
| Son comprensibles directamente por la máquina (aunque el ensamblador necesita una pequeña traducción) | Necesitan ser traducidos por medio de complicados programas (compiladores e intérpretes) |
| Los programas se ejecutan muy rápidamente (si están bien escritos, claro) | La traducción automática del código de alto nivel al código máquina siempre genera programas menos eficientes que si se escribieran directamente en binario |
| Ocupan menos espacio en memoria | Ocupan más espacio en memoria |
| Permiten controlar directamente el hardware, por lo que son apropiados para la programación de sistemas | En general, solo pueden acceder al hardware utilizando al sistema operativo como intermediario. Pero, entonces, ¿cómo programar el sistema operativo, que necesita controlar directamente el hardware? |
| Inconvenientes | Ventajas |
| Son completamente dependientes del hardware. Un programa escrito para determinado tipo de máquina no funcionará en un ordenador con diferente arquitectura. | Son portables, es decir, independientes del hardware. Un programa escrito en una máquina puede funcionar en otra con hardware distinto, siempre que se vuelva a traducir a binario en la máquina nueva. |
| Incluso los programas más sencillos son largos y farragosos | Los programas son más sencillos, ya que una sola instrucción puede equivaler a varias instrucciones binarias. |
| Los programas son difíciles de escribir, depurar y mantener | Los programas son más fáciles de escribir, depurar y mantener |
| Es imposible resolver problemas muy complejos | Es posible, aunque difícil, enfrentarse a problemas muy complejos |

Enfrentando las ventajas e inconvenientes de unos y otros, se concluye que, en general, es preferible usar lenguajes de alto nivel para el desarrollo de aplicaciones, reservando los de bajo nivel para casos muy concretos en los que la velocidad de ejecución o el control del hardware sean vitales. Por ejemplo, los sistemas operativos más conocidos, como Windows, MacOS o Linux, están programados casi en su totalidad con lenguajes de alto nivel (generalmente C o C++), reservando un pequeño porcentaje del código a rutinas en ensamblador.

También hay que destacar que no todos los lenguajes de alto nivel son iguales. Los hay de "más alto nivel" que otros. C tiene sin duda menor nivel de abstracción que, por ejemplo, Java; pero, por eso mismo, los programas en C son más rápidos y eficientes que los escritos en Java, y también más difíciles de escribir y depurar.

De modo que no hay un lenguaje mejor que otro: todo depende de para qué lo queramos.

### 1.2.3. Ensambladores, compiladores e intérpretes

Cuando programamos en un lenguaje distinto del lenguaje máquina, nuestro código debe ser traducido a código binario para que el ordenador pueda entenderlo y ejecutarlo. Existe un programa específico encargado de hacer esa traducción y que, dependiendo del lenguaje en el que hayamos escrito nuestro programa, puede ser un ensamblador, un compilador o un intérprete.

#### Ensambladores

Se llaman ensambladores los programas encargados de traducir los programas escritos en ensamblador a código binario.

Fíjate que tanto el programa traductor como el lenguaje se llaman del mismo modo: ensamblador.

Como el lenguaje ensamblador es muy próximo al binario, estos traductores son programas relativamente sencillos.

![Ensambladores](../../assets/images/01_ensamblador.png)

*Fig. 1: El programa ensamblador traduce el código ensamblador a código binario.*

#### Compiladores

El compilador es un programa que traduce el código de alto nivel a código binario. Es, por tanto, parecido al ensamblador, pero mucho más complejo, ya que las diferencias entre los lenguajes de alto nivel y el código binario son muy grandes.

El programa escrito en lenguaje de alto nivel se denomina programa fuente o **código fuente**. El programa traducido a código binario se llama programa objeto o **código objeto**. Por lo tanto, el compilador se encarga de convertir el programa fuente en un programa objeto.

Una vez que se ha obtenido el programa objeto ya no es necesario volver a realizar la traducción (o compilación), a menos que se haga alguna modificación en el programa fuente, en cuyo caso habría que volver a compilarlo.

El programa objeto, una vez generado, puede ejecutarse en la máquina en la que fue compilado, o en otra de similares características (procesador, sistema operativo, etc.). Cuando se usa programación modular, puede ser necesario un proceso previo de enlace de los diferentes módulos, pero de esto ya hablaremos más adelante.

![Compiladores](../../assets/images/01_compilador.png)

*Fig. 2: El compilador traduce el lenguaje de alto nivel a código binario antes de la ejecución, produciendo un programa binario ejecutable.*

#### Intérpretes

El intérprete es un programa que traduce el código de alto nivel a código binario pero, a diferencia del compilador, lo hace en tiempo de ejecución. Es decir, no se hace un proceso previo de traducción de todo el programa fuente a binario, sino que se va traduciendo y ejecutando instrucción por instrucción.

![Intérpretes](../../assets/images/01_interprete.png)

*Fig. 3: El intérprete traduce el lenguaje de alto nivel a código binario en tiempo de ejecución, ejecutando cada instrucción conforme la traduce.*

#### Compiladores frente a intérpretes

El intérprete es notablemente más lento que el compilador, ya que realiza la traducción al mismo tiempo que la ejecución. Además, esa traducción se lleva a cabo siempre que se ejecuta el programa, mientras que el compilador sólo la hace una vez. Por estos motivos, un mismo programa interpretado y compilado se ejecuta mucho más despacio en el primer caso.

La ventaja de los intérpretes es que hacen que los programas sean más portables. Así, un programa compilado, por ejemplo, en una máquina PC bajo sistema operativo Windows no funcionará en un Mac, en un PC bajo Linux o en un smartphone con Android, a menos que recompilemos el programa fuente en el nuevo sistema. En cambio, un programa interpretado funcionará en todas las plataformas, siempre que dispongamos del intérprete en cada una de ellas.

JavaScript es un ejemplo de lenguaje interpretado. Esto permite que los programas JavaScript (llamados comúnmente *scripts*) puedan funcionar en cualquier máquina que disponga de un navegador de Internet capaz de interpretarlos. En cambio, C/C++ es un lenguaje compilado, lo que hace que los programas desarrollados con estos lenguajes se ejecuten más rápido que sus equivalentes en JavaScript, aunque obliga a volver a compilarlos si se desea ejecutarlos en una máquina con diferente hardware o diferente sistema operativo.

#### Bytecode: el caso peculiar de Java

En el diseño original del lenguaje Java estaba la premisa de hacer un lenguaje altamente portable (como son todos los lenguajes interpretados) y, al mismo tiempo, altamente eficiente (como son, por regla general, los lenguajes compilados). Prueba de que lo consiguieron, o que estuvieron cerca de ello, es la ubicuidad actual del lenguaje Java en todo tipo de soportes y plataformas.

Para conseguirlo, los diseñadores de Java idearon lo que podríamos denominar una *semicompilación*, de modo que el código fuente se compila en un código binario, pero no el código binario de una máquina real, sino el de una máquina ficticia. Ese código binario se denomina **bytecode**.

Esa máquina ficticia, con su CPU, sus registros y todo su hardware, se emula mediante un software especial denominado máquina virtual de Java (JVM = Java Virtual Machine). La JVM toma el código binario del bytecode y lo interpreta, traduciéndolo en tiempo de ejecución al código binario real del sistema sobre el que se está trabajando.

La ventaja de este procedimiento es que la traducción del bytecode al código binario real es mucho más rápida que una interpretación tradicional, porque el bytecode ya es un código binario. Por lo tanto, la JVM se limita a formatear las instrucciones del bytecode para hacerlas comprensibles por la máquina real, y no tiene que realizar una traducción completa.

Por ese motivo, un programa escrito en Java y compilado en una arquitectura cualquiera, funcionará sin problemas al ejecutarlo en cualquier otra arquitectura, con el único requisito de haber instalado la JVM en el ordenador de destino.

Todo este proceso se describe en las siguientes figuras. Por ejemplo, supongamos que tenemos una plataforma Intel con un sistema Windows y el JDK instalado, y en ella desarrollamos una aplicación escrita en Java y la compilamos:

![Bytecode: el caso peculiar de Java](../../assets/images/01_bytecode_compilador_java.jpg)

*Fig. 4. El compilador de Java convierte el código fuente en código objeto para la máquina virtual de Java (bytecode).*

Hemos obtenido un programa “semicompilado” en un código binario de una máquina virtual. Nótese que hubiéramos obtenido exactamente lo mismo si estuviéramos trabajando bajo GNU/Linux, MacOS, Android o cualquier otro sistema.

Ahora, nos llevamos ese programa “semicompilado” a alguna otra plataforma, digamos un smartphone con Android y la JVM correctamente instalada. Bastará con lanzar la aplicación para que la JVM tome el control y realice la traducción final, al modo de los antiguos intérpretes, del bytecode al código binario nativo de nuestro smartphone:

![Bytecode: el caso peculiar de Java](../../assets/images/01_bytecode_jvm.jpg)

*Fig. 5. La máquina virtual de Java (JVM) interpreta el bytecode durante la ejecución del programa.*

Este doble proceso de “semicompilación” seguida de “semiinterpretacion” consigue el doble objetivo planteado en el diseño de Java: ser un lenguaje altamente portable al mismo tiempo que razonablemente eficiente.

#### Máquinas virtuales

Para entender completamente el funcionamiento de Java y su singular proceso de semicompilación, es necesario tener claro en concepto de máquina virtual, que introducimos a continuación.

Una máquina virtual es un programa informático que emula a un ordenador y puede ejecutar programas como si fuese un ordenador real. La máquina virtual puede emular un ordenador real o ficticio (esto último puede tener sentido con propósitos didácticos)

Una característica esencial de las máquinas virtuales es que los procesos que ejecutan están limitados por los recursos proporcionados por la máquina virtual. Es decir, si la máquina virtual "tiene" 1 GB de RAM, por ejemplo, los programas que ejecutemos en ella sólo pueden usar 1 GB, independientemente de que la máquina real tenga disponible más memoria física.

Uno de los usos domésticos más extendidos de las máquinas virtuales es ejecutar sistemas operativos para "probarlos". De esta forma podemos ejecutar un sistema operativo que queramos probar (GNU/Linux, por ejemplo) desde nuestro sistema operativo habitual (MacOS, por ejemplo) sin necesidad de instalarlo directamente en nuestra computadora y sin miedo a que se desconfigure el sistema operativo primario.

#### Tipos de máquina virtual

Las máquinas virtuales se pueden clasificar en dos grandes categorías según su funcionalidad y su grado de equivalencia a una verdadera máquina.

* Máquinas virtuales de sistema (en inglés System Virtual Machine)
* Máquinas virtuales de proceso (en inglés Process Virtual Machine)
* Contenedores

##### A) Máquinas virtuales de sistema

Las máquinas virtuales de sistema, también llamadas máquinas virtuales de hardware, permiten a la máquina física "dividirse" entre varias máquinas virtuales, cada una ejecutando su propio sistema operativo.

Estas máquinas virtuales permiten a varios sistemas operativos distintos pueden coexistir sobre el mismo hardware, completamente aisladas unas de otras, si bien compartirán los recursos de la máquina física. Esto permite reducir el coste total de las instalaciones necesarias para mantener los mismos servicios, dado que hay un ahorro considerable en hardware, energía, mantenimiento, espacio, etc.

La mayoría de los programas de virtualización conocidos pertenecen a esta categoría de máquina virtual. Entre los más famosos están:

* VMWare. Ha sido el software de virtualización por excelencia durante muchos años. Es software privativo, aunque tiene una versión gratuita. Funciona en Windows, Linux y Mac.
* VirtualBox de Oracle (antes Sun). Funciona también en Windows, Linux y Mac. Tiene una versión Open Source (VirtualBox OSE).
* VirtualPC. Está desarrollado por Microsoft, por lo que es una excelente opción para virtualizar sistemas Windows. No funciona bajo Linux, aunque sí bajo Mac.

Lo has adivinado: la máquina virtual de Java (JVM) no pertenece a este grupo, sino al siguiente.

##### B) Máquinas virtuales de proceso

Una máquina virtual de proceso, a veces llamada "máquina virtual de aplicación", se ejecuta como un proceso normal dentro de un sistema operativo y soporta un solo proceso. La máquina se inicia automáticamente cuando se lanza el proceso que se desea ejecutar y se detiene para cuando éste finaliza. Su objetivo es el de proporcionar un entorno de ejecución independiente de la plataforma de hardware y del sistema operativo, que oculte los detalles de la plataforma subyacente y permita que un programa se ejecute siempre de la misma forma sobre cualquier plataforma.

La máquina virtual Java es de este tipo. Por lo tanto, cada vez que lanzamos un programa compilado en el bytecode de Java, la JVM emula el hardware necesario para realizar la ejecución (interpretación) del código y ejecutar así la aplicación independientemente del hardware real. Otra máquina virtual con la misma filosofía y muy extendida es la del entorno .Net de Microsoft.

##### C) Contenedores

Los contenedores a veces ni siquiera se consideran máquinas virtuales. Lo que hacen es aislar las aplicaciones y sus dependencias mediante mecanismos del propio sistema operativo, por lo que pueden usar el núcleo de ese sistema operativo. Así consiguen entornos de ejecución “virtualizados” que se pueden trasladar fácilmente de un sistema a otro sin necesidad de ningún cambio y, al mismo tiempo, unas velocidades de ejecución comparables a las de cualquier aplicación que corriera nativamente en ese sistema.
