El código desarrollado en Python utiliza la biblioteca Pyrebase, que proporciona una interfaz sencilla para integrar las características de nuestro proyecto. Utilizamos el método "database()" para obtener la base de datos en tiempo real. Iteramos a través de los elementos utilizando los métodos "key()" y "val()" para obtener las etiquetas y los valores almacenados en la base de datos.

     import pyrebase #librería para manejar Firebase con python


Este programa no solicita ninguna entrada por parte del usuario. Sus salidas se presentan directamente en la pantalla junto con una línea opcional que informa al usuario cuando se realizó una modificación en la base de datos debido a la detección de un número mayor a nueve.

Este programa tiene la capacidad de acceder a una base de datos y mostrar toda la información contenida en la consola. Además, puede detectar si el valor del campo "numero" es inválido, es decir, si es mayor a nueve. En caso de detectar esto, se realiza una señalización en el campo de usuario, reemplazando su valor por "elemento mayor a 9".

Las líneas siguientes utilizan la API de Firebase para crear una copia local de la información almacenada en la base de datos. Es crucial tener en cuenta que cualquier modificación realizada tanto interna como externamente en los datos de la base no se reflejará de inmediato en la copia local. Solo cuando se actualice la copia local con los datos disponibles en el servidor se reflejarán los cambios.


    #identificadores de nuestra base de datos
    config = { 
      "apiKey": "AIzaSyBs8i0oqsu-hM0ffjXYoAdmdu7zj3PxtIo",
      "authDomain": "prueba1-e14aa.firebaseapp.com",
      "databaseURL": "https://prueba1-e14aa-default-rtdb.firebaseio.com",
      "projectId": "prueba1-e14aa",
      "storageBucket": "prueba1-e14aa.appspot.com",
      "messagingSenderId": "576547641472",
      "appId": "1:576547641472:web:fd7ac07a0602164523ae65",
      "measurementId": "G-SLF7S2MT26"
    }

    #crea la autenticacioon
    firebase = pyrebase.initialize_app(config)
    #se accesa a la base de datos en Firebase
    db = firebase.database()

Utilizando un estatuto de repetición podemos iterar a través de todos los elementos guardados en la base de datos:

    for item in info.each():
donde item cambiará en cada iteración, representando cada uno de los elementos disponibles, de ahí el método each(), que los enlista todos.

En el código se incluyen varios estatutos de decisión if para determinar qué variable física se está accesando e imprimir las unidades adecuadas para la misma; todas siguen el mismo algoritmo general:

Detectar magnitud física
Imprimir plantilla: "Elemento nombre = valor unidad
Para esto se utilizan los métodos ´key()´, que devuelve el nombre de la etiqueta del elemento actual en la iteración, y ´val()´, que da su valor.

Las únicas excepciones a este algoritmo suceden cuando:

Se detecta un acceso al campo usuario, en cuyo caso la impresión varía ligeramente en el sentido de que no necesita unidades:

        if(item.key()=="usuario"):
                print(f' Elemento {item.key()} = {item.val()}')

El campo numero, que debe de validar que el campo no contenga un valor mayor a 9, si esto sucede, entonces reemplaza el valor del campo usuario por la cadena "elemento mayor a 9". Esto se hace mediante el método update() como sigue:

       elif(item.key()=="numero"): #caso especifico para el dato _numero_
            if(int(item.val())>9):
                db.child("readings").update({"usuario":"elemento mayor a 9"}) #hace el cambio en campo usuario
                flag=True;
                print(" Numero mayor que 9... ")
            else:
                print(f' Numero = {item.val()}')   

Los campos isFlame y movement que no tienen un valor análogo y cuyo estado booleano es interpretado por el programa para desplegar una impresión más amigable;

         elif("isFlame" == item.key()): #caso para el booleano que indica si hay flama
            if(item.val()==False):
                print(" No hay presencia de flama")
            else:
                print(" Hay presencia de flama")
        elif("movement"==item.key()): #caso para booleano de movimiento
            if(item.val()==False):
                print(" No hay presencia de movimiento")
            else:
                print(" Hay presencia de movimiento")

Dentro del programa se maneja una flag de valor binario que sólo se activa si se entra al if que monitorea el valor del campo numero, lo cual quiere decir que se actualizará el valor del campo usuario. El valor de la flag, si está se levantó, se revisa al final del programa para advertir que habrá un cambio sobre el valor del campo mencionado:

        if(flag==True):
            print("Campo de usuario se actualizará a 'elemento mayor a 9'") #en proxima impresión el cambio se reflejará, en esta no porque toda la 
    información se descargó antes de la modificación


[codigo](https://github.com/aldemar3002/TC1004B.570_E6/blob/main/read.py)