---
layout: page
title: 9.1. Conceptos básicos de archivos
permalink: /ficheros/conceptos-basicos-archivos/
nav_order: 1
has_children: true
parent: 9. Ficheros
grandparent: Programación
---

## 9.1. Conceptos básicos de archivos
{: .no_toc }

- TOC
{:toc}

### 9.1.1. Archivos, registros, campos

Un **archivo** o fichero es un conjunto de información relacionada entre sí y estructurada en unidades más pequeñas, llamadas registros.

Cada **registro** debe contener datos pertenecientes a una misma cosa. Además, cada registro es una estructura de datos, es decir, está compuesto de otros datos más simples, que llamaremos campos.

Un **campo** es cada uno de los elementos que constituyen un registro. Cada campo se caracteriza por un identificador que lo distingue de los otros campos del registro, y por el tipo de dato que tiene asociado, que, a su vez, puede ser simple (número entero, carácter, lógico, etc) o compuesto (cadena de caracteres, fecha, vector, etc).

Observa el siguiente ejemplo de fichero. Contiene información relacionada entre sí: los datos personales de un conjunto de personas. Toda esa información está distribuida en registros, que son cada una de las filas de la tabla. Cada registro, por tanto, contiene los datos pertenecientes a una sola persona. Los registros se dividen en campos, que son cada una de las unidades de información que contiene cada registro.

Si el tipo de dato de un campo es complejo, el campo puede dividirse en **subcampos**. Por ejemplo, si un campo contiene una fecha, se puede dividir en tres subcampos que contengan, respectivamente, el día, el mes y el año.

Para diferenciar a un registro de otro es conveniente que alguno de los campos tenga un valor distinto en todos los registros del archivo. Este campo, que identifica unívocamente cada registro, se denomina campo clave o, simplemente, **clave**. En el ejemplo anterior, el campo clave puede ser NIF, ya que será diferente para cada una de las personas que forman el archivo.

![Archivos, registros, campos](../../assets/images/09_archivo_registros_campos.png)

### 9.1.2. Tipos de acceso a los archivos: secuenciales y directo

Los archivos se pueden acceder, por motivos históricos, de dos manera diferentes: secuencial o directa.

**A) ARCHIVOS DE ACCESO SECUENCIAL**

Los **archivos secuenciales** o **archivos de organización secuencial** son la forma más simple de organizar el contenido de los archivos.

En este tipo de archivo, el acceso a los **registros** debe hacerse **en orden**, empezando por el primero y continuando por el segundo, el tercero, etc. Para acceder al registro N es necesario pasar primero por el registro 1, luego por el 2, luego por el 3, y así hasta llegar al registro N.

Esto es una herencia del tiempo en el que el soporte de almacenamiento masivo más usual era la cinta magnética, que, por su propia naturaleza, es secuencial. Hoy día, aunque los discos duros y las memorias SSD permiten acceder a cualquier posición del fichero en cualquier momento, los archivos se siguen tratando muchas de veces de forma secuencial por su **simplicidad** y porque es suficiente en la mayoría de las ocasiones.

Pero si un programa necesita acceder a registros individuales y no consecutivos, los archivos secuenciales ofrecen un **rendimiento pobre** y son preferibles los archivos de acceso directo.

Los archivos secuenciales tienen un **indicador de posición** (o **cursor**) que señala qué registro fue el último que se accedió. Al abrir el archivo, el indicador se sitúa en el primer campo del primer registro. Cada acceso sobre el archivo **desplazará el indicador de posición** hacia el siguiente registro, hasta que ya no haya más registros que leer.

Cuando un archivo secuencial se abre para **escribir datos** en él, el indicador de posición se sitúa justo **después del último byte** del mismo, de manera que los datos sólo se pueden añadir al final.

La organización secuencial cuenta con varias **ventajas**:

* Es la más sencilla de manejar para el programador.
* Si hay que acceder a un conjunto de registros consecutivos, o a todo el archivo, es el método más rápido.
* No deja espacios entre registro y registro, por lo que se optimiza el uso del espacio en la memoria secundaria.

Pero también tiene algunos **inconvenientes** serios:

* Para consultar datos individuales, hay que recorrer todo el archivo desde el principio. Es decir, el acceso a registros individuales es, en general, lento.
* Las operaciones de inserción y eliminación de registros solo pueden hacerse al final del archivo. Hacerlas con registros intermedios representa reconstruir por completo el fichero y, por lo tanto, son operaciones muy costosas.

**B) ARCHIVOS CON ACCESO DIRECTO O ALEATORIO**

Los archivos de **acceso directo (o aleatorio)** son aquellos a los que **se puede acceder a los registros en cualquier orden**. Son más complejos de manipular y manejar, pero también **más flexibles**.

Las operaciones de modificación y borrado de registros son menos costosas que en los archivos secuenciales, puesto que no requieren la reconstrucción completa del archivo, pero plantean ciertos problemas que no tienen los ficheros secuenciales (la información sobreescrita tiene que ser exactamente de la misma longitud que la que había antes, por ejemplo).

Las **ventajas** de los archivos directos son:

