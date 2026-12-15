---
layout: page
title: 9 Resumen conceptual
permalink: /resumen/
nav_order: 9
has_children: true
parent: Desarrollo Web en Entorno Servidor
---
# 9. Resumen conceptual
{: .no_toc }

- TOC
{:toc}

[Descargar presentación](){: .btn .btn-primary }
 
Este resumen pretende ser una **guía de estudio de los conceptos teóricos** del módulo. En estos tiempos en los que la IA hace casi todo el trabajo de codificación por nosotros, es imprescindible para un programador dominar **qué es cada cosa, para qué existe, quién hace qué y por qué**, más que las habilidades tradicionales "picar código". 

En esta sección tienes un resumen de los conceptos más importantes trabajados a lo largo del curso divididos en bloques. Cada bloque termina con preguntas de autoevaluación del tipo que pueden aparecer en el examen teórico, así que es buena idea que te asegures de que sabes responderlas todas.
 
> *Las secciones marcadas con **Ampliación** recogen conceptos que hemos mencionado solo de pasada, sin desarrollar demasiado por falta de tiempo, pero que también son importantes.*
 
 
### ¿Quién hace qué?
 
Casi todos los errores de comprensión vienen de no tener claro **en qué lado** ocurre cada cosa. Aquí tienes un resumen claro:
 
| El **cliente** (navegador, app móvil, Postman...) | El **servidor** |
|---|---|
| Pide recursos y envía datos (como texto plano o JSON, generalmente) | Recibe la petición, ejecuta código y devuelve una respuesta que suele ser HTML o JSON |
| Guarda lo que el servidor le entrega (cookies, token) | Decide, genera, valida y es la fuente de verdad |
| Reenvía ese «recuerdo» en cada petición | Comprueba lo que recibe y **nunca se fía del cliente** |
| Ejecuta HTML/CSS/JavaScript | Ejecuta la lógica de negocio y accede a la base de datos para generar HTML/CSS/Javascript o datos crudos (JSON) |
 
**Principio básico de seguridad en una red:** todo lo que viene de un cliente (formularios, cabeceras, cookies, tokens, JSON) puede haber sido manipulado. Por eso la validación y la autorización **siempre** se hacen en el servidor. La validación en el cliente existe, pero solo para más comodidad del usuario.
 
---
 
### Bloque 1: Herramientas de desarrollo
 
#### 1.1 Control de versiones (Git)
 
- **Objetivo:** conservar el historial completo de cambios (quién, cuándo, cómo y por qué), revertir errores, aislar desarrollos en ramas y colaborar entre varias personas sin pisarse el código.
- **DVCS (sistema distribuido):** cada desarrollador tiene una **copia completa** del repositorio con todo el historial. Se trabaja en local, sin red. El **repositorio remoto** es el punto de encuentro de todo el equipo.
- **La sincronización es explícita:** hay que hacer manualmente `push` y `pull`. Nada se comparte automáticamente, hay que validar antes de compartir.
- **Git vs. GitHub/GitLab:** Git es la **herramienta**. GitHub/GitLab son **plataformas en la nube** que alojan repositorios y añaden funcionalidades adicionales, como Pull Requests, CI, gestión de proyectos, etc.
- **Zonas clave de un repo:** *workspace* → *staging area* (INDEX) → *repositorio local* (HEAD) → *repositorio remoto*. La staging area es una decisión consciente de qué cambios están listos para registrarse.
- **Commit** registra en el historial **local**, pero aún no sube nada. **Push** lo sube al remoto.
- **Restaurar versiones previas**. Se hace con `revert`, que crea un **commit nuevo** que deshace otro y preserva el historial. También existe `reset --hard`, que destruye el historial (usar solo como último recurso)
- **Conflicto de merge:** ocurre cuando dos personas tocan las mismas líneas. Git no decide cuál se queda, sino que marca ambas versiones y hay que resolverlo a mano.
- **Rama:** línea de desarrollo independiente. La rama principal (suele llamarse `main` o `master`) permanece intacta.
- **GitHub Flow:**
   1. `main` siempre desplegable y nadie trabaja directamente en ella.
   2. Cada cambio nace en una rama nueva con nombre descriptivo.
   3. Commits y pushes frecuentes.
   4. Se integra mediante **Pull Request** aprobado. **Pull Request** no es un comando de Git, sino una funcionalidad de la plataforma GitHub. Convierte la integración en un acto **revisable** (diff, comentarios, checks automáticos de CI, aprobación por alguien con permisos).
- **Code review:** examen del código ajeno antes de integrarlo. El objetivos es detectar errores, mantener coherencia, repartir conocimiento y detectar problemas de diseño.
- **`.gitignore`:** nunca se suben credenciales, dependencias descargadas, archivos generados ni configuración personal del IDE.
- **Autenticación con plataformas remotas:** claves SSH o Personal Access Token (no contraseñas).
 
