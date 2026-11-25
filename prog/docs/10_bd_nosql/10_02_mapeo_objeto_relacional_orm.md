---
layout: page
title: 10.2. Mapeo Objeto-Relacional (ORM) con Hibernate/JPA
permalink: /acceso-bd-nosql/mapeo-objeto-relacional-orm/
nav_order: 2
has_children: true
parent: 10. Acceso a bases de datos NoSQL
grandparent: Programación
---

## 10.2. Mapeo Objeto-Relacional (ORM) con Hibernate/JPA
{: .no_toc }

- TOC
{:toc}

Vamos a dar el salto del “picar código SQL a mano” (algo que ya sabemos hacer con el patrón DAO y JDBC) a que el propio Java gestione la base de datos por nosotros. De eso se encarga el **Mapeo Objeto-Relacional (ORM)**.

### 10.2.1. Conceptos clave

Hasta ahora, hemos creado tablas a mano con SQL y escrito largas sentencias INSERT para guardar datos o aún más largas sentencias SELECT para consultarlos desde nuestros modelos DAO de Java. Si necesitábamos cambiar un atributo en una clase, había que cambiar el SQL en cinco sitios distintos, ¿verdad?

**JPA** (Java Persistence API) es un estándar de Java que nos dice: “Olvídate de las instrucciones SQL manuales; tú dime cómo es tu objeto y yo me encargo del SQL”. E **Hibernate** es la herramienta (el motor) que hace que eso ocurra de verdad.

(NOTA: JPA en la actualidad se llama **Jakarta**, que es una evolución del JPA original, aunque en muchos textos se sigue llamando “JPA” por costumbre).

Para trabajar con Hibernate/JPA, necesitamos entender tres piezas fundamentales que sustituyen a nuestra antigua conexión por JDBC:

* **Las entidades (Entity)**: Una entidad es una clase Java normal, pero marcada para que Hibernate sepa que sus datos deben guardarse en una tabla. Por ejemplo, si tienes la clase Alumno y la marcas como entidad, cada objeto de esa clase será una fila en la tabla alumnos.
* **El EntityManager**: Es el gestor de entidades. Sustituye a nuestro antiguo objeto AlumnoDAO o similares. Es el que tiene los métodos **persist()** para guardar, **find()** para buscar por ID o **remove()** para borrar.
* **El archivo persistence.xml**: Es el archivo de configuración. Se ubica en la carpeta src/main/resources/META-INF y en él le decimos a Java:
  * A qué base de datos nos conectamos (URL, usuario, password).
  * Qué motor usamos (en nuestro caso, Hibernate).
  * Otras configuraciones, como decidir si queremos que Java cree las tablas automáticamente por nosotros

### 10.2.2. Usar Hibernate con VS Code

Para las siguientes pruebas, necesitaremos compilar un proyecto Java con Hibernate.

Visual Studio Code, a día de hoy, no tiene un arquetipo “oficial” para crear proyectos Hibernate/JPA. Lo habitual es crear un **proyecto Maven** convencional (o Maven JavaFX, si vas a usar esta librería para interfaz gráfico) y añadir al **pom.xml** estas dependencias:

```xml
<dependencies>
    <!-- Hibernate -->
    <dependency>
        <groupId>org.hibernate.orm</groupId>
        <artifactId>hibernate-core</artifactId>
        <version>6.4.4.Final</version>
    </dependency>

    <!-- JPA (Jakarta) -->
    <dependency>
        <groupId>jakarta.persistence</groupId>
        <artifactId>jakarta.persistence-api</artifactId>
        <version>3.1.0</version>
    </dependency>

    <!-- Base de datos MySQL (podría ser cualquier otra) -->
    <dependency>
       <groupId>com.mysql</groupId>
       <artifactId>mysql-connector-j</artifactId>
       <version>8.3.0</version>
    </dependency>
</dependencies>
```

### 10.2.3. Etiquetar nuestras clases para convertirlas en entidades

Para que Java sepa que una clase es una **Entity** de JPA, usamos **anotaciones** (esas palabras que empiezan por @ encima de las clases y atributos). Estas son las más importantes en JPA:

