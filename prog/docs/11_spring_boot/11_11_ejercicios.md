---
layout: page
title: 11.11. Ejercicios propuestos
permalink: /introduccion-spring-boot/ejercicios/
nav_order: 11
has_children: true
parent: 11. Introducción a Spring Boot
grandparent: Programación
---

## 11.11. Ejercicios propuestos

#### Academia de idiomas: gestión de cursos y estudiantes

Vamos a crear una **pequeña aplicación web SSR** (server-sider rendering) con Spring Boot que **gestione los estudiantes y cursos** de una **academia de idiomas**.

Los alumnos de la academia se podrán inscribir en cursos, y podremos consultar, crear, actualizar y eliminar tanto estudiantes como cursos mediante el típico CRUD.

Aunque el ejercicio sea sencillo, toca muchos conceptos importantes de Spring Boot: entidades, relaciones, repositorios, servicios, controladores, vistas y endpoints HTTP.

##### Objetivos

1. Crear dos entidades relacionadas: Estudiante y Curso (en los apuntes solo hemos visto cómo crear una entidad. Crear dos es igual, pero tendrás que investigar cómo relacionar una con otra)
2. Aprender a crear relaciones de muchos a muchos (un estudiante puede estar en varios cursos, y un curso puede tener varios estudiantes).
3. Construir repositorios JPA para acceder a los datos de cada tabla.
4. Implementar la lógica de negocio en servicios.
5. Exponer endpoints para cada entidad.
6. Construir las vistas de entrada de datos y de salida de datos (form/list)
7. Probar la aplicación.

##### PASO 0. Crear un proyecto Spring Boot

Crea un proyecto Spring Boot nuevo con Visual Studio Code. Utiliza **Spring Initializr**, la herramienta que permite generar automáticamente la estructura básica del proyecto.

*(Si es la primera vez, es posible que necesites instalar el plugin de Spring Initializr en tu VS Code)*

Durante la creación del proyecto tendrás que responder a varias preguntas: versión de Spring (da un poco igual para lo que vamos a hacer), lenguaje base (elige Java), nombre del paquete, etc.

**IMPORTANTE**: cuando te pregunte qué dependencias quieres instalar, asegúrate de marcar:

* Spring Web
* Spring Data JPA
* MySQL (H2 es más ligero, pero solo sirve para pruebas y sus datos se destruyen al terminar. Usaremos MySQL o MariaDB, que son viejos conocidos)
* Thymeleaf

##### PASO 1. Definición de las tablas y creación de entidades

**Tabla estudiantes** (entidad Estudiante)

* id → clave primaria, autoincrementable
* nombre → no nulo
* apellido → no nulo
* email → no nulo, único
* fechaNacimiento → puede ser nula
* relación con cursos → muchos a muchos

**Tabla cursos** (entidad Curso)

* id → clave primaria, autoincrementable
* nombre → no nulo
* descripcion → puede ser nula
* relación con estudiantes → muchos a muchos

**Relación cursos-estudiantes**: se trata de una relación N:N (muchos a muchos), porque un curso puede tener muchos estudiantes y cada estudiante puede estar matriculado en varios cursos.

**PISTA**: Investiga sobre la estrategia **@ManyToMany** para almacenar la relación N:N entre cursos y estudiantes. Hibernate generará automáticamente la tabla intermedia.

##### PASO 2. Repositorios

Crea dos repositorios que extiendan JpaRepository:

* EstudianteRepository
* CursoRepository

Con esto Spring Boot te proporcionará automáticamente los métodos findAll(), findById(), save() y deleteById(), entre otros, para cada entidad.

##### PASO 3. Servicios

Cada entidad tendrá su service para encapsular la “lógica de negocio”, es decir, la lógica de esa entidad.

El servicio **EstudianteService** debe permitir:

* Obtener todos los estudiantes
* Obtener un estudiante por id
* Crear o actualizar un estudiante
* Eliminar un estudiante
* Inscribir un estudiante en un curso
* Retirar un estudiante de un curso

El servicio **CursoService** hará algo similar para los cursos.

##### PASO 4. Controladores

En este paso vamos a crear los controladores que se encargarán de recibir las peticiones HTTP, interactuar con los servicios y devolver las vistas con Thymeleaf.

Crearemos dos controladores, y cada uno gestionará las operaciones CRUD con una entidad, así como las relaciones entre entidades.

* EstudianteController
* CursoController

**4.A) EstudianteController**

Este controlador manejará todas las operaciones relacionadas con los estudiantes. Atenderá estos endpoints:

GET /estudiantes: Muestra la lista de todos los estudiantes.

