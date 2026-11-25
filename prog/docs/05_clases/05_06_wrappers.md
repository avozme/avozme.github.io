---
layout: page
title: 5.6. Wrappers
permalink: /clases/wrappers/
nav_order: 6
has_children: true
parent: 5. Clases
grandparent: Programación
---

## 5.6. Wrappers
{: .no_toc }

- TOC
{:toc}

¿Te has fijado en que, en Java, todo es una clase excepto los tipos primitivos? ¿No te parece raro? ¿Por qué hacer esa distinción tan artificial?

Los diseñadores de Java pensaron que utilizar tipos primitivos para variables enteras, de carácter o booleanas facilitaría la labor de programación. Pero, al mismo tiempo, vieron que, en ocasiones, es necesario usar esas variables como objetos. Por ejemplo, para pasarlo por referencia a un método (recuerda que los tipos primitivos siempre se pasan por valor), o para poder hacer conversiones explícitas (casting) entre objetos.

Y aquí es donde entran en juego los wrappers.

Los **wrappers** (“envoltorios”, literalmente) con clases para los tipos primitivos. Cada tipo primitivo tiene su wrapper asociado, y así los datos de esos tipos pueden usarse como objetos cuando convenga hacerlo.

| Tipo primitivo | Wrapper |
|---|---|
| byte | Byte |
| short | Short |
| int | Integer |
| long | Long |
| float | Float |
| double | Double |
| char | Character |
| boolean | Boolean |

### 5.6.1. Un ejemplo de wrapper: la clase Integer

Vamos a describir con un poco más de detalle un wrapper. El resto funcionan más o menos igual, así que te podrás hacer una idea de cómo utilizarlos cuando los necesites.

La clase Integer tiene dos constructores:

* **Integer(int)**
* **Integer(String)**

Y, como cualquier clase, tiene una colección de métodos. Aquí tienes algunos:

* **Byte byteValue()**: devuelve el valor de número convertido a byte.
* **Short shortValue(), Integer intValue(), Long longValue(), Float floatValue(), Double doubleValue()**: devuelve el valor del número convertido, respectivamente, a short, int, long, float o double.
* **Integer decode(String)**: convierte el String en un Integer. Acepta valores decimales, binarios, octales y hexadecimales.
* **Integer parseInt(String)**: convierte el String en un Integer. Solo acepta valores decimales.
* **Integer parseInt(String, int)**: convierte el String en un Integer. Solo procesa el número de caracteres especificados en el segundo argumento.
* **Integer valueOf(String)**: otra forma de convertir String a Integer.
* **String toString()**: el método inverso, ya que convierte el Integer (this) a un String.
* **String toBinaryString(int)**: convierte el número (this) a un String con el mismo número representado en binario.
* **String toHexString(int)**: convierte el número (this) a un String con el mismo número representado en hexadecimal.
* **String toOctalString(int)**: convierte el número (this) a un String con el mismo número representado en octal.

La clase Integer también tiene definidas algunas constantes públicas muy útiles, como:

* **MAX\_VALUE:** el valor más alto que puede representarse con un Integer.
* **MIN\_VALUE**: el valor más pequeño que puede representarse con un Integer.
* **TYPE**: el nombre de la clase a la que pertenece el número.
* **SIZE**: el número de bytes usados para representar el Integer en la memoria (en complemento a dos).

Ahora puedes comprender qué demonios hace esa llamada a Integer.parseInt() que has visto decenas de veces en líneas como esta, ¿verdad?:

```java
int n = Integer.parseInt(System.console.readLine());
```
