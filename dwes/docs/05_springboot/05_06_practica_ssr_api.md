---
layout: page
title: 5.6 Práctica final SSR y API REST
permalink: /springboot/practica-ssr/
nav_order: 6
has_children: true
parent: 5 SSR y API REST con Spring Boot
grand_parent: Desarrollo Web en Entorno Servidor
---

## 5.6. Práctica final SSR y API REST: Tienda online con usuarios, roles y pedidos
{: .no_toc }

- TOC
{:toc}


Vamos a construir una aplicación web SSR (con Thymeleaf) que gestione una tienda online con productos, categorías, marcas, etiquetas, usuarios, roles y pedidos. Además, la aplicación expondrá un **API REST de solo lectura** (únicamente `GET`) para consultar el catálogo.

La aplicación tendrá, por tanto, dos "caras" sobre los mismos servicios:

- **Web SSR** (`/products`, `/pedidos`, ...): HTML generado con Thymeleaf, con autenticación y autorización **obligatorias**.
- **API REST** (`/api/...`): JSON, solo consulta, **sin autenticación**.

### Uso de la Inteligencia Artificial en esta práctica

Puedes y debes usar la IA para ayudarte, pero, como en ocasiones anteriores, de forma **ética y eficiente**:

1. **Construye pieza a pieza**: empieza por la entidad, luego el repositorio, luego el servicio, luego el controlador, luego la vista. No pidas todo a la vez.
2. **Entiende cada línea**: si la IA te genera una anotación que no reconoces, investiga y aprender qué hace. Explícaselo a la IA con tus propias palabras para que te confirme que lo has entendido bien. Recuerda que tendrás que explicar partes de tu proyecto oralmente al profesor para dar por superada la práctica.
3. **Presta especial atención a la seguridad**: es la parte donde más fácil es copiar código que "funciona" sin saber por qué. Tendrás que saber explicar qué hace cada regla de `SecurityConfig`, qué es BCrypt y qué es el token CSRF.

> **¡ATENCIÓN!**
> Recuerda que se realizarán preguntas sobre el código entregado en encuentros con el profesor o durante el examen trimestral. No superar esta fase implica suspender la práctica.

### Modelo de datos

Vamos a construir una tienda online con sus usuarios registrados, productos y pedidos. Añadiremos, para darle vidilla, la posibilidad de asociar etiquetas (tags) a los productos, es decir, palabras descriptivas para los mismos.

La aplicación de tienda online tendrá estas 8 entidades:

| Entidad | Campos principales | Relaciones |
| :--- | :--- | :--- |
| `Category` (categorías de productos) | `id`, `name` (único), `description` | 1:N con `Product` |
| `Brand` (marcas) | `id`, `name` (único), `country` | 1:N con `Product` |
| `Tag` (etiquetas) | `id`, `name` (único) | N:N con `Product` |
| `Product` (productos) | `id`, `name`, `description` (puede ser nulo), `price`, `stock` | N:1 con `Category` y `Brand`; N:N con `Tag`; 1:N con `OrderItem` |
| `Role` (roles de usuario) | `id`, `name` (`ADMIN`, `GESTOR`, `CLIENTE`) | N:N con `AppUser` |
| `AppUser` (usuarios registrados) | `id`, `username` (único), `email` (único), `password` (hash BCrypt), `enabled` | N:N con `Role`; 1:N con `Order` |
| `Order` (pedidos) | `id`, `createdAt`, `status` (enum) | N:1 con `AppUser`; 1:N con `OrderItem` |
| `OrderItem` (líneas de pedido) | `id`, `quantity`, `unitPrice` | N:1 con `Order` y con `Product` |

Notas importantes:

- `price` y `unitPrice` serán `BigDecimal` (no `Double`: no se usan decimales en coma flotante para dinero porque pueden perder precisión).
- `status` será un `enum` (`PENDING`, `CONFIRMED`, `SHIPPED`, `CANCELLED`). Investiga sobre la anotación `@Enumerated`.
- Ojo, porque `Order` es una palabra reservada de SQL y puede darte problemas como nombre de tabla.
- Usaremos `unitPrice` para guardar el precio del producto **en el momento de la compra**. Esto suele hacerse así en las tiendas online para que, si el producto cambia de precio después, el pedido ya hecho no cambie, porque eso cabrearía mucho a los clientes.
- Todas las entidades deben llevar las restricciones adecuadas (`@NotBlank`, `@NotNull`, `@Min`, `@Positive`, `@Email`, `unique = true`, ...).

