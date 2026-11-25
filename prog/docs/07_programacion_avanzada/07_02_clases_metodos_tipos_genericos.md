---
layout: page
title: 7.2. Clases y métodos con tipos genéricos
permalink: /programacion-avanzada/clases-metodos-tipos-genericos/
nav_order: 2
has_children: true
parent: 7. Programación avanzada
grandparent: Programación
---

## 7.2. Clases y métodos con tipos genéricos
{: .no_toc }

- TOC
{:toc}

En Java, se pueden definir clases (y también interfaces) con tipos genéricos, es decir, clases que son capaces de **trabajar con diversos tipos de datos**.

Los tipos genéricos se indican con los símbolos "\<" y ">". Por ejemplo:

```java
public class Ejemplo<T> {
    private T valor;


    public Ejemplo(T valor) {
        this.valor = valor;
    }


    public T getValor() {
        return valor;
    }


    public void setValor(T valor) {
        this.valor = valor;
    }
}
```

La clase `Ejemplo` implementa un constructor, un getter y un setter, y contiene un atributo *private* llamado *valor*. ¿Te has fijado en el tipo de datos de *valor*? ¡Exacto! No tiene ningún tipo de datos conocido, sino que lo hemos declarado como *tipo T*.

Ahora fíjate en la declaración de la clase: `public class Ejemplo<T>`. Esa "T" entre los símbolos "\<" y ">" indica que esta clase utilizará un tipo genérico, que llamaremos T, y que puede ser sustituido por cualquier otro tipo de datos real en el momento de instanciar un objeto de tipo `Ejemplo`. Esto se haría así:

```java
Ejemplo<Integer> e1 = new Ejemplo<>(10);
Ejemplo<String> e2 = new Ejemplo<>("Hola");
```

En las dos líneas anteriores hemos creado dos objetos de tipo `Ejemplo`, pero el primero sustituye la `T` por `Integer` y el segundo por `String`. Es decir, el primero trabajará con enteros y el segundo con cadenas. ¡Y eso que son la misma clase!

Observa, además, que el valor que pasamos como parámetro en el constructor coincide con el del tipo con el que hemos construido la clase. Si no, provocaríamos un error de ejecución. Fíjate también en que, para los tipos primitivos, tenemos que usar su *wrapper* (`Integer` en lugar de `int`) para este tipo de construcciones.

Ya has estado usando tipos genéricos, aunque sin saber lo que eran, en algunas clases típicas del API de Java. Por ejemplo, `ArrayList`. ¿No es verdad que has visto estas declaraciones a veces?

```java
ArrayList<Integer> a1 = new ArrayList<>();
ArrayList<String> a2 = new ArrayList<>();
```

Ahí lo tienes: dos `ArrayList`, solo que uno construido con enteros y otro con cadenas, exactamente igual que nuestra clase de ejemplo.

Los tipos genéricos se pueden usar en otros contextos, como en la declaración de interfaces o incluso de métodos. Fíjate en este último caso:

```java
public static <T> void imprimir(T valor) {
    System.out.println(valor);
}
```

Aquí estamos definiendo un método llamado imprimir() que va a usar un tipo genérico que hemos denominado, de nuevo, T. Por eso aparece "\<T>" entre *static* y *void*. A partir de ahí, podemos usar la letra T como sustituto de un tipo cualquiera en el código del método.

Para invocar al método, basta con poner cualquier variable como parámetro actual, y la T tomará el tipo de datos de esa variable. Por ejemplo, si llamamos al método imprimir() así:

```java
imprimir("Hola");   // T = String
imprimir(10);       // T = Integer
```

...tenemos que, en la primera llamada, el tipo T se convertirá automáticamente en String, puesto que el dato que hemos pasado como parámetro es un String; mientras que, en la segunda llamada, el tipo T será Integer.

Veamos otro ejemplo más ilustrativo. Para empezar, definimos la jerarquía de clases:

```java
class Ordenador {
    private String nombre;
    public Ordenador(String nombre) { this.nombre = nombre; }
    public String getNombre() { return nombre; }
    @Override
    public String toString() { return "Ordenador: " + nombre; }
}

class Portatil extends Ordenador {
    private double peso;
    public Portatil(String nombre, double peso) {
        super(nombre);
        this.peso = peso;
    }
    @Override
    public String toString() {
        return "Portatil: " + getNombre() + " (Peso: " + peso + ")";
    }
}

class Sobremesa extends Ordenador {
    private String placaBase;
    public Sobremesa(String nombre, String placaBase) {
        super(nombre);
        this.placaBase = placaBase;
    }
    @Override
    public String toString() {
        return "Sobremesa: " + getNombre() + " (Placa base: " + placaBase + ")";
    }
}
```

