# Estructura
Vamos a empezar por crear dos carpetas:  

* **src** - viene de "source", que en inglés significa fuente. Es decir ahí estará el [código fuente](https://es.wikipedia.org/wiki/C%C3%B3digo_fuente) de nuestro programa. Se puede llamar como queráis, simplemente hay que tener en cuenta que ahí dentro irá el código que hace nuestro programa. Es típico llamarlo src o como llaméis al programa, por ejemplo **calculadora** sería un buen candidato.
* **tests** - Aquí vamos a poner las pruebas sobre nuestro código, y van a guiar el desarrollo del programa.  

# Forma de desarrollar
La forma que vamos a usar para desarrollar algo es la siguiente:

1. Creamos un test de la funcionalidad que queremos.
2. Ejecutamos el test y comprobamos que da error.
3. Creamos el código necesario para esa funcionalidad.
4. Volvemos a ejecutar y comprobamos que lo pasa.
5. Si falla el test, modificamos el código hasta que pase el test (a esto se le llama [refactorizar](https://es.wikipedia.org/wiki/Refactorizaci%C3%B3n)).

Este bucle se tiene que ir repitiendo hasta que consigamos acabar nuestro programa. Simplemente tenemos que tener en cuenta que para cada cosa que vayamos a desarrollar, primero va el test y luego el código. Hasta que no se pasen los tests, no se sigue. Como la mejor manera de aprender es hacer, empezamos ya directamente a trastear ;-)

# Primera iteración
## Paso 1 - Crear test
Vamos a empezar por hacer que nuestra calculadora sume. Dentro de **tests**, creamos el fichero **test_suma.py** (así es como pytest va a saber que es un fichero de test, si se llama **test_*.py**).  

<center><img alt="Estructura" src="img/01-estructura.png"></center>  

Si ejecutaramos ahora el test, no daría ningún error ¡¡¡LÓGICO!!! (nuestro fichero de test está vacío). Empezamos por importar el fichero de nuestro código fuente, **calculadora.py** (más adelante explicaremos bien como se importan ficheros/paquetes/etc). **Importar** es básicamente decirle a un fichero que quieres usar otro. Ahora mismo simplemente escribimos la siguiente línea de código en **test_suma.py** (que tiene bastante lógica, **de src importa calculadora**).  
`from src import calculadora`

## Paso 2 - Ejecutar test (que dará error)
Vale, ya estamos listos para ejecutar nuestro primer test ¿como lo hacemos? Desde nuestra carpeta de proyecto (calculadora-tdd), podemos introducir dos comandos en la terminal  
`pytest`  
o  
`python -m pytest`  
El primer comando es más cómodo, pero hay un [bug detectado que afecta desde Python 3.6 en adelante](https://github.com/pytest-dev/pytest/issues/2287). En mi caso estoy usando Python 3.7, así que usaré el segundo comando.  
**NOTA: Si quieres saber que versión de Python estas usando, pon en tu terminal `python --version`**  
Estos comandos ejecutarán todos los tests que hayas creado secuencialmente, dando una salida parecida a esto  
```bash
python -m pytest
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
    from src import calculadora
E   ImportError: cannot import name 'calculadora' from 'src' (unknown location)
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!! Interrupted: 1 errors during collection !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
======================================================================= 1 error in 0.17 seconds ========================================================================
```  
¡¡¡Ya tenemos el primer error!!!  
## Paso 3 - Desarrollar funcionalidad
Vamos a empezar a escribir código. Si nos fijamos en lal últimas líneas, Python nos dice cual es el problema que él ha detectado  
`ImportError: cannot import name 'calculadora' from 'src' (unknown location)`  
Error importando, no puede importar calculadora desde src porque no conoce su localización. Bien, lo primero es crear dentro de la carpeta **src** un fichero llamado **__init__.py**. Este fichero hay que dejarlo vacío, y es solo para que Python sepa que esta es una carpetica con ficheros de Python (los que acaban con **.py**). Luego creamos el fichero **calculadora.py**, quedando nuestro programa de la siguiente manera:  

<center><img alt="Estructura completa del programa" src="img/02-estructura.png"></center>  

No te preocupes si ves más archivos por el escritorio, como las carpetas que se llama __pycache__, .pytest_cache, etc. Eso son carpetas internas que crea Python para que todo vaya más rápido.  
## Paso 4 - Ejecutar test sobre funcionalidad desarrollada
Procedemos ahora a ejecutar el test
```bash
python -m pytest
========================================================================= test session starts ==========================================================================
platform darwin -- Python 3.7.0, pytest-3.6.2, py-1.5.4, pluggy-0.6.0
rootdir: /Users/crisconru/Programas/calculadora-tdd, inifile:
collected 0 items

===================================================================== no tests ran in 0.01 seconds =====================================================================
```
*Et voilà!*, ya hemos hecho la primera iteración. Como no hemos hecho gran cosa, no hemos necesitado ni llegar al **Paso 5 - Refactorizar**, pero nos vamos a hartar, en eso consiste TDD  
¿Seguimos no?  

# NOTA - Resultado final
Si habéis tenido algún problema y queréis ver como tiene que quedar todo, desde la carpeta del repositorio mío abríd la rama git **01-empezamos**. Esto se hace ejecutando en la terminal  
`git checkout 01-empezamos`  
