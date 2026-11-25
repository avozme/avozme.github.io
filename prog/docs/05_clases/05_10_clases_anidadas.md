---
layout: page
title: 5.10. Clases anidadas
permalink: /clases/clases-anidadas/
nav_order: 10
has_children: true
parent: 5. Clases
grandparent: Programación
---

## 5.10. Clases anidadas

Para terminar este capítulo, digamos unas breves palabras sobre clases anidadas.

Las clases pueden anidarse, es decir, pueden definirse unas dentro de otras.

```java
class Externa {
   ...
   class Interna {
   ...
   }
}
```

La clase interna es un miembro de la clase externa y, como tal, tendrá acceso a todos sus atributos y métodos, incluso a los privados. Y, como es lógico, podrá ser a su vez private, protected o public.

La clase anidada también puede ser estática o no. Si es estática no necesita instanciarse.

La instanciación de una clase anidada necesita la previa instanciación de la clase externa. Por ejemplo:

```java
Externa e = new Externa();
Interna i = e.new Interna();
```

La anidación de clases, aunque a veces es apropiada, puede dar lugar a situaciones confusas para el programador. Solo deberían anidarse las clases cuando esté muy claro que esa estructura responde a la lógica del problema y que la solución obtenida es la más simple posible. Esto sucede, por ejemplo, en clases que van a usarse en un único lugar de todo el sistema.
