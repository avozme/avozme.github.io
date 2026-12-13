---
layout: page
title: 6.6 Práctica final
permalink: /fast-api/practica-final/
nav_order: 6
has_children: true
parent: 6 Microservicios con Python y FastAPI
grand_parent: Desarrollo Web en Entorno Servidor
---

## 6.6. Práctica final: Sistema de reservas de recursos del centro mediante microservicios
{: .no_toc }

- TOC
{:toc}

Vamos a poner a prueba todo lo que hemos aprendido sobre Python, FastAPI y arquitectura de microservicios. Esta práctica final no es una simple repetición de los apuntes. Es **un reto que simula un proyecto real**. Tendrás que investigar, planificar y programar.

Se trata de construir un **Sistema de reservas de recursos de un centro educativo** (el IES Celia Viñas, por ejemplo). Será una API formada por **tres microservicios independientes** que permitirá a los usuarios reservar recursos compartidos (aulas de informática, carritos de portátiles, proyectores, salas de reuniones...) sin que dos reservas se pisen entre sí.

*(En el próximo tema construiremos con Vue.js un Frontend para esta API, de manera que dispondremos de una aplicación web completa y funcional mezclando un montón de tecnologías que realmente se usan en el entorno productivo).*

### IMPORTANTE: uso de IA en esta práctica

Podemos enfrentarnos a esta práctica gracias a que existe la IA para ayudarnos (si no, el temario no abarcaría ni la décima parte). Así que, como en otras ocasiones, **puedes y debes usar la IA**, pero debes hacerlo de forma **ética y eficiente**:

1. **Prohibido copiar y pegar todo este enunciado en la IA** (te vamos a pedir una copia de tu conversación con la IA). Si le pides a la IA que te haga la práctica entera, te vomitará un código inmenso que no entenderás y que probablemente no funcionará bien (y menos aún con tres servicios hablando entre sí).
2. **Construye pieza a pieza**. Pide ayuda a la IA para tareas concretas. Por ejemplo: *"Genera un modelo de SQLAlchemy 2.0 para una tabla de recursos con estos campos (a continuación, le explicas qué campos son)"*, *"¿Cómo valido en un esquema de Pydantic que una fecha de fin sea posterior a la de inicio?"*, *"¿Cómo hago dos peticiones con httpx a la vez y qué pasa si una de las dos falla?"*, etc.

   Es decir, tienes que **comprender lo que le estás pidiendo**, y para eso tienes que **saber cómo funciona FastAPI**.
3. **Comprende cada línea de código**. Eres el responsable final de tu aplicación. Si hay un bloque de código que no entiendes, pídele a la IA que te lo explique línea por línea o pregúntale al profesor.

> **RECUERDA QUE** parte de la evaluación de la práctica consistirá en preguntas sobre ella en un examen escrito sin IA ni ordenador. Si no sabes explicar cómo funciona tu propia aplicación, la práctica completa estará **suspensa**, independientemente de que funcione o de que sea muy elegante, porque no habrás podido demostrar *tu autoría*.

### Especificación de requisitos

Se trata de una **API REST** formada por tres microservicios desarrollados con **FastAPI**. No hay que desarrollar interfaz gráfica: se probará mediante la documentación Swagger (`/docs`) y Postman. (En el tema siguiente construirás un frontend con Vue.js que consumirá estos mismos servicios, así que deja los servicios bien preparados.)

#### 1. Arquitectura y datos

Los tres servicios serán:
- **usuarios** (puerto 8001).
- **recursos** (puerto 8002).
- **reservas** (puerto 8003).

Tienen que cumplir estas reglas:

* **Deben ser tres proyectos independientes**, cada uno en su carpeta, con su propio `requirements.txt`, su propia configuración de Docker y su propia base de datos.
* **Prohibido compartir base de datos o código** entre servicios. Los servicios solo pueden comunicarse **mediante peticiones HTTP**.
* **Prohibido usar claves foráneas entre servicios**. La integridad de los datos entre servicios se garantiza consultando a la API del servicio correspondiente.
* El servicio de **reservas** es el único que llama a los otros dos. Los servicios de usuarios y recursos **no se conocen entre sí** ni conocen a reservas.

