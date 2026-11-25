---
layout: page
title: 1.4. Primeros pasos con Java
permalink: /introduccion-programacion/primeros-pasos-java/
nav_order: 4
has_children: true
parent: 1. Introducción a la programación
grandparent: Programación
---

## 1.4. Primeros pasos con Java
{: .no_toc }

- TOC
{:toc}

### 1.4.1. Pero, ¿qué demonios es Java?

Java es un lenguaje de programación de ordenadores. Si no tienes claro qué es un lenguaje de programación, repasa las secciones anteriores. Por supuesto, tiene unas serie de características que lo hacen diferente del resto de lenguajes. Sigue leyendo para descubrirlas.

#### Un poco de historia

Java fue creado en 1991 por James Grosling, de Sun Microsystems, aunque la primera versión no vio la luz hasta 1996. Tuvo como referentes a C y C++, y por eso su sintaxis se parece mucho a la de estos lenguajes, aunque ahí acaban sus similitudes. Existen varias teorías levemente absurdas sobre el origen de su nombre, todas sin comprobar. El propio Grosling ha sugerido que fue elegido aleatoriamente entre una lista de palabras.

Las primeras versiones se denominaron JDK 1.0, JDK 1.1, etc. Luego, pasaron a llamarse Java 2 o J2, diferenciando las versiones estándar (SE = Standard Edition), empresarial (EE = Enterprise Edition) y doméstica (ME = Micro Edition). Así, es posible que encuentres versiones llamadas J2SE 1.4. Significa que es la versión JDK 1.4, edición estándar. Como te habrás imaginado, las diferencias entre la SE, EE y ME estriban en la cantidad de componentes que incorpora el JDK y su coste (gratuito para las SE y ME).

La versión JDK 1.5 se denominó J2SE 5. A partir de aquí, dejó de usarse la denominación “J2” y se habla de Java SE 6, Java SE 7, etc.

En 2010, el gigante de la informática Oracle se fusionó con Sun Microsystems. Desde entonces, la tecnología Java es propiedad de Oracle, aunque la mayor parte de su código tiene licencia GNU/GPL, es decir, es software libre cuyo código fuente está a disposición de todo el mundo. De hecho, existen versiones alternativas del JDK que no están desarrolladas por Oracle, como la GNU Classpath, que es completamente libre.

Java tiene muchos detractores. Si buscas en Google “I hate Java” obtendrás cientos de miles de resultados. Si buscas en Google “Why Java should die” encontrarás aún más. Se ha anunciado la decadencia y muerte de Java muchas veces, pero la verdad es que, en el momento de escribir esto (finales de la década de 2010), sigue siendo el lenguaje de programación más utilizado en todo el mundo veintitantos años después de su nacimiento.

En realidad, no tiene nada de particular que tanta gente odie Java y desee su desaparición hasta el punto de confundir sus deseos con la realidad. Eso ocurre con todos los lenguajes. Escoge el que quieras, llamémosle X, y busca en internet “I hate X” o “Why X should die”. Son sorprendentes los odios (y las pasiones) que cualquier tecnología es capaz de despertar.

No, Java no ha muerto, ni es previsible que vaya a hacerlo en un futuro próximo. De hecho, goza de excelente salud. Las aplicaciones para Android (en su mayoría escritas en Java) y para dispositivos embebidos (como los microprocesadores que hay dentro de las smart TV, de los discos duros multimedia o del reproductor multimedia del coche) le han proporcionado una segunda juventud. Y su uso como lenguaje del lado del servidor en aplicaciones web, y también para aplicaciones convencionales de escritorio, sigue siendo muy notable. Así que no, Java no ha muerto ni va a morir en los próximos años, y no importa la opinión que tengamos de él: la realidad es testaruda y nuestros gustos personales le importan más bien poco.

La última versión de Java en el momento de revisar este texto es la Java SE 25. Si cuando lo leas hay otra versión posterior en el mercado, no te apures: es improbable que encuentres grandes diferencias al nivel introductorio y medio al que nos vamos a mover en este curso.

