---
layout: page
title: 1.3. Herramientas para desarrollar con Java
permalink: /introduccion-programacion/herramientas-desarrollar-java/
nav_order: 3
has_children: true
parent: 1. Introducción a la programación
grandparent: Programación
---

## 1.3. Herramientas para desarrollar con Java
{: .no_toc }

- TOC
{:toc}

### 1.3.1. El JDK

El JDK (Java Development Kit) es un paquete de software que contiene todo lo necesario para desarrollar aplicaciones escritas en Java, excepto un editor de texto, del que hablaremos más adelante.

En concreto, el JDK incluye:

* La biblioteca de clases estándar de Java.
* La JVM o máquina virtual Java (java)
* El compilador de java (javac)
* Un desensamblador de clases (javap)
* Un depurador de consola (jdb)
* El generador automático de documentación (javadoc)
* Un visor de applets (appletviewer)

No te preocupes si no sabes aún qué son algunas de estas cosas. Lo irás aprendiendo a lo largo del curso. ¡No se conquistó Roma en un solo día!

Todos los elementos de la lista, excepto el primero, constituyen lo que se llama JRE (Java Runtime Environment. Son los componentes necesarios para compilar y ejecutar aplicaciones java. Pero, para desarrollar programas nuevos, necesitamos además la biblioteca de clases. El conjunto de JRE más biblioteca de clases es lo que se denomina JDK.

Una vez instalado el JDK, y dependiendo de la versión de Java, podría ser necesario que revisases el valor de dos variables de entorno para que el compilador funcione correctamente:

* ***Variable PATH: en sistemas Windows, esta variable debe apuntar al directorio bin del JDK. Si no la cambias, estarás obligado compilar siempre desde el directorio bin, lo cual es bastante engorroso. En sistemas Linux y Mac no suele ser necesario. ¿Cómo puedes saber si necesitas cambiar la variable PATH en tu sistema? Muy sencillo: un poco más adelante compilaremos nuestro primer programa. Si el compilador no te funciona (el sistema te dice algo como que “javac no existe”, “javac no encontrado”, etc), significa que debes alterar tu variable PATH. Necesitarás consultar la documentación de tu sistema operativo para aprender a hacer esto, o buscar en internet, porque en cada sistema será diferente. En la web de Oracle tienes información sobre como hacerlo:*

*https://www.java.com/es/download/help/path.xml*

* ***Variable CLASSPATH: debe apuntar al directorio raíz en donde estén las clases del JDK (solo para versiones antiguas del JDK; las versiones recientes no necesitan esta variable)*

La última versión del JDK puede descargarse gratuitamente del sitio web de Oracle. ¡Cuidado! ¡Sólo del sitio web del desarrollador original! No confies en el JDK que puedan ofrecerte en otros lugares salvo que sean de absoluta confianza.

En el caso de los sistemas GNU/Linux, la mayoría de las distribuciones proporcionan una imagen del JDK en sus repositorios oficiales. Sin embargo, y dependiendo de tu distribución, puede que esta no sea la última versión del JDK liberada por Oracle, o puede que sea el Open-JDK, una versión de código abierto del JDK que no es exactamente igual a la versión de Oracle, por lo que, si quieres disponer de la última versión oficial, deberás descargarla de la web del fabricante.

### 1.3.2. Editores de texto

Decíamos más arriba que el JDK incluye todo lo necesario para desarrollar aplicaciones en Java, excepto un editor de texto.

El editor de texto nos servirá para teclear el código de nuestro programa para posteriormente compilarlo y ejecutarlo. Puedes escoger el editor de texto que prefieras, solo teniendo en cuenta dos cosas:

* Que guarde los archivos en texto plano, no formateado. En este sentido, no son apropiados los editores de texto como Microsoft Word o LibreOffice Writer, aunque pueden usarse si no tienes otra cosa a mano.
* Que permita seleccionar la codificación de caracteres. En general, preferiremos usar la codificación UTF-8, pero puede haber casos en los que necesitemos otra. Esto será útil, sobre todo, cuando desarrolles aplicaciones que accedan a bases de datos o que generen páginas web. Casi todos los editores modernos lo permiten.

Además, es muy interesante que el editor reconozca el lenguaje en el que estamos programando y nos coloree las palabras clave, identificadores, etc. Eso facilita enormemente la lectura y comprensión del código que estamos desarrollando. Así que, no, no es buena idea usar el bloc de notas de Windows.

Editores que cumplan estas características hay miles, y muchos son gratuitos. Por ejemplo:

* En entornos Windows: Notepad++, UltraEdit, Syncplify...
* En entornos Linux: Mousepad, gedit, kwrite, emacs...
* En entornos Mac: Editra, TextWrangler, BBEdit...

### 1.3.3. Entornos integrados de desarrollo

Finalmente, está la posibilidad de usar el Entorno Integrado de Desarrollo (IDE, por sus siglas en inglés). Esta es la elección de la inmensa mayoría de los programadores profesionales, y con seguridad también será la tuya dentro de unos meses.

Un IDE es una herramienta que proporciona, dentro del mismo interfaz, acceso a todas las funciones anteriores: edicion del código fuente, compilación, depuración, ejecución… En realidad, lo que hacen los IDEs, hasta los más simples, es invocar de forma transparente a las herramientas del JDK, de modo que el programador se ahorra ese trabajo.  Así resulta mucho más cómodo y rápido programar con la ayuda de un IDE que compilando e invocando los comandos del JDK desde la consola.

Sin embargo, consideramos (y, con nosotros, mucha gente) que, para un aprendiz, es mucho más ilustrativo trabajar con las herramientas básicas que hemos descrito aquí para adquirir una visión global del funcionamiento del JDK. Más adelante, cuando esto esté claro, habrá tiempo de saborear las bondades de un buen IDE.

Algunos IDEs son monstruos devorarrecursos que disponen de herramientas adicionales potentísimas, como autocompleción de sentencias, generador automático de código, analizador del rendimiento, refactorizador, soporte multilenguaje... Otros son más simples y ligeros, y disponen de un editor sencillo y unos pocos menús para guardar, editar y compilar.

La elección del IDE es algo muy personal. Llegarás a una conclusión después de tener alguna experiencia con varios de ellos. Por ahora, te vamos mencionando algunos de los más populares para el desarrollo de aplicaciones Java, para que sus nombres de vayan sonando:

* Entre los IDEs pesados: Eclipse y NetBeans.
* Entre los IDEs ligeros: IntelliJ IDEA, Visual Studio Code y Geany.

![Entornos integrados de desarrollo](../../assets/images/01_ide_netbeans.jpg)

*Fig. 6: Netbeans, un IDE profesional multiplataforma y multilenguaje muy completo y potente.*

![Entornos integrados de desarrollo](../../assets/images/01_ide_vscode.png)

*Fig. 7: Visual Studio Code es un ejemplo de IDE ligero multiplataforma y multilenguaje.*
