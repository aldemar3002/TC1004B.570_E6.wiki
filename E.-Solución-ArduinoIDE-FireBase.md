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
Credenciales para conectarse a la red bajo protocolo WPA2-Personal:

````
const char* ssid = "HUAWEIY5p";
const char* password = "12345678";
````

// Credenciales para el escritura de datos en Firebase

````
#define USER_EMAIL "a01733320@tec.mx"
#define USER_PASSWORD "123456"
````
// API Key de la DB en Firebase

````
#define API_KEY "AIzaSyBs8i0oqsu-hM0ffjXYoAdmdu7zj3PxtIo"//AIzaSyAjjTHMIV0y394tayvijhU-aVVcKdkIZxU
````

// Definimos el URL de la base de datos

````
#define DATABASE_URL "https://prueba1-e14aa-default-rtdb.firebaseio.com"
````

//Define Firebase Data object

````
FirebaseData fbdo;

FirebaseAuth auth;
FirebaseConfig config;

unsigned long sendDataPrevMillis = 0;
int intValue;
float floatValue;
// Valor booleano para evaluar el inicio de sesion exitoso
bool signupOK = false;
````
inician variables: 

````
void setup() {
  Serial.begin(115200);       // Se incializa el puerto serial con tasa de informacion en 115200 bits/segundos
  dht.begin();                // Se inicializa la lectura del sensor DHT11
  delay(10);                  // Delay
````