**Preguntas de autoevaluación**
1. ¿Por qué un commit no sube nada al remoto? ¿Qué hace entonces `push`?
2. Diferencia entre `git` y `GitHub`.
3. ¿Por qué `revert` es preferible a `reset --hard` en una rama compartida?
4. ¿Qué es una Pull Request y por qué *no* es un concepto de Git?
5. ¿Para qué sirve la staging area?
6. ¿Qué tipos de archivos nunca deben subirse al repositorio y por qué?
 
#### 1.2 Contenedores (Docker)
 
- **Objetivo:** evitar instalar y configurar Apache, PHP, MySQL... directamente en cada máquina. Y garantizar que «funciona en mi máquina» se convierta en «funciona en todas».
- **Imagen:** «molde» con el software y sus dependencias ya instalados. 
- **Contenedor:** instancia en ejecución de una imagen. 
   (Analogía con la POO: **imagen = clase, contenedor = objeto**)
- **Contenedor vs. máquina virtual:** la VM virtualiza hardware y arranca un sistema operativo completo. El contenedor **comparte el kernel** del anfitrión y aísla solo el proceso. Es más rápido y ligero.
- **Persistencia:** lo que se escribe dentro del contenedor desaparece al eliminarlo. Para lograr persistencia se usa:
   1. *bind mount*, que es una carpeta del anfitrión enlazada con el contenedor, ideal para código en desarrollo.
   2. *named volume*, un volumen virtual persistente gestionado por Docker, ideal para datos como los de una BD.
- **Docker Compose:** describe en un único archivo todos los servicios de la aplicación (imagen, puertos, variables, volúmenes, dependencias) y los levanta o apaga con un comando.
- **Mapeo de puertos:** se publica un puerto del contenedor en un puerto del anfitrión.
- **Desarrollo vs. producción:** en producción el código va **dentro de la imagen** (sin bind mount), con los errores desactivados, credenciales fuera del compose (variables de entorno en `.env` o similar), versiones de imagen fijas (no `latest`), solo los puertos necesarios, límites de recursos, reinicio automático y un proxy inverso con HTTPS.
 
**Preguntas de autoevaluación**
1. ¿Qué diferencia hay entre imagen y contenedor?
2. ¿Por qué un contenedor Docker arranca más deprisa que una VM de VirtualBox?
3. Si borro el contenedor de MySQL, ¿pierdo los datos? ¿O depende? ¿De qué depende?
4. ¿Para qué es mejor usar bind mount y para qué es mejor usar un volumen con nombre?
5. ¿Por qué no se usa `latest` en las imágenes de las aplicaciones en producción?
 
#### 1.3 Inteligencia Artificial
 
- La IA se usa **para programar mejor, no para dejar de aprender**. Ninguna empresa paga a sus programadores solo por escribir prompts.
- El aprendizaje es **por capas**. Lo que hoy entiendas, se convertirá en un problema mañana.
- Es **FUNDAMENTAL E INNEGOCIABLE** entender cada línea de lo que se entrega, la haya escrito una persona o una IA. *Si no puedes explicar una línea a alguien que no sepa nada del proyecto, significa que no la entiendes, y por tanto, no debería estar ahí.*
- La IA puede **alucinar** funciones, introducir fallos de seguridad o rendimiento y desconocer el contexto del proyecto. Hay que revisarla críticamente.
- El mercado laboral exige estas competencias a un programador: 
   1. Entender el código propio y ajeno (lo haya escrito una IA o un humano)
   2. Depurar sin depender de la IA
   3. Conocer la arquitectura (MVC, ORM, API REST...)
   4. Justificar todas las decisiones técnicas.
 
**Preguntas de autoevaluación**
1. ¿Qué usos de la IA son razonables y cuáles no?
2. ¿Por qué entender el código es más importante que producirlo?
3. ¿Qué pide el mercado laboral a los nuevos programadores junior?
 
---
 
### Bloque 2: HTTP y la arquitectura web
 
#### 2.1 Cliente-servidor y HTTP
 
- **El cliente pide, el servidor responde**. Una aplicación web es un ciclo de petición-respuesta.
- Si el recurso es HTML estático, el servidor lo devuelve tal cual; si es un programa (PHP, etc.), lo **ejecuta** y devuelve su salida.
- **HTTP es *stateless* (sin estado):** el servidor **no recuerda** peticiones anteriores ni sabe si dos peticiones vienen del mismo usuario. *Este es el motivo de fondo por el que existen las cookies, las sesiones y los tokens.*
- **Petición:** tiene una línea inicial (método + ruta + versión), **cabeceras** (en forma de pares clave-valor: navegador, tipos aceptados, cookies…) y, opcionalmente, un cuerpo (que puede llevar datos en JSON, en texto plano, archivos binarios, etc).
- **Métodos:** GET (leer), POST (crear/enviar), PUT (reemplazar completo), PATCH (modificar parcial), DELETE (borrar). HTTP solo reconoce de momento GET y POST.
- **Respuesta:** línea de estado (versión + código), cabeceras, línea en blanco y **cuerpo** (HTML, JSON, imagen…).
- **Códigos de estado:** 2xx éxito (200, 201), 3xx redirección (301), 4xx **error del cliente** (400, 401, 403, 404, 422), 5xx **error del servidor** (500).
- **HTTPS = HTTP + TLS:** el mensaje viaja **cifrado**. Con HTTP plano, cualquiera que intercepte la conexión lee contraseñas y datos. El cifrado protege el *canal*, **no** sustituye a la validación ni a la autenticación.
 
