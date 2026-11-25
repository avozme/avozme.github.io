---
layout: page
title: 6.1. AWT/Swing
permalink: /interfaz-grafica/awt-swing/
nav_order: 1
has_children: true
parent: 6. Interfaz gráfica de usuario
grandparent: Programación
---

## 6.1. AWT/Swing
{: .no_toc }

- TOC
{:toc}

### 6.1.1. AWT, Swing y JavaFX. ¿Qué es mejor?

Swing es un conjunto de clases desarrolladas por primera vez para Java 1.2 (el llamado Java2), para mejorar el anterior paquete que implementaba clases para fabricar interfaces de usuario, conocido como AWT (Abstract Window Tools) que aún se usa en aplicaciones Java antiguas. Tanto Swing como AWT forman parte de la colección de clases JFC (Java Foundation Classes) que incluyen paquetes dedicados a la programación de interfaces gráficos (así como a la producción multimedia).

Por su parte, JavaFX es un paquete programado completamente desde cero que surgió para sustituir al támdem AWT/Swing, proporcionando una mayor flexibilidad y facilidad a la hora de programar aplicaciones gráficas.

En este tema vamos a hacer un recorrido general por AWT/Swing y por JavaFX. Ahora bien, ¿qué deberías utilizar tú?

La respuesta no es fácil, pero, en líneas generales, podríamos decir que:

* Si estás programando una aplicación gráfica nueva, lo mejor probablemente es usar JavaFX.
* Pero si tienes que hacer el mantenimiento de una aplicación antigua, es más que probable que te encuentres con AWT y Swing.

Por lo tanto, es conveniente que conozcas los dos juegos de paquetes.

En realidad, se parecen bastante, porque todos se basan en la creación de componentes gráficos y en el desarrollo de aplicaciones dirigidas por eventos, así que da igual en qué orden aprendas a manejarlos: si aprendes Swing, dar el salto a JavaFX te resultará muy sencillo. Y, a la inversa, también.

Vamos a empezar en orden, de lo más antiguo a lo más nuevo, así que primero veremos Swing. Pero puedes saltar directamente a la siguiente sección si prefieres empezar por JavaFX. Como te he dicho, puedes aprender a manejar estas bibliotecas en cualquier orden porque se parecen bastante entre sí.

### 6.1.2. Componentes de Swing

Swing aporta muchas más clases que AWT, consume menos recursos y construye mejor la apariencia de los programas. En cualquier caso, AWT no desaparece; simplemente se añade por encima la capa de software de Swing. Por eso, cuando, de ahora en adelante, hablemos de Swing, en realidad nos estaremos refiriendo al tándem AWT/Swing.

Los **componentes** son los elementos básicos de la programación con Swing. Todo lo que se ve en un GUI de Java es un componente. Los componentes se colocan en otros elementos llamados contenedores que sirven para agrupar componentes. Un administrador de diseño se encarga de disponer la presentación de los el control a fin de mostrar y seleccionar el contenido.

En Swing existen dos tipos de componentes: los **contenedores** y el **resto**. Los contenedores son componentes que pueden contener dentro otros componentes. Por ejemplo, una ventana es un componente cuya única misión es servir de contenedor a otros componentes (tales como botones, cuadros de texto o barras de desplazamiento)

A continuación vamos a ver algunos de los contenedores que existen, y luego nos centraremos en el resto de componentes.

### 6.1.3. Contenedores de Swing

Los **contenedores**, como hemos dicho, son un tipo de componentes pensados para almacenar y manejar otros componentes. Por ejemplo, un cuadro de diálogo es un componente, pero a su vez contiene otros como cajas de texto, botones o barras de desplazamiento.

Para hacer que un componente forme parte de un contenedor se utiliza el método **add()**. El método **remove()** es el encargado de eliminar un componente del contenedor. Ambos métodos proceden de la clase java.awt.Container

Además, Swing posee algunos **contenedores especiales**. Algunos son:

* **JWindow**. Representa un panel de ventana sin bordes ni elementos visibles.
* **JFrame**. Objeto que representa una ventana típica con bordes, botones de cerrar, etc.
* **JPanel**. Es la clase utilizada como contenedor genérico para agrupar componentes.
* **JDialog**. Clase que genera un cuadro de diálogo.
* **JApplet**. Contenedor que agrupa componentes que serán mostrados en un navegador.

De la mayoría de estos contenedores hablaremos más adelante en detalle. Aquí mencionaremos que, al heredar de Container, todos poseen dos métodos muy útiles para saber qué componentes hay en su interior:

* **Component\[\] getComponents()**: devuelve un array de los componentes que están dentro del contenedor.
* **Component getComponentAt(int x, int y)**: devuelve el componente que está ubicado en las coordenadas especificadas (calculadas dentro del contenedor).

Todos los contenedores derivan de una clase común, llamada JComponent, de la que heredan multitud de métodos útiles, además de los dos ya vistos de Container. Veamos, pues, en primer lugar, la clase JComponent y sus métodos.

Por ejemplo, un JFrame se puede construir de diversas maneras:

* JFrame(): Crea una ventana con la configuración normal.
* JFrame(GraphicsConfiguration gc): Crea una nueva ventana usando la configuración gráfica indicada.
* JFrame(String titulo): Crea una ventana con el título indicado.
* JFrame(String titulo, GraphicsConfiguration gc): Crea una ventana con el título y la configuración gráfica indicada.

Y, además, el mismo JFrame tiene un montón de métodos para manejarlo, como:

* **void setDefaultCloseOperation(int modo)**: Indica lo que ocurrirá al cerrar la ventana (haciendo clic en el aspa, pulsando ALT+F4, o por el método que sea). En "modo" se pueden suar cualquiera de estas constantes:
  * JFrame.EXIT\_ON\_CLOSE (terminar el programa: lo habitual)
  * JFrame.DO\_NOTHING\_ON\_CLOSE (no hacer nada: el programa seguirá en ejecución, pero la ventana habrá quedad oculta).
  * JFrame.HIDE\_ON\_CLOSE. Oculta la ventana, pero no la cierra: puede volver a abrirse.
  * JFrame.DISPOSE\_ON\_CLOSE. Oculta la ventana y la destruye: no puede volver a abrirse. Apropiado, por ejemplo, para ventanas que no sean la ventana principal de la aplicación.
* **voit setResizable(boolean b)**: establece si la ventana podrá cambiar de tamaño o no.
* **void setTitle(String t)**: establece el título de la ventana.
* **String getTitle()**: devuelve el título de la ventana.
* **void pack()**: ajuta la ventana al tamaño más ajustado a sus contenidos.
* **void setState(int estado)**: el estado puede ser JFrame.NORMAL, JFrame.MAXIMIZED\_HOR, JFrame.MAXIMIZED\_VER, JFrame.MAXIMIZE\_BOTH, JFrame.ICONIFIED.
* **void setLocation(int x, int y):** establece la ubicación de la ventana en la pantalla.
* **void setSize(int x, int y):** establece el tamaño de la ventana.
* **int getState()**: devuelve el estado actual de la ventana.

El resto de contenedores tienen sus propios constructores y métodos. No vamos a presentar aquí una lista completa de estos métodos porque nos eternizaríamos. Puedes consultar la referencia completa en la documentación oficial de Java.

### 6.1.4. Otros componentes de Swing

En esta sección haremos un repaso a los principales componentes de Swing (al margen de los contenedores, de los que ya hemos hablado). Veremos como manejar cuadros de diálogo, etiquetas, botones, cajas de texto y otros componentes habituales de los interfaces gráficos de usuario.

#### Cuadros de diálogo con JOptionPane

Una de las labores típicas en la creación de aplicaciones gráficas del tipo que sea, es la de comunicarse con el usuario a través de mensajes en forma de cuadro de diálogo. Algunos cuadros son extremadamente utilizados por su sencillez (textos de aviso, error, confirmación, entrada sencilla de datos, etc.).

La clase **JOptionPane** deriva de JComponent y es la encargada de crear este tipo de cuadros. Aunque posee constructores, normalmente se utilizan mucho más una serie de métodos estáticos que permiten crear de forma más sencilla objetos JOptionPane.

