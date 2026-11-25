---
layout: page
title: 11.5. Anotaciones fundamentales
permalink: /introduccion-spring-boot/anotaciones-fundamentales/
nav_order: 5
has_children: true
parent: 11. Introducción a Spring Boot
grandparent: Programación
---

## 11.5. Anotaciones fundamentales
{: .no_toc }

- TOC
{:toc}

Una de las características más llamativas de Spring Boot es que gran parte de su funcionamiento se basa en **anotaciones**.

Las anotaciones son elementos del lenguaje Java que permiten **añadir información adicional a clases, métodos o atributos**. En el caso de Spring, estas anotaciones indican al framework **qué papel cumple cada componente** dentro de la aplicación.

Cuando Spring Boot arranca, **analiza el código del proyecto y busca estas anotaciones**. A partir de ellas decide qué clases debe crear, cómo deben conectarse entre sí y cómo deben responder a las peticiones que recibe la aplicación.

Existen muchas anotaciones dentro del ecosistema Spring, pero para entender cómo funciona una aplicación básica solo necesitamos conocer unas pocas. A continuación veremos las más importantes.

### 11.5.1. @SpringBootApplication

Esta anotación aparece en la **clase principal del proyecto**, la que contiene el método **main()** que inicia la aplicación.

```java
@SpringBootApplication
public class MiAplicacion {
    public static void main(String[] args) {
        SpringApplication.run(AplicacionApplication.class, args);
    }
}
```

Es decir, la anotación **@SpringBootApplication** indica a Spring Boot que esta clase es el **punto de inicio** del sistema.

Cuando ejecutamos la aplicación, Spring Boot utiliza esta anotación para comenzar a analizar el proyecto, buscar componentes y preparar todo el entorno necesario para que la aplicación funcione. Esto incluye, entre otras cosas:

* iniciar el servidor web embebido
* localizar los controllers utilizados
* crear los servicios y repositorios
* configurar la aplicación

### 11.5.2. @Controller y @RestController

Un **controller**, como ya hemos explicado, es una clase que se encarga de **recibir peticiones HTTP.** En Spring Boot, este tipo de clases pueden marcarse con la anotación **@Controller** o con **@RestController**.

```java
@Controller
public class UsuarioController {

}
```

* Si usas **@Controller**, estás informando a Spring de que ese es un controlador genérico que responde a cualquier endpoint y que devuelve páginas web completas, renderizadas como HTML válido.
* Si usas **@RestController**, estás informando a Spring de que ese controlador implementa un API REST y, por tanto, solo responde a algunos endpoints y devuelve datos crudos en JSON o XML.

### 11.5.3. @RequestMapping

La anotación **@RequestMapping** se utiliza para definir la ruta o URL asociada a un controller o a uno de sus métodos.

Por ejemplo:

```text
@RequestMapping("/usuarios")
```

Esto indica que el controller o método asociado responderá a peticiones que empiecen por la URL **/usuarios**.

De esta forma podemos organizar nuestra API en diferentes rutas que representen los recursos de la aplicación.

Aunque @RequestMapping es bastante flexible, en la práctica suele combinarse con anotaciones más específicas que indican el tipo de operación HTTP que se está realizando (GET, POST, etc).

### 11.5.4. @GetMapping, @PostMapping, @PutMapping y @DeleteMapping

Estas anotaciones se utilizan para asociar métodos de una clase controller con operaciones HTTP concretas.

Cada una corresponde a uno de los verbos HTTP más habituales:

**@GetMapping** se utiliza para obtener información (petición HTTP tipo GET)

**@PostMapping** se utiliza para crear nuevos recursos  (petición HTTP tipo POST)

**@PutMapping** se utiliza para actualizar información existente (petición HTTP tipo PUT)

**@DeleteMapping** se utiliza para eliminar recursos (petición HTTP tipo DELETE)

Por ejemplo:

```java
@GetMapping("/usuarios")
public void miMetodo() { ... }
```

Esto significa que el método miMetodo() se ejecutará cuando el servidor reciba una petición de tipo HTTP GET en la ruta o URL **/usuarios**.

### 11.5.5. @Autowired

Otra anotación muy importante es **@Autowired**. Se utiliza para indicar que **una clase necesita utilizar otro componente del sistema**. En lugar de crear ese objeto manualmente, dejamos que Spring se encargue de proporcionarlo.

Por ejemplo:

```java
@Autowired
UsuarioService usrService;
```

