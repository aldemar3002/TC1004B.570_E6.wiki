Welcome to the TC1004B.570_E6 wiki!

La siguiente información forma parte crucial del desarrollo de la solución, por lo que es importante revisarla antes de acceder a las demás páginas. Se han implementado 4 sensores que reciben señales físicas y las interpretan de tal forma que podamos trabajar con ellas digitalmente:

DHT11: Sensor de temperatura y humedad.

MQ-2 (FC-22): Sensor de humo y gas.

HC-SR04: Sensor de Distancia Ultrasónico - lee la distancia entre el sensor y un objeto que tenga enfrente.

KY-026: Sensor de flama.

Antes de empezar a trabajar con los sensores seleccionados, es necesario configurar algunas especificaciones necesarias del hardware para que este se desempeñe de la manera esperada, vamos a comenzar por la [Configuración del SP32 en Arduino](https://github.com/aldemar3002/TC1004B.570_E6/wiki/Configuraci%C3%B3n-del-ESP32-con-el-IDE-Arduino)
Antes de acceder a las demás paginas es importante leer los contenidos de las [Configuraciones](https://github.com/EFlamenco/TC1004B_IoT_ESP32/wiki/Configuraciones), así como también crear una base de datos en Firebase, la cual puedas crear en [Crear una base de datos de FireBase](https://github.com/EFlamenco/TC1004B_IoT_ESP32/wiki/Crear-una-base-de-datos-de-FireBase), ya que sin estas la solución no esta completa.

Después de saber que sensor lee cada variable es importante acceder a la pagina [Conexiones](https://github.com/EFlamenco/TC1004B_IoT_ESP32/wiki/Conexiones) para conocer más al respecto de estos sensores.

Después de revisar la página de conexiones pasar a [Solución ArduinoIDE-FireBase](https://github.com/EFlamenco/TC1004B_IoT_ESP32/wiki/Soluci%C3%B3n-ArduinoIDE-FireBase) para conocer cómo a través del microcontrolador ESP-32 logramos leer las variables de los sensores y escribirlas en la base de datos de FireBase.

En la [Solución Python-FireBase](https://github.com/EFlamenco/TC1004B_IoT_ESP32/wiki/Soluci%C3%B3n-Python-FireBase) es el proceso que hicimos para a través de python acceder a la base de datos leer información de ella y modificar la misma, dependiendo de una condición.

Para un funcionamiento más tangible de la solución revisar [Solución AppInventor](https://github.com/EFlamenco/TC1004B_IoT_ESP32/wiki/Soluci%C3%B3n-AppInventor), en donde se explica el desarrollo de una pequeña aplicación móvil y su aplicación en la solución del reto.


Antes de acceder a las demás páginas, es crucial que leas los contenidos de las [Configuraciones](https://github.com/EFlamenco/TC1004B_IoT_ESP32/wiki/Configuraciones). Asimismo, debes crear una base de datos en Firebase, lo cual puedes hacer en [Crear una base de datos de FireBase](https://github.com/EFlamenco/TC1004B_IoT_ESP32/wiki/Crear-una-base-de-datos-de-FireBase), ya que sin estas acciones, la solución estará incompleta.

Después de conocer qué sensor lee cada variable, es importante acceder a la página [Conexiones](https://github.com/EFlamenco/TC1004B_IoT_ESP32/wiki/Conexiones) para obtener más información al respecto de estos sensores.

Una vez revisada la página de conexiones, procede a consultar [Solución ArduinoIDE-FireBase](https://github.com/EFlamenco/TC1004B_IoT_ESP32/wiki/Soluci%C3%B3n-ArduinoIDE-FireBase), donde se explica cómo, a través del microcontrolador ESP-32, logramos leer las variables de los sensores y escribirlas en la base de datos de Firebase.

En la [Solución Python-FireBase](https://github.com/EFlamenco/TC1004B_IoT_ESP32/wiki/Soluci%C3%B3n-Python-FireBase), se detalla el proceso que seguimos para acceder a la base de datos mediante Python, leer información y realizar modificaciones, dependiendo de una condición.

Para una experiencia más práctica de la solución, revisa [Solución AppInventor](https://github.com/EFlamenco/TC1004B_IoT_ESP32/wiki/Soluci%C3%B3n-AppInventor), donde se explica el desarrollo de una pequeña aplicación móvil y su aplicación en la solución del reto.