Los siguientes **métodos estáticos** son los más utilizados:

* static void showMessageDialog(Component padre, Object mensaje): Muestra un cuadro de diálogo en el contenedor padre indicado con un determinado mensaje
* static void showMessageDialog(Component padre, Object mensaje, String título, int tipo): Muestra un cuadro de diálogo en el contenedor padre indicado con un determinado mensaje, título y tipo.
* static void showMessageDialog(Component padre, Object mensaje, String título, int tipo, Icon i): Igual que el anterior pero se permite indicar un icono para acompañar el mensaje.

En los casos en los que se puede indicar un **tipo**, éste puede ser:

* JOptionPane.INFORMATION\_MESSAGE. Información.
* JOptionPane.ERROR\_MESSAGE. Error.
* JOptionPane.WARNING\_MESSAGE. Aviso.
* JOptionPane.QUESTION\_MESSAGE. Pregunta.
* JOptionPane.PLAIN\_MESSAGE. Sin icono.

Por ejemplo, el siguiente código mostrará un cuadro de diálogo como el de la figura:

![Cuadros de diálogo con JOptionPane](../../assets/images/06_swing_joptionpane_mensaje.png)

```java
JOptionPane.showMessageDialog(this, “Soy un mensaje normal”,
“Cuadro 1”, JOptionPane.INFORMATION_MESSAGE);
```

Existen métodos estáticos semejantes a los anteriores para crear otros tipos de cuadros de diálgo:

* **Cuadros de confirmación** con showConfirmDialog(). Por ejemplo:

```java
int res = JOptionPane.showConfirmDialog(null, “¿Desea salir?”, “Salir”,
                                       JoptionPane.YES_NO_OPTION,
                                       JOptionPane.QUESTION_MESSAGE);
if (res ==JOptionPane.YES_OPTION) System.exit(0);
```

![Cuadros de diálogo con JOptionPane](../../assets/images/06_swing_joptionpane_confirmacion.png)

* **Cuadros con entrada de datos** con showInputDialog(). Por ejemplo:

```java
String res= JOptionPane.showInputDialog("Escriba su nombre");
if (res==null) JOptionPane.showMessageDialog(this,"¡Debe escribir algo!”);else nombre=res;
```

![Cuadros de diálogo con JOptionPane](../../assets/images/06_swing_joptionpane_entrada.png)

* **Cuadros de diálogo modales** con showInternalMessageDialog(), showInternalInputDialog() o showInternalConfirmDialog().

#### Etiquetas con JLabel

Las etiquetas son textos de una línea que sirven para dar información textual a las aplicaciones. También se pueden utilizar para mostrar imágenes estáticas.

Aquí vemos un ejemplo de creación y colocación de una etiqueta:

```java
ventana1=new JFrame();
jp=new JPanel(false);
l1=new JLabel("Hola");
l2=new JLabel("Adiós");

jp.add(l1);
jp.add(l2);
ventana1.setLocation(100,100);
ventana1.setSize(300,300);
ventana1.setContentPane(jp);
ventana1.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
ventana1.setVisible(true);
```

Como se observa en el ejemplo, las etiquetas se pueden colocar con el método add de los paneles contenedores.

Además, en una etiqueta se pueden colocar también **imágenes**. Las imágenes se basan en **un interfaz llamado Icon**. Para facilitar la tarea de usar iconos, se puede hacer uso de la **clase ImageIcon**. Se trata de una clase pensada para utilizar iconos a partir de ficheros de imagen.

He aquí un ejemplo:

```java
JLabel grafica1=new JLabel(new ImageIcon(“D:/hola.gif”);
JLabel grafica2=new JLabel(“Texto de la etiqueta”, new ImageIcon(“D:/fondo.gif”));
```

En la segunda etiqueta se mostrará una imagen y un texto.

#### Cuadros de texto con JTextField

Son controles que permiten al usuario especificar un texto para que el programa lo examine. Es uno de los controles más usados.

Aquí vemos un pequeño ejemplo donde se crea un campo de texto convencional y otro de solo lectura:

```java
JTextField text1 = new JTextField(10);
JTextField text2 = new JTextField("Campo de solo lectura", 20);
text2.setEditable(false);
frame.add(text1);
frame.add(text2);
```

![Cuadros de texto con JTextField](../../assets/images/06_swing_jtextfield.png)

#### Cuadros de contraseña con JPasswordField

Se construyen con la clase JPasswordField, que es una subclase, como es lógico, de JTextField, con lo que lo dicho para ésta vale para los cuadros de contraseña. La diferencia está en que en los cuadros de contraseña, el texto que se escribe queda oculto (normalmente por asteriscos) siendo ideal para introducir contraseñas en un programa.

#### Botones con JButton

Son elementos fundamentales en el trabajo de las aplicaciones. Cuando son pulsados, generan un evento ActionEvent que, capturado permite crear una acción para el botón.

La clase fundamental es **JButton,** que toma la mayor parte de su funcionalidad de AbstractButton, clase abstracta con la que se definen casi todos los botones.

Cada ventana o cuadro de diálogo puede tener un **botón por defecto**. Este botón está asociado a la tecla Intro y aparece marcado de forma especial. Para hacer que un botón sea el botón por defecto usarmos el método setDefaultButton() de JRootPane:

```java
JButton botonOk = new JButton(“Aceptar”);
JButton botonCancel = new JButton(“Cancelar”);
ventana.add(botonOk);
ventana.add(botonCancel);
```

![Botones con JButton](../../assets/images/06_swing_jbutton.png)

##### Manejando eventos de botón (y otros controles)

En cuanto a los **eventos**, tanto los botones y como los cuadros de texto (y otros controles) generan eventos del tipo **ActionEvent**. Para manipular estos eventos, se debe llamar, en cada control que queramos que lance eventos, al método addActionListener, indicando el objeto que manipulará estos eventos (este objeto debe pertenecer a alguna clase que implemente el interfaz ActionListener). Será el método actionPerformed el que se encargará de manipular el evento.

Un problema típico consiste en que, a menudo, se necesita **averiguar qué botón o cuadro de texto lanzó el evento**. Una forma fácil de saberlo es mediante la cadena **ActionCommand**. Esta cadena es un texto que describe al objeto que lanzó el evento. Se usa de la siguiente forma:

1º) El objeto que lanza eventos de este tipo rellena su cadena ActionCommand usando su método setActionCommand

2º) En el método actionPerformed podremos leer esa cadena usando el método getActionCommand del evento ActionEvent que se usa como argumento.

Por ejemplo:

```java
JButton bt1=new JButton(“Aceptar”);
bt1.setActionCommand(“bt1”); // Reconoceremos a este botón por su ActionCommand
                             // Se puede usar cualquier cadena
...
```

En el método actionPerformed, el código sería:

```java
public void actionPerformed(ActionEvent e){
   if (e.getActionCommand().equals(“bt1”)==true){
      System.out.println(“Se pulsó Aceptar”);
}
```

Hablaremos más sobre los manejadores de eventos en un próximo apartado.

#### Recuadros de selección con JCheckBox

Se trata de controles que permiten su activación y desactivación a fin de elegir una serie de opciones independientes. En Swing es la clase JCheckBox la encargada de representarlas. Esta clase deriva de JToggleButton, que, a su vez, deriva de AbstractButton.

La siguiente imagen muestra una ventana con un JLabel ("¿Está de acuerdo con las condiciones del servicio?"), un JButton ("Continuar") y un JCheckBox ("Acepto")

