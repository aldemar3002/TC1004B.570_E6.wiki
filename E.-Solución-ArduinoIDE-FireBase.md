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
#define KY-038_PIN 34  // Pin input sensor sonido 
#define DHT_PIN 15     // Pin input para dht11

````

Se declaran las variables designadas para almacenar la lectura de los sensores:

````
//Variables
int isFlame = HIGH;              // Sensor flama. HIGH significa NO FLAME
bool flama;                      // Variable booleana para validar la presencia de flama
bool movimiento=false;           // Variable booleana para validar la presencia de movimiento
bool sonido;                     //Sensor sonido
float duration_us, distance_cm;  // Sensor distancia
float h;                         // Sensor DHT
float t;                         // Sensor DHT
float f;                         // Sensor DHT
String numero;                   // String de Firebase /readings/numero
int num;                         // valor de numero.toInt()
````





