<pre> En el repo se encuentran los resultados de ejecutar kraken y resemble en local, en esta se realizan pruebas e2e y VRT. para visualizarlas solo se debe dirigir a la ruta ***week_8/resemble/results/2023-05-27T15.47.45.853Z/*** y ejecutar el archivo ***report.html*** </pre>

## Pruebas manuales automatizadas - Rippupet

1. ***Instalar dependencias:*** 
<pre>Abrir una terminal en la raíz del repo y dirigirse a la ruta ***week_8/RIPuppet/*** y ejecutar el comando ***npm install***</pre>
2. ***Ejecutar pruebas:
<pre>***Dirigirse a la ruta ***week_8/RIPuppet/*** y ejecutar el comando ***node index.js***</pre>

## Pruebas E2E - Kraken

1. ***Instalar dependencias:***
<pre>Abrir una terminal en la raíz del repo y dirigirse a la ruta ***week_8/RIPuppet/*** y ejecutar el comando ***npm install***</pre>

<pre>Antes de ejecutar las pruebas E2E se debe tener en cuenta los siguientes items si es primera vez:
* Crear cuenta en la versión de ghost a probar. [crear cuenta] (http://localhost:2368/ghost/#/setup/one). Las credenciales deben ser configuradas en el archivo ***properties.json*** en las llaves USERNAME Y PASSWORD.
* Si es primera vez que va a ejecutar las pruebas, debe navegar en la plataforma de ghost y dirigirde a la seción de pages o páginas y por lo menos crear 1.
</pre>

2. ***Ejecutar pruebas:
<pre>***Dirigirse a la ruta ***week_8/kraken/*** y ejecutar el comando <code>node index.js></pre>