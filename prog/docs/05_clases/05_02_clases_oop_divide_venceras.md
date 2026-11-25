---
layout: page
title: "5.2. Las clases en OOP: divide y vencerás"
permalink: /clases/clases-oop-divide-venceras/
nav_order: 2
has_children: true
parent: 5. Clases
grandparent: Programación
---

## 5.2. Las clases en OOP: divide y vencerás
{: .no_toc }

- TOC
{:toc}

Las clases son las estructuras que permiten a los programadores hacer razonablemente efectiva la aspiración más deseada de los primeros programadores de los años 50: divide y vencerás.

Divide and Conquer, o DAC, consiste en dividir un problema complejo en subproblemas, y tratar cada subproblema del mismo modo, es decir, dividiéndolo a su vez en subproblemas. Así sucesivamente hasta que obtengamos problemas lo bastante sencillos como para escribir programas que los resuelvan. Si lo piensas un poco, es exactamente así como actuamos en el mundo real cuando un problema supera nuestra capacidad de resolución de una sola vez.

Sí, ya lo sé: sigues sin entender ni papa. Sigue leyendo un poco más y verás como se hace la luz.

### 5.2.1. Fregonas eléctricas

Imagina a un empresario autónomo que un día tiene la feliz idea de fabricar y vender, digamos, fregonas eléctricas. En realidad son fregonas normales a las que acopla un pequeño motor eléctrico en el garaje de su casa donde ha montado un taller artesanal.

El invento tiene éxito. Después de varios meses anunciándose por las redes sociales y otros barrios de internet, consigue vender unas cuantas unidades y ganar algo de dinero. Decide diversificar su negocio y empieza a fabricar escobas eléctricas, recogedores eléctricos, llaves eléctricas que abren solas las cerraduras y toda clase de artilugios absurdos electrificados.

Pronto el tipo no da a basto con los pedidos y tiene que contratar a varios ayudantes. El taller montado en su garaje se queda pequeño y se trasladan a una nave en un polígono industrial de los que adornan con su arquitectura de vanguardia las afueras de nuestras ciudades. La empresa crece, pasa de tres a trescientos trabajadores, hay un departamento de personal, otro de compras, otro de marketing y otro de I+D. El tipo que inventó todo esto ahora viste traje y corbata y trabaja en un despacho en la última planta de un edificio de oficinas elegante en el centro de la ciudad, aunque de vez en cuando le gusta seguir pasando por el taller a ver cómo lo hacen los chicos.

Llegados a este punto, es imposible que nuestro inventor tenga una idea completa de lo que pasa en su empresa. Son trescientos empleados, varios departamentos, tal vez varios talleres repartidos por el mundo (probablemente entre China y Bangladesh). El departamento comercial no sabe exactamente lo que ocurre dentro del departamento de I+D, ni el de I+D lo que ocurre en el de personal, aunque tengan reuniones periódicas.

Saben lo que cada departamento hace, pero no cómo lo hace.

Ni necesitan saberlo. *Y aquí está el meollo del asunto.*

Cuando algo se vuelve muy complejo, como esta empresa ficticia que fabricaba fregonas eléctricas, el cerebro humano se ve desbordado. La única forma de abordar estos problemas es dividiéndolos en partes (los departamentos) que se encarguen de resolver un trocito del problema (unos calculan las nóminas y buscan a nuevos trabajadores, otros investigan sobre nuevos productos, otros buscan formas de comprar materias primas más baratas y de mejor calidad...). Y cada parte no sabe exactamente cómo lo hacen los demás, ni les importa. Bastantes problemas tienen ellos con lo suyo.

Cada departamento, además, puede ser tan complejo que se tenga que subdividir. Por ejemplo, el departamento de personal puede dividirse en una sección de nóminas, que se encargue de pagar los salarios a los trabajadores y ajustar cuentas con Hacienda y la Seguridad Social, y otra de selección de personal, para buscar a nuevos candidatos a trabajadores. Ambas secciones, aunque trabajan juntas, están solo parcialmente relacionadas, y las personas que trabajan en una pueden tener una idea muy reducida de cómo funciona la otra. La cuestión es que las otras partes funcionan, y con eso basta. Todos cooperan para que la empresa en su conjunto funcione, como los engranajes de un reloj.

