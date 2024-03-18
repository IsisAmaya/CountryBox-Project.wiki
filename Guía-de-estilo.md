En esta pagina se define la guía de estilo para el proyecto de CountryBox basada en la guía de estilo oficial de Python PEP8

## Contenido 

1. [Identación](#Identación)
2. [Longitud de líneas](#Longituddelíneas)
3. [Lineas en blanco](#Lineasenblanco)
4. [Importaciones de código](#Importacionesdecódigo)
5. [Convenciones de nombre](#Convencionesdenombre)
6. [Bibliografía](#Bibliografía)

### Identación

Python define la lógica de su código utilizando bloques indentados, por lo tanto usa 4 (cuatro) espacios por indentación. 

~~~
# Usando 4 espacios
def es_par(num):
    if num % 2 == 0:
        return True
    return False
~~~

La indentación también se aplica a sentencias que ocupen más de una línea como llamadas a funciones o definiciones de tipos de datos, 
los cuales deben de respetar una indentación visual apropiada que distinga la sentencia del código siguiente

~~~
# Mal - no se distingue los argumentos 
# y el codigo de la funcion
def mi_funcion_con_argumentos(argumento1,
    argumento2,
    argumento3):
    print(argumento1)

# Bien
def mi_funcion_con_argumentos(argumento1,
                              argumento2,
                              argumento3):
    print(argumento1)

# o con indentacion extra
def mi_funcion_con_argumentos(
        argumento1, argumento2,
        argumento3):
    print(argumento1)

~~~

En el uso de paréntesis / corchete / llave que cierra una asignación este debe estar
alineado con el carácter inicial de la primera línea

~~~
# Ejemplo
my_list = [
    1, 2, 3,
    4, 5, 6,
]
result = some_function_that_takes_arguments(
    'a', 'b', 'c',
    'd', 'e', 'f',
)
~~~


### Longitud de líneas 

- 79 caracteres (máximo) por línea de código
- 72 caracteres (máximo) por línea de comentario o documentación

El objetivo principal de estas limitaciones es facilitar el uso de dos ventanas de un editor, una al lado de la otra, sin necesidad de agregar saltos de línea al código. Esto mejora la legibilidad al leer el código.

No siempre es necesario agregar caracteres especiales al continuar en la siguiente línea, por ejemplo, al definir cadenas de texto, documentación o funciones.

Cuando se quiere hacer un salto de línea, se emplea el carácter "\", y se mantiene una indentación adecuada.

~~~
# Ejemplo
def mi_funcion(primer_parametro, segundo_param='opcional_realmente',
               tercer_parametro=None):
return True

if peso > 93 and dias_hasta_verano < 100 \
        and destino_vacaciones == 'Playa':
    hacer_ejercicio()
~~~

### Lineas en blanco

Cuando se define la lógica en Python, es relevante el uso de líneas en blanco.

- **2 líneas en blanco:** rodeando a funciones de nivel principal y definición de clases.
- **1 línea en blanco:** definición de métodos dentro de una clase.
- **1 línea extra:** entre bloques lógicos de código diferentes.
- **1 línea en blanco al final del fichero:** todos los módulos en Python deben de terminar con una línea en blanco al final de cada módulo si tienen contenido.

~~~
# Ejemplo
CONSTANTE = 'inicio'

def mi_funcion(a):
    return a + 4


class Perro:
    peso = 1.7

    def ladra(self):
        print('guau')

    def come(self):
        if self.peso < 1.5:
            self.peso = 1.9
        else:
            self.peso += 0.2

         print('Guau - que rico!')

~~~
 
### Importaciones de código

Varias recomendaciones respecto al uso de import:

- El uso de import debe ser en lineas separadas
- Importaciones usando * (wildcard) deben de ser evitadas.

~~~
# Mal
import json, sys

# Bien
import json
import sys

# evitar!
from pkg import * 
~~~

Sin embargo, es correcto:

~~~
# Bien
from json import dump, load
~~~

### Convenciones de nombre 

Las siguientes reglas aplican para los nombres de cada tipo de objeto.

- **Caracteres a evitar:** o, O, l y L (letra O y letra L) dado que se pueden confundir con un 0 o un 1 dependiendo del tipo de fuente usada.
- **Nombre de modules y paquetes:** se escriben en minúsculas y se desaconseja el uso de barras bajas, manteniendo los nombres lo más cortos posibles.
- **Nombrado de clases:** se usa el PascalCase, donde la primera letra de cada palabra es mayúscula.
- **Excepciones:** igual que el de clases pero con el sufijo «Error».
- **Nombres de variables y funciones:** se usan palabras en minúscula separadas por barras bajas.
- **Constantes:** en mayúsculas.

~~~
# Ejemplo
from vehiculos import Coche

MAXIMO_AVANZAR = 500

class LimiteDeKilometrosAlcanzadoError(Exception):
    pass

class Saet(Coche):
    posicion = 0

    def avanza(self, num_km):
        nueva_posicion += num_km

        if nueva_posicion > MAXIMO_AVANZAR:
            self.posicion = MAXIMO_AVANZAR
            raise LimiteDeKilometrosAlcanzadoError
        else:
            self.posicion = nueva_posicion
~~~

## Bibliografía

El siguiente material fue utilizado para construir esta guía

1. [Guía de estilo para el código Python – PEP 8 en Español](https://recursospython.com/pep8es.pdf)
2. [PEP 8 – Guía de estilos en Python](https://elpythonista.com/pep-8)
3. [PEP 8 – Style Guide for Python Code](https://peps.python.org/pep-0008/#naming-conventions)