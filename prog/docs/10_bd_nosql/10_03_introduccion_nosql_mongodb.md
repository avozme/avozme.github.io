---
layout: page
title: 10.3. Introducción a NoSQL con MongoDB
permalink: /acceso-bd-nosql/introduccion-nosql-mongodb/
nav_order: 3
has_children: true
parent: 10. Acceso a bases de datos NoSQL
grandparent: Programación
---

## 10.3. Introducción a NoSQL con MongoDB
{: .no_toc }

- TOC
{:toc}

¿Te imaginas poder hacer lo mismo que acabamos de hacer con Hibernate pero sin tener que definir tablas ni IDs siquiera? Justo eso hace MongoDB.

En esta sección vamos a entender por qué el mundo del desarrollo de software se ha rendido ante las **bases de datos documentales** como MongoDB y cómo podemos integrarlas en nuestras aplicaciones Java de forma profesional.

### 10.3.1. Del ResultSet al documento BSON

Para entender MongoDB, primero debemos *desaprender* parte de lo que sabemos de SQL.

En SQL, la estructura es la ley. Si una tabla tiene 5 columnas, cada fila debe tener 5 valores (aunque sean NULL). Esto se conoce como **esquema rígido**.

En MongoDB, la unidad mínima de información no es la fila o registro, sino el **DOCUMENTO**. Un documento es una estructura de datos compuesta por **pares clave-valor**, como un HashMap\<String, Object> de Java, pero con esteroides.

Cuando hacíamos una consulta en JDBC, el servidor nos devolvía un **ResultSet**. Teníamos que iterar por él (while rs.next()) y extraer los datos columna por columna: rs.getString("nombre"), rs.getInt("edad"). Era un proceso puramente tabular.

MongoDB utiliza un formato llamado BSON (Binary JSON). A efectos prácticos, es exactamente igual a un objeto JSON de JavaScript, pero con algunas cosas adicionales, porque no solo contiene un JSON visible en modo texto (como cualquier JSON), sino también una representación binaria de ese JSON.

Esto permite manejar los datos del JSON de manera más eficiente que si solo fuera texto y, además, soporta tipos de datos que JSON no tiene, como fechas, números decimales de alta precisión o datos binarios (como una foto de perfil).

Para que no te pierdas con la terminología de MongoDB, aquí tienes la equivalencia con los conceptos tradicionales de las bases de datos relacionales (SQL):

| **Concepto SQL** | **Concepto MongoDB** | **Descripción** |
|---|---|---|
| Base de Datos | Base de Datos | El contenedor principal del proyecto. |
| Tabla | Colección | Un grupo de documentos.<br>A diferencia de las tablas, no tienen columnas fijas. |
| Fila o Registro<br>(Row o Record) | Documento | El registro individual con los datos. |
| Columna o campo | Campo (Field) | La clave dentro del par clave-valor. |
| Join | Embedding / Reference | Cómo conectamos datos (lo veremos más adelante). |

### 10.3.2. Instalación y entorno de trabajo de MongoDB

Como futuros desarrolladores, debes evitar instalar programas que ensucien el sistema operativo con servicios en segundo plano que ralentizan el equipo innecesariamente.

Para instalar MongoDB sin ensuciar, tenemos dos caminos. Ambos se usan en entornos profesionales.

**A. MongoDB Atlas**

**MongoDB Atlas** es una base de datos en la nube gestionada por los creadores de MongoDB. Es decir, es un **: DBaaS** (Database as a Service).

Al estar en la nube, no consume recursos de nuestro ordenador y podemos acceder a ella desde cualquier equipo conectado a internet.