```java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;

public class ejemploCheckBox extends JFrame implements ItemListener {

   JCheckBox deportes, cultura;
   JLabel descripción;
   private String sdeportes="",scultura="";

   public ejemploCheckBox() {
      super("Mi Ventana");
      setSize(400,100);
   }

   public void VentanaCasillaAct(){
      getContentPane().setLayout(new FlowLayout());
      deportes = new JCheckBox("Deportes");
      cultura = new JCheckBox("Cultura");
      descripción = new JLabel("Tiene elegido: ");
      deportes.addItemListener(this);
      cultura.addItemListener(this);
      getContentPane().add(deportes);
      getContentPane().add(cultura);
      getContentPane().add(descripción);
      setVisible(true);
   }

   public void itemStateChanged(ItemEvent e){
      if (e.getItemSelectable()==deportes){
         if (e.getStateChange()==ItemEvent.SELECTED)
         sdeportes=" deportes";
         else sdeportes="";
      }
      else { //sólo puede haberlo provocado el evento "Cultura"
         if (e.getStateChange()==ItemEvent.SELECTED)
         scultura=" cultura";
         else scultura="";
      }
      descripción.setText("Tiene elegido: "+sdeportes+" "+scultura);
   }
}
```

El aspecto de la aplicación es éste:

![Recuadros de selección con JCheckBox](../../assets/images/06_swing_jcheckbox.png)

#### Botones de opción con JRadioButton

Son casi iguales a los check boxes, pero se utilizan para elegir una opción de entre un grupo de opciones. Como las casillas de verificación, la clase JRadioButton encargada de crear botones de radio deriva de un tipo especial de botón, el JToggleButton, que a su vez deriva de JButton. Por lo tanto, los métodos comunes de JButton estarán disponibles.

A continuación reproducimos el mismo ejemplo que con los checkboxes, pero utilizando radio buttons agrupados en un ButtonGroup; así, será imposible seleccionar ambas casillas al mismo tiempo.

```java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;

public class ejemploRadioButton extends JFrame implements ItemListener {

   JRadioButton deportes, cultura;
   ButtonGroup grupoBotones;
   JLabel descripción;
   private String sdeportes="",scultura="";

   public ejemploRadioButton() {
      super("Mi Ventana");
      setSize(400,100);
   }

   public void VentanaCasillaAct(){
      getContentPane().setLayout(new FlowLayout());

      // Creamos los radio buttons
      deportes = new JRadioButton("Deportes");
      cultura = new JRadioButton("Cultura");
      // Creamos el grupo y asignamos los dos radio buttons a él
      grupoBotones = new ButtonGroup();
      grupoBotones.add(deportes);
      grupoBotones.add(cultura);
      // Creamos la etiqueta
      descripción = new JLabel("Tiene elegido: ");

      // Añadimos los escuchadores de eventos a los radio buttons
      deportes.addItemListener(this);
      cultura.addItemListener(this);

      // Agregamos los radio buttons al panel y lo mostramos todo
      getContentPane().add(deportes);
      getContentPane().add(cultura);
      getContentPane().add(descripción);
      setVisible(true);
   }

   public void itemStateChanged(ItemEvent e){
      if (e.getItemSelectable()==deportes){
         if (e.getStateChange()==ItemEvent.SELECTED)
         sdeportes=" deportes";
         else sdeportes="";
      }
      else { //sólo puede haberlo provocado el evento "Cultura"
         if (e.getStateChange()==ItemEvent.SELECTED)
         scultura=" cultura";
         else scultura="";
      }
      descripción.setText("Tiene elegido: "+sdeportes+" "+scultura);
   }
}
```

El aspecto del programa ejecutándose es éste:

![Botones de opción con JRadioButton](../../assets/images/06_swing_jradiobutton.png)

#### Barras de desplazamiento

##### Viewports con JViewport

JViewport es la clase madre de todos los componentes que permiten desplazamientos (scrolls). Un viewport, por tanto, es una ventana dentro de la vista actual que muestra una sección de los datos y que permite desplazar la vista hacia el resto de datos.

Un viewport se construye mediante un constructor por defecto. Una vez creado el objeto, necesitamos asignarle un componente contenedor (un JPanel normalmente) sobre el que actuará el viewport. Esa asignación se realiza mediante el método setView, al cual se le pasa como parámetro el componente que queremos visualizar mediante el viewport.

##### Barras de desplazamiento con JScrollPane

Es imposible hablar de barras de desplazamiento sin referirse a la clase **JScrollPane**. Se trata de una clase espectacular que permite **colocar barras de desplazamiento a cualquier componente**. Usa, al igual que Viewport, la interfaz Scrollable.

##### Barras de desplazamiento con JScrollBar

El último elemento para realizar los desplazamientos es la clase **JScrollBar,** que representa objetos de barra de desplazamiento. Normalmente es más que suficiente JScrollPane para controlar el scroll de un componente. No obstante, es posible utilizar las barras de desplazamiento para acciones interesantes o para modificar las propiedades de las barras de un JScrollPane.

Las barras generan eventos del tipo **AdjustmentEvent** cuando se modifican los valores de las barras. El método que controla estos eventos es AdjustmentEvent.

A continuación vemos un pequeño ejemplo de uso de barras de desplazamiento:

```java
public class VentanaScrollBar extends JFrame implements AdjustmentListener
{
   JLabel etiqueta;
   JScrollBar barra;

   //constructor
   public VentanaScrollBar() {
      barra=new JScrollBar(JScrollBar.HORIZONTAL,0, 30,0, 300);
      etiqueta=new JLabel("Valor: 0");
      etiqueta.setHorizontalAlignment(JLabel.CENTER);
      getContentPane().add(barra,BorderLayout.NORTH);
      getContentPane().add(etiqueta,BorderLayout.SOUTH);
      barra.addAdjustmentListener(this);
   }

   public void adjustmentValueChanged(AdjustmentEvent e) {
      etiqueta.setText("Valor: "+e.getValue());
   }
}
```

El resultado es:

![Barras de desplazamiento con JScrollBar](../../assets/images/06_swing_jscrollbar.png)

#### Deslizadores con JSlider

La clase JSlider representa un tipo de objeto similar a las barras de desplazamiento, pero pensado únicamente para elegir un valor numérico. Es una forma de evitar usar un cuadro de texto, donde el usuario puede teclear cualquier cosa, y cerrar el conjunto de valores de entrada a los ofrecidos por el slider.

JSlider puede provocar **eventos ChangeEvent**, que deben ser capturados en clases que implementen la interfaz ChangeListener. Para que un deslizador lance eventos, debe usar el método addChangeListener. El método de captura de estos eventos es stateChanged(), que se producirá cuando se cambie de posición al deslizador.

Aquí vemos un ejemplo:

```java
public class VentanaSlider extends JFrame implements ChangeListener{

   JLabel etiqueta;
   JSlider barra;

   public VentanaSlider() {
      barra=new JSlider(JSlider.HORIZONTAL,0,100,0);
      etiqueta=new JLabel("Valor: 0");
      etiqueta.setHorizontalAlignment(JLabel.CENTER);
      barra.addChangeListener(this);

      //apariencia del slider
      barra.putClientProperty("JSlider.isFilled", Boolean.TRUE);
      barra.setPaintLabels(true);
      barra.setPaintTicks(true);
      barra.setMajorTickSpacing(25);
      barra.setMinorTickSpacing(5);
      getContentPane().add(barra,BorderLayout.NORTH);
      getContentPane().add(etiqueta,BorderLayout.SOUTH);
   }

   public void stateChanged(ChangeEvent e) {
      etiqueta.setText("Valor: "+((JSlider)e.getSource()).getValue());
   }
}
```

El resultado es la siguiente ventana:

![Deslizadores con JSlider](../../assets/images/06_swing_jslider.png)

#### Listas desplegables con JList

Las listas son controles que permiten elegir entre un conjunto de alternativas. Permiten elegir una sola opción o varias (selección múltiple) si se hace clic manteniendo pulsada la tecla Control.

La clase para crear todos estos tipos de listas es **JList**, que deriva directamente de JComponent.

Por ejemplo, podemos crear una lista así:

```java
JList animales=new JList(new String[]{“perro”,”gato”,”vaca”,
                         ”oveja”,”cerdo”,”pollo”,”cabra”,”caballo”,”asno”});
```

A las listas se les pueden (y suelen) asignar **barras de desplazamiento**, como a cualquier otro componente. A nuestra lista de animales anterior, le crearíamos la barra de desplazamiento así:

```java
JScrollPane sp=new JScrollPane(animales);
```