Estas serán las **entidades** de cada servicio (te muestro los campos mínimos, pero puedes añadir los que consideres oportunos):

* **Servicio usuarios**: Cada usuario tiene:
    - `id`
    - `nombre`
    - `email` (único)
    - `rol` (solo admite `profesor`, `alumno` o `conserje`)
    - `activo` (booleano).
* **Servicio recursos**: Cada recurso tiene:
    - `id`
    - `nombre` (único)
    - `tipo` (solo admite `aula`, `portatiles`, `proyector` o `sala`)
    - `capacidad` (entero mayor que 0), `ubicacion` (opcional), `activo` (booleano).
* **Servicio reservas**: cada reserva tiene:
    - `id`
    - `usuario_id`
    - `recurso_id`
    - `inicio` (fecha y hora)
    - `fin` (fecha y hora)
    - `motivo`
    - `estado` (`confirmada` o `cancelada`)
    - `creada_en` (timestamp generado por el servidor).

> *Nota importante*: en los servicios de usuarios y recursos **no se borrarán registros, solo se desactivarán** (`activo = false`). Tendrás que ser capaz de explicar por qué esta decisión es necesaria en una arquitectura de microservicios, así que piénsalo.

#### 2. Funcionalidades

Debes implementar los siguientes endpoints. Considera estas rutas como un mínimo. Puedes mejorarlo si tienes una buena razón para ello.

**Servicio usuarios (puerto 8001)**

| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| POST | `/usuarios` | Crear usuario. Si el email está duplicado, error `409`. |
| GET | `/usuarios` | Listar con filtros opcionales (necesitas parasarle `rol` y `solo_activos`) y **paginación** (con los datos `pagina` y `limite`). |
| GET | `/usuarios/{id}` | Obtener un usuario. |
| PUT | `/usuarios/{id}` | Actualizar un usuario. |
| PATCH | `/usuarios/{id}/desactivar` | Desactivar un usuario. |

**Servicio recursos (puerto 8002)**

| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| POST | `/recursos` | Crear recurso. Si nombre duplicado, error `409`. |
| GET | `/recursos` | Listar con filtros opcionales (`tipo`, `capacidad_min`, `solo_activos`) y **paginación**. |
| GET | `/recursos/{id}` | Obtener un recurso. |
| PUT | `/recursos/{id}` | Actualizar un recurso. |
| PATCH | `/recursos/{id}/desactivar` | Desactivar un recurso. |

**Servicio reservas (puerto 8003)**

| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| POST | `/reservas` | Crear una reserva (ver reglas debajo). |
| GET | `/reservas` | Listar con filtros opcionales (`usuario_id`, `recurso_id`, `estado`, `desde`, `hasta`) y **paginación**. |
| GET | `/reservas/{id}` | Obtener una reserva. |
| GET | `/reservas/{id}/detalle` | Devuelve la reserva **junto con los datos del usuario** (nombre, email) **y del recurso** (nombre, tipo). |
| PATCH | `/reservas/{id}/cancelar` | Cancelar una reserva. |
| GET | `/recursos/{recurso_id}/agenda` | Reservas confirmadas de un recurso en un día (parámetro `fecha`), ordenadas por hora de inicio. |

Estas serían las **reglas de negocio mínimas** del sistema de reservas:

* **Validación de los datos de entrada**. 
   - Haz la validación con Pydantic y comprueba que se devuelve un `422` si falla. 
   - La fecha de `fin` debe ser posterior a la de `inicio`. 
   - La fecha `inicio` no puede estar en el pasado. 
   - La duración máxima de una reserva es de **4 horas**. El `motivo` no puede estar vacío.
* **Validación contra otros servicios**: antes de guardar la reserva hay que comprobar que el **usuario existe y está activo** y que el **recurso existe y está activo**. 
    
    Estas dos comprobaciones son independientes entre sí, así que deben lanzarse **a la vez** (de forma concurrente), no una detrás de otra.
