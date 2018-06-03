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
Vamos a empezar por hacer que nuestra calculadora sume. Dentro de **test**, creamos el fichero **suma.py**.  

<center><img alt="Estructura" src="img/01-estructura.png"></center>  

Vale, ya estamos listos para ejecutar nuestro primer test ¿como lo hacemos? Desde nuestra carpeta de proyecto (calculadora-tdd),  podemos introducir introducimos el siguiente comando por la terminal  
`pytest`  
Esto ejecutará todos los tests que hayas creado secuencialmente. Si solo queremos ejecutar los test dedicados a la suma, ejecutaremos el comando  
`pytest test/suma.py`  
Y nos dará una salida parecida a esto  
```bash
========================================================================= test session starts ==========================================================================
platform darwin -- Python 3.6.2, pytest-3.6.0, py-1.5.3, pluggy-0.6.0
rootdir: /Users/crisconru/Programas/calculadora-tdd, inifile:
collected 0 items
```  
No tenemos ningún error, lógico, porque nuestro fichero de test está vacía, vamos a empezar por importar el fichero de nuestro código fuente, **calculadora.py**.  
`from src import calculadora`  
Y ejecutamos el test.
```bash
========================================================================= test session starts ==========================================================================
platform darwin -- Python 3.6.2, pytest-3.6.0, py-1.5.3, pluggy-0.6.0
rootdir: /Users/crisconru/Programas/calculadora-tdd, inifile:
collected 0 items / 1 errors

================================================================================ ERRORS ================================================================================
____________________________________________________________________ ERROR collecting test/suma.py _____________________________________________________________________
ImportError while importing test module '/Users/crisconru/Programas/calculadora-tdd/test/suma.py'.
Hint: make sure your test modules/packages have valid Python names.
Traceback:
test/suma.py:1: in <module>
    from src import calculadora
E   ModuleNotFoundError: No module named 'src'
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!! Interrupted: 1 errors during collection !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
======================================================================= 1 error in 0.19 seconds ========================================================================
```  
Ya tenemos el primer error. 
Empezamos por cambiar a la rama **01-hola-mundo**.  
`git checkout 01-hola-mundo`
