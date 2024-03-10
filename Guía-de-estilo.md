En esta pagina se definen claves ...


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

Cuando se quiere hacer un salto de línea, se emplea el carácter "/", y se mantiene una indentación adecuada.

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
 