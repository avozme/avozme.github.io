---
layout: page
title: 11.9. Creación de una aplicación web CRUD completa
permalink: /introduccion-spring-boot/creacion-aplicacion-web-crud/
nav_order: 9
has_children: true
parent: 11. Introducción a Spring Boot
grandparent: Programación
---

## 11.9. Creación de una aplicación web CRUD completa
{: .no_toc }

- TOC
{:toc}

Con todo lo que hemos visto, ya estamos en condiciones de crear nuestra primera aplicación web 100% funcional con Spring Boot. Verlo todo bien reunido hará que todos los conceptos que hemos recorrido poco a poco queden mucho más claros.

Vamos a construir un **ejemplo sencillo para hacer un CRUD de una tabla de usuarios**.

Para ello, lanzaremos **Spring Initializr** desde nuestro IDE preferido (como Visual Studio Code) y seleccionaremos las dependencias mínimas que ya hemos mencionado antes:

* **Spring Web**
* **Spring Data JPA**
* **H2** (para pruebas rápidas) **o MySQL**. Ojo, si eliges MySQL, tendrás que poner en marcha un servidor MySQL adicional, puesto que Spring no trae ninguno embebido.
* **Thymeleaf**

### 11.9.1. Operaciones CRUD

Te recuerdo que el acrónimo CRUD se refiere al ciclo de operaciones típicas con cualquier recurso de una base de datos: create-read-update-delete.

Si queremos construir un CRUD de usuarios, estamos hablando concretamente de:

* **Create** → Crear datos: la aplicación web nos permitirá introducir (en un formulario) los datos de un nuevo usuario y lo guardará en la base de datos.
* **Read** → Leer datos: la aplicación debe ser capaz de mostrarnos el listado de todos los usuarios y también los datos detallados de un usuario concreto.
* **Update** → Actualizar datos: la aplicación nos permitirá modificar los datos de un usuario ya existente y debe guardar los cambios en la base de datos.
* **Delete** → Eliminar datos: la aplicación debe permitirnos eliminar un usuario de la base de datos.

### 11.9.2. CRUD de usuarios como aplicación web SSR

Sin más preámbulo, vamos a crear una pequeña webapp SSR (server-side rendering) para gestionar usuarios. Supondremos que cada usuario tiene solo tres campos:

* id
* nombre
* email

Vamos a construir una aplicación Spring Boot típica, con el código organizado en estas capas:

* *Entity* → representa la tabla de la base de datos (usuarios)
* *Repository* → acceso a datos
* *Service* → lógica de negocio
* *Controller* → captura las peticiones y llama a los servicios adecuados
* *Vistas* → renderiza la salida HTML

### 11.9.3. La entidad Usuario (Entity)

Una **Entity**, como sabemos, representa una de las **tablas** que se almacenan en la base de datos. En nuestro caso, como trabajamos con usuarios, nuestra Entity es una **class Usuario** con este aspecto:

```java
import jakarta.persistence.*;

@Entity
@Table(name = "usuarios")
public class Usuario {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String nombre;
    private String email;

    public Usuario() {}

    public Usuario(String nombre, String email) {
        this.nombre = nombre;
        this.email = email;
    }

    public Long getId() {
        return id;
    }

    public String getNombre() {
        return nombre;
    }

    public String getEmail() {
        return email;
    }

    public void setNombre(String nombre) {
        this.nombre = nombre;
    }

    public void setEmail(String email) {
        this.email = email;
    }
}
```

### 11.9.4. El repositorio (Repository)

El **Repository**, como ya hemos explicado, es la capa que se encarga de **acceder a la base de datos**.

El repositorio para usuarios se crea simplemente **extendiendo la interfaz JpaRepository**.

```java
import org.springframework.data.jpa.repository.JpaRepository;

public interface UsuarioRepository extends JpaRepository<Usuario, Long> {

}
```

¡Y eso es todo! **Spring genera automáticamente** los métodos findAll(), findById(), save(), deleteById() y otros muchos para la tabla de usuarios.

### 11.9.5. La capa de servicio (Service)

Un **Service** contiene la **lógica de negocio** de la aplicación. Es decir, es nuestro **modelo**. Aquí se establece cómo se gestionan los usuarios. Observa que nuestro código se limita a invocar métodos del Repository, sin hacer realmente nada nuevo. Muchos Services son así de simples.

```java
import org.springframework.stereotype.Service;
import java.util.List;

@Service
public class UsuarioService {

    private final UsuarioRepository repository;

    public UsuarioService(UsuarioRepository repository) {
        this.repository = repository;
    }

    public List<Usuario> obtenerTodos() {
        return repository.findAll();
    }

    public Usuario obtenerPorId(Long id) {
        // Si el id no existe, devolverá null
        return repository.findById(id).orElse(null);
    }

    public Usuario guardar(Usuario usuario) {
        return repository.save(usuario);
    }

    public void eliminar(Long id) {
        repository.deleteById(id);
    }
}
```

### 11.9.6. El controlador (Controller)