**Preguntas de autoevaluación**
1. ¿Qué significa que HTTP sea stateless y qué problemas genera en las aplicaciones web?
2. Diferencia entre 401 y 403? ¿Y entre 4xx y 5xx?
3. ¿De qué protege HTTPS y de qué *no* protege?
4. ¿Qué son las cabeceras HTTP y qué información típica viaja en ellas?
 
#### 2.2 PHP moderno
 
- PHP es un lenguaje **interpretado** y el servidor lo ejecuta **en cada petición**. No hay `main`, el punto de entrada habitual es `public/index.php`.
- **Tipado débil por defecto:** convierte tipos implícitamente. `declare(strict_types=1)` **no** lo convierte en fuertemente tipado, solo exige tipos correctos en argumentos y retornos de funciones.
- **Namespaces:** evitan colisiones de nombres entre librerías (equivalen a *packages* de Java).
- **Composer:** gestor de dependencias (como Maven en Java o NPM en Javascript) con dos funciones: **autoloading** y gestión de librerías de terceros.
- **PSR-4:** estándar de autoloading que mapea un prefijo de namespace a un directorio.
- **Superglobales** (`$_GET`, `$_POST`, `$_SESSION`…): son variables del servidor con las que PHP expone los datos HTTP.
 
**Preguntas de autoevaluación**
1. ¿Qué problema resuelve un namespace? ¿Y el autoloading?
2. ¿Por qué `strict_types` no convierte PHP en un lenguaje fuertemente tipado?
 
---
 
### Bloque 3: Estado, sesiones y seguridad
 
#### 3.1 Cómo se «recuerda» a un cliente en HTTP
 
| Mecanismo | ¿Quién lo crea? | ¿Dónde se guardan los datos? | ¿Qué viaja en cada petición? |
|---|---|---|---|
| **Cookie** | El **servidor** la ordena (en la cabecera de la respuesta) | El  **cliente** (navegador) la recibe y la guarda | La propia cookie, enviada **automáticamente** por el navegador |
| **Sesión** | El **servidor** crea la sesión y un identificador único | En el **servidor** (archivo, BD, Redis…) | Solo el **identificador** de sesión, dentro de una cookie (en PHP esa cookie se llama `PHPSESSID`) |
| **Token** (para APIs) | El **servidor**, tras un login correcto | El servidor puede guardar (o no) algo. El **cliente** tiene que guardar el token necesariamente (en el `localStorage` del navegador si es una app SPA) | El token, que el **cliente** añade manualmente en la cabecera `Authorization` |
 
- Una **cookie** no debe contener datos sensibles (contraseñas, roles) porque el usuario puede modificarla.
- Una **sesión** es más segura porque los datos están en el servidor. El cliente solo guarda un identificador de la sesión. Aun así, ese identificador puede robarse o manipularse.
- Laravel distingue sesiones **flash** (duran una sola petición, p. ej. un mensaje) y **convencionales** (hasta que se destruyen). Su almacenamiento en el servidor se configura con un *driver* (`database`, `files`, `redis`...).
 
#### 3.2 Autenticación vs. autorización
 
- **Autenticación:** comprobar **quién eres** (login: usuario y contraseña, o un token válido).
- **Autorización:** comprobar **qué puedes hacer** (roles, propiedad de un recurso...).
- **Sin autenticación no puede haber autorización.** Un 401 es «no sé quién eres». Un 403 es «sé quién eres pero no puedes hacer esto».
 
#### 3.3 Middleware
 
EL middlweare es código que **intercepta** una petición **antes (o después)** de llegar a la lógica de la aplicación. Se usa típicamente para centralizar la autenticación (`auth`), pero también para logs, cabeceras, medición de tiempos, CORS...
 
#### 3.4 Contraseñas y hashing (BCrypt)
 
- Las contraseñas **nunca** se guardan en texto plano ni en cookies. Se almacena su **hash** (p. ej. BCrypt), que es un algoritmo unidireccional.
- Un hash es **unidireccional**, que signfica que no se puede «descifrar». Para comprobar un login se hashea lo que escribe el usuario y se **compara** con el hash guardado.
- **Hashear no es cifrar**, porque el cifrado es bidireccional (se puede deshacer) y el hasheo es unidireccional.
- BCrypt incluye un *salt* (valor aleatorio por contraseña) y es deliberadamente lento, para dificultar ataques de fuerza bruta y de tablas precalculadas. 
 
#### 3.5 Ataques clásicos
 