* **No se pueden solapar dos reservas confirmadas del mismo recurso.** Dos reservas se solapan si el inicio de una es anterior al fin de la otra y viceversa. Las reservas **consecutivas** (una termina justo cuando empieza la siguiente) sí son válidas.
* Una reserva **cancelada** no bloquea el recurso. Solo se puede cancelar una reserva que esté confirmada.
* El endpoint `/reservas/{id}/detalle` debe consultar también a los dos servicios relacionados (usuarios y recursos) **de forma concurrente**.

**Códigos de error.** Debes devolver el código adecuado en cada situación (creo que están todos, pero, si falta alguno, añádelo):

| Situación | Código |
| :--- | :---: |
| Datos de entrada inválidos (fechas incoherentes, rol o tipo no permitido...) | `422` |
| Usuario, recurso o reserva inexistente (indica en el mensaje cuál es) | `404` |
| Usuario desactivado intenta reservar | `403` |
| Recurso desactivado | `409` |
| Reserva solapada con otra | `409` |
| Cancelar una reserva ya cancelada | `409` |
| El servicio consultado está apagado o inaccesible | `503` |
| El servicio consultado tarda demasiado en responder | `504` |
| El servicio consultado responde algo inesperado (error `500`...) | `502` |

Por supuesto, en caso de éxito también debes devolver el código más adecuado a cada situación: `200`, `201` o `204`.

#### 3. Requisitos técnicos

Se valorará que la solución propuesta cumpla todos estos requisitos técnicos. Algunos son obvios, otros no tanto, así que revísalos todos y pregunta lo que no sepas:

* Uso de **Python moderno y *type hints*** (tipado) en todas las funciones, parámetros y atributos.
* **Pydantic**: esquemas separados para entrada y salida (`response_model`), con validaciones mediante `Field()` y, para las reglas que afectan a varios campos a la vez (como las fechas), validadores propios (investiga `model_validator`). Para restringir `rol` y `tipo` a valores válidos, investiga `Enum` o `Literal`.
* **SQLAlchemy** como ORM, con la separación **modelo – esquema – ruta** (`models.py`, `schemas.py`, `database.py`, `main.py`, como hemos visto en los apuntes).
* **Inyección de dependencias** con `Depends`: `get_db` para la sesión de base de datos, y dependencias reutilizables para evitar repetir código.
* **Asincronía correcta**: las llamadas a otros servicios con `httpx` serán asíncronas, y con un **timeout explícito**. ¡OJO! La base de datos usa SQLAlchemy síncrono, así que *no debes bloquear el bucle de eventos*.
* **Configuración mediante variables de entorno**: URL de la base de datos, URLs de los otros servicios y orígenes permitidos para CORS. *No debe haber ninguna credencial ni URL fija en el código.*
* **Middleware**: cada servicio debe registrar por consola, por cada petición, el método, la ruta, el código de estado y el tiempo de respuesta, y añadir la cabecera `X-Process-Time` a la respuesta.
* **CORS** configurado en los tres servicios, con los orígenes permitidos leídos de una variable de entorno (prepara el terreno para el frontend con Vue.js, que se servirá desde otro origen).
* **Colección Postman**. Como en otras ocasiones, necesitarás montar una colección de Postman para testear el API. Recuerda que hay otras herramientas para hacer esto mismo, pero seguiremos con Postman, que ya la conocemos.
* **Datos de prueba**: crea un script `seed.py` en la raíz que **cargue datos de ejemplo a través de la API** (usuarios, recursos y varias reservas). No debe acceder directamente a las bases de datos: debe respetar las fronteras de los servicios.

#### 4. Calidad de la API y documentación

* La documentación **OpenAPI** generada (`/docs`) debe ser clara, con un `title` y `description` en cada servicio, `tags`, `summary` en cada endpoint y `description` en los campos más relevantes de los esquemas.
* Nombres de rutas, campos y mensajes de error **coherentes** entre los tres servicios.
* Acostúmbrate a crear siempre un **`README.md`** en la raíz de tus prouyectos. Este archivo debe incluir, como mínimo: 
   - descripción del proyecto
   - esquema de la arquitectura
   - instrucciones de arranque y, si procede, de instalación
   - ejemplos de peticiones
