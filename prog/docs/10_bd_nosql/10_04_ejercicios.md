---
layout: page
title: 10.4. Ejercicios propuestos
permalink: /acceso-bd-nosql/ejercicios/
nav_order: 4
has_children: true
parent: 10. Acceso a bases de datos NoSQL
grandparent: Programación
---

## 10.4. Ejercicios propuestos

#### Ejercicio 1: ORM (Hibernate/JPA)

Queremos programar un pequeño programa que permita **registrar casos policiales** y los **sospechosos** asociados a cada caso.

Para ello vamos a usar **Hibernate/JPA (Jakarta)**, de modo que la persistencia deje de depender de SQL manual y pase a gestionarse mediante entidades Java.

En este pequeño ejercicio vamos a ver en la práctica cómo Hibernate se encarga de muchas de las tareas que antes hacíamos “a mano” con JDBC y el patrón DAO.

##### Base de datos

Los **delitos** registrados por nuestro programa pueden ser de muchos tipos: fraudes, accesos ilegales, sobornos, etc. Cada caso puede tener varios **sospechosos** asociados y cada sospechoso pertenece a un único caso.

Por tanto, la base de datos contiene dos tablas:

* **casos**(id\_caso#, titulo, descripcion, fecha\_apertura)
* **sospechosos**(id\_sospechoso#, nombre, alias, nivel\_riesgo (BAJO, MEDIO, ALTO), id\_caso)

Hay una relación de 1:N entre casos y sospechosos

##### Qué debe hacer el programa

Vamos a escribir una pequeña aplicación Java (en modo texto o gráfica, según el tiempo que tengas disponible para hacerlo) que permita a la unidad policial gestionar la información de los casos utilizando Hibernate/JPA.

El objetivo principal es mapear las tablas a entidades Java y trabajar con ellas, dejando que Hibernate se encargue de las consultas y la persistencia.

##### Paso 1: Configurar VS Code

Debes configurar VS Code para usar Hibernate en un proyecto Maven. Basta con añadir unas cuantas dependencias al **pom.xml** que hayas generado con un arquetipo de VS Code (como el de JavaFX).

```xml
<dependencies>
    <!-- Hibernate -->
    <dependency>
        <groupId>org.hibernate.orm</groupId>
        <artifactId>hibernate-core</artifactId>
        <version>6.4.4.Final</version>
    </dependency>

    <!-- JPA (Jakarta) -->
    <dependency>
        <groupId>jakarta.persistence</groupId>
        <artifactId>jakarta.persistence-api</artifactId>
        <version>3.1.0</version>
    </dependency>

    <!-- Base de datos MySQL (podría ser cualquier otra) -->
    <dependency>
       <groupId>com.mysql</groupId>
       <artifactId>mysql-connector-j</artifactId>
       <version>8.3.0</version>
    </dependency>
</dependencies>
```

Por supuesto, si necesitas otras dependencias (como las de JavaFX), debes tenerlas reseñadas en esta sección también.

##### Paso 2: Crear las entidades

Crea las clases **Caso** y **Sospechoso** y añádeles las anotaciones de Hibernate/JPA necesarias (como @Entity, @Id, etc.) para convertirlas en entidades. Revisa los apuntes si no sabes cómo hacerlo. Recuerda que hay un ejemplo completo resuelto con una entidad Alumno.

La relación entre ambas debe representarse como una colección de sospechosos en la clase Caso, mientras que la clase Sospechoso tendrá una referencia al Caso al que pertenece. Es decir:

```java
class Caso {
   @OneToMany(mappedBy="caso", cascade=CascadeType.ALL, orphanRemoval=true)
   private List<Sospechoso> listaSospechosos = new ArrayList<>();
   ...resto de la clase...
}
class Sospechoso {
   @ManyToOne
   @JoinColumn(name="id_caso")
   private Caso caso;
   ...resto de la clase...
}
```

##### Paso 3: Configurar Hibernate y crear un EntityManager

Debes configurar Hibernate creando el archivo **persistence.xml**. No dudes en pedírselo a tu IA preferida (para eso sí puedes y debes usarla)

Además, tendrás que crear un **EntityManager** y, antes de ello, un **EntityManagerFactory** en modo Singleton (solo debe existir un objeto de este tipo en toda la aplicación). Revisa los apuntes si no recuerdas cómo se hace.

* Esto debes hacerlo en tu clase principal (la que tenga el main()) o, alternativamente, en tu controlador (si estás haciendo una aplicación gráfica)
* Recuerda que el EntityManager es el que se encargará de conectarse con MySQL y generar el SQL necesario para que tu programa trabaje con la base de datos.

Revisa los apuntes del tema para ver cómo hacer todo esto.

##### Paso 4: Programar las funciones del programa

La aplicación debe ofrecer un pequeño menú (en consola o gráfico) con varias operaciones que usarán Hibernate:

**1) Registrar un nuevo caso**: El usuario introduce el título, la descripción y la fecha de apertura. El programa crea la entidad Caso y la guarda en la base de datos.

**2) Añadir sospechosos a un caso**. El usuario selecciona un caso existente e introduce datos de un sospechoso (nombre, alias, nivel de riesgo). El sospechoso queda asociado al caso correspondiente. Esto permitirá comprobar que la relación entre entidades funciona correctamente.