| Ataque | Qué ocurre | Dónde está el fallo | Defensa (en el servidor) |
|---|---|---|---|
| **Inyección SQL** | El atacante mete SQL en un campo y se concatena en la consulta | El servidor mezcla **datos** con **código SQL** | **Sentencias preparadas** (PDO, JPA, ORM): los datos nunca se interpretan como SQL |
| **XSS** | El atacante hace que la web muestre JavaScript que se ejecuta en el navegador de otro usuario | El servidor muestra datos **sin escapar** | **Escapar la salida** (`htmlspecialchars`, `{%raw%}{{ }}{%endraw%}` de Blade, Thymeleaf) |
| **CSRF** | Una web maliciosa fuerza al navegador de la víctima a enviar una petición a otra web donde tiene sesión abierta | El navegador **envía la cookie automáticamente**; el servidor no distingue la petición legítima de la falsa | **Token CSRF** aleatorio por sesión/formulario (`@csrf`, `hash_equals`) |
 
- **XSS** explota que el navegador confía en el servidor
- **CSRF** explota que el servidor confía en el navegador.
- **CSRF depende de las cookies** (envío automático). Una API que autentica con un token en la cabecera `Authorization` **no sufre CSRF de la misma manera**, porque el navegador no añade esa cabecera por su cuenta. Por eso en la API REST de Spring se desactiva (`csrf.disable()`), mientras que en SSR con sesión debe estar activo.
- El logout se hace por **POST** (no GET) para que no se pueda provocar con un simple enlace o imagen.
 
**Preguntas de autoevaluación**
1. ¿Por qué hace falta «recordar» al usuario? ¿Por qué no basta HTTP?
2. Diferencia entre cookie y sesión. ¿Dónde guarda los datos cada una? ¿Por qué la cookie es más insegura?
3. ¿Qué viaja realmente en la cookie `PHPSESSID` de PHP?
4. Autenticación vs. autorización, con un ejemplo de 401 y de 403.
5. ¿Por qué las contraseñas se hashean y no se cifran?
6. Explica XSS, CSRF e inyección SQL indicando en cada caso **qué falla en el servidor** y **qué hace el navegador**.
7. ¿Por qué una API con token en cabecera no necesita protección CSRF y una app SSR con inicio de sesión sí?
 
---
 
### Bloque 4: Patrones y arquitectura de aplicaciones web
 
#### 4.1 MVC (Modelo-Vista-Controlador)
 
- **Objetivo:** evitar el «código espagueti» donde BD, lógica y HTML se mezclan en los mismos archivo. Es **separación de responsabilidades**.
- **Modelo:** datos y lógica de negocio. Accede a la BD y **nunca muestra** nada.
- **Vista:** presenta los datos (HTML/CSS). Jamás **consulta** la BD.
- **Controlador:** es el «director de orquesta»: recibe la petición, decide qué modelo llamar y qué vista devolver. Suele aplicar las capas de seguridad.
- **Enrutador:** recibe las peticiones de red y, según qué petición sea, ejecuta un método de un controlador.
- En una **API REST** se mantiene MVC **sin la V**: hay rutas, controladores y modelos, pero la «vista» se sustituye por datos crudos, normalmente en JSON.
 
#### 4.2 Front Controller y enrutado
 
- **Front Controller:** un único punto de entrada (suele ser algo como `public/index.php`) que recibe **todas** las peticiones (frente al modelo clásico de un script PHP por URL).
- **Router:** suele estar en el Front Controller y descompone la URL (recurso, acción, parámetros) para decidir qué controlador/método ejecutar. Da URLs limpias y estandarizadas.
- **Solo `public/` es accesible desde el navegador:** el resto del código debería quedar fuera del alcance directo.
- **Rutas con nombre:** desacoplan la URL visible del código. Así se puede cambiar la URL sin tocar el código de las vistas.
- Los frameworks suelen usar **la primera ruta que coincide**, así que el orden importa.
 
#### 4.3 Inyección de dependencias (DI) e inversión de control (IoC)
 
- **La idea** es que una clase no tenga que crear sus dependencias con `new`, sino que "alguien" se las entrega ya construídas. Ejemplo: la conexión PDO se crea una vez y se pasa al controlador y de ahí al modelo.
- **IoC:** el control sobre la creación y conexión de objetos pasa del programador al **framework**.
- **Ventajas:** configuración centralizada (cambiar credenciales en un solo sitio), código desacoplado y fácil de probar.
- Cuando en Laravel, por ejemplo, un método del controlador recibe `Request $request` y funciona «mágicamente», eso es DI en acción.
 
#### 4.4 Frameworks
 
- Un framework es un conjunto de prácticas, herramientas y componentes que **establece cómo organizar** la aplicación; no es una aplicación terminada ni una librería suelta.
- **Ventajas:** reutilización de código, buenas prácticas, separación en capas, desarrollo más rápido. 
- **Inconvenientes:** curva de aprendizaje costosa, oculta parte del funcionamiento, actualizaciones a veces traumáticas, limita la libertad del programador.
- **Convención sobre configuración:** si sigues las convenciones, el framework deduce muchas cosas sin configurarlas.
 
