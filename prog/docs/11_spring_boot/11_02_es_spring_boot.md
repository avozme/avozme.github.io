---
layout: page
title: 11.2. ¿Qué es Spring Boot?
permalink: /introduccion-spring-boot/es-spring-boot/
nav_order: 2
has_children: true
parent: 11. Introducción a Spring Boot
grandparent: Programación
---

## 11.2. ¿Qué es Spring Boot?
{: .no_toc }

- TOC
{:toc}

**Spring Boot** como una forma simplificada y moderna de utilizar **Spring Framework**. Su objetivo principal es eliminar gran parte de la configuración inicial de Spring y permitirnos disponer de un proyecto funcional en muy poco tiempo.

En lugar de pasar horas preparando el entorno antes de escribir código, con Spring Boot es posible empezar casi inmediatamente a trabajar en la aplicación.

Spring Boot facilita el desarrollo principalmente de tres maneras:

1. **Configura automáticamente muchas cosas**. El framework analiza el proyecto y, a partir de las dependencias que utilizamos, intenta deducir qué configuración es necesaria.
2. **Incluye un servidor web embebido**. Esto significa que no necesitamos instalar ni configurar un servidor externo para ejecutar nuestra aplicación.
3. **Simplifica la gestión de dependencias**, algo que en proyectos Java grandes puede llegar a ser bastante tedioso.

Gracias a estas características, Spring Boot permite crear aplicaciones web y APIs REST de forma muy rápida, con menos código y configuración que en generaciones anteriores de frameworks Java.

Para entender mejor cómo funciona, conviene fijarse en tres ideas fundamentales sobre las que se basa Spring Boot: autoconfiguración, starter dependencies y servidor web embebido.

### 11.2.1. Autoconfiguración

Una de las características más importantes de Spring Boot es la **autoconfiguración**.

La idea es sencilla: el framework **intenta detectar automáticamente qué necesita la aplicación** y configura esos componentes por nosotros.

Por ejemplo, si en el proyecto añadimos una dependencia para trabajar con aplicaciones web, Spring Boot asume que necesitaremos un servidor HTTP y configura automáticamente todo lo necesario para que la aplicación pueda recibir peticiones web.

Del mismo modo, si añadimos dependencias para trabajar con bases de datos, Spring Boot prepara la infraestructura necesaria para gestionar conexiones, transacciones y otras tareas relacionadas.

Esto no significa que no se pueda personalizar la configuración, ni que la autoconfiguración siempre funcione a la perfección. En proyectos reales es bastante habitual que algo falle y haya que configurarlo a mano. Pero lo importante es que no es necesario configurar todo desde cero para empezar a trabajar.

### 11.2.2. Starter dependencies

Otro concepto muy importante en Spring Boot es el de **starter dependencies**.

En proyectos Java tradicionales, cuando queremos añadir una nueva funcionalidad solemos tener que incluir varias librerías distintas. A veces estas librerías dependen a su vez de otras, lo que puede generar configuraciones bastante complejas que se intentan gestionar con gestores de proyectos como Maven.

Spring Boot simplifica este proceso agrupando **conjuntos de dependencias que suelen utilizarse juntas**. Estos conjuntos se llaman **starters**.

Por ejemplo, existe un starter específico para desarrollar aplicaciones web. Al incluir ese starter en el proyecto, automáticamente se añaden todas las librerías necesarias para construir un backend HTTP utilizando Spring.

En lugar de tener que investigar qué dependencias necesitamos una por una, basta con incluir el starter adecuado y Spring Boot se encarga del resto.

### 11.2.3. Servidor web embebido

En las aplicaciones web Java tradicionales era necesario instalar y configurar un servidor de aplicaciones por separado. Uno de los más conocidos es **Tomcat**.

Después de compilar nuestra aplicación, normalmente se generaba un archivo especial (un archivo WAR) que debía desplegarse dentro de ese servidor para poder ejecutarse.

Spring Boot cambia completamente esta forma de trabajar. Las aplicaciones creadas con Spring Boot **incluyen un servidor web embebido dentro del propio programa**. Esto significa que no necesitamos instalar nada adicional.

Cuando ejecutamos la aplicación, el propio programa arranca su servidor web interno y empieza a aceptar peticiones HTTP. Desde el punto de vista del desarrollador, esto hace que trabajar con aplicaciones web sea mucho más sencillo: basta con ejecutar el proyecto como cualquier otra aplicación Java.

Este servidor embebido, que suele ser Tomcat (aunque hay otros), no solo se usa en desarrollo, sino que también, cada vez más, se usa en producción.

### 11.2.4. Estructura mínima de un proyecto con Spring Boot

Un proyecto básico de Spring Boot tiene una estructura bastante sencilla.

Dentro del proyecto encontramos dos directorios principales:

* **src/main/java**, que contiene el código Java de la aplicación. Aquí suele existir una **clase principal** que sirve como punto de entrada de la aplicación, de forma similar al main() que hemos utilizado hasta ahora. La diferencia es que, en este caso, esa clase no solo inicia nuestro código, sino que también pone en marcha todo el entorno de Spring Boot, incluido el servidor web y los componentes necesarios para la aplicación.
* **src/main/resources**, donde se colocan archivos con las vistas HTML, archivos de configuración y otros recursos, como imágenes o archivos js o css.

A partir de esa estructura básica iremos añadiendo nuestras clases, controladores, servicios y repositorios, que son los elementos que realmente implementarán la lógica del sistema.

En las siguientes secciones veremos cómo se organiza una aplicación Spring Boot y qué papel cumple cada una de estas piezas.
