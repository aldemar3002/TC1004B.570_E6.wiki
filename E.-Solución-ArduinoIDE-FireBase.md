Explicación paso a paso del código en el que a través del ESP32 y 4 sensores que leen variables físicas, escriben en la base de datos de Firebase los valores.
Las librerías a utilizar se declaran en el header del documento .ino de la siguiente manera:
El ESP-32 necesita conectarse a una red WiFi para actualizar las variables físicas en la base de datos estaremos empleando la librería WiFi.h y Firebase_ESP_Client.h . Así mismo, los addons TokenHelper.h y RTDBHelper.h se incluyen para facilitar el proceso de establecer conexión con la base de datos. Para hacer uso del sensor DHT11 debemos incluir la librería DHT.h y para uso del MPU6050 la lubrería Wire.h y MPU6050.h.
````
#include <esp_wpa2.h>
#include <WiFi.h>
#include <Firebase_ESP_Client.h>  
#include <addons/TokenHelper.h>
#include "Arduino.h"
#include "addons/RTDBHelper.h"
#include "DHT.h"
#include <Wire.h>
#include <MPU6050.h>
````

Conexiones establecidas entre los sensores y la placa de desarrollo:

````
#define FLAMA_PIN 17   // Pin input para el puerto DO . Sensor flama
#define KY-038_PIN 34  // Pin input sensor sonido 
#define DHT_PIN 15     // Pin input para dht11
// Pin input para el acelerometro
Wire.begin(21, 22); // Inicializar la comunicación I2C en los pines 21 (SDA) y 22 (SCL) del ESP32
mpu.initialize();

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
MPU6050 mpu;
int16_t accX, accY, accZ;
  
  // Configurar el acelerómetro con los parámetros deseados
mpu.setAccelerometerRange(MPU6050_ACCEL_FS_2);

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
Previo a la ejecución de la función loop(), la función setup() se encarga de inicializar las variables, establecer las modalidades de los pines y empezar a utilizar las librerías declaradas.

````
void setup() {
  Serial.begin(115200);       // Se incializa el puerto serial con tasa de informacion en 115200 bits/segundos
  dht.begin();                // Se inicializa la lectura del sensor DHT11
  delay(10);                  // Delay
````
Se desplegará información sobre la red WiFi a la que se conectará:

````
 Serial.println();
  Serial.print("Connecting to ");
  // Se imprime el ssid de la red declarada
  Serial.println(ssid);
  // Se inicializa la conexion a Internet con las credenciales declaradas
  WiFi.begin(ssid, password);
  
  while (WiFi.status() != WL_CONNECTED) {
      delay(500);
      Serial.print(".");
  }
````
Una vez se haya establecido conexión con la red se configura la conexión con la base de datos a partir de las credenciales declaradas en el código:
````
  Serial.println("");
  Serial.println("WiFi connected");
  Serial.println("IP address: ");
  Serial.println(WiFi.localIP());
  // Se asigna la variable API_KEY a config.api_key
  config.api_key = API_KEY;
  // Se asigna la variable DATABASE_URL a config.database_url
  config.database_url = DATABASE_URL;
  // Se verifica que el loggeo con la DB haya sido exitoso
  if (Firebase.signUp(&config, &auth, "", "")){
    Serial.println("ok");
    signupOK = true;
  }
  else{
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }
  /* Assign the callback function for the long running token generation task */
  config.token_status_callback = tokenStatusCallback; //see addons/TokenHelper.h
  // Se inicializa Firebase con las credenciales declaradas anteriormente
  Firebase.begin(&config, &auth);
  Firebase.reconnectWiFi(true);
}
int value = 0;
````

Para la obtención de mediciones definimos varias funciones a ser llamadas en la función loop() del archivo .ino . Primeramente, las mediciones referentes a la temperatura y humedad se llevan a cabo en la función sensorTempHum().
````
void sensorTempHum(){
  // Se lee humedad
  h = dht.readHumidity();
  // Se lee temperatura en grados Celsius, magnitud predeterminada
  t = dht.readTemperature();
  // Se lee temperatura en grados Fahrenheit, parametro true
  f = dht.readTemperature(true);
}
````