Las listas se controlan con **eventos ListSelectionEvent**, en el paquete javax.swing.event, que se lanzan en listas que hagan uso del método addListSelectionListener. Las clases que deseen controlar esos eventos deben implementar la interfaz ListSelectionListener, el cual obliga a definir el método valueChanged(), que será llamado cuando se modifique el valor de una lista.

Por ejemplo:

```java
import java.awt.event.*;
import java.awt.*;
import javax.swing.*;
import javax.swing.event.*;

public class VentanaLista extends JFrame implements ListSelectionListener{

   JList lista=new JList(new String[]{"perro","gato","vaca",
                        "oveja","cerdo","pollo","cabra","caballo","asno"});
   JLabel etiqueta=new JLabel("Seleccionado: ");
   JPanel p1=new JPanel(), p2=new JPanel();

   public VentanaLista() {
      JScrollPane sp=new JScrollPane(lista);
      p1.setLayout(new FlowLayout());
      p2.setLayout(new FlowLayout());
      lista.setVisibleRowCount(5);
      lista.addListSelectionListener(this);
      p1.add(sp);
      p2.add(etiqueta);
      getContentPane().add(p1,BorderLayout.CENTER);
      getContentPane().add(p2,BorderLayout.SOUTH);
      setVisible(true);
   }

   public void valueChanged(ListSelectionEvent e) {
      String texto="Seleccionado: ";
      int i;
      //Se añade el texto del siguiente elemento
      //seleccionado hasta el último
      for(i=0;i<=lista.getSelectedValues().length-1;i++){
         texto+=(String) lista.getSelectedValues()[i]+" ";
      }
      etiqueta.setText(texto);
   }
}
```

![Listas desplegables con JList](../../assets/images/06_swing_jlist.png)

#### Cuadros combinados con JComboBox

Los cuadros combinados son listas especiales que combinan las capacidades de una lista y un cuadro de texto. En apariencia son cuadros de texto, pero un botón con una flecha permite desplegarlos para seleccionar una (y sólo una) opción.

Al ser un control mixto, que puede editar texto o seleccionar un elemento de la lista, envía dos tipos de **eventos**:

* **ActionEvent** (comentado anteriormente, sobre todo en el apartado de los botones) al pulsar Intro
* **ItemEvent** cuando se cambia un elemento de la lista (visto anteriormente en los controles de recuadro de verificación o checkbox)

El método de evento getStateChange() permite saber si el cambio fue para seleccionar (ItemEvent.SELECTED) o para deseleccionar (ItemEvent.DESELECTED). No suele ser necesario usarlos ya que la clase JComboBox tiene elementos de sobra para trabajar.

Mostramos a continuación el mismo código que en el ejemplo de la lista desplegable, pero en esta ocasión implementado con un cuadro combinado.

```java
public class VentanaListaCombinada extends JFrame implements ItemListener{

   JComboBox lista=new JComboBox(new String[]{"perro","gato","vaca","oveja",
                                 "cerdo","pollo","cabra","caballo","asno"});
   JLabel etiqueta=new JLabel("Seleccionado: ");
   JPanel p1=new JPanel(), p2=new JPanel();

   public VentanaListaCombinada() {
      p1.setLayout(new FlowLayout());
      p2.setLayout(new FlowLayout());
      lista.setMaximumRowCount(5);
      lista.addItemListener(this);
      p1.add(lista);
      p2.add(etiqueta);
      getContentPane().add(p1,BorderLayout.CENTER);
      getContentPane().add(p2,BorderLayout.SOUTH);
   }

   public void itemStateChanged(ItemEvent e) {
      etiqueta.setText("Seleccionado:"+
      (String)lista.getSelectedItem());
   }
}
```

#### Cuadros de diálogo predefinidos

##### Cuadros de diálogo genéricos con JDialog

La clase **JDialog** de Java permite crear cuadros de diálogo de propósito genérico. Esta es una de las clases más importantes de Swing.

Puede crearse asignando como contenedor padre una ventana JFrame o un JApplet, por ejemplo. Es más versátil pero más difícil de manejar. Sus métodos vienen heredados de JWindow. Entre ellos, el método show() muestra el cuadro y el método dispose() lo cierra.

Además de la clase genérica, existen clases de diálogo planteadas para un propósito específico. Vamos a ver dos de ellas muy utilizadas: el selector de color y el selector de archivos.

##### Selector de color con JColorChoose

La clase JColorChoose permite obtener cuadros de selección de colores.

El aspecto del selector de colores es éste (puede variar dependiendo de la versión de Java):

![Selector de color con JColorChoose](../../assets/images/06_swing_jcolorchooser.png)

##### Selector de archivos con JFileChooser

Otro diálogo muy habitual en las aplicaciones de escritorio es el selector de archivos, que nos permite navegar por el árbol de directorios local y seleccionar uno o varios archivos o directorios. La clase **JFileChooser** se utiliza para hacer todo esto. Su funcionamiento es muy parecido al selector de colores. Tiene un montón de métodos que le dan gran flexibilidad, y un par de métodos estáticos que permiten usarlo de forma sencilla.

Aquí vemos un ejemplo:

```java
JFileChooser selector = new JFileChooser();
ImgFileFilter filtro= new ImgFileFilter();

selector.setFileFilter(filtro);
int returnVal = selector.showOpenDialog(null);

if(returnVal == JFileChooser.APPROVE_OPTION) {
   System.out.println("Se eligió el archivo " +
   selector.getSelectedFile().getName());
}
```

##### Filtros de archivo con FileFilter

Para que el ejemplo funcione, hay que definir la **clase ImgFileFilter**. Gracias a esa clase se consigue (como se verá en el siguiente ejemplo), que se muestren sólo archivos JPG y GIF. Eso es lo que se llama un **filtro**.

Los **filtros** se crean usando clases derivadas de la **clase abstracta FileFilter**. Las clases de filtros deben incluir un método accept() que devuelva verdadero para todos los archivos que se deben mostrar en el cuadro y un método getDescription() que devuelva una cadena indicando el tipo de archivos que el filtro es capaz de mostrar.

La definición sería algo como esto:

```java
private class ImgFileFilter extends FileFilter{

   public boolean accept(File f) {
      if (f.getPath().endsWith(".jpg") ||
      f.getPath().endsWith(".gif")||
      f.getPath().endsWith(".jpeg")||
      f.isDirectory()) return true;
      else return false;
   }

   public String getDescription() {
      return "Archivos de imagen";
   }
}
```

El cuadro de diálogo resultante sería éste:

![Filtros de archivo con FileFilter](../../assets/images/06_swing_jfilechooser.png)

El archivo elegido con el cuadro de diálogo no se abre ni nada parecido. El cuadro de diálogo no tiene capacidad para hacer eso. Lo que sí hace es proporcionarnos el archivo seleccionado con getSelectedFile(), a partir de ahí será nuestro programa el que tiene que abrirlo y manipularlo.

#### Menús con JMenuBar

Vamos a finalizar este recorrido por Swing mencionando brevemente los menús. Como son objetos más complejos, no vamos a profundizar en ellos tanto como en el resto de componentes, pero sí lo suficiente para que puedas construir los menús de tus aplicaciones gráficas sin problemas.

Swing distingue dos tipos de menú: el **menú de barra**, que es el típico menú de aplicación con las opciones del programa (Archivo, Edición, Ayuda, etc) y el **menú popup o menú de contexto**, que es el que se despliega haciendo clic con el botón derecho del ratón y cuya composición varía según en lugar donde hagamos clic (de ahí la denominación "de contexto")

Los menús de barra se implementan con la clase **JMenuBar**, y los menús popup con la clase **JPopupMenu**. Aquí nos referiremos a los primeros, aunque los segundos se manejan de forma similar.

Para crear un JMenuBar usaremos generalmente el constructor sin parámetros, así:

```java
barraMenu = new JMenuBar();
miFrame.setJMenuBar(barraMenu);
```

La segunda línea, con la invocación del método setJMenuBar() de JFrame, sirve para asociar el menú a un contenedor (típicamente, la ventana principal de nuestro programa)

