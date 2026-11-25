---
layout: page
title: 11.6. Configuración básica de Spring Boot
permalink: /introduccion-spring-boot/configuracion-basica-spring-boot/
nav_order: 6
has_children: true
parent: 11. Introducción a Spring Boot
grandparent: Programación
---

## 11.6. Configuración básica de Spring Boot
{: .no_toc }

- TOC
{:toc}

Una de sus características más apreciadas de Spring Boot es la enorme cantidad de **configuración automática** que realiza. De hecho, ese es uno de los objetivos de los framework.

Aun así, hay ciertos parámetros básicos que tienes que definir explícitamente. Muchos de ellos se almacenan juntos, en un archivo de configuración llamado ***application.properties***.

En este archivo se definen cosas como qué base de datos debe conectarse la aplicación, qué puerto usar, cómo gestionar las tablas, etc.

Vamos a ver los parámetros imprescindibles que tenemos que configurar en *application.properties* para que una aplicación Spring Boot, como el API REST que acabamos de crear, pueda conectarse a una base de datos y trabajar con ella.

### 11.6.1. El archivo application.properties

El archivo *application.properties* se guarda en **src/main/resources**. Si lo abres, te encontrarás con un montón de parámetros definidos como **parejas clave = valor**. Algo así:

```properties
spring.datasource.url=jdbc:mysql://localhost/test
spring.datasource.username=root
spring.datasource.password=1234
spring.jpa.hibernate.ddl-auto=update
```

* **spring.datasource** indica a Spring Boot cómo conectarse a la base de datos
  * **spring.datasource.url=jdbc:mysql://localhost/test** → define la dirección de la base de datos (tipo de base de datos, servidor y nombre de la base de datos)
  * **spring.datasource.username=root** → define el nombre del usuario de la base de datos
  * **spring.datasource.password=1234** → define… bueno, ya te lo imaginas, ¿no?
* **spring.jpa.hibernate.ddl-auto=update** permite que Spring, con Hibernate, genere automáticamente las tablas de la base de datos, si no existen.

Hibernate tomará como referencia las Entities que hayamos definido y creará las tablas a partir de ahí. El valor “update” implica que, si hacemos un cambio en una Entity, Hibernate modificará también la estructura de la tabla. Por lo tanto:

* si la tabla no existe → Hibernate la crea
* si añadimos un campo nuevo → Hibernate añade la columna
* si modificamos la entidad → Hibernate intenta adaptar la tabla

Esto resulta extremadamente útil durante el desarrollo, ya que evita tener que crear manualmente las tablas cada vez que cambiamos el modelo de datos.

ddl-auto admite otros valores distintos de “update”, como:

* **none** → No realiza cambios en la base de datos
* **validate** → Comprueba que la estructura coincide
* **update** → Actualiza la estructura si es necesario
* **create** → Elimina y vuelve a crear las tablas
* **create-drop** → Crea las tablas al iniciar y las borra al cerrar

Durante el desarrollo suele utilizarse update o create. En entornos de producción (cuando una aplicación ya está online y funcionando), normalmente se emplea none o validate.
