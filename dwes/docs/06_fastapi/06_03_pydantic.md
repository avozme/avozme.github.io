---
layout: page
title: 6.3 Creación de endpoints REST y validación con Pydantic
permalink: /fastapi/pydantic/
nav_order: 3
has_children: true
parent: 6 Microservicios con Python y FastAPI
grand_parent: Desarrollo Web en Entorno Servidor
---

## 6.3. Creación de endpoints REST y validación con Pydantic
{: .no_toc }

- TOC
{:toc}

[Descargar presentación](https://www.dropbox.com/scl/fi/yvh5n9lda0ivzp98yv3pw/06_03_endpoints_REST_validacion_Pydantic.pdf?rlkey=rr0sufv4imz654rys2mt9n96x&st=k5e0bgd7&dl=0){: .btn .btn-primary }

Ya sabemos qué es FastAPI, cómo se ejecuta con Uvicorn y cómo funciona su modelo asíncrono. Ahora toca aprender a **crear endpoints** para **montar un servicio web**.

A lo largo del apartado trabajaremos con un ejemplo: vamos a montar una pequeña **API de productos**. Por ahora los datos residirán en memoria RAM (en una estructura de Python), pero más adelante nos conectaremos a una base de datos real para obtenerlos de una tabla.

### 6.3.1. Operaciones CRUD básicas con decoradores

#### Qué es un decorador

En FastAPI las rutas se declaran con **decoradores**, que son como las **anotaciones** de Spring Boot. Es decir, líneas que empiezan por `@` y se colocan justo encima de una función.

Un decorador es, a grandes rasgos, algo que "envuelve" a una función para añadirle comportamiento. Podemos crear nuestros propios decoradores, pero eso excede el propósito de esta introducción. Con los que ya trae FastAPI tenemos suficiente.

Observa este ejemplo:

```python
@app.get("/products")
def list_products():
    ...
```

Esto significa: "cuando llegue una Request `GET /products`, ejecuta esta función". Más fácil, imposible, ¿no crees?

#### Los cinco decoradores del CRUD

En Laravel, `Route::apiResource` genera de golpe las rutas CRUD de un recurso. En FastAPI no hay un atajo equivalente. Tienes que declarar cada operación de forma explícita.

Cada operación CRUD tiene su método HTTP, su decorador y su código de estado habitual:

| Operación | Método HTTP | Decorador | Ruta típica | Respuesta de éxito habitual | Respuestas de error habituales |
|---|---|---|---|---|---|
| Obtener todos | GET | `@app.get()` | `/products` | 200 + lista de productos | 403 |
| Obtener uno | GET | `@app.get()` | `/products/{id}` | 200 + datos del producto | 403 o 404 |
| Crear | POST | `@app.post()` | `/products` | 201 + datos del producto y/o mensaje | 403, 409 o 422 |
| Actualizar (total) | PUT | `@app.put()` | `/products/{id}` | 200 + datos del producto y/o mensaje | 403, 404, 409 o 422 |
| Actualizar (parcial) | PATCH | `@app.patch()` | `/products/{id}` | 200 + datos del producto y/o mensaje | 403, 404, 409 o 422 |
| Eliminar | DELETE | `@app.delete()` | `/products/{id}` | 204 (sin cuerpo) | 403 o 404 |

Lógicamente, los códigos de error HTTP habituales también se pueden (y deben) usar como respuesta en caso de error. Esos no cambian con respecto a Laravel o Spring Boot:

- **400 Bad Request**. La petición es incorrecta o no cumple alguna condición de negocio.
- **401 Unauthorized**. El usuario no está autenticado.
- **403 Forbidden**. El usuario está autenticado, pero no tiene permisos para realizar la operación.
- **404 Not Found**. El recurso solicitado no existe.
- **405 Method Not Allowed**. Se utiliza un método HTTP no permitido para esa ruta.
- **409 Conflict**. Existe un conflicto con el estado actual del recurso (por ejemplo, intentar crear un producto con un código que ya existe).
- **422 Unprocessable Entity**. Los datos enviados no superan la validación de FastAPI (por ejemplo, un precio que debería ser numérico y no lo es).
- **500 Internal Server Error**. Se ha producido un error inesperado en el servidor. ***ESTE ERROR NUNCA DEBERÍA OCURRIR EN UN SERVICIO BIEN PROGRAMADO***.
- **503 Service Unavailable**. El servicio no está disponible temporalmente (por ejemplo, porque la base de datos no responde).

#### Un CRUD completo en memoria

Este es el archivo `main.py` completo para implementar un CRUD de productos (solo falta el acceso a BD, los datos van a estar de momento en un diccionario creado directamente en el código).

Léelo con calma. Casi todo te sonará y los detalles nuevos los explicamos justo debajo.

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()

# Declaración de atributos del modelo Pydantic
class Product(BaseModel):
    name: str
    description: str
    price: float
    stock: int = 0

# "Base de datos" provisional en memoria, que será un diccionario con pares id -> producto
products: dict[int, dict] = {}

@app.get("/products")
def list_products():
    return list(products.values())

@app.get("/products/{product_id}")
def get_product(product_id: int):
    if product_id not in products:
        raise HTTPException(status_code=404, detail="Producto no encontrado")
    return products[product_id]

@app.post("/products", status_code=201)
def create_product(product: Product):
    new_id = max(products, default=0) + 1   # el mayor id actual + 1
    products[new_id] = {"id": new_id, **product.model_dump()}
    return products[new_id]

@app.put("/products/{product_id}")
def update_product(product_id: int, product: Product):
    if product_id not in products:
        raise HTTPException(status_code=404, detail="Producto no encontrado")
    products[product_id] = {"id": product_id, **product.model_dump()}
    return products[product_id]

@app.delete("/products/{product_id}", status_code=204)
def delete_product(product_id: int):
    if product_id not in products:
        raise HTTPException(status_code=404, detail="Producto no encontrado")
    del products[product_id]
```

Algunas aclaraciones sobre el código anterior:

- `Product` es el **modelo**: describe la forma del JSON que esperamos recibir. Hablamos más de los modelos Pydantic en el apartado 6.3.3.
- `status_code=201`. Por defecto FastAPI responde con `200` al return de la función. Si quieres otro código HTTP de éxito, lo debes indicar en el decorador.
- `HTTPException`: las excepciones en Python se lanzan con `raise` (como un `throw` en Java o PHP) y FastAPI las convierte en una respuesta HTTP con ese código de error y un JSON con los detalles.
- `{"id": new_id, **product.model_dump()}`: `model_dump()` convierte el modelo Pydantic en un `dict`, y `**` lo "desempaqueta" dentro del nuevo diccionario.
- `max(products, default=0)`: recorre las claves del diccionario y devuelve la mayor; si está vacío, devuelve `0` (solo es un truco para generar identificadores mientras no tengamos una base de datos que lo haga por nosotros).

**Puedes probarlo con Postman**. Arranca el servidor (`uvicorn main:app --reload`) y prueba esta secuencia:

1. Crea un producto nuevo:
    - Crea el request `POST http://127.0.0.1:8000/products`
    - Añade un cuerpo como: `{ "name": "Teclado mecánico", "price": 59.9, "stock": 12 }`
    - Lanza el request.
    - Recibirás un `201` como respuesta con los datos del producto creado y su `id`.
2. Comprueba que el producto existe:
    - Lanza `GET /products` y `GET /products/1` con Postman o con un navegador web.
3. Modifica el producto con el request `PUT /products/1` y un JSON modificado.
4. Borra el producto con `DELETE /products/1` (recibirás `204` sin cuerpo)
5. Comprueba que el producto ya no existe: vuelve a pedir `GET /products/1` para obtener un `404`.

### 6.3.2. Parámetros de entrada

Una petición HTTP, como sabemos, puede llevar al servidor datos por tres vías:

1. Dentro de la **ruta**, en forma de **parámetros de ruta o segmentos**.
   - Ejemplo: `GET /products/38`
2. En la **cadena de consulta** o **query string**, del estilo `?clave=valor`.
   - Ejemplo: `GET /products?action=show&id=38`
3. En el **cuerpo** de la propia petición http. En este caso los datos no son visibles en la ruta.
   - Ejemplo: `POST /products`

FastAPI distingue estos tres modos de enviar datos a partir de cómo declares tu decorador y los parámetros de la función que trabaja con el decorador. No son necesarias anotaciones especiales en los casos habituales:

1. **Los parámetros de ruta o segmentos** como en `GET /products/38` se colocan entre llaves {...} en el decorador y deben coincidir con los parámetros de la función:
     ```python
     @app.get("/products/{product_id}")
     def show_product(product_id: int)...
     ```
2. **Los query strings** como en `GET /products?action=show&id=38` se colocan como parámetros de la función:
     ```python
     @app.get("/products")
     def show_product(action: str, id: int)...
     ```
3. **Los datos ocultos en el cuerpo del request** como en `POST /products` se colocan como un modelo Pydantic en los parámetros de la función:
     ```python
     @app.post("/products")
     def store_product(product: Product)...
     ```


Vamos a ver con más detalle cómo construir funciones que trabajen con cada uno de estos tipos de request.

#### A) Parámetros de ruta (path parameters) o segmentos

Estos datos aparecen integrados en la propia URL en forma de segmentos, como en `GET /products/38`.

Los datos se representan **entre llaves** en el decorador. El **nombre** entre llaves *debe coincidir con el de un parámetro de la función*, y su **tipo** determina la conversión y la validación:

```python
@app.get("/products/{product_id}")
def show_product(product_id: int):
    ...
```

En este ejemplo:

- `GET /products/3` → `product_id` vale `3` (ya convertido a `int`).
- `GET /products/abc` → FastAPI responde automáticamente un error `422` y no ejecuta la función, porque `abc` no es un entero, sin necesidad de escribir ninguna validación.

**Cuidado con el orden de las rutas.** FastAPI las evalúa en el orden en que las declaras. Si tienes una ruta fija y otra con parámetro que podrían coincidir, la fija debe ir **antes**:

```python
@app.get("/products/summary")        # va primero
def summary(): ...

@app.get("/products/{product_id}")   # si fuera primero, "summary" se interpretaría como un id
def show_product(product_id: int): ...
```

#### B) Cadenas de consulta (query strings)

Estos datos son los que aparecen tras el `?` en la URL, como en `GET /products/search?product_name=mouse&max_price=100&limit=8`

En este caso, los parámetros que vienen por la URL no se indican en el decorador, sino en los parámetros de la función.

Cualquier parámetro de tipo simple que aparezca en la URL y no esté en la ruta del decorador, se considera parte de la query consulta.

```python
@app.get("/products/search")
def search_products(
    product_name: str,
    max_price: float | None = None,
    limit: Annotated[int, Query(ge=1, le=100)] = 10,
):
    ...
```

Aquí estamos diciendo que la ruta es `GET /products/search` y que a continuación podría llevar 3 variables en forma de query string:
- `product_name` → un string obligatorio (porque no tiene valor por defecto)
- `max_price` → un float optativo (valor por defecto `None`)
- `limit` → un int optativo (valor por defecto `10`). Este, además, tiene más restricciones: tiene que ser mayor o igual que 1 y menor o igual que 100.

Así que todas estas rutas son válidas y ejecutarán `search_products()`:

```text
GET /products/search?product_name=mouse
GET /products/search?product_name=mouse&max_price=50
GET /products/search?product_name=mouse&max_price=50&limit=10
```

En cambio, algo como `GET /products/search?limit=500` devolverá un `422`, porque no hemos incluido `product_name`, que es obligatorio, y hemos infringido la restricción de `limit`, que debe estar entre 1 y 100.

Podemos escribir una versión completa (aunque aún con datos en memoria) de la función. Recuerda declararla **antes** de `/products/{product_id}`, como vimos en el apartado anterior, para que `search` no se interprete como un id:

```python
from typing import Annotated
from fastapi import Query

@app.get("/products/search")
def search_products(
    product_name: str,
    max_price: float | None = None,
    limit: Annotated[int, Query(ge=1, le=100)] = 10,
):
    result = list(products.values())
    result = [p for p in result if product_name.lower() in p["name"].lower()]
    if max_price is not None:
        result = [p for p in result if p["price"] <= max_price]
    return result[:limit]
```

#### C) Cuerpo de la petición (request body)

En este caso, en la URL no se ven los datos, sino que van empaquetados en la petición http (puedes verlos analizando el paquete http con las herramientas de desarrollador de tu navegador web o con Postman)

La URL sería algo como `/products`. Parece que no lleva datos, pero sí los lleva, escondidos en el cuerpo de la request.

FastAPI esperará que los datos lleguen de esta manera cuando un parámetro de la función es un **modelo Pydantic**, es decir, una clase que hereda de `BaseModel`.

Esto solo puede usarse con `POST`, `PUT` y `PATCH` (con `GET` se podría hacer, pero está desaconsejado).

Observa este ejemplo, donde el parámetro de la función `create_product` es un objeto de tipo `Product`:

```python
@app.post("/products", status_code=201)
def create_product(product: Product):
    ...
```

Con ese único parámetro, FastAPI hace por ti todo esto:

1. Lee el cuerpo de la request.
2. Comprueba que contiene los campos requeridos para el objeto de tipo `Product` y que los tipos son correctos.
3. Te entrega una instancia de `Product` lista para usar (con todos sus datos en su sitio: `product.name`, `product.price`...).
4. Y, si algo falla, responde un error `422` sin llegar a ejecutar la función y sin necesidad de escribir validaciones explícitas.

Por ejemplo, si envías en el cuerpo de una request POST algo como `{"name": "Keyboard"}` (sin `price`), recibirás de FastAPI una respuesta parecida a esta:

```json
{
  "detail": [
    {
      "type": "missing",
      "loc": ["body", "price"],
      "msg": "Field required",
      "input": { "name": "Keyboard" }
    }
  ]
}
```

Observa que `loc` incluso te indica **dónde** está el problema.

#### Combinar los 3 métodos en la misma función

También se pueden combinar los tres tipos de parámetro (parámetro de ruta, cadena de consulta y cuerpo del request) en una misma función, y FastAPI sabrá distinguir dónde viene cada dato.

Por ejemplo:

```python
@app.put("/products/{product_id}")
def update_product(
    product_id: int,          # parámetro de ruta (es parte de la ruta indicada en el decorador)
    product: Product,         # cuerpo del request (es un modelo Pydantic)
    notify: bool = False,     # cadena de consulta (es un tipo simple fuera de la ruta)
):
    ...
```

### 6.3.3. Modelado y validación de datos con Pydantic

#### Definir esquemas heredando de BaseModel

Ya hemos visto que un **esquema** (o modelo) en Pydantic es una clase que hereda de `BaseModel` cuyos atributos son los campos del objeto, anotados con su tipo:

```python
from pydantic import BaseModel

class Product(BaseModel):
    name: str                        # obligatorio
    description: str | None = None   # opcional (puede ser None)
    price: float                     # obligatorio
    stock: int = 0                   # opcional, con valor por defecto
```

Las reglas son muy sencillas:

- **Sin valor por defecto** → el campo es **obligatorio**.
- **Con valor por defecto** → el campo es opcional y toma ese valor si no llega.
- **`tipo | None = None`** → el campo es opcional y además admite `None` (como null) explícito.

Por tanto:

```python
p = Product(name="Mouse", price=19.9)
print(p.stock)         # 0 (valor por defecto)
print(p.model_dump())  # {'name': 'Mouse', 'description': None, 'price': 19.9, 'stock': 0}
```

#### Validación automática

Pydantic valida el modelo **al crear la instancia**. Y no solo comprueba los tipos, sino que también los **convierte** cuando es seguro hacerlo:

- `{"price": "19.99"}` → se convierte a `19.99` (un `str` que representa un número es válido para un `float`).
- `{"stock": "5"}` → se convierte al entero `5`.
- `{"stock": "many"}` o `{"stock": 3.5}` → esto da un **error** (no se puede convertir a `int` sin perder información).
- Los **campos que no están en el modelo se ignoran**, lo que evita que un cliente te "cuele" datos que no esperabas.

Para **otras restricciones** más finas puede usarse `Field()`, como en este ejemplo:

```python
from pydantic import BaseModel, Field

class Product(BaseModel):
    name: str = Field(min_length=3, max_length=50)
    description: str | None = None
    price: float = Field(gt=0)
    stock: int = Field(default=0, ge=0)
```

Aquí estamos exigiendo que el nombre tenga entre 3 y 50 caracteres, el precio sea mayor que cero y el stock no puede ser negativo.

#### Esquemas distintos para entrada y salida

Hay un detalle del CRUD de ejemplo anterior que no es del todo correcto: al crear un producto, el cliente **no** debería enviar el `id` (lo genera el servidor), pero en la respuesta **sí** queremos devolverlo.

Para eso es necesario usar **dos esquemas** ligeramente distintos (uno con `id` y otro sin él). La herencia de clases resuelve el problema sin repetir código:

```python
# Esta clase es lo que se espera recibir al crear un producto
class ProductCreate(BaseModel):
    name: str = Field(min_length=3, max_length=50)
    price: float = Field(gt=0)
    stock: int = Field(default=0, ge=0)

# Esta clase es lo que se devolverá al crear un producto
# Es idéntica a la anterior, pero añade el id
class ProductResponse(ProductCreate):
    id: int
```

Ahora solo quedaría **indicarlo en los endpoints**, usando `response_model` para decirle a FastAPI cómo debe ser la respuesta:

```python
@app.post("/products", status_code=201, response_model=ProductResponse)
def create_product(product: ProductCreate):
    new_id = max(products, default=0) + 1
    products[new_id] = {"id": new_id, **product.model_dump()}
    return products[new_id]

@app.get("/products", response_model=list[ProductResponse])
def list_products():
    return list(products.values())
```

Con `response_model`, FastAPI **filtra y valida lo que devuelves**: si tu función devolviera campos de más (por ejemplo, una contraseña en un modelo de usuario), no saldrían en el JSON.


### 6.3.4. Documentación automática OpenAPI: Swagger UI y ReDoc

**OpenAPI** es un estándar para **describir** APIs REST en un archivo JSON

La descripción incluye cosas como qué endpoints existen, qué parámetros aceptan, qué cuerpo esperan y qué respuestas devuelven. Antes se conocía como *especificación **Swagger***, y por eso en algunos sitios se sigue llamando así.

**No tienes que escribir ese archivo**. FastAPI lo genera automáticamente leyendo tus rutas, tus *type hints* y tus modelos Pydantic.

Con el servidor en marcha, la documentación se autogenera en tres endpoints:

- `/docs` - Aquí está **Swagger UI**, es decir, una interfaz de usuario donde un humano puede leer la documentación de forma interactiva. ¡E incluso probar la API!
- `/redoc` - Aquí está la misma documentación en un formato más pensado para lectura tradicional.
- `/openapi.json` - Aquí está el "contrato" OpenAPI en bruto, en formato JSON.