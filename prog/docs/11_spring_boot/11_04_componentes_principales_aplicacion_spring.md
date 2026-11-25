---
layout: page
title: 11.4. Componentes principales de una aplicación Spring
permalink: /introduccion-spring-boot/componentes-principales-aplicacion-spring/
nav_order: 4
has_children: true
parent: 11. Introducción a Spring Boot
grandparent: Programación
---

## 11.4. Componentes principales de una aplicación Spring
{: .no_toc }

- TOC
{:toc}

Una vez creado el proyecto y entendido cómo se pone en marcha una aplicación Spring Boot, el siguiente paso es comprender **cómo se organiza el código dentro de la aplicación**.

Aunque Spring permite muchas formas diferentes de estructurar un proyecto, la mayoría de aplicaciones web siguen una **arquitectura bastante clara basada en capas**. Esta organización ayuda a separar responsabilidades y hace que el código sea más fácil de mantener y entender.

En el pequeño proyecto que construiremos más adelante (un CRUD sencillo) utilizaremos una estructura muy habitual en aplicaciones Spring tipo SSR, formada por estos componentes:

* Modelos (Entity, Repository, Service)
* Vistas
* Controladores

Cada uno de estos elementos cumple una función concreta dentro de la aplicación, dentro de lo que se conoce como patrón MVC (Modelo-Vista-Controlador), un patrón de arquitectura muy popular en aplicaciones web.

### 11.4.1. Controller: el punto de entrada de las peticiones

Los controllers son las clases que **reciben las peticiones** que llegan desde el exterior de la aplicación.

Cuando un navegador, una aplicación móvil o cualquier otro programa envía una petición HTTP al servidor, Spring necesita saber qué parte del código debe ejecutarse para responder a esa petición. Esa tarea corresponde a los controllers.

Por ejemplo, imaginemos una aplicación que gestiona usuarios. Podríamos tener rutas como:

* **GET /usuarios** (en el navegador veríamos algo como **https://servidor.com/usuarios**)
* **GET /usuarios/3** (en el navegador veríamos algo como **https://servidor.com/usuarios/3**)
* **POST /usuarios** (en el navegador se vería igual que GET /usuarios, pero internamente http diferenciará entre GET y POST)

Cada una de estas peticiones sería gestionada por un método dentro de un controller, porque cada una espera una cosa distinta del servidor:

* **GET /usuarios** espera que el servidor responda con la lista de todos los usuarios
* **GET /usuarios/3** espera que el servidor responda con los datos detallados del usuario con id 3
* **POST /usuarios** espera que el servidor almacene un usuario nuevo (POST debe ir acompañado de los datos de ese usuario nuevo para que el servidor sepa qué tiene que guardar)

Por tanto, el controller no actuará igual si le llega una petición que si le llega otra. Actúa como una especie de “puerta de entrada” al sistema: recibe la petición que sea, procesa los datos que llegan en ella y decide qué código ejecutar.

Sin embargo, el controller no debería contener toda la lógica de la aplicación. Su función principal es coordinar la petición y delegar el trabajo en otras partes del sistema. Ahí entra el juego el siguiente componente.

### 11.4.2. Service: la lógica de negocio

La lógica principal de la aplicación suele colocarse en las clases llamadas **services**.

Un servicio contiene las reglas que determinan cómo funciona el sistema. Es lo que solemos llamar el **modelo** en una **arquitectura MVC** (modelo-vista-controlador).

Por ejemplo, un modelo o service puede encargarse de:

* crear un usuario nuevo
* decidir qué datos deben validarse
* decidir qué operaciones se realizan antes de guardar cierta información en la base de datos
* decidir cómo se combinan distintas consultas

El controller recibe la petición HTTP, pero normalmente delega el trabajo real en un servicio.

Por ejemplo, un  flujo de ejecución típico podría ser:

* **Vista**: El usuario escribe los datos de un nuevo usuario en un formulario de “alta de usuarios” (vista) y pulsa el botón “Enviar”. Los datos del formulario se envían por POST al servidor.
* **Controlador**: El controller recibe la petición POST /usuario para crear un usuario nuevo (junto con los datos del usuario) y llama a un método del servicio (o modelo) que se encargará realmente de crear el usuario.
* **Modelo**: El servicio (modelo) ejecuta la lógica necesaria para crear el usuario, incluyendo el acceso a la base de datos para guardar los datos.

Separar esta lógica en una capa de servicios ayuda a mantener el código organizado y permite reutilizar esa lógica desde distintos lugares si fuera necesario.

### 11.4.3. Repository: acceso a los datos

El service no accede directamente a la base de datos, sino que existe otra capa encargada de ello: la capa **repository**.

Su función es **leer y escribir información en las tablas de la base de datos**. En otras palabras, es la parte de la aplicación que se comunica directamente con el sistema de persistencia. Es muy similar al **ORM** que ya hemos utilizado en nuestras aplicaciones (Hibernate/JPA).

Spring Boot generará automáticamente todas las operaciones necesarias para persistir y consultar nuestros datos, como *findAll(),* *findById(), save()* o *delete()*, lo que reduce considerablemente la cantidad de código que necesitamos escribir.

### 11.4.4. Entity: representación de los datos

El último componente del **modelo** es la entidad o **Entity**.

Una entity es **una clase que representa una tabla de la base de datos**. Como hacíamos en nuestras aplicaciones Java con Hibernate/JPA, vamos.

Por ejemplo, si tenemos una tabla llamada usuarios, solemos tener también una clase Java llamada Usuario. Los atributos de esa clase se corresponden con las columnas de la tabla.

Estas clases permiten trabajar con los datos de la base de datos utilizando objetos Java en lugar de manipular directamente filas y columnas.

En aplicaciones que utilizan JPA y frameworks como Hibernate, las entities suelen estar asociadas a tablas mediante anotaciones que indican cómo se relacionan los campos de la clase con las columnas de la base de datos.

### 11.4.5. Vistas: ¿cómo se muestra todo esto?

Cuando el controlador recibe una petición (por ejemplo, GET /usuarios, es decir, “dame todos los usuarios”), lo normal es que le pida al modelo la lista de usuarios.

Pero, una vez que obtiene un List\<Usuario>, ¿qué hace con esos datos? El controlador tiene dos opciones:

* **Enviárselos al cliente** (navegador web) en forma de datos planos, normalmente formateados en JSON. Esto es lo que se hace en las aplicaciones SPA, donde correcta la visualización de los datos se delega al navegador web.
* **Generar una vista HTML** con esos datos y devolverla al navegador web lista para mostarla. Así, el navegador no tiene que hacer nada, salvo recibir un HTML ya construido y mostrárselo al usuario final.

Nosotros, en este primer ejemplo, vamos a hacer esto último, es decir, **generar un HTML con los datos**. Y aquí es donde entran en juego las **vistas**, que son páginas web escritas con **HTML entremezclado con Java**, de manera que las variables Java pueden usarse para crear ese HTML.

Para lograr este efecto, Spring Boot utiliza un **motor de plantillas** llamado **Thymeleaf** que veremos en funcionamiento un poco más adelante.

### 11.4.6. Cómo trabajan juntas todas las capas

Cuando una aplicación Spring Boot está en funcionamiento, las capas suelen colaborar siguiendo un flujo bastante claro.

De forma simplificada, el proceso suele ser algo así:

1. **Vista**: el usuario interactúa con la vista y lanza una petición al servidor.
2. **Controlador**: El controller recibe una petición HTTP y decide a qué método del service hay que llamar.
3. **Modelo (I)**: El service ejecuta la lógica necesaria.
4. **Modelo (II)**: El service llama al repository para leer o escribir datos.
5. **Modelo (III)**: El repository accede a la base de datos utilizando las entities.
6. **Controlador**: El controller recibe los datos del Modelo y se los pasa a una vista
7. **Vista**: La vista genera el código HTML con los datos solicitados y los envía al navegador web, de manera que el usuario final puede verlos.

Esta separación en capas permite organizar el código de forma más clara, facilita las pruebas y hace que cada parte del sistema tenga una responsabilidad bien definida.

En el ejemplo práctico que veremos más adelante utilizaremos exactamente esta estructura. A través de un pequeño CRUD podremos observar cómo cada uno de estos componentes participa en el funcionamiento de una aplicación Spring Boot sencilla.

Una última aclaración: recuerda que **la capa “vista” podría no existir**. Depende de si estamos construyendo una aplicación web tipo SSR (server-side rendering) o tipo SPA (single page application), o incluso un API, que ni siquiera tiene interfaz de usuario y solo recibe y envía datos a otras aplicaciones.

(Estas arquitecturas más complejas de aplicaciones las trabajarás el curso que viene).