* Permite acceder al archivo de dos maneras: directamente (a través de la clave de cada registro) y secuencialmente.
* Permite realizar operaciones de lectura y escritura simultáneamente.
* Son más rápidos al acceder a un registro cualquiera porque no necesitamos recorrer el fichero desde el principio.

Los **inconvenientes** principales son:

* Pueden ser más difíciles de manipular porque es fácil corromper la información al tratar de sobreesribirla.
* Requieren calcular posiciones exactas y, a veces, necesitan estructuras adicionales (índices, tablas hash, etc).
* Para lecturas secuenciales masivas pueden tener peor rendimiento que los secuenciales.
* Los borrados suelen ocasionar huecos “sin uso”, con el consiguiente desaprovechamiento de espacio.

### 9.1.3. Operaciones con archivos

En un archivo se puede realizar operaciones **sobre cada registro individual** o bien **sobre todo el archivo**, es decir, sobre todos los registros a la vez.

**A) OPERACIONES SOBRE REGISTROS INDIVIDUALES**

* **Inserción** (alta)  consiste en añadir un registro al fichero. El registro puede añadirse al final del **fichero** o entre dos registros que ya existieran previamente.
* Borrado (baja)  consiste en eliminar un registro existente.
* **Modificación**  consiste en cambiar el dato almacenado en uno o varios de los campos del registro
* **Consulta**  consiste en leer el dato almacenado en uno o varios de los campos del registro.

**B) OPERACIONES SOBRE EL ARCHIVO COMPLETO.** Además de manipular cada componente del archivo (registros y campos), también se pueden llevar a cabo operaciones con la totalidad del archivo, como:

* **Creación**: La creación del archivo consiste en crear una entrada en el soporte de memoria secundaria y asignarle un nombre para identificar en el futuro a los datos que contiene.
* **Apertura**: Antes de trabajar con un archivo es necesario abrirlo, creándose así un canal de comunicación entre el programa y el archivo a través del cuál se pueden leer y escribir datos. Los archivos sólo deben permanecer abiertos el tiempo estrictamente necesario.
* **Cierre**: Es importante cerrar el canal de comunicación con el archivo cuando no va a usarse en un futuro inmediato, porque todos los sistemas limitan el número máximo de archivos que pueden estar abiertos simultáneamente. También es importante porque evita un acceso accidental al archivo que pueda deteriorar la información almacenada en él.
* **Ordenación**: Permite establecer un orden entre los registros del archivo.
* **Copiado**: Crea un nuevo archivo con la misma estructura y contenido que el fichero original.
* **Concatenación**: Consiste en crear un archivo nuevo que contenga los registros de otros dos archivos previamente existentes, de manera que primero aparezcan todos los registros de un archivo y, a continuación, todos los del otro.
* **Mezcla**: Parecida a la concatenación, pero el archivo resultante contendrá todos los registros de los dos archivos originales mezclados y ordenados.
* **Compactación**: Esta operación sólo se realiza sobre archivos en los cuales el borrado de registros se ha realizado sin eliminar físicamente el registro, sino únicamente marcándolo como borrado para no procesarlo. Después de la compactación, todos los registros marcados como borrados quedan borrados físicamente, con lo que se libera espacio en el dispositivo de almacenamiento.
* **Borrado**: Es la operación contraria a la creación, ya que elimina la entrada en el dispositivo de almacenamiento, con lo que se pierde toda la información almacenada en e

### 9.1.4. Archivos de texto y binarios

Cuando trabajamos con archivos hay que tener siempre presente esta idea fundamental: **todos los archivos son, en el fondo, secuencias de bytes**. Para el sistema operativo y para el hardware de almacenamiento no existen “líneas”, “palabras” ni “números”: solo hay bytes guardados uno detrás de otro.

Sin embargo, los programadores necesitamos interpretar esos bytes de alguna manera. **Y según cómo decidamos interpretarlos aparecen dos grandes tipos de archivos**: archivos de **texto** y archivos **binarios**.

**A) ARCHIVOS DE TEXTO**

Un archivo de texto es un archivo **cuyos bytes representan caracteres** según una **codificación determinada** (por ejemplo UTF-8).

Esto significa que cada byte o conjunto de bytes corresponde a una letra, un número, un signo de puntuación o un carácter de control. Gracias a esto, el archivo **puede abrirse con un editor de texto** y su contenido resulta **legible para las personas**.

En programación, los archivos de texto suelen utilizarse como:

* archivos de configuración
* archivos de datos sencillos
* archivos CSV (importables/exportables desde hojas de cálculo)
* logs o registros de actividad
* intercambio de información entre programas

Los archivos de texto es que suelen estar **organizados en líneas**, separadas por caracteres especiales llamados **saltos de línea**. Esto facilita procesarlos **leyendo o escribiendo una línea cada vez**.

Sin embargo, los archivos de texto también tienen algunas **limitaciones**:

* Los datos numéricos deben guardarse como texto, lo que ocupa más espacio.
* Leer o escribir datos requiere convertir entre texto y tipos de datos (por ejemplo, convertir "25" en un número entero).
* El formato puede ser ambiguo si no está bien definido.

