---
layout: page
title: 11.1. De Java a un framework Java
permalink: /introduccion-spring-boot/java-framework-java/
nav_order: 1
has_children: true
parent: 11. Introducción a Spring Boot
grandparent: Programación
---

## 11.1. De Java a un framework Java
{: .no_toc }

- TOC
{:toc}

### 11.1.1. Los límites de la programación clásica

Hasta ahora, durante el curso, hemos trabajado con **aplicaciones Java clásicas**, programas que nosotros controlamos prácticamente desde el principio hasta el final.

Normalmente estas aplicaciones tienen una estructura bastante clara: creamos clases que representan los objetos de nuestro dominio, escribimos métodos que implementan la lógica del programa y, en algún punto, existe un método main() que actúa como puerta de entrada. Cuando ejecutamos el programa, la máquina virtual de Java empieza a ejecutar código desde ahí.

A partir de ese punto todo depende de lo que hayamos programado: creamos objetos, llamamos a métodos, abrimos ficheros, accedemos a bases de datos o mostramos información al usuario.

En muchas de las prácticas que hemos hecho, las aplicaciones también tenían una cierta organización interna. Por ejemplo, cuando trabajamos con bases de datos solemos separar el acceso a los datos utilizando clases tipo DAO (Data Access Object). De esta forma, el código que se encarga de hablar con la base de datos queda separado de la lógica del programa y del interfaz de usuario.

En ese tipo de aplicaciones aparecen elementos bastante habituales:

* Clases y objetos que representan el modelo de datos.
* Un método main() que inicia el programa.
* Clases de acceso a datos (DAO) que se encargan de leer y escribir en la base de datos.
* Algún mecanismo de conexión con la base de datos.
* Una interfaz gráfica de usuario o, a veces, una interfaz de texto.

**Este tipo de arquitectura funciona perfectamente para muchos programas**.

Sin embargo, **cuando queremos construir una aplicación web moderna, el panorama cambia bastante**.

### 11.1.2. Qué es un framework y por qué se usan tanto en el desarrollo web

En una aplicación web ya no tenemos un programa que se ejecuta, hace su trabajo y termina. En su lugar, tenemos **un servidor que está permanentemente escuchando peticiones** que llegan desde navegadores, aplicaciones móviles u otros sistemas.

Esto introduce una serie de problemas nuevos que antes no teníamos que resolver, como:

* Gestionar un servidor HTTP, es decir, un proceso que escuche peticiones de red y responda a ellas.
* Definir rutas (o **endpoints**), que indican qué parte del código se ejecuta cuando llega una determinada petición.
* Convertir datos a JSON y viceversa, porque es el formato más habitual para intercambiar información entre sistemas.
* Conectarse a bases de datos y gestionar transacciones.
* Manejar configuración (puertos, conexiones, credenciales, etc.).
* Administrar dependencias entre distintas librerías.
* Gestionar la autenticación y la seguridad, porque, al ser una aplicación expuesta a una red, va a sufrir ataques con un 100% de probabilidad.

Si intentásemos programar todo esto desde cero cada vez que creamos un proyecto, terminaríamos escribiendo una enorme cantidad de código repetitivo que no tiene que ver con el problema concreto que queremos resolver, sino con los componentes comunes de todas las aplicaciones web.

Y aquí es donde entra en juego una idea fundamental del desarrollo de software moderno: **los frameworks**.

Un framework es, básicamente, un conjunto de herramientas, bibliotecas y convenciones que **nos proporcionan una base sobre la que construir nuestras aplicaciones**. En lugar de empezar desde cero, utilizamos esa base ya preparada, que nos suele dar resueltos esos problemas comunes a todas las aplicaciones.

Gracias a un framework, **muchas tareas complejas o repetitivas ya están hechas antes de empezar**: el servidor web, la gestión de rutas, la conexión con la base de datos, la serialización de datos, etc. De esta forma, el programador puede centrarse en lo realmente importante: la lógica de negocio de su aplicación, que sí es diferente según el problema del que se trate.

### 11.1.3. Spring Framework

En el ecosistema de Java, uno de los frameworks más importantes es **Spring Framework**. Se trata de una plataforma muy amplia que ofrece herramientas para construir aplicaciones empresariales, aplicaciones web, sistemas distribuidos y muchos otros tipos de software.

Con el paso del tiempo, Spring se ha ido haciendo cada vez más potente… y también más complejo y pesado. Para simplificar su uso, apareció **Spring Boot**, que es una forma moderna y mucho más simple de crear aplicaciones basadas en Spring.

Spring Boot automatiza gran parte de la configuración y permite arrancar un proyecto funcional con muy poco código. En pocos minutos podemos tener una aplicación que ya funciona como servidor web y que puede ofrecer servicios a otros programas.

### 11.1.4. Backend, frontend, API web

Si estás metido en el mundillo de la programación pero nunca has hecho desarrollo web, es posible que te suenen estas palabras pero no sepas muy bien lo que significan. Vamos a aclararlas antes de continuar.

* **Frontend**: es la parte que corre en el navegador web (Chrome, Safari, Edge, Firefox…), la que el usuario ve y con la que interactúa: botones, formularios, vistas, animaciones… Es, por tanto, la interfaz de usuario, pero también puede incluir lógica propia para gestionar datos, estados y eventos.
* **Backend**: es el programa que corre en el servidor web. Ahí reside la lógica de negocio, el acceso a bases de datos, la autenticación y todo lo que no se quiere exponer directamente al cliente. Es el núcleo del sistema, pero separado físicamente del resto del programa y accesible solo a través de la red.
* **API web**: el frontend y el backend se ejecutan en ordenadores distintos, con distintos sistemas operativos y suelen estar programados en lenguajes diferentes. ¿Cómo pueden dialogar entre sí para constituir una sola aplicación de cara al usuario? La respuesta es el API web, una especie de “contrato de comunicación” entre el frontend y el backend.

Un caso muy habitual de API web es el **API REST**, un conjunto predefinido de endpoints HTTP (es decir, de URLs) que el frontend invoca para pedir o enviar datos. En lugar de llamar funciones directamente como harías en un programa monolítico, aquí haces peticiones HTTP (GET, POST, etc.) y recibes respuestas (normalmente en formato JSON), desacoplando completamente quién pide (frontend) de quién responde (backend).

En las siguientes secciones veremos cómo Spring Boot nos permite construir este tipo aplicaciones de tipo Backend de una manera mucho más sencilla de lo que sería posible partiendo únicamente de Java “puro”. Nuestro objetivo, desde luego, no es aprender ahora todos los detalles del framework, sino entender las ideas básicas que hay detrás y ver cómo se construye una pequeña API web utilizando estas herramientas.