**@Entity**: Se pone encima de la clase. Le dice a JPA: “Esta clase es una tabla”

**@Id**: Obligatoria. Define qué atributo ejerce de Primary Key en la base de datos.

**@GeneratedValue**: Se usa junto a @Id. Le dice a la base de datos que ella misma genere el número (el famoso AUTO\_INCREMENT de MySQL).

**@Column**: No es obligatoria, pero sirve para dar detalles. Por ejemplo, si quieres que en Java el atributo se llame nombreCompleto pero en la base de datos la columna se llama nom\_alumno.

Nota importante: Para que JPA funcione, tu clase DEBE tener un **constructor vacío** (sin parámetros) y todos los atributos deben tener **getters** y **setters**.

### 10.2.4. Modelar las relaciones 1:1, 1:N y N:N

Las entidades, como las tablas de la base de datos, suelen estar interreacionadas con cardinalidades 1:1, 1:N o N:N.

Para que Hibernate maneje adecuadamente esas relaciones, es decir, para que genere el SQL con los JOINs correctos cuando intentemos recuperar datos, tenemos que informarle de cómo son las relaciones al crear las entidades.

**RELACIÓN 1:1**

En relaciones 1:1, las dos entidades relacionadas tienen en teoría el mismo “peso” en la relación (no hay una entidad dominante). Nosotros, como programadores y según la semántica de la relación, decidiremos qué entidad es la dominante.

Por ejemplo, si tenemos una entidad Alumno y otra entidad Email con una relación 1:1 entre ellas, parece claro que la entidad Alumno es **propietaria** de esa relación y Email es la parte **inversa**. En tal caso, lo implementaríamos así en Hibernate:

```java
@Entity
public class Alumno {
   @OneToOne
   @JoinColumn(name = "email_id")   //  <-- Esta es la clave ajena
   private Email email;
   // Aquí iría el resto de la entidad Alumno
}

@Entity
public class Email {
   @OneToOne(mappedBy = "email") //  <-- mapped indica que la otra entidad “manda”
   private Alumno alumno;
   // Aquí iría el resto de la entidad Email
}
```

**RELACIÓN 1:N**

En las relaciones 1:N siempre “manda” la entidad del lado 1 (la que tiene la clave ajena en la base de datos).

Por ejemplo, si tenemos una entidad Alumno y otra entidad Curso con una relación 1:N entre ellas, siempre es la entidad Alumno la **propietaria** de la relación (su table contendrá un curso\_id como clave ajena). Curso es la parte **inversa**.

La implementación con Hibernate de las dos entidades sería así:

```java
@Entity
public class Alumno {
    @ManyToOne
    @JoinColumn(name="curso_id")  // <-- Clave ajena
    private Curso curso;
   // Aquí iría el resto de la entidad Alumno
}

@Entity
public class Curso {
   @OneToMany(mappedBy = "curso")//  <-- mapped indica que la otra entidad “manda”
   private List<Alumno> listaAlum;
   // Aquí iría el resto de la entidad Curso
}
```

**RELACIÓN N:N**

Las relaciones N:N, como ya sabrás, generan una tabla intermedia llamada **tabla pivote**.

A veces, se crea una entidad para esa tabla pivote (sobre todo cuando tiene mucha importancia en la aplicación o tiene muchos atributos adicionales) y sus conexiones con las tablas maestras se manejan como dos relaciones 1:N diferentes, pero lo habitual es que la tabla pivote no genere una entidad, sino que se indique en las entidades maestras.

En este caso, de nuevo, tenemos una relación “igual por los dos lados”, es decir, donde no hay de entrada una entidad propietaria y otra inversa. Es la semántica del problema la que nos dirá qué entidad es dominante en la relación, y así se lo diremos a Hibernate.

Por ejemplo, si tenemos una entidad Alumno con una relación N:N con otra entidad Asignatura, paredce razonable que sea el Alumno la entidad dominante. En tal caso, escribiríamos así las entidades de Hibernate:

```java
@Entity
public class Alumno {
    @ManyToMany
    @JoinTable(
        name = "alumno_asignatura", // <-- Nombre de la tabla pivote
        joinColumns = @JoinColumn(name = "alumno_id"),
        inverseJoinColumns = @JoinColumn(name = "asignatura_id")
    )
    private List<Asignatura> asignaturas;
   // Aquí iría el resto de la entidad Alumno

}

@Entity
public class Asignatura {
    @ManyToMany(mappedBy = "asignaturas")
    private List<Alumno> alumnos;
   // Aquí iría el resto de la entidad Asignatura
}
```

### 10.2.5. Ejemplo práctico con Hibernate/JPA

Imaginad que queremos guardar alumnos. Ya no vamos a crear la tabla con DBeaver o con Workbench, ni tampoco lanzando el SQL desde Java. Vamos a dejar que Java lo haga con Hibernate.

**Paso 1: Crear la Entidad Alumno**

```java
import jakarta.persistence.*;  // Recuerda: Jakarta es JPA (evolucionado)
@Entity
@Table(name = "estudiantes") // Opcional: para que la tabla se llame “estudiantes”
                                (si no, JPA supondrá que se llama "alumnos")
public class Alumno {

    @Id
    @GeneratedValue
    private Long id;

    @Column(nullable = false)
    private String nombre;   // No puede ser nulo

    @Column
    private String ciclo;    // Sí se permiten nulos

    // Constructor vacío (Obligatorio para JPA)
    public Alumno() {}

    // Getters y Setters para todos los campos (obligatorios también)
}
```

**Paso 2: El archivo persistence.xml**

En este archivo pondríamos los datos de conexión. Algo habitual en desarrollo es usar **H2**, una base de datos que vive en la memoria RAM y no necesita instalación, ideal para hacer pruebas rápidas. Por supuesto, en producción usaremos algo como MySQL, MariaDB o SQLite.

Es una buena idea pedirle a tu IA preferida que genere este archivo-plantilla para no volverte loco. Luego solo tienes que editarlo para adaptarlo a tu conexión.

Este es el aspecto de un archivo **persistence.xml**:

```xml
<persistence xmlns="https://jakarta.ee/xml/ns/persistence" version="3.0">
    <!-- Asignamos un identificador a esta unidad de persistencia -->
    <persistence-unit name="miUnidadPersistencia">
        <!-- Proveedor JPA -->
        <provider>org.hibernate.jpa.HibernatePersistenceProvider</provider>
        <!-- Clase entidad -->
        <class>com.ejemplo.Alumno</class>
        <properties>
            <!-- Configuración de la base de datos -->
            <property name="jakarta.persistence.jdbc.driver"
                      value="com.mysql.cj.jdbc.Driver"/>
            <property name="jakarta.persistence.jdbc.url"
                      value="jdbc:mysql://localhost:3306/mi_bd"/>
            <property name="jakarta.persistence.jdbc.user" value="root"/>
            <property name="jakarta.persistence.jdbc.password" value="1234"/>
            <!-- Configuración de Hibernate -->
            <property name="hibernate.dialect" value="org.hibernate.dialect.MySQLDialect"/>
            <!-- Qué hace con las tablas -->
            <property name="hibernate.hbm2ddl.auto" value="update"/>
            <!-- ¿Mostrar SQL en consola para depuración? -->
            <property name="hibernate.show_sql" value="true"/>
            <property name="hibernate.format_sql" value="true"/>
        </properties>
    </persistence-unit>
</persistence>
```

**Paso 3: Guardar el objeto**

Ahora, para guardar un alumno, solo tenemos que recurrir al **EntityManager** (que ya está programado por Hibernate). El Entity Manager tiene métodos para guardar, buscar, modificar y borrar entidades, da igual qué entidad sea. Hará la traducción de objetos Java a SQL sin que tú tengas que escribir nada de SQL:

```java
// 1. Preparamos una factoría (para crear entidades) y el EntityManager
// (“MiUnidadPersistencia” se ha definido en persistence.xml)
EntityManagerFactory emf = Persistence.createEntityManagerFactory("MiUnidadPersistencia");
EntityManager em = emf.createEntityManager();

// 2. Creamos el objeto Java
Alumno nuevoAlumno = new Alumno();
nuevoAlumno.setNombre("Pepito");
nuevoAlumno.setCiclo("1º DAW");

// 3. Abrimos la transacción y guardamos usando en EntityManager
em.getTransaction().begin();
em.persist(nuevoAlumno); // Aquí JPA genera el INSERT automáticamente
em.getTransaction().commit();

// 4. Cerramos todo
em.close();
emf.close();
```