Aun así, su **simplicidad y legibilidad** hacen que sean **muy utilizados**.

**B) ARCHIVOS BINARIOS**

Un archivo binario es un archivo en el que **los bytes se interpretan directamente como datos, no como caracteres**. Esto puede incluir caracteres, por supuesto, pero también otras cosas, como números enteros en complemento a 2, por ejemplo, que ningún editor de texto mostrará correctamente.

En este caso, **la información no está pensada para ser leída por personas, sino por programas**. Si abrimos un archivo binario con un editor de texto, normalmente veremos una mezcla de símbolos extraños o caracteres incomprensibles.

Muchos tipos de archivos que usamos habitualmente son binarios: imágenes JPG, archivos de audio, archivos de vídeo, documentos PDF, Word o LibreOffice, programas ejecutables, etc.

En estos archivos, cada byte tiene un significado específico definido por el formato del archivo. Ese significado solo lo conoce el programa que lo creó o que lo va a leer.

La principal **ventaja** de los archivos binarios es la **eficiencia**: ocupan menos espacio, se leen y escriben más rápido y permiten guardar estructuras complejas de datos.

Sin embargo, presentan una **desventaja** clara: no son legibles directamente por humanos. Para interpretarlos es necesario conocer exactamente el formato en que fueron escritos.

**QUÉ TIPO DE ARCHIVO CONVIENE USAR**

No existe un tipo de archivo “mejor” en todos los casos. La elección depende del problema que se quiera resolver.

En general:

* Los **archivos de texto** son mejores cuando los datos deben ser legibles o editables por personas, o cuando se intercambia información entre sistemas diferentes.
* Los **archivos binarios** son preferibles cuando se busca máxima eficiencia, velocidad o compacidad, o cuando se almacenan estructuras de datos complejas.

En la práctica, muchas aplicaciones utilizan ambos tipos según la situación. Por ejemplo, una aplicación puede guardar sus datos internos en formato binario para mayor eficiencia, pero exportar informes en formato de texto para que puedan ser abiertos y revisados fácilmente.

### 9.1.5. Codificación de caracteres

Cuando trabajamos con archivos de texto solemos pensar que dentro del archivo hay letras, números y símbolos. Pero, como ya hemos visto, el ordenador no guarda letras ni palabras: solo guarda bytes.

Entonces surge una pregunta inevitable: si en un archivo solo hay bytes, ¿cómo sabe el ordenador que un determinado byte representa la letra A, otro representa ñ, o que un conjunto de bytes corresponde a €? La respuesta está en la **codificación de caracteres**.

Como vimos en el Tema 1, una codificación de caracteres es simplemente un sistema de correspondencia entre caracteres y números. Dicho de otra forma, es una tabla que indica **qué número se utiliza para representar cada carácter**.

Por ejemplo, una codificación puede establecer que el número 65 representa la letra A, el número 66 representa la letra B y el número 97 representa la letra a (minúscula). Esta codificación, de hecho, existe, y se llama ISO-8859-1 (o ASCII clásico).

Cuando un programa guarda texto en un archivo, en realidad lo que hace es convertir cada carácter en su número correspondiente según una codificación determinada, y escribir ese número en forma de bytes. Cuando el archivo se vuelve a leer, el proceso se realiza al revés: los bytes se interpretan utilizando esa misma codificación para reconstruir los caracteres originales.

**EL PROBLEMA DE LAS DISTINTAS CODIFICACIONES**

Durante muchos años **han existido muchas codificaciones diferentes**. Algunas fueron diseñadas para el inglés, otras para idiomas europeos, otras para lenguas asiáticas, el alfabeto ruso, etc. Esto generó un problema clásico en informática: un mismo conjunto de bytes puede interpretarse de forma distinta según la codificación utilizada.

Imaginemos que un archivo contiene el nombre “Peña”. Si el archivo se interpreta con la codificación correcta, veremos exactamente ese texto. Pero si se abre con otra codificación diferente, podría aparecer algo extraño como “PeÃ±a”. ¡Seguro que te ha ocurrido alguna vez! No es que el archivo esté corrupto, es que se está interpretando con la codificación equivocada.

**UNICODE: UN CÓDIGO PARA UNIRLOS A TODOS**

Para evitar estos problemas, surgió **Unicode**, un estándar que **representa los caracteres de prácticamente todos los idiomas** del mundo.

Unicode define un enorme catálogo de caracteres: letras, números, símbolos, alfabetos de distintas lenguas, caracteres matemáticos, emojis, etc.

Sin embargo, Unicode no especifica exactamente cómo se almacenan esos caracteres en bytes. Para eso existen distintos formatos de codificación. El más utilizado actualmente es **UTF-8**, que se ha convertido en la codificación predominante en la web, en muchos sistemas operativos y en la mayoría de proyectos modernos de programación.

Cuando un programa lee o escribe archivos de texto, siempre **debe saber qué codificación se está utilizando**. Spara evitar la aparición de caracteres incorrectos como en “PeÃ±a” en lugar de “Peña”. Cuando aprendamos a manejar ficheros en Java, también veremos cómo manejar la codificación de caracteres para no cometer estos errores.
