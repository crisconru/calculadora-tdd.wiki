# Estructura
Vamos a empezar por crear dos carpetas:  

* **src** - viene de "source", que en inglés significa fuente. Es decir ahí estará el [código fuente](https://es.wikipedia.org/wiki/C%C3%B3digo_fuente) de nuestro programa.
* **test** - Aquí vamos a poner las pruebas sobre nuestro código, y van a guiar el desarrollo del programa.  

# Forma de desarrollar
La forma que vamos a usar para desarrollar algo es la siguiente:

1. Creamos un test de la funcionalidad que queremos.
2. Ejecutamos el test y comprobamos que da error.
3. Creamos el código necesario para esa funcionalidad.
4. Volvemos a ejecutar y vemos que lo pasa. Si falla el test, volvemos a ejecutar los puntos 3 y 4 hasta que todo está correcto.

# Primera funcionalidad
Vamos a empezar por hacer que nuestra calculadora sume. Dentro de **test**, creamos el fichero **suma.py**. Vale, ya estamos para ejecutar nuestro primer test ¿como lo hacemos? Desde nuestra carpeta de proyecto (calculadora-tdd), introducimos el siguiente comando por la terminal  
`pytest`

Empezamos por cambiar a la rama **01-hola-mundo**.  
`git checkout 01-hola-mundo`