#### 4.5 SSR vs. MPA vs. SPA
 
- **SSR/MPA:** cada acción provoca que el **servidor genere y envíe una página HTML completa** (con su CSS y JS, si queremos). El estado normalmente se almacena en variables de **sesión** y, a veces, **cookies**.
- **SPA:** el navegador carga **una sola página**. JavaScript (Vue, React, Angular...) pide **datos JSON** a una API y actualiza la visualización. Genera apps con menos latencia y mejor experiencia del usuario, a costa de más complejidad de programación. El estado normalmente se gestiona con **tokens**.
- **Frontend y backend son proyectos distintos**, pueden estar en puertos o máquinas diferentes. Por eso aparece el **CORS**.
 
**Preguntas de autoevaluación**
1. ¿Qué responsabilidades tiene cada capa de MVC y qué no debe hacer?
2. ¿Qué es un front controller y qué ventaja ofrece?
3. Explica qué es la inyección de dependencias con un ejemplo y di qué problema evita.
4. ¿Qué significa «inversión de control»? ¿Quién controla qué?
5. Define «Convención sobre configuración» y pon un ejemplo.
6. Diferencias entre SSR y SPA en cuanto a qué devuelve el servidor y dónde se guarda el estado de la aplicación.
7. ¿Por qué decimos que una API REST «no tiene vistas»?
 
---
 
### Bloque 5: Persistencia de datos. Bases de datos, ORM y migraciones
 
#### 5.1 Acceso seguro a datos
 
- **PDO:** capa de abstracción de acceso a datos en PHP (como JDBC en Java). Mismos métodos con cualquier SGBD.
- **Sentencias preparadas:** la consulta y los datos viajan **por separado**. Así los datos nunca se interpretan como SQL (defensa fundamental contra inyección SQL).
- **Cursor:** objeto devuelto por un `SELECT`. Es un puntero al conjunto de resultados.
- Los errores de BD se **registran** (log) y **no se muestran** al usuario.
 
#### 5.2 ORM (Object-Relational Mapping)
 
- **Qué es:** correspondencia entre **filas de tablas** y **objetos**. Al crear, modificar o borrar un objeto, el ORM genera el SQL.
- **Objetivo:** abstraer el SQL, reducir errores y desacoplar el código de un SGBD concreto.
- **Equivalencias:** Eloquent (Laravel) ≈ JPA/Hibernate/Spring Data (Spring Boot) ≈ SQLAlchemy (FastAPI).
- **Active Record vs. Data Mapper:** Eloquent sigue el patrón *Active Record* (los propios modelos manejan la persistencia: `$modelo->save()`). SQLAlchemy sigue *Data Mapper*: el modelo es un objeto simple y es la **sesión** la que maneja la persistencia (`db.add`, `db.commit`). 
- **Peculiaridades de Eloquent** (Laravel):
   - ***Mass assignment:** asignar varios campos desde un array (como en `create($request->all())`). Laravel solo lo permite con los campos que figuren en `$fillable` en el modelo, para que un usuario no pueda modificar campos que no debe.*
   - ***Convenciones Eloquent:** tabla = nombre del modelo en plural y minúscula; clave primaria `id`; clave foránea `<tabla_singular>_id`.*
   - ***Atributo virtual vs. método de relación:** `$usuario->articulos` devuelve **los resultados**; `$usuario->articulos()` devuelve **la consulta**, que se puede ampliar.*
 
#### 5.3 Relaciones entre tablas
 
- **1:1**, **1:N**, **N:N** (esta última requiere **tabla pivote**).
- **Laravel**: `hasOne`/`hasMany`/`belongsTo`/`belongsToMany`. 
- **Spring/JPA**: `@OneToOne`/`@OneToMany`/`@ManyToOne`/`@ManyToMany`.
  - ***Lado propietario vs. lado inverso (JPA):** el propietario es el que **tiene la clave ajena**; el inverso se marca con `mappedBy`. En 1:N, el propietario es siempre el lado «N».*
- **El problema N+1:** si al recorrer N objetos se lanza una consulta adicional por cada uno para cargar su relación, se hacen N+1 consultas. Se evita con *carga anticipada* (*eager loading*: `with()` en Eloquent, `JOIN FETCH` en JPA). Es un concepto clave de rendimiento de un ORM.
- **FastAPI**: cada microservicio suele manejar solo una tabla independiente, así que no suelen manejar relaciones (aunque puede hacerlo, pero no hemos visto cómo).
 
#### 5.4 Migraciones y seeders

Son conceptos que hemos trabajado sobre todo en Laravel, aunque Spring Boot y FastAPI tienen mecanismos similares.
 
