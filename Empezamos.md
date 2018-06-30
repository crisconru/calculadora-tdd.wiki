# Estructura
Vamos a empezar por crear dos carpetas:  

* **src** - viene de "source", que en inglés significa fuente. Es decir ahí estará el [código fuente](https://es.wikipedia.org/wiki/C%C3%B3digo_fuente) de nuestro programa. Se puede llamar como queráis, simplemente hay que tener en cuenta que ahí dentro irá el código fuente. Es típico llamarlo src o como llaméis al programa, por ejemplo **calculadora** sería un buen candidato.
* **test** - Aquí vamos a poner las pruebas sobre nuestro código, y van a guiar el desarrollo del programa.  

# Forma de desarrollar
La forma que vamos a usar para desarrollar algo es la siguiente:

1. Creamos un test de la funcionalidad que queremos.
2. Ejecutamos el test y comprobamos que da error.
3. Creamos el código necesario para esa funcionalidad.
4. Volvemos a ejecutar y comprobamos que lo pasa.
5. Si falla el test, modificamos el código hasta que pase el test (a esto se le llama [refactorizar](https://es.wikipedia.org/wiki/Refactorizaci%C3%B3n)).

Este bucle se tiene que ir repitiendo hasta que consigamos acabar nuestro programa. Simplemente tenemos que tener en cuenta es que para cada cosa que vayamos a desarrollar, primero va el test y luego el código. Hasta que no se pasen los tests, no se sigue.

# Primera funcionalidad
Vamos a empezar por hacer que nuestra calculadora sume. Dentro de **test**, creamos el fichero **test_suma.py** (así es como pytest va a saber que es un fichero de test).  

<center><img alt="Estructura" src="img/01-estructura.png"></center>  

Vale, ya estamos listos para ejecutar nuestro primer test ¿como lo hacemos? Desde nuestra carpeta de proyecto (calculadora-tdd), introducimos el siguiente comando por la terminal  
`pytest`  
Esto ejecutará todos los tests que hayas creado secuencialmente. Y nos dará una salida parecida a esto  
```bash
========================================================================= test session starts ==========================================================================
platform darwin -- Python 3.7.0, pytest-3.6.2, py-1.5.4, pluggy-0.6.0
rootdir: /Users/crisconru/Programas/calculadora-tdd, inifile:
collected 0 items

```  
No tenemos ningún error ¡¡¡LÓGICO!!! Nuestro fichero de test está vacío, vamos a empezar por importar el fichero de nuestro código fuente, **calculadora.py**.  
`from src import calculadora`  
Y ejecutamos el test.
```bash
========================================================================= test session starts ==========================================================================
platform darwin -- Python 3.7.0, pytest-3.6.2, py-1.5.4, pluggy-0.6.0
rootdir: /Users/crisconru/Programas/calculadora-tdd, inifile:
collected 0 items / 1 errors

================================================================================ ERRORS ================================================================================
_________________________________________________________________ ERROR collecting tests/test_suma.py __________________________________________________________________
ImportError while importing test module '/Users/crisconru/Programas/calculadora-tdd/tests/test_suma.py'.
Hint: make sure your test modules/packages have valid Python names.
Traceback:
tests/test_suma.py:1: in <module>
    import calculadora
E   ModuleNotFoundError: No module named 'calculadora'
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!! Interrupted: 1 errors during collection !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
======================================================================= 1 error in 0.17 seconds ========================================================================
```  
Ya tenemos el primer error. Vamos a empezar a escribir código. Lo primero es crear dentro de la carpeta **src** un fichero llamado **__init__.py**. Este fichero hay que dejarlo vacío, y es solo para que Python, internamente, sepa que esta es una carpetica con ficheros de Python. Luego creamos el fichero **calculadora.py**. Procedemos ahora a ejecutar el test.

**VICTOR, solo me rula el test si hago `pytest -pyargs src`, sino, me como un mojón**
