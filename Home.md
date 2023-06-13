Welcome to the TC1004B.570_E6 wiki!

La siguiente información forma parte crucial del desarrollo de la solución, por lo que es importante una previa revisión de los contenidos antes de continuar. Se han implementado 4 sensores que reciben señales físicas y las interpretan de tal forma que podamos trabajar con ellas digitalmente:

DHT11: Sensor de temperatura y humedad.

MQ-2 (FC-22): Sensor de humo y gas.

HC-SR04: Sensor de Distancia Ultrasónico - lee la distancia entre el sensor y un objeto que tenga enfrente.

KY-026: Sensor de flama.

Antes de empezar a trabajar con los sensores seleccionados, es necesario configurar algunas especificaciones necesarias del hardware para que este se desempeñe de la manera esperada, vamos a comenzar por la [Configuración del SP32 en Arduino](https://github.com/aldemar3002/TC1004B.570_E6/wiki/A.--Configuraci%C3%B3n-del-ESP32-con-el-IDE-Arduino)
Para el correcto entendimiento de lo que se está haciendo en este proyecto, es relevante que se visiten los contenidos de las [Configuraciones y Requerimientos](https://github.com/aldemar3002/TC1004B.570_E6/wiki/B.--Configuraciones-y-Requerimientos). De este modo, ocupamos crear una base de datos en Firebase, para lo cual tenemos de apoyo [Creación y configuración de una base de datos de FireBase](https://github.com/aldemar3002/TC1004B.570_E6/wiki/C.--Configuraci%C3%B3n-de-Firebase), puesto que son requisitos para que nuestra solución funcione como debe.

Con el fin de saber exactamente qué sensor recibe a nuestras distintas variables podemos checar las [Conexiones del Hardware](https://github.com/aldemar3002/TC1004B.570_E6/wiki/D.-Conexiones-del-Hardware) para ver a detalle las especificaciones de cada sensor.

A través del microcontrolador ESP-32 interconectamos nuestros sensores y recibimos las variables de estos, para posteriormente proyectarlas en la base de datos de FireBase, si quieres saber cómo revisa la [Solución ArduinoIDE-FireBase](https://github.com/aldemar3002/TC1004B.570_E6/wiki/E.-Soluci%C3%B3n-ArduinoIDE-FireBase)

También hemos accedido a la base de datos, leído información y realizado modificaciones todo esto usando Python, el detalle de este procedimiento lo encontramos en la [Conexión Python-FireBase](https://github.com/aldemar3002/TC1004B.570_E6/wiki/F.-Conexi%C3%B3n-Python-FireBase)

Por último, hemos desarrollado con la ayuda de [App Inventor](https://appinventor.mit.edu/) una aplicación móvil que nos permitirá visualizar y realizar pequeñas interacciones con la información que recibimos de nuestros sensores, el procedimiento de la construcción de esta app se encuentra a detalle en la [Implementación con AppInventor](https://github.com/aldemar3002/TC1004B.570_E6/wiki/G.-Implementaci%C3%B3n-en-AppInventor).