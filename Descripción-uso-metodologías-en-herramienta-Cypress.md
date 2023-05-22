# Descripción uso metodologías en herramienta Cypress

Para poder realizar unas preubas de generación de datos de manera efectiva, hemos usado las siguientes herramientas.

* Herramienta base
   * Cypress
* Herramientas complementarias
   * Mockaroo: generación de datos pseudoaleatorios y apriori
   * Faker: generación de datos aleatorios

Descripcion pasos construccion del proyecto

1. Hemos creado un proyecto usando la libreria Cypress para ejecución de preubas tipo e2e (End to end), la cual contiene la siguiente estructura

![image](https://github.com/jaromerog12/manual_automated_testing_kraken/assets/123959005/2b915cc3-ba34-4667-b141-f95f33b81cc2)

* e2e: folder el cual contiene los archivos de pruebas principales para la ejecución de pruebas en la funcioanlidades
  * general
  * login
  * pages
  * post
  * staff
  * tags

* fixtures: folder de recursos de los test unitarios, en este folder encontramos recursos como:
  * page-object: patron de diseño de pruebas
  * data pools apriori
  * data pools pseudoaleatorios

* given-when-then: folder el cual contiene los archivos tipo given-when-then(patron de diseño) con las funcionalidades principales de la prueba

* Scripts: folder el cual contiene los scripts para generar los data pools apriori

* Command: folder el cual contiene funcionalidades genéricas programadas por el desarrollador las cuales se ejecutan a nivel de comandos, como loguearse  
en la aplicación, generar data paools pseudoaleatorios 