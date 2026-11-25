---
layout: page
title: 10.1. La crisis del modelo relacional
permalink: /acceso-bd-nosql/crisis-modelo-relacional/
nav_order: 1
has_children: true
parent: 10. Acceso a bases de datos NoSQL
grandparent: Programación
---

## 10.1. La crisis del modelo relacional
{: .no_toc }

- TOC
{:toc}

### 10.1.1. ¿Por qué no todo es SQL?

Durante décadas, las bases de datos relacionales (RDBMS), también llamadas “bases de datos SQL”, como MySQL, PostgreSQL u Oracle, han sido las reinas absolutas del almacenamiento de datos. Su estructura basada en tablas, filas y columnas es excelente para mantener la integridad de los datos y realizar consultas complejas mediante SQL.

Sin embargo, a medida que la Programación Orientada a Objetos se convirtió en el estándar de la industria con lenguajes como Java, surgió un conflicto. Mientras que en Java pensamos en términos de herencia, propiedades y métodos, las bases de datos relacionales solo entienden de tablas planas y claves ajenas.

Esta diferencia de “idiomas” hizo que los desarrolladores buscaran alternativas que permitieran guardar los objetos tal cual viven en la memoria del ordenador, dando lugar a las **Bases de Datos Orientadas a Objetos** (BDOO) y, más recientemente, a las bases de datos **NoSQL**.

### 10.1.2. El problema del «desajuste de impedancia»

Si alguna vez has intentado guardar un objeto Java complejo en una base de datos SQL, habrás sentido que «algo no encaja». A esto los ingenieros de software lo llaman un poco pomposamente «desajuste objeto-relacional» o «desajuste de impedancia» (**Impedance Mismatch**[^fn0]).

Es una forma simpática de referirse a la dificultad técnica que surge al intentar traducir el modelo de objetos al modelo relacional. Se resume en cuatro grandes “choques”:

* **La estructura**: En Java puedes tener, por ejemplo, una clase Usuario que contiene dentro un objeto Dirección, que a su vez tiene una lista de Telefonos. En SQL, para guardar esto de forma correcta (normalizada), necesitarías al menos tres tablas distintas (Usuarios, Direcciones, Telefonos) y realizar varios JOIN para recuperar la información original.
* **La herencia**: Java permite que una clase Cliente herede de Persona, por ejemplo. SQL no tiene un concepto nativo de herencia; las tablas no pueden "heredar" de otras tablas, lo que obliga a hacer trucos de diseño que complican el código.
* **La identidad**: En Java, dos objetos son iguales si apuntan a la misma dirección de memoria o si su método .equals() dice que son iguales. En SQL, la identidad depende exclusivamente de una Primary Key. A veces, gestionar esa correspondencia es un dolor de cabeza.
* **Las relaciones**: En Java, un objeto puede tener una referencia a otro (un puntero). En SQL, las relaciones son bidireccionales mediante claves ajenas. Navegar por un conjunto de objetos en Java es natural; hacerlo en SQL requiere pensar en JOINS de tablas.

El  «desajuste de impedancia», por tanto, es como intentar encajar una pieza rectangular de Lego en un hueco hexagonal. Se puede hacer, pero requiere un esfuerzo extra de traducción que a veces penaliza el rendimiento y complica el mantenimiento.

### 10.1.3. Las bases de datos Orientadas a Objetos (BDOO)

En los años 90 surgió un movimiento que decía: “Vamos a ver: si programamos con objetos, ¿por qué demonios no guardamos esos objetos en tablas?”. Las BDOO nacieron así con la ambición de eliminar por completo el desajuste de impedancia.

Su propuesta fue revolucionaria: hacer que la base de datos fuera una extensión de la memoria RAM.

* Sin traducciones: No hay SQL, no hay tablas, no hay filas. Si tienes un objeto Pedido con una lista de Productos, se guardaría tal cual en la base de datos.
* Identidad de objeto: En lugar de claves primarias inventadas (como un ID autoincremental), cada objeto guardado tendría un identificador único interno vinculado a su existencia como objeto.
* Velocidad en datos complejos: Al no necesitar hacer JOINs (uniones de tablas) porque los objetos ya están conectados entre sí con foreign keys, sino por su propia naturaleza (unos objetos usan a otros o heredan de otros), navegar por estructuras de datos complejas sería mucho más rápido y sencillo.