* Un archivo `.gitignore` adecuado al proyecto.

### Fases de desarrollo recomendadas

Para no saturarte, te recomiendo que sigas este orden:

1. **Fase 1: Preparación**. Crea el repositorio en Git con las tres carpetas. En cada una, crea el entorno virtual de Python diferenciado, instala FastAPI y haz un "hola mundo" que arranque en su puerto para comprobar que todo va bien. Tras esto, haz tu primer *commit*.
2. **Fase 2: Servicios `usuarios` y `recursos`**. Son los más sencillos y los más parecidos a lo que ya has hecho: modelos, esquemas, endpoints, validaciones, filtros y paginación. Monta las bases de datos con Docker Compose y pruébalos a fondo con Postman antes de seguir. Recuerda hacer commits frecuentes y atómicos.
3. **Fase 3: Servicio `reservas` sin comunicación**. Haz primero el servicio funcionando "a ciegas", confiando en que los identificadores son correctos. Céntrate en la validación de fechas, detección de solapamientos y cancelación. Esta es la parte con más lógica de negocio y conviene aislarla del resto.
4. **Fase 4: Comunicación entre servicios**. Añade las llamadas con `httpx`, las comprobaciones concurrentes con `asyncio.gather`, los timeouts y la gestión de posibles errores de comunicación (`503`, `504`, `502`...). Prueba el gestor de errores apagando servicios a propósito.
5. **Fase 5: Rematar el proyecto**. En esta última fase desarrolla los middlewares y el CORS, afina las variables de entorno, revisa el `seed.py` y la colección de Postman y redacta el `README.md`.

### Entrega de la práctica

La entrega debe cumplir **estrictamente** con estos requisitos. El incumplimiento de cualquiera de ellos puede conllevar penalización o rechazo de la entrega:

1. **ARCHIVO 1: `codigo.zip` (código fuente comprimido)**: Sube a Moodle Centros un archivo ZIP con tu proyecto. *EXCEPTUANDO los entornos virtuales (`.venv`), las carpetas `__pycache__` y los archivos de base de datos (`*.db`)*. (Si los incluyes, serás penalizado).
2. **ARCHIVO 2: `video.mp4` o `video.txt` (vídeo demostrativo)**: Graba un vídeo capturando tu pantalla y demostrando el funcionamiento de tu aplicación: el arranque, los tres servicios testeados con Postman, una reserva correcta, los casos típicos de error... Explícalo **con tu propia voz** (no con voz sintetizada). Sube el vídeo a Moodle Centros o sube un link enlace a YouTube/Drive, como prefieras.
3. **ARCHIVO 3: `repo.txt` (link a repositorio público)**: Incluye un enlace a tu repositorio público en GitHub o GitLab. *Se revisará el historial de commits*.
4. **ARCHIVO 4: `conversacion.pdf` (conversación con la IA)**: Sube un archivo con TODA tu conversación con la IA. También se admite en formato `.md`, `.txt` , `.odt` o `.docx`
5. **ARCHIVO 5: `colección.json` (colección de Postman)**: Incluye la colección exportada (archivo `.json`) con las peticiones que demuestren cada uno de los requisitos, incluidos los casos de error.

### Rúbrica de calificación

La evaluación se realizará según los siguientes ítems. Cada nivel de logro otorga una puntuación:
* **0**: Sin hacer o sin evidencia de esfuerzo.
* **1**: Hecho, pero con errores graves o muy incompleto.
* **2**: Hecho y funcional, pero mejorable (faltan detalles, bugs menores).
* **3**: Perfecto, cumple todos los requisitos con excelencia.

