---
layout: page
title: 11.10. Y ahora, ¿qué?
permalink: /introduccion-spring-boot/ahora/
nav_order: 10
has_children: true
parent: 11. Introducción a Spring Boot
grandparent: Programación
---

## 11.10. Y ahora, ¿qué?

A lo largo de este pequeño recorrido hemos visto una **primera aproximación a Spring Boot**, y a las aplicaciones web de backend de tipo SSR, es decir, que generan sus propias vistas en el servidor.

Nuestro objetivo no es dominar Spring Boot en profundidad ni volvernos expertos en desarrollo web (¡eso solo ocurrirá con los años y la experiencia!), sino abrir una pequeña ventana a cómo funcionan las aplicaciones web modernas. El próximo curso, si estás estudiando Desarrollo de Aplicaciones Web, ampliarás todo lo que hemos visto (aunque seguirás sin ser “un experto”).

La estructura típica de los proyectos Spring Boot (Entities, Repositories, Services, Controllers, Vistas) es muy semejante a la de otros frameworks para backend, como Laravel (que usa PHP en lugar de Java), Django (que usa Python) o Nest (que usa Javascript). Hay pequeñas diferencias de nomenclatura y organización, pero la esencia es la misma, así que todo lo que has aprendido te resultará muy útil para profundizar en esos y otros frameworks.

Sin embargo, para hacer desarrollo web moderno aún te faltan varios componentes de la arquitectura web habitual. Normalmente, una aplicación web se divide en tres grandes bloques:

```text
Frontend
↓
Backend
↓
Base de datos
```

En esta introducción a Spring Boot hemos trabajado en el lado del **backend** y de la **base de datos**. Es el mismo lugar donde trabajan **Laravel** (PHP), **Django** (Python) o **Nest** (Javascript).

El **frontend** es la **interfaz que ve el usuario y que se ejecuta en el navegador web o en la aplicación móvil**. Casi siempre está escrito en **Javascript** o **Typescript** (un Javascript supervitaminado), o, más en concreto, está escrito con algún framework para Javascript como **Angular, React, Vue, Next o Svelte**. Estos frameworks se encargan de construir interfaces dinámicas y aplicaciones web muy interactivas, descargando al programador del trabajo más tedioso, como hacen los frameworks de backend, pero en el frontend.

El trabajo en segundo curso de Desarrollo de Aplicaciones Web consiste, sobre todo, en aprender a utilizar todas (o gran parte) de esas tecnologías para construir aplicaciones web completas y siguiendo los estándares modernos de desarrollo.

De momento, mi consejo es que practiques con Spring Boot para construir aplicaciones SSR sencillas que generen sus propias vistas HTML. Si esto te sabe a poco y quieres más, échale un vistazo a alguna de las tecnologías del lado front, como React o Vue, para empezar a crear tus primeros frontend que consuman los datos generados desde Spring Boot.

**Ejercicios propuestos del Apéndice I**