Bien, así lo intentan hacer también los programas orientados a objetos. Toma un problema muy complicado y no intentes resolverlo todo de golpe, por favor. Coge tu programa (la empresa fabricante de fregonas) y divídelo en clases (los departamentos), cada una de las cuales haga algunas de las cosas que se necesitan para la solución (fabricar fregonas y otros artilugios eléctricos). Y si esas clases son aún muy complejas, subdivídelas. No temas hacer cuantas subdivisiones necesites.

Las clases colaborarán entre ellas, desde luego. Se enviarán datos, resultados, informes, qué sé yo. Pero ninguna sabrá exactamente cómo funcionan las otras por dentro, ni les hará ninguna falta. Cada una hará su trabajo y producirá sus resultados, y todo ello se fundirá de algún modo para obtener la solución final. Probablemente otra clase (el dueño de la empresa, o el consejo de administración) se encargará de ello.

Existen infinidad de arquitecturas válidas para conseguir el mismo resultado. Pudiera existir un departamento comercial o estar unido al de compras. El departamento de personal podría dividirse en dos departamentos independientes en lugar de tener dos subsecciones. Puede existir un administrador único o un consejo de administración. Todas esas soluciones podrían funcionar y, en general, no es fácil decidir cuál es la solución óptima, si es que la hay.

Es posible que nuestra empresa necesite varios ejemplares de algún departamento. Por ejemplo, puedes tener un taller en China, otro en India y otro en Albacete. No importa. Diseña cómo debería ser un taller de fregonas eléctricas y luego cree tantos como necesite. Los planos del taller son las clases, y cada taller concreto es un objeto.

Las clases, como los talleres, tienen una serie de características que los describen: su ubicación, su tamaño, el número de trabajadores, y cosas así. *Esos son los atributos*. Y una serie de cosas que son capaces de hacer como respuesta a las peticiones de otras clases: fabricar mil fregonas más para el mercado asiático, por ejemplo. *Estos son los métodos*.

Así funciona la programación orientada a objetos. Acuérdate de las fregonas eléctricas, por favor, cuando estés diseñando tu próximo programa.

### 5.2.2. Pautas para el diseño de clases

Ya hemos estirado suficientemente nuestro ejemplo de las fregonas eléctricas. Volvamos al mundo real y digamos, más formalmente, que, en la programación orientada a objetos, las clases permiten a los programadores abstraer el problema a resolver, descomponiéndolo en partes más simples que ocultan los datos y la manera en la que estos se manejan para llegar a sus soluciones parciales.

Las clases suelen proporcionar métodos para acceder a parte de su información interna. Son los llamados *setters* y *getters*. Por ejemplo, si una clase tiene un atributo llamado “cantidad”, y éste debe poder consultarse o modificarse desde otras clases, no es conveniente que ese atributo sea público, sino que la clase debe proporcionar un método getCantidad() y otro setCantidad() para acceder al mismo.

```java
class Ejemplo {
   private int cantidad;

   public int getCantidad() {
      return cantidad;
   }

   public void setCantidad(int c) {
      cantidad = c;
   }
}
```

A parte de los getters y los setters, decidir qué clases son necesarias para resolver un problema, y qué métodos y atributos han de tener, no es tarea fácil. Esta es la labor que realizan los analistas de aplicaciones (los arquitectos) a los que nos referíamos en la introducción del capítulo.

Con las aplicaciones de tamaño pequeño o moderado, como las que puedes aspirar a desarrollar en las próximas semanas o meses, la labor de análisis y diseño se simplifica mucho, pero, aún así, verás que hay veces en las que no resulta trivial decidir qué clases necesita determinado programa. Por ese motivo, vamos a dar ahora una serie de pautas generales para identificar las clases de un sistema. Pero solo son eso, pautas. En modo alguno pueden aplicarse irreflexivamente a todos los sistemas, y el número de excepciones es infinito.