#### Características principales de Java

Las características más distintivas de Java son:

* Es un lenguaje de programación de propósito general, concurrente, orientado a objetos y basado en clases.
* Fue diseñado para tener tan pocas dependencias de implementación como fuera posible, es decir, para ser muy portable de un sistema a otro (esta característica es conocida en inglés como WORA, o "write once, run anywhere"). Esto se consigue gracias a la compilación en bytecode y a la ejecución en máquina virtual de la que hablábamos más arriba.
* Tiene recolección de basura automática. Esto significa que la memoria ocupada por los objetos no tiene que ser liberada por el programador cuando éstos dejan de usarse, sino que la propia máquina virtual se encarga de ello. La gestión de la memoria es una de las mayores pesadillas de los programadores en C/C++.
* Es, en la actualidad, uno de los lenguajes de programación más populares del mundo, particularmente para aplicaciones de cliente-servidor de web, dispositivos móviles y sistemas empotrados. Sin embargo, su uso en applets (miniaplicaciones web ejecutables en el navegador del cliente), muy popular en los años 90, se ha reducido mucho debido a sus problemas de compatibilidad y seguridad y a la pujanza de JavaScript. Por cierto, no deben confundirse los lenguajes Java y JavaScript. Solo se parecen en el nombre.

### 1.4.2. Estructura básica de un programa en Java

Echa un vistazo al siguiente código fuente. No te agobies si no lo entiendes todo. Supón que estás leyendo algo escrito en el idioma de algún país al que vas a viajar próximamente y en el que vas a vivir durante un tiempo. Te han dicho que el idioma de ese país se parece un poco al inglés, y por eso tienes ciertas esperanzas de entenderlo, al menos un poco.

Venga, inténtalo:

```java
public class Holamundo {
   /* Programa holamundo */
   public static void main(String[] args) {
      // Este programa solo muestra un saludo por la pantalla
      System.out.println(“Hola, mundo!”);
   }
}
```

En este sencillo programa podemos apreciar varias características importantes de Java:

* Todo el código Java se debe incrustar dentro de unas estructuras llamadas clases. Todas las clases deben tener un nombre (“holamundo”)
* Dentro del código se pueden intercalar comentarios escritos en lenguaje natural, rodeados con los caracteres /\* y \*/, o precedidos de una doble barra: //
* Dentro de las clases puede haber muchas cosas. En concreto, al menos una clase debe disponer de un bloque de código (técnicamente hablando, un método) con el nombre main(): por ahí comenzará la ejecución del programa. Este método es público (se puede ejecutar desde cualquier lugar), es estático (se puede invocar sin instanciar la clase) y no devuelve ningún valor (void) a quien lo ejecutó.

¿Que no lo entiendes todo? No pasa nada. Por ahora, bastará con que entiendas una pequeña parte. Vuelve sobre estas líneas dentro de dos temas y te sorprenderá lo mucho que has aprendido.

### 1.4.3. Ejecutando mi primer programa en Java

Para ejecutar el programa “Holamundo” en tu ordenador, debes tener instalado el JDK y configurada la variables de entorno PATH (y CLASSPATH, en versiones antiguas). Si no tienes ni la más remota idea de qué estamos hablando, este es un buen momento para repasar el apartado 3.1 de este mismo tema.

Teclea el programa “holamundo” con un editor de texto y guárdalo en un directorio de trabajo con el nombre Holamundo.java. Es importante que el nombre del archivo coincida con el de la clase que hay dentro de él, incluyendo las mayúsculas, si las hubiera. Ten en cuenta que, en los sistemas Windows, se ignoran las mayúsculas y las minúsculas en los nombres de los archivos, por lo que da igual si nombras al archivo HOLAMUNDO.JAVA, HolaMundo.jaVA, holamundo.JAVA o cualquier otra combinación. Pero tendrás una fea sorpresa si tratas de hacer lo mismo en sistemas Linux o Mac. Así que aconstúmbrate a nombrar los archivos exactamente igual que el nombre de la clase y sin usar caracteres especiales, tales como tildes o espacios: Holamundo.java es el nombre perfecto para el archivo.

