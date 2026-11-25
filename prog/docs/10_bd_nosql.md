---
layout: page
title: 10. Acceso a bases de datos NoSQL
permalink: /acceso-bd-nosql/
nav_order: 10
has_children: true
parent: Programación
---
# UD 10. Acceso a bases de datos NoSQL
{: .no_toc }

![Imagen de introducción al tema 10](../assets/images/10_intro.png)

{: .no_toc }
- TOC
{:toc}

En este capítulo exploraremos los **límites de las bases de datos relacionales** cuando se utilizan desde Java y las alternativas que han surgido para superarlos. Aunque el modelo relacional y JDBC son herramientas fundamentales, no siempre se adaptan bien a la forma en que representamos los objetos en programación, lo que da lugar al conocido “desajuste objeto-relacional” o “desajuste de impedancia”.

A partir de aquí, conoceremos distintos enfoques para abordar este problema. Revisaremos brevemente las **bases de datos orientadas a objetos**, hoy en desuso, y nos introduciremos en los **ORM (Object-Relational Mapping)**, que permiten mapear objetos Java a tablas de forma más natural. En este contexto, introduciremos **JPA** como el API estándar de Java para hacer ORM e **Hibernate** como una de sus implementaciones más utilizadas.

Finalmente, presentaremos una primera aproximación a las **bases de datos NoSQL**, en particular **MongoDB**, que propone un modelo diferente basado en el uso de documentos en lugar de tablas y que pone énfasis en la flexibilidad más que en la estructura.
