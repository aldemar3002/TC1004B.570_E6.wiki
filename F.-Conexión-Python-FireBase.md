Este programa tiene la capacidad de acceder a una base de datos y mostrar toda la información contenida en la consola. Además, puede detectar si el valor del campo "numero" es inválido, es decir, si es mayor a nueve. En caso de detectar esto, se realiza una señalización en el campo de usuario, reemplazando su valor por "elemento mayor a 9".

El código desarrollado en Python utiliza la biblioteca Pyrebase, que proporciona una interfaz sencilla para integrar las características de nuestro proyecto. Utilizamos el método "database()" para obtener la base de datos en tiempo real. Una vez que tenemos un objeto nativo de Python, iteramos a través de los elementos utilizando los métodos "key()" y "val()" para obtener las etiquetas y los valores almacenados en la base de datos.

Se han incorporado validaciones adicionales para imprimir unidades y aplicar un formato adecuado a los datos representados. El código fuente está disponible en los archivos del repositorio. Este programa no solicita ninguna entrada por parte del usuario. Sus salidas se presentan directamente en la pantalla y se espera que muestre un total de ocho líneas de información, junto con una línea opcional que informa al usuario cuando se realizó una modificación en la base de datos debido a la detección de un número mayor a nueve.






[codigo](https://github.com/aldemar3002/TC1004B.570_E6/blob/main/read.py)