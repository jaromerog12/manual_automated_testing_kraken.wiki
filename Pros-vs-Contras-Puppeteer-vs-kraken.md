
De acuerdo a nuestra experiencia implementando estas dos herramientas, hemos identificado los siguientes PROS y CONTRAS de las dos herramientas en mención

| Herramientas | Pros | Contras|
| --- | --- | --- |
| Puppeteer | Puppeteer proporciona es sencillo de implementar, lo que facilita la escritura y el mantenimiento de scripts de pruebas | Puppeteer es una Liberia de Node, lo que significa que los desarrolladores deben conocer node para usarlo.|
||Puppeteer puede ejecutarse en modo sin cabeza, lo que significa que puede ejecutar pruebas sin necesidad de una interfaz gráfica, lo cual ayuda al rendimiento de la prueba. | La gran mayoría de su funcionalidades esta orientado al desarrollo en navegadores, aunque tiene soporte a modos responsive. No cuenta con herramientas para probar aplicaciones en dispositivos. |
||Permite capturas de pantalla y creación de PDF, para exportar el resultado de las pruebas |  El rendimiento de Puppeteer puede verse afectado cuando se trabaja con páginas web complejas, especialmente si la página contiene mucho contenido dinámico|
| kraken | La escritura de escenarios en lenguaje natural facilitan la construcción del test.| Es obligatorio saber ruby para poder entender bien la herramienta|
|| Facilita la implementación de GivenWhenThen | La instalación de la herramienta es complicada y no cuenta con buena documentación| 
|| Gracias a su lenguaje natural es fácil de aprender, ademas tiene soporte para dispositivos móviles | Al ser un lenguaje tan sencillo y usar lenguaje natural alguien tiene que traducirlo a lenguaje maquina lo cual lo hace tener alto consumo de memoria|
