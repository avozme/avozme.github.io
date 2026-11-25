---
layout: page
title: 9.7. Ejercicios propuestos
permalink: /ficheros/ejercicios/
nav_order: 7
has_children: true
parent: 9. Ficheros
grandparent: Programación
---

## 9.7. Ejercicios propuestos

### BLOQUE I: ARCHIVOS DE TEXTO

#### 1. Conjugar verbos

Escribe un programa en Java que pida al usuario un verbo regular de la primera conjugación en español (de los que acaban en -ar y no son irregulares, como "cantar"). Después, escribirá en un fichero de texto el presente de indicativo de ese verbo.

Por ejemplo, si el verbo es "cantar", en el archivo de texto debe aparecer este contenido:

*Yo canto*

*Tú cantas*

*Él/Ella canta*

*Nosotros/Nosotras cantamos*

*Vosotros/Vosotras cantáis*

*Ellos/Ellas cantan*

#### 2. Descomponer texto

Escribe un programa que lea un texto por teclado, hasta que se pulse Intro, y después descomponga el texto en palabras, generando un archivo de texto que contenga cada palabra en una línea diferente. Cuando ejecutes el programa, comprueba su correcto funcinamiento abriendo el archivo de texto con un editor.

#### 3. Recomponer texto

Escribe un programa que lea el archivo generado en el ejercicio anterior y muestre su contenido en la pantalla, eliminando los saltos de línea para que el texto vuelva a aparecer en una sola línea.

#### 4. Contar letras

Escribe un programa que abra un archivo de texto (el nombre lo especificará el usuario por teclado) y cuente la frecuencia de aparición de letras en el mismo. La salida del programa será algo así:

```text
Núm. de caracteres del archivo: 82640
Letra    Núm. De veces que aparece        Frecuencia (%)
------------------------------------------------------------
  A                  6288            7.61 %
  B                  675                0.82 %
  C                  3412                  4.13 %
 ...                 ...                   ...
 no imprimibles      1145                  1.38 %
```

#### 5. Buscar palabra

Escribe un programa que abra un archivo de texto cuyo nombre indicará el usuario, y pida a éste que introduzca una palabra. Después, mostrará por pantalla sólo las líneas del archivo que contengan la palabra introducida.

#### 6. Encriptador

La criptografía es una parte fascinante de las ciencias de la información dedicada al cifrado y descifrado de información mediante técnicas matemáticas. La criptografía es tan antigua como la civilización humana.

De entre los numerosos y curiosísimos métodos criptográficos, uno de los más simples es el de sustitución directa. Consiste en cambiar cada letra del alfabeto por la siguiente (la “A” se cambia por la “B”, la “B” por la “C”, y así sucesivamente hasta la “Z”, que se cambia por la “A”). Así, el texto “HOLA MUNDO” se encripta como “IPMB NVÑEP”.

Una sencilla variación, más difícil de desencriptar, es el método que cambia cada letra por otra letra situada a una distancia N de la primera en el alfabeto. Por ejemplo, si N = 3, la letra “A” se sustituirá por la “D”, la “B” por la “E”, la “C” por la “F”, etc. El primer método del que hemos hablado es, pues, un caso particular de este, en el que N = 1. Este método de encriptación se suele denominar *método César*, porque el político romano Julio César lo utilizaba en las comunicaciones escritas con sus oficiales.

En el método césar, N es la *clave de encriptación*, y, conociéndola, podemos cifrar cualquier texto y posteriormente descifrarlo.

Este ejercicio consiste en, en realidad, en escribir dos programas:

* El primer programa será el encriptador. Debe pedir un nombre de un archivo *de texto sin cifrar* y una clave de encriptación (N), procediendo a su cifrado. El resultado se guardará en otro archivo de texto con extensión “cfr” (de “cifrado”)
* El segundo programa será el desencriptador. Pedirá un nombre de archivo *cifrado* y una clave para descifrarlo, procediendo a mostrarlo por pantalla. Si la clave es incorrecta, el resultado será un galimatías. Además, si el usuario lo desea, el texto descrifrado también podrá guardarse en otro archivo de texto.