GET /estudiantes/{id}: Muestra el detalle de un estudiante concreto (incluyendo sus cursos).

GET /estudiantes/nuevo: Muestra el formulario para crear un nuevo estudiante.

POST /estudiantes: Procesa el formulario y guarda un nuevo estudiante.

GET /estudiantes/editar/{id}: Muestra el formulario para editar un estudiante existente.

POST /estudiantes/{id}: Actualiza los datos de un estudiante.

GET /estudiantes/eliminar/{id}: Elimina un estudiante y redirige al listado.

POST /estudiantes/{estudianteId}/cursos/{cursoId}: Inscribe un estudiante en un curso.

POST /estudiantes/{estudianteId}/cursos/{cursoId}/eliminar: Retira un estudiante de un curso.

**4.B) CursoController**

Este controlador gestionará todas las operaciones relacionadas con los cursos, con estos endpoints:

GET /cursos: Muestra la lista de todos los cursos.

GET /cursos/{id}: Muestra el detalle de un curso (incluyendo sus estudiantes).

GET /cursos/nuevo: Muestra el formulario para crear un nuevo curso.

POST /cursos: Procesa el formulario y guarda un nuevo curso.

GET /cursos/editar/{id}: Muestra el formulario para editar un curso existente.

POST /cursos/{id}: Actualiza los datos de un curso.

GET /cursos/eliminar/{id}: Elimina un curso y redirige al listado.

Notas importantes:

* Los controladores deben usar anotaciones como @Controller y @RequestMapping. Para manejar formularios, se usarán @ModelAttribute. Para parámetros en la URL, se utilizará @PathVariable. Revisa el ejemplo resuelto de los apuntes para tener algo en lo que basarte. ¡No le pidas el código resuelto a una IA! Funcionará, pero no habrás aprendido nada.
* Tras operaciones POST, es recomendable hacer redirect (vuelve a mirar el código de ejemplo)
* Envía datos a las vistas usando el objeto Model.

##### PASO 5. Crear las vistas

En este paso vamos a crear las 6 vistas que necesita esta aplicación, utilizando Thymeleaf. Estas vistas permitirán al usuario interactuar con la aplicación desde el navegador, mostrando datos y proporcionando formularios para crear y editar entidades.

**5.A) Vistas de Estudiantes**

**Vista 1. estudiantes/list.html:** Muestra una tabla con todos los estudiantes, con links para Ver detalle, Editar, Eliminar, Añadir

**Vista 2. estudiantes/detail.html**: Muestra la información completa de un estudiante (nombre, apellido, email, fecha de nacimiento, lista de cursos en los que está inscrito). También tendrá un link para inscribir al estudiante en un nuevo curso y otro para eliminar inscripción de un curso

**Vista 3. estudiantes/form.html**: Formulario para crear o editar un estudiante. El mismo formulario servirá tanto para crear como para editar.

**5.B) Vistas de Cursos**

**Vista 4. cursos/list.html**: Muestra una tabla con todos los cursos, más links para Ver detalle, Editar, Eliminar y Crear nuevo.

**Vista 5. cursos/detail.html**: Muestra la información completa de un curso (nombre, descripción, lista de estudiantes inscritos)

**Vista 6. cursos/form.html**: Formulario para crear o editar un curso.

##### PASO 6. Configuración de la aplicación

Debes editar *application.properties* para configurar los parámetros mínimos de la aplicación:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/mi_db
spring.datasource.username=tu_usuario
spring.datasource.password=tu_password
pring.jpa.database-platform=org.hibernate.dialect.MySQL8Dialect
spring.jpa.hibernate.ddl-auto=update
```

##### PASO 7. Probar la aplicación

Para ejecutar la aplicación, desde Visual Studio Code, localiza la clase principal del proyecto (la que contiene **@SpringBootApplication** y el método main()) y ejecútala. VSCode debió escribirla para ti al crear el proyecto, y su contenido debe ser algo así:

```java
@SpringBootApplication
public class AcademiaApplication {  // Puedes ponerle otro nombre
    public static void main(String[] args) {
        SpringApplication.run(AcademiaApplication.class, args);
    }
}
```

¡OJO! Si has elegido MySQL o MariaDB como base de datos, **tendrás que poner en marcha el servidor de MySQL por tu cuenta**. Spring Boot tiene un servidor web embebido, pero no un servidor de MySQL.

Si todo está correcto, el servidor arrancará, normalmente en el puerto 8080. Abre tu navegador y entra en la dirección:

```text
http://localhost:8080/estudiantes
```

o en:

```text
http://localhost:8080/cursos
```