### PASO 0. Crear el proyecto

Crea un proyecto nuevo con Spring Initializr (desde VS Code o desde [start.spring.io](https://start.spring.io/)) con estas dependencias:
- Spring Web
- Spring Data JPA
- MySQL Driver
- Thymeleaf
- Spring Security
- Validation (no la hemos visto en clase, pero te será útil para validación)
- Lombok (opcional, evita escribir getters, setters y cosas así)

Después, añade a mano en el `pom.xml` la dependencia que permite usar `sec:authorize` en las plantillas Thymeleaf:

```xml
<dependency>
    <groupId>org.thymeleaf.extras</groupId>
    <artifactId>thymeleaf-extras-springsecurity6</artifactId>
</dependency>
```

Organiza los paquetes desde el principio. Se espera una estructura similar a esta:

```
com.tuapellido.tienda
├── config          (SecurityConfig, DataInitializer)
├── model           (entidades y enum)
├── repository
├── service
├── dto             (records para el API)
├── exception       (excepciones propias y @RestControllerAdvice)
└── controller
    ├── web         (controladores SSR, devuelven vistas)
    └── api         (controladores REST, devuelven JSON)
```

### PASO 1. Configurar la base de datos

Edita `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/tu-base-de-datos
spring.datasource.username=tu-usuario
spring.datasource.password=tu-password
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Indica en tu `README.md` qué usuario y contraseña de MySQL esperas.

> **ATENCIÓN:** Spring Boot tiene su propio servidor web emebebido, pero **no tiene servidor MySQL**. Tienes que configurar y poner en marcha el tuyo. Te aconsejo que uses Docker (o Docker Compose) para levantarlo (ver tema 1, apartado 1.2). Opcionalmente, puedes levantar un PHPMyAdmin para tener un cliente con el que testear esa base de datos.

*Recuerda no subir a GitHub contraseñas reales de tu máquina. Usa una contraseña de pruebas sencilla y documéntala.*

### PASO 2. Entidades

Crea las 8 entidades de la tabla del apartado "Modelo de datos" en el paquete `model`.

Requisitos:
- Todas con `id` de tipo `Long`, clave primaria autoincrementable.
- Define bien **quién es el propietario** de cada relación y qué entidad lleva la clave ajena (coloca bien el `mappedBy`).
- Recuerda que las relaciones N:N (`Product` - `Tag` y `AppUser` - `Role`) deben marcarse con `@ManyToMany` y `@JoinTable`.
- En la relación `Order` → `OrderItem`, usa borrado en cascada (`cascade = CascadeType.ALL`) con `orphanRemoval = true`.

Hibernate creará las tablas automáticamente al arrancar la aplicación. Comprueba en MySQL que se han creado **8 tablas de entidades más 2 tablas intermedias** (pivotes).

### PASO 3. Repositorios y Servicios

**Repositorios** (extienden `JpaRepository<Entidad, Long>`). Además de los métodos heredados, necesitarás al menos añadir estas consultas propias:

- En `ProductRepository`: buscar por categoría, buscar por marca y buscar por nombre que contenga un texto (ignorando mayúsculas).
- En `AppUserRepository`: buscar por `username`; comprobar si existe un `username` o un `email`.
- En `RoleRepository`: buscar por nombre.
- En `OrderRepository`: pedidos de un usuario ordenados por fecha descendente.

**Servicios**:

- Implementa `CategoryService`, `BrandService`, `TagService` y `ProductService` con los métodos `findAll()`, `findById()`, `save()` y `delete()`.
- En `UserService` debes registrar un usuario nuevo (con rol por defecto `CLIENTE` y contraseña cifrada con BCrypt), listar usuarios, cambiar roles y activar/desactivar.
- El servicio `OrderService` contiene la **lógica de negocio** de los pedidos. Debe ser `@Transactional` para evitar que los datos se corrompan si algo falla durante una transacción. Tiene que cumplir estas reglas de negocio:
  - Al crear un pedido, comprobar que hay `stock` suficiente de cada producto; si no, lanzar una excepción propia.
  - Descontar el `stock` y guardar en cada línea el `unitPrice` actual del producto.
  - Calcular el total del pedido (no se guarda: se calcula).
  - Al cancelar un pedido en estado `PENDING`, devolver el `stock`.
- No se puede borrar una categoría, marca o etiqueta que tenga productos asociados. El servicio lanzará en ese caso una **excepción propia** y el controlador mostrará un mensaje de error al usuario (no una página de error genérico tipo "error 500" del servidor).

**Datos iniciales**: crea una clase `DataInitializer` para que, si la base de datos está vacía, inserte:

- Los 3 roles y 3 usuarios de prueba (contraseñas cifradas con BCrypt): `admin` (rol `ADMIN`), `gestor` (rol `GESTOR`) y `cliente` (rol `CLIENTE`).
- Al menos 4 categorías, 4 marcas, 6 etiquetas y 12 productos (con sus etiquetas).
- Al menos 2 pedidos de ejemplo para el usuario `cliente`.

Así la aplicación **funciona nada más arrancar**, sin tener que cargar datos a mano. Es el equivalente a los *seeders* de Laravel.

### PASO 4. Controladores SSR

Como esta aplicación va a tener vistas y un pequeño API, separaremos los controladores en dos subcarpetas, `controller/web` y `controller/api`.

Crea los controladores SSR (los controladores con vistas) en `controller/web`. Recuerda que **ningún controlador debe usar un repositorio directamente**, solo los servicios.

**CONTROLADOR `CategoryController`** (ruta base `/categories`):

Este controlador debe responder a estos endpoints (observa que no son 100% REST, sino una variante un poco libre de REST):

| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `GET` | `/categories` | lista de categorías |
| `GET` | `/categories/nuevo` | formulario nueva categoría |
| `POST` | `/categories/guardar` | guardar (con validación) |
| `GET` | `/categories/editar/{id}` | formulario editar |
| `POST` | `/categories/eliminar/{id}` | eliminar |

**CONTROLADOR `BrandController`** (ruta base `/brands`) y **`TagController`** (ruta base `/tags`): tendrá los mismos endpoints que `CategoryController`, pero con sus propias rutas base.

**CONTROLADOR `ProductController`** (ruta base `/products`):

- Tendrá los mismos endpoints que `CategoryController`, pero para productos.
- ATENCIÓN: `GET /products` debe admitir los parámetros opcionales `?categoryId=` y `?q=` para filtrar por categoría y buscar por nombre.
- El formulario para añadir/editar productos debe incluir un `<select>` para la categoría, otro para la marca y un grupo de casillas (`checkbox`) (o un `<select multiple>`) para las etiquetas.

> **Recuerda que** los borrados **no deben hacerse nunca con `GET`**. Una petición `GET` no debe modificar datos (un navegador, un buscador o un enlace precargado podrían borrar cosas sin querer... o de forma malintencionada). Todo lo que crea, modifica o elimina datos usa `POST`. Desde Thymeleaf, se hace con un `<form>` con `th:action`, porque, a diferencia de `action`, ya incluye automáticamente el token CSRF.

**CONTROLADOR `OrderController`** (ruta base `/pedidos`):

Este es el controlador más complicado, porque, en realidad, los pedidos son relaciones complejas entre productos y clientes.

Responderá a los siguientes endpoints:

| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `GET` | `/pedidos/nuevo` | catálogo con un campo de cantidad por producto |
| `POST` | `/pedidos/guardar` | crear el pedido del usuario autenticado |
| `GET` | `/pedidos/mis` | pedidos del usuario autenticado |
| `GET` | `/pedidos/{id}` | detalle de un pedido (líneas y total) |
| `GET` | `/pedidos` | todos los pedidos |
| `POST` | `/pedidos/{id}/estado` | cambiar el estado de un pedido |
| `POST` | `/pedidos/{id}/cancelar` | cancelar un pedido propio en estado `PENDING` |

**CONTROLADOR `AuthController`**:

Este controlador se encargará de la **autenticación** y usará los endpoints habituales en estos casos:

- `GET /login`: formulario de inicio de sesión.
- `GET /registro` y `POST /registro`: alta de un nuevo usuario (siempre con rol `CLIENTE`, con validación: usuario y email únicos, contraseña mínima de 6 caracteres).
- `GET /acceso-denegado`: página que se muestra cuando falta permiso (403).

**CONTROLADOR `UserAdminController`** (ruta base `/admin/usuarios`):

Este controlador será usado por el administrador para gestionar los usuarios registrados. Estos son los endpoints:

- `GET /admin/usuarios`: lista de usuarios con sus roles.
- `GET /admin/usuarios/editar/{id}`: formulario para cambiar los roles de un usuario.
- `POST /admin/usuarios/guardar`: guardar los roles.
- `POST /admin/usuarios/{id}/activar`: activar o desactivar la cuenta. Un administrador no puede desactivarse a sí mismo.

### PASO 5. Vistas Thymeleaf

Recuerda que las vistas Thymeleaf se crean dentro de `src/main/resources/templates/`.

Necesitarás como mínimo estas:

- `fragments/layout.html`: coloca aquí los fragmentos reutilizables (cabecera con menú de navegación y pie). **Todas las vistas deben reutilizarlos** con el fin de no copiar y pegar el menú, la cabecera u otros elementos repetidos en cada página.
- `index.html`: página de inicio o *landing page*.
- `login.html` y `registro.html`: para la autenticación.
- `error/403.html` (o la vista de `/acceso-denegado`). Del mismo modo, podríamos personalizar otras vístas de error, como la 404.
- `categories/list.html` y `categories/form.html`: el primero contendrá la tabla o lista con todas las categorías; el segundo será el formulario para crear y editar (intenta reutilizar el mismo, como en Laravel).
- `brands/list.html` y `brands/form.html`: lo mismo, para marcas.
- `tags/list.html` y `tags/form.html`: lo mismo, para tags.
- `products/list.html`: tabla con nombre, precio, stock, categoría, marca y etiquetas de cada producto. Además, en esta vista tendrás que añadir el filtro por categoría y el buscador.
- `products/form.html`: formulario para añadir/editar productos. Tiene que incluir los `<select>` de categoría y marca y la selección de etiquetas (mediante un `<select multiple>`, unos checkboxes o algún otro mecanismo).
- `orders/new.html`, `orders/mine.html`, `orders/detail.html` y `orders/list.html`: son las vistas para los medidos. Respectivamente son: nuevo pedido, mis pedidos, detalle de un pedido y listado de pedidos.
- `admin/users/list.html` y `admin/users/form.html`: vistas para gestión de usuarios (solo la hará el administrador de la web). De nuevo tenemos un listado y un formulario para añadir/editar.

**Requisitos comunes a todas las vistas**:
- No repitas código innecesariamente.
- Los formularios deben mostrar los **mensajes de error de validación**, preferiblemente junto a cada campo (investiga el uso de `th:errors`) y conservar lo que el usuario había escrito para no forzarlo a rellenar el formulario entero de nuevo.
- Tras guardar o eliminar, se debe redirigir al usuario a la vista que corresponda (puede ser la homepage o puede ser la lista de elementos con los que se estuviera trabajando). En cualquier caso, hay que mostrar un mensaje de feedback, tanto en caso de éxito como en caso de error.
- Los menús, enlaces y botones **se deben mostrar u ocultar según el rol** del usuario (usa  `sec:authorize`). Por ejemplo, el botón "Eliminar" solo lo ve un `ADMIN`. *¡OJO! Ocultar un botón no sustituye a proteger la ruta, hay que hacer ambas cosas son obligatorias, porque un atacante puede lanzar endpoints que no están disponibles en el interfaz de usuario.*

### PASO 6. Autenticación y autorización

#### Autenticación

Añade una clase `SecurityConfig` en el paquete `config` y configura Spring Security con **usuarios guardados en la base de datos** (no en memoria) y contraseñas cifradas con **BCrypt** (investiga cómo hacer esto, porque no lo hemos visto en clase).

Para hacer esto, necesitarás:

1. Crear un `PasswordEncoder` (`BCryptPasswordEncoder`).
2. Crear un `UserDetailsService` propio que cargue el `AppUser` por `username` y traduzca sus roles a `GrantedAuthority` (`ROLE_ADMIN`, `ROLE_GESTOR`, `ROLE_CLIENTE`). Una cuenta con `enabled = false` no debería poder iniciar sesión.
3. Un `SecurityFilterChain` con el formulario de login propio, el logout y las reglas de acceso.

(Como ves, da bastante más trabajo que la autenticación con Laravel, pero a cambio tenemos más control sobre lo que sucede).

En cuanto al API, recuerda que, en esta ocasión, no vamos a hacer autenticación y que todas las peticiones al mismo serán de tipo GET y estarán abiertas a cualquier usuario.

#### Autorización

Recuerda que no es lo mismo autenticación que autorización, aunque están relacionadas.

La autorización es una "autenticación de grano fino", porque mira no sólo si un usuario está autenticado o no, sino qué usuario es (y de qué tipo) para decidir a dónde conceder acceso.

Spring Security te centraliza la gestión de la autenticación, pero la autorización hay que configurarla a nivel de código en cada controlador, pues es muy dependiente de la aplicación concreta.

En esta tabla resumimos las reglas de autenticación que debe cumplir la aplicación:

| Recurso | Anónimo | `CLIENTE` | `GESTOR` | `ADMIN` |
| :--- | :---: | :---: | :---: | :---: |
| Inicio, `/login`, `/registro` | <span style='color:green'>Permitido</span> | <span style='color:green'>Permitido</span> | <span style='color:green'>Permitido</span> | <span style='color:green'>Permitido</span> |
| `GET /products`, `/categories`, `/brands`, `/tags` (listados) | <span style='color:green'>Permitido</span> | <span style='color:green'>Permitido</span> | <span style='color:green'>Permitido</span> | <span style='color:green'>Permitido</span> |
| `GET /api/**` | <span style='color:green'>Permitido</span> | <span style='color:green'>Permitido</span> | <span style='color:green'>Permitido</span> | <span style='color:green'>Permitido</span> |
| Crear y editar productos, categorías, marcas y etiquetas (`nuevo`, `editar`, `guardar`) | <span style='color:red'>Prohibido</span> | <span style='color:red'>Prohibido</span> | <span style='color:green'>Permitido</span> | <span style='color:green'>Permitido</span> |
| Eliminar productos, categorías, marcas y etiquetas (`eliminar`) | <span style='color:red'>Prohibido</span> | <span style='color:red'>Prohibido</span> | <span style='color:red'>Prohibido</span> | <span style='color:green'>Permitido</span> |
| Hacer pedidos (`/pedidos/nuevo`, `/pedidos/guardar`) y ver `/pedidos/mis` | <span style='color:red'>Prohibido</span> | <span style='color:green'>Permitido</span> | <span style='color:red'>Prohibido</span> | <span style='color:red'>Prohibido</span> |
| Ver el detalle de un pedido (`/pedidos/{id}`) | <span style='color:red'>Prohibido</span> | Solo los suyos | <span style='color:green'>Permitido</span> | <span style='color:green'>Permitido</span> |
| Cancelar un pedido (`/pedidos/{id}/cancelar`) | <span style='color:red'>Prohibido</span> | Solo los suyos y en `PENDING` | <span style='color:green'>Permitido</span> | <span style='color:green'>Permitido</span> |
| Listado de todos los pedidos y cambio de estado | <span style='color:red'>Prohibido</span> | <span style='color:red'>Prohibido</span> | <span style='color:green'>Permitido</span> | <span style='color:green'>Permitido</span> |
| Administración de usuarios (`/admin/**`) | <span style='color:red'>Prohibido</span> | <span style='color:red'>Prohibido</span> | <span style='color:red'>Prohibido</span> | <span style='color:green'>Permitido</span> |

- Un usuario **no autenticado** que intenta entrar a una ruta protegida es redirigido a `/login`.
- Un usuario **autenticado sin permiso** ve la página de acceso denegado (403).
- Que un `CLIENTE` solo pueda ver sus propios pedidos **no se puede resolver solo con roles**. El controlador tendrá que comprobar que el pedido pertenece al usuario autenticado y, si no, denegar el acceso.

### PASO 7. API REST de solo lectura

Crea los controladores del API en `controller/api` para separarlos de los controladores de la aplicación web. Recuerda anotarlos con `@RestController`. 

El API es **público (sin autenticación)** y **solo admite peticiones `GET`**.

Estos son los endpoints a los que debe responder:

| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `GET` | `/api/products` | lista de productos (admite `?categoryId=`, `?brandId=` y `?q=`) |
| `GET` | `/api/products/{id}` | detalle de un producto |
| `GET` | `/api/categories` | lista de categorías |
| `GET` | `/api/categories/{id}` | detalle de una categoría |
| `GET` | `/api/categories/{id}/products` | productos de una categoría |
| `GET` | `/api/brands` | lista de marcas |
| `GET` | `/api/tags` | lista de etiquetas |

Requisitos:

1. **No expongas usuarios, contraseñas ni pedidos** a través del API. Fíjate en que existen rutas de `/api` para ellos.
2. **No existe ningún método `POST`, `PUT`, `PATCH` ni `DELETE` bajo `/api`**. Al intentarlo, la respuesta debe ser **405 Method Not Allowed**. No uses Spring Data REST(`@RepositoryRestResource`), porque generaría esos métodos automáticamente. No implementes ningún mecanismo de autenticación para usar el API.
3. Si un recurso no existe, el API responde con un **error 404 y con un cuerpo JSON** (por ejemplo `{"status": 404, "error": "Producto 99 no encontrado"}`). Investiga cómo gestionarlo con un `@RestControllerAdvice`. Las respuestas correctas deben llevar su código correspondiente de tipo **200**, como hicimos con Laravel.
4. Los controladores del API **reutilizan los mismos servicios** que la parte SSR. ¡No dupliques la lógica!

### PASO 8. Testear

Arranca la aplicación ejecutando la clase principal desde tu IDE (o desde un terminal con el comando `mvn spring-boot:run`) y comprueba como mínimo:

1) **Que la web SSR funciona**. Estará escucnado en el navegador web, en la ruta `http://localhost:8080`.

2) **Que el API funciona**. Puedes probar el API también desde el navegador web, puesto que todas las peticiones son GET, pero ya sabes que es más adecuado construir una colección Postman.

### Entrega

La entrega debe cumplir **estrictamente** con estos requisitos. El incumplimiento de cualquiera de ellos conllevará penalización o rechazo de la entrega:

1. **ARCHIVO 1: codigo.zip, código fuente comprimido**: Sube a Moodle Centros un archivo ZIP con tu proyecto. Incluye la colección Postman (archivo .json) con la que hayas probado el API. **NO INCLUYAS la carpeta `/target`**, es muy pesada y no aporta nada al código fuente. (Si la incluyes, serás penalizado).
2. **ARCHIVO 2: video.mp4, vídeo demostrativo**: Graba un vídeo capturando tu pantalla y mostrando el funcionamiento de tu aplicación: el CRUD, el inicio de sesión con los tres roles, un pedido completo y las pruebas del API con Postman (incluido el error `405`). Debes explicarlo **con tu propia voz** (no valen voces sintetizadas o IA). Sube el vídeo a Moodle Centros o sube un enlace a YouTube/Drive, como prefieras.
3. **ARCHIVO 3: repo.txt, link a repositorio público**: Incluye un enlace a tu repositorio **público** en GitHub o GitLab. *Ya sabes: se revisará el historial de commits*.
4. **ARCHIVO 4: conversacion.pdf, conversación con la IA**: Sube un archivo (.pdf, .md, .txt, .odt, .docx) con TODA tu conversación con la IA (no un resumen ni un link). Necesitamos ver cómo has interactuado con la Inteligencia Artificial.
5. **ARCHIVO 5: coleccion.json** en la raíz del proyecto con la colección de Postman para probar el API.
6. **ARCHIVO 6: README.md** en la raíz del proyecto con: requisitos (versión de Java y de MySQL), cómo arrancar la aplicación, los usuarios de prueba con su contraseña y la lista de endpoints del API.

El profesor debe poder descargar tu ZIP (o clonar tu repo) y compilar todo el paquete. **La aplicación debería funcionar inmediatamente** siguiendo únicamente tu README, sin necesidad de tocar nada más.

### Rúbrica de calificación

La práctica se puntúa sobre **100 puntos** (la nota final es la puntuación dividida entre 10). La rúbrica es una **lista de comprobación**: cada criterio tiene unos puntos máximos y se marca así:

- 1 **Cumple**: puntos completos.
- 1/2 **Cumple a medias** (funciona con fallos o está incompleto): la mitad de los puntos.
- 0 **No cumple o no hay evidencia**: 0 puntos.

#### Condiciones eliminatorias

**Recuerda que la defensa del proyecto sin IA es imprescindible para demostrar tu autoría**. Se te citará a través de Moodle para que, en los últimos días del trimestre, y siempre en horario de clases, puedas hacer una defensa oral del proyecto ante el profesor. 

*Si no sabes explicarlo adecuadamente o no te presentas (sin causa debidamente justificada) el día de la defensa, la práctica puede ser dada por no superada*.

#### Criterios de puntuación

**PARTE A. Entrega (10 puntos)**

| | Criterio | Puntos |
| :-: | :--- | :-: | 
| A1 | Se entrega ZIP con `.json` de la colección Postman, sin `/target` y sin contraseñas personales | 2 | 
| A2 | Se entrega `README.md` con instrucciones de arranque, usuarios de prueba y endpoints del API | 3 | 
| A3 | Se entrega vídeo con voz propia que muestra SSR, los tres roles, un pedido y el API | 3 | 
| A4 | Se entrega conversación completa con la IA (`.docx` / `.odt`) | 2 | 

**PARTE B. Control de versiones (10 puntos)**

| | Criterio | Puntos | 
| :-: | :--- | :-: | 
| B1 | Repositorio público y accesible | 2 | 
| B2 | Commits repartidos a lo largo del tiempo de desarrollo (no concentrados en unos pocos días) | 4 | 
| B3 | Commits atómicos con mensajes descriptivos | 4 | 

**PARTE C. Modelo de datos (15 puntos)**

| | Criterio | Puntos | Cómo se comprueba |
| :-: | :--- | :-: | :--- |
| C1 | Las 8 entidades existen y generan sus tablas | 4 | 
| C2 | Relaciones 1:N correctas (anotaciones y FKs) (`Category`, `Brand`, `AppUser`→`Order`, `Order`→`OrderItem`, `Product`→`OrderItem`) | 3 | 
| C3 | Relaciones N:N correctas (tabla pivote) (`Product`–`Tag` y `AppUser`–`Role`) | 4 | 
| C4 | Tipos y restricciones adecuados (`BigDecimal`, `enum`, `unique`, `nullable`, validaciones, etc) | 2 | 
| C5 | Datos iniciales automáticos (3 usuarios, catálogo y 2 pedidos) | 2 | 

**PARTE D. Capas del proyecto (15 puntos)**

| | Criterio | Puntos | 
| D1 | Repositorios con al menos 4 consultas propias que funcionan | 3 | 
| D2 | `OrderService` transaccional con la lógica de negocio correcta (stock, precio guardado, total, cancelación) | 5 | 
| D3 | Controladores solo usan servicios (ningún repositorio) | 3 | 
| D4 | Errores controlados con excepciones propias (borrar una categoría con productos muestra un mensaje, no un error 500) | 2 | 
| D5 | Estructura de paquetes bien organizada | 2 | 

**PARTE E. Vistas y CRUD SSR (15 puntos)**

| | Criterio | Puntos | Cómo se comprueba |
| :-: | :--- | :-: | 
| E1 | CRUD completo de productos | 1,5 
| E2 | CRUD completo de categorías | 1,5 
| E3 | CRUD completo de marcas | 1,5 
| E4 | CRUD completo de etiquetas | 1,5 
| E5 | Pedidos: crear, ver los propios, detalle con total, listado general y cambio de estado | 3 
| E6 | Administración de usuarios completa | 2 | 
| E7 | Template común con fragmentos reutilizados | 2 | 
| E8 | Validación con mensajes de error en los formularios y conservando los datos escritos | 2 |

**PARTE F. Autenticación y autorización (20 puntos)**

| | Criterio | Puntos | 
| :-: | :--- | :-: | 
| F1 | Usuarios y roles en base de datos, contraseñas cifradas con BCrypt | 4 | 
| F2 | Login, logout y registro funcionan | 3 | 
| F3 | La matriz de autorizaciones de la especificación se cumple | 6 | 
| F4 | Menús y botones cambian según el rol | 2 | 
| F5 | Modificar o borrar datos solo con `POST`, token CSRF activo (excepto en `/api`) | 2 | 
| F6 | Un cliente no puede ver los pedidos de otro (403) | 3 |

**PARTE G. API REST (10 puntos)**

| | Criterio | Puntos | 
| :-: | :--- | :-: | 
| G1 | Los 7 endpoints `GET` responden 200 con JSON correcto | 4 | 
| G2 | `POST`, `PUT` y `DELETE` sobre `/api/**` devuelven **405** | 2 | 
| G3 | El API funciona sin iniciar sesión | 1 | 
| G4 | El JSON no contiene datos sensibles ni bucles infinitos | 2 |
| G5 | Los recursos inexistentes devuelven 404 con cuerpo JSON | 1 |

**PARTE H. Calidad del código (5 puntos)**

| | Criterio | Puntos | 
| :-: | :--- | :-: | 
| H1 | Nomenclatura coherente, código legible y sin código repetido ni comentado | 3 | 
| H2 | Sin código sobrante (clases vacías, salidas de depuración, código muerto, imports sin usar...) | 2 | 