* Estudia bien la especificación de requisitos (el enunciado el problema, si se trata de un ejercicio). Las clases candidatas estarán nombradas en la especificación con sustantivos, tales como "estudiante", "profesor" o "asignatura".
* Los métodos suelen expresarse con verbos. Son las cosas que el sistema "hace" y, por lo tanto, se expresan como acciones. Por ejemplo, si la especificación dice que "el estudiante se matricula de una asignatura", probablemente la clase Estudiante debe tener un método matricular(). ¿O encajará mejor en la clase Asignatura? Estas son las preguntas que se hace continuamente el analista.
* Los atributos serán también, generalmente, sustantivos, pero sin entidad propia. Es decir, estarán siempre asociados a algo (su clase). El teléfono o la fecha de nacimiento de un estudiante no son clases, sino atributos de la clase Estudiante.

Este es un buen punto de partida. Para profundizar en esto, necesitarás estudiar ingeniería del software o forjarte una carrera profesional de muchos años y aprender de los que ya saben.

### 5.2.3. Niveles de acceso a los miembros de una clase

En Java huy varios niveles de acceso a los miembros de una clase, es decir, a los atributos y métodos de una clase:

* **Público** (*public*). Se puede acceder a ese miembro desde cualquier otra clase de la aplicación.
* **Privado** (*private*). No se puede acceder a ese miembro desde ninguna otra clase.
* **Protegido** (*protected*). No se puede acceder a ese miembro desde ninguna otra clase, excepto las que pertenezcan al mismo paquete y las subclases, que sí podrán.
* **No especificado**. Si no especificas el nivel de acceso, solo podrán acceder al miembro de la clase las clases del mismo paquete, pero no las subclases.

En este ejemplo, puedes observar cómo los atributos se declaran privados a la clase, mientras que el método getNombre() es público para que pueda ser usado desde otras clases:

```java
class Persona {
   private nombre, edad;
   public getNombre() {
      return nombre;
   }
}
```

Cada vez que se declara un miembro de clase (atributo o método), hay que indicar su nivel de acceso (private, public, protected). Como hemos visto, no especificar el nivel de acceso también es una forma de hacerlo.

El conjunto de miembros de una clase declarados como públicos y protegidos constituyen su **interfaz**, es decir, es la parte de muestran al resto de la aplicación. Cualquier modificación interna de la clase no debería afectar nunca a su interfaz, de manera que el funcionamiento del resto de la aplicación no se vea alterado porque tengamos que alterar una línea de código de una de las clases.

### 5.2.4. Niveles de acceso a una clase

También se puede controlar el nivel de acceso a una clase, declarando como pública o como privada la totalidad de la misma.

En el primer caso (clase pública) cualquier otra clase puede usarla, por ejemplo, para instanciar objetos.

```java
// Clase pública
public class unaClase {
   ...
}
```

En el segundo, solo podrán usarla otras clases de su propio paquete:

```java
// Clase privada al paquete
class unaClase {
   ...
}
```

Observa que no hemos usado la palabra “private” delante de class para declarar la clase privada. Las clases declaradas como “private class” son aún más privadas. Tanto, que solo pueden acceder a ellas las clases a las que pertenecen. Hablaremos de este galimatías más adelante, en el apartado dedicado a las clases anidadas.

### 5.2.5. Los objetos this y super

La palabra *this* es una palabra reservada de Java. Esto quiere decir que no puedes usarla como identificador de variable, constante, método o clase.

Y es una palabra reservada porque el objeto *this* hace referencia al propio objeto que está ejecutando el código. Es decir, si tenemos una clase naveEspacial e instanciamos cinco objetos de esa clase, tendremos en nuestro programa cinco naves espaciales, cada una con sus atributos y sus métodos. Pues bien, referirnos a *this* dentro del código de la clase es referirnos al objeto concreto, a una de las cinco naves espaciales.

