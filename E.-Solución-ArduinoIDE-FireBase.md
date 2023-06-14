Explicación paso a paso del código en el que a través del ESP32 y 4 sensores que leen variables físicas, escriben en la base de datos de Firebase los valores.
Las librerías a utilizar se declaran en el header del documento .ino de la siguiente manera:

````
#include <esp_wpa2.h>
#include <WiFi.h>
#include <Firebase_ESP_Client.h>  
#include <addons/TokenHelper.h>
#include "Arduino.h"
#include "addons/RTDBHelper.h"
#include "DHT.h"
````
El ESP-32 necesita conectarse a una red WiFi para actualizar las variables físicas en la base de datos estaremos empleando la librería WiFi.h y Firebase_ESP_Client.h . Así mismo, los addons TokenHelper.h y RTDBHelper.h se incluyen para facilitar el proceso de establecer conexión con la base de datos. Para hacer uso del sensor DHT11 debemos incluir la librería DHT.h.


En las siguientes líneas se muestran las conexiones establecidas entre los sensores y la placa de desarrollo junto con un identificador:







