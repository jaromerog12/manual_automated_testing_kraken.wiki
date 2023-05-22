# Descripción uso metodologías en herramienta Cypress

Para poder realizar unas preubas de generación de datos de manera efectiva, hemos usado las siguientes herramientas.

* Herramienta base
   * Cypress
* Herramientas complementarias
   * Mockaroo: generación de datos pseudoaleatorios y apriori
   * Faker: generación de datos aleatorios

# Descripcion pasos construccion del proyecto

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

# Descripcion pasos configuración Mockaroo para generación de Data Pools 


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

# Descripcion pasos generación de data pool apriori

1. Seguir los pasos de creación y configuración de Mockaroo mencionados anteriormente de acuerdo a la necesidad de mis pruebas 

2. Creamos un folder llamado scripts, internamente creamos un archivo .js llamado data-pool-apriori

![image](https://github.com/jaromerog12/manual_automated_testing_kraken/assets/123959005/6c06fb0d-62ca-4ac5-a540-13def262b742)

3. Internamente con ayuda de la libreria **axios** creamos una función que llame via REST a nuestra API y guarde la respuesta en un archivo .json

![image](https://github.com/jaromerog12/manual_automated_testing_kraken/assets/123959005/344ee731-85c4-4c32-98ac-61e3f486aa89)

4. Ejecutamos el comando node data-pool-apriori antes de ejecutar las pruebas 

5. Revisamos el folder fixtures/data-pool-apriori para visualizar los data pool generados

![image](https://github.com/jaromerog12/manual_automated_testing_kraken/assets/123959005/8bab4d6e-1d6c-4aae-99ba-68fbe0844568)

6. En nuestro test a través de una función javascript leemos el data pool apriori, interpretamos sus datos y los insertamos en nuestros componentes web a probar 

![image](https://github.com/jaromerog12/manual_automated_testing_kraken/assets/123959005/1209cc7b-e56b-4d37-a615-591d6a0f7e06)

![image](https://github.com/jaromerog12/manual_automated_testing_kraken/assets/123959005/fe702404-e70f-4782-9d86-c2a670e880c0)

# Descripcion pasos generación de data pool pseudoaleatorio

1. Seguir los pasos de creación y configuración de Mockaroo mencionados anteriormente de acuerdo a la necesidad de mis pruebas 

2. En nuestro folder support/ archivo **Commands.js** creamos unas función global para consumir nuestra API, interpretar el resultado y guardarlo en un archivo .json

![image](https://github.com/jaromerog12/manual_automated_testing_kraken/assets/123959005/ade56cc7-1554-4084-99a5-7d50bb87bddf)

3. Revisamos nuestro folder /fixtures/data-pool-pseudoaleatorio con los archivos pseudoaleatorios creados

![image](https://github.com/jaromerog12/manual_automated_testing_kraken/assets/123959005/f495a3ff-0fac-4714-ba67-12f936b295a7)

4. En nuestros test, en el metodo before (metodo que se ejecuta cada vez que se da inicio a ejecutar las pruebas), llamamos a esta funcion para que genere los data pools pseudoaleatorios

![image](https://github.com/jaromerog12/manual_automated_testing_kraken/assets/123959005/84128123-a6e7-45eb-8891-e03d3132d899)

5. En nuestro test a través de una función javascript leemos el data pool pseudo aletario, interpretamos sus datos y los insertamos en nuestros componentes web a probar 

![image](https://github.com/jaromerog12/manual_automated_testing_kraken/assets/123959005/da1622e0-d69d-43df-a9f0-ab112fadd941)

# Descripcion pasos generación aleatorio

1. Importamos la libreria faker en nuestro proyecto mediante el comando npm i @faker-js/faker

2. Importamos la libreria en nuestro test especifico

![image](https://github.com/jaromerog12/manual_automated_testing_kraken/assets/123959005/60abc436-3a85-48d1-828c-f15f43572fb2)

3. Usamos las funciones que nos provee facker

![image](https://github.com/jaromerog12/manual_automated_testing_kraken/assets/123959005/2008ed1a-bbaa-41c6-ada9-0bcbbd3b0c61)
 