Hay que tener en cuenta que un JMenuBar es un tipo especial de contenedor, así que dispone del método add() para añadir los diferentes menús, tales como "Archivo", "Edición", o lo que tu aplicación necesite. Empecemos, pues, por el principio: cómo añadir un menú a la barra de menús.

##### JMenu

Cada uno de los menús individuales de la barra (ya sabes: el menú "Archivo", el menú "Edición", etc) se crea instanciando un objeto de la clase JMenu y añadiéndolo al JMenuBar. Puedes ver como se hace en este ejemplo:

```java
barraMenu = new JMenuBar();   // Creamos la barra del menú
menuArchivo = new JMenu();    // Creamos un menú
menuEdicion = new JMenu();    // Creamos otro menú
barraMenu.add(menuArchivo);   // Añadimos el primer menú a la barra
barraMenu.add(menuEdicion);   // Añadimos el otro menú a la barra
miFrame.setJMenuBar(barraMenu);
```

El texto del menú se puede establecer con el constructor o empleando posteriormente el método setText(), así:

```java
menuArchivo = new JMenu("Archivo");  // Establece título en el constructor
menuEdicion = new JMenu();           // Constructor sin parámetros
menuEdicion.setText("Edición");      // Establece título con setText()
```

El JMenu tiene otros muchos métodos que pueden resultar interesantes. Por ejemplo, podemos asociar un atajo de teclado con SetMnemonic():

```java
menuArchivo = new JMenu("Archivo");
menuArchivo.setMnemonic(KeyEvent.VK_A);  // Atajo: tecla A
```

##### Ítems de menú con JMenuItem

Los JMenuItem son las opciones del menú (tales como "Abrir", "Guardar", "Guardar como", etc. en el menú Archivo; o "Copiar", "Cortar", "Pegar", "Buscar" en el menú Edición)

Cuando creamos un JMenu, tendremos que crear también una colección de objetos JMenuItem decimos y asignarlos al JMenu:

```java
// Creamos el ítem de menú "Abrir" y lo añadimos al menú archivo
menuItemAbrir = new JMenuItem();
menuItemAbrir.setText("Abrir");
menuArchivo.add(menuItemAbrir);
// Creamos el ítem de menú "Guardar" y lo añadimos al menú "Archivo"
// Esta vez, asignaremos el texto en el constructor del ítem
menuItemGuardar = new JMenuItem("Guardar");
menuArchivo.add(menuItemGuardar);
```

##### Manejando los eventos de un menú

Un menú sin manejadores de eventos sería un menú inútil: los ítems se desplegarían pero no ocurriría nada cuando hiciésemos click sobre ellos.

Para que los ítems reaccionen a las pulsaciones con el ratón, tenemos que implementar el interfaz ActionListener y añadir un **escuchador de eventos** a cada ítem de menú con addActionListener().  Además, como es lógico, tendremos que programar el código de captura del evento para que el ítem de menú haga lo que tiene que hacer:

```java
public class MenuDemo ... implements ActionListener {
    ...
    public MenuDemo() {
        // Creamos el JMenuBar, los JMenu y los JMenuItem
        // Para cada JMenuItem hay que hacer esto:
        menuItem.addActionListener(this);
        ...
    }

    public void actionPerformed(ActionEvent e) {
        // Aquí escribiremos el código necesario para reaccionar
        // al evento
    }
}
```

##### JCheckBoxMenuItem y JRadioButtonMenuItem

Un tipo particular de ítem de menú es el JCheckBoxMenuItem. Son ítems de menú con una casilla de verificación asociada, de modo que pueden activarse y desactivarse, como los checkboxes convencionales.

El JRadioButtonMenuItem, no hará falta decirlo, es un radio button aplicado a un menú: nos permitirá activar una de entre un conjunto de opciones de menú.

Por lo demás, se crean exactamente igual que los ítems de menú normales:

```java
jCheckMenu1 = new JCheckBoxMenuItem("Check1");
jRadioButtonMenu1 = new JRadioButtonMenuItem("Radio1");
grupoRadios.add(jRadioButtonMenu1);
menuOpciones.add(jRadioButtonMenu1);
```

Recuerda que los radio button y los checkboxes tienen sus propios eventos asociados, por lo que, para capturarlos, será necesario añadir los escuchadores apropiados (puede que no te sea suficiente con un ActionListener). Más información en http://docs.oracle.com/javase/8/docs/api

##### Menús popup con JPopupMenu

Por ultimo, mencionaremos brevemente el JPopupMenu. A diferencia de los anteriores, este componente **no se asocia a una barra de menú, sino a un contenedor.** Puede ser un JPanel o cualquier otro contenedor, y por eso el menú popup puede ser diferente dependiendo de la zona de la aplicación donde se haga clic con el botón derecho del ratón.

Por lo demás, el uso del menú popup es igual al de un JMenu convencional:

```java
menuEmergente = new JPopupMenu();
itemEmergente1 = new JMenuItem("Opción emergente 1");
menuEmergente.add(itemEmergente1);
miPanel.add(menuEmergente);
```

##### Un ejemplo completo

Para unir toda la información vista someramente en esta sección, mostramos ahora un código de ejemplo de menú completo y funcional[^fn0]. Te puede servir de guía para construir tus propios interfaces basados en menú, haciendo los cambios necesarios.

El ejemplo crea dos menús, "File" y "Edit". El menú "File" tendrá una sola opción llamada "Open". El menú "Edit" contendrá "Copy", "Cut" y "Paste".

```java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;

public class ejemploMenu implements ActionListener
{
  private JFrame frame;
  private JMenuBar menuBar;
  private JMenu fileMenu;
  private JMenu editMenu;
  private JMenuItem openMenuItem;
  private JMenuItem cutMenuItem;
  private JMenuItem copyMenuItem;
  private JMenuItem pasteMenuItem;

  public void run()
  {
    frame = new JFrame("Java Menubar Example");
    menuBar = new JMenuBar();

    // Crea el menú File
    fileMenu = new JMenu("File");
    openMenuItem = new JMenuItem("Open");
    openMenuItem.addActionListener(this);
    fileMenu.add(openMenuItem);

    // Crea el menú Edit
    editMenu = new JMenu("Edit");
    cutMenuItem = new JMenuItem("Cut");
    copyMenuItem = new JMenuItem("Copy");
    pasteMenuItem = new JMenuItem("Paste");
    editMenu.add(cutMenuItem);
    editMenu.add(copyMenuItem);
    editMenu.add(pasteMenuItem);

    // Añade los menús a la barra de menús
    menuBar.add(fileMenu);
    menuBar.add(editMenu);

    // Asigna la barra de menús al JFrame
    frame.setJMenuBar(menuBar);

    frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
    frame.setPreferredSize(new Dimension(400, 300));
    frame.pack();
    frame.setLocationRelativeTo(null);
    frame.setVisible(true);
  }

  /**
   * Este método se encarga de manejar la acción sobre el menú File/Open,
   * y muestra como se puede implementar un ActionListener.
   */
  public void actionPerformed(ActionEvent ev)
  {
    SampleDialog dialog = new SampleDialog();
    dialog.setModal(true);
    dialog.setVisible(true);
  }

  /**
   * Este es el diálogo que se abre al seleccionar File/Open
   */
  private class SampleDialog extends JDialog implements ActionListener
  {
    private JButton okButton = new JButton("OK");

    private SampleDialog()
    {
      super(frame, "Ejemplo de cuadro de diálogo", true);
      JPanel panel = new JPanel(new FlowLayout());
      panel.add(okButton);
      getContentPane().add(panel);
      okButton.addActionListener(this);
      setPreferredSize(new Dimension(300, 200));
      pack();
      setLocationRelativeTo(frame);
    }

    public void actionPerformed(ActionEvent ev)
    {
      setVisible(false);
    }
  }
}
```

Podríamos usar la clase anterior desde este main():

```java
public class ejemploMenuMain {

   public static void main(String[] args) {
       ejemploMenu menu = new ejemploMenu();
       menu.run();
   }
}
```