**3) Consultar un caso y sus sospechosos**. El usuario introduce el identificador de un caso y el programa muestra la información del caso y la lista de sospechosos asociados.

**4) Listar todos los casos**. El programa muestra todos los casos registrados y cuántos sospechosos tiene cada uno.

Cada una de estas funcionalidades debe programarse en un método de tu clase Main (si es una aplicación de consola) o de tu controlador (si es una aplicación JavaFX o Swing)

##### Mejoras opcionales

Si terminas rápido y quieres profundizar un poco más, puedes añadir alguna de estas ampliaciones:

* **completar el CRUD básico** de las dos tablas, es decir, permitir mostrar todo, buscar, insertar, modificar y eliminar tanto casos sueltos como sospechosos.
* **haz un interfaz gráfico con JavaFX** (si no lo has hecho ya)
* **permitir eliminar sospechosos de un caso** (ahora se puede añadir, sospechosos a un caso pero no eliminar)
* **implementar una consulta para listar todos los sospechosos de un riesgo seleccionado** (ALTO/MEDIO/BAJO)
* **permitir ordenar los casos** por fecha de apertura
* **añadir un campo “estado”** al caso (ABIERTO / CERRADO)
* si no lo habías hecho antes, usa enums para el riesgo de los sospechosos (ALTO/MEDIO/BAJO) y para el estado del caso (ABIERTO/CERRADO).

#### Ejercicio 2: NoSQL (MongoDB)

***¡¡¡¡ESTE EJERCICIO NO HAY QUE HACERLO ESTE AÑO!!!!***

Vamos a desarrollar, solo para probar cómo funciona MongoDB desde Java, una pequeña herramienta utilizada para **registrar incidencias de tráfico**.

No vamos a construir una aplicación compleja ni un modelo sofisticado, puesto que eso excede a los propósitos de nuestra asignatura. La idea es simplemente entender cómo se trabaja con documentos almacenados en una colección y hacer un par de experimentos rápidos.

##### Supuesto práctico

Imaginemos que, cada vez que ocurre una incidencia en el tráfico durante el turno de vigilancia de una patrulla de la policía local, la patrulla registra esa incidencia.

No todas las incidencias tienen exactamente la misma información, pero normalmente incluyen datos como:

* tipo de incidente
* lugar
* descripción breve
* matrícula del vehículo implicado
* agente que lo registró
* nivel de prioridad

En MongoDB, estos datos se almacenarán como documentos dentro de una colección.

La **colección** se llamará **incidencias**, y cada documento dentro de la colecció tiene un aspecto parecido a este:

```json
{
  "tipo": "accidente",
  "lugar": "Calle Mayor",
  "descripcion": "Vehículo se sale de la calzada y derriba una señal de tráfico",
  “matricula”: “ZA-0923-AZ”
  "agente": "Pepito Martínez",
  "prioridad": 3
}
```

¡OJO! A diferencia de una tabla relacional, no es obligatorio que todos los documentos tengan exactamente los mismos campos.

##### Qué debe hacer el programa

Escribe una pequeña aplicación Java que:

**1) Conectarse a MongoDB.**

Tendrás que configurar un proyecto Maven en VS Code para que use el driver de Mongo (revisa los apuntes si no recuerdas cómo hacerlo).

La base de datos se llamará **policia**, y la colección se llamará **incidenciasTrafico**.

**2) Insertar nuevas incidencias.**

El programa debe permitir registrar una incidencia introduciendo datos por teclado. Por ejemplo:

```text
Tipo de incidente: vehículo mal aparcado
Lugar: Parque Central
Descripción: Vehículo aparcado en zona peatonal
Matrícula: AL-1234-Z
Agente: Juana López
Prioridad: 2
```

Con estos datos, se debe crear un documento MongoDB y guardarlo en la colección incidencias.

**3) Mostrar todas las incidencias.**

El programa debe recuperar todos los documentos almacenados en la colección y mostrarlos por pantalla. Por ejemplo:

```text
INCIDENCIAS REGISTRADAS
---------------------
Tipo: accidente
Lugar: Calle Mayor
Descripción: Vehículo se sale de la calzada y derriba una señal de tráfico
Matrícula: ZA-0923-AZ
Agente: Pepito Martínez
Prioridad: 3
---------------------
Tipo: vandalismo
Lugar: Parque Central
Descripción: Vehículo aparcado en zona peatonal
Matrícula: AL-1234-Z
Agente: Juana López
Prioridad: 2
---------------------
```

##### Mejoras opcionales

Si terminas rápido o quieres profundizar un poco más, prueba alguna de estas ampliaciones:

1. Permitir añadir incidencias con campos adicionales opcionales. Por ejemplo:
   * El campo “heridos” es opcional y solo lo añadimos en los accidentes de tráfico graves.
   * Algunas incidencias pueden tener varios vehículos implicados. Es decir, el campo “matrícula” no será un String, sino otra colección con varios vehículos dentro.
2. Mostrar solo las incidencias con prioridad alta
3. Contar cuántas incidencias hay registradas
4. Permitir buscar incidencias por nombre del agente o por matrícula de vehículo
5. Ordenar los resultados por algún campo (por ejemplo, por tipo)
6. Permitir actualizar incidencias o borrar incidencias