Función para validar la presencia de llama en cercanía del sensor dedicado:
````
void sensorFlama(){
  isFlame = digitalRead(FLAMA_PIN);   // Se le asigna a isFlame el valor recibido por el sensor de flama
  if(isFlame==HIGH){
    flama=false;
  }
  else{
    flama=true;
  }
}
````

````
void sensorSonido(){
    //Detecta el sonido más alto (nunca se usa delay)  KY-038
  if (sonido < analogRead(MIC)){
    sonido = analogRead(MIC);
  }
}

void sensorMovimiento(){
    // Leer los valores de aceleración en los ejes X, Y y Z
  mpu.getAcceleration(&accX, &accY, &accZ);
  
  // Calcular la magnitud de la aceleración
  float magnitud = sqrt(pow(accX, 2) + pow(accY, 2) + pow(accZ, 2));
  
  // Definir un umbral de movimiento para detectar el movimiento
  float umbralMovimiento = 1000.0; // Ajusta este valor según tus necesidades
  
    // Verificar si se ha superado el umbral de movimiento
  if (magnitud > umbralMovimiento) {
    // Se ha detectado movimiento
    movimiento=true;
  }
  else{
    movimiento=false;
  }
}
``````

Por último, se presenta la funcion loop(). En esta función las primeras instrucciones son tomar las mediciones correspondientes y posterior a ello empieza a actualizarlas en la base de datos: Todo lo descrito a continuación pertenece a la función loop().

Se llaman a la funciones dedicadas a las mediciones.

````
void loop() {
  delay(2000);
  // Se llaman a la funciones dedicadas a las mediciones
  sensorTempHum();
  sensorFlama();
  sensorSonido();
  sensorMovimiento();
````

  // Se validan diversas cuestiones para determinar que la conexion wifi y el logging in a la base de datos haya sido exitoso

````
  if (Firebase.ready() && signupOK && (millis() - sendDataPrevMillis > 15000 || sendDataPrevMillis == 0)) {
    sendDataPrevMillis = millis();
    // Para todas las escrituras de variables, se valida que la escritura haya sido exitosa
    // En caso de que no se pueda escribir la lectura, se imprime la razon del error
    // Se manda la variable t a la database en path App_Inventor/temperaturaC
````


Se validan la escritura de las mediciones en la base de datos. Para capturar la temperatura en grados Celsius:


````
    if (Firebase.RTDB.setFloat(&fbdo, "App_Inventor/temperaturaC", t)){
      Serial.println("PASSED");
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + fbdo.errorReason());
    }
  ````
Se valida la captura de la variable flama a la database en path App_Inventor/flama:


````
 // Se manda la variable f a la database en path App_Inventor/temperaturaF
    if (Firebase.RTDB.setFloat(&fbdo, "App_Inventor/temperaturaF", f)){
      Serial.println("PASSED");
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + fbdo.errorReason());
    }
````

Se valida la captura de la variable h a la database en path App_Inventor/humedad:

````
    
    // Se manda la variable f a la database en path App_Inventor/humedad
    if (Firebase.RTDB.setFloat(&fbdo, "App_Inventor/humedad", h)){
      Serial.println("PASSED");
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + fbdo.errorReason());
    }

    //Se manda la variable flama a la database en path App_Inventor/flama
    if (Firebase.RTDB.setBool(&fbdo, "App_Inventor/flama", flama)){
      Serial.println("PASSED");
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + fbdo.errorReason());
    }
````

    //Se manda la variable movimiento a la database en path App_Inventor/movement
    if (Firebase.RTDB.setBool(&fbdo, "App_Inventor/movimiento", movimiento)){
      Serial.println("PASSED");
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + fbdo.errorReason());
    }

    // Se manda la variable sonido a la database en App_Inventor/distance
    if (Firebase.RTDB.setFloat(&fbdo, "App_Inventor/sonido", sonido)){
      Serial.println("PASSED");
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + fbdo.errorReason());
    }
    
      }
    }

Si desea revisar a detalle el código haga click [aquí](https://github.com/aldemar3002/TC1004B.570_E6/blob/main/WPA2Personal_WiFi_upload1.ino)