Abre ahora una consola de texto (intérprete de comandos, o símbolo del sistema, que de todas esas maneras se llama) y muévete hasta tu directorio de trabajo, es decir, hasta la carpeta donde tengas guardado el archivo Holamundo.hava.

¿Que cómo abres la consola y te sitúas en el directorio de trabajo? Menuda pregunta. Eso depende de tu sistema operativo, claro. En muchas versiones de Windows basta con ir al menú de inicio, buscar la opción “Ejecutar” y teclear “cmd”. También suele estar en “Todos los programas” → “Accesorios” → “Símbolo del sistema”. Si tu sistema es Linux o Mac, estamos seguros de que ya sabrás abrir una consola de texto.

Para moverte por los directorios desde la consola necesitas el comando “cd” (change directory). Por ejemplo, si mi archivo Holamundo.java está almacenado en el directorio C:\\Mis Programas\\Capitulo 1\\Holamundo.java”, puedo teclear esto en la consola:

```bash
$ cd “C:\Mis Programas\Capitulo 1”
```

Una vez ubicados en el directorio de trabajo, tenemos que compilar el programa Holamundo. Se hace así:

```bash
$ javac Holamundo.java
```

(Nota para los neófitos: el carácter “$” NO se teclea, solo representa el símbolo del intérprete de comandos. Cuando lo veas escrito delante de un comando en este curso, significa que ese comando está destinado a escribirse en la consola)

Si has escrito bien el código de Holamundo, no se mostrará ningún error y se generará un archivo llamado Holamundo.class. Este archivo es el Holamundo compilado a bytecode. Pero si te aparece algún error, tendrás que volver a editar tu código fuente y corregirlo antes de continuar. Fíjate bien en el mensaje de error: suele dar bastantes pistas.

Cuando consigas tu Holamundo.class, es el momento de ejecutarlo:

```bash
$ java Holamundo
```

En la pantalla deberías ver el saludo “Hola, mundo!”. Ese es tu primer programa ejecutándose y saludándote. ¡Enhorabuena! Tal vez no te parezca gran cosa, pero ten en cuenta algo: todos los que sabemos algo de programación hemos empezado exactamente por ahí.

### 1.4.4. El compilador javac, a fondo

En esta sección vamos a ver con más detalle cómo funciona el compilador de consola del JDK. Esto puede ser interesante para los usuarios más avanzados que quieren saber más sobre el compilador. Si no es tu caso, puedes saltar al apartado 5 de este mismo tema y volver aquí más adelante.

El compilador de java suele denominarse javac (Java Compiler). Es un fichero ejecutable que se invoca desde los IDE para java cada vez que seleccionamos la opción adecuada, pero también puede ejecutarse desde la línea de comandos.

Para poder usar javac desde la línea de comandos debemos situarnos en el directorio donde está el archivo ejecutable. En un sistema Windows, tendrá la forma c:\\Archivos de programa\\Java\\jdkX.Y.Z\\bin, o algo similar. También existe la posibilidad de modificar la variable de sistema PATH para que apunte al directorio de javac, y así poder invocarlo desde cualquier lugar, como ya hemos dicho un par de veces. En los sistema Linux y Mac, podrá invocarse javac desde cualquier directorio, ya que se instala junto con el resto de programas en /bin o en /usr/bin

Como todos los programas de línea de comandos, javac tiene una sintaxis determinada que permite modificar la forma en la que el programa se ejecuta. Esta sintaxis es:

```bash
javac [ opciones ] [ ficheros_fuente]
```

En “ficheros\_fuente” colocaremos los nombres de los archivos fuente que queremos compilar. Las opciones sirven para ajustar el funcionamiento del compilador. Por ejemplo:

```bash
$ javac -g miPrograma.java
```