*(Nota: este método de cifrado, aunque genera archivos en principio ilegibles, es muy primitivo y cualquier especialista puede desentrañarlo en poco tiempo aunque no conozca la clave N. Si estás interesado en conocer otros métodos clásicos – más complejos – de cifrado, puedes visitar* [*https://www.epsilones.com/paginas/historias/historias-015-criptografia-metodosclasicos.html*](https://www.epsilones.com/paginas/historias/historias-015-criptografia-metodosclasicos.html)*. Para una introducción a los métodos avanzados de criptografía, son muy ilustrativos los artículos de la wikipedia)*

#### 7. Censura

Se pretende escribir un programa que censure ciertas letras o palabras presentes en los archivos. El nombre del archivo se pedirá por teclado, y la lista de palabras o letras prohibidas estará en otro archivo de texto.

El programa leerá el archivo original, lo copiará a una variable (tipo String o StringBuilder) y sustituirá las letras o palabras prohibidas por asteriscos. Luego enviará el resultado al mismo archivo, eliminando el contenido original.

*No tengas en cuenta caracteres especiales (eñes, tildes, etc), solo los caracteres ASCII del inglés estándar.*

#### 8. Lista de perros

Imagina que en una protectora de animales están desarrollando una pequeña aplicación informática para llevar un registro de los animales que hay bajo su custodia.

Ese programa usa esta clase:

```java
class Perro {
   public String nombre;
   public String raza;
   public int edad
   public double peso;

   /* Aquí irían los constructores, getters y setters de los atributos */
}
```

Supongamos que la clase principal tiene este aspecto:

```java
class Protectora
   public static void main() {
       ArrayList<Perro> listaPerros = new ArrayList<>();

       listaPerros.add(new Perro("Toby", "Pastor alemán", 10, 35.0));
       listaPerros.add(new Perro("Sam", "Mestizo", 15, 22.3));
       listaPerros.add(new Perro("Debby", "Collie", 7, 40.0));
       listaPerros.add(new Perro("Nyx", "Mestizo", 1, 8.5));
       // etc. (se añadirían todos los perros de la protectora)
   }
}
```

Tu trabajo consiste en escribir los siguientes métodos:

1\. Un método que envíe toda la información del array *listaPerros* a un archivo de texto.

2\. Un método que recupere la información del archivo de texto y la cargue en el array.

3\. Un método que muestre el contenido del array (para comprobar si se ha recuperado bien del archivo).

#### 9. Protectora de animales

Vamos a construir la aplicación completa para la protectora de animales.

En la protectora no solo tienen perros, sino también gatos y otros animales sin especificar. Así que tendremos tres clases:

* **Animal**: es la clase genérica. Sus atributos son solo *nombre*, *edad* y *peso*.
* **Perro**: hereda de animal. Añade el atributo *raza*.
* **Gato**: hereda de animal. Añade el atributo *raza*.

El programa mostrará un sencillo menú de opciones (como el siguiente) que iremos haciendo funcionar poco a poco en los siguientes ejercicios:

```text
PROTECTORA DE ANIMALES

MENÚ DE OPCIONES

1. Añadir animal
2. Mostrar animales
3. Buscar un animal
4. Borrar un animal
5. Modificar un animal
6. Ordenar animales
7. Salir del programa

Elija una opción (1-7)
```

Después, y según la opción elegida por el usuario, debes llamar a una función por cada opción.

* ***Añadir animal: esta función permitirá al usuario introducir por teclado los datos de un nuevo animal, que serán añadidos al final de un archivo.*
* ***Mostrar animales: leerá el archivo de datos y mostrará su contenido en la pantalla.*
* ***Buscar un animal: pide al usuario un nombre de animal y lo busca en el archivo. Si lo encuentra, muestra sus datos por la pantalla.*
* ***Borrar un animal: pide al usuario el nombre de un animal y, si existe, lo borra del archivo.*
* ***Modificar un animal: pide al usuario un nombre de un animal y, si existe, muestra por la pantalla sus datos actuales y pide al usuario unos datos nuevos. Después, sustituye los datos del animal por los nuevos y lo guarda todo en el archivo.*
* ***Ordenar animales*** *(OPCIONAL): permite ordenar el archivo de datos por un criterio seleccionado por el usuario (nombre, edad, raza, etc)*

**IMPORTANTE**: Para resolver este problema vamos a usar una aproximación a una técnica llamada **mapeo de objetos** (*object mapping*). Te explico en qué consiste, aunque también lo contaremos en clase.

Cuando mapeamos información, NO se trabaja directamente con la información del fichero (de los animales, en este caso). Es decir, NO se trabaja con Strings, sino con objetos de las clases Animal, Perro o Gato.

Esto implica que debes **convertir los datos del fichero a objetos Java** antes de manipularlos, siguiendo estas **reglas**:

1. Cada línea del fichero representará un animal.
2. En cada línea se almacenarán todos los datos necesarios para reconstruir el objeto correspondiente.
   * El formato del fichero, por tanto, debe permitir identificar tanto el tipo de animal (Animal, Perro o Gato) como sus atributos (nombre, edad, peso y, si procede, raza).
   * Respetando eso, puedes usar el formato que te parezca mejor. Por ejemplo, puedes separar cada dato con un carácter especial, como punto y coma.
3. Al leer el fichero:
   * cada línea debe transformarse en un objeto Java
   * según el tipo indicado en la línea, se creará un objeto Animal, Perro o Gato
   * Todos los animales leídos del fichero deben almacenarse en una colección de objetos de tipo ArrayList\<Animal>.
4. Todas las operaciones del menú (buscar, borrar, modificar, ordenar) se realizarán sobre la colección de objetos, no directamente sobre el texto del fichero.
5. Tras cualquier operación que cambie los datos (añadir, borrar, modificar, ordenar), se debe volver a escribir el fichero completo, convirtiendo cada objeto de la colección de nuevo a su representación en texto.

**NOTA FINAL**: Cuando trabajamos con bases de datos, esta misma técnica de mapeo, aunque más depurada, conduce al ORM (Object Relational Mapping). Combinada con el patrón DAO (Data Access Object), que separa la lógica del problema del del acceso a los datos propiamente dicho, da lugar a estándares como JPA (Java Persistence API) y a sus diversas implementaciones, como Hibernate. Todo ello se ve con más detalle en el tema 10.

### BLOQUE II: ARCHIVOS BINARIOS SECUENCIALES

#### 10. miCopy

Escribe un programa que copie archivos de cualquier tipo. Para ello, tiene que preguntar primero el nombre del archivo de origen (que debe de existir) y luego el de destino. Después, leerá byte a byte el archivo de origen e irá escribiendo esos bytes en el archivo de destino.

Puedes añadir una barra de progreso o indicador de porcentaje al proceso de copia para hacerlo visualmente más atractivo.

#### 11. Liga de fútbol

Se pretende escribir un programa para manejar la información de la liga de fútbol española. La información que se pretende guardar es: nombre de los equipos, partidos jugados, partidos ganados, empatados y perdidos y puntos acumulados en la liga.

El programa pedirá todos esos datos por teclado y los enviará a un archivo binario llamado "liga.dat". Ten en cuenta que en la liga de primera división hay 20 equipos.

Después de teclear los datos, el programa los recuperará del fichero y los mostrará por pantalla con este formato:

```text
Equipo         Jugados     Ganados     Empatados     Perdidos     Puntos
Castañazo F.C.      15           10             3             2           33
Atlético Penoso       15            8             3             4           27
Recreativo Geriátrico 15            7             5             3           26
etc...
```

**IMPORTANTE**: Utiliza un enfoque tipo ORM como el que usamos con la Protectora de Animales (ejercicio 9) al trabajar con ficheros de texto. Esto es: construye una clase “EquipoDeFutbol” para intentar mapear los datos de tu fichero con objetos de un List\<EquipoDeFutbol>. Revisa el ejercicio de la Protectora de Animales para más información.

#### 12. Liga de fútbol v2

Vamos a completar el ejercicio de la liga de fútbol. Programa un sencillo menú de opciones que tenga este aspecto en pantalla:

```text
PROGRAMA DE LA LIGA DE FÚTBOL
MENÚ DE OPCIONES
1. Introducir datos
2. Mostrar datos
3. Ordenar datos
4. Buscar un equipo
5. Borrar un equipo
6. Modificar un equipo
7. Salir del programa
Elija una opción (1-8)
```

Después, y según la opción elegida por el usuario, debes llamar a una función por cada opción.

* *Introducir datos: esta función permitirá al usuario introducir por teclado nuevos datos, que serán añadidos al fichero de datos (liga.dat)*
* *Mostrar datos: leerá el archivo de datos (liga.dat) y mostrará su contenido en la pantalla.*
* *Buscar un equipo: pide al usuario un nombre de equipo y lo busca en el archivo. Si lo encuentra, muestra sus datos por la pantalla.*
* *Borrar un equipo: pide al usuario un nombre de equipo y, si existe, lo borra del archivo.*
* *Modificar un equipo: pide al usuario un nombre de equipo y, si existe, muestra por la pantalla sus datos actuales y pide al usuario unos datos nuevos. Después, sustituye los datos del equipo por los nuevos y lo guarda todo en el archivo.*

Algunas funciones del programa, como la de la opción 2, ya las tienes programadas en los ejercicios anteriores y debes reutilizarlas.

**IMPORTANTE**: Continúa usando el enfoque tipo ORM para mapear los datos del fichero con objetos EquipoDeFutbol.

#### 13. Liga de futbol deLuxe

Añade al programa anterior una opción para ordenar los registros del archivo por orden decreciente de puntuación total.

### BLOQUE III: ARCHIVOS BINARIOS DE ACCESO DIRECTO

#### 14. Búsquedas

Escribe un programa que sea capaz de realizar una búsqueda sobre el archivo "liga.dat" que ordenaste en el ejercicio 12.

Esa búsqueda puede ser al principio secuencial y, cuando te funcione, cámbiala por una búsqueda binaria aprovechado que el archivo está ordenado. Tal vez necesites repasar el concepto de búsqueda binaria y adaptarlo para archivos, usando las funciones de acceso directo.

#### 15. Agenda de contactos

Se pretende crear una agenda de contactos con información de nuestros amigos (nombre, domicilio, teléfono, email, cuenta de twitter y cosas así). El programa debe disponer ahora de un menú de opciones que le permita:

* *Añadir nuevos contactos. Asígnale un número de orden a cada contacto. El primero será el 1, el segundo el 2, etc. Añade ese número a los datos del contacto. Luego, graba los contactos en un archivo binario. El número del contacto debe coincidir con la posición que el registro ocupa en el archivo.*
* *Buscar un contacto. Habrá dos formas de hacer la búsqueda: escribiendo el número del contacto, en cuyo caso se puede hacer una búsqueda directa (rapidísima), o escribiendo su nombre, que obligará a hacer una búsqueda secuencial (muy lenta si el archivo llega a hacerse muy grande).*
* *Listar todos los contactos. Hay que recorrer el archivo desde el principio, mostrando en la pantalla toda la información guardada en él.*
* *Modificar un contacto. Se podrá hacer una búsqueda directa o secuencial de un registro; luego se mostrará su contenido en la pantalla y se pedirá al usuario que introduzca de nuevo los datos del registro. Por último, se escribirán los nuevos datos en el archivo en el lugar donde estaban los antiguos.*
* *Borrar un contacto. El borrado se hará mediante un campo especial que indique si un registro está borrado o no, como se indica en los apuntes.*

**IMPORTANTE**: Utiliza un enfoque tipo ORM como el que usamos con la Protectora de Animales (ejercicio 9) al trabajar con ficheros de texto. Esto es: construye una clase “Contacto” para intentar mapear los datos de tu fichero con objetos de un List\<Contacto>. Revisa el ejercicio de la Protectora de Animales para más información.

#### 16. Inserción en huecos

Modifica el método de inserción de datos el programa anterior para permitir que se inserten los nuevos registros en el lugar que ocupan los registros borrados (si los hay; si no, se hará una inserción al final del archivo, como siempre).

#### 17. Compactación

Añade una nueva opción al programa anterior para compactar el archivo, es decir, para eliminar los huecos dejados por los registros borrados. Así no se desperdiciará espacio en la memoria secundaria, pero el número de cada contacto ya no corresponderá con la posición que ocupa en el archivo, por lo que no podremos hacer una búsqueda directa. Para evitar esto, debes completar el método de compactación con otro método que reasigne los números de contacto.

#### 18. Ordenación

Escribe un método de ordenación del archivo de la agenda de contactos que ordene los registros por orden alfabético. Después, aplícale la función de reasignación de números de contacto del ejercicio anterior.
