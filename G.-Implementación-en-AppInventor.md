Este apartado está dedicado a la explicación del desarrollo de una aplicación móvil que nos servirá como medio para comunicarnos con nuestra base de datos, visualizar los contenidos actualizados recibidos de nuestros sensores y publicar datos desde la misma app por medio de 2 campos de texto.

### Interfaz

Para el diseño de nuestra solución, nos hemos ido por algo bastante sencillo pero funcional

![image](https://github.com/aldemar3002/TC1004B.570_E6/assets/77545156/7412f357-e163-4a5c-b708-f26f20e2a854)

En los campos donde tenemos los "0" es en donde se actualizarán nuestros datos recibidos de los sensores. Podemos identificar también unos rectángulos que nos piden que ingresemos texto, aquí es donde el usuario puede ingresar el valor que desea escribir en la base de datos.

### Definición de la conexión con FireBase

Nos encontramos con un botón en la parte inferior de donde diseñamos, este botón no interactúa con la interfaz del usuario, pero es útil para nosotros ya que nos despliega las propiedades necesarias para el enlace con FireBase 

![image](https://github.com/aldemar3002/TC1004B.570_E6/assets/77545156/097f4111-8014-4fc8-9083-65a0799ff13a)

Una vez que estamos dentro, vemos que nos son requeridas la API-KEY (FireBase Token)y la URL de la base de datos, además de que hay un campo llamado "Project Bucket", Para acceder a la información de la base de datos es necesario colocar el tópico donde se ubican los datos. En esta demostración el tópico se llama "App_Inventor", el recuadro a rellenar es el de "ProjectBucket" en dado caso que no se tenga este valor, el recuadro se deja vacío.

![image](https://github.com/aldemar3002/TC1004B.570_E6/assets/77545156/bba4e2b9-7a09-4b66-bc13-893b4310966f)

![image](https://github.com/aldemar3002/TC1004B.570_E6/assets/77545156/90b22890-f6bf-4a46-8c08-07f3148752a0)

### Programación por bloques