El **Controller** la capa que expone los endpoints de la aplicación, es decir, el lugar donde se enlazan los endpoints (como “GET /usuario/3” o cualquier otro endpoint) con el código Java.

El controller usará, por un lado, el Service de usuarios (para acceder a los datos) y, por otro, las vistas (para generar las salidas HTML).

```java
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.*;

@Controller
@RequestMapping("/usuarios")
public class UsuarioController {

    private final UsuarioService service;

    public UsuarioController(UsuarioService service) {
        this.service = service;
    }

    // LISTAR USUARIOS
    @GetMapping("")
    public String listarUsuarios(Model model) {
        model.addAttribute("usuarios", service.obtenerTodos());
        return "usuarioList";
    }

    // MOSTRAR UN USUARIO
    @GetMapping("/{id}")
    public String verDetalle(@PathVariable Long id, Model model) {
        Usuario usuario = service.obtenerPorId(id);

        if (usuario == null) {
            return "redirect:/usuarios";
        }

        model.addAttribute("usuario", usuario);
        return "usuarioDetalle";
    }

    // FORMULARIO CREAR
    @GetMapping("/nuevo")
    public String mostrarFormularioNuevo(Model model) {
        model.addAttribute("usuario", new Usuario());
        return "usuarioForm";
    }

    // GUARDAR (CREATE y UPDATE)
    @PostMapping("/guardar")
    public String guardarUsuario(@ModelAttribute Usuario usuario) {
        service.guardar(usuario);
        return "redirect:/usuarios";
    }

    // FORMULARIO EDITAR
    @GetMapping("/editar/{id}")
    public String mostrarFormularioEditar(@PathVariable Long id, Model model) {
        Usuario usuario = service.obtenerPorId(id);
        model.addAttribute("usuario", usuario);
        return "usuarioForm";
    }

    // ELIMINAR
    @GetMapping("/eliminar/{id}")
    public String eliminarUsuario(@PathVariable Long id) {
        service.eliminar(id);
        return "redirect:/usuarios";
    }
}
```

Observa, en el código anterior, estas anotaciones importantes:

**@Controller**: Indica a Spring Boot que esta clase define un controlador.

**@RequestMapping("/usuarios")**: Define la ruta base de todos los métodos de este controlador.

**@GetMapping, @PostMapping**: Asocian métodos HTTP con métodos Java. Fíjate que algunos llevan un parámetro, como @GetMapping("/{id}"). Eso significa que el endpoint incluirá un dato “id”, no solo el verbo HTTP y la ruta.

Por ejemplo, en el caso de @GetMapping("/{id}"), significa que la petición HTTP debe tener esta forma:

GET /usuario/id

El dato “id” de ese endpoint se usará para pasárselo al método verDetalle() del controlador. Por eso, si pedimos el endpoint GET /usuario/3, el servidor sabe que tiene que consultar el usuario con id = 3 y mostrarnos una vista con su detalle

**@PathVariable**: Permite leer variables que se han pasado por la URL, como el “id = 3” de GET /usuario/3.

**@ModelAttribute**: Permite recibir los datos de un formulario HTML empaquetados (mapeados) en un objeto de tipo Usuario

Con el código de este controlador, ya tenemos construida una sencilla aplicación CRUD para la tabla de usuarios, con estos endpoints:

* GET /usuarios: Obtener una vista HTML con todos los usuarios
* GET /usuarios/{id}: Obtener una vista HTML con un usuario
* GET /nuevo: Mostrar una vista HTML con un formulario para creación de un nuevo usuario
* POST /usuarios: Crear un nuevo usuario o modificar uno existente
* GET /usuarios/editar/{id}: Mostrar una vista HTML con un formulario para modificar un usuario que ya existe (por eso se le pasa un id)
* GET /usuarios/eliminar/{id}: Eliminar el usuario con ese id. Después de eliminar, redirigirá a GET /usuarios para volver a mostrar la lista de usuarios.

### 11.9.7. Las vistas

El controlador anterior usa 3 vistas:

* **usuariosList**: muestra la lista de usuarios. Añadiremos a esta vista varios links, para añadir usuarios nuevos (GET /usuarios/nuevo), modificar un usuario (GET /usuarios/editar/{id}), eliminar usuarios (GET /usuarios/eliminar/{id}) y ver el detalle de un usuario (GET /usuarios/{id}). Por lo tanto, ejercerá como vista principal de nuestra aplicación, porque desde aquí se puede hacer todo.
* **usuariosForm**: muestra un formulario para añadir un usuario nuevo. Reutilizaremos la misma vista para que nos permita editar un usuario existente.
* **usuariosDetalle**: muestra los datos de un solo usuario

Vamos a ver el código de cada una de ellas.

**Vista src/main/resources/templates/usuarioList.html**

Esta, como te he dicho, es la vista principal, pues incluye toda la información y links para ejecutar el resto de acciones. Observa bien cómo los links no se crean con direcciones absolutas, sino con expresiones de Thymeleaf como ***th:href="@{/usuarios/nuevo}"***

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <title>Lista de usuarios</title>
    <meta charset="UTF-8">
</head>
<body>

<h1>Lista de usuarios</h1>

