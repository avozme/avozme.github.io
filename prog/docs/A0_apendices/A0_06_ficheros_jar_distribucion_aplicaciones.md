---
layout: page
title: A6. Los ficheros JAR y la distribución de aplicaciones Java
permalink: /apendices/ficheros-jar-distribucion-aplicaciones/
nav_order: 6
has_children: true
parent: Apéndices
grandparent: Programación
---

## Apéndice 6. Los ficheros JAR y la distribución de aplicaciones Java
{: .no_toc }

- TOC
{:toc}

### Los ficheros JAR

Los programas que hemos hecho hasta ahora han sido pequeños tirando a minúsculos, pero, cuando una aplicación crece, el número de ficheros fuente que necesita empieza a dispararse inquietantemente. Entonces trasladar todo ese código fuente de una máquina a otra puede ser un problema.

Para solucionarlo se crearon los archivos JAR. Son, simple y llanamente, archivos comprimidos, como los ZIP o los RAR, que incorporan en sus tripas todos los ficheros .java, .class, la estructura de directorios y cuantas cosas haya en tu carpeta de trabajo.

Vamos a ver cómo se trabaja con los ficheros JAR desde una consola de texto. Por supuesto, los IDEs incorporan herramientas para obviar todos estos farragosos comandos, muchas veces ayudados por gestores de proyectos como Maven o Gradle, de los que hablaremos más adelante.

Sin embargo, te aconsejamos que, las primeras veces, construyas el JAR con tus propias manos por las razones que te hemos dado ya: aprenderás qué es lo que sucede en realidad sin que el IDE o el gestor de proyectos te lo oculte.

**Crear un JAR**

Para crear, por ejemplo, un fichero hola.jar que contenga el archivo holamundo.class, escribimos:

```bash
$ jar cfv hola.jar holamundo.class
```

Si queremos incluir todos los ficheros del directorio (y, si hay subdirectorios, se añadirán también):

```bash
$ jar cfv hola.jar *
```

**Agregar ficheros a un JAR**

Para agregar, digamos, un adiosmundo.class a un fichero hola.jar que ya existe, se usa el mismo comando que antes:

```bash
$ jar cfv hola.jar adiosmundo.class
```

**Ver el contenido de un JAR:**

Esto mostrará la lista de archivos contenidos en un JAR:

```bash
$ jar tfv hola.jar
```

**Extraer los ficheros de un JAR:**

Esto extraerá todos los ficheros:

```bash
$ jar xfv hola.jar
```

Y esto extraerá solo el fichero holamundo.class:

```bash
$ jar xfv hola.jar holamundo.class
```

**Ejecutar la aplicación contenida en un JAR**

Si tienes una aplicación completa en un JAR, puedes ejecutarla sin necesidad de extraerla, así:

```bash
$ java -cp hola.jar clasemain
```

### Distribución de aplicaciones Java

Las aplicaciones Java, una vez terminadas y compiladas, suelen distribuirse en forma de archivos JAR (aunque hay otras alternativas, como los archivos WAR o los EAR).

Sin embargo, un archivo JAR no es directamente ejecutable, sino que necesita la máquina virtual Java para interpretarlo. Por lo tanto, el proceso de distribución de una aplicación Java es ligeramente distinto del de otros lenguajes:

**1\. Transfiere el archivo JAR** al ordenador donde quieres ejecutarlo.

**2\. Asegúrate de que el ordenador de destino tiene instalado Java**. Basta con la **JRE** (el runtime de Java). No es necesario el JDK (el kit de desarrollo). Casi todos los sistemas operativos modernos llevan un JRE por defecto instalado y, si no, es fácil instalarlo desde los propios repositorios del sistema.

**3\. Ejecuta el JAR**. Hay dos formas de hace esto:

Define en tu JAR un archivo MANIFEST.MF donde especifiques cuál es la clase principal. En ese caso, basta con que ejecutes el comando:

```bash
$ java -jar tuArchivo.jar
```

Si no tienes MANIFEST.MF, debes especificar la clase principal:

```bash
$ java -cp miApp.jar com.ejemplo.Main
```

El archivo MANIFEST.MF es un simple archivo de texto con un aspecto como este:

```text
Manifest-Version: 1.0
Main-Class: com.ejemplo.Main
Class-Path: lib/dependencia1.jar lib/dependencia2.jar
```

(Los gestores de proyectos como Maven o Gradle pueden generar tu MANIFEST.MF por ti)

**4\. Cuidado con las dependencias**. Este es el punto donde más fallos ocurren. Si tu app depende de otras librerías, incluirlas en el classpath del sistema de destino o usar un “fat JAR” (un JAR que incluye todas las librerías adicionales que tu programa usa)

Herramientas como Maven o Gradle pueden generarte estos JARs completos o “fat JAR”.

**5\. Compatibilidad de versiones**. La versión de Java en destino sea igual o superior a la usada para compilar.

**6\. (Opcional) Ejecutar con doble clic**. En algunos sistemas pueden asociarse los archivos JAR al comando “java”, por lo que, si el JAR incluye MANIFEST.MF, puede ejecutarse con un simple doble clic.

También es posible empaquetar el JAR en un ejecutable (por ejemplo, en un .exe o un instalador .msi de Windows). Hay herramientas externas a Java para hacer esto, pero exceden los propósitos de esta introducción.