El objeto this se puede emplear para acceder a los atributos y a los métodos del propio objeto, pero casi siempre se omite para ahorrar código. En cambio, algunas veces es necesario usarlo para evitar ambigüedades.

En el siguiente ejemplo verás como usamos *this* una vez sin obligación, solo porque somos así de chulos, y otra vez para resolver una de esas ambigüedades.

```java
class NaveEspacial {
   private int vidas;

   public int getVidas() {
      return this.vidas;  // Podíamos haber escrito return vidas
   }

   public int setVidas(int vidas) {
      // Aquí usamos this para distinguir el parámetro "vidas"
      // del atributo "vidas".
      this.vidas = vidas;
   }
}
```

El objeto *super* es parecido a *this*, pero no se refiere al objeto actual, sino a la superclase o clase madre del objeto. Veremos más sobre superclases, clases madre y herencia más adelante en este capítulo.

### 5.2.6. La clase Object

La clase Object es la raíz de la jerarquía de clases de Java.

Esto quiere decir que cualquier otra clase creada en Java siempre es una subclase de Object de algún modo. Y, por lo tanto, heredará los atributos y métodos de Object. Hablaremos más sobre herencia enseguida, pero es un concepto simple: cuando una clase es la hija de otra, hereda los atributos y métodos de su madre, como en la vida misma. Es decir, dispone de ellos sin necesidad de volver a escribirlos.

Pues bien, la clase Object, la madre de todas las clases de Java, dispone de varios métodos genéricos muy útiles y los pasa como herencia a todas sus subclases. *Es decir, a cualquier otra clase, incluyendo las tuyas*. Esos métodos son:

**clone(): para clonar o hacer una copia de un objeto.**

El método clone() hace lo que se llama una *copia superficial*, es decir, hace que los dos objetos, el original y el clonado, referencien a la misma zona de memoria. Así, los cambios en el estado del objeto clonado afectarán al original. Si deseamos un clonado completo, con zonas de memoria diferenciadas (lo que se llama un *copia en profundidad*), debemos sobreescribir el método clone(). La sobreescritura consiste en desechar el método clone() heredado para establecer uno propio mejor adaptado a la clase que estamos definiendo.

```java
nave1 = new NaveEspacial();
nave2 = (NaveEspacial) n1.clone();
```

**equals(): para comparar dos objetos**

El método equals() hace una comparación superficial, es decir, mira si los dos objetos comparten la misma zona de memoria. Para hacer una comparación en profundidad, mirando el estado del objeto, es necesario sobreescribir el método equals(). Es, por lo tanto, un caso parecido al de clone()

```java
nave1 = new NaveEspacial();
nave2 = (NaveEspacial) n1.clone();
if (nave1.equals(nave2))
   System.out.println("nave1 y nave2 son iguales según equals()");
```

**toString(): devuelve el nombre de la clase**

En el caso del objeto nave1 del ejemplo anterior, la llamada a nave1.toString() nos devolverá algo parecido a NaveEspacial@263ac5. Se trata del nombre de la clase y de la dirección de memoria (expresada en hexadecimal) donde el objeto está alojado.

En muchas ocasiones, es necesario sobreescribir el método toString() para que proporcione información algo más útil.

**finalize(): para borrar un objeto.**

Permite borrar definitivamente el objeto y liberar los recursos que ocupaba (generalmente, memoria). Es invocado automáticamente por el recolector de basura de la JVM y nosotros no tenemos que hacer nada con él. Véase el apartado sobre destructores más adelante en este capítulo para más información.

### 5.2.7. ¿De clase o de instancia?

#### Atributos de clase y variables globales

En Java no existen las variables globales, ese invento demoníaco con el que nos tientan algunos lenguajes de programación prometiéndonos resolver los problemas de forma fácil y cómoda y que acaban siendo como el bloque de hormigón que los gángsters de las películas ataban al pie de sus víctimas antes de darles una zambullida en las aguas heladas del lago Michigan.

