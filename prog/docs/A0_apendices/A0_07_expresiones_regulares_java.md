---
layout: page
title: A7. Expresiones regulares en Java
permalink: /apendices/expresiones-regulares-java/
nav_order: 7
has_children: true
parent: Apéndices
grandparent: Programación
---

## Apéndice 7. Expresiones regulares en Java
{: .no_toc }

- TOC
{:toc}

### Autoría

Este documento es una copia del artículo:

* ***Expresiones Regulares en Java: Guía Completa para su Uso***. (2023, 15 junio). 4Geeks. [https://4geeks.com/es/lesson/expresiones-regulares-java](https://4geeks.com/es/lesson/expresiones-regulares-java)

Se han hecho algunas correcciones ortográficas y de formato.

### Introducción

Las expresiones regulares (regex) en Java son sumamente útiles cuando queremos extraer cierta información de un texto por medio de patrones específicos de búsqueda. Al ser aplicados, estos patrones coincidirán con uno o más caracteres y nos darán como resultado únicamente la información que buscábamos.

Una expresión regular puede ser un carácter único como por ejemplo la letra `"a"` o puede ser mucho más complicado, como en este regex; `"^([a-zA-Z0-9._%-]+)@([a-zA-Z0-9.-]+).([a-zA-Z]{2,6})$"` en el que se definen una serie de reglas para encontrar direcciones de email. Para poder aplicar una expresión regular en Java necesitamos esencialmente de 2 partes:

* **Patrón**: conjunto de reglas con las que la función de búsqueda se guiará para poder obtener el resultado esperado. Por ejemplo este patrón buscará únicamente letras de la `a` a la `z` en minúscula o mayúscula:

```text
myPattern = "[a-zA-Z]"
```

* **Cadena de texto**: Este será cualquier texto en el cual queremos realizar la búsqueda. Debe de ser de tipo `String`.

### Lista de metacaracteres para expresiones regulares en Java

Las expresiones regulares permiten el uso de ciertos caracteres especiales o "metacaracteres" que cuentan con un significado predefinido. Estos metacaracteres nos ayudan a simplificar la expresión regular.  
Por ejemplo; en vez de utilizar la expresión `[a-zA-Z0-9_]` para indicar la búsqueda de letras minúsculas y mayúsculas, dígitos del `0` al `9` y `_`, simplemente utilizamos la expresión `\\w` que contiene las mismas reglas.  
A continuación podemos encontrar un listado de los metacaracteres más utilizados en Java:

| **Caracter** | **Descripción** |
|---|---|
| `.` | Cualquier carácter. |
| `[ ]` | Indica un rango de valores o una serie de caracteres específicos con los que debe coincidir. Ej: `[abc]` |
| `^` | Inicio de la cadena de caracteres. |
| `-` | Indica un rango de caracteres. Ej: `[a-z]` letras de la `a` a la `z` |
| `?` | Indica que los caracteres anteriores a este pueden coincidir 1 sola vez o ninguna. |
| `+` | Indica que los caracteres anteriores a este pueden coincidir 1 o múltiples veces. |
| `*` | Indica que los caracteres anteriores a este pueden coincidir ninguna vez o múltiples veces. |
| `( )` | Indica un grupo de expresiones regulares. |
| `\` | Carácter de escape, sirve para utilizar un metacaracter como si fuese un carácter normal. |
| `$` | Indica el final de la cadena de caracteres. |
| ``` | \` |
| `??` | Es coincidente con cierta parte de los caracteres o rangos de valores opcionales. |
| `+?` | Es coincidente con cierta parte de los caracteres o rangos de valores opcionales. La parte coincidente puede repetirse una o varias veces. |
| `*?` | Es coincidente con cierta parte de los caracteres o rangos de valores opcionales. La parte coincidente puede repetirse 0 o múltiples veces. |

### Expresiones regulares en Java utilizando la biblioteca java.util.regex

Para poder aplicar expresiones regulares con la librería `java.util.regex`, primero, debemos utilizar el método `compile()` de la clase `Pattern` para registrar la expresión regular, luego con ayuda del método `matcher()` registramos el texto en el que realizaremos la búsqueda y finalmente utilizando la clase, `Matcher`, aplicaremos el método `find()` que realizará un scan en el texto previamente registrado, permitiendo encontrar múltiples coincidencias.

Debido a que el método `find()` va escaneando el texto de principio a fin en busca de coincidencias, debemos utilizar un ciclo `while` si queremos obtener cada una de estas coincidencias, de lo contrario únicamente obtendremos la primera coincidencia. La clase `Matcher` también nos permite obtener el texto que ha coincidido con la búsqueda, por medio del método `group()`, así como el índice de inicio y final de la ubicación de este texto encontrado por medio de los métodos `start()` y `end()`.

A continuación podemos ver un [**ejemplo de expresiones regulares**](https://4geeks.com/es/how-to/ejemplos-expresiones-regulares) en el cuál hacemos uso de todos estos métodos para obtener la información que buscamos a través de las expresiones regulares.

```java
import java.util.regex.Pattern;
import java.util.regex.Matcher;

public class Main {
  public static void main(String[] args) {
    Pattern myPattern = Pattern.compile("\\w+");
    Matcher myMatcher = myPattern.matcher("=((4_geeks %&Academy$·$%$·$·");
    while (myMatcher.find()) {
      System.out.println(
        "Encontrado: " + myMatcher.group()
        + " en: " + myMatcher.start()
        + "," + myMatcher.end()
      );
    }
  }
}
// Consola:
// Encontrado: 4_geeks en: 3,10
// Encontrado: Academy en: 13,20
```

Al aplicar la expresión regular `\\w` al texto, encontraremos nombres de usuario, o bien, palabras con minúsculas o mayúsculas que pueden contener números del 0 al 9 y guión bajo `_` descartando cualquier otro carácter especial y el símbolo `+` indicará que la palabra puede tener 1 o más caracteres.

El método `compile()` también acepta una serie de "banderas", que pueden ser útiles en caso de que quisieramos habilitar o ignorar algunos detalles del patrón que vamos a utilizar.

| **Banderas** | **Descripción** |
|---|---|
| `Pattern.CASE_INSENSITIVE` | Habilita la distinción entre mayúsculas y minúsculas. |
| `Pattern.COMMENTS` | Los espacios en blanco y comentarios empezando con # son ignorados |
| `Pattern.MULTILINE` | Una expresión puede coincidir en múltiples líneas |
| `Pattern.DOTALL` | La expresión "." coincidirá con cualquier carácter incluyendo caracteres de terminación de línea. |
| `Pattern.UNIX_LINES` | Únicamente la expresión '\\n' será reconocida como final de línea. |

### Expresiones regulares en Java utilizando el método matches()

El método `matches()` es inherente de la clase String, por lo que la variable a la que vamos a aplicarle este método debe de ser una instancia de esta clase.

Algo peculiar de este método es que la búsqueda del patrón únicamente será verdadera si la expresión regular coincide con el texto completo. Dicho en otras palabras, cuando escribimos la expresión regular, debemos de indicar explícitamente si el texto debería contener únicamente los caracteres que buscamos o si podría incluir texto antes o después de ellos. Por ejemplo:

```java
public class Main {
    public static void main(String[] args) {
        String myString = "   %usuario1usuario2$%&";
        String myPattern1 =  "\\s+";
        Boolean matchExists1 = myString.matches(myPattern1);
        String myPattern2 =  "\\s+.*";
        Boolean matchExists2 = myString.matches(myPattern2);

        System.out.println("Se han encontrado palabras: " + matchExists1);
        System.out.println("Se han encontrado palabras: " + matchExists2);
    }
}
// Consola:
// Se han encontrado palabras: false
// Se han encontrado palabras: true
```

* La expresión regular `\\s` nos sirve para encontrar espacios en blanco, al agregarle el símbolo `+` le indicamos que el espacio en blanco puede ser de cualquier longitud.
* La expresión regular `.*` indica que puede haber cualquier cosa después del espacio en blanco que buscamos.

Ahora bien, podemos notar que si utilizamos únicamente `\\s+` sin las expresión `.*` , no podremos encontrar el espacio en blanco, ya que el texto completo: `usuario_1$%&`, tiene caracteres que no están incluidos en las reglas de `\\s+` y por ende no es exactamente igual a lo que buscamos.

### Ejemplos de expresiones regulares en Java:

#### Encontrar nombres de usuario

```java
import java.util.regex.Pattern;
import java.util.regex.Matcher;

public class Main {
  public static void main(String[] args) {
    Pattern myPattern = Pattern.compile("\\w+");
    Matcher myMatcher = myPattern.matcher("=((4_geeks %&Academy$·$%$·$·");
    while (myMatcher.find()) {
        System.out.println("Encontrado: " + myMatcher.group());
    }
  }
}
// Consola:
// Encontrado: 4_geeks
// Encontrado: Academy
```

La expresión regular `\\w+` nos sirve para encontrar nombres de usuario, o bien, palabras con minúsculas o mayúsculas que pueden contener números del 0 al 9 y guión bajo `_`.

#### Encontrar números con punto decimal

```java
import java.util.regex.Pattern;
import java.util.regex.Matcher;

public class Main {
  public static void main(String[] args) {
    Pattern myPattern = Pattern.compile("(\\d*)[.,](\\d{2})");
    Matcher myMatcher = myPattern.matcher("=(-(444.333333_geeks %&");
    while (myMatcher.find()) {
        System.out.println("Encontrado: " + myMatcher.group());
    }
  }
}
// Consola: Encontrado: 444.33
```

En este ejemplo utilizamos la expresión regular `\\d` que sirve para identificar dígitos del `0` al `9`.

Para poder encontrar específicamente los números que tienen punto decimal, primero debemos indicar que buscamos un `.` o `,` entre los dígitos, utilizando la expresión `[.,]`.  
También podemos indicar de que tamaño serán los dígitos antes y después del punto decimal, en el caso del primer dígito agregamos `*` para indicar que puede ser de cualquier tamaño, mientras que en el segundo dígito agregamos `{2}` para indicar que únicamente queremos tomar los primeros 2 caracteres después del punto.  
Es muy importante tomar en cuenta que para unir 2 expresiones diferentes debemos de escribir cada expresión dentro de paréntesis `()`.

#### Encontrar direcciones de email

```java
import java.util.regex.Pattern;
import java.util.regex.Matcher;

public class Main {
  public static void main(String[] args) {
    Pattern myPattern = Pattern.compile("([a-zA-Z0-9._%-]+)@([a-zA-Z0-9.-]+).([a-zA-Z]{2,6})");
    Matcher myMatcher = myPattern.matcher("=ssss- ***çhola@4geeks.com#(+++) %&");
    while (myMatcher.find()) {
        System.out.println("Encontrado: " + myMatcher.group());
    }
  }
}
// Consola: Encontrado: hola@4geeks.com
```

La gran mayoría de direcciones de email se componen esencialmente de 3 textos unidos por el carácter `@` y por el `.` que contiene el nombre de dominio. Por lo cual nuestro patrón también tendrá 3 partes:

* La primera `([a-zA-Z0-9._%-]+)` indica que permitirá cualquier letra minúscula o mayúscula, cualquier dígito del `0` al `9` y luego vemos los caracteres: `._%-` que también son válidos en esta parte del email, finalmente cerramos el `]` y agregamos el carácter `+` para indicar que la longitud de esta parte puede ser mayor a 1.
* La segunda parte `([a-zA-Z0-9.-]+)` nuevamente permite cualquier letra minúscula o mayúscula, cualquier dígito del `0` al `9` pero ahora únicamente permitiremos los caracteres `.-` que puede contener el nombre de dominio antes del punto y finalmente también agregamos el carácter `+` para indicar que la longitud de esta parte puede ser mayor a 1.
* La tercera parte `([a-zA-Z]{2,6})` se refiere al texto que va despues del punto en el nombre de dominio, por lo que vamos a permitir únicamente letras minúsculas o mayúsculas y al cerrar el `]` agregamos la expresión `{2,6}` para indicar que este texto debe tener al menos 2 caracteres y no puede ser mayor de 6 caracteres.

Como hemos visto anteriormente cada una de estas expresiones individuales debe de ir dentro de paréntesis `()`.

### Casos de uso de las expresiones regulares en Java

Algunos de los casos de uso más comunes para las expresiones regulares en Java son:

* Validar una dirección de correo electrónico.
* Validar un número telefónico.
* Encontrar urls en un texto.
* Validar si un texto contiene caracteres especiales.
* Validar las características de una contraseña, por ejemplo, que contenga números, mayúsculas, minúsculas y caracteres especiales.

### Ejercicios propuestos del Tema 5

**Expresiones regulares**

### BLOQUE IV: Ejercicios de expresiones regulares

#### Ejercicio 5.25: Formato de hora

Crea la `regexp` (expresión regular) para comprobar si una cadena tiene el formato de hora HH:MM, donde:

* HH debe ser un valor entre 00 y 23
* MM entre 00 y 59.

#### Ejercicio 5.26: Formato de fecha

Valida que una cadena coincida con el formato de fecha DD/MM/AAAA.

#### Ejercicio 5.27: Formato de ISBN

El ISBN es un código que identifica de manera única cada obra escrita. El [artículo indicado](https://www.bibliopos.es/manual-de-usuario-del-isbn-guia-definitiva/) empieza explicando el formato:

![Ejercicio 5.27: Formato de ISBN](../../assets/images/A7_isbn_elementos.png)

* **Elemento de prefijo**: actualmente sólo puede ser 978 ó 979. Siempre tiene 3 dígitos de longitud.
* **Elemento de grupo de registro:** identifica el país en particular, la región geográfica o el área lingüística. De longitud variable: entre 1 y 5 dígitos.
* **Elemento del titular:** identifica el editor o la imprenta en particular. De longitud variable, hasta 7 dígitos.
* **Elemento de publicación:** identifica la edición y el formato específicos de un título concreto. De longitud variable, hasta 6 dígitos.
* **Dígito de control:** último dígito que valida matemáticamente el resto del número.

Crea un patrón adecuado para validar este formato.

#### Ejercicio 5.28: Nombre y apellidos

Valida si un nombre completo introducido por el usuario cumple que tiene **dos apellidos**.

> ℹ️ Como plus de dificultad, comprueba que la primera letra de cada palabra es mayúscula y el resto minúscula.

#### Ejercicio 5.29: Tarjeta de crédito

Comprueba si un número de tarjeta de crédito tiene un formato válido (16 dígitos en grupos de 4 separados por espacios).

#### Ejercicio 5.30: URL

Valida que un texto sea una URL válida. Para ello:

1. Puede empezar por **http** o **https**.
2. Después de **http://** o **https://** puede ir **www** o no. Es decir, el dominio puede ser https://www.dominio.com ó https://dominio.com
3. El sufijo del dominio puede tener 2 ó 3 caracteres: .com, .org, .es, .io, etc.
4. Puede acabar en /

#### Ejercicio 5.31: Números de teléfono

Se ha extraído el siguiente texto de la Wikipedia:

```java
Fijos
En España, los números telefónicos de la red fija nacional están formados por nueve dígitos y empiezan por 9 u 8, siguiendo el formato 9AX XY WZ AB o 8AX XY WZ AB (desde fuera de España : +34 9AX XY WZ AB o +34 8AX XY WZ AB), siendo el primer A una cifra distinta de 0 o de 9. Los números que comienzan por 90 y 80 no son números geográficos, sino números de tarifas especiales, que pueden ir desde números gratuitos (900 y 800), hasta números con coste adicional (80X). Los números que comienzan por 5 y algunos que empiezan por 8, son utilizados como números nómadas o virtuales (telefonía IP), siendo la libertad de localización plena para los que empiezan por 5 (sin vinculación geográfica) y vinculados a una provincia para los que empiezan por 8. Algunos municipios fronterizos pueden tener el prefijo de la provincia limítrofe.
Para marcar con número oculto desde un fijo, hay que marcar 067 antes (ejemplo: 067 XYZ AB CD EF)
Móviles
Los números de telefonía móvil están formados por nueve dígitos y comienzan por 6 y, desde octubre de 2011 para algunas operadoras, pueden comenzar por 7, siguiendo el formato 6XY WZ AB CD o 7XY WZ AB CD (desde fuera de España : +34 6XY WZ AB CD o +34 7XY WZ AB CD). Originalmente, cada operador tenía asignados unos prefijos concretos, por ejemplo el 618 era de Movistar y el 664 era de Vodafone. Sin embargo, como existe la posibilidad de cambiar de compañía manteniendo el número mediante la portabilidad, esto ya no se cumple siempre.
Para marcar con número oculto desde un móvil, hay que marcar #31# antes (ejemplo : #31# XYZ AB CD EF).
Tarificación adicional
Los números de tarificación adicional pueden comenzar por 90 o por 80, y existen varios tipos:
Gratuitos para el llamante: 900 XY WZ AB y 800 XY WZ AB (el coste lo abona el que recibe la llamada);
Coste bajo: 901 XY WZ AB (precio de llamada nacional repartido entre el abonado llamante y el llamado) y 902 XY WZ AB (precio llamada nacional para el llamante);
Coste alto: 905 XY WZ AB (para llamadas masivas o televoto), 907 XY WZ AB (líneas de sistemas de datos) y 803 XY WZ AB / 806 XY WZ AB / 807 XY WZ AB; todos estos con un coste elevado y remuneración para el llamado (el llamante paga un sobre precio para el servicio: 803 (adultos), 806 (tarot) y 807 (profesionales)).
Otros: 908 XY WZ AB / 909 XY WZ AB (acceso a Internet).
Anteriormente también existían los números de radiobúsqueda que empezaban por 940, pero este servicio ha finalizado y actualmente ese prefijo se encuentra sin asignar.
```

Crea un método para identifica los números de teléfono **fijo geográficos** (para llamadas normales) y los de **tarificación especial**.

Haz lo mismo para detectar los números de teléfono móvil.

Finalmente, crea expresiones regulares para las tarificaciones adicionales: las gratuitas para el llamante, las de coste bajo, coste alto y los de acceso a Internet (908 y 909).

Introduce esas expresiones regulares en constantes estáticas y úsalas en un main para ver que son correctas. Haz pruebas tanto válidas como incorrectas para comprobar que están bien construidas.

#### Ejercicio 5.32: Números de teléfono de Andalucía

Consultado la [**página de la Wikipedia**](https://es.wikipedia.org/wiki/N%C3%BAmeros_de_tel%C3%A9fono_de_Espa%C3%B1a) del ejercicio anterior, toma los prefijos de las provincias andaluzas de la [**tabla**](https://es.wikipedia.org/wiki/N%C3%BAmeros_de_tel%C3%A9fono_de_Espa%C3%B1a#Prefijos_provinciales) y crea la siguiente matriz:

En la primera fila introduce los nombres de las provincias andaluzas y en la segunda la expresión regular que valide los teléfonos fijos de dichas provincias.

Así, en la columna 0 tenemos la provincia de Almería (fila 0) y su patrón de teléfono fijo (fila 1).

Haz los siguientes métodos:

1. Uno que reciba un **número de teléfono** y devuelva un texto con la provincia a la que pertenece. Si no corresponde a ninguna provincia de las registradas, devolverá cadena vacía.
2. Otro que reciba dos parámetros: un **nombre de provincia** y un **número de teléfono**.  
   El método devolverá true si el número sigue el patrón de dicha provincia y false en caso contrario.
3. Otro que reciba un **número de teléfono** y devuelva true si el teléfono es de cualquier provincia andaluza.

#### Ejercicio 5.33: Enumerar datos de contacto de Andalucía

Teniendo en cuenta el ejercicio anterior, haz un método que muestre por pantalla la lista de teléfonos andaluces que extraiga de un texto. Para tus pruebas, puedes usar el texto que se ofrece en el **anexo i**.

> ℹ️ Recuerda que puedes englobar en triples comillas dobles un texto grande.

### Anexo i

Texto de pruebas para expresiones regulares. Puedes usar todo el texto o parte de él:

```text
CONTACTO GENERAL
AYUNTAMIENTO
Plaza de la Constitución s/n.
04003 Almería (España)
950 210 000 – Atención a Ciudadanos
677 525 777 – Atención usuarios portal web
ayto@aytoalmeria.es
PADRÓN DE HABITANTES
Plaza de la Constitución S/N, 04003
REGISTRO Y ATENCIÓN CIUDADANA
Plaza de la Constitución s/n, 04003 Almería
+34 950 21 00 00 (Ext. 4027)
registro@aytoalmeria.es
POLICÍA LOCAL
Av. del Mediterráneo, 255, 04006 Almería
092 Desde cualquier punto dentro del municipio de Almería
+34 950 202 947 Desde cualquier punto dentro y fuera del municipio de Almería
plocal.areadirectiva@aytoalmeria.es
GESTIÓN TRIBUTARIA
Calle Trajano, 11 04001 Almería (España)
+34 950 21 00 84
aytoalmeria@canaltributos.com
AGRICULTURA Y PESCA
Plaza de la Constitución, s/n, 04003 Almería
+34 950 21 00 00
bcarrillo@aytoalmeria.es
ECONOMÍA
Calle Juez, 1
+34 950 21 00 72
concejalia.hacienda@aytoalmeria.es
EMPLEO PÚBLICO
Av. del Mediterráneo, 255, 04006 Almería
+34 950 21 00 00 (Ext. 2203 / 2926)
seleccion@aytoalmeria.es
ÁREA DE CULTURA, EDUCACIÓN Y TRADICIONES
Plaza de la Constitución, S/N Planta 3ª Almería 04071
+34 950 21 04 46
cultura@aytoalmeria.es
PROMOCIÓN DE LA CIUDAD Y COMERCIO
Plaza Rincón de Espronceda, 12, 04001
+34 950 21 00 00
promocionycomercio@aytoalmeria.es
PROTECCIÓN CIVIL
Av. del Mediterráneo, 255, 04006 Almería
+34 950 22 86 11
protcivil@aytoalmeria.es
SERVICIOS MUNICIPALES
Plaza Rincón de Espronceda, 04001
+34 950 21 00 00 (Ext. 2185)
serviciosmunicipales@aytoalmeria.es
SERVICIO DE CONTRATACIÓN
Av. del Mediterráneo, 255, 04006 Almería
+34 950 21 00 00
serviciodecontratacion@aytoalmeria.es
ALMERÍA XXI
Plaza Careaga, 7, 04003 Almería
+34 950 62 09 12
info@almeria21.com
DEPORTES
C/ Alcalde Santiago Martínez Cabrejas, 5
+34 950 33 21 00
pmdalmeria@aytoalmeria.es
INTERALMERÍA TV
Retamar 04131
+34 950 20 88 81
info@interalmeriatv.com
BOMBEROS
Calle Sta. Bárbara, 04009 Almería
080 Desde cualquier punto dentro del municipio de Almería
+34 950 202 950 Desde cualquier punto dentro y fuera del municipio de Almería
bomberos@aytoalmeria.es
TESORERÍA Y CONTABILIDAD
Calle Juez, 7 04002 Almería (España)
+34 950 21 00 77
unidadcontabilidad@aytoalmeria.es
tesoreria@aytoalmalmeria.es
INTERVENCIÓN
Calle Juez, 7 04002 Almería (España)
+34 950 21 00 00. Ext: 2419
intervencion@aytoalmeria.es
SEGURIDAD Y MOVILIDAD URBANA
Av. del Mediterráneo, 255, 04006 Almería
+34 950 21 00 00
segciudadana@aytoalmeria.es
PRESIDENCIA Y PLANIFICACIÓN
Carretera de Ronda 58,Antiguo Preventorio
+34 950 21 06 47
mjbuendia@aytoalmeria.es
ÁREA FUNCIÓN PÚBLICA
Av. del Mediterráneo, 255, 04006 Almería
+34 950 21 00 00
personal@aytoalmeria.es
GERENCIA MUNICIPAL Y URBANISMO
Calle Marín 3, 04004 Almería
+34 950 21 00 00
urbanismo@aytoalmeria.es
SOSTENIBILIDAD AMBIENTAL
Plaza Constitución, s/n, 04003
+34 950 21 00 00.
surbanos@aytoalmeria.es
FAMILIA, IGUALDAD Y PARTICIPACIÓN CIUDADANA
Avda. del Mediterráneo, 255,Esquina A Ctra. de Nija
+34 950 01 39 13
concejal.asuntosociales@aytoalmeria.es
EDIFICIO EMPLEO Y EMPRENDIMIENTO
C/ Alcalde Muñoz 12
empleo@aytoalmeria.es
```
