## Version a probar 

Ghost 3.41.1 puerto 2368
Node version 16

## Configuración GHOST con Docker

1. Ejecutar el comando **docker run -d -e url=http://localhost:2368/ -p 2368:2368 --name ghost_3.41.1 ghost:3.41.1**

2. Una vez levantado el contenedor, acceder a la url del aplicativo [http://localhost:2368/ghost](http://localhost:2368/ghost)

3. De no tener usuario, porfavor dar click en el boton "Create new Account"

![image](https://github.com/jaromerog12/manual_automated_testing_kraken/assets/123959005/af711da4-9ef0-49c7-9a10-d45a756fab75)

4. Llenar los datos solicitados en el formulario para crear la cuenta y dar click en "Last step, Invite staff user"

![image](https://github.com/jaromerog12/manual_automated_testing_kraken/assets/123959005/197e49ea-77fd-4e3b-8e54-ceb5be86ea5c)
 
5. Dar click en "I'll do this later"

![image](https://github.com/jaromerog12/manual_automated_testing_kraken/assets/123959005/4301551f-83f0-460f-b34e-4e8a6c485d33)

## Ejecutar escenarios

Para correr los tests se ha utilizado ***cypress***.

<pre>Para llevar a cabalidad este manual, se debe tener previamente instalado NodeJS</pre>

1. Abrir una terminal de comandos e instalar la última version estable de cypress a través de nodejs mediante el comando
<pre>npm install cypress</pre>

2. Es posible que toque cerrar y volver a abrir la terminal para que detecte el nuevo paquete y por ende el nuevo comando ***cypress***

3. Descargar el [repo](https://github.com/jaromerog12/manual_automated_testing_kraken.git) en la rama ***master***

4. Ubicarse en el directorio ***cypress*** y ejecutar el comando <code>npm install</code>

![Captura de Pantalla 2023-05-21 a la(s) 7 02 11 p m](https://github.com/jaromerog12/manual_automated_testing_kraken/assets/123956457/452facbc-bb64-4b9c-b318-7618af7fec06)

5. Pararse en la ruta cypress/scripts/ y ejecutar el comando **node data-pool-apriori.js** para generar los data pool apriori

6. Revisar folder cypress/fixtures/data-pool-apriori y ver que se crearon los data pool correspondientes 

![image](https://github.com/jaromerog12/manual_automated_testing_kraken/assets/123959005/384328ea-bdd9-4838-ad59-922d91bfb6a5)

7. En la ruta fixture abrir el archivo page-object.json y en la sección **sign_in** reemplazar en **username**y **password** con el usuario y contraseña que habitualmente use en la aplicación, ya sea el creado en los pasos iniciales, o si ya tenia otro creado **ghost version 3.41.1**

![image](https://github.com/jaromerog12/manual_automated_testing_kraken/assets/123959005/384328ea-bdd9-4838-ad59-922d91bfb6a5)

![image](https://github.com/jaromerog12/manual_automated_testing_kraken/assets/123959005/150bbd41-61bb-456f-b770-fb38745281b5)

8. Abrir una terminal de comandos, y ejecutar el siguiente comando para abrir una consola de cypress <pre>cypress open</pre> si no abre, ubicarse en el directorio ***cypress*** y ejecutar el comando <pre>npx cypress open</pre>

9. Agregar la carpeta cypress desde el repo que se descargó en el paso 3. (Paso no aplica, si se ejecuta **npx cypress open** desde el directorio ***cypress***)
<img width="1792" alt="add_project" src="https://github.com/jaromerog12/manual_automated_testing_kraken/assets/123956457/6c749e3e-bf21-44fe-a787-f1196a2ba757">

10. En el paso siguiente escoger E2E Testing.
![Captura de Pantalla 2023-05-21 a la(s) 6 44 48 p m](https://github.com/jaromerog12/manual_automated_testing_kraken/assets/123956457/4959b258-c839-44d6-932b-6d362dd0ed04)

11. Se escoge el navegador en el cual se crrerán las pruebas (se recomienda Electron y si tiene disponible Chronium)
![Captura de Pantalla 2023-05-21 a la(s) 6 46 37 p m](https://github.com/jaromerog12/manual_automated_testing_kraken/assets/123956457/e9fd8e8c-dca3-4cf7-8d83-28c0d64e7e22)

12. En el dashboard de cypress, en el menú vertical izquierdo escoger  la opción ***Specs*** y en la parte derecha mostrará el listado de archivos con las pruebas.
<img width="1780" alt="Captura de Pantalla 2023-05-21 a la(s) 6 48 29 p m" src="https://github.com/jaromerog12/manual_automated_testing_kraken/assets/123956457/edbd6077-8c74-4d69-a183-b239fd4f4869">

13. Presionar click sobre el archivo que desea ejecutar y se abrirá un nuevo apartado del dashboard donde se mostrará el archivo de pruebas en ejecución.
<img width="729" alt="Captura de Pantalla 2023-05-21 a la(s) 6 55 45 p m" src="https://github.com/jaromerog12/manual_automated_testing_kraken/assets/123956457/19d6e41c-4773-4902-aac1-86464e1b9f41">

