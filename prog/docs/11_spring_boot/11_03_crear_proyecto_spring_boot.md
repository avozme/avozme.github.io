---
layout: page
title: 11.3. Crear un proyecto Spring Boot
permalink: /introduccion-spring-boot/crear-proyecto-spring-boot/
nav_order: 3
has_children: true
parent: 11. Introducción a Spring Boot
grandparent: Programación
---

## 11.3. Crear un proyecto Spring Boot
{: .no_toc }

- TOC
{:toc}

Crear un proyecto nuevo con Spring Boot, como hemos dicho, es muy rápido, y en pocos minutos podemos tener una aplicación lista para ejecutarse.

En esta sección veremos cómo se crea un proyecto Spring Boot típico, qué elementos contiene y cuál es el papel de la clase principal que inicia la aplicación.

### 11.3.1. Generación del proyecto con Spring Initializr

La forma más habitual de crear un proyecto Spring Boot es utilizando **Spring Initializr**, una herramienta que permite generar automáticamente la estructura básica de un proyecto. Podemos lanzarla desde la línea de comandos o en su versión online (https://start.spring.io/). O, más fácil aún, ejecutarla desde nuestro entorno de desarrollo como **IntelliJ IDEA** o **Visual Studio Code**.

El funcionamiento de Sprint Initializr es bastante sencillo: te hace algunas preguntas sobre tu aplicación y genera un proyecto listo para descargar o abrir en el entorno de desarrollo.

Entre los datos que tendremos que indicar están el nombre del proyecto, el grupo o paquete base, la versión de Java y, sobre todo, las **dependencias** que queremos incluir. Estas dependencias determinarán qué tipo de aplicación vamos a construir.

### 11.3.2. Dependencias habituales en aplicaciones backend

Para el ejemplo que construiremos más adelante, utilizaremos estas dependencias comunes en aplicaciones backend con Spring Boot (es decir, esto es lo que le diremos a Spring Initializr que vamos a necesitar):

* **Spring Web**: Esta dependencia incluye todo lo necesario para crear aplicaciones web y APIs REST. Añade las herramientas que permiten definir rutas HTTP, recibir peticiones y devolver respuestas en formato JSON.
* **Spring Data JPA**: Esta dependencia proporciona integración con JPA (Java Persistence API), una tecnología que facilita el acceso a bases de datos relacionales. Gracias a Spring Data JPA es posible trabajar con bases de datos utilizando objetos Java, evitando gran parte del código repetitivo asociado a las consultas SQL.
* **H2 o MySQL**: También necesitaremos una base de datos. Para proyectos pequeños o pruebas suele utilizarse H2, una base de datos muy ligera que puede ejecutarse dentro del propio proyecto. En aplicaciones más reales es habitual utilizar sistemas como MySQL u otros gestores de bases de datos relacionales.
* **Thymeleaf**: Fundamental para renderizar el HTML en el lado del servidor y construir una aplicación SSR 100% funcional por sí misma, sin ningún componente adicional en el lado del cliente (ver explicación en el apartado siguiente)
* **Lombok (opcional)**: Lombok es una librería que ayuda a reducir código repetitivo en las clases Java. Por ejemplo, puede generar automáticamente métodos como getters, setters o constructores. No es imprescindible para trabajar con Spring Boot, pero puede resultar útil para simplificar algunas clases.

### 11.3.3. ¿SSR o SPA? El motor de plantillas Thymeleaf

Las aplicaciones web puede funcionar de tres formas principalmente:

* **Aplicación SSR** (Server-Side Rendering): el servidor hace todo el trabajo y genera el HTML que se verá en el cliente. Es la forma clásica y más sencilla para aprender.
* **Aplicación SPA** (Sigle Page Application): el servidor solo envía datos al navegador web, que se encarga de renderizarlos y “montarlos” para que se vean bien con Javascript o algún framework como Angular, React o Vue. Es la forma que ha estado de moda desde 2015, más o menos, porque resulta más interactiva para el usuario. Pero estas aplicaciones son más difíciles de montar y mantener.
* **Enfoque híbrido**: en la actualidad, se está imponiendo un enfoque híbrido, en el que la página se “monta” en el servidor pero se renderiza en el cliente.

Durante el segundo curso trabajarás con los tres enfoques pues, de hecho, ese es el propósito principal de segundo curso. Para esta primera aproximación, construiremos una aplicación SSR, que es la manera más fácil de crear una webapp 100% funcional sin complicarnos demasiado (y sigue siendo, además, una solución completamente profesional)

Pues bien, para renderizar el HTML en el servidor necesitamos **Thymeleaf**, un componente de Spring Boot que se encarga de ello. Por eso debes incluirlo como dependencia al crear el proyecto. En cambio, si tu proyecto fuera de tipo SPA, Thymeleaf no te haría falta para nada, pero necesitarías crear un segundo proyecto en paralelo con Angular, React o Vue para poder ver las pantallas de tu aplicación.

### 11.3.4. Estructura básica del proyecto

Una vez generado el proyecto, veremos que tiene una estructura bastante clara.

**src/main/java**

Aquí está **todo el código fuente en Java** de la aplicación: entidades, controladores, servicios, repositorios, etc.

**src/main/resources**

Aquí se almacenan el resto de recursos: archivos de configuración, plantillas, imágenes o cualquier otro recurso necesario.

Si nuestra aplicación es de tipo SSR (como, de hecho, es nuestro caso), aquí se almacenarán también las **vistas HTML**.

Uno de los archivos más importantes que aparece también aquí es **application.properties.** Se utiliza para definir los parámetros de configuración de la aplicación, como el puerto del servidor web, la conexión con la base de datos u otras propiedades específicas de Spring. Aunque en proyectos sencillos puede tener muy pocas líneas, en aplicaciones más grandes puede llegar a contener bastante configuración.

### 11.3.5. La clase principal de la aplicación

Dentro del proyecto encontraremos también una **clase especial** que actúa como **punto de entrada** de la aplicación. Un **ejemplo típico** sería el siguiente:

```java
@SpringBootApplication
public class AplicacionApplication {

    public static void main(String[] args) {
        SpringApplication.run(AplicacionApplication.class, args);
    }

}
```

A primera vista puede parecer una clase Java normal con un método main(). Sin embargo, esta clase tiene un papel muy importante. La anotación **@SpringBootApplication** indica a Spring que esta es la clase principal del proyecto y que desde aquí debe iniciarse el entorno de Spring Boot.

Observa que, cuando ejecutamos el método main(), se llama al método **SpringApplication.run(...)**. Este método arranca todo el sistema de Spring Boot: inicia el servidor web embebido, analiza las clases del proyecto, crea los objetos necesarios y conecta entre sí los distintos componentes de la aplicación.

En otras palabras, Spring arranca la aplicación por nosotros y prepara todo el entorno necesario para que funcione.

### 11.3.6. Inversion of Control (IoC)

La **inversión de control** o **IoC** es un comportamiento muy importante en el funcionamiento de Spring. Vamos a explicarla de manera sencilla.

En una aplicación Java tradicional, nosotros solemos crear los objetos manualmente. Por ejemplo:

```java
UsuarioDAO dao = new UsuarioDAO();
UsuarioService servicio = new UsuarioService(dao);
```

El propio código decide cuándo y cómo se crean los objetos, y también se encarga de conectarlos entre sí.

**En Spring, el enfoque es diferente**. En lugar de que el programador cree los objetos manualmente, **es el framework quien se encarga de hacerlo**. Spring analiza las clases del proyecto, crea las instancias necesarias y las conecta automáticamente.

Esto significa que, en lugar de preocuparnos por construir y enlazar todos los componentes de la aplicación, podemos centrarnos en definir qué hace cada parte del sistema. Spring se ocupa del resto. Esto es lo que se conoce como “inversion of control” o IoC: el control sobre qué objetos se crean y en qué orden pasa de manos del programador a manos del framework.

Esta idea, que puede parecer un poco abstracta al principio, es una de las claves del funcionamiento de Spring Boot y de muchos frameworks modernos. En las siguientes secciones veremos cómo se aplica en la práctica cuando empezamos a construir los distintos componentes de nuestra aplicación.
