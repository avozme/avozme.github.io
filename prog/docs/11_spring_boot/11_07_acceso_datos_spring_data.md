---
layout: page
title: 11.7. Acceso a datos con Spring Data JPA
permalink: /introduccion-spring-boot/acceso-datos-spring-data/
nav_order: 7
has_children: true
parent: 11. Introducción a Spring Boot
grandparent: Programación
---

## 11.7. Acceso a datos con Spring Data JPA
{: .no_toc }

- TOC
{:toc}

Hasta ahora, hemos visto diferentes formas de acceder a una base de datos desde Java:

* Utilizando JDBC directamente (método tradicional)
* Empleando patrones como DAO (método mejorado)
* Apoyándonos en herramientas ORM como Hibernate (método moderno)

En todos los casos, aparece siempre la misma idea: **necesitamos que una parte del programa se encargue de comunicarse con la base de datos**. Cuando trabajamos con Spring Boot, esa parte es el **Spring Data JPA**.

Spring Data JPA es una extensión del ecosistema Spring que **facilita enormemente el acceso a bases de datos** relacionales **utilizando JPA** (Java Persistence API). Su principal objetivo es reducir al mínimo el código necesario para realizar operaciones comunes con la base de datos. Spring Data JPA trabaja con Hibernate y lo hace aún más sencillo de usar.

Spring Data JPA no es Hibernate, pero se parece bastante. De hecho, es una evolución de Hibernate, así que todo te sonará bastante familiar.

### 11.7.1. Cómo se hacía tradicionalmente

Si repasas cómo funcionaban nuestras clases DAO, verás que, para acceder a la base de datos, había que realizar varias tareas repetitivas. Por ejemplo, para una consulta SELECT típica era necesario:

1. Escribir la consulta SQL que queríamos ejecutar.
2. Abrir una conexión con la base de datos.
3. Crear un PreparedStatement y ejecutar la consulta.
4. Recorrer el ResultSet para convertir los resultados en objetos Java (tal vez ArrayList)
5. Cerrar los recursos utilizados.

Incluso si utilizamos frameworks ORM, seguimos escribiendo bastante código repetitivo para gestionar estas operaciones.

En proyectos pequeños esto puede ser manejable, pero en aplicaciones más grandes genera mucho código repetitivo, lo que aumenta la complejidad del sistema y dificulta inútilmente su mantenimiento.

### 11.7.2. La idea de Spring Data JPA

Spring Data JPA intenta resolver este problema con una idea bastante simple: **generar automáticamente gran parte del código de acceso a datos**.

En lugar de escribir clases completas que implementen las operaciones básicas, el programador solo necesita definir una interfaz que represente el repositorio de una entidad.

Por ejemplo, para una **tabla usuarios**, definiríamos un interface **UsuarioRepository**:

```java
public interface UsuarioRepository extends JpaRepository<Usuario, Long> {
}
```

* Usuario es la Entity en la que se quiere implementar el interface. ¡No tienes que hacer nada más! Spring Boot SPA se encargará de implementarlo por ti.
* Long es el tipo de datos de la clave primara de Usuario.

A primera vista puede parecer una tontería sorprendentemente simple. No hay métodos, no hay consultas SQL, no hay código que abra conexiones con la base de datos. ¿Para qué narices sirve definir ese interface?

Sencillo: a partir de ese simple interface, **Spring Data JPA generará una implementación completa del código de acceso a datos para la entidad Usuario** y, por tanto, para la tabla usuarios con la que está mapeada.

A partir de ahora, en la clase Usuario tienes disponibles un montón de métodos para acceso a datos. Los vemos a continuación.

### 11.7.3. Operaciones que se generan automáticamente

Cuando una interfaz hace **extends JpaRepository**, Spring crea automáticamente una serie de métodos que permiten realizar muchas operaciones comunes sobre la base de datos. Entre ellos, están estos métodos:

* save() → guarda un objeto en la base de datos
* findAll() → devuelve todos los registros
* findById() → busca un registro por su identificador
* delete() → elimina un registro

¿Te suenan? Son los típicos métodos que, con esos nombres u otros parecidos, generábamos en nuestros objetos DAO en Java tradicional. Ahora Spring Data JPA los genera para nosotros y no tenemos que escribirlos.

Por ejemplo, en nuestro service UsuarioService, podremos escribir llamadas como estas y funcionarán a la perfección:

```java
usuarioRepository.save(usuario);
List<Usuario> usuarios = usuarioRepository.findAll();
```

Spring generará internamente las instrucciones SQL necesarias, abrirá y cerrará conexiones y, en definitiva, gestionará la interacción con la base de datos. El programador puede desentenderse de todos esos detalles repetitivos y centrarse en la lógica de su problema.