### 6.1.5. Layouts

Antes de pasar a ver los componentes de Swing, es imprescindible comprender **cómo coloca Java estos componentes dentro del contenedor** al invocar el método add(). De esto se encarga el **administrador del diseño o *layout manager***.

Los administradores de diseño son una parte esencial de la creación de interfaces de usuario, ya que determinan las posiciones de los controles en un contenedor. En lenguajes orientados a una sola plataforma, el problema es menor ya que el aspecto es más fácilmente controlable. Pero la filosofía Java está orientada a la portabilidad del código. Por eso este es uno de los apartados más complejos de la creación de interfaces, ya que las medidas y posiciones dependen de la máquina en concreto.

En otros entornos los componentes se colocan con coordenadas absolutas. En Java se desaconseja esa práctica porque en muchos casos es imposible prever el tamaño de un componente. En su lugar se utilizan administradores de diseño que permiten realizar colocaciones y maquetaciones de forma independiente de las coordenadas.

El método **setLayout()** dentro de la clase Container es el encargado de proporcionar un administrador de diseño a un determinado panel. Este método tiene como único parámetro un objeto de tipo LayoutManager. LayoutManager es una interfaz implementada en diversas clases que sirven para maquetar (FlowLayout, GridLayout, BoxLayout, BorderLayout, GridBagLayout, ...)

La adición de elementos se puede hacer del modo habitual, esto es, con el método add(). Lo que cambiará al usar un layout manager es el lugar dentro del contenedor en el que se añadirán los componentes.

A veces no se muestran los cambios en el contenedor de forma inmediata, y para forzar la visualización hay que utilizar el método **validate()** que poseen todos los contenedores.

#### Flow Layout

El administrador de diseño *Flow Layout* es el más sencillo. Distribuye los componentes del contenedor de izquierda a derecha y de arriba abajo. Es la distribución más fácil y una de las más efectivas, suficiente en la mayoría de los casos.

**Constructores:**

* FlowLayout(): Construye el administrador de tipo flow con alineación centrada y márgenes a 5 píxeles
* FlowLayout(int alineación): Permite indicar la alineación que puede indicarse por alguna de estas constantes de clase: LEFT, RIGHT o CENTER
* FlowLayout(int alineación, int sepH, int sepV): Permite indicar alineación y la separación horizontal y vertical entre los componentes.

#### Grid Layout

Este administrador de diseño crea distribuciones en forma de malla que posee una serie de columnas y filas. Estas filas y columnas crean celdas de exactamente el mismo tamaño. Los componentes se distribuyen desde la primer celda a la izquierda de la primera fila; y van rellenando fila a fila toda la malla hasta la celda más a la derecha de la última fila.

Es un layout adecuado para diseñar pantallas complejas que tengan en su interior muchos controles.

En la siguiente captura de pantalla puede verse un panel diseñado con un Grid Layout de 4 filas y 4 columnas, con separación vertical y horizontal de los componentes.

![Grid Layout](../../assets/images/06_swing_gridlayout.png)

El método add() de los contenedores admite un segundo parámetro con el que se puede indicar el número de la celda donde se coloca el componente. Por ejemplo:

```java
getContentPane().add(boton15,5);
```

Aquí, el botón llamado boton15 se coloca en la sexta casilla (la primera es la 0). Si había más casillas ocupadas detrás de ésa, entonces se mueven al siguiente hueco. Y si se añaden más componentes que casillas tenga el contenedor, entonces se amplía el Grid automáticamente.

#### Border Layout

Permite colocar componentes alrededor de los bordes de un contenedor. Por defecto es lo que utiliza AWT (y por lo tanto las clases Swing). Los bordes son NORTH. SOUTH, EAST, WEST y CENTER.

Hay dos formas de utilizar el Border Layout en el método add() del contenedor. Las ilustramos en este ejemplo:

```java
JPanel jp=new JPanel();
jp.setLayout(new BorderLayout(2,3));   // 2 y 3 es el espaciado
jp.add(componente1,BorderLayout.NORTH);
jp.add(“South”,componente2);
```

Cualquiera de esas dos formas es válida. El panel central se "come" los paneles adyacentes si detecta que están vacíos.

#### BoxLayout

Permite distribuir componentes en una fila o columna. Pensado para filas y columnas de botones, pertenece al paquete javax.swing (las anteriores están en java.awt).

Para facilitar su manejo, Swing incluye un contenedor llamado Box que está pensado para manipular los componentes insertados en el contenedor. Box es una clase que posee diversos métodos estáticos que manipular internamente el administrador BoxLayout.

En este código se puede apreciar cómo se crea un contenedor Box:

```java
Box horizontal=Box.createHorizontalBox();
Boxvertical=Box.createVerticalBox();
```

Después se añaden componentes con el método add() de la clase Box. Finalmente se coloca el componente Box dentro del panel / contenedor deseado.

Aquí vemos un ejemplo de uso de un Box Layout:

```java
public static void main(String args[]){
   JFrame v=new JFrame();
   v.setLocation(50,50);
   v.setSize(400,300);
   v.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
   JButton boton1=new JButton("Hola"),
   boton2=new JButton("Texto largo"),
   boton3=new JButton("Hola"),
   boton4=new JButton("Qué hay");
   Box b=Box.createHorizontalBox();
   b.add(boton1);
   b.add(b.createHorizontalGlue());
   b.add(boton2);
   b.add(b.createHorizontalGlue());
   b.add(boton3);
   b.add(b.createHorizontalGlue());
   b.add(boton4);
   v.getContentPane().add(b);
   v.setVisible(true);
}
```

El resultado de la ejecución de este código es:

![BoxLayout](../../assets/images/06_swing_boxlayout.png)

Observa que los botones aparecen separados debido que hemos usado el método createHorizontalGlue(), y la distancia entre componentes se ha ajustado automáticamente.

#### GridBagLayout

El GridBagLayout es el administrador de diseño más flexible, pero también el más complicado de manipular.

Coloca los componentes en relación a sí mismos y gracias a ello se consigue (con paciencia y algo de suerte) cualquier diseño. Los componentes se distribuyen en un espacio de coordenadas lógicas, que no reales, que son posiciones en el espacio de filas y columnas formadas por el grupo de componentes. De este modo tendremos una cuadrícula imaginaria que se estira formando tamaños basados en los componentes que se acomodan en ella.

Llegados a este punto, para conseguir un diseño de pantalla verdaderamente profesional, es mucho más cómodo, y hasta imprescindible, **trabajar con programas de diseño WYSIWYG** (como el editor de componentes de NetBeans).

Esta clase tiene un constructor sin parámetros y métodos para obtener información y configurar la malla de componentes creada.

##### Posición y propiedades de los componentes

**GridBagConstraints** es una clase asociada a este tipo de diseños, y desde ella se controla la posición y propiedades de los componentes añadidos a contenedores GridBagLayout. Posee una serie de propiedades como gridx, gridy; weightx, weighty; fill, etc. Estas propiedades controlan la posición del componente en la malla.

En un GridBagLayout no se puede especificar el tamaño de la malla. Ésta se calcula según las necesidades. Esto se basa en lo siguiente: si un componente es añadido, por ejemplo, en la posición 25,25; entonces se crea una malla de esas dimensiones. Si el siguiente dice estar en la columna 30, la malla se amplía para que esto sea posible.

La colocación de componentes se basa en el método add de los contenedores. A este método se le pasa el componente a añadir y el conjunto de restricciones con que queda afectado. Esas restricciones se construyen con la clase GridBagConstraints. Las propiedades gridx y gridy permiten colocar al componente en una celda concreta de la malla.

Por ejemplo:

```java
public class VentanaGridBag extends JFrame {
   GridBagConstraints restricciones=new GridBagConstraints();
   public VentanaGridBag (){
      getContentPane().setLayout(new GridbagLayout());
      añadeGrid(new JButton(“Norte”),1,0);
      añadeGrid(new JButton(“Sur”),1,2);
      añadeGrid(new JButton(“Este”),2,1);
      añadeGrid(new JButton(“Oeste”),0,1);
      añadeGrid(new JButton(“Centro”),1,0);
   }
   private void añadeGrid(Component c, int x, int y){
      restricciones.gridx=x;
      restricciones.gridy=y;
      getContentPane().add(c,restricciones);
   }
}
```

