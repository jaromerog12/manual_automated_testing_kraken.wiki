<pre>Para llevar este manual a cabalidad se debe descargar el el siguiente repositorio: 
https://github.com/jaromerog12/manual_automated_testing_kraken.git y situarse en la rama master. 
La entrega para la semana 8 se encuentra en el directorio week_8</pre>

En el repo se encuentran los resultados de ejecutar kraken y resemble en local, en esta se realizan pruebas e2e y VRT. para visualizarlas solo se debe dirigir a la ruta ***week_8/resemble/results/2023-05-27T15.47.45.853Z/*** y ejecutar el archivo ***report.html***


Antes de ejecutar las pruebas por primera vez en cualquier versión de ghost, se deben tener en cuenta las siguientes consideraciones:
* Tener instalado node: nodeJs v16.20.0

* Correr contenedor de ghost:

  ***Ghost 3.41.1:*** <code>docker run -d -e url=http://localhost:2368 -p 2368:2368 --name ghost_3.41.1 ghost:3.41.1</code>

  ***Ghost 3.41.2:*** <code>docker run -d -e url=http://localhost:2368 -p 2368:2368 --name ghost_3.41.2 ghost:3.41.2</code>

***PD: Para no complejizar la prueba con los puertos en correría cada una de las versiones de ghost, solo se debe tener un contenedor ejecutándose.***

* [Crear cuenta](https://github.com/jaromerog12/manual_automated_testing_kraken/wiki/Crear-cuenta-ghost) en la versión de ghost a probar. Las credenciales deben ser configuradas en el archivo ***properties.json*** en las llaves USERNAME Y PASSWORD.

* Navegar en la plataforma de ghost y dirigirde a la seción de [pages o páginas](http://localhost:2368/ghost/#/pages) y por lo menos crear una.


## Pruebas manuales automatizadas - Rippupet

1. ***Instalar dependencias:*** 

Abrir una terminal en la raíz del repo y dirigirse a la ruta ***week_8/RIPuppet/*** y ejecutar el comando ***npm install***

2. Editar archivo config.js agregando en la sección de values, usuario y contraseña, respectivamente, al igual que validar el el campo url este correcto

![image](https://github.com/jaromerog12/manual_automated_testing_kraken/assets/123959005/b539de25-b41f-45df-b4b9-07584ec02722)

3. ***Ejecutar pruebas:***

Dirigirse a la ruta ***week_8/RIPuppet/*** y ejecutar el comando ***node index.js***

4. ***Validar pruebas:***

Dirigirse al directorio ***week_8/RIPuppet/results***, dentro de este encontrar[a las subcarpetas de cada una de las pruebas realizadas y dentro de cada una de estas, deberá ejecutar el archivo ***report.html****. Ejemplo de ruta del directorio <code>week_8/RIPuppet/results/2023-05-27T17.23.28.523Z/chromium/report.html</code>

## Pruebas E2E - Kraken

1. ***Instalar dependencias:***
Abrir una terminal en la raíz del repo y dirigirse a la ruta ***week_8/kraken/*** y ejecutar el comando ***npm install***

2. ***Ejecutar pruebas:***

<code>Cada vez que se vaya a lanzar una prueba se deben eliminar todas las subcarpetas del directorio ***week_8/kraken/reports/*** </code>

Dirigirse a la ruta ***week_8/kraken/*** y ejecutar el comando <code>npx kraken-node run>

<code>Al ejecutar estas pruebas se crearán unas subcarpetas en el directorio ***week_8/kraken/reports***. Hay que tener muy en cuenta la versión de ghost que está bajo pruebas porque a partir de esa información se generarán los insumos para aplicar VRT con resemble.</code>

3. ***Generar insumos para pruebas VRT con resemble***

Siguiendo en la ruta ***week_8/kraken/*** ejecutar el comando <code>node generate_input_resemble.js ghost_3_41_1 o node generate_input_resemble.js ghost_3_41_2</code>  dependiendo de la versión de ghost que se encuentre bajo pruebas. Esta ejecución tomará el reporte generado por kraken y creará una estructura válida para que resemble pueda operar.

<pre>Después de realizar las pruebas con una versión, debe implementar los pasos desde el punto 2  
de Pruebas E2E - Kraken para la nueva versión</pre>


## Pruebas VRT - Resemble

1. ***instalar dependencias:***

Abrir una terminal en la raíz del repo y dirigirse a la ruta ***week_8/resemble/*** y ejecutar el comando ***npm install***

2. ***Ejecutar pruebas:***
Siguiendo en la ruta ***week_8/resemble/***, ejecutar el comando ***node index.js***

3. ***Validar pruebas:***

Dirigirse al directorio ***week_8/resemble/results***, dentro de este encontrará las subcarpetas de cada una de las pruebas realizadas y dentro de cada una de estas, deberá ejecutar el archivo ***report.html****. Ejemplo de ruta del directorio 

<code>week_8/resemble/results/2023-05-14T18.24.11.175Z/report.html</code>

## Pruebas E2E - cypress

En el repo descargado se encuentran 2 carpetas llamadas cypress-3.41.1 y cypress-3.41.2 dentro del folder week8/ las cuales se ejecutan de la misma manera como lo indica el siguiente manual.

[Ejecutar pruebas cypress](https://github.com/jaromerog12/manual_automated_testing_kraken/wiki/Ejecutar-escenarios)

