# Pros vs Contras Ripper y Monkey

De acuerdo a nuestra experiencia implementando estas dos herramientas, hemos identificado los siguientes PROS y CONTRAS de las dos herramientas en mención

| Herramientas | Pros | Contras|
| --- | --- | --- |
| Monkey | * Util para detectar casos raros | * Se queda atascado en algunas funcionalidades a la hora de probarlas | 
| | * Posibilidad de validar la aplicación en diferentes tamaños de pantalla | * Para el desarrollador es muy dificil interpretar el resultado de el caso de prueba para darle solución |
| | * Genera una tasa alta de eventos sobre la interfaz de usuario | * El reporte generado no es muy amigable con el usuario final |
| | * Ejecución rapida | * Puede ser difícil asegurar que se están probando todos los aspectos importantes del software y que se están detectando todos los errores. |
| Ripper | * Esfuerzo humano mínimo requerido | * complejidad a la hora de simular la autenticación de la aplicación |
| | * Posibilidad de probar Headless y No Headless| * aumenta el tiempo de ejecución cuando la profundidad incrementa |
| | * Genera documentación efectiva como nodos de ejecución y mapa GUI de navegación| * Sin el ajuste adecuado de los parámetros, podría verse afectado el reporte final de la prueba. |
| | * Permite generar "Record and Replay" | * La curva de aprendizaje puede ser pronunciada por el uso de playwright |
| | * Crea una heurística del sistema, lo que le permite ser mas preciso | * Con el uso de playwright algunas funciones pueden ser más lentas que otras herramientas de automatización de pruebas. |