- **Migración = control de versiones del esquema de la BD.** Cada migración tiene `up()` (aplica) y `down()` (deshace). Laravel registra en la tabla `migrations` cuáles se han ejecutado.
- **Por qué:** evita exportar/importar SQL a mano, permite reconstruir la BD en cualquier servidor y actualizar la estructura en producción de forma controlada.
- **Editar una migración vs. crear una nueva:** editar la original reconstruye la tabla y **pierde datos** (válido solo en desarrollo). En producción se crea una **migración nueva** que modifica lo necesario.
- **Seeders:** cargan datos iniciales (p. ej. usuario administrador) o datos de prueba reutilizables.
- En FastAPI, `create_all` solo crea tablas inexistentes. Para evolucionar el esquema se usa **Alembic**.
 
#### 5.5 Sesión de BD y transacciones (SQLAlchemy)
 
- **Engine:** gestiona las conexiones. Se crea **uno por aplicación**. 
- **Session:** una **por petición**, se cierra al terminar (dependencia `get_db` con `yield`/`finally`).
- **Nada se persiste hasta `commit()`**: la sesión acumula los cambios y los confirma juntos (idea de *unit of work* / transacción).
 
**Preguntas de autoevaluación**
1. ¿Qué problema resuelve un ORM y qué se pierde al usarlo?
2. ¿Por qué una sentencia preparada impide la inyección SQL?
3. Diferencia entre Active Record y Data Mapper.
4. ¿Qué es mass assignment y qué riesgo tiene? ¿Qué papel cumple el `$fillable` de los modelos de Laravel?
5. ¿Qué es una tabla pivote y cuándo hace falta? ¿Cómo la manejan los modelos de Laravel?
6. En JPA, ¿qué lado es el propietario de una relación 1:N y por qué? ¿Y de una N:N?
7. ¿Qué es una migración y por qué no se edita una ya ejecutada en producción?
8. ¿Qué ocurre si olvido `commit()` con SQLAlchemy?
 
---
 
### Bloque 6: API REST
 
#### 6.1 Servicios web y REST
 
- **API / servicio web:** aplicación pensada para ser usada por **otras aplicaciones**, no por personas. Devuelve **datos** (normalmente JSON). El cliente decide cómo mostrarlos o qué hacer con ellos.
- **SOAP (obsoleto):** orientado a procesos (RPC). Rígido y pesado.
- **REST:** orientado a **recursos**. La URL nombra el **recurso** (p. ej: `/api/coches`), no la acción, como hacía SOAP. La acción la expresa el **verbo HTTP** (GET leer, POST crear, PUT/PATCH modificar, DELETE eliminar).
- **RESTful:** respeta estrictamente los principios REST y responde en JSON.
- **Operaciones típicas de un controlador API:** `index`, `show`, `store`, `update`, `destroy` (sin `create`/`edit`, que sirven para formularios HTML).
- **PUT vs. PATCH:** PUT reemplaza el recurso completo. PATCH modifica solo una parte.
 
#### 6.2 Concepto de *Stateless*
 
Cada petición debe llevar **toda la información** necesaria para ser atendida. El servidor **no guarda estado de sesión** del cliente entre peticiones.

Consecuencia lógica: la autenticación, cuando existe, debe viajar **en cada petición**.
 
#### 6.3 Códigos de estado en una API
 
(los más importantes)

| Código | Significado en una API |
|---|---|
| 200 | OK |
| 201 | Creado (tras `store`) |
| 204 | Sin contenido (tras `destroy`) |
| 401 | **No autenticado**: falta token o es inválido, o credenciales incorrectas |
| 403 | **Autenticado pero sin permiso** sobre ese recurso |
| 404 | El recurso no existe |
| 422 | Validación fallida (se devuelve JSON con los errores, no una redirección) |
| 500 | Error del servidor (debe evitarse) |
 
#### 6.4 DTO / esquemas y validación
 
- **Validación:** el servidor debe comprobar **todo** lo que llega. Si algo falla, debe responder 422 sin ejecutar la lógica.
- **Esquemas (Pydantic) / DTO:** clases que describen la **forma de la entrada y de la salida** de la API, distintas de los modelos de BD. Ejemplo: `ProductoCrear` (sin `id`) y `ProductoRespuesta` (con `id`).
- **response_model:** filtra la salida para que no se filtren campos de más (p. ej. el hash de la contraseña).
- Separar modelo de BD y esquema de API evita exponer datos internos y permite que ambos evolucionen por separado.
  
**Preguntas de autoevaluación**
1. ¿Qué significa que REST sea orientado a recursos y no a acciones? Pon un ejemplo de URL mal diseñada y su versión REST.
2. PUT vs. PATCH.
3. ¿Qué significa que un API REST sea *stateless* y qué consecuencia directa tiene para la autenticación?
4. ¿Cuándo se devuelve 401, 403, 404 y 422? Pon un ejemplo de cada uno en un API concreto.
5. ¿Para qué sirven los DTO/esquemas de FastAPI y por qué son distintos de los modelos de BD?
6. ¿Qué pasa si pongo código bloqueante dentro de un endpoint `async def`?
 
