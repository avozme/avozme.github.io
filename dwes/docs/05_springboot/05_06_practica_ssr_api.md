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

### Objetivos

- Configurar un proyecto Spring Boot con MySQL, Spring Web, Spring Data JPA, Thymeleaf, Validation y Spring Security.
- Modelar 8 entidades con relaciones 1:N y N:N.
- Implementar repositorios, servicios (con lógica de negocio real) y controladores, manteniendo las capas separadas.
- Construir las vistas Thymeleaf para el CRUD del catálogo, los pedidos y la administración de usuarios.
- Implementar autenticación con usuarios en base de datos, contraseñas cifradas y autorización por roles.
- Exponer un API REST de solo lectura usando DTOs, sin autenticación y rechazando `POST`, `PUT` y `DELETE`.

### Uso de la Inteligencia Artificial (IA)

Puedes y debes usar la IA para ayudarte, pero, como en ocasiones anteriores, de forma **ética y eficiente**:

1. **Construye pieza a pieza**: empieza por la entidad, luego el repositorio, luego el servicio, luego el controlador, luego la vista. No pidas todo a la vez.
2. **Entiende cada línea**: si la IA te genera una anotación que no reconoces, investiga y aprender qué hace. Explícaselo a la IA con tus propias palabras para que te confirme que lo has entendido bien. Tendrás que explicar partes de tu proyecto en la defensa durante el examen.
3. **Presta especial atención a la seguridad**: es la parte donde más fácil es copiar código que "funciona" sin saber por qué. Tendrás que saber explicar qué hace cada regla de `SecurityConfig`, qué es BCrypt y qué es el token CSRF.

> **¡ATENCIÓN!**
> Recuerda que se realizarán preguntas sobre el código entregado en encuentros con el profesor o durante el examen trimestral. No superar esta fase implica suspender la práctica.

### Modelo de datos

La aplicación tendrá 8 entidades:

| Entidad | Campos principales | Relaciones |
| :--- | :--- | :--- |
| `Category` | `id`, `name` (único), `description` | 1:N con `Product` |
| `Brand` | `id`, `name` (único), `country` | 1:N con `Product` |
| `Tag` | `id`, `name` (único) | N:N con `Product` |
| `Product` | `id`, `name`, `description` (puede ser nulo), `price`, `stock` | N:1 con `Category` y `Brand`; N:N con `Tag`; 1:N con `OrderItem` |
| `Role` | `id`, `name` (`ADMIN`, `GESTOR`, `CLIENTE`) | N:N con `AppUser` |
| `AppUser` | `id`, `username` (único), `email` (único), `password` (hash BCrypt), `enabled` | N:N con `Role`; 1:N con `Order` |
| `Order` | `id`, `createdAt`, `status` (enum) | N:1 con `AppUser`; 1:N con `OrderItem` |
| `OrderItem` | `id`, `quantity`, `unitPrice` | N:1 con `Order` y con `Product` |

Notas importantes:

- `price` y `unitPrice` serán `BigDecimal` (no `Double`: no se usan decimales en coma flotante para dinero porque pueden perder precisión).
- `status` será un `enum` (`PENDING`, `CONFIRMED`, `SHIPPED`, `CANCELLED`) guardado con `@Enumerated(EnumType.STRING)`.
- `Order` es una palabra reservada de SQL: usa `@Table(name = "orders")`. Por la misma razón, `AppUser` usará la tabla `app_users`.
- `unitPrice` guarda el precio del producto **en el momento de la compra** (si el producto cambia de precio después, el pedido no debe cambiar).
- Todas las entidades deben llevar las restricciones adecuadas (`@NotBlank`, `@NotNull`, `@Min`, `@Positive`, `@Email`, `unique = true`, ...).

### PASO 0. Crear el proyecto