<a th:href="@{/usuarios/nuevo}">Añadir usuario</a>

<br><br>

<table border="1">
    <thead>
        <tr>
            <th>ID</th>
            <th>Nombre</th>
            <th>Email</th>
            <th>Acciones</th>
        </tr>
    </thead>
    <tbody>
        <tr th:each="usuario : ${usuarios}">
            <td th:text="${usuario.id}"></td>

            <!-- Si hacemos click en el nombre nos lleva a la vista detalle -->
            <td>
                <a th:href="@{/usuarios/{id}(id=${usuario.id})}"
                   th:text="${usuario.nombre}">
                </a>
            </td>

            <td th:text="${usuario.email}"></td>

            <td>
                <a th:href="@{/usuarios/editar/{id}(id=${usuario.id})}">Editar</a>
                |
                <a th:href="@{/usuarios/eliminar/{id}(id=${usuario.id})}"
                   onclick="return confirm('¿Seguro que quieres eliminar este usuario?')">
                   Eliminar
                </a>
            </td>
        </tr>
    </tbody>
</table>

</body>
</html>
```

**Vista src/main/resources/templates/usuarioForm.html**

Como esta vista debe servirnos como formulario para añadir y para modificar usuarios, verás que el título se muestra con un condicional de tipo (condición?acción-true:acción-false). La “condición” de esa expresión consiste en mirar si existe un id de usuario asignado. Si es así, estamos tratando de modificar un usuario. Si no existe un id, es porque estamos tratando de añadir un usuario nuevo.

Observa también cómo tratan de rellenarse los inputs del formulario con el contenido del usuario. El asterisco en *th:field="\*(nombre)"* le dice a Thymeleaf que, si existe un valor para “nombre”, debe mostrarlo en ese input y, si no existe, debe dejar el input en blanco.

Ese sencillo truco nos permite reutilizar el mismo formulario para añadir usuarios nuevos (el formulario saldrá en blanco) y para modificar usuarios existentes (el formulario saldrá relleno con los datos actuales del usuario).

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <title th:text="${usuario.id} == null ? 'Nuevo usuario' : 'Editar usuario'"></title>
    <meta charset="UTF-8">
</head>
<body>

<h1 th:text="${usuario.id} == null ? 'Crear usuario' : 'Editar usuario'"></h1>

<form th:action="@{/usuarios/guardar}" th:object="${usuario}" method="post">

    <!-- ID oculto para edición -->
    <input type="hidden" th:field="*{id}" />

    <div>
        <label>Nombre:</label><br>
        <input type="text" th:field="*{nombre}" required />
    </div>

    <br>

    <div>
        <label>Email:</label><br>
        <input type="email" th:field="*{email}" required />
    </div>

    <br>

    <button type="submit">Guardar</button>
</form>

<br>

<a th:href="@{/usuarios}">Volver al listado</a>

</body>
</html>
```

**Vista src/main/resources/templates/usuarioDetalle.html**

Esta vista muestra el detalle de un usuario, un link para volver a la vista principal y otro link para modificar este usuario.

Es la vista más simple de las tres y no tiene demasiado sentido, porque los usuarios de esta pequeña aplicación apenas tienen datos. Sin embargo, en una aplicación real, donde un usuario pudiera tener muchos más campos, sería una vista importante para poder visualizar todos los campos del usuario que no se vieran en la lista de usuarios.

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <title>Detalle de usuario</title>
    <meta charset="UTF-8">
</head>
<body>

<h1>Detalle del usuario</h1>

<p>
    <strong>ID:</strong>
    <span th:text="${usuario.id}"></span>
</p>

<p>
    <strong>Nombre:</strong>
    <span th:text="${usuario.nombre}"></span>
</p>

<p>
    <strong>Email:</strong>
    <span th:text="${usuario.email}"></span>
</p>

<br>

<a th:href="@{/usuarios}">Volver al listado</a>
|
<a th:href="@{/usuarios/editar/{id}(id=${usuario.id})}">Editar</a>

</body>
</html>
```

### 11.9.8. Probando la aplicación

Para probar la aplicación, solo nos queda configurarla en ***src/main/resources/application.properties***, donde tenemos que añadir los datos de la conexión a la BD. Si elegimos MySQL como base de datos, esos datos serán:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/tu_database
spring.datasource.username=tu_usuario
spring.datasource.password=tu_password
pring.jpa.database-platform=org.hibernate.dialect.MySQL8Dialect
spring.jpa.hibernate.ddl-auto=update
```

**¡OJO! Tendrás que poner en marcha el servidor de MySQL por tu cuenta**. Spring Boot tiene un servidor web embebido, pero no un servidor de MySQL.

Una vez hecho esto, ya tenemos una mini aplicación web terminada, lista para interactuar con un humano a través de un navegador web. Solo tienes que abrir tu navegador web preferido y probar el endpoint principal:

***http://localhost:8080/usuarios***

Esa URL te dará acceso al endpoint “GET /usuarios”, que te mostrará la lista de usuarios y links al resto de endpoints a los que responde el controlador de usuarios (añadir, modificar, borrar, etc)
