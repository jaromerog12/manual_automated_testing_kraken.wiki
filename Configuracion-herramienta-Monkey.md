# Configuración herramienta monkey

* Para configurar nuestra herramienta Monkey, debemos primero clonar le repositorio otorgado por la universidad usando el comando git clone https://github.com/TheSoftwareDesignLab/RIPuppetCoursera.

* Analizar estructura del proyecto
![image](https://user-images.githubusercontent.com/123959005/235310121-7d06b0bd-8229-4d2b-8cd3-05e4b980f8fa.png)

* Identificar los archivos de configuración de los monkey otorgados "monkey-config.json" y "smart-monkey-config.json"

smart-monkey-config.json
![image](https://user-images.githubusercontent.com/123959005/235310221-6239cdf7-c66f-4a09-b20b-32baaf6ba1f2.png)

monkey-config.json
![image](https://user-images.githubusercontent.com/123959005/235310246-d1fe4d32-3203-456a-baed-1fb65ea5709e.png)

* Reemplazar las urls de prueba por la de nuestro aplicativo http://localhost:2368/ghost/#/signin y reemplazar la semilla indicada por una que pemrita hacer las pruebas de la manera indicada

* Ejecutar la prueba usando el comando cypress run -C (monkey-config.json o smart-monkey-config.json)

* Ver resultados 