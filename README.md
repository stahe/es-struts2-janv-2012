# Introducción al marco Struts 2 a través de ejemplos (2012)

🔗 **Curso en línea:**
[https://stahe.github.io/es-struts2-janv-2012/](https://stahe.github.io/es-struts2-janv-2012/)

---

## Resumen

Este documento ofrece una **introducción al marco Struts 2** mediante un enfoque paso a paso basado en ejemplos.

Struts 2 es un marco web de Java que proporciona:

* un conjunto de bibliotecas distribuidas como archivos **JAR**
* un marco de desarrollo que estructura la forma en que se diseña una aplicación web

El objetivo es comprender los conceptos fundamentales de Struts 2 a través de la práctica.

---

## Requisitos previos

Para seguir los ejemplos, necesitas:

* conocimientos básicos de **Java**
* conocimientos básicos de **desarrollo web**, en particular de **HTML**

Hay recursos adicionales disponibles en:

* [http://developpez.com](http://developpez.com)
* [http://stahe.github.io](http://stahe.github.io)

---

## Lecturas recomendadas

Para obtener más información:

* **[ref1]** Documentación oficial de Struts 2 (sitio web oficial del proyecto)
* **[ref2]** *Struts 2 in Action*
  Donald Brown – Chad Michael Davis – Scott Stanlick
  Manning Publications

El documento hace referencia ocasionalmente a *Struts 2 in Action* para explorar ciertos aspectos técnicos con mayor profundidad.

---

## Objetivo educativo

Este documento se ha redactado de manera que pueda leerse sin necesidad de un ordenador.
Se incluyen numerosas capturas de pantalla para facilitar la comprensión.

---

## El papel de Struts 2 en una aplicación web

Struts 2 opera **exclusivamente dentro de la capa web** de una arquitectura típica de múltiples capas.

### Arquitectura general

Una aplicación web típica puede estructurarse de la siguiente manera:

### 1️⃣ Capa web

* Interfaz de usuario (navegador)
* Gestión de solicitudes HTTP
* Generación de respuestas
* **Struts 2 reside exclusivamente en esta capa**

### 2️⃣ Capa de negocio

* Implementa reglas de negocio
* Ejemplo: calcular un salario, generar una factura
* Utiliza:

  * datos de la capa web
  * datos de la base de datos a través de la capa DAO

### 3️⃣ Capa DAO / JPA / JDBC

* Gestión del acceso a datos
* DAO: Objetos de acceso a datos
* JPA: API de persistencia de Java
* JDBC: acceso a bases de datos de bajo nivel
* JPA actúa como un ORM (mapeador relacional de objetos)

### 4️⃣ Integración de capas

Puede proporcionarla:

* **Spring**
* **EJB3 (Enterprise Java Bean)**

---

## Organización de los ejemplos

La mayoría de los ejemplos de este documento utilizan **solo la capa web** para centrarse en Struts 2.

Al final del documento, se crea una **aplicación web multicapa completa**:
* Capa web
* Capa de negocio
* Capa DAO
* Capa JPA / Hibernate
* Acceso a la base de datos vía JDBC

Las capas de negocio y de persistencia se proporcionan como archivos JAR para que el lector pueda centrarse principalmente en la capa web.

---

## Destinatarios

* Desarrolladores de Java que deseen aprender Struts 2
* Estudiantes de desarrollo web en Java
* Cualquier persona que desee comprender la integración de Struts 2 en una arquitectura multicapa

---

## Autor

Serge Tahé: Curso publicado originalmente en developpez.com
Versión de 2012

---