Crea un proyecto nuevo con Spring Initializr (desde VS Code o desde [start.spring.io](https://start.spring.io/)) con estas dependencias:
- Spring Web
- Spring Data JPA
- MySQL Driver
- Thymeleaf
- Spring Security
- Validation (no la hemos visto en los apuntes)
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
spring.datasource.url=jdbc:mysql://localhost:3306/tienda_spring?createDatabaseIfNotExist=true
spring.datasource.username=root
spring.datasource.password=${DB_PASSWORD:tu_password}
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Con `createDatabaseIfNotExist=true` la base de datos `tienda_spring` se crea sola al arrancar: así el profesor no tendrá que crearla a mano. Indica en tu `README.md` qué usuario y contraseña de MySQL esperas (por defecto, `root` y la contraseña que hayas puesto como valor por defecto en `${DB_PASSWORD:...}`).

> **ATENCIÓN:** Spring Boot tiene su propio servidor web emebebido, pero **no tiene servidor MySQL**. Tienes que configurar y poner en marcha el tuyo. Te aconsejo que uses Docker (o Docker Compose) para levantarlo (ver tema 1, apartado 1.2). Opcionalmente, puedes levantar un PHPMyAdmin para tener un cliente con el que testear esa base de datos.


*Recuerda no subir a GitHub contraseñas reales de tu máquina. Usa una contraseña de pruebas sencilla y documéntala.*

### PASO 2. Entidades

Crea las 8 entidades de la tabla del apartado "Modelo de datos" en el paquete `model`.

Requisitos:
- Todas con `id` de tipo `Long`, clave primaria autoincrementable.
- Define bien **quién es el propietario** de cada relación (`mappedBy`) y qué entidad lleva la clave ajena.
- Las relaciones N:N (`Product`–`Tag` y `AppUser`–`Role`) usan `@ManyToMany` con `@JoinTable`.
- En la relación `Order` → `OrderItem`, usa borrado en cascada (`cascade = CascadeType.ALL`) con `orphanRemoval = true`.
- Evita relaciones bidireccionales innecesarias, porque son más lentas. Pregúntate siempre si realmente necesitas navegar en las dos direcciones.

Hibernate creará las tablas automáticamente al arrancar la aplicación. Comprueba en MySQL que se han creado **8 tablas de entidades más 2 tablas intermedias** (`product_tags` y `user_roles`, o como las hayas llamado).

### PASO 3. Repositorios y Servicios

**Repositorios** (extienden `JpaRepository<Entidad, Long>`). Además de los métodos heredados, necesitarás al menos añadir estas consultas propias:

- En `ProductRepository`: buscar por categoría, buscar por marca y buscar por nombre que contenga un texto (ignorando mayúsculas).
- En `AppUserRepository`: buscar por `username`; comprobar si existe un `username` o un `email`.
- En `RoleRepository`: buscar por nombre.
- En `OrderRepository`: pedidos de un usuario ordenados por fecha descendente.

**Servicios**:

- Implementa `CategoryService`, `BrandService`, `TagService` y `ProductService` con los métodos `findAll()`, `findById()`, `save()` y `delete()`.
- En `UserService` debes registrar un usuario nuevo (con rol `CLIENTE` y contraseña cifrada con BCrypt), listar usuarios, cambiar roles y activar/desactivar.
- El servicio `OrderService` contiene la **lógica de negocio** de los pedidos. Debe ser `@Transactional` y cumplir estas reglas:
  - Al crear un pedido, comprobar que hay `stock` suficiente de cada producto; si no, lanzar una excepción propia.
  - Descontar el `stock` y guardar en cada línea el `unitPrice` actual del producto.
  - Calcular el total del pedido (no se guarda: se calcula).
  - Al cancelar un pedido en estado `PENDING`, devolver el `stock`.
- No se puede borrar una categoría, marca o etiqueta que tenga productos asociados. El servicio lanzará en ese caso una excepción propia y el controlador mostrará un mensaje de error al usuario (no una página de error genérico tipo "error 500" del servidor).

**Datos iniciales**: crea una clase `DataInitializer` para que, si la base de datos está vacía, inserte:

- Los 3 roles y 3 usuarios de prueba (contraseñas cifradas con BCrypt): `admin` (rol `ADMIN`), `gestor` (rol `GESTOR`) y `cliente` (rol `CLIENTE`).
- Al menos 4 categorías, 4 marcas, 6 etiquetas y 12 productos (con sus etiquetas).
- Al menos 2 pedidos de ejemplo para el usuario `cliente`.

Así la aplicación **funciona nada más arrancar**, sin tener que cargar datos a mano. Es el equivalente a los *seeders* de Laravel.

### PASO 4. Controladores SSR

Crea los controladores en `controller.web`. Recuerda que **ningún controlador debe usar un repositorio directamente**, solo los servicios.

**CONTROLADOR `CategoryController`** (ruta base `/categories`):

| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `GET` | `/categories` | lista de categorías |
| `GET` | `/categories/nuevo` | formulario nueva categoría |
| `POST` | `/categories/guardar` | guardar (con validación) |
| `GET` | `/categories/editar/{id}` | formulario editar |
| `POST` | `/categories/eliminar/{id}` | eliminar |

**CONTROLADOR `BrandController`** (`/brands`) y **`TagController`** (`/tags`): los mismos endpoints que `CategoryController`.

**CONTROLADOR `ProductController`** (ruta base `/products`):
- Los mismos endpoints que `CategoryController`, pero para productos.
- `GET /products` admite los parámetros opcionales `?categoryId=` y `?q=` para filtrar por categoría y buscar por nombre.
- El formulario incluye un `<select>` para la categoría, otro para la marca y un grupo de casillas (`checkbox`) o un `<select multiple>` para las etiquetas.

> **Recurda que** el borrado **no debe hacerse con `GET`**. Una petición `GET` nunca debe modificar datos (un navegador, un buscador o un enlace precargado podrían borrar cosas sin querer... o de forma malintencionada). Todo lo que crea, modifica o elimina datos usa `POST`. Desde Thymeleaf, se hace con un `<form>` con `th:action`, porque, a diferencia de `action`, ya incluye automáticamente el token CSRF.

**CONTROLADOR `OrderController`** (ruta base `/pedidos`):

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
- `GET /login`: formulario de inicio de sesión.
- `GET /registro` y `POST /registro`: alta de un nuevo usuario (siempre con rol `CLIENTE`, con validación: usuario y email únicos, contraseña mínima de 6 caracteres).
- `GET /acceso-denegado`: página que se muestra cuando falta permiso (403).

**CONTROLADOR `UserAdminController`** (ruta base `/admin/usuarios`):
- `GET /admin/usuarios`: lista de usuarios con sus roles.
- `GET /admin/usuarios/editar/{id}`: formulario para cambiar los roles de un usuario.
- `POST /admin/usuarios/guardar`: guardar los roles.
- `POST /admin/usuarios/{id}/activar`: activar o desactivar la cuenta. Un administrador no puede desactivarse a sí mismo.

### PASO 5. Vistas Thymeleaf

Crea las vistas en `src/main/resources/templates/`:

- `fragments/layout.html`: fragmentos reutilizables (cabecera con menú de navegación y pie). **Todas las vistas deben reutilizarlos**; no se copia y pega el menú en cada página.
- `index.html`: página de inicio.
- `login.html` y `registro.html`.
- `error/403.html` (o la vista de `/acceso-denegado`).
- `categories/list.html` y `categories/form.html`: tabla con todas las categorías y formulario para crear y editar (el mismo, como en Laravel).
- `brands/list.html` y `brands/form.html`.
- `tags/list.html` y `tags/form.html`.
- `products/list.html`: tabla con nombre, precio, stock, categoría, marca y etiquetas de cada producto, más el filtro por categoría y el buscador.
- `products/form.html`: formulario con los `<select>` de categoría y marca y la selección de etiquetas.
- `orders/new.html`, `orders/mine.html`, `orders/detail.html` y `orders/list.html`.
- `admin/users/list.html` y `admin/users/form.html`.

Requisitos de las vistas:
- Los formularios muestran los **mensajes de error de validación** junto a cada campo (`th:errors`) y conservan lo que el usuario había escrito.
- Tras guardar o eliminar, se redirige y se muestra un mensaje de confirmación (por ejemplo, con `RedirectAttributes`).
- Los menús, enlaces y botones **se muestran u ocultan según el rol** del usuario con `sec:authorize` (por ejemplo, el botón "Eliminar" solo lo ve un `ADMIN`). Ocultar un botón no sustituye a proteger la ruta: ambas cosas son obligatorias.

### PASO 6. Autenticación y autorización (OBLIGATORIO)

Añade una clase `SecurityConfig` en el paquete `config` y configura Spring Security con **usuarios guardados en la base de datos** (no en memoria) y contraseñas cifradas con **BCrypt** (no se permite `{noop}`).

Necesitarás:

1. Un `PasswordEncoder` (`BCryptPasswordEncoder`).
2. Un `UserDetailsService` propio que cargue el `AppUser` por `username` y traduzca sus roles a `GrantedAuthority` (`ROLE_ADMIN`, `ROLE_GESTOR`, `ROLE_CLIENTE`). Una cuenta con `enabled = false` no puede iniciar sesión.
3. Un `SecurityFilterChain` con el formulario de login propio, el logout y las reglas de acceso.

Esqueleto de partida (debes completar la matriz de permisos; **el orden de las reglas importa**: Spring aplica la primera que coincida, así que van de la más concreta a la más general):

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/", "/login", "/registro", "/acceso-denegado", "/css/**").permitAll()
                .requestMatchers("/api/**").permitAll()
                // TODO: reglas de /products/nuevo, /products/editar/**, /products/guardar ... (GESTOR, ADMIN)
                // TODO: reglas de eliminar (solo ADMIN)
                // TODO: reglas de /pedidos/** y /admin/**
                .requestMatchers(HttpMethod.GET, "/products", "/categories", "/brands", "/tags").permitAll()
                .anyRequest().authenticated()
            )
            .csrf(csrf -> csrf.ignoringRequestMatchers("/api/**"))
            .formLogin(form -> form.loginPage("/login").defaultSuccessUrl("/", true).permitAll())
            .logout(logout -> logout.logoutSuccessUrl("/").permitAll())
            .exceptionHandling(ex -> ex.accessDeniedPage("/acceso-denegado"));
        return http.build();
    }
}
```

> El `csrf.ignoringRequestMatchers("/api/**")` es necesario para que una petición `POST` al API llegue a Spring MVC y reciba un **405 Method Not Allowed** (el método no existe) en lugar de un 403 de CSRF. En el resto de la aplicación el CSRF **debe seguir activado**.

**Matriz de acceso que debe cumplir la aplicación:**

| Recurso | Anónimo | `CLIENTE` | `GESTOR` | `ADMIN` |
| :--- | :---: | :---: | :---: | :---: |
| Inicio, `/login`, `/registro` | ✅ | ✅ | ✅ | ✅ |
| `GET /products`, `/categories`, `/brands`, `/tags` (listados) | ✅ | ✅ | ✅ | ✅ |
| `GET /api/**` | ✅ | ✅ | ✅ | ✅ |
| Crear y editar productos, categorías, marcas y etiquetas (`nuevo`, `editar`, `guardar`) | ❌ | ❌ | ✅ | ✅ |
| Eliminar productos, categorías, marcas y etiquetas (`eliminar`) | ❌ | ❌ | ❌ | ✅ |
| Hacer pedidos (`/pedidos/nuevo`, `/pedidos/guardar`) y ver `/pedidos/mis` | ❌ | ✅ | ❌ | ❌ |
| Ver el detalle de un pedido (`/pedidos/{id}`) | ❌ | Solo los suyos | ✅ | ✅ |
| Cancelar un pedido (`/pedidos/{id}/cancelar`) | ❌ | Solo los suyos y en `PENDING` | ✅ | ✅ |
| Listado de todos los pedidos y cambio de estado | ❌ | ❌ | ✅ | ✅ |
| Administración de usuarios (`/admin/**`) | ❌ | ❌ | ❌ | ✅ |

Comportamiento esperado:
- Un usuario **no autenticado** que intenta entrar a una ruta protegida es redirigido a `/login`.
- Un usuario **autenticado sin permiso** ve la página de acceso denegado (403).
- Que un `CLIENTE` solo pueda ver sus propios pedidos **no se puede resolver solo con roles**: el servicio o el controlador debe comprobar que el pedido pertenece al usuario autenticado y, si no, denegar el acceso.

### PASO 7. API REST de solo lectura

Crea los controladores del API en `controller.api` con `@RestController`. El API es **público (sin autenticación)** y **solo admite `GET`**.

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

1. **No se devuelven entidades, sino DTOs** (por ejemplo, `record ProductDto(Long id, String name, String description, BigDecimal price, int stock, String category, String brand, List<String> tags)`). Así se evitan los bucles infinitos de las relaciones bidireccionales y no se filtra información interna.
2. **Nunca se exponen usuarios, contraseñas ni pedidos** a través del API. No existen rutas de `/api` para ellos.
3. **No existe ningún método `POST`, `PUT`, `PATCH` ni `DELETE` bajo `/api`**. Al intentarlo, la respuesta debe ser **405 Method Not Allowed**. No uses Spring Data REST (`@RepositoryRestResource`), porque generaría esos métodos automáticamente.
4. Si un recurso no existe, el API responde **404 con un cuerpo JSON** (por ejemplo `{"status": 404, "error": "Producto 99 no encontrado"}`), gestionado con un `@RestControllerAdvice`. Las respuestas correctas llevan **200**.
5. Los controladores del API **reutilizan los mismos servicios** que la parte SSR (no se duplica la lógica).

### PASO 8. Testear

Arranca la aplicación ejecutando la clase principal desde tu IDE (o con `mvn spring-boot:run`) y comprueba como mínimo:

**Web SSR** (en el navegador, `http://localhost:8080`):
- Sin iniciar sesión: puedes ver `/products`, pero `/products/nuevo` te redirige a `/login`.
- Como `cliente` (`cliente` / `cliente123`): puedes crear un pedido y ver `/pedidos/mis`; `/products/nuevo` te lleva a la página 403.
- Como `gestor` (`gestor` / `gestor123`): puedes crear y editar productos, pero no ves el botón de eliminar; `POST` a `eliminar` da 403.
- Como `admin` (`admin` / `admin123`): puedes eliminar y entrar en `/admin/usuarios`.

**API** (con el navegador o con `curl`):

```bash
curl -i http://localhost:8080/api/products          # 200 y JSON
curl -i http://localhost:8080/api/products/9999     # 404 y JSON de error
curl -i -X POST   http://localhost:8080/api/products   # 405
curl -i -X PUT    http://localhost:8080/api/products/1 # 405
curl -i -X DELETE http://localhost:8080/api/products/1 # 405
```

### Entrega

La entrega debe cumplir **estrictamente** con estos requisitos. El incumplimiento de cualquiera de ellos conllevará penalización o rechazo de la entrega:

1. **Código fuente comprimido**: Sube a Moodle Centros un archivo ZIP con tu proyecto. **EXCEPTUANDO la carpeta `/target`**. (Si la incluye, serás penalizado).
2. **Vídeo demostrativo**: Graba un vídeo capturando tu pantalla y demostrando el funcionamiento de tu aplicación: el CRUD, el inicio de sesión con los tres roles, un pedido completo y las pruebas del API (incluido el `405`). Debes explicarlo **con tu propia voz** (nada de voces sintetizadas o IA). Sube el vídeo a Moodle Centros o un enlace a YouTube/Drive, como prefieras.
3. **Repositorio público**: Incluye un enlace a tu repositorio público en GitHub o GitLab. *Se revisará el historial de commits*.
4. **Conversación con la IA**: Sube un archivo .docx o .odt con TODA tu conversación con la IA. Necesitamos ver cómo has interactuado con la Inteligencia Artificial.
5. **README.md** en la raíz del proyecto con: requisitos (versión de Java y de MySQL), cómo arrancar la aplicación, los usuarios de prueba con su contraseña y la lista de endpoints del API.
6. **Reproducibilidad**: El profesor descargará tu ZIP (o clonará tu repo) y compilará todo el paquete. **La aplicación debe funcionar inmediatamente** siguiendo únicamente tu README, sin necesidad de tocar nada más (la base de datos se crea sola y los datos iniciales se cargan solos).

### Rúbrica de calificación

La práctica se puntúa sobre **100 puntos** (la nota final es la puntuación dividida entre 10). La rúbrica es una **lista de comprobación**: cada criterio tiene unos puntos máximos y se marca así:

- ✔ **Cumple**: puntos completos.
- ½ **Cumple a medias** (funciona con fallos o está incompleto): la mitad de los puntos.
- ✘ **No cumple o no hay evidencia**: 0 puntos.

#### Condiciones para aprobar (se comprueban antes de puntuar)

| Condición | Si no se cumple |
| :--- | :--- |
| **Defensa sin IA superada**: el alumno explica y defiende su código en la prueba oral y/o escrita (ver preguntas orientativas al final). | **Práctica suspensa**, sea cual sea la puntuación. |
| **La aplicación compila y arranca** siguiendo el README. | La nota máxima será **4**. |
| **No hay uso fraudulento** (código copiado de otro alumno, vídeo con voz sintetizada, conversación con la IA falsa o incompleta). | Práctica suspensa y, además, el criterio A4 o A5 se puntúa con 0. |

#### Criterios de puntuación

**A. Entrega y reproducibilidad (10 puntos)**

| | Criterio | Puntos | Cómo se comprueba |
| :-: | :--- | :-: | :--- |
| A1 | ZIP sin `/target` y sin contraseñas personales | 1 | Abrir el ZIP |
| A2 | Compila y arranca con la base de datos y los datos iniciales creados automáticamente | 4 | Ejecutar siguiendo el README |
| A3 | `README.md` con arranque, usuarios de prueba y endpoints del API | 2 | Leer el README |
| A4 | Vídeo con voz propia que muestra SSR, los tres roles, un pedido y el API | 2 | Ver el vídeo |
| A5 | Conversación completa con la IA (`.docx` / `.odt`) | 1 | Abrir el archivo |

**B. Control de versiones (10 puntos)**

| | Criterio | Puntos | Cómo se comprueba |
| :-: | :--- | :-: | :--- |
| B1 | Repositorio público y accesible | 2 | Abrir el enlace |
| B2 | Al menos 15 commits repartidos en al menos 3 días distintos (no un único commit final) | 4 | Historial de commits |
| B3 | Mensajes de commit descriptivos (no "cambios", "asdf", "final2") | 2 | Historial de commits |
| B4 | `.gitignore` correcto (sin `target/`, sin archivos del IDE) | 2 | Ver el repositorio |

**C. Modelo de datos (15 puntos)**

| | Criterio | Puntos | Cómo se comprueba |
| :-: | :--- | :-: | :--- |
| C1 | Las 8 entidades existen y generan sus tablas | 4 | Mirar MySQL o el paquete `model` |
| C2 | Relaciones 1:N correctas (`Category`, `Brand`, `AppUser`→`Order`, `Order`→`OrderItem`, `Product`→`OrderItem`) | 3 | Revisar anotaciones y claves ajenas |
| C3 | Relaciones N:N correctas con tabla intermedia (`Product`–`Tag` y `AppUser`–`Role`) | 4 | Revisar tablas intermedias |
| C4 | Tipos y restricciones adecuados (`BigDecimal`, `enum`, `unique`, `nullable`, validaciones) | 2 | Revisar entidades |
| C5 | Datos iniciales automáticos (3 usuarios, catálogo y 2 pedidos) | 2 | Arrancar con la base vacía |

**D. Capas del proyecto (15 puntos)**

| | Criterio | Puntos | Cómo se comprueba |
| :-: | :--- | :-: | :--- |
| D1 | Repositorios con al menos 4 consultas propias que funcionan | 3 | Revisar `repository` |
| D2 | `OrderService` transaccional con la lógica de negocio (stock, precio guardado, total, cancelación) | 5 | Hacer un pedido con más cantidad que stock y cancelar otro |
| D3 | Los controladores solo usan servicios (ningún repositorio en `controller`) | 3 | Revisar los `import` y atributos de los controladores |
| D4 | Errores controlados con excepciones propias (borrar una categoría con productos muestra un mensaje, no un error 500) | 2 | Probar el borrado |
| D5 | DTOs en el API y estructura de paquetes organizada (`web` / `api`, `dto`, `exception`) | 2 | Revisar paquetes |

**E. Vistas y CRUD SSR (15 puntos)**

| | Criterio | Puntos | Cómo se comprueba |
| :-: | :--- | :-: | :--- |
| E1 | CRUD completo de productos, categorías, marcas y etiquetas (1,5 puntos cada uno) | 6 | Crear, editar y eliminar en cada uno |
| E2 | Pedidos: crear, ver los propios, detalle con total, listado general y cambio de estado | 3 | Probar el flujo |
| E3 | Administración de usuarios (listar, cambiar roles, activar/desactivar) | 2 | Probar como `admin` |
| E4 | Plantilla común con fragmentos reutilizados (menú y pie) | 2 | Revisar `fragments` y su uso |
| E5 | Validación con mensajes de error en los formularios (`th:errors`) y conservando los datos escritos | 2 | Enviar formularios vacíos o erróneos |

**F. Autenticación y autorización (20 puntos)**

| | Criterio | Puntos | Cómo se comprueba |
| :-: | :--- | :-: | :--- |
| F1 | Usuarios y roles en base de datos, contraseñas cifradas con BCrypt (la columna `password` no es legible) | 4 | Mirar la tabla de usuarios |
| F2 | Login, logout y registro funcionan (el registro crea un `CLIENTE`) | 3 | Probar |
| F3 | La matriz de acceso se cumple: redirección a `/login` si no hay sesión y 403 si falta permiso | 6 | Probar 6 rutas con distintos roles (ver prueba rápida) |
| F4 | Menús y botones cambian según el rol (`sec:authorize`) | 2 | Entrar con cada rol |
| F5 | Modificar o borrar datos solo con `POST` y token CSRF activo (fuera de `/api`) | 2 | Revisar los formularios y que ningún `GET` modifique datos |
| F6 | Un `CLIENTE` no puede ver los pedidos de otro (403 o equivalente) | 3 | Entrar como `cliente` en el pedido de otro usuario |

**G. API REST de solo lectura (10 puntos)**

| | Criterio | Puntos | Cómo se comprueba |
| :-: | :--- | :-: | :--- |
| G1 | Los 7 endpoints `GET` responden 200 con JSON correcto y los filtros funcionan | 4 | `curl` o navegador |
| G2 | `POST`, `PUT` y `DELETE` sobre `/api/**` devuelven **405** | 2 | `curl -X` |
| G3 | El API funciona sin iniciar sesión | 1 | `curl` sin cookies |
| G4 | El JSON no contiene datos sensibles ni bucles infinitos (solo DTOs; no hay usuarios ni pedidos) | 2 | Leer el JSON |
| G5 | Los recursos inexistentes devuelven 404 con cuerpo JSON | 1 | Pedir un id que no existe |

**H. Calidad del código (5 puntos)**

| | Criterio | Puntos | Cómo se comprueba |
| :-: | :--- | :-: | :--- |
| H1 | Nomenclatura coherente, código legible y sin código repetido ni comentado | 3 | Revisar 3 o 4 clases |
| H2 | Sin código sobrante (clases vacías, `System.out.println` de depuración, imports sin usar) | 2 | Revisar el proyecto |

#### Resumen para anotar la nota

| Bloque | Máximo | Obtenido |
| :--- | :-: | :-: |
| A. Entrega y reproducibilidad | 10 | |
| B. Control de versiones | 10 | |
| C. Modelo de datos | 15 | |
| D. Capas del proyecto | 15 | |
| E. Vistas y CRUD SSR | 15 | |
| F. Autenticación y autorización | 20 | |
| G. API REST de solo lectura | 10 | |
| H. Calidad del código | 5 | |
| **TOTAL** | **100** | |

**Nota final = Total ÷ 10**, aplicando las condiciones para aprobar. Ejemplo: 78 puntos con la defensa superada → 7,8. Con 78 puntos pero defensa no superada → suspenso.

#### Prueba rápida de corrección (≈10 minutos)

Para el profesorado, esta secuencia comprueba casi todos los criterios sin tener que leer todo el código:

1. Descomprimir, seguir el README y arrancar con la base de datos vacía (A1, A2, A3, C5).
2. Mirar las tablas en MySQL: 8 entidades, 2 tablas intermedias y contraseñas cifradas (C1, C3, F1).
3. Sin sesión: abrir `/products` (debe verse) y `/products/nuevo` (debe redirigir a `/login`) (F3).
4. Como `cliente`: hacer un pedido que supere el stock (debe fallar con mensaje) y otro válido; abrir `/products/nuevo` (403) y el pedido de otro usuario (403) (D2, F3, F6).
5. Como `gestor`: crear un producto con datos erróneos (errores en el formulario) y uno correcto; comprobar que no hay botón de eliminar (E1, E5, F4).
6. Como `admin`: eliminar una categoría con productos (mensaje, no error 500) y entrar en `/admin/usuarios` (D4, E3).
7. Ejecutar los `curl` del PASO 8: 200, 404 con JSON y 405 en `POST`, `PUT` y `DELETE` (G1–G5).
8. Revisar el historial de Git y abrir 3 o 4 clases al azar (B1–B4, D1, D3, D5, H1, H2).

#### Preguntas orientativas para la defensa

El profesor elegirá algunas de estas (u otras similares) sobre el código entregado. Para superar la defensa hay que responder con soltura a la mayoría:

- ¿Qué diferencia hay entre autenticación y autorización? ¿Dónde se ve en tu código?
- ¿Por qué se guarda la contraseña con BCrypt y no cifrada o en texto plano?
- ¿Qué es el token CSRF y por qué el borrado se hace con `POST` y no con `GET`?
- ¿Por qué el orden de las reglas en `authorizeHttpRequests` es importante?
- ¿Por qué ocultar un botón con `sec:authorize` no es suficiente para proteger una ruta?
- ¿Quién es el propietario de la relación N:N entre `Product` y `Tag`? ¿Dónde está la clave ajena en una relación 1:N?
- ¿Por qué `OrderItem` guarda su propio `unitPrice` y por qué `OrderService` es `@Transactional`?
- ¿Por qué el API devuelve DTOs y no entidades? ¿Qué pasaría si devolvieras `AppUser` directamente?
- ¿Por qué el API responde 405 a un `POST` y qué hace falta en `SecurityConfig` para que sea 405 y no 403?