Las opciones principales de javac son:

*-cp directorios*: especifica un conjunto de directorios (separados por : en sistemas Linux y por ; en sistemas Windows) donde buscar las clases adicionales necesarias para la compilación. Sustituye a la variable de entorno CLASSPATH.

*-d directorio*: especifica el directorio de destino de los archivos compilados. El directorio debe existir. Si no se indica ningún directorio, los archivos compilados se guardarán en el mismo directorio donde estén los fuentes.

*-g*: añade al archivo compilado información de depuración, para poder depurarlo posteriormente. Debe usarse siempre, excepto en la versión definitiva del programa, donde puede omitirse.

*-nowarn*: deshabilita los avisos (“warnings”)

*-verbose*: hace que la ejecución del compilador muestre información adicional en la consola al mismo tiempo que compila el código, como las clases que se van usando. Puede ayudar en la depuración.

*-Jopciones*: pasa “opciones” a la máquina virtual que posteriormente ejecutará el código compilado.

Ejemplo:

```bash
$ javac -g -nowarn -d /home/usuario/mis_clases miPrograma.java
```

### 1.4.5. El depurador jdb

El jdb es el depurador de Java. Al funcionar desde la línea de comandos resulta complejo de aprender a usar.  En realidad, casi nadie lo utiliza si no es a través de los menús de un IDE, de modo que esta sección solo es una referencia rápida para aquellos que estén muy interesados en este asunto. Si no es tu caso, puedes pasar sin problemas a la siguiente sección.

Recuerda que para usar el depurador las aplicaciones Java deben estar compiladas con la opción -g. Posteriormente, para depurarlas usaremos:

```bash
$ jdb [nombreclass]
```

Entramos entonces en un nuevo prompt, el del jdb, a través del cual podemos realizar la depuración de la clase. Para ello se usan los siguientes comandos:

* help: Proporciona una lista de los comandos que están disponibles en la sesión de jdb.
* print \<id> \[id(s)\]: imprime un objeto o campo
* dump \<id> \[id(s)\]: imprime toda la información del objeto
* locals: imprime las variables locales de la pila actual
* classes: lista las clases conocidas
* methods \<class id>: lista los métodos de una clase
* stop in \<class id>.\<method>: fija un punto de ruptura en un método
* stop at \<class id>:\<line>: establece un punto de ruptura en una línea
* clear \<class id>:\<line>: eliminar un punto de ruptura
* step: ejecutar la línea actual
* cont: continuar la ejecución desde el punto de ruptura
* catch \<class id>: parar por la excepción especificada
* ignore \<class id>: ignorar la excepción especificada
* list \[line number\]: imprimir código fuente
* use \[source file path\]: ver o cambiar la ruta del fichero fuente
* memory: informe del uso de la memoria
* load \<classname>: carga la clase Java a ser depurada
* run \<args>: comienza la ejecución de la clase cargada
* !!: repite el último comando
* exit (o quit): salir del depurador

### 1.4.6. La ejecución del código objeto

Nuevamente, este apartado está concebido como una referencia para usuarios que quieren usar el comando de ejecución de forma más avanzada. Si no es tu caso, puedes saltar a la siguiente sin perderte nada.

El comando java lanza una aplicación compilada con javac, es decir, lanza la JVM para interpretar el código objeto en bytecodes.

El comando tiene esta sintaxis:

```bash
java [ opciones ] fichero.class [ argumentos ]
```

Las opciones modifican el funcionamiento de la JVM. La clase se refiere a un archivo .class, y los argumentos son los que se pasarán al programa compilado.

También se puede ejecutar un .jar de este modo:

```bash
java [ opciones ] -jar fichero.jar [ argumentos ]
```

Algunas opciones interesantes del comando java son:

*-d32 y d64*: hacen que el programa se ejecute en una JVM de 32 o de 64 bits, respectivamente.

*-verbose*: para mostrar información adicional de la ejecución.

*-X*: lista de opciones no-estándar (variarán de una JVM a otra)