| Ítem evaluable | Peso | Nivel 0 | Nivel 1 | Nivel 2 | Nivel 3 |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **0. Uso ético y eficiente de la IA (Eliminatorio)** | **Requisito imprescindible** | No sabe explicar el código. Uso fraudulento de IA. | (No se aplica) | (No se aplica) | Explica y defiende el código perfectamente. |
| **1. Entrega en tiempo y forma** | **5%** | No entregado / Formato incorrecto. | Faltan requisitos de entrega o se incluyen `.venv` o bases de datos. | Cumple mayoría de normas, falta algún detalle en vídeo/repo/Postman. | Cumple escrupulosamente todas las normas, incluido el funcionamiento de `seed.py`. |
| **2. Control de versiones y documentación** | **5%** | Sin repositorio ni README. | Un único commit al final. README pobre o nulo. | Varios commits, README básico, OpenAPI usable pero sin descripciones. | Commits descriptivos. README con decisiones de diseño, OpenAPI cuidada y *Type Hints* en todo el código. |
| **3. ORM y persistencia (SQLAlchemy)** | **20%** | No hay persistencia funcional. | Modelos con errores graves, BD compartida o claves foráneas entre servicios. | Persistencia correcta y BD separadas, pero faltan restricciones (únicos, nulos) en los modelos. | Una BD por servicio, modelos limpios, restricciones correctas y sesión gestionada mediante inyección (`Depends`). |
| **4. Esquemas y validación (Pydantic)** | **20%** | Sin validación de entrada. | Usa un solo esquema para in/out, sin filtrar datos sensibles o sin validaciones estrictas. | Usa `response_model`, pero faltan validaciones complejas (fechas) o no restringe valores (Enums). | Separación in/out impecable. Usa `Field()`, enumeraciones, y validadores personalizados (`model_validator`). |
| **5. Endpoints y lógica de negocio** | **20%** | Rutas fallan constantemente o no existen. | Endpoints básicos. Faltan filtros, paginación o reglas clave (como los solapamientos). | Funcional, pero no controla todos los límites (4h max), o devuelve códigos HTTP genéricos (solo 200/500). | Lógica de negocio (solapamientos, desactivaciones) perfecta. Filtros/paginación operativos. Códigos HTTP rigurosos y exactos. |
| **6. Comunicación asíncrona (httpx)** | **20%** | Los servicios no se comunican. | Llamadas síncronas (bloqueantes), sin manejo de errores ni *timeouts*. | Asíncrono con `httpx`, pero sin llamadas concurrentes, o no captura ni traduce todos los errores (503/504). | `httpx` asíncrono, llamadas concurrentes con `gather`, timeouts explícitos y errores controlados y traducidos. |
| **7. Middleware y seguridad CORS** | **5%** | Sin CORS ni middleware. | CORS inseguro (`*`) o middleware incompleto. | CORS funcional pero estático en código. Middleware cuenta tiempos pero no inyecta cabecera (o viceversa). | Middleware registra y añade cabecera en cada servicio. CORS configurado estrictamente leyendo desde variables de entorno. |
| **8. Arquitectura Docker y variables de entorno (.env)** | **5%** | No se puede ejecutar. | Solo arranca a mano, con URLs fijas en el código. Falla el `docker compose`. | Levanta con Docker, pero la BD no persiste (sin volúmenes) o hay credenciales incrustadas en el código. | Reproducibilidad total con `docker compose up`. Comunicación por nombre de contenedor, volúmenes persistentes y todo extraído a `.env`. |

### Ampliaciones optativas para subir nota

Todas estas ampliaciones necesitarán que investigues algún aspecto avanzado de FastAPI para hacerlos. Son optativos, para quien termine pronto. Puedes intentar todos cuanto quieras (hasta **+1 punto** sobre la nota final, solo si el ítem 0 está en Nivel 3):

1. Usar PostgreSQL o MySQL en lugar de SQLite (+0,5)
2. Devolver `/reservas/{id}/detalle` con degradación elegante si un servicio no responde, en lugar de un error (+0,5)
3. Incluir tests con `pytest` y `dependency_overrides` (+0,5)
4. Reutilizar un único cliente `httpx` creado al arrancar la aplicación (+0,5).
5. Organizar rutas con `APIRouter` (+0,5)

*Recuerda que, para aprobar, es obligatorio obtener un Nivel 3 en el ítem 0 (Uso ético de IA). Este ítem se valorará con posterioridad al resto de la práctica, mediante la defensa oral.*
