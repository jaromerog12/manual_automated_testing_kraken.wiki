### Metodologias

La practica de realizar pruebas de generación de datos de manera aleatoria, es una practica muy importante ya que este tipo de pruebas de manera automatizada, me permite identificar de manera rápida y precisa el comportamiento de mi aplicación frente a posibles datos ingresados por el usuario final, para realizar este tipo de pruebas de una manera eficiente , existen un serie de metodologias, las cuales son:

* **Generación de pool de datos apriori:** La generación de data pools apriori se refiere a la creación de conjuntos de datos predefinidos que representan diferentes escenarios y situaciones que pueden ocurrir en el uso real de la aplicación. Estos conjuntos de datos se crean antes de realizar las pruebas y se seleccionan cuidadosamente para cubrir una amplia gama de casos de uso y condiciones.

* **Generación de pool de datos pseudoaleatorios:** la generación pseudoaleatoria de data pools implica utilizar técnicas para crear conjuntos de datos de forma automática y aleatoria, siguiendo ciertas reglas o patrones predefinidos, estos datos no son generados por cada test, a pesar de que tampoco se generan antes de realizar las pruebas, tampoco se generan por cada test, se generan en una fase intermedia. 

* **Generación de pool de datos pseudoaleatorios:** la generacion de datos aleatoria consiste en generar datos aleatorios por cada prueba ejecutada, estos datos deben ser creados de manera que cumplan con posibles escenarios reales

Para realizar nuestras primeras pruebas de generación de datos hemos usado la siguiente herramienta

### Cypress

**Cypress** es una aplicación desarrollada en javascript con la cual podemos implementar las técnicas de pruebas **“Monkey test”** y **“Record and Replay”**, esta aplicación se encarga de simular la interacción aleatoria de un usuario con la aplicación, haciendo clics en botones, ingresando datos aleatorios y realizando acciones impredecibles, el objetivo de esta herramienta es descubrir problemas en la aplicación que puedan no haber sido detectadas en las pruebas manuales.

Esta herramienta funciona con una librería muy popular en el mercado llamada **Cypress**, la cual es una librería de pruebas automatizadas para aplicaciones web modernas, permite crear pruebas de extremo a extremo de manera rápida y sencilla, además viene con una herramienta de grabación de pruebas (Test Runner) que muestra las pruebas en tiempo real a medida que se ejecutan.

### Caracteristicas

| Caracteristica| Nombre | Version |
| --- | --- | --- |
| Libreria | Cypress | 12.12.0 |
| Libreria | Faker | 7.6.0 |
| Libreria | Axios | 1.4.0 |
| Lenguaje | Javascript | - |

 