¿Has visto que el EntityManager se crea a partir de otro objeto de tipo EntityManagerFactory? Esto, que puede parecer un engorro, lo hace así JPA por **motivos de eficiencia**.

*IMPORTANTE: En EntityManagerFactory es un objeto pesado y costoso de crear, porque lee el persistence.xml, abre la conexión con la BD, analiza y cachea las Entities, etc. ¡Tu aplicación solo debería crear un EntityManagerFactory! A partir de él, puedes crear todos los EntityManager que necesites, porque estos son objetos mucho más livianos y fáciles de crear/destruir.*

### 10.2.6. Guardar, actualizar y eliminar

A través de un objeto EntityManager puedes ejecutar todas las operaciones típicas con la BD sin escribir SQL. Todo lo que hagas tendrá una repercusión inmediata sobre la tabla de alumnos (o sobre la tabla que especifiques). Estas son las operaciones más habituales:

***Guardar***

```java
public void guardarAlumno(Alumno alumno) {
    em.persist(alumno);
}
```

***Actualizar***

```java
public Alumno actualizarAlumno(Alumno alumno) {
    return em.merge(alumno);
}
```

***Eliminar***

```java
public void eliminarAlumno(Long id) {
    Alumno alumno = em.find(Alumno.class, id);
    if (alumno != null) {
        em.remove(alumno);
    }
}
```

### 10.2.7. Consultas de una tabla

La consulta por ID, que es la más habitual, se hace fácilmente con el método find(). Para consultas más complejas, se utiliza createQuery() con un lenguaje llamado JPQL (Java Persistence Query Language) , que es una especie de SQL simplificado.

Escapa al propósito de esta introducción a Hibernate explicar JPQL en detalle, pero lo utilizaremos para hacer consultas sencillas con la entidad Alumno:

***Consultar por ID***

```java
public Alumno buscarAlumno(Long id) {
    return em.find(Alumno.class, id);
}
```

***Consultar todos***

```java
public List<Alumno> obtenerTodos() {
    return em.createQuery("FROM Alumno", Alumno.class).getResultList();
}
```

***Consultar con un WHERE***

```java
public List<Alumno> buscarAlumnosPorNombre(String nombreBuscado) {
    return em.createQuery("FROM Alumno a WHERE a.nombre = ", Alumno.class)
           .setParameter("nombre", nombreBuscado)
           .getResultList();
}
```

### 10.2.8. Consultas de varias tablas (JOINs): carga EAGER vs LAZY

Si necesitas cruzar tablas entre sí con JOIN, antes debes haber creado las entities adecuadamente para informar a Hibernate de cuáles son esas relaciones.

Este tipo de consultas siempre recurren a JPQL, pero no necesitas hacer explícitos los campos del JOIN. Aquí un ejemplo:

```java
public List<Alumno> buscarAlumnosConCurso() {
    return em.createQuery(
        "SELECT a FROM Alumno a JOIN FETCH a.curso",
        Alumno.class
    ).getResultList();
}
```

Si, por lo que fuera, no hubiéramos especificado la relación en las entities, siempre puedes hacerla explícito al hacer JOIN añadiendo un WHERE (aunque no es lo habitual):

```java
public List<Alumno> buscarAlumnosPorCurso(String nombreCurso) {
    return em.createQuery(
        "SELECT a FROM Alumno a INNER JOIN a.curso c WHERE c.nombre = :nombre",
        Alumno.class
    )
    .setParameter("nombre", nombreCurso)
    .getResultList();
}
```

***Carga EAGER vs carga LAZY***

Hibernate trata los JOINs de dos formas diferentes:

