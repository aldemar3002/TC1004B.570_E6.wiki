El ESP32 es modulo equipado para emitir y recibir transmisiones de información vía Bluetooth y Wi-Fi. Esta placa puede ser enlazada con otros sensores con ayuda de conexiones por pines o una protoboard, y con ayuda del puerto USB-C programada con el IDE Arduino, pero para ello primero hay que realizar algunas configuraciones que nos permitan interactuar con nuestro dispositivo.

Después de descargar la versión correspondiente al SO de nuestro ordenador, es necesario navegar a Archivo>Preferencias y agregar las URLs para la administración del ESP32, en la sección de "Administrador de dispositivos adicionales", separadas por comas. Las URLs para configurar un ESP32 son: https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json y/o https://dl.espressif.com/dl/package_esp32_index.json.

![image](https://github.com/aldemar3002/TC1004B.570_E6/assets/77545156/ff11c7e1-937e-4d55-abb1-55670f8163cb)

Estas URLs posibilitan la descarga de la paquetería para el manejo de la placa, para lo que iremos a Herramientas>Dispositivo>Administrador de dispositivos y buscaremos por el código esp32 para encontrar la opción que necesitamos descargar.

![image](https://github.com/aldemar3002/TC1004B.570_E6/assets/77545156/c480ea9b-e624-42ed-ad77-583096cb175a)

Una vez descargadas las paqueterías y addons correspondientes se deberá elegir la placa de desarrollo a utilizar desde la pestaña Herramientas>Placa>ESP32 Arduino. Para nuestro caso, la placa que estaremos utilizando será aquella etiquetada como "ESP32 Dev module".

![image](https://github.com/aldemar3002/TC1004B.570_E6/assets/77545156/40319232-c439-4c2c-bbd1-20de616650b3)

Para empezar a desarrollar proyectos implementando los sensores habrá que incluir las librerías necesarias (Programa>Incluir Librería), en caso de requerirlo, y definir la modalidad de los pines utilizados, en este caso después de seleccionar nuestra placa de desarrollo a usar, también definimos el puerto por el que se comunicará la computadora con nuestra placa de desarrollo.

![image](https://github.com/aldemar3002/TC1004B.570_E6/assets/77545156/a030fada-781c-40e6-a342-60fe050d14ad)