Una variable global, por si alguien tiene curiosidad, es una variable disponible en todo el código de la aplicación. Como cualquiera puede modificar su valor, bastará con que la aplicación crezca lo suficiente para que alguien, antes o después, cometa un error y le asigne un valor incorrecto. Esto siempre sucede: es una certeza casi matemática. Y sucede porque los programadores somos humanos y, como tales, falibles. Y, como la variable es global y, por lo tanto, omnipresente, de pronto todo el programa se desmoronará ante nuestras narices.

Ahora, programador pringado, ponte a buscar el error. Tienes un millón de líneas de código y esa puñetera variable puede haber sido modificada de forma incorrecta en cualquiera de ellas. Multiplica este problema por N, siendo N el número de variables globales de tu programa, y luego deja caer tu cabeza inerme sobre el teclado.

Este es el motivo por el que las variables globales no deberían ser usadas nunca, jamás, bajo ninguna circunstancia. Aunque a veces parezcan una solución fácil solo lo son a corto plazo y al final te estallarán en la cara. Y todo, repito, todo lo que hagas con variables globales también lo puedes hacer sin ellas. Así que no hay más que hablar. Fin de la historia.

En Java no existen variables globales. Java es un lenguaje serio. Lo más parecido que encontrarás son los **atributos de clase** o atributos static, que de los dos modos pueden llamarse. Estos funcionan de la siguiente manera: lo declaras como static, y luego instancias un objeto de esa clase. El atributo static se crea, junto con todos los demás, y se quedan guardaditos dentro de la variable. Luego creas otro objeto de la misma clase, y viene lo raro: el atributo declarado como static no se crea, sino que se comparte con el objeto que ya existe. El resto de atributos y métodos sí se crean y se asignan al nuevo objeto, pero el static no, ése es compartido por todos los objetos de la misma clase.

¡Aviso de peligro! Los atributos static se parecen tanto, pero tanto, tanto, a las variables globales, que deberías tener una muy buena excusa para utilizarlos.

Los atributos normales, es decir, los no static, se denominan **atributos de instancia.**

Ahí va un ejemplo:

```java
public class NaveEspacial {
   private static int naves = 0;   // Atributo de clase
   private int vidas = 0;          // Atributo de instancia
   …
   NaveEspacial() {
      naves++;
      vidas++;
   }
   public getNaves() { return naves; }
   public getVidas() { return vidas; }
}
```

El atributo naves es static. Se trata de un contador de objetos, es decir, nos va a llevar la cuenta de cuántos objetos naveEspacial hemos creado. Se incrementará en uno cada vez que se cree una nave (ver constructor), y, como es compartido por todas las naves, irá acumulando el número de objetos creados.

El atributo vidas, en cambio, es normal. Se le llama atributo de instancia. Aunque también se incrementa en el constructor, será un atributo recién creado con el objeto y, por lo tanto, siempre valdrá 0.

Por lo tanto, si hacemos esto:

```java
naveEspacial nave1 = new NaveEspacial();
System.out.println("Nave 1: naves = " + nave1.getNaves() + ", vidas = " + nave1.getVidas());

naveEspacial nave2 = new NaveEspacial();
System.out.println("Nave 2: naves = " + nave2.getNaves() + ", vidas = " + nave2.getVidas());
```

...deberíamos obtener por pantalla esto:

```text
Nave1: naves = 1, vidas = 1
Nave2: naves = 2, vidas = 1
```

#### Métodos de clase

Del mismo modo que existen los atributos de clase y los atributos de instancia, nos encontraremos con los **métodos de clase** (métodos static) y los **métodos de instancia**.

Los métodos de instancia son los normales, los que hemos estado usando hasta ahora. Los métodos de clase o métodos static son compartidos por toda la clase, es decir, existen aunque no se haya instanciado ningún objeto de la clase.

Los métodos static tienen dos limitaciones bastante lógicas si piensas que pueden ejecutarse sin haber instanciado ningún objeto:

* No pueden acceder a this
* No pueden acceder a los miembros de instancia (es decir, solo pueden acceder a otros miembros static)

No hace falta que te pongamos ejemplos de métodos static en clases como naveEspacial o miNumero, porque ya has usado muchos, a lo mejor sin darte cuenta.

