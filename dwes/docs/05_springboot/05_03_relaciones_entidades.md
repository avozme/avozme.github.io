---
layout: page
title: 5.3 Relaciones entre entidades
permalink: /springboot/relaciones/
nav_order: 3
has_children: true
parent: 5 SSR y API REST con Spring Boot
grand_parent: Desarrollo Web en Entorno Servidor
---

## 5.3. Relaciones entre entidades
{: .no_toc }

- TOC
{:toc}

[Descargar presentación](https://www.dropbox.com/scl/fi/ll8ef65zeuod621l3y1dk/05_03_persistencia.pdf?rlkey=5gazknujh7k07mtf59sxb0f1g&st=xecomrge&dl=0){: .btn .btn-primary }



**Spring Data JPA** es la capa de Spring Boot para trabajar con un ORM (como Eloquent lo es de Laravel). Se apoya en **JPA** (la especificación estándar de Java para ORM) y en **Hibernate** (su implementación, usada por defecto), que debiste ver, aunque fuera por encima, en primer curso (si no es así, no te apures: se parece mucho a Eloquent).

Por tanto, Spring Data JPA se encarga de gestionar las relaciones entre tablas y mover los datos entre la base de datos real y los objetos (entities) de nuestra aplicación.

En esta sección vamos a resumir muy deprisa, sin entrar en detalles farragosos, cómo lo hace Spring Boot para **especificar las relaciones entre entidades**. Como todo en Spring Boot, se basa en el uso de las **anotaciones**.

### 5.3.1. Relaciones 1:1

En **relaciones 1:1**, las dos entidades relacionadas tienen en teoría el mismo “peso” en la relación (no hay una entidad dominante). Nosotros, como programadores y según la semántica de la relación, decidiremos **qué entidad es la dominante**.

Por ejemplo, si tenemos una entidad `Alumno` y otra entidad `Email` con una relación 1:1 entre ellas, parece claro que *la entidad `Email` es propietaria de esa relación y `Alumno` es la parte inversa*, puesto que un email no tiene sentido si no pertenece a un alumno pero un alumno sí puede existir sin email.

En tal caso, añadiríamos la clave ajena `alumno_id` a la tabla `emails` y lo implementaríamos así con Spring Boot:

```java
// ******** ENTIDAD ALUMNO ********
@Entity
public class Alumno {
   @OneToOne(mappedBy = "alumno") //  <-- mappedBy indica que la clave ajena está al otro lado
   private Email email;
   // Aquí iría el resto de la entidad Alumno
}

// ******** ENTIDAD EMAIL ********
@Entity
public class Email {
   @OneToOne
   @JoinColumn(name = "alumno_id")   //  <-- Esta es la clave ajena
   private Alumno alumno;
   // Aquí iría el resto de la entidad Email
}
```

### 5.3.2. Relaciones 1:N

En las **relaciones 1:N**, la clave ajena siempre está en **la entidad del lado N**.

Por ejemplo, si tenemos una entidad `Alumno` y otra entidad `Curso` con una relación 1:N entre ellas, siempre es la entidad `Alumno` la propietaria de la relación (su tabla contendrá un `curso_id` como clave ajena). `Curso` es la parte inversa.

La implementación con Spring Boot de las dos entidades sería así:

```java
// ******** ENTIDAD ALUMNO ********
@Entity
public class Alumno {
    @ManyToOne
    @JoinColumn(name="curso_id")  // <-- Clave ajena
    private Curso curso; 
   // Aquí iría el resto de la entidad Alumno
}

// ******** ENTIDAD CURSO ********
@Entity
public class Curso {
   @OneToMany(mappedBy = "curso")//  <-- mappedBy indica que la clave ajena está en el otro lado
   private List<Alumno> listaAlum;
   // Aquí iría el resto de la entidad Curso
}
```

### 5.3.3. Relaciones N:N

Las **relaciones N:N**, como ya sabrás, generan una **tabla intermedia** llamada tabla **pivote**. 

A veces, se crea una entidad para esa tabla pivote (sobre todo cuando tiene mucha importancia en la aplicación o tiene muchos atributos adicionales) y sus conexiones con las tablas maestras se manejan como dos relaciones 1:N diferentes, pero lo habitual es que la tabla pivote no genere una entidad, sino que se indique en las entidades maestras.

En este caso, de nuevo, tenemos una **relación “igual por los dos lados”**, es decir, donde no hay de entrada una entidad propietaria y otra inversa. Es la semántica del problema la que nos dirá **qué entidad es dominante** en la relación, y así se lo indicaremos a Spring Boot.

Por ejemplo, si tenemos una entidad `Alumno` con una relación N:N con otra entidad `Asignatura`, parece razonable que sea el `Alumno` la entidad dominante, así que **manejaremos la tabla pivote desde ese lado**. En tal caso, describiríamos así las entidades:

```java
// ******** ENTIDAD ALUMNO ********
@Entity
public class Alumno {  
    @ManyToMany
    @JoinTable(         // <-- En relaciones N:N se usa @JoinTable, no @JoinColumn         
        name = "alumno_asignatura", // <-- Nombre de la tabla pivote
        joinColumns = @JoinColumn(name = "alumno_id"),
        inverseJoinColumns = @JoinColumn(name = "asignatura_id")
    )
    private List<Asignatura> asignaturas;
   // Aquí iría el resto de la entidad Alumno
}

// ******** ENTIDAD ASIGNATURA ********
@Entity
public class Asignatura {  
    @ManyToMany(mappedBy = "asignaturas")  // <-- mappedBy indica que el pivote está indicado en el otro lado
    private List<Alumno> alumnos;
   // Aquí iría el resto de la entidad Asignatura
}
```

Una vez declaradas las entidades, puedes **olvidarte de la tabla pivote**, porque JPA/Hibernate se encargará de gestionarla automáticamente.

### 5.3.4. Carga de datos relacionados: EAGER y LAZY

Cuando consultamos una entidad que tiene relaciones con otras (por ejemplo, un `Alumno` con su `Curso`), JPA debe decidir **cuándo cargar de la base de datos las entidades relacionadas**. Esa decisión se llama **estrategia de carga** (*fetch*) y tiene dos valores posibles, definidos en el enum `FetchType`:

- **`EAGER` (carga «ansiosa»)**: los datos relacionados se cargan **inmediatamente**, junto con la entidad principal, aunque luego no los usemos.
- **`LAZY` (carga perezosa)**: los datos relacionados **no se cargan** hasta que el código accede a ellos por primera vez (por ejemplo, al llamar a `curso.getListaAlum()`). Hasta ese momento, Hibernate coloca en su lugar una colección vacía que solo se rellenará con una consulta SQL adicional cuando haga falta.

#### ¿Cuándo aplica Spring Boot cada una?

Si no indicamos nada, el comportamiento depende del **tipo de relación** (es el valor por defecto definido por JPA, no por Spring Boot):

| Anotación | Carga por defecto |
|---|---|
| `@OneToOne` | `EAGER` |
| `@ManyToOne` | `EAGER` |
| `@OneToMany` | `LAZY` |
| `@ManyToMany` | `LAZY` |

La regla mnemotécnica es: las relaciones que apuntan a **un solo elemento** (`...ToOne`) son `EAGER` y las que apuntan a **una colección** (`...ToMany`) son `LAZY`, porque cargar colecciones enteras "por si acaso" sería muy costoso.

En nuestros ejemplos anteriores, por tanto, al cargar un `Alumno` se cargaría automáticamente su `Curso` (`@ManyToOne`, `EAGER`), pero al cargar un `Curso` **no** se cargaría su lista de alumnos hasta que la usemos (`@OneToMany`, `LAZY`).

#### Problemas habituales de la carga LAZY

Con `LAZY`, la carga de los datos se produce al acceder a ellos, y para ello **la sesión de Hibernate debe seguir abierta**. Si intentamos acceder a una colección `LAZY` cuando la sesión ya se ha cerrado, obtendremos una `LazyInitializationException`.

Spring Boot, por defecto, mantiene la sesión abierta durante toda la petición web gracias a la propiedad `spring.jpa.open-in-view` (activada por defecto, y que muestra un aviso al arrancar la aplicación). Esto "tapa" el problema en los controladores y en las vistas, pero se considera una mala práctica porque mantiene abierta la conexión con la base de datos más tiempo del necesario. Lo recomendable es desactivarla (`spring.jpa.open-in-view=false`) y cargar explícitamente lo que necesitemos (ver más abajo) o devolver **DTOs** en lugar de entidades en las APIs REST.

#### El problema N+1

El **problema N+1** es uno de los problemas de rendimiento más comunes con JPA. Ocurre cuando, para obtener una lista de N entidades junto con sus relaciones, se ejecuta **1 consulta** para traer la lista y después **N consultas adicionales** (una por cada elemento) para traer sus datos relacionados.

Ejemplo con `LAZY`: queremos mostrar cada curso con el número de sus alumnos.

```java
List<Curso> cursos = cursoRepository.findAll();   // 1 consulta: SELECT * FROM cursos
for (Curso c : cursos) {
    System.out.println(c.getListaAlum().size());   // N consultas: SELECT * FROM alumnos WHERE curso_id = ?
}
```

Si hay 100 cursos, se ejecutan **101 consultas** en lugar de una o dos. Claramente, en esta ocasión hubiera sido preferible que `cursoRepository.findAll()` hubiera funcionado como `EAGER` y no como `LAZY`, pues una sola consulta, aunque muy pesada, hubiera traído todos los datos consumiento menos tiempo y recursos.

Ejemplo con `EAGER`: si hacemos `alumnoRepository.findAll()`, se lanza una consulta para los alumnos y, como `@ManyToOne` es `EAGER`, **una consulta más por cada curso distinto** que haya que cargar. El problema N+1 vuelve a aparcer, y encima lo hace "a escondidas", sin que nosotros hayamos accedido explícitamente a una relación. Por eso usar `EAGER` indiscriminadamente no es una solución fiable para el problema N+1, sino que a veces lo empeora, porque puede cargar datos que no se necesitan.

Para detectar cuando estamos sufriendo un problema N+1, basta con activar el log de las consultas SQL en `application.properties` y contar cuántas consultas se lanzan:

```properties
spring.jpa.show-sql=true
# o, más completo:
logging.level.org.hibernate.SQL=DEBUG
```

#### Cómo cambiar el comportamiento por defecto

**1. Cambiar el tipo de carga en la propia relación**, con el atributo `fetch`:

```java
@Entity
public class Alumno {
    @ManyToOne(fetch = FetchType.LAZY)   // <-- Ahora el curso solo se carga cuando se use
    @JoinColumn(name="curso_id")
    private Curso curso;
}

@Entity
public class Curso {
    @OneToMany(mappedBy = "curso", fetch = FetchType.EAGER)   // <-- Ahora los alumnos se cargan siempre
    private List<Alumno> listaAlum;
}
```

La práctica más recomendada es **declarar todas las relaciones como `LAZY`** y pedir explícitamente la carga de lo que necesitemos en cada consulta. Ten en cuenta que `EAGER` fija el comportamiento para **todas** las consultas de esa entidad, mientras que con `LAZY` decidimos caso por caso.

**2. Cargar lo necesario en una consulta concreta**, que es la forma de resolver el problema N+1 sin renunciar a `LAZY`. Esto se puede lograr de dos formas (en realidad, hay más, pero con esto nos apañamos por ahora):

- **Hacer `JOIN FETCH` en una consulta JPQL** para traer la entidad y su relación en una sola consulta. Inconveniente: tienes que aprender JPQL, que es una especie de versión abreviada de SQL utilizada en JPA/Hibernate:

  ```java
  public interface CursoRepository extends JpaRepository<Curso, Long> {

      @Query("SELECT c FROM Curso c JOIN FETCH c.listaAlum")
      List<Curso> findAllConAlumnos();
  }
  ```

- **Usar la anotación `@EntityGraph`**, que indica qué relaciones cargar sin tener que escribir la consulta ni pelearte con JPQL. Un *entity graph* (grafo de entidad) es simplemente la lista de relaciones que queremos que se carguen junto con la entidad en una consulta concreta, aunque estén declaradas como `LAZY`.

  - **Dónde se pone:** sobre un **método del repositorio** (la interfaz que extiende de `JpaRepository`), no sobre la entidad ni sobre el controlador.
  - **Qué se indica:** en `attributePaths` se escriben los **nombres de los atributos** de la entidad (por ejemplo, `listaAlum`, tal como se llama el campo en `Curso`), no los de las tablas ni las columnas. Si queremos bajar más niveles, se usa un punto. Por ejemplo, `listaAlum.asignaturas` carga los alumnos de cada curso y, además, las asignaturas de cada alumno.
  - **A qué afecta:** **solo** al método sobre el que se coloca. El resto de métodos del repositorio siguen cargando esa relación de forma `LAZY`, como estaba declarada en la entidad.
  - **Cómo se usa:** el código que llama al repositorio **no cambia**: se invoca el método normalmente y, por debajo, Spring Data genera una consulta con un `LEFT JOIN` y trae todas las tablas relacionadas de una vez.

  ```java
  public interface CursoRepository extends JpaRepository<Curso, Long> {

      // Redeclaramos findAll() para que cargue también los alumnos
      @EntityGraph(attributePaths = {"listaAlum"})
      List<Curso> findAll();

      // También sirve en métodos derivados del nombre
      @EntityGraph(attributePaths = {"listaAlum"})
      List<Curso> findByNombreContaining(String texto);

      // Este método NO lleva @EntityGraph: listaAlum sigue siendo LAZY
      Optional<Curso> findByNombre(String nombre);
  }
  ```

  ```java
  // En un servicio o controlador: se usa igual que siempre
  List<Curso> cursos = cursoRepository.findAll();   // 1 sola consulta, con los alumnos incluidos
  for (Curso c : cursos) {
      System.out.println(c.getListaAlum().size());   // no se lanza ninguna consulta más
  }
  ```

  Frente a `JOIN FETCH`, `@EntityGraph` es más cómodo porque no hay que escribir JPQL y permite reutilizar los métodos derivados que Spring Data ya genera por nosotros.

En ambos casos hay que tener cuidado al cargar **varias colecciones a la vez**, porque Hibernate puede lanzar una `MultipleBagFetchException`. También podemos tener problemas al **paginar** una consulta que cargue una colección, porque Hibernate hace la paginación en memoria, lo cual puede ser costoso si hay muchos datos.

La **conclusión** es que, a veces, usar un ORM como Spring Boot JPA o Hibernate/JPA (o Eloquent en Laravel) causa más problemas de los que soluciona. Por eso, hay programadores que prefieren regresar a SQL y construir sus propios DAOs sencillitos para evitar todos estos problemas y tener control absoluto sobre la forma de acceder a los datos.
