---
layout: page
title: 5.1. Paquetes
permalink: /clases/paquetes/
nav_order: 1
has_children: true
parent: 5. Clases
grandparent: Programación
---

## 5.1. Paquetes
{: .no_toc }

- TOC
{:toc}

### 5.1.1. Los paquetes de Java

Los paquetes, como vimos en el capítulo 3, son **agrupaciones de clases.**

El JDK de Java proporciona todos los paquetes estándar para hacer gran diversidad de tareas (entrada/salida, manejo de ficheros o bases de datos, creación de interfaces gráficos, etc) y, además, podemos usar paquetes de terceras partes o desarrollar los nuestros propios.

Lo lógico es que las clases de un paquete tengan alguna clase de relación. Por ejemplo, en el paquete estándar java.io están todas las clases relativas a la entrada/salida de datos.

Recordemos ahora algunas cosas importantes que ya dijimos sobre los paquetes:

* Un paquete es un conjunto de clases relacionadas entre sí.
* Un paquete puede contener subpaquetes.
* La estructura de paquetes del JDK es jerárquica.
* Para usar una clase de un paquete, tenemos dos modos:
  * Utilizar la ruta entera, como java.io.File, cada vez que nos tengamos que referir a la clase File.
  * Importar el paquete con import java.io.File. A partir de entonces,  podemos referirnos a la clase File directamente, sin anteponer toda la ruta.

Cuando nos referimos a una clase de un paquete (salvo que se haya importado el paquete) hay que especificar el paquete (y subpaquete si es necesario) al que pertenece. Por ejemplo: java.io es un paquete, y java.io.File es una clase de ese paquete.

Los paquetes permiten reducir los conﬂictos con los nombres puesto que dos clases que se llaman igual, si pertenecen a paquetes distintos, no deberían de dar problemas.

Los paquetes permiten proteger ciertas clases no públicas al acceso desde fuera del mismo. Esto lo veremos en detalle más adelante, al hablar de visibilidad.

### 5.1.2. Cómo crear un paquete

Vamos a ver cómo se crea un paquete mediante un ejemplo muy simple. La idea es reunir en un paquete dos clases y llamarlas desde otro programa para comprobar que todo funciona.

**Paso 1. Crear un subdirectorio dentro del directorio de trabajo**

Lo llamaremos, por ejemplo, “geometría”. Dentro de este subdirectorio crearemos otros, destinados a los subpaquetes de nuestro paquete. Vamos a crear ahora uno llamado “triángulo”.

Por lo tanto, dentro de tu directorio de trabajo, tienes que crear un subdirectorio “geometría”, y, dentro de éste, otro llamado “triángulo”. *Es necesario respetar esta estructura de directorios para que los paquetes funcionen correctamente.*

**Paso 2. Escribir el código de las clases**

En el directorio geometría/triángulo, vamos a crear las clases Equilátero e Isósceles.

El código de Equilatero.java puede ser, por ejemplo, así:

```java
package geometria.triangulo;

import java.io.*;

public class Equilatero {
   public void saludo() {
      System.out.println("Hola, soy un triángulo equilátero");
   }
}
```

Podemos hacer algo parecido en el archivo Isosceles.java:

```java
package geometria.triangulo;

import java.io.*;

public class Isosceles {
   public void saludo() {
      System.out.println("Hola, soy un triángulo isósceles");
   }
}
```

Observa que la primera línea de ambos archivos señala que estas clases pertenecen al paquete geometria.triangulo.

Para hacer uso de las clases de este paquete desde una tercera clase que no pertenece a él, bastará con escribir algo como esto:

```java
import geometria.triangulo.*;

public class PruebaPaquete {
   public static void main(String[] args) {
      Equilatero e = new Equilatero();
      Isosceles i = new Isosceles();
      e.saludo();
      i.saludo();
   }
}
```

Fíjate en cómo se importa el paquete (el asterisco al final indica “importar TODAS las clases del paquete geometria.triangulo) y cómo, a partir de entonces, puede usarse cualquier clase del paquete, como son Equilatero e Isosceles.

El código de esta clase (PruebaPaquete) debe estar situado en el directorio de trabajo, no en los subdirectorios del paquete.

**Paso 3. Compilar y probar el paquete**

Una vez creado el código fuente necesario, lo compilaremos, como siempre, con javac o con nuestro IDE preferido. Obviamente, la forma de proceder será distinta en cada caso.

Como siempre, te recomendamos que hagas la compilación directamente con javac desde la línea de comandos las primeras veces: es la forma más lenta, pero también la que te proporciona mayor control sobre lo que ocurre y la que te permite comprender bien la forma en la que trabaja el compilador de java.

Para compilar las clases de un paquete desde la consola de texto, debes situarte en el directorio de trabajo (NO en el directorio del paquete, sino más arriba, en el directorio padre). Una vez allí, puedes compilar las clases con:

```bash
$ javac geometria/triangulo/Equilatero.java
$ javac geometria/triangulo/Isosceles.java
```

(no olvides cambiar la barra “/” por “\\” en sistemas Windows)

Si algo falla, asegúrate de tener bien definida la variable CLASSPATH, que debe apuntar al directorio donde se encuentra el paquete o, como alternativa, utiliza la opción -cp de la línea de comandos al ejecutar el programa con el comando java. Todo esto se explicó en el capítulo 2, de modo que es un buen momento para revisarlo si no sabes de qué estamos hablando.

Si vas a compilar el paquete con un IDE, la forma de hacerlo dependerá, lógicamente, del IDE que utilices. Por ejemplo, en Netbeans puedes iniciar un nuevo proyecto. Puede ser “Java Library” si quieres crear solo los paquetes (sin aplicación ejecutable), o una aplicación Java convencional. Luego, al añadir archivos fuente, eliges la opción “Java package”. Netbeans se encargará de crear los directorios correspondientes en el lugar correcto, y de indicar el “package” adecuado en el código fuente de cualquier clase que crees dentro del paquete. También se encargará de compilarlo y ejecutarlo todo como es debido.

Aunque estos detalles pueden cambiar, el procedimiento básico será el mismo con cualquier otro IDE.