Ahora definimos una clase `Almacen` para cualquier elemento que queramos introducir. Es decir, una clase genérica:

```java
class Almacen<T> {
    private T objeto;

    public void guardar(T objeto) { this.objeto = objeto; }
    public T recuperar() { return objeto; }
}

public class Main {
    public static void main(String[] args) {
        // Uso de la clase genérica con Portatil
        Almacen<Portatil> almacenPortatil = new Almacen<>();
        almacenPortatil.guardar(new Portatil("MSI Cyborg 17", 2.5));

        // No es necesario casting, el compilador sabe que es un Portatil
        Portatil e = almacenPortatil.recuperar();
        System.out.println(e);

        // Uso de la clase genérica con Sobremesa
        Almacen<Sobremesa> almacenSobremesa = new Almacen<>();
        almacenSobremesa.guardar(
            new Sobremesa("PcCom Ready", "ASUS PRIME B550M-A/CSM"));
        System.out.println(almacenSobremesa.recuperar());

        // Esto aporta algo de seguridad:
        // almacenPortatil.guardar(new Ordenador("Asus ExpertCenter P500"));
        // El almacén de portátiles no admite cualquier Ordenador, sólo portátiles
    }
}
```

### 7.2.1. Restricciones

En el ejemplo anterior, el `Ejemplo<T>` podía guardar absolutamente cualquier cosa (un `String`, un `Integer` o incluso una clase tan disparatada e inusual como `Persona`...).

Pero en muchos de nuestros desarrollos hemos de acotar esos tipos de datos, ya que no podremos realizar operaciones concretas con culturizar de ellos. Por ejemplo, si queremos una clase que solo acepte objetos de tipo `Persona` o de sus subclases `Empleado` y `Cliente` para poder usar sus métodos (como, por ejemplo, `getNombre()`), tenemos que decirle a esa clase genérica que no puede aceptar cualquier tipo de dato.

Aquí es donde entras las **restricciones** (***bounds*** para los amigos angloparlantes):

* **Tipos restringidos**, como es el caso que vamos a ver a continuación para el ejemplo que estamos explicando en el párrafo anterior.

Se utiliza al definir el genérico de una clase para obligar a aceptar clases de una jerarquía concreta para poder usar sus métodos comunes en todos ellos. Por ejemplo, el consabido `getNombre()` que está presente en `Persona` y, por herencia, en sus subclases `Empleado` y `Cliente`.

* El **comodín con límite superior**, también conocido como **comodín de salida**, usado generalmente para indicar que un parámetro pueda ser leído como cualquier subclase (`Empleado` o `Cliente`) y tratado como su superclase (`Persona`).
* **Genéricos aplicados a interfaces**, para definir un comportamiento común (como un `Validador<T>`) que se implemente de forma distinta para cada clase (de una forma para `Empleado` y de otra diferente para `Cliente`).

#### Tipos restringidos

Hasta ahora, cuando usábamos `<T>`, esa `T` podía ser cualquier cosa: un `String`, un `Integer` o una `Persona`. El problema es que al admitir cualquier cosa, no podemos usar métodos específicos de esas clases dentro de la clase genérica. Por ejemplo, si intentamos hacer `T.getNombre()`, Java no sabe si `T` tiene ese método, porque `T` podría ser un número `String`, un `Integer` o vaya usted a saber.

Aquí es donde entran en juego los **tipos restringidos** (*bounded type parameters*). Para restringir qué clases aceptamos y cuáles no usamos la palabra clave `extends`. Así, al declarar `<T extends Persona>`, le estamos diciendo a Java que `T` puede ser cualquier tipo, **siempre y cuando sea una** `Persona` **o herede de ella**.