Solo hay que registrarse en [https://www.mongodb.com/cloud/atlas/register](https://www.mongodb.com/cloud/atlas/register) y crear un **cluster gratuito** (nivel M0), suficiente para nuestros propósitos. Configuras una IP de acceso y obtienes una *Connection String* (algo como: mongodb+srv: //usuario:password@cluster0.mongodb.net/...)

**B. Docker**

Si prefieres trabajar en local sin depender de internet ni de abrirte cuentas en servicios de terceros, lo mejor es usar **contenedores Docker**. Con una sola línea en la terminal, tienes un servidor de MongoDB aislado.

Obviamente, necesitas tener instalado **Docker** en tu equipo, pero, si no lo tienes, ya estás tardando. Si trabajas con Windows, también necesitarás **Docker Desktop** (para usuarios Linux o Mac, Docker Desktop es optativo).

Teclea entonces este comando:

```bash
$ docker run -d --name mongo-local
             -v mongo-data:/data/db
             -p 27017:27017 mongo
```

Lo que estás ordenándole a tu sistema es esto:

* `docker run`: inicia el contenedor
* `-d`: fuerza la ejecución en segundo plano (no bloquea el terminal)
* `--name mongo-local`: le da el nombre *mongo-local* al contenedor para poder referenciarlo fácilmente.
* `-v mongo-data:/data/db`: permite que las bases de datos y datos persistan dentro del contenedor, para no perder el trabajo cada vez que lo detengamos.
* `-p 27017:27017`: mapea el puerto de la base de datos a tu ordenador. Esto permite que puedas conectarte a MongoDB desde tu ordenador en localhost:27017
* `mongo`: es el nombre de la imagen oficial de MongoDB que Docker descargará (si no la tienes) y ejecutará.

Después de esta primera ejecución, cuando necesites arrancar o parar el contenedor, simplemente teclea:

```bash
$ docker start|stop mongo-local
```

Y si tienes que eliminar el contenedor completamente, ejecuta `docker rm mongo-local` y luego vuelve a recrearlo con `docker run` (no perderás datos porque hemos creado un volumen de persistencia)

Para visualizar los datos puedes usar el cliente **MongoDB Compass**, una herramienta gráfica gratuita y oficial que te permite ver los documentos Mongo como si fueran objetos JSON. Es el equivalente en el “universo Mongo” a MySQL Workbench o DBeaver en el “universo SQL”. Por cierto, que DBeaver puede manejar bases de datos MongoDB, pero solo en su versión de pago (DBeaver Enterprise).

Este es el aspecto de MongoDB Compass:

![B. Docker](../../assets/images/10_mongodb_compass.png)

### 10.3.3. Operaciones CRUD con MongoDB

Ya tenemos MongoDB instalado y funcionando. ¿Cómo “hablamos” con MongoDB desde nuestro código Java para hacer consultas, inserciones, modificaciones y borrados?

**1\. Configuración del proyecto Maven**

Lo primero es añadir el driver para MongoDB a nuestro archivo pom.xml, igual que hacíamos con el driver JDBC para MySQL.

Simplemente, edita tu pom.xml y agrega esta dependencia:

```xml
<dependency>
    <groupId>org.mongodb</groupId>
    <artifactId>mongodb-driver-sync</artifactId>
    <version>5.0.0</version>
</dependency>
```

**2\. Establecer la conexión**

La conexión con MongoDB se gestiona a través de un objeto llamado **MongoClient**.

Es una conexión pesada, por lo que lo deseable es crear solo una para toda la aplicación.

```java
// Definimos la URI de conexión (Local o Atlas)
String connectionString = "mongodb://localhost:27017";

try (MongoClient mongoClient = MongoClients.create(connectionString)) {
    // Accedemos a la base de datos (si no existe, se crea sola al insertar)
    MongoDatabase database = mongoClient.getDatabase("gestion_academica");

    // Accedemos a la colección
    MongoCollection<Document> coleccionAlumnos = database.getCollection("alumnos");

    System.out.println("Me he conectado con éxito a " + database.getName());
}
```

**3\. Inserción**

Insertar un documento en la base de datos Mongo es el equivalente a hacer un INSERT INTO en SQL.

Con Mongo, usaremos la clase Document y nos olvidaremos del orden de los interrogantes de un PreparedStatement.

```java
// Creamos un documento para un alumno
Document alumno = new Document("expediente", "2026-001")
    .append("nombre", "Ana García")
    .append("edad", 19)
    .append("becado", true)
    .append("contacto", new Document("email", "ana@daw.es")
    .append("tlf", "600000000"));

// Insertamos un solo documento
coleccionAlumnos.insertOne(alumno);
```

Observa algo fascinante: el campo *contacto* es, a su vez, otro documento. En SQL habríamos necesitado una tabla "Contactos" y una clave ajena. Aquí lo guardamos todo junto, embebido en el mismo documento.

**4\. Consultas**

Para buscar datos con Mongo se usa la clase **Filters**. Es una forma elegante y programática de escribir el WHERE. Obsérvalo en este ejemplo:

```java
// Buscamos un alumno por su expediente
Document resultado = coleccionAlumnos
                     .find(Filters.eq("expediente", "2026-001"))
                     .first();

if (resultado != null) {
    System.out.println("Nombre: " + resultado.getString("nombre"));
    // Accedemos a los datos anidados
    Document contacto = (Document) resultado.get("contacto");
    System.out.println("Email: " + contacto.getString("email"));
}
```

**5\. Actualización y borrado**

MongoDB permite actualizar campos específicos sin tener que sobreescribir todo el documento. Mira como hacemos el UPDATE en este ejemplo:

```java
// Cambiamos la edad de Ana
coleccionAlumnos.updateOne(
    Filters.eq("expediente", "2026-001"),
    Updates.set("edad", 20)
);
```

Hacer un DELETE es igual de sencillo:

```java
// Borramos un alumno
coleccionAlumnos.deleteOne(Filters.eq("expediente", "2026-001"));
```

### 10.3.4. El esquema flexible (Schemaless) de MongoDB

El éxito de MongoDB sobre MySQL se debe a un factor clave: la **agilidad**.

Imagina que estás desarrollando una aplicación para, digamos, una clínica veterinaria. Al principio, solo guardas nombre y especie del animal.

Si trabajas con un base de datos relacional y, a mitad del proyecto, necesitas añadir el historial de vacunas de cada mascota (el historial es una lista), tienes que crear una tabla nueva, definir claves ajenas y migrar los datos a la nueva estructura.

En MongoDB, simplemente, tus nuevos documentos Animal incluirán a partir de hoy un campo vacunas: \[...\]. Los documentos antiguos seguirán funcionando sin ese campo y los nuevos lo tendrán. Puedes ir añadiéndolo poco a poco a tus documentos antiguos, si fuera necesario. La base de datos no te obliga a que todos sean iguales.

MongoDB, por lo tanto, nos proporciona un **polimorfismo de datos** sumamente flexible a nivel de la base de datos, que puede corresponderse de manera natural con el polimorfismo de clases en Java (o en cualquier otro lenguaje orientado a objetos). Por ejemplo, en una misma colección de Productos puedes tener:

* Un Ratón con el campo dpi = 16000.
* Un Monitor con el campo resolucion = "4K" y pulgadas = 27.
* Un Teclado con el campo mecanico = true.

Esto permite hacer crecer tus proyectos de forma mucho más flexible. Si, además, usas herencia en Java (Ratón, Monitor y Teclado heredan de Producto), mapear eso a MongoDB es inmediato, mientras que en SQL es un dolor de cabeza de diseño.

### 10.3.5. Un ejemplo completo: sistema de gestión de tickets de soporte

Para terminar, vamos a ver un ejemplo completo.

Imagina un sistema para la gestión del soporte técnico de una tienda de informática. Cuando los clientes llaman con una avería o abren una incidencia en la web, se crea un “ticket”. Cada ticket puede tener un número variable de comentarios. En SQL, eso necesitaría dos tablas: los tickets por un lado y los comentarios por otro, con una relación 1:N. En MongoDB, en cambio, es un solo documento que crece.

```java
import com.mongodb.client.*;
import com.mongodb.client.model.Filters;
import com.mongodb.client.model.Updates;
import org.bson.Document;
import java.util.Arrays;
import java.util.Date;

public class SoporteIT {
    public static void main(String[] args) {
        try (MongoClient client = MongoClients.create("mongodb://localhost:27017")) {
            MongoDatabase db = client.getDatabase("sistema_tickets");
            MongoCollection<Document> tickets = db.getCollection("tickets");

            // 1. CREAR UN TICKET CON COMENTARIOS INICIALES
            Document ticket = new Document("referencia", "TK-421")
                .append("fecha", new Date())
                .append("usuario", "Profe_Dante")
                .append("asunto", "El servidor de Java no arranca")
                .append("estado", "ABIERTO")
                .append("comentarios", Arrays.asList(
                    new Document("autor", "Admin")
                        .append("texto", "Revisa el puerto 8080").append("fecha", new Date())
                ));

            tickets.insertOne(ticket);

            // 2. AÑADIR UN NUEVO COMENTARIO (Update dinámico)
            // Usamos $push para añadir un elemento a la lista de comentarios
            // sin tocar el resto
            tickets.updateOne(
                Filters.eq("referencia", "TK-421"),
                Updates.push("comentarios", new Document("autor", "Alumno")
                       .append("texto", "Ya funciona, era el firewall")
                       .append("fecha", new Date()))
            );

            // 3. MOSTRAR EL HISTORIAL DEL TICKET
            Document t = tickets.find(Filters.eq("referencia", "TK-421")).first();
            System.out.println("TICKET: " + t.getString("asunto") +
                               "[" + t.getString("estado") + "]");

            // Recorrer los comentarios embebidos
            for (Document comp : t.getList("comentarios", Document.class)) {
                System.out.println("- " + comp.getString("autor") +
                                   ": " + comp.getString("texto"));
            }
        }
    }
}
```

### 10.3.6. Ventajas y desventajas de MongoDB

Hemos visto que trabajar con MongoDB en Java nos da una libertad que no existe con SQL. **Esa flexibilidad es su gran ventaja**.

No obstante, también conlleva una responsabilidad: como no hay tablas que nos obliguen a ser ordenados, debemos serlo nosotros en nuestro código Java y en el diseño de nuestro documento. Si no, la base de datos puede convertirse en un auténtico caos y, con ella, nuestro programa en Java también.

Por lo tanto, podemos señalar varios **inconvenientes** serios de MongoDB y, en general, de todas las bases de datos noSQL:

* Falta de joins (o menos eficientes). Relacionar muchas tablas entre sí es fácil y eficiente con SQL. Con Mongo, relacionar varias colecciones es difícil de mantener y puede provocar duplicado de datos.
* Menor integridad. El concepto de integridad referencial no existe: no hay foreign keys ni tipos estrictos. Es fácil acabar con datos inconsistentes si no validas bien desde tu aplicación.
* Mayor complejidad de diseño. Aunque al principio parece más fácil, diseñar bien en MongoDB es más difícil. Para empezar, tienes que decidir cuándo embebes datos dentro de datos y cuándo los separas.
* Transacciones más limitadas y más pesadas (menos eficientes)
* Consultas complejas más difíciles de escribir y mantener.
* Mayor consumo de consulta y almacenamiento.

Por eso, si la estructura de los datos está bien establecida y no va a cambiar con frecuencia, o si tu base de datos tiene mucha relaciones complejas o haces muchas consultas pesadas, se considera mejor usar bases de datos SQL (como MySQL) con DAO o con Hibernate.

En cambio, si necesitas velocidad y flexibilidad en el desarrollo, manejar datos con estructura variable o si el formato de los datos puede cambiar con cierta frecuencia, es mejor usar una base de datos NoSQL como MongoDB.

**Ejercicios propuestos del Tema 10**