El resultado sería éste:

![Posición y propiedades de los componentes](../../assets/images/06_swing_gridbaglayout_anclaje.png)

Se pueden expandir los controles a voluntad cuando no llenan el espacio completo de la celda asignada. Eso se realiza utilizando las propiedades fill, weightx y weighty. La propiedad fill permite, por ejemplo, indicar en qué dirección se desplaza el componente para llenar el hueco.

Además, se pueden utilizar las siguientes constantes estáticas:

* GridBagConstraints.BOTH, el componente se expande en horizontal y en vertical.
* GridBagConstraints.HORIZONTAL, el componente se expande en horizontal.
* GridBagConstraints.VERTICAL, el componente se expande en vertical.
* GridBagConstraints.NONE, el componente no se expande (opción por defecto)

Así, si, en el ejemplo anterior, tras la línea del setLayout añadimos esto:

```text
restricciones.fill.GridBagConstraints.BOTH
```

...todos los botones tendrán el mismo tamaño. Y si, además, añadimos esto otro:

```java
restricciones.weightx=1.0;
restricciones.weighty=1.0;
```

...lograremos expandir las celdas ocupadas hasta llenar la ventana (el valor 0.0 no expande, cualquier valor distinto de 0, sí lo hace)

##### Expansión de celdas

Otro aspecto importante los las propiedades **gridheight** y **gridwidth**, que permiten **expandir una celda** para que ocupe varias filas o columnas. Como ya habrás supuesto, la propiedad gridheight permite expandir un componente para que ocupe dos filas, y gridwidth permite expandir un componente para que ocupe dos columnas.

Por ejemplo:

```java
public class VentanaGridBag2 extends JFrame {
   GridBagConstraints restricciones=new GridBagConstraints();
   public VentanaGridBag2(){
      getContentPane().setLayout(new GridBagLayout());
      restricciones.fill=GridBagConstraints.BOTH;
      restricciones.weightx=1.0;
      restricciones.weighty=1.0;
      restricciones.gridwidth=2;
      añadeGrid(new JButton("Uno"),0,0);
      restricciones.gridwidth=1;
      añadeGrid(new JButton("Dos"),2,0);
      restricciones.gridheight=2;
      añadeGrid(new JButton("Tres"),0,1);
      restricciones.gridheight=1;
      restricciones.gridwidth=2;
      añadeGrid(new JButton("Cuatro"),1,1);
      añadeGrid(new JButton("Cinco"),1,2);
      restricciones.gridwidth=1;
   }
   private void añadeGrid(Component c, int x, int y){
      restricciones.gridx=x;
      restricciones.gridy=y;
      getContentPane().add(c,restricciones);
   }
}
```

El resultado sería éste:

![Expansión de celdas](../../assets/images/06_swing_gridbaglayout_expansion.png)

##### Pesos

Pero sin duda lo más difícil de controlar de GridBagLayout son los **pesos**. Los pesos son las propiedades de GridBagConstraints **weigthx** y **weighty**. Su valor es relativo. Es decir si a un componente le asignamos 0.5 y a otro 1.0, esto significa que el segundo es el doble de grande. El valor 0, significa que se mantendrá como estaba originalmente.

Los pesos se utilizan para para **determinar cómo distribuir el espacio** entre columnas (weightx) y filas (weighty); esto es importante para especificar el comportamiento durante el redimensionado. A menos que se especifique un valor distinto de cero para weightx o weighty, todos los componente se situarán juntos en el centro de su contenedor. Esto es así porque cuando el peso es 0,0 (el valor por defecto) el GidBagLayout pone todo el espacio extra entre las celdas y los bordes del contenedor.

Generalmente, los pesos se especifican con 0.0 y 1.0 como los extremos, con números entre ellos si son necesarios. Los números mayores indican que la fila o columna del componente deberían obtener más espacio. Para cada columna, su peso está relacionado con el mayor weightx especificado para un componente dentro de esa columna (donde cada componete que ocupa varias columnas es dividido de alguna forma entre el número de columnas que ocupa). Lo mismo ocurre con las filas para el mayor valor especificado en weighty.

#### ¿Y trabajar sin layout?

La **ubicación absoluta de componentes** es una forma desaconsejada de trabajar, pero lo cierto es que permite una colocación libre y rápida de los elementos ajustándolos al píxel. Consiste en indicar null como valor para el método setLayout() del contenedor en el que deseamos colocar nuestros componentes. Es decir, no utilizar ningún administrador de diseño (layout)

Tras esa acción, los componentes a colocar deberán indicar su posición y tamaño antes de añadirse al contenedor. Si no se desea calcular el tamaño, el método de la clase Component getPreferredSize() devuelve el tamaño predeterminado que se calculará automáticamente en función de su contenido.

La ubicación absoluta puede utilizarse solo en ventanas pequeñas, que no vayan a cambiar de tamaño ni tengan demasiados componentes.

Por ejemplo:

```java
public class pruebaLayoutAbsoluto {
   public static void main(String args[]){
      JButton boton=new JButton("Absoluto");
      JFrame v=new JFrame();
      v.setLocation(50,50);
      v.setSize(400,300);
      v.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
      v.getContentPane().setLayout(null);
      boton.setLocation(230,90);
      boton.setSize(100, 80);
      v.getContentPane().add(boton);
      v.setVisible(true);
   }
}
```

El resultado será:

![¿Y trabajar sin layout?](../../assets/images/06_swing_sin_layout.png)

#### Look and feel

Una de las principales mejoras de Swing fue el administrador de apariencia, conocido como **UIManager,** para el cual se creó la clase con el mismo nombre (integrada en javax.swing). Esta clase permite cambiar la apariencia y la experiencia del usuario (lo que los anglosajones, con su proverbial capacidad de síntesis, llaman *look and feel*) según varios esquemas preestablecidos.

La idea es que la aplicación Java se integre perfectamente en el entorno en el que se está ejecutando. Es decir, que si la ejecutamos en Windows, *parezca* una aplicación escrita para Windows; pero que, si nos vamos a un Linux, parezca una aplicación Gnome.

Existen varios esquemas predefinidos en UIManager, como  Metal (que es el que funciona por defecto), Motif (parecida a la estética del X-Windows de Solaris y otros Unix), Windows (parecida a la estética Windows), Mac (para MacOS) o GTK (para los GNU/Linux basados con escritorio Gnome)

Por ejemplo, si queremos establecer el look and feel de Motif (Solaris), usaríamos este código:

```java
try {
   UIManager.setLookAndFeel("com.sun.java.swing.plaf.modif.MotifLookAndFeel");
}
catch (Exception e) { e.printStackTrace(); }
```

Aunque, en general, no querremos darle a nuestra aplicación un aspecto predefinido, sino que adquiera el look and feel propio del sistema donde se ejecuta. Para ello, tendremos que detectar el sistema en el que estamos. Esto se hace con el método getSystemLookAndFeelClassName(). Lo vemos en este ejemplo:

```java
try {
   UIManager.setLookAndFeel(UIManager.getSystemLookAndFeelClassName());
}
catch (Exception e) { e.printStackTrace(); }
```

En la siguiente tabla mostramos algunos de los L&F existentes:

| **Nombre del L&F** | **Plataforma** | **Valor devuelto por getSystemLookAndFeelClassName()** |
|---|---|---|
| `Metal` | `Multi`<br>`-plataforma` | `javax.swing.plaf.metal.MetalLookAndFeel` |
| `Windows` | `Windows` | `javax.swing.plaf.windows.WindowsLookAndFeel` |
| `Motif` | `Solaris y otros unix con X-Window` | `javax.swing.plaf.motif.MotifLookAndFeel` |
| `Mac` | `MacOS` | `javax.swing.plaf.mac.MacLookAndFeel` |
| `GTK` | `GNU/Linux` | `javax.swing.plaf.gtk.GTKLookAndFeel` |