Por lo tanto, las BDOO intentaron que el programador se olvidara de que existía una base de datos y los objetos, simplemente, pudieran persistir en la base de datos si así lo deseábamos.

Pero la realidad es que **las BDOO nunca han llegado a funcionar** ni a imponerse en el mundo profesional, y hoy están **completamente obsoletas**. ¿Por qué, si eran tan buena idea?

Hay varios motivos clave que explican este fenómeno:

* La rigidez del modelo: Aunque parezca contradictorio, las tablas de SQL son muy flexibles para hacer consultas que no habías previsto. En una BDOO, si guardas los datos optimizados para ser leídos como “Pedidos”, es muy difícil y lento consultarlos luego de otra forma.
* Falta de estándares: Mientras que SQL es un lenguaje universal que sirve para casi cualquier base de datos relacional, las BDOO nunca se pusieron de acuerdo. Cambiar de una BDOO a otra solía implicar rehacer medio programa.
* La confianza: Las empresas ya tenían sus datos en Oracle o SQL Server. Migrar billones de registros a un modelo nuevo y experimental era un riesgo que pocos quisieron correr.
* La aparición de Hibernate: Este fue el clavo en el ataúd. Cuando aparecieron herramientas que permitían seguir usando SQL pero programando como si fueran objetos (los ORM), la necesidad de una BDOO pura desapareció para la mayoría de proyectos.

### 10.1.4. Las soluciones actuales: Hibernate/JPA y NoSQL

Tras el intento fallido de las BDOO, la industria del software no abandonó la idea de trabajar con objetos, pero buscó soluciones más pragmáticas y robustas.

Hoy en día, si desarrollas una aplicación profesional en Java, lo más probable es que utilices una de estas dos vías (o ambas a la vez):

**A) La solución intermedia: Hibernate y JPA (Mapeo Objeto-Relacional u ORM)**

En lugar de tirar a la basura las bases de datos relacionales (SQL) que ya funcionaban bien, los ingenieros crearon una capa intermedia: el **ORM** (Object-Relational Mapping).

**Hibernate** es la herramienta más famosa de este tipo en el ecosistema Java, aunque hay otras. Su función es “engañar” al programador: tú trabajas con objetos Java normales y corrientes, e Hibernate se encarga de escribir el SQL necesario para guardarlos en las tablas por ti.

Para estandarizar cómo se hace esto, nació JPA (Java Persistence API), que es un conjunto de reglas creadas para que el código sea limpio y estandarizado.

**B) La alternativa radical: Bases de Datos NoSQL**

A diferencia de los ORM, que intentan simular que el SQL maneja objetos, el movimiento NoSQL decidió que para ciertos problemas era mejor usar un modelo de datos totalmente distinto, sin tablas, filas ni esquemas rígidos.

La estrella de este tipo novedoso de bases de datos es **MongoDB**. En lugar de tablas, utiliza Colecciones, y en lugar de filas, utiliza Documentos. Esta estructura es tan flexible que encaja de forma natural con los objetos de Java. Si tu objeto tiene un campo nuevo mañana, a MongoDB no le importa: simplemente lo guarda. Es la solución preferida para aplicaciones que necesitan escalar rápido o que manejan datos que cambian constantemente.

**¡Ojo!, no hay una solución mejor que otra**. Cualquier que te diga lo contrario está tratando de venderte su moto (o sus prejuicios). JPA/Hibernate es una solución magnífica para proyectos donde la estructura de los datos es sagrada (como un sistema bancario) o donde hay relaciones muy complejas. MongoDB puede encajar mejor en proyectos donde necesitemos más velocidad y flexibilidad que precisión absoluta (como una red social o un catálogo de productos).

[^fn0]: Este es un concepto tomado del mundo de la electrónica y la acústica, donde la impedancia mide la oposición que un sistema ofrece al flujo de energía.
