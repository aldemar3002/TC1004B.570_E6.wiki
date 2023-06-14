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

Conexiones establecidas entre los sensores y la placa de desarrollo:

````
#define FLAMA_PIN 17   // Pin input para el puerto DO . Sensor flama
#define S_MOV_PIN 19   // Pin input para el acelerometro
#define DHT_PIN 15     // Pin input para dht11
````