### 6.1.6. Eventos

En términos de Java, un **evento** es un objeto que es lanzado por un objeto y enviado a otro objeto llamado escuchador (listener). Un evento se lanza (o se dispara, *fire*) cuando ocurre una determinada situación (un clic de ratón, una pulsación de tecla, y cosas por el estilo)

La programación de eventos es una de las bases de Java y permite mecanismos de diseño de programas orientados a las acciones del usuario. Es decir, son las acciones del usuario las que desencadenan mensajes entre los objetos, y el flujo del código del programa se desvía en función del evento producido, alterando la ejecución normal. Los programas con interfaz gráfica, así, no se ejecutan siguiendo un flujo preprogramado, sino que actúan "a trompicones", en función de las acciones del usuario.

Hay multitud de tipos de eventos, y más adelante mostraremos una lista de los eventos más habituales. En su captura hay que tener en cuenta que hay tres objetos implicados:

* **El objeto fuente**. Que es el objeto que lanza los eventos. Dependiendo del tipo de objeto que sea, puede lanzar unos métodos u otros. Por ejemplo un objeto de tipo JLabel (etiqueta) puede lanzar eventos de ratón (MouseEvent) pero no de teclado (KeyEvent), porque no se puede escribir texto dentro de una etiqueta. El hecho de que dispare esos eventos no significa que el programa tenga que, necesariamente, realizar una acción asociada a ese evento. Sólo se ejecuta una acción si hay un objeto escuchando.
* **El objeto escuchador u oyente (listener)**. Se trata del objeto que recibe el evento producido. Es el objeto que captura el evento y ejecuta el código correspondiente. Para ello debe implementar una interfaz relacionada con el tipo de evento que captura. Esa interfaz obligará a implementar uno o más métodos cuyo código es el que se ejecuta cuando se dispare el evento.
* **El objeto de evento**. Se trata del objeto que es enviado desde el *objeto fuente* al *escuchador*. Según el tipo de evento que se haya producido se ejecutará uno u otro método en el escuchador.

#### Escuchadores de eventos

Cada tipo de evento tiene asociado un interfaz para manejar el evento. A esos interfaces se les llama **escuchadores** (***listeners***) ya que proporcionan métodos que están a la espera de que el evento se produzca. Cuando el evento es disparado por el objeto fuente al que se estaba escuchando, el método manejador del evento se dispara automáticamente.

Por ejemplo, el método actionPerformed() es el encargado de gestionar eventos del tipo ActionEvent (eventos de acción, que se producen, por ejemplo, al hacer clic en un botón). Este método está implementado en la interfaz ActionListener (implementa escuchadores de eventos de acción).

Cualquier clase que desee escuchar eventos (los suyos o los de otros objetos) debe implementar la interfaz (o interfaces) pensada para capturar los eventos del tipo deseado. Esta interfaz habilita a la clase para poder implementar métodos de gestión de ese tipo de eventos.

Por ejemplo: un objeto que quiera escuchar eventos del tipo ActionEvent, debe implementar la interfaz ActionListener. Esa interfaz obliga a definir el método ya comentado actionPerformed. El código de ese método será invocado automáticamente cuando el objeto fuente produzca un evento de acción. Es decir, hay tres actores fundamentales en el escuchador de eventos:

* El **objeto de evento** que se dispara cuando ocurre un suceso. Por ejemplo, para capturar el ratón sería MouseEvent.
* El **método** o métodos de captura del evento (que se lanza cuando el evento se produce). Pueden ser varios; por ejemplo, para la captura de eventos de tipo MouseEvent (evento de ratón) existen los métodos mouseReleased() (es invocado cuando se libera un botón del ratón), mousePressed() (es invocado cuando se pulsa un botón del ratón), mouseEntered() (es invocado cuando el cursor entra en el objeto) y mouseExited() (ocurre cuando el ratón sale del objeto).
* La **interfaz** que tiene que estar implementada en la clase que desea capturar ese evento. En este ejemplo sería MouseListener, que es la que obliga a la clase del escuchador a implementar los cuatro métodos de gestión comentados anteriormente.

Sin duda, el más complejo es este último, pero hay que entender que una interfaz lo único que consigue es dar a una clase la facultad de escuchar (Listen) eventos.

En la siguiente figura ilustramos gráficamente el proceso de gestión de eventos que hemos descrito.

![Escuchadores de eventos](../../assets/images/06_swing_esquema_eventos.png)

#### Fuentes de eventos

El objeto fuente permite que un objeto tenga capacidad de enviar eventos. Esto se consigue mediante un método que comienza por la palabra add seguida por el nombre de la interfaz que captura este tipo de eventos. Este método recibe como parámetro el objeto escuchador de los eventos.

Esto es más fácil de lo que parece. Para que un objeto fuente, sea escuchado, hay que indicar quién será el objeto que escuche (que obligadamente deberá implementar la interfaz relacionada con el evento a escuchar). Cualquier componente puede lanzar eventos, sólo hay que indicárselo, y eso es lo que hace el método add.

Por ejemplo:

```java
public class MiVentana extends JFrame implements ActionListener
{
   JButton boton1=new JButton(“Prueba”);

   //Constructor
   public MiVentana()
   {
      ...
      boton1.addActionListener(this); // El botón lanza eventos que son
                                      // capturados por la ventana
      ...
   }

   ...

   public void actionPerformed(ActionEvent e)
   {
      //Manejo del evento
   }
}
```

En el ejemplo anterior, se habilita al objeto boton1 para que lance eventos mediante el método addActionListener(). Este método requiere un objeto escuchador que, en este caso, será la propia ventana en la que está inserto el botón. Esta ventana tiene que implementar la interfaz ActionListener para poder escuchar eventos (de hecho el método addActionListener() sólo permite objetos de esta interfaz). Cuando se haga clic con el ratón se llamará al método actionPerformed de la ventana, que es el método de gestión del evento, es decir, lo que hay que hacer cuando se pulsa el botón.

Hay que señalar que una misma fuente puede tener varios objetos escuchando los eventos (si lanza varios métodos add). Si hay demasiados objetos escuchando eventos, se produce una excepción del tipo TooManyListenersException

Por este motivo existe un método **remove()** que sirve para que un oyente del objeto deje de escuchar los eventos.

```java
boton1.removeActionListener(this); // La ventana deja de escuchar
                                   // los eventos del botón
```

#### Objeto de evento

Ya se ha comentado que cuando se produce un evento **se crea un objeto llamado *objeto de evento***. Este objeto es pasado al objeto que está escuchando los eventos.

Todos los objetos de evento pertenecen a clases que derivan de **EventObject**. Esta clase representa un evento genérico y en la práctica sólo sirve para definir los **métodos** comunes a todos los eventos, que son:

* **Object getSource()**: Devuelve el objeto que lanzó el evento (es un método **muy importante**)
* **String toString()**: para mostrar información del evento.

#### Lanzar eventos propios

Se pueden **crear eventos propios y lanzarlos a cualquier objeto que esté preparado para capturar eventos**. Para ello basta crear el evento deseado indicando, al menos, en el constructor el objeto que capturará el evento y el identificador de evento.

El identificador es un entero que sirve para indicar el tipo de evento producido. En un evento MouseEvent habrá que indicar si es un evento de clic (MouseEvent.MOUSE\_CLICKED), de arrastre (MouseEvent.MOUSEDRAGGED,...).

Además según el tipo de evento se pueden requerir más valores (posición del cursor, etc.).

En general está técnica sirve para hacer pruebas, pero también se emplea para otros detalles. Por ejemplo:

```java
ventana v1=new ventana();
v1.setLocation(100,100);
v1.setSize(300,300);
v1.setVisible(true);
WindowEvent we=new WindowEvent(v1,WindowEvent.WINDOW_CLOSING);
v1.dispatchEvent(we);
```

Suponiendo que ventana sea una clase preparada para escuchar eventos de tipo WindowsEvent, se crea el objeto de evento we. El envío del evento se realiza con el método dispachEvent.

[^fn0]: Extraído de http://alvinalexander.com/
