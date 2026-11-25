---
layout: page
title: 6.3. Ejercicios propuestos
permalink: /interfaz-grafica/ejercicios/
nav_order: 3
has_children: true
parent: 6. Interfaz gráfica de usuario
grandparent: Programación
---

## 6.3. Ejercicios propuestos

**NOTA:** puedes encontrar las versiones para consola de texto de todos estos programas en la sección "Ejercicios resueltos" de cada tema en Moodle.

Puedes usar tus propias soluciones de esos ejercicios o las que yo os he dejado en Moodle. Modifícalas para que funcionen con un interfaz gráfico de usuario.

#### 1. Tabla de multiplicar

Realiza el ejercicio de la tabla de multiplicar (tema 3), pero cambiando el interfaz de texto por un interfaz gráfico.

#### 2. Lotería primitiva

Haz una nueva versión del ejercicio de la lotería primitiva (tema 3) con interfaz gráfico de usuario. Intenta que cada número de la combinación de la lotería aparezca en un cuadro de texto diferente.

#### 3. Juego del número secreto

Programa una versión gráfica del juego del número secreto (tema 3)

#### 4. Juego de dados

Haz una versión del juego de los dados (ejercicio 28 del tema 3) con interfaz gráfico de usuario. Tienes la versión en modo texto resuelta en Moodle.

#### 5. Encriptador/Desencriptador

Haz una versión de los encriptadores y desencriptadores por el método César (tema 6). En lugar de escribir y leer en un fichero, modifica el programa para que permita escribir un texto sin encriptar en un cuadro de texto y que, al pulsar un botón, lo muestre encriptado en otro cuadro de texto. Habrá otro botón para hacer el proceso contrario, es decir, coger el texto encriptado y desencriptarlo.

Necesitarás investigar cómo hacer cuadros de diálogo para selección de archivos y/o carpetas con JavaFX. Además, opcionalmente, puedes investigar también cómo construir una barra de progreso para que el programa indique el ritmo del proceso de encriptación y generación del archivo encriptado (en caso de que uses un archivo muy largo).

#### 6. Tablero generado dinámicamente

Crea una aplicación gráfica capaz de **generar un tablero cuadrado** con cualquier número de casillas.

La aplicación tendrá, al arrancar, dos cuadros de texto y un botón. En los cuadros de texto, el usuario tecleará el **ancho** y el **alto** del tablero que quiere crear. Al pulsar el botón, se generará dinámicamente el tablero con esas dimensiones.

Hay que crear un TextField nuevo para cada posición del tablero.

Para crear esos TextFields y ubicarlos en forma de cuadrícula o "rejilla", necesitarás:

* Obtener el contenedor "padre" de tu ventana. Si es un VBox, puedes hacer esto en tu controlador:

```java
@FXML
private VBox contenedorPadre;
```

* Crear por código Java un nuevo contrenedor GridPane, para poder colocar los TextField en cuadrícula:

```java
GridPane grid = new GridPane();
```

* Configurar el espacio entre filas y columnas en el GridPane:

```java
grid.setHgap(5);
grid.setVgap(5);
```

* (Opcional) Añadir padding al GridPane:

```java
grid.setPadding(new Insets(10));
```

* Añadir el GridPane al contenedor padre (VBox o lo que sea):

```java
contenedorPadre.getChildren().add(grid);
```

* Añadir dinámicamente los TextFields al GridPane:

```java
for (int fila = 0; fila < numFilas; fila++) {
    for (int col = 0; col < numColumnas; col++) {
       TextField tf = new TextField();
       tf.setPrefWidth(60);
       grid.add(tf, col, fila);
    }
}
```

Por ejemplo, si ejecutamos este programa y le pedimos que genere un tablero de 6x9 casillas, el resultado podría ser algo así:

![6. Tablero generado dinámicamente](../../assets/images/06_6_tablero_generado_dinamicamente.png)

#### 7. Ventanas múltiples

Vamos a practicar cómo abrir una ventana nueva desde una ventana existente. Crea una vista como esta:

![7. Ventanas múltiples](../../assets/images/06_7_ventanas_multiples.png)

Al pulsar en el botón "Ejercicio 1", se abrirá la ventana del ejercicio 1 (tabla de multiplicar). Del mismo modo, al pulsar en "Ejercicio 2", se debe ejecutar la ventana del ejercicio 2 (lotería primitiva).  
Añade un botón "Cerrar" en cada una de esas ventanas para regresar a la ventana principal.

#### 8. Ventanas modales

Modifica el ejercicio anterior para que las ventanas "Ejercicio 1" y "Ejercicio 2" sean modales, es decir, no se pueda regresar a la ventana principal hasta que no se cierre la ventana emergente.

#### 9. Múltiples vistas en la misma ventana

Modifica de nuevo el ejecicio 7 para que las vistas de "Ejercicio 1" y "Ejercicio 2" no aparezcan en nuevas ventanas, sino dentro de la ventana principal, sustituyendo su contenido original.  
Al pulsar el botón "Cerrar" regresaremos a la vista original, pero todo sucederá dentro de la misma ventana.

#### 10. Pasar datos de un controlador a otro

Para terminar, escribe un programa en JavaFX que te permita escribir un dato en la vista principal (por ejemplo, en un TextField) y envíe ese dato a una vista secundaria. Esto es importante saber hacerlo cuando tenemos una aplicación gráfica con varias pantallas, porque normalmente unos controladores deben enviar datos a otros controladores.

![10. Pasar datos de un controlador a otro](../../assets/images/06_10_pasar_datos_controlador.png)