---
 
### Bloque 7: Autenticación con tokens
 
 
#### 7.1 Por qué existen los tokens
 
Una API REST es *stateless* y no se asume que el cliente maneje cookies de sesión. 

Por tanto, el servidor necesita **otra forma de identificar al cliente en cada petición**, y esa forma son los **tokens** de autenticación.
 
#### 7.2 Flujo completo y reparto de papeles
 
| Paso | Qué ocurre | ¿Quién? |
|---|---|---|
| 1 | Envía credenciales (`POST /api/login`, email + contraseña) | **Cliente** |
| 2 | **Verifica** las credenciales (compara con el hash guardado) | **Servidor** |
| 3 | **Genera** el token (Sanctum `createToken()`, o JWT firmado con clave secreta) y lo devuelve en JSON. Si falla: **401** | **Servidor** |
| 4 | **Guarda** el token (app móvil, `localStorage` en una SPA, Postman…) | **Cliente** |
| 5 | **Adjunta** el token en cada petición protegida (`Authorization: Bearer <token>`) | **Cliente** |
| 6 | **Valida** el token (middleware `auth:sanctum`, `JwtFilter` en Spring). Sin token válido: **401** | **Servidor** |
| 7 | **Identifica** al usuario (`$request->user()`, `SecurityContextHolder`) y **autoriza** la acción | **Servidor** |
| 8 | **Cierra sesión**: el cliente borra su copia; si se quiere invalidar de verdad, el servidor revoca el token | **Ambos** |
 
#### 7.3 JWT (JSON Web Token)
 
Esta es la forma de gestionar los tokens de Spring Boot.

- Un JWT es una cadena con **tres partes** separadas por puntos: **header** (algoritmo de firma), **payload** (datos: id, email, rol, expiración) y **signature** (garantiza que no ha sido manipulado).
- Lo **genera** el servidor con una **clave secreta**. Lo **valida** el servidor comprobando **firma y expiración**.
- El JWT va **firmado, no cifrado**. Cualquiera que lo tenga puede *leer* el payload (está solo codificado en Base64), pero no *modificarlo* sin invalidar la firma. Por eso **no se guardan datos secretos** en el payload. La firma garantiza **integridad**, no **confidencialidad**.
- Como el JWT se valida por su firma, el servidor puede no guardar nada (verdaderamente *stateless*). Esto hace que sea más difícil **revocarlo** antes de que caduque.
 
#### 7.4 Sanctum
 
Sanctum es la forma de gestionar los tokens de Laravel.

- Un token de Sanctum es un identificador **opaco**.
- Lo genera en servidor y lo envía al cliente para que lo aporte en cada petición.
- El servidor guarda la **hash** del token en la base de datos, no el token mismo. Al recibirlo el token del cliente, lo hashea y lo **busca** para validarlo.
- Un token JWT, en cambio, lleva toda la información necesaria dentro y se valida **sin consultar** la BD.
- Revocar un token de Sanctum es borrarlo de la BD, revocar un token JWT es más complejo.
 
#### 7.5 Sesión (SSR) vs. token (API)
 
| | **Sesión + cookie (SSR)** | **Token (API/SPA)** |
|---|---|---|
| ¿Qué guarda el servidor? | Los datos de la sesión | Nada (JWT) o el registro del token (Sanctum) |
| ¿Qué guarda el cliente? | Cookie con el identificador de sesión | El token |
| ¿Cómo viaja? | Cookie, **automáticamente** | Cabecera `Authorization: Bearer`, **la añade el cliente** |
| ¿Quién la genera? | **Servidor** | **Servidor** |
| CSRF | **Sí hay riesgo** → token CSRF | No por el mecanismo de envío (no es automático) |
| Encaja con | Aplicaciones SSR/MPA | APIs REST, SPA, apps móviles |
 
#### 7.6 Autenticación en el cliente (SPA)
 
- **Axios** frente a `fetch`: es mejor axios porque convierte a JSON, lanza error ante 4xx/5xx y permite configuración global.
- **Interceptores de Axios:** inyectan el token automáticamente en todas las peticiones.
- **Protección de rutas (Vue Router):** sin token, no se accede a URLs privadas. **Importante:** esto es solo **UX**. La seguridad real siempre la impone el **servidor**.
- **Logout en SPA:** borrar el token del cliente (`removeItem`) y redirigir al login.
- **Almacenamiento:** guardar el token en `localStorage` es sencillo, pero un ataque **XSS** puede leerlo y robarlo. La alternativa son cookies `httpOnly` (JavaScript no puede leerlas), pero reintroducen el riesgo CSRF. No hay una opción perfecta.
 
#### 7.7 CORS
 
