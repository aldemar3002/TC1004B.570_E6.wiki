Podemos comenzar por ingresar al siguiente https://firebase.google.com/

![image](https://github.com/aldemar3002/TC1004B.570_E6/assets/77545156/35182ffa-9101-4dbd-809a-fd3250011c19)

Damos click en "Comenzar" e Iniciamos sesión con algún correo electrónico, es totalmente gratis.

![image](https://github.com/aldemar3002/TC1004B.570_E6/assets/77545156/9b107ad5-6374-41bb-8458-3b40c429dfa8)

Damos click en "Crear proyecto"

![image](https://github.com/aldemar3002/TC1004B.570_E6/assets/77545156/d1596fcc-32d8-4fd1-8c95-c04d17e2e5bd)

Agregamos un nombre al proyecto y aceptamos los términos

![image](https://github.com/aldemar3002/TC1004B.570_E6/assets/77545156/0f6d81cc-25f2-4065-bb59-9b6e2ce08c48)

Habilitas Google Analytics.

![image](https://github.com/aldemar3002/TC1004B.570_E6/assets/77545156/3550a2ce-b202-4435-b857-df0746883137)

Aceptas los términos y condiciones de google analytics y le das "crear proyecto".

![image](https://github.com/aldemar3002/TC1004B.570_E6/assets/77545156/a6192219-9588-4be9-9321-288a656269a4)

Seleccionar Compilación, después dar click en "Realtime Database" y por último click en "Crear una base de datos".

![image](https://github.com/aldemar3002/TC1004B.570_E6/assets/77545156/934c773f-14e0-49ff-b3e1-e158992505cc)

Inauguramos la base de datos con el botón indicado, aceptando la ubicación en Estados Unidos y comenzando en modo de prueba. Una vez se ha dado de alta, necesitamos modificar las reglas para habilitar la lectura y escritura de la base de datos, cabe recalcar que hay que publicar los cambios.

![image](https://github.com/aldemar3002/TC1004B.570_E6/assets/77545156/9871dba0-9efe-478d-a10d-fcda1e61dd13)

![image](https://github.com/aldemar3002/TC1004B.570_E6/assets/77545156/676c40a6-e3b1-49fe-b1da-0c887145d517)

Elegir "Modo de Prueba" y dar click en "Habilitar".

![image](https://github.com/aldemar3002/TC1004B.570_E6/assets/77545156/6039206f-1cdc-46f3-b060-02282005a722)

## Autenticacion
Después de comenzar la autenticación, debemos de dar de alta dos usuarios, uno identificado por correo y contraseña y otro anónimo para poder hacer cambios a la base de datos desde un script en python (véase Fyrebase) o desde la placa ESP32, que sería el caso anónimo. Estas configuraciones se encuentran en el siguiente apartado:

![image](https://github.com/aldemar3002/TC1004B.570_E6/assets/77545156/de95009f-bbc2-44c9-a886-03abf6e58db0)

Después de agregar ambos debe salirnos algo así:

![image](https://github.com/aldemar3002/TC1004B.570_E6/assets/77545156/e7d72e4a-25ed-46ff-8d6d-86ab285a5224)

## Acceso
La información sobre el acceso a la base de datos se encuentra en el apartado general de la configuración del proyecto, la de este proyecto es la siguiente:

![image](https://github.com/aldemar3002/TC1004B.570_E6/assets/77545156/e9cba154-ee01-4d8d-91cd-2cbaa2ad06b3)

## Variables de la Base de Datos

![image](https://github.com/aldemar3002/TC1004B.570_E6/assets/77545156/aecc54e2-c81b-47a5-907b-36c6d53bdbde)
