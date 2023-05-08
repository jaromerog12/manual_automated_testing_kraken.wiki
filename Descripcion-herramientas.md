Para realizar nuestras primeras pruebas de reconocimiento hemos usado las siguientes dos herramientas

# Monkey Cypress

**Monkey cypress** es una aplicación desarrollada en javascript con la cual podemos implementar las técnicas de pruebas **“Monkey test”** y **“Record and Replay”**, esta aplicación se encarga de simular la interacción aleatoria de un usuario con la aplicación, haciendo clics en botones, ingresando datos aleatorios y realizando acciones impredecibles, el objetivo de esta herramienta es descubrir problemas en la aplicación que puedan no haber sido detectadas en las pruebas manuales.

Esta herramienta funciona con una librería muy popular en el mercado llamada **Cypress**, la cual es una librería de pruebas automatizadas para aplicaciones web modernas, permite crear pruebas de extremo a extremo de manera rápida y sencilla, además viene con una herramienta de grabación de pruebas (Test Runner) que muestra las pruebas en tiempo real a medida que se ejecutan.

### Caracteristicas

| Caracteristica| Nombre | Version |
| --- | --- | --- |
| Libreria | Cypress | 4.2.0 |
| Libreria | Faker | 4.1.0 |
| Lenguaje | Javascript | - |

# RIPuppet 

**RIPuppet** es una aplicación desarrollada en javascript con la cual podemos implementar las técnicas de pruebas **“GUI Ripping”** y **“Record and Replay”**, esta aplicación se encarga de escanear la interfaz de nuestra aplicación, navegando internamente en ella, a partir de la creación y unión de nodos, cada interfaz que escanea el ripper es un nodo que se enlaza a la vista anterior.

Esta herramienta funciona con una librería muy popular en el mercado llamada **Playwright **, la cual es una librería de pruebas automatizadas para aplicaciones web modernas, se puede utilizar en diferentes sistemas operativos como Windows, Linux, macOS y también soporta diferentes lenguajes de programación, como JavaScript, TypeScript, Python, Java y C#, algunas de las funcionalidades que provee esta libreria son.

* Puede ejecutar pruebas en modo headless (sin interfaz) o no headless (con interfaz).
* Soporte para varios navegadores web en diferentes plataformas (Chronium, Firexfox, WebKit).
* Ofrece la capacidad de grabar y reproducir pruebas interactivas.

### Caracteristicas

| Caracteristica| Nombre | Version |
| --- | --- | --- |
| Libreria | playwright | 0.11.1 |
| Libreria | node-html-parser | 1.2.12 |
| Libreria | firebase | 7.10.0 |
| Libreria | faker | 4.1.0 |
| Lenguaje | Javascript | - |