El caso más claro es main(), más conocido como "public static void main()", ¿o no te sale ya esa retahíla de forma automática? Tal vez la primera vez que lo escribiste te preguntaste qué demonios significaba. Ahora lo sabes: public, porque puede invocarse desde cualquier sitio (el IDE, la consola del sistema operativo...), void porque no devuelve valor alguno, y static porque puede ejecutarse sin instanciar un objeto de la clase que lo contiene. ¿Quién iba a instanciar el objeto, si el programa empieza precisamente por aquí?

Otros ejemplos son los métodos de la clase Math (técnicamente hablando, java.lang.Math). Habrás escrito a menudo Math.random(), y algunas veces menos Math.round() o Math.pow(). Pero Math no es un objeto, sino una clase. Puedes invocar los métodos random() o round() a través del nombre de la clase porque son métodos estáticos, y eso evita que tengas que crear un objeto de la clase Math antes de poder usarlos.

Como habrás deducido de todos estos ejemplos, para invocar un método estático no usaremos un objeto, sino el propio nombre de la clase seguido del nombre del método (como en Math.random())

Puede que te estés preguntando: ¿cuáles son mejores? ¿Los métodos de clase o los métodos de instancia? La respuesta es: ninguno es mejor que otro. Cada uno es para lo que es.

Los métodos de instancia son los más comunes. Son propios de cada objeto y acceden a las variables (atributos) del objeto, manipulándolas y alterando el objeto de forma controlada.

Los métodos de clase no pueden hacer eso, porque no pueden acceder a las variables del objeto (solo a las static, es decir, a las variables de clase, si las hay). Entonces, ¿para qué sirven? Muy sencillo: para aquellas clases que no tienen estado, es decir, que no tienen variables. En esas clases, no tiene sentido instanciar objetos porque todos van a ser idénticos unos a otros, al no tener estado interno.

Math es un ejemplo de clase de ese tipo: no guarda absolutamente nada en sus variables internas (de hecho, no las tiene). Se trata solo de una colección de métodos para hacer cálculos matemáticos. Los métodos reciben en sus parámetros todo lo necesario para realizar el cálculo, y devuelven el resultado. Fin de la historia. No hay que guardar nada en las variables del objeto. Por lo tanto, no construiremos objetos de tipo Math: todo se hará con métodos de clase (static).

Recuérdalo la próxima vez que te sorprendas diseñando una clase que no tenga variables. Probablemente los métodos de esa clase deberían ser static.

### 5.2.8. ¿Por valor o por referencia?

El paso de parámetros, o comunicación de datos del algoritmo invocante al método invocado, puede hacerse mediante dos métodos:

* **Paso de parámetros por valor**, que es la forma más sencilla pero no permite al método devolver resultados en los parámetros.
* **Paso de parámetros por referencia**, que es más complejo pero permite a los métodos devolver resultados en los parámetros.

Veamos cada método detenidamente.

#### Paso de parámetros por valor

Los métodos, como sabes, pueden tener una serie de parámetros en su declaración. Estos parámetros se denominan **parámetros formales**.

Por ejemplo, un método de una clase llamada miNumero que calcula la potencia de un número elevado a otro podría declararse como:

```java
public static double potencia(double base, double exponente) {
   return Math.pow(base, exponente);
}
```

En esta declaración de método, base y exponente son los parámetros formales.

Cuando el método es invocado, se le pasan entre paréntesis los valores de los parámetros. A éstos se les denomina **parámetros actuales**; por ejemplo:

```java
double a = 5.8;
double b = 3.0;
double c = miNumero.potencia(a,b);
```

En esta invocación del método potencia(), los parámetros actuales son a y b, es decir, 5.8 y 3.0

Al invocar un método, los parámetros actuales son asignados a los parámetros formales en el mismo orden en el que fueron escritos. Dentro del método, los parámetros se utilizan como variables convencionales. Así, en el ejemplo anterior, dentro del método potencia(), el parámetro base es, a todos los efectos, como una variable a la que se hubiera asignado el valor 5.8, mientras que exponente es como una variable a la que se hubiera asignado el valor 3.0