* **Carga EAGER**: al consultar una entidad, Hibernate se trae todos sus datos asociados desde otras tablas automáticamente. Por ejemplo, al consultar un Alumno se traería también todos sus cursos.
* **Carga LAZY**: al consultar una entidad, solo cargaría los datos de esa entidad. Los datos procedentes de otras tablas solo los consultaría cuando nuestro código los reclame.

EAGER es más simple, pero se puede traer muchos datos innecesarios y hacer consultas gigantescas sin que nos demos cuenta. LAZY es más eficiente, pero si lo usas dentro de un bucle puede lanzar muchas consultas diferentes y al final tardar más que EAGER.

Por defecto, las relaciones @ManyToOne y @OneToOne son EAGER y las @OneToMany y @ManyToMany son LAZY. Estos valores se pueden cambiar al declarar las entities o al hacer consultas individuales.

***Ejecutar SQL real***

En alguna ocasión (como con consultas muy, muy complejas, o si necesitas optimizar mucho una consulta) puede que te resulte necesario ejecutar código SQL convencional. No es lo más recomendable con Hibernate, pero, si alguna vez te hace falta, siempre puedes hacerlo así:

```java
public List<Alumno> buscarPorNombreSQL(String nombre) {
    return em.createNativeQuery(
        "SELECT * FROM alumno WHERE nombre = :nombre",
        Alumno.class
    )
    .setParameter("nombre", nombre)
    .getResultList();
}
```

Esto es SQL real, no JPQL.

### 10.2.9. Ejemplo completo

Hemos ido viendo fragmentos de código Hibernate/JPA usando una entidad Alumno (para una tabla “alumnos”). Te dejo a continuación el código completo para implementar un CRUD para esta entidad con un interfaz de usuario en modo texto.

**La estructura del proyecto** sería esta:

```text
src/
 ├── main/
 │   ├── java/
 │   │    └── com/ejemplo/
 │   │         ├── Alumno.java   --> Entidad Alumno
 │   │         ├── JPAUtil.java  --> Singleton para crear un solo EntityManagerFactory
 │   │         └── Main.java     --> CRUD de alumnos en modo texto
 │   └── resources/
 │         └── META-INF/
 │              └── persistence.xml  --> Configuración de la unidad de persistencia
```

**Entidad Alumno (Alumno.java)**

```java
package com.ejemplo;

import jakarta.persistence.*;

@Entity
public class Alumno {

    @Id
    @GeneratedValue
    private Long id;

    @Column(nullable = false)
    private String nombre;

    @Column
    private String ciclo;

    public Alumno() {}

    public Long getId() { return id; }

    public String getNombre() { return nombre; }
    public void setNombre(String nombre) { this.nombre = nombre; }

    public String getCiclo() { return ciclo; }
    public void setCiclo(String ciclo) { this.ciclo = ciclo; }

    @Override
    public String toString() {
        return "Alumno{id=" + id + ", nombre='" + nombre + "', ciclo='" + ciclo + "'}";
    }
}
```

**persistence.xml**

```xml
<persistence xmlns="https://jakarta.ee/xml/ns/persistence" version="3.0">
    <persistence-unit name="MiUnidadPersistencia">

        <provider>org.hibernate.jpa.HibernatePersistenceProvider</provider>

        <class>com.ejemplo.Alumno</class>

        <properties>
            <!-- Base de datos H2 en memoria -->
            <property name="jakarta.persistence.jdbc.driver" value="org.h2.Driver"/>
            <property name="jakarta.persistence.jdbc.url" value="jdbc:h2:mem:test"/>
            <property name="jakarta.persistence.jdbc.user" value="sa"/>
            <property name="jakarta.persistence.jdbc.password" value=""/>

            <!-- Hibernate -->
            <property name="hibernate.dialect" value="org.hibernate.dialect.H2Dialect"/>
            <property name="hibernate.hbm2ddl.auto" value="update"/>
            <property name="hibernate.show_sql" value="true"/>
        </properties>

    </persistence-unit>
</persistence>
```

**JPAUtil.java (**no obligatorio pero sí recomendable)

Aquí implementaremos un patrón Singleton para asegurarnos de crear un solo EntityManagerFactory.