- **Mecanismo del navegador** que bloquea peticiones a un **origen** distinto (dominio, subdominio o **puerto**) del de la página.
- **El bloqueo lo hace el navegador (cliente), pero la solución se configura en el servidor**, que debe autorizar el origen del frontend (`allowed_origins` en Laravel, `@CrossOrigin` en Spring, `CORSMiddleware` en FastAPI).
- `allow_origins=["*"]` solo para pruebas o APIs públicas. En producción se restringe.
- **CORS no es autenticación ni protege el servidor**. Postman o `curl`, por ejemplo, ignoran CORS. Solo protege a los *usuario del navegador web*.
 
#### 7.8 Autorización y roles
 
**Autenticar** es responde a la pregunta ¿quién es este cliente? Se comprueba con tokens válidos (API) o con variables de sesión (SSR). 

**Autorizar** es responder a la pregunta ¿puede este cliente hacer esto? Se comprueba con manejo de roles o comprobaciones de propiedad de recursos.

- Laravel lo gestiona con *Policies* y *FormRequests*. 
- Spring Boot lo gestiona con reglas `permitAll()`, `authenticated()`, `hasRole()`.
 
**Preguntas de autoevaluación**
1. ¿Quién genera el token de autenticación y en qué momento? ¿Quién lo guarda? ¿Quién lo envía? ¿Quién lo valida?
2. ¿Por qué el cliente no puede «inventarse» un token válido?
3. ¿Por qué una API REST no usa sesiones tradicionales con cookie?
4. Partes de un JWT y qué garantiza cada una. ¿Es secreto el contenido de un JWT?
5. ¿Por qué se hashea la contraseña y se compara el hash en el login?
6. Diferencia entre 401 y 403 en el flujo de tokens.
7. ¿Por qué proteger rutas en Vue Router no es suficiente para la seguridad?
8. ¿Qué es CORS, quién lo aplica y quién lo configura?
9. Ventajas e inconvenientes de guardar el token en `localStorage`.
10. Si borro el token de `localStorage` al hacer logout, ¿sigue siendo válido en el servidor? ¿Qué implica?
11. Si Sanctum solo guarda el hash del token, ¿cómo sabe el servidor que el token que le llega es válido? ¿Por qué no puede reenviártelo si lo pierdes?
 
---
 
#### Bloque 8: Microservicios
 
- **Monolito:** es una sola aplicación con una sola BD. Permite claves foráneas entre todas las tablas.
- **Microservicios:** servicios **pequeños y autónomos**, cada uno con su entorno, dependencias y **su propia BD**. Colaboran entre sí por red (HTTP).
- **Ventajas:** ciclo de vida y despliegue independientes. Se puede apagar o cambiar un servicio sin tocar el otro.
- **Inconvenientes:** no hay claves foráneas entre servicios. La **integridad referencial pasa a ser responsabilidad de la aplicación**. Los fallos pueden **propagarse** entre servicios. Más complejidad operativa.
- **Resiliencia:** timeouts explícitos siempre, errores controlados cuando el otro servicio no responde (502, 503, 504).
- La URL de otro servicio se configura con **variables de entorno**, no en el código.
 
**Preguntas de autoevaluación**
1. ¿Por qué entre dos microservicios no puedo usar una clave foránea?
2. ¿Qué pasa si un servicio llama a otro sin timeout y el segundo se cuelga?
3. Ventajas e inconvenientes de microservicios frente a un monolito.
 
---
 
#### Bloque 10: Despliegue y DevOps
 
- **DevOps:** cultura y prácticas para acortar el tiempo entre escribir código y tenerlo en producción.
- **CI (integración continua):** tests y comprobaciones automáticas en cada push. 
- **Entrega continua:** se prepara un artefacto desplegable (imagen Docker) y una persona activa el despliegue. 
- **Despliegue continuo:** se despliega automáticamente si todo el pipeline pasa.
- **Pipeline as code:** el pipeline se define en un YAML versionado en el repositorio. 
- **GitHub Actions:** *workflow*, evento (*trigger*), *job*, *step*, *runner*.
- **Variables de entorno y secrets:** la configuración y las credenciales **no van en el código ni en el repositorio**.
- **Proxy inverso:** recibe el tráfico externo y lo reenvía al contenedor adecuado; es el sitio donde se termina **HTTPS/TLS** (Caddy + Let's Encrypt, Nginx + Certbot).
- **Grupos de seguridad:** solo se abren los puertos necesarios (22, 80, 443); el de la BD permanece **cerrado** al exterior.
- **Etiquetado de imágenes con el SHA del commit:** permite identificar cada versión y hacer **rollback**.
- **Protección de rama:** exigir que el CI pase antes de fusionar en `main`.
- **Healthcheck:** comprobar que un servicio está listo antes de arrancar los que dependen de él.
 
**Preguntas de autoevaluación**
1. Diferencia entre integración continua, entrega continua y despliegue continuo.
2. ¿Por qué no se deben escribir contraseñas en el YAML ni en el repositorio? ¿Dónde van?
3. ¿Qué hace un proxy inverso y por qué el puerto de la base de datos no se publica?
4. ¿Qué ventaja da etiquetar las imágenes con el SHA del commit?
 