Cuando el subalgoritmo termina de ejecutarse, sus parámetros formales base y exponente dejan de existir, igual que las variables locales del método, y se devuelve el resultado, que se asigna, en nuestro ejemplo, a la variable c.

#### Paso de parámetros por referencia

En el paso de parámetros por referencia se produce **una ligadura entre el parámetro actual y el parámetro formal**, de modo que si el parámetro formal se modifica dentro del método, el parámetro actual, propio del método invocador, también será modificado.

En Java, el paso por referencia no existe. ¡Que quede claro! No te creas lo que dicen por ahí en webs de programación e incluso en algunos libros sesudos. En Java los argumentos se pasan por valor siempre. Peeeeeeero cuando el argumento es un objeto en lugar de un tipo primitivo, lo que se pasa por valor es su referencia, es decir, la posición que ocupa en memoria y, por lo tanto, podemos acceder a las tripas del objeto y modificar su contenido desde el método.

Como si lo hubiéramos pasado por referencia, vamos.

Míralo en este ejemplo:

```java
class Persona {
    private String nombre;

    public String getNombre() {
        return nombre;
    }

    public void setNombre(String nombre) {
        this.nombre = nombre;
    }
}

public class Test {
    public static void main(String[] args) {
        Persona p = new Persona(); // Creamos un objeto Persona
        p.setNombre("Diego");      // Le asignamos un nombre
        System.out.println("El nombre es:" + p.getNombre());
        cambiarNombre(p);          // Este método recibe el objeto p y le
                                   // cambia el nombre
        System.out.println("El nombre es:" + p.getNombre());
    }

    private static void cambiarNombre(Persona p) {
        p = new Persona();
        p.setNombre("Santiago");
        System.out.println("El nombre es:" + p.getNombre());
    }
}
```

La salida por pantalla de este programa será:

```text
El nombre es: Diego
El nombre es: Santiago
El nombre es: Diego
```

Esto ocurre porque en cambiarNombre() se ha creado un nuevo objeto persona y se ha asignado a p. Pero la variable p de main() no se ve afectada por esto, como sí se vería si estuviera pasada por referencia. Por lo tanto, el paso de parámetros en Java, incluso de objetos complejos, es por valor.

Si cambiamos el código del método cambiarNombre() y lo dejamos así:

```java
    private static void cambiarNombre(Persona p) {
        p.setNombre("Santiago");
        System.out.println("El nombre es:" + p.getNombre());
    }
```

Tendremos una salida diferente:

```text
El nombre es: Diego
El nombre es: Santiago
El nombre es: Santiago
```

Ahora el paso como parámetro del objeto p ha funcionado como si estuviese pasado por referencia, es decir, los cambios que se han hecho en el objeto dentro del método se han reflejado en el objeto original del método main(), ya que cambiarNombre() ha estado actuando sobre la misma región de memoria que main()

Resumiendo: el paso de parámetros en Java es siempre por valor pero al pasar objetos complejos se envía la dirección de memoria del mismo, por lo que, en la práctica, funciona como si fuera paso por referencia y los objetos pueden modificarse en el método que los recibe. Así que *parece* un paso de parámetros por referencia, y este es el motivo por el que muchos dicen que, en Java, los tipos primitivos se pasan por valor y los objetos y tipos complejos se pasan por referencia.

#### Diferencias entre los métodos de paso de parámetros

El paso por valor es unidireccional, es decir, sólo permite transmitir datos del algoritmo principal al método a través de los argumentos. El método, más adelante, podrá devolver datos a través de return, pero eso ya no tiene nada que ver con el paso de los parámetros.

El paso por referencia es bidireccional, es decir, permite que el algoritmo principal y el método intercambien información a través de los parámetros. Hay que tener mucho cuidado con esto porque aumenta el acoplamiento de los métodos. Es decir, si sucede algo incorrecto en uno, puede acabar afectando al funcionamiento del otro.