Recuerda que EntityManagerFactory es un objeto pesado y costoso de crear y que tu aplicación solo debería usar uno compartido por toda la aplicación.

```java
package com.ejemplo;

import jakarta.persistence.*;

public class JPAUtil {

    private static final EntityManagerFactory emf =
            Persistence.createEntityManagerFactory("MiUnidadPersistencia");

    public static EntityManager getEntityManager() {
        return emf.createEntityManager();
    }

    public static void close() {
        emf.close();
    }
}
```

**Main.java** (CRUD completo por consola)

```java
package com.ejemplo;

import jakarta.persistence.*;
import java.util.List;
import java.util.Scanner;

public class Main {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        EntityManager em = JPAUtil.getEntityManager();

        int opcion;

        do {
            System.out.println("CRUD DE ALUMNOS - Ejemplo Hibernate/JPA");
            System.out.println("1. Crear alumno");
            System.out.println("2. Listar alumnos");
            System.out.println("3. Buscar alumno por ID");
            System.out.println("4. Actualizar alumno");
            System.out.println("5. Eliminar alumno");
            System.out.println("0. Salir");
            opcion = sc.nextInt();
            sc.nextLine();

            switch (opcion) {

                case 1:
                    System.out.print("Nombre: ");
                    String nombre = sc.nextLine();

                    System.out.print("Ciclo: ");
                    String ciclo = sc.nextLine();

                    Alumno a = new Alumno();
                    a.setNombre(nombre);
                    a.setCiclo(ciclo);

                    em.getTransaction().begin();
                    em.persist(a);
                    em.getTransaction().commit();

                    System.out.println("Alumno creado: " + a);
                    break;

                case 2:
                    List<Alumno> lista = em.createQuery("FROM Alumno", Alumno.class).getResultList();
                    for (Alumno a : lista) {
                        System.out.println(a);
                    }
                    break;

                case 3:
                    System.out.print("ID: ");
                    Long idBuscar = sc.nextLong();

                    Alumno alumnnoEncontrado = em.find(Alumno.class, idBuscar);
                    if (alumnnoEncontrado != null)
                       System.out.println(alumnnoEncontrado)
                    else
                       System.out.println("No encontrado");
                    break;

                case 4:
                    System.out.print("ID a actualizar: ");
                    Long idUpdate = sc.nextLong();
                    sc.nextLine();

                    Alumno alumnoUpdate = em.find(Alumno.class, idUpdate);

                    if (alumnoUpdate != null) {
                        System.out.print("Nuevo nombre: ");
                        alumnoUpdate.setNombre(sc.nextLine());

                        System.out.print("Nuevo ciclo: ");
                        alumnoUpdate.setCiclo(sc.nextLine());

                        em.getTransaction().begin();
                        em.merge(alumnoUpdate);
                        em.getTransaction().commit();

                        System.out.println("Actualizado: " + alumnoUpdate);
                    } else {
                        System.out.println("No existe");
                    }
                    break;

                case 5:
                    System.out.print("ID a eliminar: ");
                    Long idDelete = sc.nextLong();

                    Alumno alumnoDelete = em.find(Alumno.class, idDelete);

                    if (alumnoDelete != null) {
                        em.getTransaction().begin();
                        em.remove(alumnoDelete);
                        em.getTransaction().commit();

                        System.out.println("Eliminado");
                    } else {
                        System.out.println("No existe");
                    }
                    break;
            }

        } while (opcion != 0);

        em.close();
        JPAUtil.close();
        sc.close();
    }
}
```

### 10.2.10. ¿Por qué Hibernate/JPA es mejor que el DAO tradicional?

Hay varias razones de peso por las que usar Hibernate es mejor que el DAO tradicional:

* **Refactorización**: Si mañana cambias el nombre de un atributo en Java, JPA actualiza el esquema de la base de datos por ti.
* **Independencia del motor**: Si hoy usas MySQL y mañana la empresa te pide cambiar a Oracle o PostgreSQL, solo cambias una línea en el persistence.xml. Tu código Java no cambia ni una coma.
* **Productividad**: Como habéis visto, pasar de un objeto a un registro en la base de datos es ahora cuestión de una sola línea: em.persist(objeto).