Aquí estamos indicando que esta clase necesita un objeto de tipo UsuarioService. No necesitamos hacer usrService = new UsuarioService() ni nada parecido, como en Java tradicional, sino que @Autowired se encarga de hacerlo por nosotros y de inyectar ese objeto en la clase que lo necesita.

Este proceso se conoce como **inyección de dependencias** y es una consecuencia directa del principio de **Inversión de Control (IoC)** que vimos anteriormente.

### 11.5.6. @Entity, @Table, @Column

La anotación **@Entity** se utiliza, como ya vimos, en las clases que representan **tablas de la base de datos**. A veces va acompañada de la anotación **@Table**, para indicar a Spring el nombre exacto de la tabla (si no, String tratará de inferir ese nombre a partir del nombre de la clase)

Por ejemplo, para una tabla de usuarios:

```java
@Entity
@Table(name = "usuarios")
public class Usuario {
    private Long id;
    private String nombre, apellido1, apellido2, apellido3;
    private String email;
    private LocalDate fechaNacimiento;

    // Constructor por defecto (requerido por JPA)
    public Usuario() {}

    // Luego irían getters, setters y cualquier otro método necesario
}
```

Los atributos de la clase suelen corresponder con las **columnas de la tabla.** Esto permite trabajar con los datos de la base de datos utilizando objetos Java, lo que simplifica bastante el código.

Dentro de la clase marcada como @Entity pueden aparecer muchas otras anotaciones para especificar propiedades de las columnas. Por ejemplo:

**@Id** marca qué campo ejerce de clave primaria de la tabla

**@GeneratedValue** indica que ese campo se genera automáticamente. Suele usarse con las claves primarias (el típico AUTOINCREMENT de MySQL)

**@Column** se utiliza para mapear ese campo con una columna de la tabla e indicar si esta admite nulos, si es o no UNIQUE, etc.

Teniendo esto presente, podemos mostrar un ejemplo completo de la **@Entity usuario**:

```java
import jakarta.persistence.*;
import java.time.LocalDate;

@Entity
@Table(name = "usuarios")
public class Usuario {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;  // autoincrementable

    @Column(nullable = false)
    private String nombre;

    @Column(nullable = false)
    private String apellido1;

    @Column(nullable = false)
    private String apellido2;

    @Column(nullable = false, unique = true)
    private String email;

    @Column(name = "fecha_nacimiento", nullable = true)
    private LocalDate fechaNacimiento;  // Puede ser null

    // Constructor por defecto (obligatorio para JPA)
    public Usuario() {}

    // Constructor conveniente para crear objetos
    public Usuario(String nombre, String apellido1, String apellido2,
                   String email, LocalDate fechaNacimiento) {
        this.nombre = nombre;
        this.apellido1 = apellido1;
        this.apellido2 = apellido2;
        this.email = email;
        this.fechaNacimiento = fechaNacimiento;
    }

    // Getters y setters
    public Long getId() {
        return id;
    }

    public String getNombre() {
        return nombre;
    }

    public void setNombre(String nombre) {
        this.nombre = nombre;
    }

    public String getApellido1() {
        return apellido1;
    }

    public void setApellido1(String apellido1) {
        this.apellido1 = apellido1;
    }

    public String getApellido2() {
        return apellido2;
    }

    public void setApellido2(String apellido2) {
        this.apellido2 = apellido2;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public LocalDate getFechaNacimiento() {
        return fechaNacimiento;
    }

    public void setFechaNacimiento(LocalDate fechaNacimiento) {
        this.fechaNacimiento = fechaNacimiento;
    }
}
```

### 11.5.7. @Repository

Las clases o interfaces que se encargan del **acceso a datos** suelen marcarse con la anotación **@Repository**.

```java
@Repository
public interface UsuarioRepository {
}
```

Un repository, como ya dijimos, es **la capa que se comunica directamente con la base de datos**. Su función es realizar operaciones como buscar registros, guardar datos, actualizar información o eliminar registros.

Es decir, como vimos anteriormente, el papel del repository es muy parecido al de las **clases DAO** que ya hemos utilizado en otros proyectos con bases de datos.

### 11.5.8. @Service

Por último, tenemos la anotación **@Service**, que se utiliza para marcar las clases que contienen la **lógica de negocio** de la aplicación (modelos).

```java
@Service
public class UsuarioService {

}
```

Los servicios actúan como **intermediarios entre los controllers y los repositorios**. Reciben las solicitudes del controller, aplican la lógica necesaria y utilizan los repositorios para acceder a la base de datos si la operación lo requiere.