De esta forma podemos usar todos los métodos de `Persona` dentro de tu clase genérica, además de aplicar un filtro de seguridad, evitando que alguien intente usar nuestra clase genérica con tipos que no tienen sentido (como por ejemplo, una `Empresa<Double>)`.

Veámoslo con este ejemplo, empezando por establecer la jerarquía de clases:

```java
class Persona {
    private String nombre;
    public Persona(String nombre) { this.nombre = nombre; }
    public String getNombre() { return nombre; }
    @Override
    public String toString() { return "Persona: " + nombre; }
}

class Empleado extends Persona {
    private String puesto;
    public Empleado(String nombre, String puesto) {
        super(nombre);
        this.puesto = puesto;
    }
    @Override
    public String toString() {
        return "Empleado: " + getNombre() + " (Puesto: " + puesto + ")";
    }
}

class Cliente extends Persona {
    private int idCliente;
    public Cliente(String nombre, int idCliente) {
        super(nombre);
        this.idCliente = idCliente;
    }
    @Override
    public String toString() {
        return "Cliente: " + getNombre() + " (ID: " + idCliente + ")";
    }
}
```

Supongamos que queremos una clase que gestione una oficina, un club, etc. y que admita solamente clientes o empleados (objetos que hereden de `Persona`):

```java
// Solo acepta tipos que sean una Persona o alguna de sus subclases:
// Empleado o Cliente
public class Registro<T extends Persona> {
    private List<T> sujetos;

    public Registro(List<T> sujetos) {
        this.sujetos = sujetos;
    }

    public Registro() {
        sujetos = new ArrayList<T>();
    }

    public void add(T sujeto) {
        if (sujeto != null) sujetos.add(sujeto);
    }

    /**
     * Gracias a 'extends Persona' podemos usar getNombre() en cualquier T
     * ya que T va a ser de tipo Persona, es decir, Persona, Empleado o
     * Cliente.
     */
    public void imprimirRegistro() {
        System.out.println("LISTA DEL REGISTRO DE PERSONAS");
        for(T sujeto : sujetos) {
           System.out.println(sujeto.getNombre());
        }
    }
}


// Probémoslo:
public class Main {
    public static void main(String[] args) {
        Registro<Persona> registro = new Registro<>();

        // Introducimos cualquier Persona (Cliente, Empleado o incluso Persona):
        registro.add(new Persona("Anselmo Persona Persona"));
        registro.add(new Empleado("Genara Persona Empleada", "Supervisora"));
        registro.add(new Cliente("Federico Persona Cliente", 334));

        registro.imprimirRegistro();
    }
}
```

E imprime por pantalla lo siguiente:

```text
LISTA DEL REGISTRO DE PERSONAS
Anselmo Persona Persona
Genara Persona Empleada
Federico Persona Cliente
```

#### Comodín con límite superior (de salida)

Veamos otro ejemplo con productos financieros. La jerarquía de clases sería la siguiente:

```java
abstract class ProductoFinanciero {
    private String titular;
    protected double saldo;

    public ProductoFinanciero(String titular, double saldo) {
        this.titular = titular;
        this.saldo = saldo;
    }

    // Cada producto hará el cálculo a su manera:
    public abstract double calcularInteres();

    public String getTitular() {
        return titular;
    }
}

class Cuenta extends ProductoFinanciero {
    public Cuenta(String titular, double saldo) { super(titular, saldo); }
    @Override
    public double calcularInteres() { return saldo * 0.01; } // 1% interés
}

class FondoInversion extends ProductoFinanciero {
    public FondoInversion(String titular, double saldo) { super(titular, saldo); }
    @Override
    public double calcularInteres() { return saldo * 0.05; } // 5% interés
}
```

Es importante tener claro que una `Cuenta` sea un `ProductoFinanciero`, una `List<Cuenta>` **no es una** `List<ProductoFinanciero>`. Esto se llama **invarianza** y suele generar confusión. Si intentamos pasar una lista de cuentas a un método que espera una lista de productos financieros, el compilador suele quejarse.

Aquí es donde entra el comodín de salida: `<? extends ProductoFinanciero>`, donde "`?`" es el comodín o *wildcard*.

Este comodín le dice a Java que acepta una lista de cualquier cosa que sea `ProductoFinanciero` o una de sus subclases. Se conoce como comodín **de salida** porque es muy útil cuando queremos sacar datos de una estructura.

Veamos esto con un ejemplo en el que vamos a implementar un procesador de auditoría. El banco nos ha pedido un método que sume el saldo total de cualquier grupo de productos, ya sean solo cuentas, solo depósitos o una mezcla.

```java
class Auditor {
    /**
     * Este método usa el comodín <? extends ProductoFinanciero>, que permite
     * recibir List<Cuenta>, List<Deposito>, List<FondoInversion>
     * o incluso List<ProductoFinanciero>.
     */
    public static double calcularSaldoTotal(
            List<? extends ProductoFinanciero> productos) {

        double total = 0;
        for (ProductoFinanciero p : productos) {
            // Podemos leer porque Java garantiza que cualquier elemento
            // de la lista es, como mínimo, un ProductoFinanciero.
            total += p.saldo;
        }
        return total;
    }
}
```

Probemoslo introduciendo listas de distintos productos financieros:

```java
public class Main {
    public static void main(String[] args) {
        List<Cuenta> listaCuentas = new ArrayList<>();
        listaCuentas.add(new Cuenta("Juan", 1000));
        listaCuentas.add(new Cuenta("Maria", 2000));

        List<FondoInversion> listaFondos = new ArrayList<>();
        listaFondos.add(new FondoInversion("Pedro", 5000));

        // El método admite cualquiera de las estructuras de datos:
        double saldoCuentas = Auditor.calcularSaldoTotal(listaCuentas);
        double saldoFondos = Auditor.calcularSaldoTotal(listaFondos);

        System.out.println("Total en cuentas: " + saldoCuentas + "€");
        System.out.println("Total en fondos: " + saldoFondos + "€");
    }
}
```

⚠️ Hay una **regla de oro** que debemos tener en cuenta **sobre** `<? extends T>`: podemos leer, pero **no podemos escribir**.

Si dentro del método `calcularSaldoTotal` intentamos hacer lo siguiente:

```java
productos.add(new Cuenta("Nuevo", 100)); // ERROR
```

Saldrá un error de compilación. Esto se debe a que cuando usamos `List<? extends ProductoFinanciero>`, el compilador interpreta que esa lista es de un **tipo específico pero desconocido** que hereda de `ProductoFinanciero`. Veámoslo más claramente en el siguiente escenario:

```java
List<Cuenta> misCuentas = new ArrayList<>();
// Llamamos a un método que usa el wildcard
metodoConWildcard(misCuentas);

public void metodoConWildcard(List<? extends ProductoFinanciero> lista) {
    // Java no puede permitir esto...
    lista.add(new FondoInversion("Inversión Arriesgada", 5000)); // ❌ ERROR
}
```

El método no sabe qué hay realmente en la lista. El parámetro `List<? extends ProductoFinanciero>` dice que puede recibir una `List<Cuenta>`, una `List<FondoInversion>` o una `List<Deposito>`, pero **no una lista de productos mezclados**. Si se permitiera, Java estaría rompiendo la integridad de la lista que se le ha pasado (`misCuentas`) y al volver al código principal e intentar leer `misCuentas`, nos encontraríamos con un `FondoInversion`... Esto provocaría una `ClassCastException` al intentar usarlo.

#### Genéricos aplicados a interfaces

En el mundo bancario hay acciones que se repiten para todos los productos, pero se ejecutan de forma **distinta**. Por ejemplo, todos los productos deben poder validarse (comprobar si el saldo es positivo, si el titular es correcto, etc.) o exportarse a un formato de informe.

Si creamos una **interfaz genérica**, definimos un **contrato estándar** que puede adaptarse a cualquier tipo de dato. Supongamos que necesitamos un sistema para validar si una operación financiera es legal o posible. Para ello definimos una interfaz `Validador<T>`.:

```java
interface Validador<T> {
    boolean esValido(T producto);
}

// En la validación para Cuentas, T se convierte en Cuenta
class ValidadorCuenta implements Validador<Cuenta> {
    @Override
    public boolean esValido(Cuenta c) {
        // Una cuenta es válida si tiene saldo positivo
        return c.saldo >= 0;
    }
}

// En la validación para Fondos, T se convierte en FondoInversion
class ValidadorFondo implements Validador<FondoInversion> {
    @Override
    public boolean esValido(FondoInversion f) {
        // Un fondo solo es válido si tiene más de 500€ (mínimo de inversión)
        return f.saldo >= 500;
    }
}
```

Si a estas alturas te ha pasado por la cabeza eso de “¿Para qué complicarse tanto la vida? ¿Por qué no usamos un Object, que es genérico, y ya está?”, resetea... Si la interfaz fuera `esValido(Object obj)`, dentro de `ValidadorCuenta` tendríamos que hacer un casting: `Cuenta c = (Cuenta) obj;`.

Esto es **peligroso** porque si alguien pasa por error un `FondoInversion` a ese método, el programa explotaría en tiempo de ejecución.

Con la **interfaz genérica**, el compilador **nos obliga a usar el tipo correcto**. ¡Así no te equivocarás nunca! Aunque decir eso en programación es arriesgarse demasiado...
