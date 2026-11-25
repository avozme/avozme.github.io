---
layout: page
title: 11.8. Generación de vistas con Thymeleaf
permalink: /introduccion-spring-boot/generacion-vistas-thymeleaf/
nav_order: 8
has_children: true
parent: 11. Introducción a Spring Boot
grandparent: Programación
---

## 11.8. Generación de vistas con Thymeleaf
{: .no_toc }

- TOC
{:toc}

Las vistas, como ya hemos dicho, son los documentos HTML que la aplicación web genera a partir de las solicitudes del usuario.

No todas las aplicaciones web generan vistas. Solo lo hacen las aplicaciones tipo SSR (server-side rendering). Otras aplicaciones web, como los APIs, generan datos crudos que serán renderizados en el lado del cliente.

### 11.8.1. Plantillas

Las vistas de Spring Boot se generan a partir de documentos .html algo modificados, porque permiten incrustar dentro código Thymeleaf, que enseguida veremos lo que es.

Esos documentos .html manipulados se denominan **plantillas o templates** y se almacenan en ***src/main/resources/templates***

### 11.8.2. Cómo es un template o plantilla Thymeleaf

Lo mejor es verlo con un ejemplo. Observa el siguiente template *usuariosList.html*, escrito para generar un HTML con la lista de todos los registros de la tabla “usuarios”:

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <title>Lista de Usuarios</title>
    <meta charset="UTF-8">
</head>
<body>

<h1>Lista de Usuarios</h1>

<table border="1">
    <thead>
        <tr>
            <th>ID</th>
            <th>Nombre</th>
            <th>Email</th>
            <th>Password</th>
        </tr>
    </thead>
    <tbody>
        <tr th:each="usuario : ${usuarios}">
            <td th:text="${usuario.id}"></td>
            <td th:text="${usuario.nombre}"></td>
            <td th:text="${usuario.email}"></td>
            <td th:text="${usuario.password}"></td>
        </tr>
    </tbody>
</table>

</body>
</html>
```

Parece HTML convencional, ¿verdad? Pero, si miras el código con atención,  verás algo raro, algo que no es HTML convencional.

Mira la etiqueta \<tr> de la tabla. ¿Qué narices es ese ***th:each*** y la expresión ***${usuarios}*** que aparece después?

Eso es un **atributo Thymeleaf**, el motor de plantillas de Spring Boot para generar HTML a partir de datos preparados por los controladores. Cuando veas “th:” en un HTML, ahí está Thymeleaf trabajando.

Como parece obvio, el atributo **th:each** provoca una iteración de tipo for-each sobre un conjunto de datos (una colección). Y esa colección es ${usuarios}. Es decir, ${usuarios} es una variable de Thymeleaf y, de algún modo, se ha colocado un array de usuarios hay dentro de esa variable para que Thymeleaf lo recorra (enseguida veremos quién ha colocado ahí ese array).

El resto de elementos \<td> tienen un **th:text** con el que se accede a cada uno de los miembros de cada usuario, generándose así los elementos de la tabla.

### 11.8.3. Qué puede hacer Thymeleaf

Los atributos de Thymeleaf tienen un montón de utilidades en las vistas. Estas son las más importantes:

**1\. Para mostrar cualquier dato** inyectado desde el controlador

```html
<p th:text="${usuario.nombre}"></p>
```

**2\. Para iterar sobre colecciones**, es decir, recorrer listas (muy típico en tablas):

```html
<tr th:each="usuario : ${usuarios}">
```

**3\. Para mostrar u ocultar contenido condicional**:

```html
<p th:if="${usuario.activo}">Activo</p>
```

**4\. Para integrarse en formularios**. Se puede establecer el valor del *action* o el contenido de un *input* (el asterisco \* indica que, si {nombre} tiene un valor, debe usarse como value del input y, si no, el input se dejará en blanco)

```html
<form th:action="@{/usuarios}" method="post">
    <input type="text" th:field="*{nombre}" />
</form>
```

**5\. Para generar enlaces dinámicos** y no tener que escribir direcciones absolutas.

```html
<a th:href="@{/usuarios/{id}(id=${usuario.id})}">Ver</a>
```

**6\. Para reutilizar otras plantillas**, como menús de navegación, headers, footers, para evitar escribirlas repetidas muchas veces.

```html
<div th:replace="fragments/header :: header"></div>
```

Thymeleaf puede hacer muchas más cosas, pero con esas, de momento, vamos bien servidos.

### 11.8.4. ¿Y de dónde vienen los datos?

En el ejemplo anterior, el template de Thymeleaf iteraba sobre una variable ${usuarios}. ¿Quién rellenó esa variable con la lista de usuarios?

La respuesta es simple: los datos los preparara el **controlador**.

Recuerda que los controladores capturan las peticiones del navegador web en forma de solicitudes HTTP (como “GET /usuarios”), y ejecuta un método concreto como respuesta a esa solicitud.

Lo que debe hacer el controlador de usuarios como respuesta a “GET /usuarios” es:

1. Pedirle al modelo (servicio) de Usuario que recupere la lista con todos los usuarios (el controlador nunca trabaja directamente con la base de datos)
2. Pasar esa lista a la vista usuariosList para que genere un HTML con los datos.

Un controlador que haga exactamente eso podría tener este aspecto:

```java
@Controller
@RequestMapping("/usuarios")
public class UsuarioController {

    private final UsuarioService usuarioService;

    public UsuarioController(UsuarioService usuarioService) {
        this.usuarioService = usuarioService;
    }

    @GetMapping("")
    public String listarUsuarios(Model model) {
        model.addAttribute("usuarios", usuarioService.obtenerTodos());
        return "usuariosList";  // Nombre de la vista (thymeleaf)
    }
}
```

En el código anterior:

* **@RequestMapping("/usuarios")** hace que este controlador se ejecute cuando se pida la URL "/usuarios"
* **@GetMapping("")** hace que el método **listarUsuarios()** se ejecute cuando no se haya añadido nada más a la URL "/usuarios" y la petición HTTP venga por GET. Esto es, cuando se haya pedido “GET /usuarios”.

Observa bien lo que hace el método **listarUsuarios()**:

* Añade a la variable “model” un atributo llamado “usuarios” cuyo contenido es lo que ha devuelvo obetenerTodos().
* Hace un return "usuariosList", que es el nombre de la plantilla Thymeleaf que hemos visto antes. Spring Boot buscará un archivo src/main/resources/usuariosList.html y tratará de cargarlo, enviándole una variable llamada “usuarios” que contendrá toda la lista de usuarios.

Para que esto funcione, obviamente, el Service de usuarios debe tener escrito un método llamado obtenerTodos(), más o menos así:

```java
@Service
public class UsuarioService {

    private final UsuarioRepository usuarioRepository;

    public UsuarioService(UsuarioRepository usuarioRepository) {
        this.usuarioRepository = usuarioRepository;
    }

    public List<Usuario> obtenerTodos() {
        return usuarioRepository.findAll();
    }
}
```

Como ves, el Service recurre, a su vez, al Repository para acceder a los datos, pero el método findAll() del repository no hace falta programarlo, puesto que Spring Boot lo genera para nosotros.
