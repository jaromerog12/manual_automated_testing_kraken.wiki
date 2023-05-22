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

Descripcion pasos generación de data pool apriori

1. Ingresamos y nos registramos en el sitio web Mockarro https://mockaroo.com/

2. Vamos a sección schema y seleccionamos al opción de crwación de schemas

![image](https://github.com/jaromerog12/manual_automated_testing_kraken/assets/123959005/ab903751-44b5-4887-a1d9-0452ffc75dd1)

3. Definimos los campos que necesitamos en nuestro esquema (titulos, parrafos, nombres de paises, etc)

![image](https://github.com/jaromerog12/manual_automated_testing_kraken/assets/123959005/cdff06c0-8e9f-46be-be57-43b019fe539e)

4. Definimos el tipo el formato, del resultados (.json, .csv) y como queremos que sea retornado (en un objeto, en un arreglo)

![image](https://github.com/jaromerog12/manual_automated_testing_kraken/assets/123959005/7eec5c9b-e7e0-4f0f-920b-2f5d2e34ab14)

5. Damos click en guardar

6. Seleccionamos la opción de Mock API y seleccionamos "Create Mock API"

![image](https://github.com/jaromerog12/manual_automated_testing_kraken/assets/123959005/db638178-f677-416c-906b-9878d781d6f3)

7.  Definimos la url de nuestra API, el numero de respuestas y el schema en el que se va a basar para retornar dichos datos

![image](https://github.com/jaromerog12/manual_automated_testing_kraken/assets/123959005/f13d3432-1040-4333-b81e-d48c205edc0f)



5.  

1. Creamos un folder llamado scripts
2. CReamos un archivo llamado 